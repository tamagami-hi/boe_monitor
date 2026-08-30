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

**No nginx metrics — and not for the documented reason.** Earlier notes, including
`MS_GUIDE.md`, say the `nginx` target is down "until the `stub_status` block from
`release_manager/nginx/boe-shared.conf` is installed on the host". **It is already
installed** — it is live on the VPS at `/etc/nginx/conf.d/boe-shared.conf:132`.

The real cause is the bind address. `stub_status` listens on `127.0.0.1:8080`,
while Prometheus targets `172.17.0.1:8080`. A container cannot reach the host's
loopback interface, so the scrape gets connection refused. Confirmed with
`ss -ltn` on the VPS: the only listener is `127.0.0.1:8080`, nothing on `0.0.0.0`
or `172.17.0.1`.

Its own `allow 172.16.0.0/12` shows containers were the intended caller, so the
intent was right and only the bind address is wrong. This is one instance of a
broader problem — see below.

**The loopback/bridge-gateway mismatch: five of ten scrape targets cannot
connect.** This is the largest concrete defect in the stack and it has a single
root cause. Everything the monitoring stack scrapes on the host is published to
`127.0.0.1`, but every one of those targets is written as `172.17.0.1`, the docker
bridge gateway. Containers cannot reach host loopback, so all of them fail:

| Target | Written as | Actually listening on |
| --- | --- | --- |
| `nginx` | `172.17.0.1:8080` | `127.0.0.1:8080` |
| `boe_backend_prod` | `172.17.0.1:47413` | not running at all |
| `boe_backend_dev` | `172.17.0.1:47423` | `127.0.0.1:47423` |
| `blackbox_health` prod | `172.17.0.1:47413/health/ready` | not running at all |
| `blackbox_health` dev | `172.17.0.1:47423/health/ready` | `127.0.0.1:47423` |

Verified 2026-08-30 with `ss -ltn`: the only 474xx listeners are
`127.0.0.1:47410`, `:47421`, `:47422`, `:47423` and `:47430`. Nothing on `0.0.0.0`
or on the bridge gateway.

What survives: `prometheus`, `node`, `cadvisor` and `blackbox_https`, because none
of them cross the host boundary that way — cAdvisor and node_exporter read mounted
filesystems, and the HTTPS probes go out to public DNS names.

The consequence is worth stating plainly, because it is not obvious from a green
`docker ps`: the stack would come up healthy and show container and host metrics,
while every application-level signal is missing. `WorkerPassStale` — the highest
value alert in the set, and the only thing that would tell you payment
reconciliation has stopped — depends on a scrape that cannot connect.

Fix options, both needing a decision:

1. **Attach Prometheus to the application networks** and scrape `backend:<port>` by
   service name. Both networks are already declared `external` in the compose file.
   For dev this works today: `boe_dev_internal` is `172.19.0.0/16` and `172.19.*`
   is inside the backend's private-address allowlist. For prod it needs checking
   first — `boe_prod_internal` does not exist yet, docker assigns subnets in
   creation order, and the neighbours are already at 172.20, 172.21 and 172.22, so
   it could land outside the allowlist and be rejected. Pin the subnet or widen the
   allowlist. Note `ProductionBackendNotReady` matches `instance=~".*47413.*"` and
   would need updating too.
2. **Republish the host ports** on the bridge gateway as well as loopback. Simpler,
   but it widens exposure and is a `boe_app` change.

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
