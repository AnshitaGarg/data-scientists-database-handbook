# LanceDB

## Overview

**LanceDB** is an embedded vector database built directly on top of **Lance**, an open-source columnar storage format designed specifically for AI/ML workloads (the analogue of what Parquet is for traditional analytics, but optimized for random access, vector columns, and multimodal blobs like images and audio rather than purely tabular scans). This foundation is what distinguishes LanceDB from both FAISS (a library with no storage format of its own) and Chroma (which is not tied to a specific columnar file format): LanceDB's tables *are* Lance datasets on disk (or in object storage), which gives it properties few other vector stores have out of the box — instant, zero-copy dataset versioning, efficient storage and random-access of large multimodal columns (images, video frames, audio, embeddings) side by side, and SQL-style filtering as a native part of the storage engine rather than a bolted-on feature.

Like Chroma, LanceDB is a full vector *database*, not merely an ANN library: it manages persistence, schema, and querying for you. Unlike Chroma, its primary architectural identity is "a database on top of a versioned, multimodal columnar format," which makes it a natural fit for teams that also need to manage large raw datasets (images, video, text, tabular features) alongside their embeddings, and that want dataset versioning/time-travel as a core capability rather than an add-on. LanceDB is usable as an **embedded library** (no server process required, similar to SQLite or DuckDB) for local development, and also offers a managed **cloud/enterprise** deployment for production scale — described by the project as an "AI-native multimodal lakehouse" that unifies vector search, full-text search, SQL filtering, and feature engineering over one underlying dataset.

## Key Features

- **Built on the Lance columnar format** — an open-source, Arrow-compatible on-disk format designed for fast random access and efficient storage of vector columns alongside other data types, unlike row-oriented or purely in-memory vector stores.
- **Embedded, serverless architecture** — `lancedb.connect("path/or/uri")` opens a local directory or an object-store URI (S3, GCS, Azure Blob) directly, with no separate database server process required for local/embedded use.
- **Zero-copy, automatic dataset versioning** — every write creates a new immutable version of the table; you can list versions, check out a historical version, or time-travel a query to a point in the dataset's history, all without duplicating the underlying data.
- **Branching / shallow cloning** — Lance's versioning model extends toward "Git for AI data," allowing lightweight forks of a dataset for experimentation without copying storage.
- **Multimodal data support** — a single table can store vector columns, scalar/text columns, and large binary blobs (images, audio, video frames) together, which matters for pipelines that need to keep embeddings tied to their source media.
- **SQL-like filtering (`where`) integrated with vector search** — filter predicates run as part of the same query as the nearest-neighbor search (e.g., `table.search(vec).where("category = 'shoes'").limit(10)`), rather than as a separate post-filter pass.
- **Multiple ANN index types** — including IVF_PQ and HNSW-based indexes, so you can tune the speed/recall/memory trade-off similarly to how you would with FAISS, but managed through the table API.
- **Full-text and hybrid search** — native support for keyword/BM25-style full-text search alongside vector search, enabling hybrid retrieval within a single query.
- **Multi-language SDKs** — official client libraries for Python, JavaScript/TypeScript, Rust, and Java, all operating on the same underlying Lance dataset.
- **Schema evolution without full rewrites** — add or compute derived columns (e.g., `add_columns`) on existing tables without rewriting the entire dataset.
- **Scales from laptop to lakehouse** — the same embedded API is designed to scale to very large datasets (the project cites handling 100B+ rows per table) by reading data lazily from object storage rather than requiring everything to fit in memory.
- **Open-source core + managed cloud/enterprise options** — usable entirely locally and open source, with LanceDB Cloud/Enterprise available for managed, scaled deployments.

## Architecture Notes

LanceDB's approach to ANN search covers the same algorithmic ground as FAISS (IVF partitioning, PQ compression, HNSW graphs) but the crucial architectural difference is *where the vectors live*: they are columns inside a Lance dataset on disk or in object storage, not an in-memory-only structure you must reload and rebuild by hand.

- **Storage-first design**: a LanceDB table is a Lance dataset — data is stored in columnar fragments with rich metadata (a "manifest") describing schema and fragment layout. Reads can be highly selective (project only the columns/rows needed), which is what allows LanceDB to combine large multimodal blob storage with fast vector search on the same table without loading everything into memory.
- **Versioning as a storage primitive, not a feature bolted on top**: because Lance never mutates data in place — every insert/update/delete produces a new manifest version pointing at (mostly reused) data fragments — "checking out" an old version, listing version history, or restoring a version are cheap metadata operations rather than expensive data copies. This is fundamentally different from FAISS (no versioning at all) or a typical vector database that would need explicit snapshotting logic.
- **Index building**: like FAISS, LanceDB must build an ANN index (e.g., IVF_PQ) over a vector column to get sub-linear search; before an index is built, `search()` on a small table falls back to an exact/brute-force scan. Once built, the index is itself stored as part of the Lance dataset, so it persists and versions along with the data.
- **Query execution combines vector search, filters, and full-text in one path**: a `.search(vector).where(predicate).limit(k)` call plans the ANN search and the scalar predicate together (predicate pushdown into the storage layer where possible), rather than running an unfiltered top-k search and discarding non-matching results afterward — important for both correctness (you might otherwise get fewer than *k* results after filtering) and performance at scale.
- **Object-storage-native**: because reads are done by fetching only the needed Lance fragments/pages, LanceDB tables can live directly in S3/GCS/Azure without a running database server, which is central to its "lakehouse" positioning — the same data can be queried by embedded LanceDB clients or by other tools that understand Arrow/Lance.

## When to Use / When Not To

**Use LanceDB when:**
- You need dataset versioning / time-travel over your embeddings and metadata as a first-class feature (e.g., reproducing exactly which vectors were searched at a past point in time, or A/B testing embedding model changes on branches of the same dataset).
- Your application is inherently multimodal — you want to store raw images/audio/video alongside their embeddings and other structured metadata in one place, and query across all of it.
- You want an embedded, serverless vector database (no server process to run locally) that can also scale up to querying data directly in object storage without a separate migration step.
- You want native SQL-style filtering fused into the same query as vector search, and possibly full-text/hybrid search in the same table.

**Avoid / reconsider LanceDB when:**
- You need the absolute lowest-level, most battle-tested, algorithm-by-algorithm control over ANN indexing (especially GPU-heavy workloads) — FAISS remains the reference implementation there.
- Your team already has significant operational experience and tooling around Chroma (or another vector DB) and doesn't need Lance's multimodal/versioning capabilities — switching has a real migration cost.
- You need a mature, widely-adopted client-server deployment story with a very large existing production track record; LanceDB (and Lance) are newer than FAISS and still evolving, though adoption is growing quickly.

## Installation & Setup

```bash
# Embedded library — no server required
pip install lancedb

# Optional: embedding model + Arrow ecosystem helpers commonly used alongside it
pip install sentence-transformers pandas pyarrow
```

LanceDB can connect to a local directory or directly to an object-store URI:

```python
import lancedb

# Local, embedded (creates/opens a directory of Lance files)
db = lancedb.connect("./lancedb_data")

# Or directly against object storage, no server needed
# db = lancedb.connect("s3://my-bucket/lancedb_data")
```

For managed, scaled deployments, LanceDB Cloud/Enterprise is available (see official resources below) — the same client API is used, only the connection URI/credentials change.

## Working with Python

### 1. Creating/loading a table

```python
import lancedb

db = lancedb.connect("./lancedb_data")

# mode="overwrite" recreates the table; use mode="create" (default)
# for a fresh table, or open an existing one directly by name.
if "documents" in db.table_names():
    table = db.open_table("documents")
else:
    table = None  # created on first insert, see below
```

### 2. Adding vectors/embeddings

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

documents = [
    "LanceDB is built on the Lance columnar format.",
    "FAISS is a low-level library for approximate nearest-neighbor search.",
    "Chroma is a vector database purpose-built for RAG applications.",
]
sources = ["lancedb.md", "faiss.md", "chroma.md"]

embeddings = model.encode(documents, normalize_embeddings=True).tolist()

data = [
    {"id": i, "text": doc, "source": src, "vector": vec}
    for i, (doc, src, vec) in enumerate(zip(documents, sources, embeddings))
]

table = db.create_table("documents", data=data, mode="overwrite")
```

### 3. Similarity search query (top-k nearest neighbors)

```python
query = "Which tool uses a columnar storage format?"
query_vector = model.encode([query], normalize_embeddings=True).tolist()

results = (
    table.search(query_vector)
    .limit(2)
    .select(["text", "source", "_distance"])
    .to_pandas()
)
print(results)
```

### 4. Advanced example — versioned dataset queries and filtered multimodal search

LanceDB's automatic versioning lets you query the table as it existed at a prior point in time — useful for reproducing a past RAG answer or auditing what data was available during a previous run — combined with SQL-style filtering fused into the vector search itself.

```python
import lancedb

db = lancedb.connect("./lancedb_data")
table = db.open_table("documents")

# --- Filtered vector search: SQL-like predicate runs alongside ANN search ---
query_vector = model.encode(
    ["a database built for multimodal AI data"], normalize_embeddings=True
).tolist()[0]

filtered_results = (
    table.search(query_vector)
    .where("source != 'faiss.md'")   # exclude a specific source at query time
    .limit(5)
    .to_pandas()
)

# --- Add a new record, creating a new dataset version ---
new_doc = "LanceDB supports time travel: querying any prior table version."
table.add([{
    "id": 99,
    "text": new_doc,
    "source": "lancedb.md",
    "vector": model.encode([new_doc], normalize_embeddings=True).tolist()[0],
}])

# --- Inspect and time-travel across versions ---
versions = table.list_versions()
for v in versions:
    print(v["version"], v["timestamp"])

earlier_version = versions[0]["version"]
table_at_earlier_version = table.checkout(earlier_version)
historical_results = (
    table_at_earlier_version.search(query_vector).limit(5).to_pandas()
)
# `historical_results` reflects the table's contents *before* the new
# document was added — reproducible retrieval over a specific point in time.

# Return the table handle to the latest version for normal use
table.checkout_latest()
```

## Project Ideas

1. **Reproducible RAG knowledge base with audit trail** — Build a RAG pipeline where every ingestion run creates a new Lance table version; use `list_versions()`/`checkout()` to let auditors or debugging tools re-run a past query against exactly the data available at that time, proving what context an LLM answer was actually generated from. Data flow: document batch → embeddings → `table.add()` (new version created automatically) → query time records the current version alongside the LLM answer → later replay via `checkout(version)` + `search()`.

2. **Multimodal product search (text + image embeddings)** — Store product records with both a text-description embedding and an image embedding (e.g., from CLIP) as separate vector columns in one Lance table, along with the raw image bytes/URI and structured metadata (price, category, in-stock). Support "search by text" and "search by uploaded photo" against the same table. Data flow: product catalog → CLIP text/image encoders → combined multimodal Lance table → user text query or uploaded image → corresponding embedding → `table.search(vector, vector_column_name=...)` with a `where` filter (e.g., `in_stock = true`) → ranked product results.

3. **Feature-store-style recommendation engine with schema evolution** — Store user/item interaction embeddings in LanceDB, periodically recompute derived features (e.g., popularity scores) using `add_columns` without rewriting the whole dataset, and combine SQL filters (recency, category) with vector similarity to generate candidate recommendations. Data flow: interaction logs → embedding model → LanceDB table → scheduled job adds/updates derived feature columns → recommendation service queries `table.search(user_vector).where(...)` → candidate items → downstream ranking model.

## Official Resources

- Product site: https://lancedb.com/
- Documentation: https://docs.lancedb.com/ and https://lancedb.github.io/lancedb/
- GitHub repository (LanceDB): https://github.com/lancedb/lancedb
- GitHub repository (Lance format): https://github.com/lancedb/lance
- Python API reference: https://lancedb.github.io/lancedb/python/python/
