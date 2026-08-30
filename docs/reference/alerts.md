# Alert rules

Twenty-one rules in seven groups. Both counts confirmed with
`promtool check config` against `prom/prometheus:v2.55.1`. Source:
[`../../stack/config/prometheus/rules/boe-alerts.yml`](../../stack/config/prometheus/rules/boe-alerts.yml).

The nine headings below are a reading order, not the file's structure. The YAML
declares seven groups: `boe-host` covers both "Disk" and "Host" below, and
`boe-workers` covers both "Workers" and "Mandates". Group names matter when you
silence or route by group, so use these when you do:
`boe-availability`, `boe-tls`, `boe-containers`, `boe-host`, `boe-database`,
`boe-workers`, `boe-monitoring`.

**Nothing is delivered anywhere yet.** Alertmanager ships with a null receiver, so
alerts fire and are visible in Prometheus, Alertmanager and Grafana, and are then
dropped. Configure a receiver before relying on any of this — see the bottom of
this document.

## Endpoint availability

| Alert | Severity | Depends on |
| --- | --- | --- |
| `ProductionEndpointDown` | critical | blackbox |
| `ProductionBackendNotReady` | critical | blackbox |
| `DevelopmentEndpointDown` | warning | blackbox |

Production is critical, development is a warning. Correct asymmetry.

**Both endpoint rules were narrowed on 2026-08-30.** They originally matched
`https://(app|admin).beonedge.in` and `https://dev-(app|admin).beonedge.in`, but
`admin.beonedge.in` and `dev-admin.beonedge.in` have no DNS record and are not
meant to — `boe_app`'s `admin.tailscale.conf` states there is no public admin
domain, the console lives only on the tailnet MagicDNS name.

The effect on the first deploy was immediate: `ProductionEndpointDown` fired
**critical, permanently**, on a hostname that can never resolve. A critical alert
with no possible resolution is how a team learns to ignore critical alerts, so the
regexes now match only the hosts that exist.

## Certificates

| Alert | Severity | Depends on |
| --- | --- | --- |
| `CertificateExpiringSoon` | warning | blackbox |
| `CertificateExpiringCritical` | critical | blackbox |

Measured externally, so this catches a certificate that renewed on disk but was
never reloaded by nginx — the failure a filesystem check misses.

## Containers

| Alert | Severity | Depends on |
| --- | --- | --- |
| `ContainerRestartLoop` | critical | cAdvisor |
| `ContainerHighMemory` | warning | cAdvisor |

From cAdvisor's read-only cgroup and proc mounts, not the Docker API — there is no
Docker socket. See
[`../architecture/01-stack-and-components.md`](../architecture/01-stack-and-components.md).

## Disk

| Alert | Severity | Depends on |
| --- | --- | --- |
| `DiskSpaceLow` | warning | node_exporter |
| `DiskSpaceCritical` | critical | node_exporter |
| `BackupDiskMissing` | critical | node_exporter |

`BackupDiskMissing` is the one to respect. A missing backup volume is silent by
nature: nothing fails until you need to restore.

## Host

| Alert | Severity | Depends on |
| --- | --- | --- |
| `HostHighCPU` | warning | node_exporter |
| `HostMemoryPressure` | warning | node_exporter |

## Database

| Alert | Severity | Depends on |
| --- | --- | --- |
| `PostgresDown` | critical | Postgres exporters |
| `PostgresConnectionsHigh` | warning | Postgres exporters |
| `PostgresDeadlocks` | warning | Postgres exporters |

**All three are inert until the exporter profiles are enabled.** See
[`../operations/database-exporters.md`](../operations/database-exporters.md).

## Workers

| Alert | Severity | Series |
| --- | --- | --- |
| `WorkerPassStale` | critical | `boe_worker_last_success_timestamp_seconds` |
| `WorkerPassFailed` | critical | `boe_worker_last_success` |

These consume backend application metrics. Contrary to older notes, the series
exist and the scrape jobs are active — see
[`scrape-targets.md`](scrape-targets.md).

`WorkerPassStale` is the highest-value alert in the set. A payment reconciliation
worker that stops passing is invisible to every other check here: the container is
up, the host is healthy, endpoints answer, and payments quietly stop settling.

Note the interaction with the reconciliation cadence in `boe_app`: the payment
worker now sleeps to an idle ceiling when nothing is in flight and polls fast when
an order is live. `WorkerPassStale`'s threshold must sit above the idle ceiling
or it will fire on a healthy idle worker. **UNVERIFIED** — the threshold was not
read against the current idle interval.

## Mandates

| Alert | Severity | Series |
| --- | --- | --- |
| `MandateSetupStale` | warning | `boe_mandate_setup_stale_count` |
| `MandateCollectionStale` | warning | `boe_mandate_collection_stale_count` |
| `MandateCancelEscalation` | warning | `boe_mandate_cancel_reconciliation_required_count` |

**Correction: AutoPay is enabled, not disabled.** This section previously said
"AutoPay is currently disabled in the deployed dev stack
(`PHONEPE_AUTOPAY_ENABLED=false`), so these should stay quiet. If one fires while
AutoPay is off, that is itself the finding." Checked on the VPS on 2026-08-30:
`PHONEPE_AUTOPAY_ENABLED=true` in `dev_release/.env`. AutoPay is live in dev, so
these three alerts are load-bearing rather than expected-quiet.

**`MandateSetupStale` fired on the first deploy, and it is a true positive.**
`boe_mandate_setup_stale_count` is `1` — one mandate setup attempt has not been
reconciled inside the 24-hour window the backend uses. The other two counts are
`0`. This is a real application condition in the dev stack, not a monitoring
artefact, and it is the first thing this stack found.

## Meta

| Alert | Severity | Depends on |
| --- | --- | --- |
| `ScrapeTargetDown` | warning | Prometheus itself |

Monitoring watching its own blind spots. Expect it to fire for `nginx`,
`postgres_prod` and `postgres_dev` in the current configuration, which makes it
noisy until those are resolved — worth silencing per-target rather than disabling
the rule.

## Configuring a receiver

`config/alertmanager/alertmanager.yml` routes everything to `null-receiver` and
carries commented email and Telegram examples. Wire a real receiver, point
`route.receiver` at it, and put any secret in `monitor_service/.env` rather than
in the shipped config.

Until then, treat every alert above as a dashboard indicator, not a notification.
