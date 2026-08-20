# FAISS

## Overview

Modern machine learning systems represent unstructured data — text, images, audio, user behavior — as dense numerical vectors called **embeddings**, produced by neural network models (e.g., sentence-transformers, CLIP, OpenAI/Cohere embedding APIs). Two pieces of content are considered "similar" when their embeddings are close together in this high-dimensional vector space, typically measured with Euclidean (L2) distance, dot product, or cosine similarity.

The core computational problem is **nearest-neighbor search**: given a query vector, find the *k* vectors in a (possibly enormous) collection that are closest to it. Doing this exactly — brute-force comparison against every stored vector — is `O(n·d)` per query and becomes too slow once a collection reaches millions or billions of vectors. This is why the field relies on **Approximate Nearest Neighbor (ANN)** search: index structures that trade a small amount of recall for orders-of-magnitude speedups, using techniques such as inverted files (clustering + partial scans), graph-based navigation (HNSW), and vector compression (quantization). This entire category of tools — libraries and databases built around ANN search over embeddings — is often called "vector search" and is the retrieval backbone of recommendation systems, semantic search, reverse-image search, and Retrieval-Augmented Generation (RAG) for LLMs.

**FAISS (Facebook AI Similarity Search)** is the foundational library in this space. It is important to be precise about what FAISS actually is: **FAISS is a C++ library with Python bindings for computing and indexing nearest-neighbor structures in memory — it is not a standalone database server.** It has no built-in networking layer, no multi-user access control, no built-in persistence daemon, and no query language. You embed FAISS directly inside your own application process (or build one on top of it); if you need durability, concurrent client access, metadata storage, or a query API, you either build that layer yourself or you reach for a vector *database* (such as Chroma or LanceDB, covered in the following chapters) that may in fact use FAISS-like algorithms internally, or use FAISS as a library dependency. Think of FAISS as playing a role for vector search similar to what BLAS/LAPACK play for linear algebra: a highly optimized computational primitive, not an application.

Developed by Meta AI Research (FAIR), FAISS is the reference implementation for many ANN algorithms published in academic literature and is used at the core of numerous production systems and other vector databases.

## Key Features

- **Flat (exact) indexes** — `IndexFlatL2` / `IndexFlatIP` perform brute-force exact search; useful as a correctness baseline or for small datasets.
- **IVF (Inverted File) indexes** — `IndexIVFFlat`, `IndexIVFPQ`: partition the vector space into Voronoi cells via k-means, then search only the closest few cells (`nlist` / `nprobe` parameters), giving large speedups with tunable recall.
- **HNSW (Hierarchical Navigable Small World) graphs** — `IndexHNSWFlat`: a graph-based ANN structure offering very fast, high-recall search, popular for in-memory workloads.
- **Product Quantization (PQ)** and its variants (`IndexPQ`, `IndexIVFPQ`, fast-scan `PQ32x4fs`) — compress vectors into short codes, allowing indexes to hold far more vectors per byte of RAM at the cost of approximation.
- **Scalar quantization (SQ)** and **additive quantization (AQ)** — additional compression schemes for different accuracy/size trade-offs.
- **The `index_factory` string API** — build composite indexes declaratively, e.g. `faiss.index_factory(d, "OPQ16_64,IVF1024,PQ16x4fs")`, combining preprocessing (OPQ), partitioning (IVF), and compression (PQ) in one call.
- **GPU support** — single- and multi-GPU implementations of the core algorithms (`faiss-gpu` / `faiss-gpu-cuvs` packages), with automatic CPU↔GPU data transfer via `faiss.index_cpu_to_gpu`.
- **Multiple distance metrics** — L2, inner product / dot product (for cosine similarity after normalization), and L1/L∞ for specialized use cases.
- **Batch search and range search** — search many query vectors in one call, or retrieve all neighbors within a distance threshold rather than a fixed *k*.
- **ID-based filtering** — `IDSelector` mechanisms allow restricting search to (or excluding) a subset of vector IDs.
- **Index serialization** — `faiss.write_index` / `faiss.read_index` persist a built index to a single file, which is the closest thing FAISS has to "persistence" (there is no transaction log, no incremental durability guarantee, and no built-in metadata store alongside vectors).
- **On-disk index variants** — some index types support memory-mapped, larger-than-RAM operation, though this is less mature than the in-memory path.

## Architecture Notes

At its core, ANN search in FAISS is about avoiding a full linear scan while still returning (approximately) the true nearest neighbors:

- **Flat indexes** don't approximate anything — every query is compared against every stored vector. This is the ground truth used to measure recall of approximate indexes, and is fine up to roughly hundreds of thousands of vectors on CPU.
- **IVF (inverted file) indexes** first run k-means clustering over the dataset to produce `nlist` centroids ("coarse quantizer"). Each vector is assigned to its nearest centroid. At query time, FAISS only compares the query against vectors in the `nprobe` closest clusters instead of the whole dataset — turning an `O(n)` scan into roughly `O(n/nlist · nprobe)`. Increasing `nprobe` trades speed for recall.
- **PQ (product quantization)** splits each vector into sub-vectors and quantizes each sub-vector independently against a small codebook (typically 256 centroids per sub-vector, i.e., 8 bits). This lets FAISS store a 512-dimensional float32 vector (2KB) as, e.g., 16 bytes, and compute approximate distances via fast table lookups — the mechanism that lets IVFPQ indexes scale into the billions of vectors on a single machine's RAM.
- **HNSW** builds a multi-layer proximity graph, where upper layers have long-range links for coarse navigation and lower layers have short-range links for fine-grained search. A query greedily walks the graph from the top layer down, converging on the nearest neighbors in roughly logarithmic hops. HNSW generally gives the best speed/recall trade-off for in-memory datasets but has higher memory overhead and slower build/insert times than IVF.
- **Composite indexes** (e.g., `OPQ+IVF+PQ`) chain a rotation/preprocessing step (OPQ — Optimized Product Quantization, which rotates vectors to make PQ's independence assumption more accurate), a partitioning step, and a compression step, and are the pattern FAISS recommends for very large-scale deployments.

Because FAISS is a library, none of this is exposed behind a server or query language — your application code owns the index object, decides when to persist it (`write_index`), and is responsible for any metadata (e.g., mapping vector IDs back to source documents) since FAISS itself stores only vectors and integer IDs.

## When to Use / When Not To

**Use FAISS when:**
- You need the fastest, most memory-efficient ANN search achievable on CPU or GPU, and are comfortable managing the index lifecycle yourself.
- You're building a custom system (a search engine, a recommender, a research prototype) where FAISS is one component embedded in a larger application.
- You need GPU-accelerated search over tens of millions to billions of vectors.
- You want fine control over the exact index algorithm, quantization scheme, and memory footprint.
- You are prototyping or benchmarking ANN algorithms and want a broad menu of well-implemented options.

**Avoid / reconsider FAISS when:**
- You want a turnkey database with a query API, metadata filtering, multi-client access, or network access out of the box — use Chroma or LanceDB instead.
- Your team needs simple CRUD-style vector storage with automatic persistence and doesn't want to write index-management code.
- You need built-in support for hybrid (metadata + vector) filtering; FAISS's ID-selector filtering is far more primitive than a real database's filter engine.
- Multiple applications/processes need concurrent, safe read/write access to the same vector store.

## Installation & Setup

FAISS ships as prebuilt wheels/conda packages; building from source is only needed for custom CUDA setups.

```bash
# CPU-only (most common for prototyping and CPU-bound production)
pip install faiss-cpu

# GPU-accelerated (requires a compatible CUDA toolkit/driver)
pip install faiss-gpu

# Conda alternative (historically the more reliable install path)
conda install -c pytorch faiss-cpu
conda install -c pytorch faiss-gpu

# You'll typically also want an embedding model
pip install sentence-transformers numpy
```

There is no server or Docker image to run — FAISS is imported directly into your Python (or C++) process.

## Working with Python

### 1. Creating an index

```python
import faiss
import numpy as np

d = 384  # embedding dimensionality (e.g., all-MiniLM-L6-v2 output size)

# A simple exact-search baseline index
index = faiss.IndexFlatL2(d)
print(index.is_trained, index.ntotal)  # True, 0 (Flat indexes need no training)
```

### 2. Adding vectors/embeddings

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

documents = [
    "FAISS is a library for efficient similarity search.",
    "Chroma is a vector database built for RAG applications.",
    "LanceDB stores data in the columnar Lance format.",
    "Paris is the capital of France.",
]

embeddings = model.encode(documents, normalize_embeddings=True).astype("float32")
index.add(embeddings)  # vectors are appended, assigned sequential integer IDs 0..n-1
print(index.ntotal)  # 4
```

### 3. Similarity search query (top-k nearest neighbors)

```python
query = "What is a good tool for RAG?"
query_vec = model.encode([query], normalize_embeddings=True).astype("float32")

k = 2
distances, indices = index.search(query_vec, k)

for rank, (idx, dist) in enumerate(zip(indices[0], distances[0])):
    print(f"{rank + 1}. {documents[idx]!r}  (L2 distance={dist:.4f})")
```

### 4. Advanced example — building and querying an IVF+PQ index for large-scale search

For datasets in the tens of millions of vectors, a flat index is too slow and too large. An `IVFPQ` index partitions the space (IVF) and compresses each vector into short codes (PQ), enabling billion-scale search on a single machine.

```python
import faiss
import numpy as np

d = 384
n_train = 50_000
n_db = 1_000_000

# Simulated embeddings; in practice these come from your embedding model
train_vectors = np.random.random((n_train, d)).astype("float32")
db_vectors = np.random.random((n_db, d)).astype("float32")

nlist = 1024     # number of IVF partitions (coarse clusters)
m = 32           # number of PQ sub-quantizers (d must be divisible by m)
bits = 8         # bits per sub-quantizer code (256 centroids per sub-vector)

quantizer = faiss.IndexFlatL2(d)
index = faiss.IndexIVFPQ(quantizer, d, nlist, m, bits)

# IVFPQ requires a training step to learn the cluster centroids and PQ codebooks
index.train(train_vectors)

# Add the full database in batches (add() also works for the whole array at once)
batch_size = 100_000
for i in range(0, n_db, batch_size):
    index.add(db_vectors[i : i + batch_size])

# nprobe controls how many of the nlist clusters are scanned per query —
# higher nprobe = better recall, slower search
index.nprobe = 16

query_vectors = np.random.random((5, d)).astype("float32")
distances, indices = index.search(query_vectors, 10)
print(indices.shape)  # (5, 10)

# Persist the trained, populated index to disk for later reuse
faiss.write_index(index, "large_scale_ivfpq.index")
reloaded = faiss.read_index("large_scale_ivfpq.index")

# Equivalent construction via the index_factory string API:
index2 = faiss.index_factory(d, f"IVF{nlist},PQ{m}x{bits}")
```

## Project Ideas

1. **Semantic document search over a personal knowledge base** — Chunk a folder of PDFs/notes, embed each chunk with sentence-transformers, store vectors in an `IndexFlatL2` (or `IndexHNSWFlat` for larger corpora), and build a small CLI/Streamlit app that embeds a user query and returns the top-k matching chunks. Data flow: documents → chunker → embedding model → FAISS index → `write_index` for persistence between runs → query embedding → `search()` → map returned IDs back to original chunk text (you must maintain this ID→text mapping yourself, e.g., in a parallel list or SQLite table, since FAISS stores no metadata).

2. **Reverse image search engine** — Use a pretrained CLIP or ResNet model to embed a large image collection, index the embeddings with `IndexIVFPQ` for compactness, and let a user upload a query image to retrieve visually similar images. Data flow: image dataset → CLIP encoder → normalized embeddings → trained IVFPQ index (persisted to disk) → query image → CLIP encoder → `search()` → display retrieved image thumbnails via their stored file-path mapping.

3. **GPU-accelerated recommendation candidate generator** — Given user and item embeddings from a two-tower recommendation model, use `faiss-gpu` to build an `IndexFlatIP` (dot-product) or IVF index over item embeddings and, for each user embedding, retrieve the top-N candidate items in real time. Data flow: offline training pipeline produces item embeddings → GPU FAISS index built once and refreshed periodically → online serving path embeds/loads the current user vector → GPU `search()` returns candidate item IDs → downstream re-ranking model scores the shortlist.

## Official Resources

- GitHub repository: https://github.com/facebookresearch/faiss
- Project site: https://faiss.ai/
- Wiki / documentation home: https://github.com/facebookresearch/faiss/wiki
- Index factory reference: https://github.com/facebookresearch/faiss/wiki/The-index-factory
- Guidelines for choosing an index: https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index
