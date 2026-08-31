# Stack and components

Nine services, one compose file, deployed as compose project `boe_monitor`.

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
| `nginx_exporter` | internal | Translates nginx `stub_status` into Prometheus format. |
| `postgres_exporter_prod` | internal, profile `with-prod-db` | Production database internals. |
| `postgres_exporter_dev` | internal, profile `with-dev-db` | Development database internals. |

The two Postgres exporters sit behind compose profiles so they can be enabled
independently of the rest.

**The monitoring stack can no longer start without the dev stack.** Prometheus and
the blackbox exporter attach to `boe_dev_internal`, which is declared `external`,
so `docker compose up` fails if that network does not exist. This is a deliberate
change from the original design, which could boot standalone.

The reason: the previous design reached application targets through the docker
bridge gateway, and that could never work — the backends publish on `127.0.0.1`
and a container cannot reach host loopback. Reaching them by container name is what
makes application metrics possible at all, and it also puts the source address
inside the backend's `/metrics` allowlist. Standalone boot was traded for
collecting the metrics the stack exists to collect. See
[`../reference/scrape-targets.md`](../reference/scrape-targets.md).

## Networks

```
monitor        ${COMPOSE_PROJECT_NAME:-boe_monitor}_monitor   owned by this stack
prod_internal  boe_prod_internal                             external
dev_internal   boe_dev_internal                              external
```

The two application networks are declared `external` rather than created here,
because the application stacks own them. Prometheus and the blackbox exporter
attach to `dev_internal` so they can reach application targets by container name;
the Postgres exporters attach to whichever they monitor.

That dependency direction is correct — monitoring depends on the thing it watches —
but it does mean `boe_dev_internal` must exist before this stack will start. See
[`../operations/database-exporters.md`](../operations/database-exporters.md) for the
profile-gated exporters, which additionally need `boe_prod_internal`.

## Volumes

```
${COMPOSE_PROJECT_NAME:-boe_monitor}_prometheus_data
${COMPOSE_PROJECT_NAME:-boe_monitor}_grafana_data
${COMPOSE_PROJECT_NAME:-boe_monitor}_alertmanager_data
```

Named for the project, so they already carry the `boe_monitor` prefix. Metric
history, Grafana's database and Alertmanager's silences survive a redeploy;
they are the only state this stack owns.

## The Docker socket, and an important correction

The original design note in `boe_app` said `/var/run/docker.sock` is **not** mounted
into any container, and must not be, because mounting it grants that container root
on the host. The intent is right and worth keeping. **The claim is not accurate as
built.**

cAdvisor mounts `/var/run:ro`, and that directory *contains* `docker.sock`. The
read-only flag does not prevent socket communication — verified on the VPS, where
cAdvisor connected to the daemon and received a reply (the Docker API-version error
that caused the outage described in
[`../known-gaps.md`](../known-gaps.md) came *from the daemon*). So cAdvisor does have
Docker API access.

That access is also load-bearing: without it cAdvisor cannot map cgroup paths to
container names, emits no `name` label, and every container metric is dropped. So
this is not a mount that can simply be removed — container metrics depend on it.

What remains true and worth preserving:

- No container mounts the socket *path* directly, and none should.
- Container metrics come from cgroup and proc reads, not from Docker API queries for
  statistics — the API is used for identity resolution.
- Database backups are host-side systemd jobs, not container jobs.

If tightening this matters, the options are a socket proxy exposing only the
container-list endpoint, or accepting cgroup-only metrics without container names.
Both are real tradeoffs, not cleanups. Recorded as §30.1 of the deployment plan in
`boe_app`, which should be updated to match what is actually deployed.

## What this stack does not own

**No images of its own.** Every service is a pinned upstream image, so
`ms_deploy.sh` pulls rather than loading tarballs. Nothing from any repository is
built into it. This is the main structural difference from the application
stacks and it is why a "version" here means something different — see
[`../operations/deploy-and-rollback.md`](../operations/deploy-and-rollback.md).

**No database.** There are no pre-deployment `pg_dump` steps, and nothing to
restore on rollback beyond configuration.

**Dashboards.** Grafana provisioning is wired and reads JSON from
`config/grafana/provisioning/dashboards/json/`, with `allowUiUpdates: false` so
the files stay the source of truth. `boe-dev-release.json` ships there — 17 panels
covering the dev stack's workers, mandates, containers and edge reachability.
Because UI updates are disabled, a dashboard built in the browser and never
exported to that directory is still lost on the next deploy.
