# Health checks

The question worth asking after any deploy is not "is Grafana up" but **"what is
monitoring currently blind to"**. Scrape-target health answers that in one
command.

## Scrape target health

```bash
curl -s http://127.0.0.1:47431/api/v1/targets \
  | jq -r '.data.activeTargets[] | "\(.health)\t\(.labels.job)\t\(.lastError // "")"'
```

This is the single most useful command in this document. Anything `down` is a
blind spot, and `lastError` usually says why.

Expected `down` targets, which are not faults:

| Target | Why |
| --- | --- |
| `postgres_prod`, `postgres_dev` | Until the exporter profiles are enabled — see [`database-exporters.md`](database-exporters.md) |
| `nginx` | Until the `stub_status` block from `release_manager/nginx/boe-shared.conf` is installed |

## Firing alerts

```bash
curl -s http://127.0.0.1:47431/api/v1/alerts \
  | jq -r '.data.alerts[] | "\(.labels.severity)\t\(.labels.alertname)\t\(.state)"'
```

Remember that a firing alert sends nothing until a receiver is configured.
Alertmanager ships with a null receiver. See
[`../reference/alerts.md`](../reference/alerts.md).

## Grafana

```bash
curl -s http://127.0.0.1:47434/api/health | jq .
```

## Certificate expiry, measured from outside

```bash
curl -s 'http://127.0.0.1:47433/probe?module=http_2xx&target=https://app.beonedge.in' \
  | grep ssl_earliest
```

This is the blackbox exporter probing as an external client would, so it catches
the case where a certificate renewed on disk but was never reloaded by nginx.

## Prometheus configuration reload

After changing scrape targets or rules:

```bash
curl -X POST http://127.0.0.1:47431/-/reload
```

No restart, no gap in metric history.

## Confirming application metrics are reachable

The backend gates `/metrics` on a private remote address, so testing it from the
wrong place gives a misleading answer. From host loopback it correctly returns
`403`:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:47423/metrics
# 403 — expected; host loopback is not treated as internal
```

That `403` means the gate works, not that the endpoint is missing. The scrape
targets are `172.17.0.1:47413` and `172.17.0.1:47423`, the Docker bridge gateway,
which is private and passes. Use the target-health command above to see whether
the scrape itself succeeds — that is the only check that reflects what Prometheus
experiences.
