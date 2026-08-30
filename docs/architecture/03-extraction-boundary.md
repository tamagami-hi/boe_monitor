# Extraction boundary

What belongs to this repository, what stays in `boe_app`, and what has not moved.

## The principle

`boe_app` **emits** telemetry. This repository **collects, stores, visualises and
alerts on** it.

From the complexity audit in `boe_app`:

> Keep health/metrics/log/audit emission in BOE_APP, but move collection,
> dashboards, alerts, and backup operations to the separately owned monitoring
> repository.

So the boundary is not "everything with the word monitoring in it". A `/metrics`
endpoint is emission and stays in the backend. A scrape job that reads it is
collection and belongs here.

## Stays in `boe_app`, permanently

| Thing | Why |
| --- | --- |
| `/metrics` endpoint (`src/runtime/health.ts`, `src/runtime/metrics.ts`) | Emission. The application knows its own counters; nothing else can. |
| `/v1/health` and readiness endpoints | Emission. |
| The private-address gate on `/metrics` | An application-level authorisation decision. |
| `worker_heartbeats` table and the writes to it | Application state that happens to be observable. |
| Audit and structured log emission | Emission. |
| nginx `stub_status` block in `release_manager/nginx/boe-shared.conf` | Belongs to the nginx configuration that fronts the application. |

## Belongs here, and has now moved

Everything that was under `release_manager/stacks/monitor_service/` in `boe_app`
now lives under `stack/` here, copied byte-for-byte from `boe_app` commit
`cfccf0b` on 2026-08-30:

```
stack/docker-compose.monitor_service.yml      the eight-service stack
stack/.env.example                            its environment contract
stack/MS_GUIDE.md                             the on-VPS operator guide
stack/ms_deploy.sh, stack/ms_rollback.sh      VPS-native deploy and rollback
stack/paths.json                              path contract (mode 600)
stack/_boe_lib.sh                             vendored shared library
stack/_boe_deploy.sh                          vendored shared library
stack/_boe_rollback.sh                        vendored shared library
stack/config/prometheus/prometheus.yml        scrape targets
stack/config/prometheus/rules/boe-alerts.yml  alert rules
stack/config/alertmanager/alertmanager.yml    routing
stack/config/blackbox/blackbox.yml            probe modules
stack/config/grafana/provisioning/            datasources and dashboard providers
```

`stack/` is deliberately a flat mirror of what lands at
`/srv/dev_stack/BOE_APP/monitor_service/` on the VPS, not a tidier layout. The
deploy scripts resolve their siblings from `$HERE`, so rearranging the directory
breaks them.

Three entries were not in the original inventory and need explaining — see
"Vendored shared libraries".

The `boe_app` copy has **not** been deleted. See "Deleting the `boe_app` copy".

Also conceptually here, though not yet built anywhere: database backup
operations, and log aggregation (Loki, Promtail) if it happens.

## Vendored shared libraries

`stack/_boe_lib.sh`, `stack/_boe_deploy.sh` and `stack/_boe_rollback.sh` are
copies, and they are the one real cost of this extraction.

Their upstream is `boe_app/release_manager/stacks/_shared/`, where they are shared
by all three stacks. `ms_deploy.sh` and `ms_rollback.sh` source them from
`$HERE` — the stack directory itself — because `boe_app`'s `export.sh` copies them
flat into the shipped bundle (`export.sh:313-315`). Without them, deploy and
rollback cannot run at all, so they are vendored rather than referenced.

The risk is silent drift: a fix applied to `boe_app`'s copy never reaches this
one, and the two deploy paths diverge without anything failing loudly. Until those
libraries are published as a versioned artifact both repositories consume, re-sync
deliberately whenever `_shared/` changes in `boe_app`, and record the commit you
synced from. The synced commit is `cfccf0b`.

## The deploy directory

Unchanged from `boe_app`:

```
/srv/dev_stack/BOE_APP/monitor_service
```

This directory already exists on the VPS, and `stack/paths.json` is byte-identical
to `boe_app`'s copy — every path value still points at it. Nothing about the deploy
location moved during extraction.

The naming is worth one note, because "monitor_service" reads like an application
service and is not one. It is the release-tooling stack name, and it appears in four
places that are identities rather than locations:

| Name | What it keys |
| --- | --- |
| `"stack": "monitor_service"` | This stack's entry in the shared registry at `/srv/dev_stack/BOE_APP/manifest.json`, alongside `dev_release` and `prod_release`. |
| `docker-compose.monitor_service.yml` | Asserted by name in `boe_app`'s `verify.sh`. |
| `monitor_service-version.json` | The configuration-revision marker. |
| `/run/lock/boe-monitor_service.lock` | The deploy/rollback mutex, shared with `boe_app`'s copy — which is a *feature* while both copies exist, because it stops a deploy launched from either one racing the other. |

The compose project, the containers and the volumes are named `boe_monitor` /
`boe-ms-*` regardless, so the runtime identity already matches this repository.

## What the move disturbed

**Nothing, because nothing was deployed.** Checked read-only on the VPS on
2026-08-30: `/srv/dev_stack/BOE_APP/monitor_service/` exists but held only
zero-byte placeholder files dated 30 July, no `boe-ms-*` containers were running,
and no `boe_monitor_*` volumes existed. The monitoring stack has never actually
been deployed.

That corrects an assumption this document previously carried — that the existing
`prometheus_data`, `grafana_data` and `alertmanager_data` volumes would be "picked
up unchanged" with "no metric history lost". There is no volume and no history to
preserve. The first deploy from this repository will be the stack's first real
deploy.

The practical consequence is that the first deploy is a first deploy, not an
upgrade: expect an empty Grafana, an empty TSDB, and `ScrapeTargetDown` firing for
`nginx`, `postgres_prod` and `postgres_dev` until those are addressed.

**Already aligned.** The compose project name was already `boe_monitor`, so the
project, all three volumes and the `monitor` network are named for this repository
from the first deploy onward. Nothing needed renaming when the code followed.

**Settled by the move.**

1. `paths.json` moved as a contract, not regenerated by hand — it is byte-identical
   to `boe_app`'s. **Its `600` mode does not survive git**, though; see below.
2. The loopback port collision is fixed — Grafana is on `47434`. This was the one
   item worth doing before the files moved, and it is done. See
   [`../reference/environment.md`](../reference/environment.md).

**`paths.json` and mode 600.** Git records only the executable bit, so
`stack/paths.json` is stored as `100644` and lands as `644` on checkout, not `600`.
Nothing re-applies it: the deploy and rollback scripts never chmod it, and
`boe_app`'s `export.sh` only sets `+x` on the two entry scripts (`export.sh:316`).
So the `600` mode that the original file carried on the VPS has to be re-applied by
hand after shipping:

```bash
chmod 600 /srv/dev_stack/BOE_APP/monitor_service/paths.json
```

The consequence of getting this wrong is mild — `paths.json` holds filesystem
layout, not secrets — but the contract specifies `600` and a path map is still
something other local accounts have no reason to read. The executable bits *are*
preserved correctly: all five shell scripts are stored `100755`.

**Still true, and unchanged by the move.**

The two `external` networks (`boe_prod_internal`, `boe_dev_internal`) are created
by the application stacks. That dependency direction is correct and survives the
move, but it means this repository can never be deployed in isolation with the
database exporters enabled.

## Deleting the `boe_app` copy

**Not done, and deliberately left undone.** The files are still at
`release_manager/stacks/monitor_service/` in `boe_app`.

`boe_app`'s release tooling knows this stack: `release_manager/lib/stacks.sh:31`
registers `monitor_service` in `BOE_STACKS`, maps `--monitor|monitor|ms` to it,
and `verify.sh:251,268` asserts its artifacts and its deploy/rollback lock.
Deleting the directory without also removing those registrations breaks
`verify.sh`, which currently passes 108/0.

That makes removal a change to `boe_app`'s release tooling, not a file deletion,
and `boe_app` is under active work by another agent. Sequence it as its own
change, in `boe_app`, with `verify.sh` green before and after:

1. Remove `monitor_service` from `BOE_STACKS` and from the argument mapping in
   `release_manager/lib/stacks.sh`.
2. Remove the monitoring assertions from `release_manager/verify.sh`.
3. Remove the `_shared` copy step for the monitoring bundle from
   `release_manager/export.sh` if it is monitoring-specific.
4. Delete `release_manager/stacks/monitor_service/`.
5. Re-run `verify.sh` and confirm it still passes with the reduced count.

Until that lands, **this repository is the one that deploys.** `boe_app`'s copy was
never actually deployed — the VPS directory holds only zero-byte placeholders — so
there is no "currently deployed copy" to defer to.

Both copies target the *same* directory, `/srv/dev_stack/BOE_APP/monitor_service`,
and declare the same compose project (`boe_monitor`), container names (`boe-ms-*`)
and volumes. So they are not two deployments — they are two sources for one
deployment, and whichever ran last wins.

That makes the divergence the thing to watch, not the location:

| | this repository | `boe_app`'s copy |
| --- | --- | --- |
| `GRAFANA_PORT` | `47434` (binds) | `47430` (**collides with `boe-payment-service`; Grafana will not start**) |
| `MS_GUIDE.md` coverage claims | corrected | stale — claims no `/metrics` endpoint, claims scrape jobs commented out |
| everything else | identical | identical |

So deploying `boe_app`'s copy would overwrite the shipped `config/` and `.env.example`
with a Grafana port that cannot bind. The shared lock name stops the two running
*simultaneously*; it does nothing about them running *alternately* and undoing each
other. Deploy only from here, and retire `boe_app`'s copy as soon as its release
tooling can be changed.

## Sequencing

The port collision is resolved and the files are here. What remains, in order of
value rather than urgency:

1. Wire an Alertmanager receiver. Twenty-one good rules currently fire into a null
   receiver, which is the cheapest gap to close and the largest one open.
2. Ship at least one dashboard JSON, so a fresh Grafana is not empty.
3. Decide how `stack/` reaches the VPS. `boe_app`'s `export.sh` is what builds and
   ships the bundle today; this repository has no equivalent, so until one exists
   the shipping step is manual.
4. Remove the `boe_app` copy, per the steps above.
5. Resolve the shared-library vendoring into something both repositories consume.
