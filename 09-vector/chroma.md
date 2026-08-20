# Chroma

## Overview

Where FAISS is a low-level ANN library that you embed inside your own application, **Chroma** ("ChromaDB") is a purpose-built **vector database** — it wraps ANN search with the things a real application actually needs: a persistent store, a document/metadata model, an embedding pipeline, filtering, and both embedded (in-process) and client-server deployment modes. Chroma was built from the ground up for the retrieval needs of LLM applications, especially **Retrieval-Augmented Generation (RAG)**: storing chunks of text (or other content) together with their embeddings and arbitrary metadata, then retrieving the most relevant chunks for a given query to feed into an LLM's context window.

Chroma is open source (Apache 2.0) and can be run in several ways: as an **embedded, in-process library** with no server at all (`chromadb.Client()` or `PersistentClient()`), as a **self-hosted client-server deployment** (a Chroma server process, runnable via Docker, that multiple client applications talk to over HTTP), or via **Chroma Cloud**, a managed, serverless offering built on object storage. This flexibility — from a single-line in-memory prototype to a horizontally scaled managed service — is a major part of Chroma's appeal for teams that want to start simple and grow without switching tools.

## Key Features

- **Collections** — the core organizational unit; a named group of items (each with an embedding, optional document text, and optional metadata), analogous to a table/index in other databases.
- **Built-in embedding functions** — Chroma can automatically compute embeddings for raw text using pluggable embedding functions (default local model, or integrations with OpenAI, Cohere, Hugging Face, sentence-transformers, Google, and others), so you can pass raw strings via `add()`/`query()` instead of pre-computing vectors yourself.
- **Metadata storage and filtering** — every item can carry a metadata dictionary (e.g., `{"source": "handbook.pdf", "page": 12}`); `where` filters let you restrict vector search to items matching metadata conditions.
- **Full-document storage** — collections can store the original text/document alongside the vector, so retrieval returns human-readable content directly rather than requiring a separate lookup.
- **Multiple search modalities** — dense vector similarity, and (in newer versions) lexical/full-text search (BM25/SPLADE-style), regex, and hybrid combinations, unified under one query interface.
- **Multiple client modes** — `Client()` (ephemeral, in-memory), `PersistentClient(path=...)` (embedded with on-disk persistence via SQLite/DuckDB-backed storage), and `HttpClient(host=..., port=...)` (talks to a standalone Chroma server).
- **Server mode via Docker** — `docker run chromadb/chroma` starts a standalone Chroma server that multiple applications/languages can connect to concurrently.
- **Chroma Cloud** — a managed, serverless deployment option built on object storage, aimed at reducing operational overhead and cost versus keeping everything in memory.
- **Collection forking / dataset versioning** — the ability to fork a collection cheaply, useful for A/B testing different embedding models or chunking strategies without duplicating all the underlying data.
- **Simple, Pythonic API** — `create_collection`, `add`, `query`, `update`, `delete`, `get` cover the vast majority of application code with minimal boilerplate.
- **Language support** — official Python and JavaScript/TypeScript clients, with an HTTP API usable from any language.
- **Apache 2.0 license** — fully open source, usable locally, self-hosted, or via the managed cloud, with no feature gating between them for the core engine.

## Architecture Notes

Under the hood, Chroma builds an ANN index (historically based on HNSW) over the vectors within each collection, giving sub-linear approximate nearest-neighbor search rather than a brute-force scan — the same graph-navigation idea described in the FAISS chapter, but managed automatically by Chroma rather than configured index-parameter-by-index-parameter. What differentiates Chroma architecturally is everything wrapped around that index:

- **Storage layering**: in embedded/persistent mode, Chroma keeps metadata and document text in an embedded database file, while vector index segments are persisted separately on disk and loaded/rebuilt as needed. In client-server and cloud modes, this same logical model is served behind an API, decoupling storage from the application process.
- **Embedding function abstraction**: rather than requiring the caller to always supply vectors, Chroma's collections can be bound to an embedding function. `add(documents=[...])` and `query(query_texts=[...])` transparently call that function, so the same interface works whether you supply raw text or precomputed vectors.
- **Query planning**: a `query()` call combines the ANN search step with a metadata `where` filter and (in recent versions) lexical/regex conditions, letting Chroma push filtering into the retrieval path rather than requiring a separate post-filter step in application code — important for RAG pipelines where "find semantically similar chunks that are also from this document/date range" is a common access pattern.
- **Cloud architecture**: Chroma's cloud/object-storage-backed design separates compute from storage, so idle collections cost only cheap object storage rather than continuously reserved memory — a deliberate trade-off versus purely in-memory vector databases, at the cost of higher latency on cold reads.

## When to Use / When Not To

**Use Chroma when:**
- You are building a RAG pipeline or LLM application and want a batteries-included vector store: embeddings, metadata, filtering, and persistence, with minimal setup.
- You want to prototype locally with an embedded, zero-infrastructure client and later move to a server or managed cloud deployment without rewriting application code.
- You need metadata filtering combined with vector similarity search (e.g., "similar chunks, but only from documents tagged `department: legal`").
- Your team wants an approachable Python-first API rather than hand-rolling index management.

**Avoid / reconsider Chroma when:**
- You need the absolute lowest-level control over index algorithms and memory layout, or GPU-accelerated search at extreme scale — FAISS gives more direct control there.
- You need a system that already has native SQL and rich analytical query support over large multimodal/tabular datasets with dataset-level versioning as a first-class citizen — LanceDB's Lance format is more oriented to that use case.
- You require guarantees and scale characteristics of a mature, long-established distributed database with a large existing operational track record; Chroma is younger and evolving quickly, which means both fast improvement and occasional breaking changes between versions.

## Installation & Setup

```bash
# Embedded / client library
pip install chromadb

# Alternative package managers
poetry add chromadb
uv pip install chromadb

# Run Chroma as a standalone server (client-server mode)
docker pull chromadb/chroma
docker run -p 8000:8000 chromadb/chroma

# Optional: embedding model for local embedding functions
pip install sentence-transformers
```

For Chroma Cloud, sign up at trychroma.com and use `chromadb.CloudClient(...)` with an API key instead of a local/HTTP client — no local install of a server is needed in that mode.

## Working with Python

### 1. Creating/loading a collection

```python
import chromadb

# Persistent, embedded client — data survives process restarts
client = chromadb.PersistentClient(path="./chroma_data")

# get_or_create avoids errors if the collection already exists across runs
collection = client.get_or_create_collection(name="handbook_chunks")

# To instead talk to a standalone Chroma server (docker run chromadb/chroma):
# client = chromadb.HttpClient(host="localhost", port=8000)
```

### 2. Adding vectors/embeddings

```python
# Chroma can auto-embed raw text using its default (or configured) embedding function.
# For explicit control, precompute embeddings with sentence-transformers:
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

documents = [
    "Chroma is a vector database built for RAG and LLM applications.",
    "FAISS is a low-level library for approximate nearest-neighbor search.",
    "LanceDB stores multimodal data in the columnar Lance format.",
]
metadatas = [
    {"source": "chroma.md", "topic": "vector-db"},
    {"source": "faiss.md", "topic": "ann-library"},
    {"source": "lancedb.md", "topic": "vector-db"},
]
ids = ["doc1", "doc2", "doc3"]

embeddings = model.encode(documents, normalize_embeddings=True).tolist()

collection.add(
    ids=ids,
    embeddings=embeddings,
    documents=documents,
    metadatas=metadatas,
)
```

### 3. Similarity search query (top-k nearest neighbors)

```python
query = "What tool should I use for a RAG chatbot?"
query_embedding = model.encode([query], normalize_embeddings=True).tolist()

results = collection.query(
    query_embeddings=query_embedding,
    n_results=2,
)

for doc, meta, dist in zip(
    results["documents"][0], results["metadatas"][0], results["distances"][0]
):
    print(f"{dist:.4f}  {meta['source']}  -> {doc}")
```

### 4. Advanced example — metadata-filtered search in a RAG pipeline

A realistic RAG retrieval step combines semantic similarity with a metadata constraint — e.g., only search within a specific document set, date range, or access-controlled tenant.

```python
import chromadb
from sentence_transformers import SentenceTransformer

client = chromadb.PersistentClient(path="./chroma_data")
collection = client.get_or_create_collection(name="handbook_chunks")
model = SentenceTransformer("all-MiniLM-L6-v2")

def retrieve_context(query: str, topic: str, k: int = 3) -> list[str]:
    query_embedding = model.encode([query], normalize_embeddings=True).tolist()

    results = collection.query(
        query_embeddings=query_embedding,
        n_results=k,
        where={"topic": topic},          # metadata filter applied alongside vector search
        include=["documents", "metadatas", "distances"],
    )
    return results["documents"][0]

# Only retrieve chunks tagged as vector-db related, even though the
# similarity search itself runs over embeddings for all stored chunks.
context_chunks = retrieve_context(
    "Which database should I pick for RAG?", topic="vector-db"
)

# In a full RAG pipeline, these chunks would now be inserted into an
# LLM prompt as retrieved context before generating an answer:
prompt = (
    "Answer using only the context below.\n\n"
    + "\n---\n".join(context_chunks)
    + "\n\nQuestion: Which database should I pick for RAG?"
)
```

## Project Ideas

1. **RAG chatbot knowledge base** — Ingest a set of internal docs (wikis, PDFs, support tickets), chunk and embed them, store in a Chroma `PersistentClient` collection with metadata (`source`, `department`, `last_updated`), and build a chat interface that retrieves top-k relevant chunks (optionally filtered by department) before calling an LLM to answer. Data flow: raw docs → chunker → embedding model → `collection.add()` → user question → `collection.query()` with `where` filter → retrieved chunks → LLM prompt → answer.

2. **Semantic FAQ / support-ticket deduplication tool** — Store historical support tickets as embedded documents with metadata (`status`, `product_area`); when a new ticket comes in, query Chroma for semantically similar past tickets to suggest existing resolutions and flag likely duplicates. Data flow: ticket text → embedding → `collection.query()` restricted to `status: resolved` → similarity-ranked candidate matches surfaced to a support agent.

3. **Multi-tenant document search SaaS prototype** — Run Chroma in client-server mode (Docker) so multiple application instances share one vector store; use metadata (`tenant_id`) on every item and always include a `where={"tenant_id": ...}` filter to enforce data isolation between tenants within shared collections. Data flow: per-tenant document uploads → embedding + tenant-tagged metadata → shared HTTP-connected Chroma server → tenant-scoped queries → isolated search results per customer.

## Official Resources

- Product site: https://www.trychroma.com/
- Documentation: https://docs.trychroma.com/
- GitHub repository: https://github.com/chroma-core/chroma
- Getting started guide: https://docs.trychroma.com/docs/overview/getting-started
