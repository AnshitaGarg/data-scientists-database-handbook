# Apache CouchDB

## Overview

Apache CouchDB is an open-source **document database** built around HTTP as its primary API and JSON as its native document format. Where many databases treat replication as an afterthought bolted onto a primarily single-master system, CouchDB was designed from the ground up around **multi-master, peer-to-peer replication** — any two CouchDB instances (or CouchDB and a compatible client like PouchDB running in a browser or mobile app) can synchronize with each other, in either direction, even after being offline for extended periods.

CouchDB emerged alongside MongoDB during the late-2000s document-database wave, but it took a distinctly different architectural path: it's implemented in Erlang (a language built for fault-tolerant, concurrent systems), uses a "crash-only," append-only storage design, and treats replication conflicts as a normal, expected state to be resolved deliberately rather than an error condition to be avoided.

## Key Features

- **Documents over HTTP.** Every database, document, and view is addressable and manipulable via a RESTful HTTP API — there's no separate binary wire protocol to learn; you can interact with CouchDB using `curl`.
- **Multi-master replication.** Any CouchDB node can replicate with any other, bidirectionally, making it a natural fit for offline-first and edge/mobile applications (in combination with PouchDB) that need to sync once connectivity returns.
- **Conflict as a normal state, not an error.** When the same document is edited independently on two replicas and they later sync, CouchDB stores **both** conflicting revisions rather than silently overwriting one. A deterministic algorithm picks the same "winner" on every replica (so all nodes agree), but the losing revision(s) remain available under `?conflicts=true` for the application to inspect and merge if the automatic choice isn't good enough.
- **MVCC (Multi-Version Concurrency Control).** Documents are updated via an optimistic, lockless model: every write must include the current revision (`_rev`); if it's stale, the write is rejected rather than silently overwriting a concurrent change.
- **Crash-only, append-only design.** CouchDB never overwrites committed data in place — updates append new B-tree nodes and commit via a two-step disk sync — which means the database can be killed at any point (power loss, crash) without running a separate repair/recovery step.
- **Built-in MapReduce views.** Secondary indexes and aggregations are defined as JavaScript (or Erlang/Query Server) map/reduce functions, incrementally maintained as documents change, and queryable concurrently with writes.
- **Mango queries.** A declarative, MongoDB-style JSON query language (`_find` endpoint) for ad hoc querying without having to hand-write a map/reduce view for every access pattern.
- **Erlang/OTP foundation.** Built on the same platform used for telecom-grade fault tolerance, using lightweight, isolated processes to avoid the kind of global locking that limits concurrency in some other systems.

## Architecture Notes

- **Storage.** Each database is a single append-only file on disk; documents and view indexes are stored in B-trees keyed by sequential update sequence IDs, which is what allows efficient, incremental change detection (`_changes` feed) and view rebuilding.
- **Replication model.** A "replicator" is simply an HTTP client that reads from a source database and writes to a target database — push replication (local → remote) and pull replication (remote → local) are symmetric operations, not distinct roles. This is what enables true multi-master topology: there is no single elected primary that all writes must go through.
- **Conflict resolution mechanics.** When divergent edits reach the same document ID, CouchDB builds a revision tree; the current conflicting revisions are the tree's leaf nodes. CouchDB deterministically marks one leaf as the "winner" (visible on a plain GET), while the others remain retrievable and must be explicitly merged and deleted (`"_deleted": true`) by application logic — CouchDB does not silently discard data on your behalf.
- **CAP/PACELC positioning.** CouchDB is built for an **AP** posture: because any replica can accept writes independently and replication is asynchronous and eventual, nodes remain available and responsive during a partition, at the cost of temporary divergence that must be reconciled after the fact. In PACELC terms this places CouchDB in the **PA/EL** region — it favors availability during partitions and low latency during normal operation, over strict, immediate consistency.
- **Clustering.** Modern CouchDB (2.x/3.x) supports a "shared-nothing" clustered mode that shards databases across multiple nodes for fault tolerance and horizontal scale, layered on top of the same core replication protocol used for standalone-to-standalone syncing.

## When to Use / When Not To

**Good fit:**
- Offline-first mobile or edge applications where devices need to keep working while disconnected and sync changes (including conflicting ones) once back online — especially in combination with PouchDB on the client.
- Multi-region deployments where you want writes accepted locally in every region without waiting on a single master, and are willing to handle occasional conflicts in application logic.
- Systems where an HTTP-native, curl-friendly API is valuable for integration, tooling, or operational simplicity.
- Append-heavy, audit-friendly workloads that benefit from CouchDB's crash-only, never-overwrite storage model.

**Poor fit / think twice:**
- Applications that need strong, immediate consistency across all replicas (e.g., financial ledgers, inventory counts with hard constraints) — CouchDB's eventual-consistency, conflict-as-normal-state model puts that burden on your application code.
- High-throughput analytical workloads needing a rich, server-side aggregation pipeline comparable to MongoDB's — CouchDB's MapReduce views and Mango queries are less expressive for complex multi-stage transformations.
- Very high write-volume, single-region OLTP systems where multi-master replication and conflict handling are unnecessary complexity rather than a benefit.
- Teams unwilling to write explicit conflict-resolution logic — CouchDB's model requires you to actively merge conflicting revisions; it won't do it for you beyond picking a default winner.

## Installation & Setup

**macOS (Homebrew):**
```bash
brew install couchdb
brew services start couchdb
```

**Debian/Ubuntu (apt):**
```bash
sudo apt update
sudo apt install -y curl apt-transport-https gnupg
curl -fsSL https://couchdb.apache.org/repo/keys.asc | sudo gpg --dearmor -o /usr/share/keyrings/couchdb-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb/ $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/couchdb.list
sudo apt update
sudo apt install -y couchdb
```

**Docker (fastest way to get a local instance running):**
```bash
docker run -d --name couchdb \
  -p 5984:5984 \
  -e COUCHDB_USER=admin \
  -e COUCHDB_PASSWORD=changeme \
  couchdb:3
```

After install, verify the server is up and create your first database via the HTTP API:
```bash
curl http://admin:changeme@localhost:5984/
curl -X PUT http://admin:changeme@localhost:5984/bookstore
```

**Python: talking to CouchDB.** Because CouchDB's API *is* HTTP, the most reliable, dependency-light way to work with it from Python is the `requests` library — no CouchDB-specific driver required. (Community packages like `couchdb` or `pycouchdb` wrap the same REST calls if you prefer an object-oriented client.)

```bash
pip install requests
```

## Working with Python

### Connecting and basic setup

```python
import requests

COUCH_URL = "http://admin:changeme@localhost:5984"
DB = "bookstore"

# Create the database (no-op / 412 if it already exists)
requests.put(f"{COUCH_URL}/{DB}")
```

### Inserting (creating) documents

```python
book = {
    "title": "The Data Scientist's Database Handbook",
    "author": "Various",
    "year": 2026,
    "tags": ["databases", "nosql", "reference"],
}

resp = requests.post(f"{COUCH_URL}/{DB}", json=book)
resp.raise_for_status()
print(resp.json())  # {'ok': True, 'id': '...', 'rev': '1-...'}

more_books = [
    {"title": "Learning CouchDB", "author": "J. Anderson", "year": 2010, "tags": ["couchdb"]},
    {"title": "Graph Databases", "author": "I. Robinson", "year": 2015, "tags": ["graph"]},
]
resp = requests.post(f"{COUCH_URL}/{DB}/_bulk_docs", json={"docs": more_books})
resp.raise_for_status()
```

### Querying with filters — Mango query

CouchDB's `_find` endpoint (Mango) provides declarative, JSON-based filtering without hand-writing a MapReduce view for every access pattern.

```python
query = {
    "selector": {
        "year": {"$gte": 2010, "$lte": 2022},
        "tags": {"$elemMatch": {"$eq": "couchdb"}},
    },
    "fields": ["_id", "title", "author", "year"],
    "sort": [{"year": "asc"}],
    "limit": 25,
}

resp = requests.post(f"{COUCH_URL}/{DB}/_find", json=query)
resp.raise_for_status()
for doc in resp.json()["docs"]:
    print(doc)
```

A Mango index makes the above query efficient at scale (otherwise CouchDB falls back to scanning `_all_docs`):
```python
index = {
    "index": {"fields": ["year", "tags"]},
    "name": "year-tags-index",
    "type": "json",
}
requests.post(f"{COUCH_URL}/{DB}/_index", json=index)
```

### MapReduce view (aggregation-style rollup)

```python
design_doc = {
    "views": {
        "books_by_tag": {
            "map": "function (doc) { if (doc.tags) { doc.tags.forEach(function(tag) { emit(tag, doc.year); }); } }",
            "reduce": "_count",
        }
    }
}
requests.put(f"{COUCH_URL}/{DB}/_design/reports", json=design_doc)

# Query the view, grouped by tag, to get a count per tag
resp = requests.get(
    f"{COUCH_URL}/{DB}/_design/reports/_view/books_by_tag",
    params={"group": "true"},
)
for row in resp.json()["rows"]:
    print(row)  # {"key": "couchdb", "value": 1}
```

### Advanced example — multi-master replication and conflict resolution (differentiator)

Set up replication between two databases (can be two local databases, or two entirely separate CouchDB servers/regions), then detect and resolve a conflict — the workflow that is CouchDB's core differentiator.

```python
import requests

COUCH_URL = "http://admin:changeme@localhost:5984"

# 1. Create a second "replica" database and start continuous, bidirectional
#    replication between it and our primary "bookstore" database.
requests.put(f"{COUCH_URL}/bookstore_replica")

requests.post(f"{COUCH_URL}/_replicate", json={
    "source": "bookstore",
    "target": "bookstore_replica",
    "continuous": True,
})
requests.post(f"{COUCH_URL}/_replicate", json={
    "source": "bookstore_replica",
    "target": "bookstore",
    "continuous": True,
})

# 2. Simulate a conflict: the same document edited independently on both
#    sides before either side has synced the other's change.
doc_id = "shared-doc-1"
requests.put(f"{COUCH_URL}/bookstore/{doc_id}", json={"title": "Original", "edits": 0})

# ... network partition happens here in practice; for demonstration we just
# fetch and diverge the doc on each "side" using its own _rev.
base = requests.get(f"{COUCH_URL}/bookstore/{doc_id}").json()
requests.put(f"{COUCH_URL}/bookstore/{doc_id}",
             json={**base, "title": "Edited on Node A", "edits": 1})

# 3. After replication catches up, ask CouchDB whether this document has
#    unresolved conflicting revisions.
doc_with_conflicts = requests.get(
    f"{COUCH_URL}/bookstore/{doc_id}", params={"conflicts": "true"}
).json()

if "_conflicts" in doc_with_conflicts:
    print("Conflicting revisions found:", doc_with_conflicts["_conflicts"])

    # 4. Resolve deliberately: fetch every losing revision, merge whatever
    #    application logic makes sense, then delete the losing branches.
    for rev in doc_with_conflicts["_conflicts"]:
        losing_doc = requests.get(
            f"{COUCH_URL}/bookstore/{doc_id}", params={"rev": rev}
        ).json()
        print("Losing revision content:", losing_doc)
        # Merge example: keep the higher 'edits' counter, then delete the branch
        requests.delete(
            f"{COUCH_URL}/bookstore/{doc_id}",
            params={"rev": rev},
        )
```

This is the key mental-model shift from a single-master document store: CouchDB never forces a "last write wins" outcome on you silently — it surfaces both versions and expects the application (or a human) to reconcile them, which is precisely what makes it viable for offline-first and multi-region write scenarios.

## Project Ideas

1. **Offline-first field data collection app.** Build a survey/inspection app (e.g., for field researchers or auditors) using PouchDB in the client so users can create and edit records with no connectivity, then sync to a central CouchDB instance whenever a network is available. Use CouchDB's conflict surfacing to handle the case where two field workers edited the same record while both were offline — a scenario a single-master database handles far more awkwardly.

2. **Multi-region content sync for a distributed team.** Run a CouchDB instance in each of two or three regions (or Docker containers standing in for regions), with continuous bidirectional replication between all of them, storing shared documents like configuration, wiki-style notes, or task lists. Demonstrate how writes succeed locally in every region even if the link between regions temporarily drops, and build a small conflict-resolution routine (like the one above) that merges divergent edits by a simple policy (e.g., union of list fields, most-recent-timestamp-wins for scalars).

3. **IoT edge-gateway buffering pipeline.** Have edge devices (or simulated ones) write sensor readings into a local CouchDB instance even when disconnected from the cloud, then replicate up to a central CouchDB cluster once connectivity is restored, using the `_changes` feed on the central side to trigger downstream processing (e.g., loading into an analytics store) only on newly arrived documents — showcasing CouchDB's append-only, incremental-changes design as the backbone of a resilient ingestion pipeline.

## Official Resources

- [Apache CouchDB — Official Site](https://couchdb.apache.org/)
- [CouchDB Documentation — Technical Overview](https://docs.couchdb.org/en/stable/intro/overview.html)
- [CouchDB Documentation — Installation](https://docs.couchdb.org/en/stable/install/index.html)
- [CouchDB Documentation — Replication and Conflicts](https://docs.couchdb.org/en/stable/replication/conflicts.html)
- [CouchDB Documentation — Mango Query (`_find`)](https://docs.couchdb.org/en/stable/api/database/find.html)
