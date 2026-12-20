# BeOnEdge Monitoring

[![PromQL](https://img.shields.io/badge/PromQL-E6522C?style=flat-square&logo=prometheus&logoColor=white)](stack/config/prometheus/rules/boe-alerts.yml)
[![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white)](stack/docker-compose.monitor_service.yml)
[![Bash](https://img.shields.io/badge/Bash-41633D?style=flat-square&logo=gnubash&logoColor=white)](stack/ms_deploy.sh)
[![JSON](https://img.shields.io/badge/JSON-323232?style=flat-square&logo=json&logoColor=white)](stack/config/grafana/provisioning/dashboards/json/boe-dev-release.json)

[![Prometheus 2.55.1](https://img.shields.io/badge/Prometheus-2.55.1-E6522C?style=flat-square&logo=prometheus&logoColor=white)](stack/config/prometheus/prometheus.yml)
[![Grafana 11.4.0](https://img.shields.io/badge/Grafana-11.4.0-F46800?style=flat-square&logo=grafana&logoColor=white)](stack/config/grafana/provisioning/)
[![Alertmanager 0.27.0](https://img.shields.io/badge/Alertmanager-0.27.0-BA492E?style=flat-square)](stack/config/alertmanager/alertmanager.yml)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](stack/docker-compose.monitor_service.yml)

Infrastructure and application monitoring for [BeOnEdge](https://github.com/tamagami-hi/boe_app). The application publishes metrics. This repository defines how Prometheus collects them, which conditions trigger alerts and what operators see in Grafana. Monitoring can be deployed and rolled back independently of the application.

[Architecture](#architecture) · [Alert rules](stack/config/prometheus/rules/boe-alerts.yml) · [Run the tests](#test-the-alert-rules) · [Operations guide](docs/operations/health-checks.md)

| Scrape jobs | Alert rules | Rule groups | Test scenarios | Dashboard panels |
| ---: | ---: | ---: | ---: | ---: |
| 12 | 45 | 10 | 19 | 14 |

These counts describe the checked-in configuration. Some targets are optional or planned. **The eight Alertmanager receivers have no delivery integrations configured.** Rules can fire without anyone receiving a notification. See [receiver configuration](docs/operations/alert-receivers.md).

## What it watches

| Target | How it is read | Example alerts |
| --- | --- | --- |
| Application backend and workers | The backend's `/metrics` endpoint | A worker pass is overdue or failed |
| Public app addresses | HTTPS probes | Endpoint down, certificate about to expire |
| Backend readiness | Readiness probes on the internal network | Backend running but not ready |
| NGINX | `stub_status` through its exporter | Exporter cannot reach NGINX |
| PostgreSQL | One optional exporter per environment | Database down, too many connections, deadlocks |
| Containers | cAdvisor | Restart loops, expected containers missing |
| Host | Node Exporter | Low disk space, high CPU, memory pressure |
| The monitoring stack itself | Metrics from Prometheus, Grafana and Alertmanager | Service down, configuration reload failed |

## When the backend is up but the metrics disappear

A successful scrape tells you that Prometheus could read the endpoint. It cannot tell you whether a release accidentally removed the worker metrics. If those series disappear, a rule looking for an overdue worker can go silent just when it matters most.

The `BackendUpButNoApplicationMetrics` rule checks for this failure separately:

```promql
up{job=~"boe_backend_.*",deploy_state="expected"} == 1
  unless on(environment)
count by (environment) (boe_worker_last_success)
```

The left side selects reachable backends expected to be running. The right side identifies environments reporting a worker series. The difference is a set of successful scrapes with missing worker telemetry. If the condition persists for 15 minutes, the rule fires at critical severity.

| Observation | What to investigate | Relevant alert |
| --- | --- | --- |
| An expected scrape fails | Target availability and connectivity | `ScrapeTargetDown` |
| Scrapes succeed but worker series disappear | Application instrumentation or metric names | `BackendUpButNoApplicationMetrics` |
| Worker timestamps stop advancing | Whether the worker is still completing work | `WorkerPassStale` |

The missing-series check operates **per environment**. One reporting worker can satisfy it. The [rule tests](stack/config/prometheus/tests/boe-alerts.test.yml) are a useful starting point for understanding which failures the rules distinguish.

## Architecture

```mermaid
flowchart TD
    A[Application metrics] --> P[Prometheus]
    H[Host and container exporters] --> P
    X[HTTP and TLS probes] --> P
    D[NGINX and database exporters] --> P
    P -->|Query results| G[Grafana]
    P -->|Firing alerts| M[Alertmanager]
    M --> R[Receiver routes]
    R -.->|Requires configuration| N[Notification destination]
```

[Prometheus](stack/config/prometheus/prometheus.yml) defaults to a 30-second scrape interval and a 30-second evaluation interval. [Alertmanager](stack/config/alertmanager/alertmanager.yml) groups related alerts by name, environment and component. Individual routes can override the default notification timing.

### What the nine services do

The [Compose file](stack/docker-compose.monitor_service.yml) defines three monitoring services and six exporter instances. Development and production each have a separate PostgreSQL exporter, giving five distinct exporter types.

| Service | Signals or responsibility |
| --- | --- |
| Prometheus | Time-series storage, scrape health and rule evaluation |
| Grafana | Provisioned dashboards backed by Prometheus |
| Alertmanager | Grouping, routing and repeat intervals |
| Node Exporter | Host CPU, memory, disk and network activity |
| cAdvisor | Container resource usage and lifecycle signals |
| Blackbox Exporter | HTTPS reachability, certificate expiry and readiness checks |
| NGINX Prometheus Exporter | Metrics from NGINX `stub_status` |
| PostgreSQL Exporter × 2 | Optional database metrics, enabled separately per environment |

### Monitoring the monitors

The [alert catalogue](docs/reference/alerts.md) covers availability, certificates, containers, host resources, databases, workers and application workflows. It also checks the monitoring stack itself. For example, a running cAdvisor process can stop returning container metrics, and Prometheus can continue serving queries after a configuration reload fails.

The [Grafana dashboard](stack/config/grafana/provisioning/dashboards/json/boe-dev-release.json) is versioned as JSON. Persist dashboard changes in the repository so the next deployment reproduces them. See [dashboard provisioning](stack/config/grafana/provisioning/dashboards/boe.yml).

## Test the alert rules

Run both checks from the repository root with Docker. They use the Prometheus version pinned in Compose, mount only the rule configuration read-only and require no live targets or database credentials. Docker may need to fetch the image on first use.

```bash
docker run --rm --network none \
  -v "$PWD/stack/config/prometheus:/etc/prometheus:ro" \
  --entrypoint promtool prom/prometheus:v2.55.1 \
  check rules /etc/prometheus/rules/boe-alerts.yml

docker run --rm --network none \
  -v "$PWD/stack/config/prometheus:/etc/prometheus:ro" \
  --entrypoint promtool prom/prometheus:v2.55.1 \
  test rules /etc/prometheus/tests/boe-alerts.test.yml
```

The first command validates rule definitions. The second evaluates [synthetic time series](stack/config/prometheus/tests/boe-alerts.test.yml) and compares the resulting alerts with expected outcomes. Cases include missing metrics, stale workers, container restarts and targets deliberately marked as absent. Passing these checks does not verify live scrapes or notification delivery.

## Deployment and rollback

This stack depends on an existing application network. Review the [environment contract](docs/reference/environment.md) and [deployment guide](docs/operations/deploy-and-rollback.md) before running it. Keep the scripts in [stack/](stack/) together because deployment and rollback load helper libraries from the same directory.

1. **Check prerequisites.** Confirm which environments exist and which [scrape targets](docs/reference/scrape-targets.md) should be active. Database exporters are opt-in.
2. **Deploy independently.** The [deployment script](stack/ms_deploy.sh) checks Grafana health. The [rollback script](stack/ms_rollback.sh) restores the previous Compose and configuration files.
3. **Verify coverage.** Follow the [health checks](docs/operations/health-checks.md) to compare expected targets with successful scrapes. Check that application series are present and test notification delivery separately.

Only Grafana is intended for proxy access. Keep the other published services on loopback and the Docker socket out of containers. See the [network design](docs/architecture/02-network-exposure-and-access.md).

## Coverage limits

- The backend exposes operational signals such as worker activity and backlog. Request latency and HTTP error rates require additional application instrumentation.
- The NGINX exporter depends on a status endpoint reachable from the exporter network. See the [application-side prerequisite](docs/operations/boe-app-changes.md).
- A configured scrape job does not establish that its target is deployed. Consult the [known gaps](docs/known-gaps.md) before interpreting missing data.

[Documentation index](docs/README.md) · [Application and monitoring responsibilities](docs/architecture/03-extraction-boundary.md) · [Database exporters](docs/operations/database-exporters.md)
