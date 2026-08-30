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

Expected `down` targets on a first deploy. Only the first row is "not a fault" in
any satisfying sense; the rest are known defects with the fix recorded:

| Target | Why | Fault? |
| --- | --- | --- |
| `postgres_prod`, `postgres_dev` | Exporter profiles not enabled — see [`database-exporters.md`](database-exporters.md) | No, by design |
| `nginx` | `stub_status` is installed but binds `127.0.0.1:8080`, which a container cannot reach | **Yes** — see [`../known-gaps.md`](../known-gaps.md) |
| `boe_backend_dev` | Backend publishes `127.0.0.1:47423`, target is `172.17.0.1:47423` | **Yes** — same root cause |
| `boe_backend_prod`, prod readiness probe | Prod stack is not deployed at all | No, nothing to scrape |
| `blackbox_health` dev | Same loopback mismatch as `boe_backend_dev` | **Yes** — same root cause |

So on a clean first deploy expect four healthy targets — `prometheus`, `node`,
`cadvisor`, `blackbox_https` — and six down. That is the honest baseline; anything
better means someone has fixed the loopback mismatch.

## Grafana through the proxy

Direct, on the VPS:

```bash
curl -s http://127.0.0.1:47434/api/health | jq .
```

Through nginx, which also verifies the sub-path wiring. Run this from a tailnet
device, since the vhost denies everything outside the CGNAT range:

```bash
curl -s https://beonedge-vps.tail4ea2bc.ts.net/grafana/api/health | jq .
```

If that returns HTML instead of JSON, or the UI loads blank, the three sub-path
settings disagree — check `GRAFANA_ROOT_URL`, `GF_SERVER_SERVE_FROM_SUB_PATH` and
that `proxy_pass` has no trailing slash. See
[`../architecture/02-network-exposure-and-access.md`](../architecture/02-network-exposure-and-access.md).

Confirm the redirect alias resolves and points where it should:

```bash
curl -sI http://monitor.boe.app.internal/ | grep -i '^location'
# location: https://beonedge-vps.tail4ea2bc.ts.net/grafana/
```

A DNS failure here means the hosts entry is missing on the device you are calling
from — MagicDNS does not resolve `.internal`.

## Firing alerts

```bash
curl -s http://127.0.0.1:47431/api/v1/alerts \
  | jq -r '.data.alerts[] | "\(.labels.severity)\t\(.labels.alertname)\t\(.state)"'
```

Remember that a firing alert sends nothing until a receiver is configured.
Alertmanager ships with a null receiver. See
[`../reference/alerts.md`](../reference/alerts.md).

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

**These two scrapes currently cannot connect at all.** The targets are written as
`172.17.0.1:47413` and `172.17.0.1:47423`, but both backends publish
`127.0.0.1:<port>` — loopback only — so there is nothing listening on the bridge
gateway. Expect `boe_backend_prod` and `boe_backend_dev` to show `down` with a
connection-refused `lastError`. See [`../known-gaps.md`](../known-gaps.md) for the
fix.

Check what the host is actually listening on:

```bash
ss -ltn | grep -E '474[0-9][0-9]|:8080'
# every line should show 127.0.0.1 — that is the problem, not a typo
```

Testing the endpoint by hand needs care, because the address you call from decides
the answer. From the VPS shell, loopback **is** in the allowlist
(`backend_controller/src/runtime/metrics.ts:53`), so this should return `200`:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:47423/metrics
# 200 expected
```

If it returns `403`, the request is not arriving from the address you think — the
allowlist covers `127.0.0.1`, `172.17`–`172.19`, `10.*` and `192.168.*`, and the
dev stack also has gateways on `172.20` and `172.22` which are *not* covered. Read
the body; it says which case you hit:

```bash
curl -s http://127.0.0.1:47423/metrics | head -1
```

Earlier revisions of this document said a `403` here was expected and proved the
gate worked. That was wrong, and it mattered: it made a broken scrape path look
like correct behaviour.

The target-health command above remains the only check that reflects what
Prometheus actually experiences.
