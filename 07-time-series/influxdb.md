# InfluxDB

## Overview

InfluxDB is a purpose-built time-series database from InfluxData, designed to ingest, store, and analyze the high-volume, timestamped data produced by sensors, applications, infrastructure, and financial systems. It has gone through several major architecture generations. InfluxDB 1.x used the TSM (Time-Structured Merge Tree) storage engine and InfluxQL as its query language. InfluxDB 2.x introduced the Flux functional query language, tasks, and a unified UI/API. **InfluxDB 3.x (the current generation, sold as InfluxDB 3 Core — open source — and InfluxDB 3 Enterprise) is a ground-up rewrite in Rust built on Apache Arrow, DataFusion, and Parquet**, with a diskless architecture that can run against local disk or object storage (S3-compatible). This is important for anyone learning InfluxDB today: **Flux is now in maintenance mode and is not supported on any InfluxDB 3 product.** InfluxDB 3 instead standardizes on **SQL as its primary query language**, with **InfluxQL retained for backward compatibility**. InfluxDB 3 Enterprise is a superset of Core, adding clustering, high availability, and enterprise management features; all Core improvements flow into Enterprise automatically.

## Key Features

- **SQL as the primary query language** in InfluxDB 3.x, powered by Apache DataFusion, alongside legacy **InfluxQL** support for existing tooling and dashboards.
- **Flux is deprecated/maintenance-mode** — not supported on InfluxDB 3 Core, Enterprise, Cloud Dedicated, or Clustered; InfluxData provides an AI-assisted Flux-to-SQL query converter for migration.
- **Columnar storage in Apache Parquet**, replacing the old TSM engine, enabling efficient compression and fast analytical scans.
- **Diskless / object-storage-native architecture** — InfluxDB 3 can persist directly to S3-compatible object storage, decoupling compute from storage and enabling elastic scaling.
- **Line Protocol** remains the primary write format, with backward-compatible v1 and v2 HTTP write APIs alongside the native v3 write API.
- **Embedded Python processing engine** in InfluxDB 3 for running plugins/triggers (e.g., downsampling, alerting, data transformation) directly inside the database.
- **Sub-10ms last-value queries** and high-cardinality tag support, aimed at real-time dashboards and monitoring.
- **Tags vs. fields data model**: series are keyed by a measurement plus indexed string tags; fields carry the actual numeric/boolean/string values, with time as an implicit primary axis.
- **Native Telegraf integration** for collecting and shipping metrics from hundreds of common sources (system stats, databases, message queues, cloud services).
- **Retention policies and downsampling** for managing data lifecycle, letting teams keep high-resolution recent data while aggregating or expiring older data automatically.
- **Multiple deployment tiers**: InfluxDB 3 Core (open source, single node), InfluxDB 3 Enterprise (clustered, HA, self-managed), and fully managed Cloud Dedicated/Cloud Serverless offerings.

## Architecture Notes

**Storage engine.** InfluxDB 3.x replaced the original TSM (Time-Structured Merge Tree) engine with a columnar engine built on **Apache Parquet** files, queried through **Apache DataFusion** and exposed over Arrow Flight. Incoming writes land in an in-memory buffer (a write-ahead log for durability) and are periodically compacted into immutable, sorted Parquet files — conceptually similar to TSM's LSM-style write path, but with Parquet as the on-disk format instead of a bespoke TSM structure. This gives InfluxDB 3 a much more analytics-friendly storage layer, since Parquet files can be queried directly by external engines (Spark, DuckDB, etc.) when stored in object storage.

**High write throughput.** Writes are accepted as Line Protocol over HTTP (or via client libraries), buffered in memory, and asynchronously flushed/compacted to Parquet — decoupling ingest latency from compaction and query load. Because storage can target object storage (e.g., S3), compute nodes handling writes can be scaled independently of the historical data set, and InfluxDB 3 Enterprise adds clustering so ingest can be horizontally distributed.

**Retention policies and downsampling.** Retention is configured per-database (in InfluxDB 3) to automatically expire data older than a given duration, keeping storage bounded. Downsampling — computing hourly/daily rollups from raw high-resolution data — is handled either through scheduled queries/tasks or through the embedded Python processing engine's plugin system, which can run transformation and downsampling logic directly inside the database process rather than requiring an external job.

## When to Use / When Not To

**Use InfluxDB when:**
- You have high-throughput, high-cardinality metrics/events (IoT telemetry, infrastructure/observability metrics, sensor networks) arriving continuously and need fast writes plus fast recent-data reads.
- You want a purpose-built time-series data model (measurement/tags/fields) with built-in retention and downsampling rather than modeling time series yourself.
- You need object-storage-backed, cost-efficient long-term retention of time-series data alongside SQL-based analytics.
- You're standardizing on Telegraf, Grafana, or other tools with first-class InfluxDB Line Protocol/SQL support.

**Avoid or reconsider when:**
- You need strong relational integrity, joins across many normalized tables, or general-purpose OLTP — a relational database is a better fit.
- Your team relies heavily on existing Flux pipelines and cannot migrate to SQL/InfluxQL in the near term — staying on InfluxDB 2.x/Cloud (where Flux is still supported) may be necessary until migration is planned.
- You need multi-row ACID transactions across arbitrary tables — InfluxDB's transactional guarantees are narrower and oriented around time-series writes.
- Your data isn't naturally time-ordered/time-indexed — the specialized storage and query optimizations won't pay off.

## Installation & Setup

**Docker (InfluxDB 3 Core):**

```bash
docker pull influxdb:3-core
docker run -p 8181:8181 \
  -v "$(pwd)/influxdb3-data:/var/lib/influxdb3" \
  influxdb:3-core serve --node-id=node0 --object-store=file
```

> Note: after September 15, 2026, the `influxdb:latest` tag switches to point at InfluxDB 3 Core — pin an explicit tag (e.g. `influxdb:3-core`) in production to avoid surprise upgrades.

**Native install / CLI:**

```bash
# macOS (Homebrew)
brew install influxdata/influxdb/influxdb3-core

# Or download the binary directly from the InfluxData releases page,
# then run the server:
influxdb3 serve --node-id=node0 --object-store=file --data-dir ~/.influxdb3

# Create an auth token and a database using the CLI
influxdb3 create token --admin
influxdb3 create database mydb
```

**CLI connection:**

```bash
influxdb3 query --database mydb --token "$INFLUXDB3_AUTH_TOKEN" \
  "SELECT * FROM home LIMIT 10"
```

## Working with Python

The official client for InfluxDB 3 is **`influxdb3-python`** (module name `influxdb_client_3`), which wraps writes over Line Protocol and queries over Arrow Flight (SQL or InfluxQL).

```bash
pip install influxdb3-python pandas
```

**1. Connecting**

```python
from influxdb_client_3 import InfluxDBClient3

client = InfluxDBClient3(
    host="localhost:8181",
    database="mydb",
    token="YOUR_AUTH_TOKEN",
)
```

**2. Writing time-series data (batch writes)**

```python
from influxdb_client_3 import InfluxDBClient3, Point, WriteOptions, write_client_options
import random
import time

write_options = WriteOptions(batch_size=500, flush_interval=10_000, max_retries=5)
wco = write_client_options(write_options=write_options)

with InfluxDBClient3(
    host="localhost:8181",
    database="mydb",
    token="YOUR_AUTH_TOKEN",
    write_client_options=wco,
) as client:
    points = []
    now_ns = int(time.time() * 1e9)
    for i in range(1000):
        p = (
            Point("sensor_reading")
            .tag("device_id", f"sensor-{i % 10}")
            .tag("location", "warehouse-a")
            .field("temperature", 20.0 + random.random() * 5)
            .field("humidity", 40.0 + random.random() * 10)
            .time(now_ns - i * 1_000_000_000)
        )
        points.append(p)

    client.write(points)
    print(f"Wrote {len(points)} points")
```

**3. Querying with time-range filters and aggregation (downsampling)**

```python
df = client.query(
    query="""
        SELECT
            device_id,
            date_bin('1 hour', time) AS bucket,
            AVG(temperature) AS avg_temp,
            MAX(temperature) AS max_temp
        FROM sensor_reading
        WHERE time >= now() - INTERVAL '24 hours'
          AND location = 'warehouse-a'
        GROUP BY device_id, bucket
        ORDER BY bucket
    """,
    language="sql",
    mode="pandas",
)
print(df.head())
```

**4. Advanced example: moving average via SQL window function**

```python
moving_avg_df = client.query(
    query="""
        SELECT
            device_id,
            time,
            temperature,
            AVG(temperature) OVER (
                PARTITION BY device_id
                ORDER BY time
                RANGE BETWEEN INTERVAL '30 minutes' PRECEDING AND CURRENT ROW
            ) AS temp_moving_avg_30m
        FROM sensor_reading
        WHERE time >= now() - INTERVAL '6 hours'
        ORDER BY device_id, time
    """,
    language="sql",
    mode="pandas",
)
print(moving_avg_df.tail(20))
```

## Project Ideas

1. **IoT sensor monitoring platform** — Ingest temperature/humidity/vibration readings from hundreds of devices via Line Protocol/Telegraf. Schema: measurement `sensor_reading` with tags `device_id`, `location`, `sensor_type` (kept low/medium cardinality) and fields `temperature`, `humidity`, `battery_pct`. Use retention policies to keep raw data for 30 days and a Python-engine plugin to downsample to hourly rollups retained for a year; build Grafana dashboards on top of SQL queries.

2. **Financial tick-data store** — Capture streaming trade/quote ticks (symbol, price, volume, bid/ask) at millisecond resolution. Schema: measurement `trades` tagged by `symbol` and `exchange`, fields `price`, `volume`; use SQL window functions for moving averages/VWAP and `date_bin` for OHLC candle aggregation at multiple intervals (1m, 5m, 1h) computed on demand or via scheduled downsampling.

3. **Infrastructure/observability metrics pipeline** — Collect host/container/application metrics (CPU, memory, request latency, error rates) via Telegraf or OpenTelemetry exporters. Schema: measurement per metric family (e.g. `cpu`, `http_requests`) tagged by `host`, `service`, `env`; combine with alerting rules (via the embedded Python processing engine or an external Kapacitor-style job) to flag anomalies, and use SQL for percentile latency queries (`approx_percentile_cont`) over rolling windows.

## Official Resources

- InfluxData homepage: https://www.influxdata.com/
- InfluxDB 3 documentation hub: https://docs.influxdata.com/influxdb3/
- InfluxDB 3 Core get-started guide: https://docs.influxdata.com/influxdb3/core/get-started/
- Which InfluxDB 3 product should I use?: https://docs.influxdata.com/influxdb3/which-influxdb-3/
- Python client library reference (v3): https://docs.influxdata.com/influxdb3/core/reference/client-libraries/v3/python/
- `influxdb3-python` on PyPI: https://pypi.org/project/influxdb3-python/
- The future of Flux: https://docs.influxdata.com/flux/v0/future-of-flux/
