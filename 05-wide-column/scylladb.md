# ScyllaDB

## Overview

ScyllaDB is an open-source distributed NoSQL database that began, in 2015, as a from-scratch rewrite of Apache Cassandra in C++ by the engineering team behind the KVM hypervisor and the OSv unikernel. The relationship to Cassandra is precise and worth stating exactly: ScyllaDB is **not** a fork of the Cassandra Java codebase, and it is **not** merely "Cassandra with config tweaks." It is an independent implementation, written from the ground up in C++20 on top of the Seastar asynchronous framework, that deliberately targets **wire compatibility** with Cassandra's CQL protocol and on-disk SSTable format (and, separately, with the DynamoDB API through ScyllaDB Alternator). The practical result is that existing Cassandra drivers, CQL schemas, and — for many workloads — SSTable data can be pointed at ScyllaDB largely unchanged, while the engine underneath runs a fundamentally different execution model: a shared-nothing, shard-per-core architecture instead of Cassandra's JVM/thread-pool model.

ScyllaDB's core pitch is that the JVM's garbage collector and thread/lock-based concurrency impose a latency and efficiency ceiling on Cassandra, and that reimplementing the same distributed-systems ideas (Dynamo-style partitioning, tunable consistency, gossip, replication) in C++ with careful control over CPU, memory, and I/O scheduling can deliver substantially higher throughput per node and materially lower, more predictable tail latency (P99) — without giving up Cassandra's data model, CQL, or the general shape of its multi-datacenter replication story. ScyllaDB is available as an open-source server, a fully managed cloud database (ScyllaDB Cloud), and offers ScyllaDB Alternator as a DynamoDB-API-compatible mode for teams migrating off DynamoDB.

## Key Features

- **Shard-per-core architecture** — each CPU core owns an independent shard of data, its own memory, and its own I/O scheduling, eliminating cross-core lock contention
- **Written in C++20 on the Seastar framework** — no JVM, no garbage collector, no GC-pause tail latency
- **Cassandra CQL wire compatibility** — existing Cassandra drivers (including `cassandra-driver` for Python) work against ScyllaDB largely unmodified
- **DynamoDB API compatibility (ScyllaDB Alternator)** — a DynamoDB-compatible interface for teams migrating off Amazon DynamoDB without rewriting application code
- **Shared-nothing, asynchronous design** — explicit message passing between shards instead of shared memory and locks, avoiding cache-line bouncing
- **Same Dynamo-style distributed model as Cassandra** — consistent hashing, tunable consistency levels, gossip-based membership, multi-datacenter replication
- **Automatic performance tuning** — features like workload prioritization and an internal I/O scheduler reduce the manual JVM/GC tuning Cassandra operators are used to
- **Lower and more predictable tail latency** — single-digit-millisecond P99s are a commonly cited target, driven by removing JVM GC pauses
- **Higher throughput per node** — fewer, larger nodes can often replace a larger Cassandra fleet for the same workload
- **CDC (Change Data Capture) and materialized views** — similar higher-level features to Cassandra's, implemented natively in the C++ engine
- **Available as self-managed OSS, ScyllaDB Enterprise, and a fully managed ScyllaDB Cloud** — flexible deployment models

## Architecture Notes

**Shard-per-core vs. Cassandra's JVM/thread-pool model.** Cassandra runs as a single JVM process per node; concurrency is handled with thread pools, and all cores on a machine share heap memory and are subject to a single garbage collector, whose pauses are the dominant source of tail-latency spikes at scale. ScyllaDB instead runs on the Seastar framework, a C++ library for building highly asynchronous, share-nothing server applications. In ScyllaDB, one application thread is pinned to each CPU core, and that core is assigned an exclusive, non-overlapping shard of the node's data along with its own memory (memtable, row cache), its own connections, and its own I/O queue. Cross-shard communication happens through explicit, non-blocking message passing rather than shared memory or locks — so a request handled by shard 3 that needs data owned by shard 7 is routed as an explicit async message, never through a shared data structure guarded by a mutex. This avoids the lock contention and CPU cache-line bouncing that occur when multiple threads on a JVM contend over shared heap objects, and it means a large multi-core machine scales close to linearly by simply adding more independent shards, rather than fighting GC and lock overhead as concurrency increases.

**Partitioning, replication, and consistency (shared lineage with Cassandra).** Because ScyllaDB implements the same Dynamo-derived model as Cassandra, the higher-level distributed-systems mechanics are conceptually the same: rows are assigned to partitions by hashing the partition key, partitions map to token ranges on a consistent-hash ring, and nodes (and now shards within nodes) own ranges of that ring. Replication factor and replication strategy (`SimpleStrategy` vs. the production-appropriate, datacenter-aware `NetworkTopologyStrategy`) work the same way and use the same CQL syntax as Cassandra. Consistency levels (`ONE`, `QUORUM`, `LOCAL_QUORUM`, `EACH_QUORUM`, `ALL`, etc.) are tunable per query exactly as in Cassandra, following the same `R + W > N` reasoning. Cluster membership discovery uses the same gossip-protocol philosophy — nodes periodically exchange liveness and topology state with peers — although the shard-aware token-ring implementation means clients that use a shard-aware driver can route a request directly to the owning shard on the owning node, skipping an internal hop that a plain Cassandra-style driver would incur.

**Read repair, hinted handoff, and compaction.** ScyllaDB implements the same anti-entropy toolkit Cassandra relies on for eventual consistency: hinted handoff for transient replica outages, read repair to reconcile divergent replicas discovered during a read, and repair processes to reconcile replicas that have drifted (ScyllaDB's own repair tooling, including incremental/row-level repair in newer versions, plays the same role as Cassandra's Merkle-tree repair). At the storage layer, ScyllaDB reads and writes SSTables in a format aiming for compatibility with Cassandra's, and it offers equivalent compaction strategies (size-tiered, leveled, time-window, plus ScyllaDB-specific refinements such as incremental compaction) so the same time-series or read-heavy tuning decisions you would make in Cassandra carry over conceptually.

**Net effect.** Where Cassandra scales a workload primarily by adding more JVM nodes and tuning heap/GC settings, ScyllaDB's shard-per-core design means a single beefy multi-core node can absorb far more concurrent work with fewer, larger nodes — the operational trade-off shifts from "many JVMs to tune" toward "fewer processes, more CPU-bound parallelism to schedule," which is the architectural basis for ScyllaDB's throughput and tail-latency claims relative to Cassandra.

## When to Use / When Not To

**Use ScyllaDB when:**
- You want Cassandra's data model, CQL, and multi-datacenter Dynamo-style architecture but need lower P99 latency and higher throughput per node, especially under high concurrency
- You are running (or migrating from) Cassandra and want to reduce fleet size/operational cost for the same workload without rewriting your data model
- You are migrating off DynamoDB and want to keep the DynamoDB API surface (via ScyllaDB Alternator) while gaining more control over infrastructure, cost, and multi-cloud/on-prem deployment
- You have latency-sensitive, high-throughput workloads — ad tech bidding, real-time recommendation, gaming leaderboards, IoT ingestion, fraud detection — where JVM GC pauses are a measurable problem in Cassandra
- You want to run large multi-core machines efficiently rather than horizontally scaling many smaller JVM nodes

**Avoid ScyllaDB when:**
- Your workload needs relational features — joins, multi-table transactions, ad hoc analytical queries — a wide-column store (Cassandra-compatible or not) is the wrong tool
- Your team is deeply invested in the Cassandra Java ecosystem (custom triggers, certain JVM-specific tooling, or third-party Cassandra-only extensions) that has no ScyllaDB equivalent
- Your scale genuinely does not need Cassandra-class throughput or availability — a smaller managed database (e.g. a managed PostgreSQL, or DynamoDB itself) may be operationally simpler
- Your data access patterns are unbounded/ad hoc rather than partition-key-first — the same query-first modeling discipline Cassandra requires still applies to ScyllaDB, since it shares the same data model

## Installation & Setup

**Docker one-liner** (single node, development mode):

```bash
docker run --name scylla -d -p 9042:9042 scylladb/scylla --smp 1 --overprovisioned 1
```

`--smp` controls how many shards (CPU cores) ScyllaDB will use; `--overprovisioned` tells ScyllaDB it is not the sole tenant on the machine, which is appropriate for a laptop/dev environment.

**Native install (Ubuntu/Debian, using the official ScyllaDB repository):**

```bash
sudo apt-get update
curl -sSf get.scylladb.com/server | sudo bash

# Run the setup wizard, which configures NUMA/CPU pinning, I/O scheduler, etc.
sudo scylla_setup

sudo systemctl start scylla-server
sudo systemctl status scylla-server
```

**macOS / any platform via Docker Compose (multi-node cluster for local testing):**

```bash
docker network create scylla-net
docker run --name scylla1 -d --network scylla-net scylladb/scylla --smp 1 --overprovisioned 1
docker run --name scylla2 -d --network scylla-net scylladb/scylla --smp 1 --overprovisioned 1 --seeds="$(docker inspect -f '{{.NetworkSettings.Networks.scylla-net.IPAddress}}' scylla1)"
```

**Connecting with cqlsh** (ScyllaDB ships a compatible cqlsh):

```bash
docker exec -it scylla cqlsh
```

```sql
-- Inside cqlsh, same CQL as Cassandra
DESCRIBE KEYSPACES;
SELECT * FROM system.clients;
```

## Working with Python

Because ScyllaDB is wire-compatible with the CQL protocol, the same `cassandra-driver` package used for Cassandra works unmodified. ScyllaDB also publishes a shard-aware fork (`scylla-driver`) that routes queries directly to the owning shard for lower latency, using an identical API.

```bash
pip install cassandra-driver
# or, for shard-aware routing on ScyllaDB specifically:
# pip install scylla-driver
```

### 1. Connecting to a cluster

```python
from cassandra.cluster import Cluster
from cassandra.auth import PlainTextAuthProvider

# Local dev cluster (e.g. the Docker container above)
cluster = Cluster(["127.0.0.1"], port=9042)
session = cluster.connect()

# Production-style connection to a multi-node ScyllaDB cluster
auth_provider = PlainTextAuthProvider(username="scylla", password="scylla_password")
cluster = Cluster(
    contact_points=["10.0.2.10", "10.0.2.11", "10.0.2.12"],
    port=9042,
    auth_provider=auth_provider,
)
session = cluster.connect()

print(session.execute("SELECT release_version FROM system.local").one())
cluster.shutdown()
```

### 2. Creating a keyspace and table with a proper partition/clustering key design

```python
from cassandra.cluster import Cluster

cluster = Cluster(["127.0.0.1"])
session = cluster.connect()

session.execute("""
    CREATE KEYSPACE IF NOT EXISTS clickstream
    WITH replication = {
        'class': 'NetworkTopologyStrategy',
        'datacenter1': 3
    }
""")
session.set_keyspace("clickstream")

# Partition key: (site_id) spreads writes evenly across shards/nodes.
# Clustering key: event_time DESC keeps each site's events pre-sorted,
# so "most recent clicks for a site" is a fast single-partition scan.
session.execute("""
    CREATE TABLE IF NOT EXISTS click_events (
        site_id     text,
        event_time  timestamp,
        event_id    uuid,
        user_id     text,
        page_url    text,
        PRIMARY KEY ((site_id), event_time, event_id)
    ) WITH CLUSTERING ORDER BY (event_time DESC)
""")
```

### 3. Inserting and querying with consistency level tuning

```python
from cassandra import ConsistencyLevel
from cassandra.query import SimpleStatement
from datetime import datetime, timezone
import uuid

insert_stmt = session.prepare("""
    INSERT INTO click_events (site_id, event_time, event_id, user_id, page_url)
    VALUES (?, ?, ?, ?, ?)
""")
insert_stmt.consistency_level = ConsistencyLevel.LOCAL_QUORUM

session.execute(insert_stmt, ("shop-01", datetime.now(timezone.utc), uuid.uuid4(), "user-88213", "/checkout"))

# Low-latency read tuned for a real-time dashboard -- LOCAL_ONE trades a
# small consistency window for the lowest possible read latency, which
# ScyllaDB's shard-aware driver can route directly to the owning shard.
read_stmt = SimpleStatement(
    "SELECT event_time, user_id, page_url FROM click_events WHERE site_id = %s LIMIT 20",
    consistency_level=ConsistencyLevel.LOCAL_ONE,
)
for row in session.execute(read_stmt, ("shop-01",)):
    print(row.event_time, row.user_id, row.page_url)
```

### 4. Advanced example: high-throughput batched writes for a wide-row time-series model

```python
from cassandra import ConsistencyLevel
from cassandra.query import BatchStatement, BatchType
from datetime import datetime, timezone
import uuid

# Bucket by (site_id, day) to keep partitions bounded regardless of traffic
# volume -- a busy site generating millions of events/day still gets a
# fresh, bounded partition every day rather than one unbounded partition.
session.execute("""
    CREATE TABLE IF NOT EXISTS click_events_by_day (
        site_id     text,
        day_bucket  text,       -- e.g. '2026-08-19'
        event_time  timestamp,
        event_id    uuid,
        user_id     text,
        page_url    text,
        PRIMARY KEY ((site_id, day_bucket), event_time, event_id)
    ) WITH CLUSTERING ORDER BY (event_time DESC)
""")

insert_stmt = session.prepare("""
    INSERT INTO click_events_by_day
        (site_id, day_bucket, event_time, event_id, user_id, page_url)
    VALUES (?, ?, ?, ?, ?, ?)
""")

# UNLOGGED batch of writes that all share the same partition key --
# ScyllaDB's shard-per-core design lets a single shard absorb this whole
# batch without contending with other shards, maximizing write throughput.
batch = BatchStatement(batch_type=BatchType.UNLOGGED, consistency_level=ConsistencyLevel.LOCAL_QUORUM)

now = datetime.now(timezone.utc)
day_bucket = now.strftime("%Y-%m-%d")
for i in range(50):
    batch.add(
        insert_stmt,
        ("shop-01", day_bucket, now, uuid.uuid4(), f"user-{88000 + i}", "/product/123"),
    )

session.execute(batch)
print("Batched 50 click events into a single (site_id, day_bucket) partition")
```

## Project Ideas

1. **Real-time ad-bidding / clickstream analytics pipeline.** Model events as `PRIMARY KEY ((site_id, day_bucket), event_time, event_id)` so partitions stay bounded per day even under very high event volume, and rely on ScyllaDB's low, predictable P99 latency to keep a real-time bidding or personalization service within its latency budget — a scenario where Cassandra's occasional JVM GC pause would blow the SLA.

2. **DynamoDB migration via ScyllaDB Alternator.** For a team currently on DynamoDB hitting cost or vendor lock-in concerns, stand up ScyllaDB with the Alternator (DynamoDB-API-compatible) interface enabled, point the existing application's DynamoDB SDK calls at it with minimal code changes, and design tables around the same partition-key/sort-key discipline DynamoDB already required — turning a migration project into largely a connection-string and IAM change rather than a rewrite.

3. **IoT / sensor fleet ingestion at fleet scale.** Use `PRIMARY KEY ((device_id, day_bucket), reading_time)` for bounded, time-bucketed partitions, batch same-partition writes (as in the advanced example above) to exploit shard-per-core write locality, and use `LOCAL_QUORUM` writes with `LOCAL_ONE` reads for dashboards — leveraging ScyllaDB's ability to run fewer, larger, more fully-utilized nodes than an equivalent Cassandra cluster for the same ingestion rate.

## Official Resources

- Homepage: https://www.scylladb.com/
- Documentation: https://docs.scylladb.com/
- Shard-per-core architecture: https://www.scylladb.com/product/technology/shard-per-core-architecture/
- Seastar framework (shared-nothing design): https://seastar.io/shared-nothing/
- ScyllaDB vs. Apache Cassandra comparison: https://www.scylladb.com/compare/scylladb-vs-apache-cassandra/
- Compaction reference: https://docs.scylladb.com/manual/stable/cql/compaction.html
