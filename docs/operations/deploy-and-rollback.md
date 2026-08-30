# Deploy and rollback

The monitoring stack deploys and rolls back **independently** of the two
application stacks, and must keep running through an application deploy or
rollback. It has its own lock, compose project and networks.

Scripts are VPS-native and live beside the stack. In this repository that is
[`../../stack/`](../../stack); on the VPS it is:

```
/srv/dev_stack/BOE_APP/monitor_service/
```

## A "version" here is a configuration revision

This is the difference that catches people. The application stacks ship image
tarballs and a version is an image tag. This stack ships **no images** — every
service is a pinned upstream image, so deploy *pulls*.

So a monitoring version is the compose file plus the `config/` tree. Rollback
restores the previous compose file and `config/`, then re-pulls that revision's
pinned tags. If a rollback appears to change nothing, it is because the only
thing that changed was configuration, which is exactly what it is supposed to
restore.

There is also no database, so there are no pre-deployment `pg_dump` steps and
nothing to restore beyond configuration.

## First-time setup

Everything below runs on the VPS (`ssh beonedge`), never from a working copy.

The stack directory already exists at `/srv/dev_stack/BOE_APP/monitor_service`, but
holds only zero-byte placeholders — the stack has never been deployed. Ship `stack/`
into it first. Ship all of it, flat: `ms_deploy.sh` and `ms_rollback.sh` source their
three `_boe_*.sh` siblings from `$HERE`, so a partial copy will not run.

```bash
cd /srv/dev_stack/BOE_APP/monitor_service
cp .env.example .env
chmod 600 .env
chmod 600 paths.json   # git cannot store 600; re-apply it after shipping
chmod +x ms_deploy.sh ms_rollback.sh
$EDITOR .env      # GRAFANA_ADMIN_PASSWORD is required
```

`GRAFANA_ADMIN_PASSWORD` has no default and the stack will not come up usefully
without it. `GRAFANA_PORT` defaults to `47434`, which is free — it was moved off
`47430` to clear a collision with `boe-payment-service`, so do not set it back.
The port neighbourhood is tabulated in
[`../reference/environment.md`](../reference/environment.md).

## Deploy

```bash
./ms_deploy.sh
```

Then reach Grafana on the tailnet:

```
https://beonedge-vps.tail4ea2bc.ts.net/grafana/
```

or via the alias `http://monitor.boe.app.internal/`, which 301-redirects there.
Both need the two nginx files in [`../../nginx/`](../../nginx) installed, plus one
line added to `boe_app`'s tailscale vhost — see
[`../architecture/02-network-exposure-and-access.md`](../architecture/02-network-exposure-and-access.md).

The SSH tunnel bypasses nginx entirely, so it still works when the proxy is what
you are debugging:

```bash
ssh -L 3000:127.0.0.1:47434 beonedge
# then open http://localhost:3000
```

## Roll back

```bash
./ms_rollback.sh --list
./ms_rollback.sh --latest
```

Always `--list` first. The list is what tells you which configuration revisions
exist to go back to.

## Configuration is shipped, not edited in place

Everything in `config/` is mounted read-only and re-shipped by every deploy:

```
config/
├── prometheus/prometheus.yml          scrape targets
├── prometheus/rules/boe-alerts.yml    alert rules
├── alertmanager/alertmanager.yml      routing (ships with a null receiver)
├── blackbox/blackbox.yml              probe modules
└── grafana/provisioning/              datasources + dashboard providers
```

Edit these **in the repository**, never on the VPS — an on-VPS edit is silently
overwritten by the next deploy.

The same trap applies to Grafana dashboards. Provisioning sets
`allowUiUpdates: false`, so a dashboard built in the browser and not exported to
`config/grafana/provisioning/dashboards/json/` is lost on the next deploy.

Prometheus can reload rules and targets without a restart:

```bash
curl -X POST http://127.0.0.1:47431/-/reload
```

## Ordering against the application stacks

The monitoring stack may be deployed first and should survive application
deploys. The one ordering constraint runs the other way: the Postgres exporters
attach to an application stack's internal network, so enable those profiles only
after that stack exists. See
[`database-exporters.md`](database-exporters.md).
