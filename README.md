# DHIS2 ClickHouse Setup

Docker Compose configuration for running ClickHouse as an OLAP database for DHIS2.

## Components

- **ClickHouse Server**: single-node setup, version 24.8 (LTS)

## Quick Start

```bash
docker compose up -d
```

## Ports

| Service    | Port | Description                                  |
|------------|------|----------------------------------------------|
| ClickHouse | 8123 | HTTP API (default for JDBC)                  |
| ClickHouse | 9000 | Native TCP protocol                          |
| ClickHouse | 9009 | Inter-server replication / Keeper            |

## Connecting

### HTTP / JDBC

```bash
curl 'http://localhost:8123/?query=SELECT+1'
```

JDBC URL for DHIS2 `dhis.conf`:

```
analytics.database=clickhouse
analytics.connection.url=jdbc:clickhouse://localhost:8123/dhis2
analytics.connection.username=default
analytics.connection.password=
```

### Native client

```bash
docker exec -it clickhouse-docker-compose-clickhouse-1 clickhouse-client
```

## Reaching the host's PostgreSQL

DHIS2 creates a ClickHouse named collection (`pg_dhis`) so ClickHouse can read from the operational PostgreSQL during analytics export. The catch: `AnalyticsDatabaseInit.createClickHouseNamedCollection()` takes the **host portion of DHIS2's own `connection.url` verbatim** and writes that into the named collection. So if your DHIS2 `connection.url` is `jdbc:postgresql://localhost:5432/dhis`, ClickHouse is told the Postgres host is `localhost` — which from inside the container means the container itself.

This compose works around that with a `socat` sidecar (`pg-tunnel`) that:
- Shares ClickHouse's network namespace (`network_mode: "service:clickhouse"`)
- Listens on `127.0.0.1:5432` inside that namespace
- Forwards every connection to `host.docker.internal:5432`

Net effect: ClickHouse's `localhost:5432` transparently reaches your Mac's Postgres. You don't need to change DHIS2's `connection.url`.

### Host-side prerequisites

Your host Postgres must:
1. **Listen on the docker bridge interface**, not just `lo`. In `postgresql.conf`:
   ```
   listen_addresses = '*'
   ```
   (or at least include the docker bridge gateway address).
2. **Accept connections from the docker bridge** in `pg_hba.conf`. On macOS with OrbStack/Docker Desktop, traffic from `host.docker.internal` typically appears to come from `127.0.0.1` after the tunnel hops, so the default `host all all 127.0.0.1/32 md5` line usually suffices. If not, add an entry for the bridge subnet (`172.20.81.0/24`) or `0.0.0.0/0` for dev only.

Reload Postgres after editing: `pg_ctl reload` or `brew services restart postgresql`.

## Configuration

- `config/users.d/dhis-default.xml` — grants the `default` user the privileges DHIS2 needs at startup:
  - `access_management` (manage users / roles)
  - `named_collection_control` (CREATE/DROP/ALTER NAMED COLLECTION — required by `analyticsDatabaseInit`)
  - `show_named_collections` and `show_named_collections_secrets`

  Without these, DHIS2 startup fails with `Code: 497. ACCESS_DENIED ... DROP NAMED COLLECTION ON pg_dhis`.

- `CLICKHOUSE_DB=dhis2` env — auto-creates the `dhis2` database on first start.

## Data Persistence

Named volumes:
- `clickhouse-data` — `/var/lib/clickhouse` (table data, metadata)
- `clickhouse-log` — `/var/log/clickhouse-server` (server logs)

To wipe state:

```bash
docker compose down -v
```

## Requirements

- Docker with Compose v2
- 4–8 GB RAM is comfortable for the Sierra Leone analytics dataset
