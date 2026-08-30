# Database exporters

Both Postgres exporters are behind compose profiles, so the monitoring stack can
start before the application stacks exist:

| Service | Profile | Network it attaches to |
| --- | --- | --- |
| `postgres_exporter_prod` | `with-prod-db` | `boe_prod_internal` |
| `postgres_exporter_dev` | `with-dev-db` | `boe_dev_internal` |

Enable a profile only **after** the corresponding application stack is up. Those
networks are declared `external` and are created by the application stacks; the
exporter has nothing to attach to otherwise.

## Create a monitoring-only role first

Never reuse the application database user. The exporter needs to read statistics,
not data.

```sql
CREATE USER boe_monitor WITH PASSWORD '<strong>';
GRANT pg_monitor TO boe_monitor;
```

`pg_monitor` is a built-in role that grants exactly the statistics-view access an
exporter needs and nothing more.

Applied against the production database:

```bash
docker exec -i boe-postgres psql -U boe_app -d boe_app <<'SQL'
CREATE USER boe_monitor WITH PASSWORD 'CHANGE_ME';
GRANT pg_monitor TO boe_monitor;
SQL
```

The development stack uses different container, user and database names — check
them before adapting this command rather than assuming they match.

## Wire the DSN

In `monitor_service/.env`:

```
PROD_PG_EXPORTER_DSN=postgresql://boe_monitor:CHANGE_ME@postgres:5432/boe_app?sslmode=disable
```

`sslmode=disable` is acceptable here only because the connection never leaves the
internal Docker network. If that ever changes, so must this.

`DEV_PG_EXPORTER_DSN` is the equivalent for the development stack.

## Bring the exporter up

```bash
docker compose --project-name boe_monitor \
  --env-file .env -f docker-compose.monitor_service.yml \
  --profile with-prod-db up -d
```

## Expected state before you enable them

Prometheus targets `postgres_prod` and `postgres_dev` show **down** until the
profiles are enabled. That is normal and not a fault. Confirm with the
target-health command in [`health-checks.md`](health-checks.md).

Two alert rules depend on these exporters and cannot fire until they are running:
`PostgresDown`, `PostgresConnectionsHigh` and `PostgresDeadlocks`. See
[`../reference/alerts.md`](../reference/alerts.md).
