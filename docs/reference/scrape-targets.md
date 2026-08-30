# Scrape targets

Ten jobs. Source:
[`../../stack/config/prometheus/prometheus.yml`](../../stack/config/prometheus/prometheus.yml).

| Job | Target | State |
| --- | --- | --- |
| `prometheus` | itself | up |
| `node` | `node_exporter` over `monitor` | up |
| `cadvisor` | `cadvisor` over `monitor` | up |
| `nginx` | host nginx `stub_status` | **down** until the `stub_status` block is installed |
| `blackbox_https` | external HTTPS + TLS probes | up |
| `blackbox_health` | external readiness probes | up |
| `postgres_prod` | `postgres_exporter_prod` | **down** until profile `with-prod-db` is enabled |
| `postgres_dev` | `postgres_exporter_dev` | **down** until profile `with-dev-db` is enabled |
| `boe_backend_prod` | `172.17.0.1:47413/metrics` | live in config — see below |
| `boe_backend_dev` | `172.17.0.1:47423/metrics` | live in config — see below |

"State" describes the configuration, not a live observation; the monitoring stack
is not currently running. Confirm reality with the target-health command in
[`../operations/health-checks.md`](../operations/health-checks.md).

## The two application-metrics jobs

These matter because older notes say they do not exist.

`MS_GUIDE.md` states the application scrape jobs are "written and commented out in
`prometheus.yml`, ready for when the endpoint exists". **They are not commented
out.** Both `boe_backend_prod` and `boe_backend_dev` are active job definitions,
with a comment above them explaining only that the targets must stay on the
internal network because an unauthenticated metrics endpoint must never be public.

And the endpoint does exist. `boe_app` serves `/metrics` from
`src/runtime/health.ts`, rendering via `src/runtime/metrics.ts`, gated on the
request's remote address being private.

The targets are `172.17.0.1`, the Docker bridge gateway. That is a private
address, so it passes the gate — whereas host loopback does not, which is why a
manual `curl` from the VPS shell returns `403`. See
[`../operations/health-checks.md`](../operations/health-checks.md) for how to test
this without drawing the wrong conclusion.

**UNVERIFIED:** that these two scrapes actually succeed. The endpoint's existence
and its gate were confirmed read-only; the scrape needs the monitoring stack
running to observe.

## Series the backend exposes

Seven, all operational rather than request-level:

```
boe_worker_last_success
boe_worker_last_success_timestamp_seconds
boe_worker_last_duration_seconds
boe_worker_backlog_count
boe_mandate_setup_stale_count
boe_mandate_collection_stale_count
boe_mandate_cancel_reconciliation_required_count
```

Five of these are consumed by alert rules. `boe_worker_last_duration_seconds` and
`boe_worker_backlog_count` are exposed but unalerted — reasonable dashboard
material, and the obvious place to add a backlog alert if queue depth ever
matters.

There are no request-rate, latency or auth-failure series. See
[`../known-gaps.md`](../known-gaps.md).

## The nginx job

`nginx` requires the `stub_status` block from
`release_manager/nginx/boe-shared.conf` in `boe_app` to be installed on the host.
That is nginx configuration belonging to the application's web tier, so it is
`boe_app`'s to install — see
[`../architecture/03-extraction-boundary.md`](../architecture/03-extraction-boundary.md).
Until it is, this target is down and there is no visibility into request volume,
connection counts or nginx-level errors.
