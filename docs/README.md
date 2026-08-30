# BeOnEdge monitoring — documentation

This is the documentation set for the BeOnEdge monitoring stack: Prometheus,
Grafana, Alertmanager and five exporters, deployed and rolled back independently
of the application stacks.

## Status: extracted

The stack now lives here, in [`../stack/`](../stack). It was copied byte-for-byte
out of `boe_app` (`release_manager/stacks/monitor_service/`, commit `cfccf0b`) on
2026-08-30, and `stack/` is a flat mirror of what lands at
`/srv/dev_stack/BOE_APP/monitor_service/` on the VPS.

Two caveats on that:

- **The `boe_app` copy still exists.** Deleting it means editing `boe_app`'s
  release tooling, which registers `monitor_service` in `lib/stacks.sh` and
  asserts it in `verify.sh`. That is its own change, sequenced in
  [`architecture/03-extraction-boundary.md`](architecture/03-extraction-boundary.md).
  It targets a **different directory** (`monitor_service/`) than this repository
  does (`monitor/`), and it was never actually deployed — so this repository is the
  one that deploys, and the two must not both be used.
- **Three shared shell libraries are vendored** into `stack/`, because the deploy
  scripts source them from `$HERE`. Their upstream is `boe_app`. Drift is the
  known cost; see the same document.

That split was deliberate and planned. The complexity audit in `boe_app`
(`release_manager/docs/complexity-audit-2026-08-26/`) records the intent
directly:

> A monitoring deployment already exists inside this repository as
> `release_manager/stacks/monitor_service` with eight compose services. That
> contradicts the requested future boundary of a separate monitoring
> [repository] … the currently tracked `monitor_service` is an extraction
> boundary.

The compose project name was already `boe_monitor`, so the deployed stack, its
volumes and its networks were already named for this repository. Nothing needed
renaming when the code followed, and no metric history is lost.

## Changed at extraction

Three things were deliberately not carried over verbatim. Everything else,
including `stack/paths.json`, is byte-identical to `boe_app`.

1. **`GRAFANA_PORT` moved from `47430` to `47434`.** 47430 is published by
   `boe-payment-service` in the `boe_landing` stack, so Grafana could not bind it
   and would not have started. Recorded in
   [`reference/environment.md`](reference/environment.md).
2. **The stale coverage claims were corrected** in `stack/MS_GUIDE.md` and in the
   compose file header, which both still said the backend exposes no `/metrics`
   endpoint and that the application scrape jobs were commented out. Neither was
   true. Recorded in [`known-gaps.md`](known-gaps.md).
3. **Grafana got a real browser route.** The design's `monitor.beonedge.in` was
   never built and its blackbox probe would have failed forever. Replaced with a
   tailnet route — `https://beonedge-vps.tail4ea2bc.ts.net/grafana/`, aliased by
   `http://monitor.boe.app.internal/` — which gets genuine HTTPS without a public
   DNS name. This added the [`../nginx/`](../nginx) directory and requires one line
   in `boe_app`'s tailscale vhost. Recorded in
   [`architecture/02-network-exposure-and-access.md`](architecture/02-network-exposure-and-access.md).

The deploy directory is unchanged: `/srv/dev_stack/BOE_APP/monitor_service`. It
already exists on the VPS and every path in `stack/paths.json` still points at it.

## Corrections made while verifying against the running VPS

Four claims in the original documentation turned out to be wrong. They are
corrected in place, but worth listing because three of them made broken things look
healthy:

- The `nginx` target is not waiting for `stub_status` to be installed. It **is**
  installed; it binds `127.0.0.1:8080`, which no container can reach.
- The application `/metrics` scrapes do not merely need verifying — they **cannot
  connect**. Both backends publish on loopback while the targets dial the bridge
  gateway. Five of ten targets fail for this one reason.
- A `403` from `curl 127.0.0.1:47423/metrics` was documented as expected and proof
  the gate worked. The allowlist explicitly permits `127.0.0.1`, so that reasoning
  was wrong.
- The existing metric volumes would not be "picked up unchanged" — there are none.
  The stack has never been deployed.

## Reading order

| Document | Read it for |
| --- | --- |
| [`architecture/01-stack-and-components.md`](architecture/01-stack-and-components.md) | What the eight services are, the networks, the volumes, and why there is no Docker socket |
| [`architecture/02-network-exposure-and-access.md`](architecture/02-network-exposure-and-access.md) | Which ports are bound, how Grafana reaches a browser, what must never reach the internet |
| [`architecture/03-extraction-boundary.md`](architecture/03-extraction-boundary.md) | What belongs to this repository versus `boe_app`, and what still has to move |
| [`operations/deploy-and-rollback.md`](operations/deploy-and-rollback.md) | Deploying, rolling back, and why a "version" here is a configuration revision |
| [`operations/database-exporters.md`](operations/database-exporters.md) | Turning on the Postgres exporters and creating the monitoring role |
| [`operations/boe-app-changes.md`](operations/boe-app-changes.md) | The two one-line changes `boe_app` must make, and why |
| [`operations/health-checks.md`](operations/health-checks.md) | The commands that answer "is monitoring actually watching anything?" |
| [`reference/environment.md`](reference/environment.md) | Every environment variable, the port neighbourhood table, and the resolved Grafana port conflict |
| [`reference/scrape-targets.md`](reference/scrape-targets.md) | All ten scrape jobs and the current state of each |
| [`reference/alerts.md`](reference/alerts.md) | All twenty-one alert rules, their severities and their dependencies |
| [`known-gaps.md`](known-gaps.md) | What monitoring cannot see, and which older claims about that are now wrong |

## Provenance, and a warning about it

Everything here was derived by reading, on 2026-08-30:

- `release_manager/stacks/monitor_service/` in `boe_app` — the compose file,
  `.env.example`, `MS_GUIDE.md`, `ms_deploy.sh`, `ms_rollback.sh` and the whole
  `config/` tree. This is the authoritative source for what is **built**.
- `release_manager/docs/Completed/BeOnEdge Application Deployment.md` §8.4, §25–29,
  §37 and `BeOnEdge Secure Home VPS.md` §19, §42–44, §50. These are **design
  intent**, and parts were never implemented.
- The running VPS, read-only, for what is **actually true right now**.

Those three sources disagree in places. Where they do, this documentation follows
the code and the running system, and says so explicitly. Two examples worth
knowing before you trust any older monitoring note:

1. The design docs describe `MONITOR_APP_PORT`, `MONITOR_API_PORT`,
   `CADVISOR_PORT`, `NODE_EXPORTER_PORT` and `POSTGRES_EXPORTER_PORT`, plus a
   `monitor.beonedge.in` vhost. **None of the five variables exist**, and the vhost
   was never built — it has since been superseded by the tailnet route rather than
   implemented as designed. See
   [`reference/environment.md`](reference/environment.md) and
   [`architecture/02-network-exposure-and-access.md`](architecture/02-network-exposure-and-access.md).
2. `MS_GUIDE.md` stated that the backend exposes no `/metrics` endpoint and that
   the application scrape jobs are commented out. **Both were false.** Corrected
   in `stack/MS_GUIDE.md` at extraction; the reasoning is in
   [`known-gaps.md`](known-gaps.md). `boe_app`'s copy is still stale.

`stack/MS_GUIDE.md` is the operator-facing guide shipped to the VPS and is
authoritative for procedure. This set does not attempt to replace that procedure —
it explains the design and records what the stack cannot see.
