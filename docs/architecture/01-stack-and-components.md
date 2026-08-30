# Stack and components

Eight services, one compose file, deployed as compose project `boe_monitor`.

Source: [`../../stack/docker-compose.monitor_service.yml`](../../stack/docker-compose.monitor_service.yml).

## Services

| Service | Exposure | Purpose |
| --- | --- | --- |
| `grafana` | `127.0.0.1:47434` → nginx `/grafana/` | Dashboards. The only service intended to be proxied. |
| `prometheus` | `127.0.0.1:47431` | Metrics store and rule evaluation. Loopback debugging only. |
| `alertmanager` | `127.0.0.1:47432` | Alert routing. Loopback only. |
| `blackbox_exporter` | `127.0.0.1:47433` | External HTTPS, TLS-expiry and readiness probes. |
| `node_exporter` | internal | Host CPU, memory, disk, network. |
| `cadvisor` | internal | Per-container CPU, memory, restart counts. |
| `postgres_exporter_prod` | internal, profile `with-prod-db` | Production database internals. |
| `postgres_exporter_dev` | internal, profile `with-dev-db` | Development database internals. |

The two Postgres exporters sit behind compose profiles so the monitoring stack can
start before the application stacks exist. They attach to an application stack's
internal network, so enabling them before that network exists fails. See
[`../operations/database-exporters.md`](../operations/database-exporters.md).

## Networks

```
monitor        ${COMPOSE_PROJECT_NAME:-boe_monitor}_monitor   owned by this stack
prod_internal  boe_prod_internal                             external
dev_internal   boe_dev_internal                              external
```

The two application networks are declared `external` rather than created here.
That is what lets the monitoring stack boot when the application stacks are
absent — compose would otherwise create empty networks and the exporters would
attach to nothing.

## Volumes

```
${COMPOSE_PROJECT_NAME:-boe_monitor}_prometheus_data
${COMPOSE_PROJECT_NAME:-boe_monitor}_grafana_data
${COMPOSE_PROJECT_NAME:-boe_monitor}_alertmanager_data
```

Named for the project, so they already carry the `boe_monitor` prefix. Metric
history, Grafana's database and Alertmanager's silences survive a redeploy;
they are the only state this stack owns.

## No Docker socket, deliberately

`/var/run/docker.sock` is **not** mounted into any container, and must not be.
Mounting it grants that container root on the host — the isolation between the
monitoring stack and the application stacks would be decorative.

The consequences are designed around:

- Container metrics come from cAdvisor reading cgroup and proc mounts read-only,
  not from the Docker API.
- Database backups are host-side systemd jobs, not container jobs.

This is recorded as §30.1 of the deployment plan in `boe_app`.

## What this stack does not own

**No images of its own.** Every service is a pinned upstream image, so
`ms_deploy.sh` pulls rather than loading tarballs. Nothing from any repository is
built into it. This is the main structural difference from the application
stacks and it is why a "version" here means something different — see
[`../operations/deploy-and-rollback.md`](../operations/deploy-and-rollback.md).

**No database.** There are no pre-deployment `pg_dump` steps, and nothing to
restore on rollback beyond configuration.

**No dashboards yet.** Grafana provisioning is wired and expects JSON at
`config/grafana/provisioning/dashboards/json/`, with `allowUiUpdates: false` so
the files stay the source of truth. That directory currently ships **no dashboard
files**, so a fresh Grafana starts empty. Because UI updates are disabled, a
dashboard built in the browser and never exported is lost on the next deploy.
