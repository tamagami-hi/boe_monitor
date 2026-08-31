# MONITOR_SERVICE — monitoring stack, on-VPS guide

This file lives at `/srv/dev_stack/BOE_APP/monitor_service/` on the VPS.

The monitoring stack is deployed and rolled back **independently** of the two
application stacks, and must keep running through an application deploy or
rollback. It has its own lock, compose project and networks.

---

## How it differs from the application stacks

**It ships no image tarballs.** Prometheus, Grafana, Alertmanager and the
exporters are pinned upstream images, so `ms_deploy.sh` *pulls* them instead of
loading archives. Nothing from the repository is built into it yet.

**It owns no database**, so there are no pre-deployment `pg_dump` steps.

**A "version" here is a configuration revision**, not an image tag. Rollback
restores the previous compose file and `config/` tree and re-pulls that
revision's pinned tags.

---

## Components

| Service | Exposure | Purpose |
| --- | --- | --- |
| `grafana` | `127.0.0.1:47434` → nginx | Dashboards. The only publicly proxied service. |
| `prometheus` | `127.0.0.1:47431` | Metrics store. Loopback debugging only. |
| `alertmanager` | `127.0.0.1:47432` | Alert routing. Loopback only. |
| `blackbox_exporter` | `127.0.0.1:47433` | External HTTPS / TLS / readiness probes. |
| `node_exporter` | internal | Host CPU, memory, disk, network. |
| `cadvisor` | internal | Per-container CPU, memory, restarts. |
| `nginx_exporter` | internal | Translates nginx `stub_status` into Prometheus format. |
| `postgres_exporter_prod` | internal, profile `with-prod-db` | Production database internals. |
| `postgres_exporter_dev` | internal, profile `with-dev-db` | Development database internals. |

### No Docker socket, deliberately

`/var/run/docker.sock` is **not** mounted into any container. Mounting it is
equivalent to granting that container root on the host (plan §30.1). Container
metrics come from cAdvisor's read-only cgroup and proc mounts instead, and
database backups are host-side systemd jobs, not container jobs.

---

## First-time setup

```bash
cd /srv/dev_stack/BOE_APP/monitor_service
cp .env.example .env
chmod 600 .env
$EDITOR .env      # GRAFANA_ADMIN_PASSWORD is required
```

`GRAFANA_ADMIN_PASSWORD` has no default and the stack will not come up usefully
without it.

`GRAFANA_PORT` is `47434`. It is **not** 47430 — that port is published by
`boe-payment-service` from the `boe_landing` stack, and Grafana cannot bind it.

---

## Deploy

```bash
./ms_deploy.sh
```

Then reach Grafana on the tailnet at
`https://beonedge-vps.tail4ea2bc.ts.net/grafana/`, or via the alias
`http://monitor.boe.app.internal/` which redirects there. Both need the nginx
files from the `boe_monitor` repository installed.

The SSH tunnel needs no nginx and is the fallback when the proxy is the thing
under suspicion:

```bash
ssh -L 3000:127.0.0.1:47434 beonedge
# then open http://localhost:3000
```

## Roll back

```bash
./ms_rollback.sh --list
./ms_rollback.sh --latest
```

---

## Enabling the database exporters

The exporters are behind compose profiles so the monitoring stack can start
before the application stacks exist. Enable them **after** the app stack is up,
because they attach to that stack's internal network.

Create a monitoring-only role first — never reuse the application user:

```sql
CREATE USER boe_monitor WITH PASSWORD '<strong>';
GRANT pg_monitor TO boe_monitor;
```

```bash
docker exec -i boe-postgres psql -U boe_app -d boe_app <<'SQL'
CREATE USER boe_monitor WITH PASSWORD 'CHANGE_ME';
GRANT pg_monitor TO boe_monitor;
SQL
```

Put the DSN in `monitor_service/.env`:

```
PROD_PG_EXPORTER_DSN=postgresql://boe_monitor:CHANGE_ME@postgres:5432/boe_app?sslmode=disable
```

Then:

```bash
docker compose --project-name boe_monitor \
  --env-file .env -f docker-compose.monitor_service.yml \
  --profile with-prod-db up -d
```

---

## Configuration

Everything is in `config/`, shipped from the repository and mounted read-only:

```
config/
├── prometheus/prometheus.yml          scrape targets
├── prometheus/rules/boe-alerts.yml    alert rules
├── alertmanager/alertmanager.yml      routing (ships with a null receiver)
├── blackbox/blackbox.yml              probe modules
└── grafana/provisioning/              datasources + dashboard providers
```

Edit these **in the repository**, not here — they are overwritten by the next
deploy. Reload Prometheus without a restart:

```bash
curl -X POST http://127.0.0.1:47431/-/reload
```

---

## What monitoring cannot see yet

- **No HTTP-level application metrics.** The backend *does* expose `/metrics`
  (served from `src/runtime/health.ts` via `src/runtime/metrics.ts` in `boe_app`,
  gated on a private remote address), and the `boe_backend_prod` /
  `boe_backend_dev` scrape jobs are **active, not commented out**. Seven series
  are collected, covering worker liveness and mandate staleness. What is missing
  is narrower: no request-rate, latency, status-code or auth-failure series. The
  endpoint is operational telemetry, not HTTP telemetry. Closing this needs work
  in `boe_app` — the emission side is theirs.
- **No nginx metrics.** The `nginx` target stays down until the `stub_status`
  block from `release_manager/nginx/boe-shared.conf` is installed on the host.
  No view of request volume or connection counts at the edge until then.
- **No database metrics.** Both Postgres exporters are behind compose profiles
  and not enabled, so `PostgresDown`, `PostgresConnectionsHigh` and
  `PostgresDeadlocks` are inert.
- **No dashboards.** Grafana provisioning is wired and reads
  `config/grafana/provisioning/dashboards/json/`, but no dashboard JSON ships
  yet, so a fresh Grafana starts empty. Because `allowUiUpdates: false`, a
  dashboard built in the browser and never exported is lost on the next deploy.
- **No WebSocket metrics** — the backend has no WebSocket support, so this gap is
  theoretical until it does.
- **No log aggregation.** Loki and Promtail are a later phase; use
  `docker compose logs` for now.
- **No notifications until you configure a receiver.** Alerts fire and are
  visible in Grafana and Alertmanager, but nothing is sent. See the commented
  email and Telegram examples in `config/alertmanager/alertmanager.yml`.

---

## Useful checks

```bash
# scrape target health — the fastest way to see what monitoring is blind to
curl -s http://127.0.0.1:47431/api/v1/targets | jq -r '.data.activeTargets[] | "\(.health)\t\(.labels.job)\t\(.lastError // "")"'

# currently firing alerts
curl -s http://127.0.0.1:47431/api/v1/alerts | jq -r '.data.alerts[] | "\(.labels.severity)\t\(.labels.alertname)\t\(.state)"'

# grafana health
curl -s http://127.0.0.1:47434/api/health | jq .

# certificate expiry as measured from outside
curl -s 'http://127.0.0.1:47433/probe?module=http_2xx&target=https://app.beonedge.in' | grep ssl_earliest
```

Targets showing `down` for `postgres_prod` / `postgres_dev` are expected until
the exporter profiles are enabled, and `nginx` requires the `stub_status` block
from `release_manager/nginx/boe-shared.conf` to be installed.
