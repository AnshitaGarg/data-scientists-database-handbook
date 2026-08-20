# TimescaleDB

## Overview

TimescaleDB is **a PostgreSQL extension, not a fork or separate database engine**. It is created and maintained by Tiger Data (the company formerly known as Timescale). Because it ships as an extension (`CREATE EXTENSION timescaledb`), TimescaleDB runs inside a real PostgreSQL server and is fully compatible with the standard PostgreSQL wire protocol, SQL dialect, drivers, ORMs, and the broader Postgres extension ecosystem (including `pgvector` for vector search and PostGIS for geospatial data). On top of vanilla Postgres, it adds time-series-optimized storage and query features — most notably **hypertables** (automatically time-partitioned tables), transparent **columnar compression**, and **continuous aggregates** (incrementally self-maintaining materialized views) — while letting you write ordinary SQL against what still looks and behaves like a Postgres table. This makes it a popular choice for teams that want time-series/analytical performance without giving up the relational model, tooling, and operational maturity of PostgreSQL.

## Key Features

- **Pure PostgreSQL extension** — installs into an existing Postgres instance; no proprietary query language, no separate client protocol, works with `psql`, `psycopg`, JDBC, ORMs, and BI tools that already speak Postgres.
- **Hypertables** automatically partition data (typically by time, optionally by an additional space dimension) into many smaller physical tables ("chunks"), transparently, so applications keep querying one logical table.
- **Automatic chunking** with configurable chunk time intervals, so each chunk stays small enough to fit comfortably in memory/cache for fast inserts and index maintenance.
- **Native columnar compression** (columnstore) that can reduce storage footprint dramatically (up to ~90–95% reported storage savings) while remaining transparently queryable with standard SQL — no special decompression syntax required.
- **Continuous aggregates**, incrementally materialized views (`CREATE MATERIALIZED VIEW ... WITH (timescaledb.continuous)`) that update automatically as new data arrives, ideal for dashboards that need fast rollups without recomputing from raw data.
- **Automated data retention and lifecycle policies** (`add_retention_policy`, compression policies) to drop or compress old chunks on a schedule.
- **Full SQL support**, including window functions, JOINs, CTEs, and standard Postgres indexing (B-tree, BRIN, GiST) — there is no separate query language to learn.
- **`time_bucket()`** and related time-series functions for flexible downsampling/windowing beyond what plain `date_trunc` offers.
- **Hybrid row/columnar storage**: recent "hot" data can stay uncompressed (row-oriented) for fast writes and point lookups, while older chunks are compressed into columnar form for analytical scans.
- **Ecosystem compatibility**: works alongside `pgvector` (vector search), `pg_textsearch`/full-text search, PostGIS, and other Postgres extensions in the same database.
- **Available self-hosted (open source core) or as Tiger Cloud** (formerly Timescale Cloud), a managed offering with additional features like tiered/object storage.

## Architecture Notes

**Layering on top of Postgres.** TimescaleDB is loaded as a normal Postgres extension (`shared_preload_libraries = 'timescaledb'` plus `CREATE EXTENSION timescaledb;`). It hooks into Postgres's planner and executor to add its own table access methods and planner optimizations, but all storage still goes through Postgres's own heap/WAL machinery — meaning replication, backup tools (`pg_dump`, `pg_basebackup`, WAL-based replication), connection pooling, and monitoring built for Postgres continue to work with minimal changes.

**Hypertables and chunking.** A hypertable is a virtual table that Postgres clients see as one table, but which TimescaleDB internally splits into many child tables called chunks, partitioned by a time column (and optionally a second "space" dimension like `device_id`). Each chunk covers a fixed time interval (e.g., one day or one week, configurable via `chunk_time_interval`); TimescaleDB creates new chunks automatically as data arrives. Keeping chunks small enough to fit in shared memory keeps indexes fast and avoids the write-amplification and bloat that occurs when a single giant table's indexes no longer fit in cache. Queries against the hypertable are rewritten by the planner to touch only the chunks relevant to the requested time range (chunk exclusion), similar in spirit to partition pruning.

**Compression.** Older chunks can be converted from row-oriented storage to a compressed columnar format, where each column's data is stored contiguously and compressed per-column, batched into pages of many rows. This is transparent to SQL — compressed chunks are still queried with regular `SELECT` statements — and can be automated via a compression policy so recent data stays uncompressed (for fast inserts/updates) while data past a configurable age is compressed automatically.

**Continuous aggregates.** These are materialized views defined over a hypertable with `timescaledb.continuous`, backed internally by their own hypertable of pre-aggregated results. Rather than recomputing the full view on every refresh, TimescaleDB tracks which underlying chunks changed and incrementally re-materializes only the affected time buckets, refreshed on a schedule (`add_continuous_aggregate_policy`) or on demand. Because the materialization table is itself a hypertable, it can also be compressed, further shrinking the storage needed for long-running rollups like hourly/daily dashboards.

## When to Use / When Not To

**Use TimescaleDB when:**
- You already use (or want) PostgreSQL and need time-series performance without adopting a new query language or losing SQL joins, transactions, and relational integrity.
- Your workload mixes time-series data with relational/reference data (e.g., device metadata, user accounts) that benefits from real foreign keys and JOINs.
- You need dashboards/rollups that must stay fast as raw data grows — continuous aggregates plus compression handle this well.
- Your team wants to reuse existing Postgres operational tooling (backup, replication, monitoring, ORMs) rather than adopting a new database's ecosystem.

**Avoid or reconsider when:**
- You need extreme write throughput at the scale of purpose-built time-series engines processing millions of points/sec across many nodes — some specialized/distributed TSDBs may scale further for that specific niche.
- Your data model has extremely high tag cardinality with no relational structure at all and you don't need SQL/joins — a dedicated tag-indexed time-series store might be simpler.
- You want a fully diskless, object-storage-native architecture out of the box — TimescaleDB's core model is disk-backed Postgres (Tiger Cloud offers tiered/object storage as a managed add-on, but it isn't the default self-hosted architecture).
- You need a schema-less/flexible-field ingestion model (arbitrary new fields per record without DDL) — Postgres requires defined columns, so highly dynamic schemas add friction.

## Installation & Setup

**Docker one-liner:**

```bash
docker run -d --name timescaledb -p 5432:5432 \
  -v ts_data:/pgdata \
  -e PGDATA=/pgdata \
  -e POSTGRES_PASSWORD=password \
  timescale/timescaledb-ha:pg18
```

(A lighter Alpine-based image without Toolkit/PostGIS/Patroni is also available as `timescale/timescaledb:latest-pg18`.)

**Native install (example: Debian/Ubuntu via apt, on top of an existing PostgreSQL install):**

```bash
sudo apt install gnupg postgresql-common apt-transport-https lsb-release wget
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
echo "deb https://packagecloud.io/timescale/timescaledb/$(lsb_release -cs)/ $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/timescaledb.list
wget --quiet -O - https://packagecloud.io/timescale/timescaledb/gpgkey | sudo apt-key add -
sudo apt update
sudo apt install timescaledb-2-postgresql-18
sudo timescaledb-tune
sudo systemctl restart postgresql
```

**Enable the extension and connect via CLI:**

```bash
# Inside the running container, or via a local psql client:
docker exec -it timescaledb psql -d "postgres://postgres:password@localhost/postgres"
```

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;
```

## Working with Python

TimescaleDB speaks plain Postgres wire protocol, so any Postgres driver works. The examples below use **psycopg** (`psycopg3`; `psycopg2` is a drop-in alternative for the connection/cursor API) and `pandas` for analysis.

```bash
pip install "psycopg[binary]" pandas
```

**1. Connecting**

```python
import psycopg

conn = psycopg.connect(
    host="localhost",
    port=5432,
    dbname="postgres",
    user="postgres",
    password="password",
)
conn.autocommit = True
```

**2. Writing time-series data (batch writes)**

```python
import random
import time
from datetime import datetime, timezone

with conn.cursor() as cur:
    # One-time setup: create the table and turn it into a hypertable
    cur.execute("""
        CREATE TABLE IF NOT EXISTS sensor_reading (
            time        TIMESTAMPTZ NOT NULL,
            device_id   TEXT NOT NULL,
            location    TEXT NOT NULL,
            temperature DOUBLE PRECISION,
            humidity    DOUBLE PRECISION
        );
    """)
    cur.execute("""
        SELECT create_hypertable(
            'sensor_reading', 'time',
            chunk_time_interval => INTERVAL '1 day',
            if_not_exists => TRUE
        );
    """)

    # Batch insert using executemany-style copy for throughput
    now = datetime.now(timezone.utc)
    rows = [
        (
            now,
            f"sensor-{i % 10}",
            "warehouse-a",
            20.0 + random.random() * 5,
            40.0 + random.random() * 10,
        )
        for i in range(1000)
    ]
    with cur.copy(
        "COPY sensor_reading (time, device_id, location, temperature, humidity) FROM STDIN"
    ) as copy:
        for row in rows:
            copy.write_row(row)

print(f"Wrote {len(rows)} rows")
```

**3. Querying with time-range filters and aggregation (downsampling)**

```python
import pandas as pd

query = """
    SELECT
        device_id,
        time_bucket('1 hour', time) AS bucket,
        AVG(temperature) AS avg_temp,
        MAX(temperature) AS max_temp
    FROM sensor_reading
    WHERE time >= now() - INTERVAL '24 hours'
      AND location = %(location)s
    GROUP BY device_id, bucket
    ORDER BY bucket;
"""

df = pd.read_sql(query, conn, params={"location": "warehouse-a"})
print(df.head())
```

**4. Advanced example: continuous aggregate for rollups + moving average**

```sql
-- Run once: define a continuous aggregate that keeps hourly rollups
-- automatically up to date as new raw rows arrive.
CREATE MATERIALIZED VIEW sensor_hourly
WITH (timescaledb.continuous) AS
SELECT
    device_id,
    time_bucket('1 hour', time) AS bucket,
    AVG(temperature) AS avg_temp,
    MAX(temperature) AS max_temp,
    COUNT(*) AS reading_count
FROM sensor_reading
GROUP BY device_id, bucket;

-- Keep it refreshed automatically every 30 minutes, covering data
-- from 1 day ago up to 1 hour ago (a small buffer for late-arriving data).
SELECT add_continuous_aggregate_policy('sensor_hourly',
    start_offset => INTERVAL '1 day',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '30 minutes');
```

```python
# Query the continuous aggregate directly, and compute a 6-hour
# moving average on top of the pre-aggregated hourly rollups.
moving_avg_query = """
    SELECT
        device_id,
        bucket,
        avg_temp,
        AVG(avg_temp) OVER (
            PARTITION BY device_id
            ORDER BY bucket
            RANGE BETWEEN INTERVAL '6 hours' PRECEDING AND CURRENT ROW
        ) AS temp_moving_avg_6h
    FROM sensor_hourly
    WHERE bucket >= now() - INTERVAL '7 days'
    ORDER BY device_id, bucket;
"""

moving_avg_df = pd.read_sql(moving_avg_query, conn)
print(moving_avg_df.tail(20))
```

## Project Ideas

1. **IoT sensor monitoring platform** — Ingest readings from a fleet of devices into a `sensor_reading` hypertable (`time`, `device_id`, `location`, `temperature`, `humidity`, `battery_pct`). Pair with a `devices` relational table (metadata, install date, firmware version) joined via `device_id` — something a pure time-series store makes awkward but is natural in TimescaleDB. Add a compression policy on chunks older than 7 days and a continuous aggregate for hourly/daily rollups feeding a Grafana dashboard.

2. **Financial tick-data store** — Capture trade/quote ticks (`time`, `symbol`, `price`, `volume`, `bid`, `ask`) at high frequency into a hypertable chunked by short intervals (e.g. hourly) given the ingest rate. Use continuous aggregates to maintain OHLCV candles at multiple resolutions (`1m`, `5m`, `1h`, `1d`) via `time_bucket`, and join tick data against a relational `instruments` table (ticker metadata, sector, exchange) for cross-sectional analysis — leveraging full SQL joins that pure TSDBs don't offer as naturally.

3. **Infrastructure/observability metrics pipeline** — Store host/container/application metrics (`time`, `host`, `service`, `env`, `metric_name`, `value`) in a hypertable, space-partitioned additionally by `service` for parallel chunk access at scale. Use compression policies for anything older than a day, continuous aggregates for per-minute/per-hour percentile rollups (`approx_percentile` via TimescaleDB Toolkit), and retention policies to drop raw data after 30 days while keeping aggregated rollups for a year — all queryable with plain SQL from existing BI/alerting tools.

## Official Resources

- Tiger Data (formerly Timescale) homepage: https://www.tigerdata.com/
- Documentation hub: https://www.tigerdata.com/docs/
- Install self-hosted TimescaleDB: https://www.tigerdata.com/docs/self-hosted/latest/install
- Docker installation guide: https://www.tigerdata.com/docs/self-hosted/latest/install/installation-docker
- Continuous aggregates overview: https://www.tigerdata.com/docs/reference/timescaledb/continuous-aggregates
- TimescaleDB GitHub repository: https://github.com/timescale/timescaledb
