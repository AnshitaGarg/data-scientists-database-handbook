# MongoDB

## Overview

MongoDB is a general-purpose **document database** that stores records as flexible, JSON-like documents (encoded internally as BSON — Binary JSON) instead of rows in fixed-schema tables. It was built to let developers model data the way their application code already thinks about it — as nested objects with arrays and sub-documents — rather than forcing that structure to be flattened across multiple relational tables and reassembled with joins.

MongoDB is one of the two databases most responsible for popularizing the document model during the NoSQL wave of the late 2000s (alongside CouchDB), and it has since grown into a full operational data platform: besides basic CRUD, a single MongoDB deployment can run rich aggregation pipelines, full-text and vector search, geospatial queries, time-series collections, and multi-document ACID transactions.

## Key Features

- **Flexible document model.** Documents are field/value pairs, and different documents in the same collection are not required to share the same fields — schemas can evolve without a blocking migration. Optional JSON Schema-based validation lets you enforce structure where you want it, without giving up flexibility everywhere else.
- **Rich query language.** Query documents by field, range, existence, array contents, geospatial location, and text search, using a query API that mirrors the shape of the documents themselves.
- **Aggregation framework.** A pipeline of composable stages (`$match`, `$group`, `$sort`, `$project`, `$lookup`, `$unwind`, etc.) for building analytics, reports, and transformations server-side, conceptually similar to a SQL `GROUP BY`/`JOIN` pipeline but expressed declaratively as pipeline stages.
- **Multi-document ACID transactions.** Transactions spanning multiple documents, collections, and (in sharded deployments) multiple shards, with full atomicity/consistency/isolation/durability guarantees when needed.
- **High availability via replica sets.** Data is replicated across a set of nodes; if the primary becomes unavailable, the replica set automatically elects a new primary, keeping writes available.
- **Horizontal scaling via sharding.** Collections can be partitioned across a cluster of machines based on a shard key, with automatic data distribution and rebalancing, plus zone sharding to control geographic placement of data.
- **Change streams.** Applications can subscribe to real-time data-change notifications on a collection, database, or deployment — the basis for event-driven architectures, live UI updates, and ETL/CDC (change-data-capture) pipelines.
- **Workload versatility.** A single deployment can serve OLTP-style document CRUD, aggregation/analytics, full-text search, vector search (for AI/RAG use cases), geospatial queries, and time-series data.

## Architecture Notes

- **Storage engine.** The default storage engine is **WiredTiger**, providing document-level concurrency control and compression.
- **Replica sets.** The unit of high availability is the replica set: one primary node accepts all writes, and secondary nodes replicate the primary's oplog (operations log) asynchronously. Reads can be directed to secondaries for read scaling, at the cost of potentially reading slightly stale data.
- **Sharded clusters.** For horizontal scale, a sharded cluster splits a collection's data across shards (each shard is itself a replica set) using ranges or hashes of a shard key. A `mongos` query router directs operations to the right shard(s) and merges results.
- **CAP/PACELC positioning.** MongoDB defaults to a **CP-leaning** posture: writes acknowledged with a majority write concern are durable across a majority of replica set members, and reads with majority read concern return only majority-committed data. This favors consistency over availability during a partition, though read/write concern levels are tunable toward lower latency (and weaker consistency) if the application prefers that trade-off — placing MongoDB roughly in the **PC/EC** region of PACELC by default, with room to move.
- **Change streams** are implemented on top of the replication oplog, so they require a replica set (or sharded cluster) — they aren't available on a lone standalone `mongod` without replication enabled.

## When to Use / When Not To

**Good fit:**
- Applications whose natural data unit is a nested object — user profiles, product catalogs, content management, orders, IoT device state — where embedding related data in one document avoids expensive joins.
- Products with evolving, semi-structured data models where schema migrations would otherwise slow down iteration.
- Workloads that need both transactional document operations and rich server-side analytics (aggregation pipeline) in the same system.
- Applications wanting event-driven reactivity (change streams) or hybrid needs like combining operational data with vector/full-text search in one platform.

**Poor fit / think twice:**
- Highly normalized, many-to-many relational data where the access pattern is dominated by complex, ad hoc joins across many entity types — a relational database is usually a more natural and better-optimized fit.
- Workloads requiring extremely high, uniform write throughput across a massive, ever-growing row count with simple, predictable access patterns — a wide-column store (e.g., Cassandra) is often a better specialized fit.
- Use cases needing native graph traversal (multi-hop relationship queries) as the primary access pattern — a graph database is purpose-built for that.
- Situations demanding the absolute highest write availability under partition, at any consistency cost — an AP-oriented store may suit better than MongoDB's default CP lean (though this is tunable).

## Installation & Setup

MongoDB Community Edition can be installed natively per-OS, or run instantly via Docker; MongoDB Atlas (the managed cloud service) is also an option if you don't want to self-host.

**macOS (Homebrew):**
```bash
brew tap mongodb/brew
brew install mongodb-community@8.0
brew services start mongodb-community@8.0
```

**Ubuntu/Debian (apt, official MongoDB repo):**
```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] \
  https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
```

**Docker (fastest way to get a local instance running):**
```bash
docker run -d --name mongodb -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=changeme \
  mongo:8.0
```

**Python driver:**
```bash
pip install pymongo
```

**Connecting to a self-managed instance:**
```python
from pymongo import MongoClient

client = MongoClient("mongodb://admin:changeme@localhost:27017/")
```

**Connecting to MongoDB Atlas (managed cloud):**
```python
from pymongo import MongoClient

uri = "mongodb+srv://<user>:<password>@<cluster-url>/?retryWrites=true&w=majority"
client = MongoClient(uri)
```

## Working with Python

### Connecting and basic setup

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["bookstore"]
books = db["books"]
```

### Inserting documents

```python
book = {
    "title": "The Data Scientist's Database Handbook",
    "author": "Various",
    "year": 2026,
    "tags": ["databases", "nosql", "reference"],
    "ratings": [4.5, 4.8, 4.2],
}
result = books.insert_one(book)
print("Inserted id:", result.inserted_id)

more_books = [
    {"title": "Learning MongoDB", "author": "A. Smith", "year": 2021, "tags": ["mongodb"]},
    {"title": "Graph Databases", "author": "I. Robinson", "year": 2015, "tags": ["graph"]},
]
books.insert_many(more_books)
```

### Querying with filters

```python
# Exact match
cursor = books.find({"author": "A. Smith"})

# Range + field projection
cursor = books.find(
    {"year": {"$gte": 2015, "$lte": 2022}},
    {"title": 1, "year": 1, "_id": 0},
)

# Match on an array field
cursor = books.find({"tags": "mongodb"})

for doc in cursor:
    print(doc)
```

### Aggregation pipeline

```python
pipeline = [
    {"$match": {"year": {"$gte": 2015}}},
    {"$unwind": "$tags"},
    {"$group": {
        "_id": "$tags",
        "book_count": {"$sum": 1},
        "avg_year": {"$avg": "$year"},
    }},
    {"$sort": {"book_count": -1}},
]

for result in books.aggregate(pipeline):
    print(result)
# e.g. {"_id": "mongodb", "book_count": 2, "avg_year": 2019.5}
```

### Advanced example — real-time change streams (differentiator)

Change streams let an application react to writes as they happen, without polling — the basis for event-driven pipelines, cache invalidation, or live dashboards. This requires the server to be running as a replica set (a single-node replica set is enough for local development).

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/?replicaSet=rs0")
db = client["bookstore"]
books = db["books"]

# Watch for inserts and updates on the 'books' collection
with books.watch(
    [{"$match": {"operationType": {"$in": ["insert", "update"]}}}]
) as stream:
    for change in stream:
        op = change["operationType"]
        doc_id = change["documentKey"]["_id"]
        print(f"[change stream] {op} on document {doc_id}")
        if op == "insert":
            print("New book:", change["fullDocument"]["title"])
```

## Project Ideas

1. **Content management system with polymorphic content types.** Model a blog/CMS where a single `content` collection stores articles, videos, and photo galleries as documents with different field sets (article has `body`/`readingTime`, video has `duration`/`transcodeStatus`). MongoDB's schema flexibility avoids needing a separate table per content type or a wide table full of nullable columns, while a JSON Schema validator on the collection keeps required base fields (title, author, publishedAt) consistent across all types.

2. **Real-time IoT telemetry dashboard.** Ingest sensor readings (`{device_id, timestamp, metric, value}`) into a MongoDB **time-series collection**, use the aggregation framework to compute rolling averages and anomaly thresholds per device, and use a **change stream** to push newly-ingested readings to a live dashboard (e.g., over WebSockets) the moment they land — demonstrating both the aggregation pipeline and change streams in one flow.

3. **E-commerce product catalog with embedded reviews and faceted search.** Store each product as a document embedding its variants (size/color) and recent reviews as sub-arrays, avoiding joins for the common "show product with its reviews" read path. Layer MongoDB's Atlas Search / full-text and vector search on top for a "find similar products" recommendation feature, showing how document, search, and vector workloads can coexist on one platform.

## Official Resources

- [MongoDB Manual — Introduction](https://www.mongodb.com/docs/manual/introduction/)
- [MongoDB Manual — Change Streams](https://www.mongodb.com/docs/manual/changeStreams/)
- [MongoDB Manual — Install Community Edition](https://www.mongodb.com/docs/manual/administration/install-community/)
- [PyMongo Driver Documentation](https://pymongo.readthedocs.io/)
- [MongoDB — NoSQL Explained](https://www.mongodb.com/resources/basics/databases/nosql-explained)
