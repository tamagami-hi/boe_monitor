# Known gaps

What monitoring cannot see, what is only half-wired, and which previously
documented gaps have since closed.

## Corrections to older claims

`MS_GUIDE.md` in `boe_app` has a section titled "What monitoring cannot see yet".
Two of its claims are now wrong, and both understate current coverage.

**Claim: "No application metrics. The backend exposes no `/metrics` endpoint, so
there are no request-rate, latency or auth-failure series."**

Half wrong. The endpoint exists — `boe_app` serves `/metrics` from
`src/runtime/health.ts` via `src/runtime/metrics.ts`, gated on a private remote
address. Seven series are exposed, covering worker liveness and mandate staleness.
The part that remains true is narrower: there are no *request-rate, latency or
auth-failure* series. The endpoint is operational telemetry, not HTTP telemetry.

**Claim: "The scrape jobs are written and commented out in `prometheus.yml`, ready
for when the endpoint exists."**

Wrong. `boe_backend_prod` and `boe_backend_dev` are active job definitions
targeting `172.17.0.1:47413` and `172.17.0.1:47423`. Nothing is commented out.

The likely reason for the drift: the guide was written before the metrics endpoint
landed, and the endpoint arrived without the guide being revisited. Both claims are
now corrected in this repository — in `stack/MS_GUIDE.md` and in the compose file
header. `boe_app`'s copy is still stale and was left alone deliberately; it is
under active work by another agent.

## Genuine gaps

**No HTTP-level application metrics.** No request rate, latency histogram, status
code distribution or authentication-failure counter. So "the API got slow" and
"someone is brute-forcing login" are both invisible. This is the largest
remaining hole and it needs work in `boe_app`, not here — the emission side is
theirs.

**RESOLVED for the application targets — nginx still pending.** The stack shipped
with every host-side scrape target written as `172.17.0.1:<port>`, the docker
bridge gateway, while every one of those services publishes on `127.0.0.1`.
Containers cannot reach host loopback, so four of ten targets could never connect.
Verified from a container on the VPS: the `172.17.0.1` form times out.

Fixed on 2026-08-30 by attaching Prometheus and the blackbox exporter to
`boe_dev_internal` and scraping by container name instead:

| Target | Was | Now |
| --- | --- | --- |
| `boe_backend_dev` | `172.17.0.1:47423` | `boe-dev-backend:47423` |
| `boe_backend_prod` | `172.17.0.1:47413` | `boe-prod-backend:47413` |
| `blackbox_health` dev | `172.17.0.1:47423/health/ready` | `boe-dev-backend:47423/health/ready` |
| `blackbox_health` prod | `172.17.0.1:47413/health/ready` | `boe-prod-backend:47413/health/ready` |

Proven before the change was written, from a container already on that network:
`http://boe-dev-backend:47423/metrics` returns `200` with real series, and
`/health/ready` returns `200` with `{"status":"ready","checks":{"database":true,…}}`.
Reaching the container directly also lands inside the `/metrics` allowlist — the
source address is `172.19.0.x` and `172.19.*` is permitted.

Two consequences to accept:

- **The stack no longer starts without the dev stack**, because `boe_dev_internal`
  is `external`. Traded deliberately; see
  [`architecture/01-stack-and-components.md`](architecture/01-stack-and-components.md).
- **Prod will need its subnet checked.** `boe_prod_internal` does not exist, docker
  assigns subnets in creation order, and `172.19`–`172.22` are taken — so it will
  likely land on `172.23+`, outside the allowlist, and be refused with `403`. Pin
  the subnet or widen the allowlist before prod deploys. See
  [`operations/boe-app-changes.md`](operations/boe-app-changes.md).

**RESOLVED — nginx metrics.** Took three separate fixes, and the first two were
necessary but not sufficient:

1. **Bind address.** `stub_status` listened only on `127.0.0.1:8080`, which no
   container can reach. `boe_app` added `listen 172.17.0.1:8080;`.
2. **Firewall.** UFW's `deny (incoming)` default dropped all container-to-host
   traffic — every host address and port timed out from a container, not just
   8080. A `ufw allow from 172.16.0.0/12 to any port 8080 proto tcp` rule opened
   it. Docker subnets only; nothing internet-facing.
3. **Format.** The real defect, and the one no networking fix could touch:
   **`stub_status` does not emit Prometheus exposition format.** It emits plain
   text:

   ```
   Active connections: 14
   server accepts handled requests
    3167 3167 42107
   Reading: 0 Writing: 11 Waiting: 3
   ```

   Prometheus scraping that fails with
   `strconv.ParseFloat: parsing "connections:": invalid syntax`. The original job
   pointed straight at `stub_status`, so it could never have worked, on any
   network, with any bind address. Fixed by adding an `nginx_exporter` service
   (`nginx/nginx-prometheus-exporter:1.5.3`) that translates it, with the `nginx`
   job now targeting `nginx_exporter:9113`.

Verified end to end before shipping: a throwaway exporter on the monitor network
returned `nginx_up 1`, `nginx_connections_active 14` and
`nginx_http_requests_total 42116`.

The sequence is worth remembering. Each fix revealed the next, and only the third
was the actual bug — the first two were real obstacles standing in front of it.

**No database metrics.** Both Postgres exporters are behind compose profiles and
not enabled, so `PostgresDown`, `PostgresConnectionsHigh` and `PostgresDeadlocks`
are inert. Enabling them requires a `boe_monitor` role and a DSN — see
[`operations/database-exporters.md`](operations/database-exporters.md).

**No notifications.** All eight Alertmanager receivers are no-ops. Every alert fires
into a void. This is the cheapest gap to close and arguably the most important,
because the alert rules themselves are already good.

**RESOLVED — dashboards now ship.** `config/grafana/provisioning/dashboards/json/`
contains `boe-dev-release.json`: 17 panels covering worker pass result, staleness
and duration, queue backlog by queue, mandate reconciliation health, per-container
CPU/memory/restarts for `boe-dev-*`, dev-app reachability, backend readiness, TLS
expiry, probe duration and nginx connections. Every panel query was verified to
return data before shipping — 14/14 populated.

`allowUiUpdates: false` still applies, so a dashboard built in the browser and never
exported to that directory is lost on the next deploy. That trap is unchanged; there
is simply now something to look at.

**RESOLVED — container metrics were entirely absent, silently.** cAdvisor `v0.49.1`
speaks Docker API 1.41 while this host's Docker requires ≥ 1.44, so its docker
factory never registered:

```
Registration of the docker container factory failed: client version 1.41 is
too old. Minimum supported API version is 1.44
```

The failure mode was the dangerous kind: cAdvisor stayed `up`, the scrape
succeeded, and it reported raw cgroup paths (`id="/system.slice/…"`) with **no
`name` label**. `prometheus.yml` drops series with an empty `name`, so every
container metric was discarded — zero `container_*` series in the TSDB, and
`ContainerRestartLoop` and `ContainerHighMemory` permanently inert. Nothing
anywhere said so.

Fixed by upgrading to `ghcr.io/google/cadvisor:v0.60.5`. Note the registry changed
too: `gcr.io/cadvisor/cadvisor` only carries up to `v0.52.1`. After the upgrade, 9
`boe-dev-*` containers and 8 `container_*` metric names are collected.

**RESOLVED — `ContainerHighMemory` was inert twice over.**
`container_spec_memory_limit_bytes` was missing from the `metric_relabel_configs`
keep-list, so the denominator never reached the TSDB. Restoring it alone would have
been worse than the bug: **no `boe-dev-*` container sets a memory limit** — all nine
report `0` — so the division yields `+Inf`, which satisfies `> 0.9`, and the rule
would have fired for every container simultaneously. The denominator is now filtered
with `> 0`, so the rule evaluates only where a limit exists, stays silent today, and
becomes live by itself if limits are ever set.

**The "no Docker socket" claim is not accurate.** `docs/architecture/01-stack-and-components.md`
states `/var/run/docker.sock` is not mounted into any container. `/var/run:ro` *is*
mounted into cAdvisor, and that directory contains the socket. The read-only flag
does not prevent socket communication: cAdvisor connected to the daemon and received
a reply — the API-version error above came *from the daemon*. So cAdvisor has Docker
API access, and container naming depends on it. Corrected in that document.

**No log aggregation.** Loki and Promtail are named as a future phase in both the
deployment plan (§42) and `MS_GUIDE.md`. Today log inspection is
`docker compose logs`. This is why diagnosing the recent payment failures required
reading container logs by hand rather than querying.

**No WebSocket metrics.** The backend has no WebSocket support, so this gap is
theoretical until it does.

## Configuration defects

**RESOLVED — `GRAFANA_PORT` collided with the payment service.** `127.0.0.1:47430`
is bound by `boe-payment-service` from the `boe_landing` stack, so Grafana could
not bind its default port and would not have started. Fixed at extraction on
2026-08-30 by moving Grafana to `47434`, which is free. Grafana was the cheaper
side to move. Full history and the current port neighbourhood table in
[`reference/environment.md`](reference/environment.md).

**RESOLVED — Grafana had no browser-facing route.** The design docs described a
hardened `monitor.beonedge.in` vhost that was never built. Replaced on 2026-08-30
with a tailnet route that is strictly better than the original design, because it
gets real HTTPS without a public DNS name: Grafana is served at
`https://beonedge-vps.tail4ea2bc.ts.net/grafana/`, with
`http://monitor.boe.app.internal/` redirecting to it. The nginx files live in
[`../nginx/`](../nginx) and `monitor.beonedge.in` is gone from the configuration,
including the blackbox probe that targeted it and would have failed forever. See
[`architecture/02-network-exposure-and-access.md`](architecture/02-network-exposure-and-access.md).

Still open on that front: nginx basic auth ships commented out, so Grafana's own
login plus the tailnet guard are the two active layers.

**`ScrapeTargetDown` will be noisy.** With `nginx`, `postgres_prod`,
`postgres_dev`, both backend jobs and both readiness probes all failing in the
current configuration, this rule fires persistently. Silence per-target rather than
disabling the rule, or the one check that reveals blind spots becomes the one check
everyone ignores.

## Open questions

**Does `WorkerPassStale`'s threshold survive the new reconciliation cadence?** The
`boe_app` payment worker now sleeps to an idle ceiling when no order is in flight.
If the alert's staleness window is tighter than that ceiling, it fires on a
healthy idle worker. Not checked — the threshold was not read against the current
idle interval.

**ANSWERED — do the application scrapes succeed?** No. They cannot connect at all,
for the loopback/bridge-gateway reason above. This also corrects the reasoning that
was previously recorded here and in several other documents: the observed `403`
from `curl http://127.0.0.1:47423/metrics` was attributed to host loopback "not
being treated as internal", but `backend_controller/src/runtime/metrics.ts:53`
explicitly allows `127.0.0.1`. So that explanation was wrong. The likely real cause
is the source address arriving as a gateway outside the allowlist —
`boe_dev_frontend` is `172.22.0.0/16` and `boe_dev_egress` is `172.20.0.0/16`,
while the allowlist covers only `172.17`–`172.19`.

The practical upshot is the same either way: the gate is not what blocks
Prometheus. Nothing is listening on the address it dials.
