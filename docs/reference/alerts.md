# Alert rules

**45 rules, 39 distinct alert names, 10 groups.** Counts confirmed with
`promtool check rules`, and every rule's input metric checked against the live
scrape estate. Source:
[`../../stack/config/prometheus/rules/boe-alerts.yml`](../../stack/config/prometheus/rules/boe-alerts.yml).

Behaviour is asserted by 19 unit tests in
[`../../stack/config/prometheus/tests/boe-alerts.test.yml`](../../stack/config/prometheus/tests/boe-alerts.test.yml).
Run them with `promtool test rules`; a rule that parses is not a rule that works.

**Nothing is delivered anywhere yet.** All eight receivers are no-ops pending
credentials. Alerts fire, route correctly and are visible in Alertmanager and
Grafana. See [`../operations/alert-receivers.md`](../operations/alert-receivers.md).

## How to read the severity column

Severity is a function of `environment`, which is attached at scrape time:

| `environment` | warning | critical |
| --- | --- | --- |
| `prod` | degraded operation | service, data, payment or database failure |
| `dev` | everything | never — dev cannot page on its own |
| `infra` | degraded shared infrastructure | host-wide or monitoring-pipeline failure, because it blinds both environments |
| `landing` | observed, never alerted — the `boe_landing` stack is not ours | — |

Several alert names appear **twice**, once per environment, with different
severity and `for:` duration. That is deliberate, not duplication: it is the only
way to make the same condition page in prod and merely log in dev while keeping one
alertname for routing and grouping.

## Status legend

| | |
| --- | --- |
| **active** | input metric present; currently quiet because the system is healthy |
| **planned** | input absent because the service is intentionally not deployed. Becomes active when `deploy_state` flips to `expected` |
| **inert** | loaded and correct but cannot currently produce output, for a stated reason |

A quiet rule is not a broken rule.

## Endpoint availability — `boe-availability`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `ProductionEndpointDown` | prod | critical | 3m | planned |
| `ProductionBackendNotReady` | prod | critical | 2m | planned |
| `DevelopmentEndpointDown` | dev | warning | 15m | active |
| `DevelopmentBackendNotReady` | dev | warning | 10m | active |

The two production rules match `deploy_state="expected"` and prod is currently
`planned`, so they cannot fire yet — correctly, since prod is not deployed. They
previously fired critical permanently against a non-existent stack.

`DevelopmentBackendNotReady` was added because dev had endpoint coverage but no
readiness coverage: a dev backend answering HTTP while failing its database check
was invisible.

## Certificates — `boe-tls`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `CertificateExpiringSoon` | inherited | warning | 1h | active |
| `CertificateExpiringCritical` | prod | critical | 30m | active |

Measured externally, so this catches a certificate that renewed on disk but was
never reloaded by nginx — the failure a filesystem check misses. Critical is
scoped to prod; a dev certificate inside 7 days is still covered by the warning and
does not justify waking anyone.

Active even though prod's *app* is planned: `app.beonedge.in` has a real
certificate regardless of whether the backend behind it is running.

## Containers — `boe-containers`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `ContainerRestartLoop` | prod | critical | 5m | planned |
| `ContainerRestartLoop` | dev | warning | 5m | active |
| `MonitoringContainerRestartLoop` | infra | warning | 10m | active |
| `ContainerHighMemory` | prod | warning | 10m | inert |
| `ContainerHighMemory` | dev | warning | 10m | inert |
| `ContainerAbsent` | prod | critical | 15m | planned |
| `ContainerAbsent` | dev | warning | 15m | active |

**Workers are no longer excluded.** The rule previously carried
`name!~".*worker.*"` with the comment that workers "exit and restart by design".
Checked against the running stack: all four dev workers report `RestartCount=0`
with five days of uptime. The exclusion was a blind spot over the four processes
that move money.

**Monitoring's own containers are separated into `infra`.** Under the previous
`name=~"boe.*"` match, restarting Grafana counted toward a *critical* alert —
observed at 2 restarts in 6h against a threshold of >3 in 15m.

`ContainerHighMemory` is **inert for a good reason**: no BOE container sets a
memory limit, so `container_spec_memory_limit_bytes` is `0` everywhere. The rule
filters the denominator with `> 0`, which is load-bearing — without it the division
yields `+Inf`, satisfies `> 0.9`, and fires for every container at once. It becomes
active by itself if limits are ever set.

`ContainerAbsent` catches a container that died and was **not** restarted, which no
restart-rate rule can see — `changes()` over a vanished series returns nothing. It
is derived from observed state an hour ago rather than a hard-coded list, so it
needs no maintenance. Inhibited by `CadvisorNoContainerMetrics`, because if cAdvisor
breaks every container vanishes at once.

## Host — `boe-host`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `DiskSpaceLow` | infra | warning | 10m | active |
| `DiskSpaceCritical` | infra | critical | 5m | active |
| `BackupDiskMissing` | infra | critical | 5m | active |
| `HostHighCPU` | infra | warning | 20m | active |
| `HostMemoryPressure` | infra | warning | 15m | active |

Critical rather than warning because a full disk takes down dev, prod and
monitoring together. All three watched mountpoints (`/`, `/srv/dev_stack`,
`/srv/backup`) are confirmed present in `node_filesystem_*`.

`BackupDiskMissing` is the one to respect. An unmounted backup disk is silent by
nature: writes land on the root filesystem and vanish on remount. The deploy
scripts refuse to run in that state, so this alert explains why deploys fail.

## Database — `boe-database`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `PostgresDown` | prod | critical | 2m | planned |
| `PostgresDown` | dev | warning | 5m | planned |
| `PostgresConnectionsHigh` | inherited | warning | 10m | planned |
| `PostgresDeadlocks` | inherited | warning | 1m | planned |

All four are planned, not dead: `pg_up`, `pg_stat_activity_count`,
`pg_settings_max_connections` and `pg_stat_database_deadlocks` are absent because
both exporter profiles are disabled. Enabling a profile makes them live with no rule
change. See [`../operations/database-exporters.md`](../operations/database-exporters.md).

## Workers — `boe-workers`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `WorkerPassStale` | prod | critical | 2m | planned |
| `WorkerPassStale` | dev | warning | 5m | active |
| `WorkerPassFailed` | prod | critical | 1m | planned |
| `WorkerPassFailed` | dev | warning | 5m | active |

`WorkerPassStale` is the highest-value alert in the file. A reconciliation worker
that stops passing is invisible to every other check: the container is up, the host
is healthy, endpoints answer, and payments quietly stop settling.

**The 300s threshold is verified, not assumed.** Earlier notes flagged a risk that
the payment worker's idle ceiling might exceed it. Measured over 20h of real data,
worst observed staleness per worker was `email_dispatch` 29s,
`payment_reconciliation` 37s, `mandate_collection` 79s, `sip_schedule` 79s. Nothing
came within 3.8x of the threshold and it was never crossed.

## Mandates — `boe-mandates`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `MandateSetupStale` | inherited | warning | 15m | active |
| `MandateCollectionStale` | inherited | warning | 15m | active |
| `MandateCancelEscalation` | inherited | warning | 10m | active |

**AutoPay is enabled in dev** (`PHONEPE_AUTOPAY_ENABLED=true`), contrary to older
notes, so these are load-bearing rather than expected-quiet.

Any non-zero value means an operation has not been reconciled inside the backend's
24h window. Warning rather than critical even in prod: the condition is
reconciliation lag over hours, not an outage — it needs attention that day, not that
minute.

`MandateSetupStale` fired on the first day of operation, was a true positive, and
cleared on its own when the mandate reconciled. That also proved the resolve path
works. It is deliberately not suppressed.

## Monitoring integrity — `boe-monitoring-integrity`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `CadvisorNoContainerMetrics` | infra | critical | 10m | active |
| `BackendUpButNoApplicationMetrics` | inherited | critical | 15m | active |
| `NginxExporterCannotReachNginx` | infra | warning | 10m | active |
| `NodeExporterNoFilesystemMetrics` | infra | critical | 10m | active |
| `PostgresExporterNoMetrics` | inherited | critical | 10m | planned |

**This group exists because the failure already happened.** cAdvisor v0.49 answered
every scrape for a day while producing zero container metrics: `up == 1` throughout,
every dashboard green, every container alert silently blind. "Scrape succeeded" and
"useful data arrived" are different claims, and only the second one matters.

Each rule asserts that data actually arrived. They are critical regardless of
environment, because a blind pipeline makes every other alert in this file
unreliable.

`CadvisorNoContainerMetrics` uses `or vector(0)` deliberately: `count()` over an
empty selector returns no series at all, so a bare `count(...) == 0` can never
match. `vector(0)` supplies the zero that makes absence expressible. Its unit test
covers both the positive case and the case where cAdvisor is merely down, which
`ScrapeTargetDown` already reports.

`NginxExporterCannotReachNginx` reads `nginx_up`, the exporter's own verdict on
whether it could read `stub_status` — the exporter's scrape can succeed while that
is 0.

## Self-monitoring — `boe-self-monitoring`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `Watchdog` | infra | none | — | **always firing, by design** |
| `AlertmanagerDown` | infra | critical | 5m | active |
| `GrafanaDown` | infra | warning | 10m | active |
| `PrometheusRuleEvaluationFailing` | infra | critical | 5m | active |
| `PrometheusConfigReloadFailed` | infra | critical | 5m | active |
| `AlertmanagerConfigReloadFailed` | infra | critical | 5m | active |
| `AlertmanagerNotificationsFailing` | infra | critical | 5m | active |
| `PrometheusNotificationsDropped` | infra | critical | 5m | active |
| `PrometheusTSDBWALCorruption` | infra | warning | — | active |

`Watchdog` is a **dead-man switch**. It fires permanently and routes to the
`watchdog` receiver every 60 seconds. Its steady arrival is the proof of life; its
*absence* is the signal. Prometheus cannot alert on its own death — a dead Prometheus
evaluates nothing — so this is the only mechanism that can cover total failure, and
it requires something outside the host to watch for silence.

**That external half is not configured.** Until a heartbeat URL exists, complete VPS
or Prometheus failure is not externally detectable. Every other failure mode here is.

`GrafanaDown` is a warning, not critical: collection and alerting continue, only the
dashboards are unavailable.

`PrometheusConfigReloadFailed` matters more than it looks. A failed reload leaves
Prometheus running the last good config, so a shipped change silently has no effect
and the deploy still looks successful.

## Meta — `boe-monitoring`

| Alert | Env | Severity | `for` | Status |
| --- | --- | --- | --- | --- |
| `ScrapeTargetDown` | inherited | warning | 10m | active |
| `ScrapeTargetPlannedAbsent` | inherited | info | 1h | **firing ×3** |

These two implement the `deploy_state` contract. `ScrapeTargetDown` considers only
`deploy_state="expected"`, which is what stopped three intentionally-absent targets
producing permanent false incidents. `ScrapeTargetPlannedAbsent` reports those same
targets at `info`, which routes to a non-notifying receiver — so "not deployed yet"
stays visible without paging.

Neither carries an explicit `environment` label; both inherit it from `up{}`.
Verified, because a rule that failed to inherit one would route to the
`default-unrouted` catch-all and never notify.

## Inhibition

Eight rules, so one underlying failure produces one notification rather than one per
symptom. Full list in
[`../../stack/config/alertmanager/alertmanager.yml`](../../stack/config/alertmanager/alertmanager.yml).

The two that carry the most weight:

- `CadvisorNoContainerMetrics` suppresses everything with `component="container"`.
  Without it, one exporter fault produces an alert per container and buries its own
  cause.
- `BackendUpButNoApplicationMetrics` suppresses `worker` and `mandate` alerts in the
  same environment, because those are meaningless rather than resolved while no
  worker series exist.

## Configuring a receiver

`config/alertmanager/alertmanager.yml` routes to eight no-op receivers with real
notifier configuration commented beneath each. Routing, grouping, timing, severity
and inhibition are all live and provable with
`amtool config routes test`; only delivery is pending.

Put any secret in `monitor_service/.env` or a `*_file` reference, never in the
shipped config — it is tracked in git. See
[`../operations/alert-receivers.md`](../operations/alert-receivers.md).
