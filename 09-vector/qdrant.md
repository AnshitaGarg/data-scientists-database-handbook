# Qdrant

## Overview

Qdrant is an open-source vector database and similarity search engine written in Rust. Unlike Pinecone, it is not tied to a single deployment model: you can run it locally via Docker for development, self-host it on your own servers or Kubernetes cluster for full infrastructure control, or use **Qdrant Cloud**, the company's managed offering, when you want the same engine without operating it yourself. This dual nature — open-source core plus optional managed cloud — is Qdrant's central positioning against fully proprietary services like Pinecone.

Qdrant stores each vector alongside a JSON-like **payload** and exposes a rich filtering API over that payload, making it well suited for workloads that mix semantic similarity with structured constraints (e.g., "similar products, but only in stock, under $50, in category X"). It supports both dense vector search (via HNSW) and sparse vector search (for lexical/BM25-style signals), and can fuse the two in a single hybrid query.

Teams choose Qdrant when they want an open-source, auditable, self-hostable vector engine — for data residency requirements, cost control at scale, air-gapped deployments, or simply to avoid vendor lock-in — while still having the option to offload operations to Qdrant Cloud later without changing client code. The trade-off versus Pinecone is that self-hosting means you own capacity planning, upgrades, and cluster operations unless you pay for the managed cloud tier.

## Key Features

- **HNSW-based indexing** — approximate nearest-neighbor search using Hierarchical Navigable Small World graphs, with tunable parameters (`m`, `ef_construct`, `full_scan_threshold`) exposed directly to the user.
- **Payload storage and filtering** — arbitrary JSON payloads attached to each point, filterable with `Filter`/`FieldCondition`/`MatchValue` and range, geo, and full-text conditions, combinable via `must`/`should`/`must_not`.
- **Quantization options** — scalar (`ScalarQuantization`, e.g., INT8), binary (`BinaryQuantization`), and product quantization to shrink memory footprint, with an `always_ram` flag to control whether quantized vectors are kept in RAM even when raw vectors are on disk.
- **On-disk vs in-memory storage** — per-collection control via `on_disk=True/False` on `VectorParams`, letting you trade RAM usage for latency on a collection-by-collection or even vector-by-vector basis (useful with named vectors).
- **Distributed deployment** — native clustering with automatic sharding and replication across nodes, consensus managed via Raft, for horizontal scaling and high availability.
- **Sparse + dense hybrid search** — named vector configs allow a single point to hold both a dense embedding and a sparse vector (e.g., BM25/SPLADE-style), queried together via `Prefetch` and fusion methods like Reciprocal Rank Fusion (`RrfQuery`).
- **Named/multi-vector points** — a single collection can store multiple named vectors per point (e.g., "title" and "body" embeddings, or dense + sparse), each independently indexed.
- **Filterable HNSW** — Qdrant applies payload filters directly during graph traversal rather than pre/post-filtering naively, avoiding the common "filtered search returns too few results" problem.
- **Snapshots and backups** — built-in collection snapshotting for backup/restore and moving collections between clusters.
- **gRPC and REST APIs** — the `qdrant-client` Python package wraps both, and can also compute vector search locally in-memory for testing without a server.
- **Multitenancy support** — payload-based partitioning (a `tenant_id` field with a payload index) as a lower-overhead alternative to one-collection-per-tenant.
- **Web UI** — a built-in dashboard (served alongside the Docker container) for inspecting collections, running queries, and visualizing points.

## Architecture Notes

**Indexing:** Qdrant's default and primary index structure is HNSW, built per-segment over each collection's vectors. Users directly configure HNSW behavior through `HnswConfigDiff` (`m` — graph connectivity, `ef_construct` — build-time search breadth, `full_scan_threshold` — below this point count, Qdrant does a brute-force scan instead of using the graph, which is cheaper for small filtered subsets). Filters are integrated into graph traversal, so a metadata-filtered query does not need to over-fetch and discard unmatched candidates the way naive post-filtering would.

**Sharding/scaling:** Collections are split into shards (configurable `shard_number`), each of which can be further replicated (`replication_factor`) across nodes in a Qdrant cluster. Cluster membership and shard placement are coordinated via a Raft consensus protocol, allowing nodes to be added or removed with automatic shard rebalancing. A single-node deployment (e.g., the Docker quickstart) simply runs with one shard and no replication; multi-node clusters are opt-in via configuration, not a separate product tier.

**Deployment model:** Self-hostable by default — Qdrant ships as a single Rust binary/Docker image with local storage on disk (`qdrant_storage` volume) and no external dependencies. Qdrant Cloud offers the identical engine as a managed service (with additional cluster-management UI, auto-scaling, and backups) for teams that want to avoid operating it themselves; the client API is the same in both cases, so switching from self-hosted to cloud (or back) requires only changing the connection URL/API key.

## When to Use / When Not To

**Use Qdrant when:**
- You need self-hosting for data residency, compliance, air-gapped environments, or to avoid recurring managed-service costs at scale.
- Your workload needs heavy payload filtering combined with vector search (e-commerce facets, access-control constraints, geo filters).
- You want hybrid dense+sparse retrieval in a single system rather than stitching together a vector store and a separate keyword search engine.
- You need to tune index/memory trade-offs explicitly (quantization, on-disk vectors, HNSW parameters) for cost-sensitive, large-scale deployments.
- You want the option to start local (Docker) and later move to a managed cluster (Qdrant Cloud) without changing your data model or client code.

**Avoid Qdrant when:**
- You want zero infrastructure ownership and are fine with a fully proprietary SaaS billing/operations model (Pinecone may be simpler in that case).
- Your team lacks the capacity to operate a self-hosted database and doesn't want to pay for Qdrant Cloud either.
- You need deeply integrated, first-party embedding/reranking models baked into the vector store itself with no setup (Pinecone's integrated inference covers this more directly out of the box).

## Installation & Setup

### Local (Docker)

```bash
# Pull and run Qdrant with persistent local storage
docker run -p 6333:6333 -p 6334:6334 \
    -v "$(pwd)/qdrant_storage:/qdrant/storage:z" \
    qdrant/qdrant
```

- Port `6333` serves the REST API and web dashboard (`http://localhost:6333/dashboard`).
- Port `6334` serves gRPC.
- The mounted volume persists collections and points across container restarts.

```bash
pip install qdrant-client
```

### Managed cloud option

For production without self-hosting, create a cluster in Qdrant Cloud (https://cloud.qdrant.io/), which provisions a Qdrant cluster and gives you a URL and API key:

```python
from qdrant_client import QdrantClient

client = QdrantClient(
    url="https://YOUR-CLUSTER-URL.cloud.qdrant.io",
    api_key="YOUR_API_KEY",
)
```

## Working with Python

### 1. Connecting and creating a collection

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")  # local Docker instance

client.create_collection(
    collection_name="documents",
    vectors_config=models.VectorParams(
        size=768,                       # must match your embedding model's output size
        distance=models.Distance.COSINE  # COSINE, EUCLID, or DOT
    ),
)
```

### 2. Upserting vectors with payload

```python
from qdrant_client import models

client.upsert(
    collection_name="documents",
    wait=True,
    points=[
        models.PointStruct(
            id=1,
            vector=[0.05, 0.61, 0.76, 0.74] * 192,  # 768-dim example
            payload={"title": "Intro to RAG", "category": "tutorial", "year": 2024},
        ),
        models.PointStruct(
            id=2,
            vector=[0.19, 0.81, 0.75, 0.11] * 192,
            payload={"title": "Vector DB Internals", "category": "reference", "year": 2023},
        ),
    ],
)
```

### 3. Similarity search with metadata filtering

```python
from qdrant_client import models

query_vector = [0.2, 0.1, 0.9, 0.7] * 192

results = client.query_points(
    collection_name="documents",
    query=query_vector,
    query_filter=models.Filter(
        must=[
            models.FieldCondition(key="category", match=models.MatchValue(value="tutorial")),
            models.FieldCondition(key="year", range=models.Range(gte=2023)),
        ]
    ),
    with_payload=True,
    limit=5,
)

for point in results.points:
    print(point.id, point.score, point.payload)
```

### 4. Advanced example — hybrid dense+sparse search and quantization

**Hybrid search** — store both a dense embedding and a sparse (e.g., BM25/SPLADE-style) vector per point, and fuse rankings with Reciprocal Rank Fusion:

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="hybrid_documents",
    vectors_config={
        "dense": models.VectorParams(size=384, distance=models.Distance.COSINE),
    },
    sparse_vectors_config={
        "sparse": models.SparseVectorParams(),
    },
)

client.upsert(
    collection_name="hybrid_documents",
    points=[
        models.PointStruct(
            id=1,
            vector={
                "dense": [0.01, 0.45, 0.67] * 128,
                "sparse": models.SparseVector(indices=[1, 42, 100], values=[0.22, 0.8, 0.5]),
            },
            payload={"title": "Hybrid retrieval basics"},
        ),
    ],
)

results = client.query_points(
    collection_name="hybrid_documents",
    prefetch=[
        models.Prefetch(
            query=models.SparseVector(indices=[1, 42], values=[0.22, 0.8]),
            using="sparse",
            limit=20,
        ),
        models.Prefetch(
            query=[0.01, 0.45, 0.67] * 128,
            using="dense",
            limit=20,
        ),
    ],
    query=models.FusionQuery(fusion=models.Fusion.RRF),
    limit=10,
)
```

**Quantization for memory efficiency** — scalar INT8 quantization keeps a compressed copy of vectors in RAM while the full-precision vectors live on disk:

```python
client.create_collection(
    collection_name="documents_compact",
    vectors_config=models.VectorParams(
        size=1536,
        distance=models.Distance.COSINE,
        on_disk=True,  # raw vectors stored on disk, not RAM
    ),
    quantization_config=models.ScalarQuantization(
        scalar=models.ScalarQuantizationConfig(
            type=models.ScalarType.INT8,
            quantile=0.99,      # exclude the most extreme 1% of values from scaling
            always_ram=True,    # keep the quantized (compressed) copy in RAM for fast scoring
        )
    ),
)
```

This pattern — full vectors on disk, quantized vectors in RAM — lets a collection scale to far more points per node than storing full-precision vectors in RAM alone, at a small, usually acceptable, recall cost.

## Project Ideas

1. **RAG-based customer support bot** — Chunk knowledge-base articles and past resolved tickets, embed them with a sentence-transformer or hosted embedding API, and `upsert` into a Qdrant collection with payload fields like `product_area`, `doc_type`, and `last_updated`. Add a sparse vector (e.g., via a BM25/SPLADE encoder) alongside the dense embedding so the hybrid query in section 4 can catch exact keyword matches (error codes, product names) that pure semantic search might miss, then pass the fused top results to an LLM as context.

2. **Multi-tenant SaaS semantic search** — Rather than one collection per tenant, use a single collection with a `tenant_id` payload field and a payload index on it (`client.create_payload_index(collection_name=..., field_name="tenant_id", field_schema="keyword")`), then include `FieldCondition(key="tenant_id", match=MatchValue(value=tenant_id))` in every query filter. This keeps operational overhead low (one collection to manage) while Qdrant's filterable HNSW ensures tenant-scoped queries stay fast even as the collection grows. For customers needing hard isolation, fall back to one collection per tenant instead.

3. **Recommendation system** — Embed a product catalog into a Qdrant collection with payload fields (`category`, `price`, `in_stock`, `popularity`). For "similar items," query the nearest neighbors of the currently viewed item's vector with a filter excluding out-of-stock items. For large catalogs where memory is a concern, apply binary or scalar quantization (section 4) to keep the whole catalog's vectors resident in RAM cheaply. Use Qdrant's distributed mode (sharding + replication) to scale the recommendation service horizontally as catalog size and query volume grow.

## Official Resources

- Product site: https://qdrant.tech/
- Documentation home: https://qdrant.tech/documentation/
- Quickstart guide: https://qdrant.tech/documentation/quickstart/
- Hybrid queries / fusion: https://qdrant.tech/documentation/concepts/hybrid-queries/
- Quantization guide: https://qdrant.tech/documentation/guides/quantization/
- Distributed deployment: https://qdrant.tech/documentation/guides/distributed_deployment/
- Qdrant Cloud: https://cloud.qdrant.io/
- Python client source: https://github.com/qdrant/qdrant-client
