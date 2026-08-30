# Network exposure and access

The governing rule: **Grafana is the only monitoring service that may be reachable
through nginx.** Everything else is loopback or internal.

## What is bound where

Every published port binds to `127.0.0.1`, never `0.0.0.0`:

```yaml
prometheus:        "127.0.0.1:${PROMETHEUS_PORT}:9090"
grafana:           "127.0.0.1:${GRAFANA_PORT}:3000"
alertmanager:      "127.0.0.1:${ALERTMANAGER_PORT}:9093"
blackbox_exporter: "127.0.0.1:${BLACKBOX_PORT}:9115"
```

`node_exporter`, `cadvisor` and both Postgres exporters publish nothing at all;
Prometheus reaches them over the `monitor` network by service name.

The three loopback bindings besides Grafana exist for `curl` debugging from an SSH
session. They are not proxied and must not be.

## Must never be publicly reachable

```
Prometheus
Alertmanager (API included)
cAdvisor
node_exporter
Postgres exporters
```

Prometheus in particular is an unauthenticated read model of the whole estate.
Exposing it leaks infrastructure topology, database internals and, once
application metrics are richer, business signal.

## Reaching Grafana

The intended operator path is an SSH tunnel:

```bash
ssh -L 3000:127.0.0.1:47434 beonedge
# then open http://localhost:3000
```

For a browser-facing route, the design intent (`BeOnEdge Application Deployment.md`
§26, `Secure Home VPS.md` §50) is a single vhost:

```
https://monitor.beonedge.in
```

restricted more tightly than the public application, with:

- Tailscale-only access where practical
- nginx basic authentication in front of Grafana
- Grafana's own authentication, with anonymous access off
- a small number of administrator accounts, strong passwords
- HTTPS only, rate limiting, session timeout, audit logs

**This vhost does not exist yet.** No nginx configuration for
`monitor.beonedge.in` was found in `boe_app`. Treat it as a design target, not a
deployment step. Today Grafana is reachable only over the tunnel, which is
already the preferred path — so the gap is convenience, not exposure.

## Application-metrics exposure

The backend's `/metrics` endpoint is guarded in the application, not by network
placement alone: it is gated on the request's remote address being private, and
returns `403` with `# metrics endpoint is only available from internal addresses`
otherwise. Verified read-only on the VPS against the dev backend on
`127.0.0.1:47423`, which returned `403` precisely because host loopback is not
treated as internal by that check.

Prometheus scrapes it as `172.17.0.1:47413` (production) and `172.17.0.1:47423`
(development) — the Docker bridge gateway, which is a private address and
therefore passes the gate.

**UNVERIFIED:** that Prometheus's scrape actually succeeds from inside the
monitoring network. The gate's behaviour was confirmed only from host loopback,
where it correctly refuses. Confirming the positive case needs the monitoring
stack running; see [`../operations/health-checks.md`](../operations/health-checks.md)
for the target-health command that answers it in one line.
