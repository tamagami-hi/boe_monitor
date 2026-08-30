# Environment and ports

Source: [`../../stack/.env.example`](../../stack/.env.example).

## Variables

| Variable | Default | Notes |
| --- | --- | --- |
| `BOE_VERSION` | — | Configuration revision label, supplied by the deploy script |
| `GRAFANA_PORT` | `47434` | Loopback bind for the Grafana UI. Moved off `47430` — see below. |
| `PROMETHEUS_PORT` | `47431` | Loopback, debugging only |
| `ALERTMANAGER_PORT` | `47432` | Loopback, debugging only |
| `BLACKBOX_PORT` | `47433` | Loopback, debugging only |
| `PROMETHEUS_RETENTION` | — | Metric retention window |
| `GRAFANA_ADMIN_USER` | — | Grafana administrator |
| `GRAFANA_ADMIN_PASSWORD` | — | **Required, no default.** Set before first deploy |
| `GRAFANA_ROOT_URL` | `https://beonedge-vps.tail4ea2bc.ts.net/grafana/` | External URL Grafana believes it is served at. Must match the proxy — see below |
| `PROD_PG_EXPORTER_DSN` | — | Only needed with profile `with-prod-db` |
| `DEV_PG_EXPORTER_DSN` | — | Only needed with profile `with-dev-db` |

That is the complete list. Eleven variables.

## `GRAFANA_ROOT_URL` and sub-path serving

Grafana is served under a sub-path, which is one decision spread across three
files. All three must agree:

| File | Setting |
| --- | --- |
| this `.env` | `GRAFANA_ROOT_URL=https://beonedge-vps.tail4ea2bc.ts.net/grafana/` |
| `stack/docker-compose.monitor_service.yml` | `GF_SERVER_SERVE_FROM_SUB_PATH: "true"` |
| `nginx/grafana-location.conf` | `proxy_pass` with **no** trailing slash |

Get one wrong and Grafana still starts and reports healthy, but serves its assets
from the wrong prefix — the UI loads blank, which reads as a broken proxy rather
than a configuration mismatch. That failure mode is why all three are listed
together here.

`http://monitor.boe.app.internal/` 301-redirects to the same place. It is a
bookmark alias only; `.internal` is ICANN-reserved and can never hold a real
certificate. Full reasoning in
[`../architecture/02-network-exposure-and-access.md`](../architecture/02-network-exposure-and-access.md).

## Resolved: the `GRAFANA_PORT` collision with the payment service

**Grafana binds `127.0.0.1:47434`.** It previously defaulted to `47430`, which
`boe-payment-service` also publishes. Changed here on 2026-08-30, at extraction.

What happened: this stack's `.env.example` claimed 47430 first (dated
2026-08-03); `boe-payment-service` took it later (2026-08-29), publishing
`127.0.0.1:47430:47430` from the `boe_landing` stack while the monitoring stack
was not running, so nothing surfaced the clash. Verified read-only on 2026-08-30
via `ss -ltn`, and confirmed in source at `boe_landing/docker-compose.yml`
(`PORT: "47430"`, `- "127.0.0.1:47430:47430"`).

Consequence had it shipped unchanged: Grafana fails to bind and does not start.
The rest of the stack still comes up, which is the unpleasant part — Prometheus
would have been collecting and evaluating rules perfectly well with no way to
look at any of it.

Grafana was the side that moved, because the cost is asymmetric. The payment
service's port appears in `boe_landing`'s compose, its nginx proxy configuration
and `boe_app`'s `PAYMENTS_SERVICE_URL`. `GRAFANA_PORT` appears only in this
repository and in any nginx vhost that proxies Grafana, of which none exists yet.
47434 was free by inspection of the same `ss` output, and is still unreferenced
anywhere in `boe_app`, `boe_landing` or this repository.

Do not move it back. If you need a different port, check the neighbourhood below
and `boe_landing/docker-compose.yml` before picking one.

## Port neighbourhood

The loopback ports this stack binds must stay coordinated with `boe_app` and
`boe_landing`, which is what failed last time. Known allocations in the 474xx
range:

| Port | Owner | Stack |
| --- | --- | --- |
| `47411` | app frontend | `boe_app` prod_release |
| `47412` | admin frontend | `boe_app` prod_release |
| `47413` | backend | `boe_app` prod_release |
| `47421` | app frontend | `boe_app` dev_release |
| `47422` | admin frontend | `boe_app` dev_release |
| `47423` | backend | `boe_app` dev_release |
| `47430` | **`boe-payment-service`** | `boe_landing` |
| `47431` | Prometheus | this stack |
| `47432` | Alertmanager | this stack |
| `47433` | blackbox exporter | this stack |
| `47434` | **Grafana** | this stack |

`47413` and `47423` also appear in this stack's configuration as scrape and probe
targets — as `172.17.0.1:47413` and `172.17.0.1:47423`, the Docker bridge
gateway, not loopback. Those are reads of `boe_app`'s ports, not bindings of our
own.

## Variables the design docs describe that do not exist

`BeOnEdge Application Deployment.md` §8.4 tabulates these. None is read by the
compose file or present in `.env.example`:

```
MONITOR_APP_PORT          an optional custom monitoring UI
MONITOR_API_PORT          an optional monitoring backend
CADVISOR_PORT             cAdvisor publishes no host port
NODE_EXPORTER_PORT        node_exporter publishes no host port
POSTGRES_EXPORTER_PORT    the exporters publish no host port
```

The four exporter ports are absent by design — those services are reached over
the `monitor` network by name, which is stricter than the design proposed. The
two `MONITOR_*` ports belong to a bespoke monitoring application (§28) that was
never built.

Do not add these to `.env` expecting an effect. Compose enumerates environment
explicitly; a variable that nothing reads is a silent no-op.
