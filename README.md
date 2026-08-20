# The Data Scientist's Database Handbook

A practical, comprehensive reference to every major category of database technology a data scientist or data engineer will encounter — relational, NoSQL (document, key-value, wide-column, graph), time-series, search, vector, and cloud data warehouses. Each chapter covers what the technology is, its architecture, when (and when not) to reach for it, working Python code, and portfolio-worthy project ideas. All technical claims were checked against each product's official documentation at the time of writing (August 2026).

## How to Read This Book

You don't need to read it cover to cover. If you already know which category of problem you have, jump to that part. If you're not sure, start with [Part II — NoSQL Overview](02-nosql-overview.md): it gives you a decision framework (including the CAP/PACELC tradeoffs) for picking a data model before you pick a product.

As a rule of thumb:

| Your problem shape | Start here |
|---|---|
| Structured, transactional data with relationships and strong consistency needs | Part I — Relational |
| Flexible/nested schemas, rapid iteration | Part III — Document Stores |
| Sub-millisecond lookups, caching, counters, leaderboards | Part IV — Key-Value Stores |
| Massive write throughput, must never go down | Part V — Wide-Column Stores |
| Highly connected data, traversals, fraud/recommendation graphs | Part VI — Graph |
| Timestamped metrics, IoT, financial ticks, observability | Part VII — Time-Series |
| Full-text search, log analytics, faceted product search | Part VIII — Search Engines |
| Embeddings, semantic search, RAG, recommendation via similarity | Part IX — Vector Databases |
| Large-scale analytics/BI over historical data, ML feature pipelines | Part X — Cloud Data Warehouses |

## Table of Contents

### Part I — Relational Databases
- [PostgreSQL](01-relational/postgresql.md)
- [MySQL](01-relational/mysql.md)
- [SQLite](01-relational/sqlite.md)

### Part II — NoSQL: An Overview
- [NoSQL Databases: An Overview](02-nosql-overview.md) — taxonomy, CAP/PACELC, and a model-selection framework

### Part III — Document Stores
- [MongoDB](03-document-stores/mongodb.md)
- [Apache CouchDB](03-document-stores/couchdb.md)

### Part IV — Key-Value Stores
- [Redis](04-key-value/redis.md)
- [Memcached](04-key-value/memcached.md)

### Part V — Wide-Column Stores
- [Apache Cassandra](05-wide-column/cassandra.md)
- [ScyllaDB](05-wide-column/scylladb.md)

### Part VI — Graph Databases
- [Amazon Neptune](06-graph/neptune.md)

### Part VII — Time-Series Databases
- [InfluxDB](07-time-series/influxdb.md)
- [TimescaleDB](07-time-series/timescaledb.md)

### Part VIII — Search Engines
- [Elasticsearch](08-search/elasticsearch.md)
- [OpenSearch](08-search/opensearch.md)

### Part IX — Vector Databases
- [FAISS](09-vector/faiss.md)
- [Chroma](09-vector/chroma.md)
- [LanceDB](09-vector/lancedb.md)
- [Pinecone](09-vector/pinecone.md)
- [Qdrant](09-vector/qdrant.md)

### Part X — Cloud Data Warehouses
- [Snowflake](10-warehouse/snowflake.md)
- [Google BigQuery](10-warehouse/bigquery.md)

## Chapter Structure

Every product chapter follows the same template, so you can jump between chapters without re-orienting:

1. **Overview** — what it is, why it exists, where it fits
2. **Key Features** — concrete, specific capabilities (not marketing language)
3. **Architecture Notes** — how it actually works internally
4. **When to Use / When Not To** — honest tradeoffs
5. **Installation & Setup** — Docker + native install + CLI connection
6. **Working with Python** — runnable code: connect, CRUD, an advanced/differentiating example
7. **Project Ideas** — 2-3 concrete builds that showcase the database's strengths
8. **Official Resources** — links to the primary sources used

## Quick-Reference: All 20 Technologies at a Glance

| Database | Category | Data Model | Deployment |
|---|---|---|---|
| PostgreSQL | Relational | Tables/rows, extensible (JSONB, extensions) | Self-hosted or managed |
| MySQL | Relational | Tables/rows | Self-hosted or managed |
| SQLite | Relational | Tables/rows | Embedded (in-process) |
| MongoDB | Document | JSON-like BSON documents | Self-hosted or Atlas (managed) |
| CouchDB | Document | JSON documents, multi-master replication | Self-hosted or managed |
| Redis | Key-Value | In-memory data structures | Self-hosted or managed |
| Memcached | Key-Value | Simple in-memory cache | Self-hosted or managed |
| Cassandra | Wide-Column | Partition/clustering key rows | Self-hosted |
| ScyllaDB | Wide-Column | Cassandra-compatible, shard-per-core | Self-hosted or managed |
| Amazon Neptune | Graph | Property graph + RDF | Fully managed (AWS) |
| InfluxDB | Time-Series | Timestamped measurements/tags | Self-hosted or managed |
| TimescaleDB | Time-Series | Hypertables (Postgres extension) | Self-hosted or managed |
| Elasticsearch | Search | Inverted index over JSON docs | Self-hosted or Elastic Cloud |
| OpenSearch | Search | Inverted index over JSON docs (Apache 2.0 fork) | Self-hosted or managed |
| FAISS | Vector | Raw vector index (library, not a server) | Embedded (in-process) |
| Chroma | Vector | Embeddings + metadata collections | Embedded or client-server |
| LanceDB | Vector | Lance columnar format | Embedded or cloud |
| Pinecone | Vector | Managed vector index | Fully managed (SaaS) |
| Qdrant | Vector | HNSW vector index + payload | Self-hosted or managed cloud |
| Snowflake | Data Warehouse | Columnar, storage/compute separated | Fully managed (SaaS) |
| BigQuery | Data Warehouse | Columnar, serverless (Dremel) | Fully managed (GCP) |

---

*Compiled as a living reference — verify version-specific details (query languages, pricing models, and API signatures) against the official docs linked in each chapter, since these products evolve quickly.*
