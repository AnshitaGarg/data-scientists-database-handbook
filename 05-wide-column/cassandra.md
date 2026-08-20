# Apache Cassandra

## Overview

Apache Cassandra is an open-source, distributed, wide-column NoSQL database designed to handle massive amounts of data across many commodity servers with no single point of failure. It fuses two influential pieces of distributed-systems design: the peer-to-peer replication and consistent-hashing ideas from Amazon's Dynamo paper, and the column-family data model and storage-engine approach from Google's Bigtable. Every node in a Cassandra cluster is an equal peer — there is no master, no name node, and no coordinator that the whole cluster depends on — so the system can survive individual node failures, and even entire datacenter outages, without data loss or downtime.

Cassandra is built for workloads that need linear horizontal scalability (read/write throughput grows roughly proportionally as nodes are added), continuous availability, and predictable performance at very large scale. Organizations such as Netflix, Bloomberg, Apple, and Backblaze run Cassandra clusters ranging into the thousands of nodes and petabytes of data. Bloomberg, for example, has reported serving more than 20 billion requests per day from a nearly 1 PB dataset spread across a fleet of 1,700+ Cassandra nodes.

Cassandra is queried with CQL (Cassandra Query Language), a SQL-like language that intentionally omits joins, subqueries, and general-purpose transactions — the data model is denormalized and designed around the queries an application will run, not around normalized relational schemas.

## Key Features

- **Masterless, peer-to-peer architecture** — every node is functionally identical; there is no single point of failure and no manual failover process
- **Tunable consistency per operation** — choose consistency levels such as `ONE`, `QUORUM`, `LOCAL_QUORUM`, `EACH_QUORUM`, or `ALL` independently for every read and write
- **Linear horizontal scalability** — throughput scales close to linearly as nodes are added; clusters have been proven at 1,000+ node scale
- **Wide-column / partitioned data model** — keyspaces contain tables, tables contain partitions, partitions contain rows, rows contain columns; schema can evolve without downtime
- **CQL (Cassandra Query Language)** — a familiar, SQL-like query language, deliberately without joins or cross-partition transactions
- **Multi-datacenter, multi-region replication** — `NetworkTopologyStrategy` places replicas per-datacenter and is rack-aware, enabling active-active geo-distribution
- **Gossip-based cluster membership** — nodes disseminate liveness and schema state to each other without a central coordinator
- **Self-healing anti-entropy** — hinted handoff, read repair, and Merkle-tree-based incremental repair keep replicas convergent
- **Pluggable compaction strategies** — STCS, LCS, and TWCS let you tune the storage engine for write-heavy, read-heavy, or time-series workloads
- **Vector search support** (newer releases) — native storage-attached indexing extended to vector similarity search for AI/ML workloads
- **Cloud-native and Kubernetes-friendly** — operators (e.g. K8ssandra) support elastic, containerized deployment
- **Fully open source** — an Apache Software Foundation top-level project, with no proprietary tier

## Architecture Notes

**Partitioning and consistent hashing.** Every row is assigned to a partition based on the hash of its partition key. Cassandra arranges nodes in a logical ring of hash-token ranges (consistent hashing); each node owns one or more contiguous token ranges. In modern deployments, each physical node is assigned many small token ranges (virtual nodes, or "vnodes") rather than one large contiguous range, which lets a new node join and absorb an even slice of data from many existing nodes simultaneously, keeping the cluster balanced as it scales.

**Replication.** The replication factor (RF) determines how many copies of each partition exist across the ring. `SimpleStrategy` places replicas on the next RF nodes walking around the ring, ignoring topology, and is only meant for single-datacenter test setups. `NetworkTopologyStrategy` is the production strategy: it lets you specify a replication factor per datacenter (e.g. `{'dc1': 3, 'dc2': 3}`) and is rack-aware, spreading replicas across racks within a datacenter to avoid correlated failures.

**Consistency levels.** Cassandra follows the Dynamo `R + W > N` model: as long as the number of replicas contacted for a read (R) plus the number contacted for a write (W) exceeds the replication factor (N), reads are guaranteed to see the most recent write. Common levels: `ONE`/`TWO`/`THREE` (a fixed number of replicas must respond), `QUORUM` (a strict majority, `n/2 + 1`, across all datacenters), `LOCAL_QUORUM` (majority within the local datacenter only — avoids cross-DC latency), `EACH_QUORUM` (majority in every datacenter), `ALL` (every replica), and `ANY` (write-only; a hint may satisfy the write if no replica is reachable). A common production pattern is `LOCAL_QUORUM` for both reads and writes, which balances consistency and latency within a datacenter.

**Gossip protocol.** Nodes do not use a centralized registry to discover each other. Instead, once per second, every node exchanges state (heartbeat, schema version, token ownership, load) with a small number of peers, chosen partly at random and partly biased toward seed nodes. Over a few rounds this information propagates to the entire cluster (an epidemic/gossip protocol), so every node eventually learns the state of every other node. Failure detection uses a variant of the Phi Accrual Failure Detector: each node keeps a sliding window of heartbeat inter-arrival times per peer and computes a suspicion level, rather than treating a peer as binary up/down, which makes failure detection adaptive to network conditions.

**Read repair and anti-entropy.** Because writes only need to reach W replicas to succeed, replicas can silently drift out of sync. Cassandra corrects this in three ways: **hinted handoff** stores a hint on a coordinator when a replica is temporarily unreachable, and replays it once the replica returns; **read repair** compares the responses from multiple replicas contacted at read time and pushes the newest data to any replica that responded with a stale version; and **anti-entropy repair** (`nodetool repair`) periodically compares Merkle tree hashes of data between replicas and streams over any differing ranges — this is the mechanism that provides Cassandra's eventual-consistency guarantee even for partitions nobody reads for a long time.

**Storage engine and compaction.** Writes go to an in-memory memtable and an append-only commit log, then flush to immutable SSTables on disk. Since SSTables are immutable, updates and deletes accumulate as new SSTables rather than in-place edits, so a background compaction process periodically merges SSTables to reclaim space and speed up reads. Three main compaction strategies are used in practice: **SizeTieredCompactionStrategy (STCS)**, the default, merges similarly-sized SSTables once enough of them accumulate — good for write-heavy workloads; **LeveledCompactionStrategy (LCS)** organizes fixed-size (default 160 MB) SSTables into non-overlapping levels, trading more compaction I/O for better read performance — good for read-heavy workloads; **TimeWindowCompactionStrategy (TWCS)** groups SSTables by time window and compacts within a window, then leaves old windows alone — purpose-built for time-series data with TTLs, where whole time buckets eventually expire together.

## When to Use / When Not To

**Use Cassandra when:**
- You need near-linear write scalability across commodity hardware or the cloud, with no single point of failure
- Availability under network partitions and datacenter outages matters more than strict consistency (AP-leaning in CAP terms, tunable toward C when needed)
- Your access patterns are known in advance and can be modeled as partition-key lookups (time series, IoT telemetry, messaging/event stores, product catalogs, user activity feeds, sensor data)
- You need active-active multi-datacenter or multi-region replication without a single "primary" region
- Write throughput and horizontal scale matter more than ad hoc queries, joins, or strong transactional guarantees

**Avoid Cassandra when:**
- Your application needs ad hoc queries, joins, aggregations across partitions, or a normalized relational schema — use a relational database instead
- You need multi-row/multi-table ACID transactions as a first-class feature (Cassandra's lightweight transactions via Paxos exist but are narrow and expensive at scale)
- Your dataset is small enough that a single well-tuned relational or document database would be simpler to operate
- Your team cannot invest in query-first data modeling — poor partition key choices (e.g. low-cardinality keys causing hot partitions, or unbounded partitions) are the most common cause of production Cassandra failures
- You need low operational overhead — running and tuning a healthy multi-node Cassandra cluster (JVM GC tuning, compaction, repair scheduling) carries real operational cost

## Installation & Setup

**Docker one-liner:**

```bash
docker run --name cassandra -d -p 9042:9042 cassandra:5.0
```

**Native install (Debian/Ubuntu, using the official Apache repository):**

```bash
# Add the Apache Cassandra repository and key
echo "deb https://debian.cassandra.apache.org 41x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
curl https://downloads.apache.org/cassandra/KEYS | sudo apt-key add -

sudo apt-get update
sudo apt-get install cassandra

# Start and check status
sudo service cassandra start
nodetool status
```

**macOS (Homebrew):**

```bash
brew install cassandra
brew services start cassandra
```

**Connecting with cqlsh:**

```bash
docker exec -it cassandra cqlsh
```

```sql
-- Inside cqlsh
DESCRIBE KEYSPACES;
SELECT release_version FROM system.local;
```

## Working with Python

All examples use the official `cassandra-driver` package:

```bash
pip install cassandra-driver
```

### 1. Connecting to a cluster

```python
from cassandra.cluster import Cluster
from cassandra.auth import PlainTextAuthProvider

# Simple local connection (no auth) — e.g. against the Docker container above
cluster = Cluster(["127.0.0.1"], port=9042)
session = cluster.connect()

# Production-style connection with authentication and a specific datacenter
auth_provider = PlainTextAuthProvider(username="cassandra", password="cassandra")
cluster = Cluster(
    contact_points=["10.0.1.10", "10.0.1.11", "10.0.1.12"],
    port=9042,
    auth_provider=auth_provider,
)
session = cluster.connect()

print(session.execute("SELECT release_version FROM system.local").one())

# Always shut down cleanly
cluster.shutdown()
```

### 2. Creating a keyspace and table with a proper partition/clustering key design

```python
from cassandra.cluster import Cluster

cluster = Cluster(["127.0.0.1"])
session = cluster.connect()

# NetworkTopologyStrategy is the production-appropriate replication strategy
session.execute("""
    CREATE KEYSPACE IF NOT EXISTS iot_data
    WITH replication = {
        'class': 'NetworkTopologyStrategy',
        'datacenter1': 3
    }
""")

session.set_keyspace("iot_data")

# Partition key: device_id (spreads writes evenly across the ring)
# Clustering key: reading_time DESC (rows within a partition are stored
# pre-sorted by time, so "latest N readings for a device" is a fast
# sequential read of one partition -- no secondary index needed)
session.execute("""
    CREATE TABLE IF NOT EXISTS sensor_readings (
        device_id      text,
        reading_time    timestamp,
        temperature     double,
        humidity        double,
        battery_pct     float,
        PRIMARY KEY ((device_id), reading_time)
    ) WITH CLUSTERING ORDER BY (reading_time DESC)
      AND compaction = {'class': 'TimeWindowCompactionStrategy', 'compaction_window_unit': 'DAYS', 'compaction_window_size': 1}
""")
```

### 3. Inserting and querying with consistency level tuning

```python
from cassandra import ConsistencyLevel
from cassandra.query import SimpleStatement
from datetime import datetime, timezone

# Write with LOCAL_QUORUM -- a strong, datacenter-local guarantee
insert_stmt = session.prepare("""
    INSERT INTO sensor_readings (device_id, reading_time, temperature, humidity, battery_pct)
    VALUES (?, ?, ?, ?, ?)
""")
insert_stmt.consistency_level = ConsistencyLevel.LOCAL_QUORUM

session.execute(insert_stmt, ("device-042", datetime.now(timezone.utc), 21.4, 55.2, 87.0))

# Read the 10 most recent readings for a device, tuned for lower latency
read_stmt = SimpleStatement(
    """
    SELECT reading_time, temperature, humidity, battery_pct
    FROM sensor_readings
    WHERE device_id = %s
    LIMIT 10
    """,
    consistency_level=ConsistencyLevel.LOCAL_ONE,
)
rows = session.execute(read_stmt, ("device-042",))
for row in rows:
    print(row.reading_time, row.temperature, row.humidity, row.battery_pct)
```

### 4. Advanced example: time-series wide-row model with batched writes

```python
from cassandra import ConsistencyLevel
from cassandra.query import BatchStatement, BatchType
from datetime import datetime, timezone
import uuid

# Wide-row model: bucket by device_id + day so each partition stays bounded
# in size no matter how long the device has been reporting (avoids the
# classic "unbounded partition" anti-pattern).
session.execute("""
    CREATE TABLE IF NOT EXISTS sensor_readings_by_day (
        device_id   text,
        day_bucket  text,      -- e.g. '2026-08-19'
        reading_time timestamp,
        reading_id  uuid,
        temperature double,
        humidity    double,
        PRIMARY KEY ((device_id, day_bucket), reading_time, reading_id)
    ) WITH CLUSTERING ORDER BY (reading_time DESC)
""")

insert_stmt = session.prepare("""
    INSERT INTO sensor_readings_by_day
        (device_id, day_bucket, reading_time, reading_id, temperature, humidity)
    VALUES (?, ?, ?, ?, ?, ?)
""")

# UNLOGGED batches are the idiomatic way to write many rows that share a
# partition key in one round trip -- do NOT use batches to fan writes out
# across many different partitions, which hurts coordinator performance.
batch = BatchStatement(batch_type=BatchType.UNLOGGED, consistency_level=ConsistencyLevel.LOCAL_QUORUM)

now = datetime.now(timezone.utc)
day_bucket = now.strftime("%Y-%m-%d")
for i in range(20):
    batch.add(insert_stmt, ("device-042", day_bucket, now, uuid.uuid4(), 20.0 + i * 0.1, 50.0 + i * 0.2))

session.execute(batch)
print("Batched 20 rows into a single partition write")
```

## Project Ideas

1. **IoT telemetry / sensor time-series store.** Millions of devices each write a steady stream of readings. Partition key `(device_id, day_bucket)` bounds partition size (avoiding the classic unbounded-partition problem for long-lived devices), clustering key `reading_time DESC` makes "recent N readings" a fast sequential scan, and `TimeWindowCompactionStrategy` paired with TTLs lets old data expire cheaply in whole time-window chunks rather than via scattered tombstones.

2. **User activity / event feed.** Model `PRIMARY KEY ((user_id), event_time, event_id)` so each user's activity is a single partition sorted by time — ideal for building a "recent activity" feed. Use `LOCAL_QUORUM` writes for durability and `LOCAL_ONE` reads for low-latency feed rendering, since slightly stale feed reads are an acceptable trade-off.

3. **Multi-region session/catalog store for a global app.** Use `NetworkTopologyStrategy` with a replication factor per region (e.g. `{'us-east': 3, 'eu-west': 3, 'ap-south': 3}`) so each region serves reads locally with `LOCAL_QUORUM`, giving active-active writes with no single "master" region. Good fit for shopping-cart state, session tokens, or product catalogs that must stay available even if an entire region drops offline.

## Official Resources

- Homepage: https://cassandra.apache.org/_/index.html
- Documentation: https://cassandra.apache.org/doc/latest/
- Architecture overview: https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html
- Dynamo-style architecture (consistency, replication, gossip): https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html
- Compaction: https://cassandra.apache.org/doc/4.1/cassandra/operating/compaction/index.html
- CQL reference: https://cassandra.apache.org/doc/latest/cassandra/cql/index.html
- Python driver: https://docs.datastax.com/en/developer/python-driver/latest/
