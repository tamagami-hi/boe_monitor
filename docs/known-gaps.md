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

**No nginx metrics.** The `nginx` scrape target is down until the `stub_status`
block from `release_manager/nginx/boe-shared.conf` is installed on the host. Until
then there is no view of request volume or connection counts at the edge.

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

**`monitor.beonedge.in` does not exist.** The design docs describe a hardened
vhost for Grafana; no nginx configuration for it was found. Grafana is reachable
only over an SSH tunnel today, which is the preferred path anyway, so this is a
convenience gap rather than an exposure one.

**`ScrapeTargetDown` will be noisy.** With `nginx`, `postgres_prod` and
`postgres_dev` all down in the current configuration, this rule fires
persistently. Silence per-target rather than disabling the rule, or the one check
that reveals blind spots becomes the one check everyone ignores.

## Open questions

**Does `WorkerPassStale`'s threshold survive the new reconciliation cadence?** The
`boe_app` payment worker now sleeps to an idle ceiling when no order is in flight.
If the alert's staleness window is tighter than that ceiling, it fires on a
healthy idle worker. Not checked — the threshold was not read against the current
idle interval.

**Do the application scrapes actually succeed?** The endpoint exists and its
private-address gate was confirmed to reject host loopback, which is correct
behaviour. Whether `172.17.0.1` passes that gate in practice was not observed,
because the monitoring stack is not running. One command answers it once it is:
the target-health check in
[`operations/health-checks.md`](operations/health-checks.md).
