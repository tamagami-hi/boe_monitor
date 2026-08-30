# Scrape targets

Ten jobs. Source:
[`../../stack/config/prometheus/prometheus.yml`](../../stack/config/prometheus/prometheus.yml).

| Job | Target | State |
| --- | --- | --- |
| `prometheus` | itself | up |
| `node` | `node_exporter` over `monitor` | up |
| `cadvisor` | `cadvisor` over `monitor` | up |
| `blackbox_https` | 4 external HTTPS + TLS probes | up |
| `boe_backend_dev` | `boe-dev-backend:47423/metrics` | up — fixed 2026-08-30 |
| `blackbox_health` dev | `boe-dev-backend:47423/health/ready` | up — fixed 2026-08-30 |
| `boe_backend_prod` | `boe-prod-backend:47413/metrics` | down — prod not deployed |
| `blackbox_health` prod | `boe-prod-backend:47413/health/ready` | down — prod not deployed |
| `nginx` | `172.17.0.1:8080/nginx_status` | **down** — needs one line in `boe_app` |
| `postgres_prod` | `postgres_exporter_prod` | down until profile `with-prod-db` is enabled |
| `postgres_dev` | `postgres_exporter_dev` | down until profile `with-dev-db` is enabled |

Six up once deployed. The prod and `postgres_*` rows are down because what they
watch does not exist yet, which is not a fault. `nginx` is a real defect with a
known one-line fix — see
[`../operations/boe-app-changes.md`](../operations/boe-app-changes.md).

Confirm against reality with the target-health command in
[`../operations/health-checks.md`](../operations/health-checks.md).

## Why targets are container names, not `172.17.0.1`

The stack originally wrote every host-side target as `172.17.0.1:<port>`, the
docker bridge gateway. That could never work: those services publish
`127.0.0.1:<port>`, and a container cannot reach the host's loopback interface.
Verified from a container on the VPS — the `172.17.0.1` form times out.

Scraping the container directly fixes it twice over: it reaches a port that is
actually listening, and the source address becomes `172.19.0.x` on
`boe_dev_internal`, which is inside the `/metrics` private-address allowlist. All
three of these were confirmed on the VPS before the change was written:

```
http://boe-dev-backend:47423/metrics      → 200, real boe_worker_* series
http://boe-dev-backend:47423/health/ready → 200, {"status":"ready",…}
http://172.17.0.1:47423/metrics           → timeout
```

The cost: Prometheus and the blackbox exporter now attach to `boe_dev_internal`,
which is `external`, so this stack will not start unless the dev stack is up. A
deliberate trade — standalone boot for the metrics the stack exists to collect.

`nginx` is the one target that cannot be fixed this way, because nginx runs on the
host and has no container name to reach it by.

## The two application-metrics jobs

These matter twice over: older notes claim they do not exist, and they are the only
jobs carrying application signal.

`MS_GUIDE.md` in `boe_app` states the application scrape jobs are "written and
commented out in `prometheus.yml`, ready for when the endpoint exists". **They are
not commented out.** Both `boe_backend_prod` and `boe_backend_dev` are active job
definitions. And the endpoint does exist — `boe_app` serves `/metrics` from
`backend_controller/src/runtime/health.ts`, rendering via
`backend_controller/src/runtime/metrics.ts`, gated on the request's remote address
being private.

**But the scrape cannot reach it**, per the mismatch above. That was previously
recorded here as UNVERIFIED; it is now verified, and the answer is no.

A related correction: this document previously said the bridge gateway "passes the
gate — whereas host loopback does not, which is why a manual `curl` from the VPS
shell returns `403`". That reasoning was wrong in both halves. The allowlist in
`metrics.ts:50-58` covers `127.0.0.1`, `::1`, `localhost`, `172.17.*`, `172.18.*`,
`172.19.*`, `10.*` and `192.168.*` — so loopback *is* allowed, and a VPS-shell curl
should return `200`. Whatever produced that `403` was a source address outside the
allowlist, most likely a docker gateway on `172.20` or `172.22`.

The gate was never the obstacle. The address is.

Fixing this is the highest-value change available to this stack, because
`WorkerPassStale` — the one alert that would tell you payment reconciliation has
silently stopped — depends on these two jobs.

## Series the backend exposes

Seven, all operational rather than request-level. Confirmed against
`backend_controller/src/runtime/metrics.ts`:

```
boe_worker_last_success                            labels: worker
boe_worker_last_success_timestamp_seconds          labels: worker
boe_worker_last_duration_seconds                   labels: worker
boe_worker_backlog_count                           labels: queue
boe_mandate_setup_stale_count
boe_mandate_collection_stale_count
boe_mandate_cancel_reconciliation_required_count
```

`boe_worker_backlog_count` is emitted per queue, with five queues:
`payment_reconciliation`, `mandate_reconciliation`, `setup_dispatch`,
`collection_notify` and `collection_reconcile`.

Five of the seven series are consumed by alert rules.
`boe_worker_last_duration_seconds` and `boe_worker_backlog_count` are exposed but
unalerted — reasonable dashboard material, and the obvious place to add a backlog
alert if queue depth ever matters.

There are no request-rate, latency or auth-failure series. See
[`../known-gaps.md`](../known-gaps.md).

## The nginx job

**The `stub_status` block is already installed**, contrary to what earlier notes
here and in `MS_GUIDE.md` claimed. It is in `boe_app` at
`release_manager/nginx/boe-shared.conf` and live on the VPS at
`/etc/nginx/conf.d/boe-shared.conf:132`:

```nginx
server {
    listen 127.0.0.1:8080;
    location = /nginx_status {
        stub_status;
        allow 127.0.0.1;
        allow 172.16.0.0/12;   # docker networks (monitoring exporter)
        deny all;
    }
}
```

Its `allow 172.16.0.0/12` shows docker containers were the intended caller, so the
intent is right — but `listen 127.0.0.1:8080` means no container can get there. The
bind address and the allow list contradict each other, and the bind address wins.

Changing it is `boe_app`'s call, since it is nginx configuration fronting the
application — see
[`../architecture/03-extraction-boundary.md`](../architecture/03-extraction-boundary.md).
Until then there is no visibility into request volume, connection counts or
nginx-level errors.

## Grafana is deliberately not probed

`https://monitor.beonedge.in` used to be in the `blackbox_https` target list. It was
removed: the host never existed, so it was a permanently failing probe.

It was not replaced with the real Grafana URL, and that is deliberate. The vhost
allows only the Tailscale CGNAT range, and the blackbox exporter's container
address is not in it, so the probe would get a permanent `403`. Worse, the
`http_2xx` module counts `403` as success — the target would report healthy while
proving nothing at all. Grafana's own container healthcheck covers liveness
instead.
