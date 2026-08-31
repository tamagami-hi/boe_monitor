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

**It is not sufficient on its own for the two blackbox jobs.** For those, the
scrape target is the blackbox exporter, not the thing being probed — so `up` only
means "Prometheus reached the exporter". A failing probe still reports `up`.
Observed on the first deploy: `blackbox_health` showed `up` for
`boe-prod-backend:47413` while the probe was failing, because prod is not deployed.

Always pair it with `probe_success`:

```bash
curl -s 'http://127.0.0.1:47431/api/v1/query?query=probe_success' \
  | jq -r '.data.result[] | "\(.value[1])\t\(.metric.instance)"' | sort -r
```

`1` is a passing probe, `0` a failing one.

Expected `down` targets on a first deploy:

| Target | Why | Fault? |
| --- | --- | --- |
| `postgres_prod`, `postgres_dev` | Exporter profiles not enabled — see [`database-exporters.md`](database-exporters.md) | No, by design |
| `boe_backend_prod`, prod readiness probe | Prod stack is not deployed at all | No, nothing to scrape |
| `nginx` | `stub_status` is installed but binds `127.0.0.1:8080`, which a container cannot reach | **Yes** — one line in `boe_app`, see [`boe-app-changes.md`](boe-app-changes.md) |

Everything else should be `up`, including `boe_backend_dev` and the dev readiness
probe. If either of those is down, the container-name scrape path has regressed —
check that Prometheus is still attached to `boe_dev_internal`.

## Grafana through the proxy

Direct, on the VPS:

```bash
curl -s http://127.0.0.1:47434/api/health | jq .
```

Through nginx, which also verifies the sub-path wiring. Run this from a tailnet
device. **Basic auth is enabled**, so an unauthenticated request returns `401` —
that is the check passing, not failing:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://beonedge-vps.tail4ea2bc.ts.net/grafana/api/health
# 401 expected — nginx basic auth is in front

curl -s -u '<operator>' https://beonedge-vps.tail4ea2bc.ts.net/grafana/api/health | jq .
# {"database":"ok",...} once credentials are supplied
```

A `500` instead of `401` means `/etc/nginx/.htpasswd` is missing or unreadable by
`www-data`. `nginx -t` does not catch that — it validates syntax, not that the
referenced file exists.

A `401` with credentials you know are correct usually means nginx cannot read the
hash format. Re-create the entry with `htpasswd -m` (apr1) instead of `-B`
(bcrypt).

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
All eight Alertmanager receivers are no-ops pending credentials. See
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

The two backend jobs scrape by **container name** over `boe_dev_internal`, not via
the docker bridge gateway. Confirm the path works:

```bash
docker exec boe-ms-prometheus wget -qO- -T5 http://boe-dev-backend:47423/metrics | head -5
```

Expect `# HELP boe_worker_...` lines. Two failure modes to tell apart:

- **timeout / bad address** — Prometheus is not attached to `boe_dev_internal`, or
  the dev stack is down. Check `docker inspect boe-ms-prometheus` for the network.
- **`403` with `# metrics endpoint is only available from internal addresses`** —
  the source address is outside the backend's allowlist
  (`backend_controller/src/runtime/metrics.ts:50-58`: `127.0.0.1`,
  `172.17`–`172.19`, `10.*`, `192.168.*`). On `boe_dev_internal` the address is
  `172.19.0.x`, which passes. If prod is involved, its network is the likely
  culprit — see [`boe-app-changes.md`](boe-app-changes.md).

Note that an earlier revision of this document said a `403` from
`curl 127.0.0.1:47423/metrics` on the VPS was expected and proved the gate worked.
That was wrong — loopback is explicitly allowed — and it mattered, because it made
a broken scrape path look like correct behaviour.

Verify blackbox still has egress, since it is now multi-homed and the public HTTPS
probes depend on it:

```bash
docker exec boe-ms-blackbox wget -qO- -T5 https://app.beonedge.in >/dev/null && echo egress-ok
```

The target-health command above remains the only check that reflects what
Prometheus actually experiences.
