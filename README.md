# boe_monitor

The BeOnEdge monitoring stack: Prometheus, Grafana, Alertmanager and five
exporters, deployed and rolled back independently of the application stacks.

`boe_app` **emits** telemetry. This repository **collects, stores, visualises and
alerts on** it. A `/metrics` endpoint is emission and stays in the backend; a
scrape job that reads it is collection and lives here. That boundary is set out in
[`docs/architecture/03-extraction-boundary.md`](docs/architecture/03-extraction-boundary.md).

## Layout

```
stack/    the deployable stack — a flat mirror of the live VPS directory
nginx/    the vhost and snippet that put Grafana on the tailnet
docs/     design, operations and reference documentation
```

`stack/` mirrors `/srv/dev_stack/BOE_APP/monitor_service/` on the VPS exactly,
including the three `_boe_*.sh` libraries sitting flat beside the deploy scripts.
That is not an accident of tidiness — `ms_deploy.sh` and `ms_rollback.sh` source
their siblings from `$HERE`, so rearranging the directory breaks them.

```
stack/
├── docker-compose.monitor_service.yml   nine services, upstream images only
├── .env.example                         the environment contract
├── paths.json                           path contract (mode 600, tracked)
├── ms_deploy.sh  ms_rollback.sh         VPS-native deploy and rollback
├── MS_GUIDE.md                          the on-VPS operator guide
├── _boe_lib.sh  _boe_deploy.sh  _boe_rollback.sh    vendored from boe_app
└── config/
    ├── prometheus/prometheus.yml         12 scrape jobs
    ├── prometheus/rules/boe-alerts.yml   45 alert rules in 10 groups
    ├── alertmanager/alertmanager.yml     routing (8 receivers, all no-op)
    ├── blackbox/blackbox.yml             probe modules
    └── grafana/provisioning/             datasources + dashboard providers
```

## The nine services

| Service | Exposure | Purpose |
| --- | --- | --- |
| `grafana` | `127.0.0.1:47434` → nginx | Dashboards. The only service intended to be proxied. |
| `prometheus` | `127.0.0.1:47431` | Metrics store and rule evaluation. Loopback debugging only. |
| `alertmanager` | `127.0.0.1:47432` | Alert routing. Loopback only. |
| `blackbox_exporter` | `127.0.0.1:47433` | External HTTPS, TLS-expiry and readiness probes. |
| `node_exporter` | internal | Host CPU, memory, disk, network. |
| `cadvisor` | internal | Per-container CPU, memory, restart counts. |
| `nginx_exporter` | internal | Translates nginx `stub_status` into Prometheus format. |
| `postgres_exporter_prod` | internal, profile `with-prod-db` | Production database internals. |
| `postgres_exporter_dev` | internal, profile `with-dev-db` | Development database internals. |

Every published port binds `127.0.0.1`, never `0.0.0.0`. Grafana is the only one
that may ever be proxied; Prometheus in particular is an unauthenticated read
model of the whole estate and must never be publicly reachable.

`/var/run/docker.sock` is **not** mounted into any container and must not be —
mounting it grants that container root on the host.

## Grafana is on 47434, not 47430

This is the one behavioural change made when the stack was extracted. `47430` is
published by `boe-payment-service` in the `boe_landing` stack, so Grafana could
not bind its old default and would not have started — while the rest of the stack
came up fine, leaving Prometheus collecting with no way to look at it.

Do not move it back. Full history and the 474xx port neighbourhood table are in
[`docs/reference/environment.md`](docs/reference/environment.md).

## Deploying

This stack is **never run from this working copy.** It runs on the VPS, reached as
`ssh beonedge`, from:

```
/srv/dev_stack/BOE_APP/monitor_service
```

`stack/` is what gets shipped into that directory. Nothing here is meant to be
brought up locally — the compose file binds host ports, mounts `/` read-only for
`node_exporter` and cAdvisor, and attaches to the application stacks' networks.

The directory already exists on the VPS, but holds only zero-byte placeholders: the
stack has never actually been deployed. So the first deploy is a genuine first
deploy, not an upgrade — expect an empty Grafana and an empty metrics store.

Ship `stack/` into it flat — all of it, including the three `_boe_*.sh` libraries,
which `ms_deploy.sh` and `ms_rollback.sh` source from their own directory. Then:

```bash
ssh beonedge
cd /srv/dev_stack/BOE_APP/monitor_service
cp .env.example .env && chmod 600 .env
chmod 600 paths.json    # git cannot store 600; re-apply after shipping
chmod +x ms_deploy.sh ms_rollback.sh
$EDITOR .env            # GRAFANA_ADMIN_PASSWORD is required, no default
./ms_deploy.sh
```

There is no ship script in this repository yet — `boe_app`'s `export.sh` is what
builds and ships stack bundles today, so getting `stack/` onto the VPS is currently
a manual step. Note also that `boe_app` still carries its own copy of this stack
targeting the same directory, with the **old, unbindable `GRAFANA_PORT=47430`**.
Deploy only from here. See
[`docs/architecture/03-extraction-boundary.md`](docs/architecture/03-extraction-boundary.md).

Then reach Grafana in a browser, on the tailnet:

```
https://beonedge-vps.tail4ea2bc.ts.net/grafana/
```

or via the memorable alias, which 301-redirects there:

```
http://monitor.boe.app.internal/
```

That alias needs a hosts entry on each operator device, because MagicDNS does not
resolve `.internal`:

```
100.122.85.101 monitor.boe.app.internal
```

Both require the two nginx files in [`nginx/`](nginx) to be installed, including
**one line added to `boe_app`'s tailscale vhost** — see
[`docs/architecture/02-network-exposure-and-access.md`](docs/architecture/02-network-exposure-and-access.md).

The SSH tunnel needs no nginx at all, which makes it the fallback when the proxy
itself is what you are debugging:

```bash
ssh -L 3000:127.0.0.1:47434 beonedge
# then open http://localhost:3000
```

A "version" here is a **configuration revision**, not an image tag — every service
is a pinned upstream image, so deploy pulls rather than loading tarballs, and
rollback restores the previous compose file and `config/` tree. Full procedure in
[`docs/operations/deploy-and-rollback.md`](docs/operations/deploy-and-rollback.md).

Everything in `config/` is mounted read-only and re-shipped by every deploy. Edit
it **here**, never on the VPS; an on-VPS edit is silently overwritten by the next
deploy.

## The one check worth running

After any deploy, the question is not "is Grafana up" but "what is monitoring
blind to":

```bash
curl -s http://127.0.0.1:47431/api/v1/targets \
  | jq -r '.data.activeTargets[] | "\(.health)\t\(.labels.job)\t\(.lastError // "")"'
```

`nginx`, `postgres_prod` and `postgres_dev` are expected `down` in the shipped
configuration. More in
[`docs/operations/health-checks.md`](docs/operations/health-checks.md).

## Known state

Worth knowing before trusting any of this:

- **`nginx` metrics need one line in `boe_app`.** `stub_status` is installed and
  live, but binds `127.0.0.1:8080`, which no container can reach. Unlike the backend
  jobs this cannot be fixed here, because nginx runs on the host. Exact patch in
  [`docs/operations/boe-app-changes.md`](docs/operations/boe-app-changes.md).
- **This stack no longer starts without the dev stack.** Prometheus and blackbox
  attach to `boe_dev_internal`, which is `external`. Deliberate trade — it is what
  makes application metrics reachable at all.
- **Nothing is delivered anywhere.** All 8 Alertmanager receivers are no-ops, so
  all 45 alerts fire into a void. Cheapest gap to close.
- **One dashboard ships** — `BOE dev_release`, 17 panels. `allowUiUpdates: false`,
  so anything you build in the browser and don't export to
  `stack/config/grafana/provisioning/dashboards/json/` is lost on the next deploy.- **No HTTP-level application metrics.** The backend exposes operational telemetry
  only — worker liveness, queue backlog, mandate staleness. No request rate,
  latency or auth-failure series. Closing that needs work in `boe_app`.
- **`prod_release` is not deployed** — no `boe_prod_internal` network, no prod
  containers. Every prod-targeted job and alert is inert. Its subnet will need
  checking against the `/metrics` allowlist before it deploys.
- **The `boe_app` copy has not been deleted**, and it targets the same directory
  with the old unbindable `GRAFANA_PORT=47430`. Deploy only from here. Sequenced in
  [`docs/architecture/03-extraction-boundary.md`](docs/architecture/03-extraction-boundary.md).
- **Three shell libraries are vendored** from `boe_app` and can drift silently.
  Same document.

Full register: [`docs/known-gaps.md`](docs/known-gaps.md).

## Documentation

Start at [`docs/README.md`](docs/README.md) for the full reading order.
