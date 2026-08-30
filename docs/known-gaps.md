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

**Still open: nginx metrics — two separate blockers, neither in this repo.** The
`boe_app` fix landed correctly: `172.17.0.1:8080` now listens, verified with
`ss -ltn`, and `listen 172.17.0.1:8080;` is in the installed
`/etc/nginx/conf.d/boe-shared.conf`. It was necessary but not sufficient.

**Blocker 1 — the host firewall drops all container-to-host traffic.** From the
Prometheus container, *every* host address and port times out: `172.17.0.1:8080`,
`172.17.0.1:80`, its own gateway `172.26.0.1:80`, and the host's Tailscale address.
This is a blanket block, not something specific to port 8080 or to the bridge.

That also retrospectively confirms the container-name approach was the only path
available for the backend metrics — no bind-address change on the host could ever
have worked while this block exists.

**Blocker 2 — nginx sees an unexpected client address.** Even from the host,
`curl http://172.17.0.1:8080/nginx_status` returns `403`, while
`127.0.0.1:8080` returns `200`. The error log says why:

```
access forbidden by rule, client: 192.168.1.2, server: _, host: "172.17.0.1:8080"
```

nginx saw `192.168.1.2` — the VPS's LAN address — not `172.17.0.1`, even though
`ip route get 172.17.0.1` reports `src 172.17.0.1`. Something is rewriting the
source on the way in, so the `allow 172.16.0.0/12` rule never matches. Not
diagnosed further; it needs `iptables -t nat -L` with root.

So the `nginx` job needs a firewall rule allowing docker subnets to reach the host
on `8080`, and then blocker 2 re-checked from a container, where the source should
be `172.26.0.x` and legitimately in range. Until both are resolved there is no
visibility into request volume, connection counts or nginx-level errors.

It is worth asking whether that is worth a firewall change. The edge already has
external HTTPS and TLS-expiry probes; what is missing is request-rate and
connection-count detail. Dropping the job is a defensible alternative to widening
the firewall — see [`operations/boe-app-changes.md`](operations/boe-app-changes.md).

**No database metrics.** Both Postgres exporters are behind compose profiles and
not enabled, so `PostgresDown`, `PostgresConnectionsHigh` and `PostgresDeadlocks`
are inert. Enabling them requires a `boe_monitor` role and a DSN — see
[`operations/database-exporters.md`](operations/database-exporters.md).

**No notifications.** Alertmanager routes to a null receiver. Every alert fires
into a void. This is the cheapest gap to close and arguably the most important,
because the alert rules themselves are already good.

**No dashboards.** Grafana provisioning is wired and expects JSON at
`config/grafana/provisioning/dashboards/json/`, but no dashboard files ship. A
fresh Grafana starts empty. Because `allowUiUpdates: false`, dashboards built in
the browser and not exported are lost on the next deploy — so the empty directory
is a trap as well as a gap.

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
