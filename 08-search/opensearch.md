# OpenSearch

## Overview

OpenSearch is a distributed, Apache 2.0-licensed search and analytics engine forked from Elasticsearch. Its origin is directly tied to a licensing dispute, which matters for anyone choosing between the two engines:

- Elasticsearch and Kibana were originally Apache 2.0 licensed. On **January 14, 2021**, Elastic (the company behind Elasticsearch) announced that, starting with version **7.11**, it would stop distributing new versions under Apache 2.0 and instead dual-license the source under the **Server Side Public License (SSPL)** and the **Elastic License** — both "source-available" licenses that restrict offering the software as a competing managed/hosted service. Elastic's stated goal was to stop cloud vendors (implicitly AWS) from monetizing Elastic's own code via competing hosted offerings without contributing back.
- AWS had already been maintaining **Open Distro for Elasticsearch** (launched 2019) as a fully open-source distribution with extra features (security, SQL, alerting). When Elastic relicensed, AWS announced it would **fork the last Apache 2.0-licensed versions of Elasticsearch and Kibana — 7.10.2** — and maintain them as a permanently open-source project.
- In **April 2021**, AWS gave this fork its new name: **OpenSearch** (and **OpenSearch Dashboards** as the Kibana-equivalent visualization layer). It has remained licensed under **Apache License 2.0** ever since — a fully permissive, OSI-approved open-source license with no restriction on offering it as a managed service.
- Initially, OpenSearch was governed and primarily developed by AWS. Over time, other vendors (SAP, Uber, and various cloud/infrastructure companies) and community contributors joined. On **September 16, 2024**, AWS transferred governance of the project to the newly created **OpenSearch Software Foundation**, hosted under the **Linux Foundation**, making OpenSearch vendor-neutral in governance (not just license) going forward. At the time of the transfer, OpenSearch had accumulated over 700 million downloads and 200+ project maintainers across many organizations.
- **Net effect for readers:** OpenSearch guarantees permissive Apache 2.0 terms indefinitely and (since late 2024) vendor-neutral governance via the Linux Foundation — attractive if licensing certainty, the ability to run it as a competing managed service, or avoiding single-vendor control are priorities. It diverged from Elasticsearch at the 7.10.2 code line and has since evolved its own feature set (some overlapping, some diverging), so newer Elasticsearch-only features (and vice versa) are not automatically present in both.

## Key Features

- **Full-text search built on Apache Lucene** — same underlying search library as Elasticsearch, providing BM25 relevance scoring, analyzers, tokenizers, and multi-language text support.
- **Inverted index** as the fundamental structure for fast term-to-document lookups, inherited directly from the Lucene/Elasticsearch lineage.
- **Aggregations framework** — bucket and metric aggregations (terms, histograms, date histograms, stats, percentiles) computed at query time, API-compatible with Elasticsearch's DSL for the most part.
- **OpenSearch Vector Engine (k-NN plugin)** — native, built-in approximate nearest neighbor (ANN) search using HNSW, IVF, and other algorithms (via NMSLIB, FAISS, or Lucene engines), supporting large-scale vector similarity search for embeddings.
- **Hybrid search** — a dedicated `hybrid` query type that combines lexical (BM25) and vector/kNN scores with built-in score normalization/combination techniques, plus neural sparse search.
- **ML Commons plugin** — a framework for registering, deploying, and invoking ML models (including externally-hosted LLMs/embedding models) directly inside the cluster, powering neural search, RAG pipelines, and conversational search.
- **Anomaly Detection and Security Analytics plugins** — built-in unsupervised anomaly detection on time-series data and threat-detection rule correlation, comparable in spirit to Elasticsearch's ML anomaly detection.
- **OpenSearch Dashboards** — the fork's Kibana-equivalent visualization and management UI, fully open source under Apache 2.0.
- **Security plugin** — role-based access control, field- and document-level security, TLS, audit logging, and multiple authentication backends (LDAP, SAML, OpenID Connect, Kerberos) bundled free and open source (unlike Elasticsearch, where equivalent features were historically commercial-tier).
- **SQL and PPL (Piped Processing Language)** support for query access beyond the native Query DSL.
- **Index State Management (ISM)** — the OpenSearch analog to Elasticsearch's ILM, automating rollover, retention, and hot/warm/cold tiering.
- **Cross-cluster replication and search**, snapshot/restore, for HA and DR across clusters and regions.

## Architecture Notes

- **Cluster, nodes, roles:** Identical conceptual model to Elasticsearch (they share the same code lineage) — a cluster is a set of nodes with roles such as `cluster_manager` (renamed from "master" for inclusive terminology), `data`, `ingest`, and `coordinating-only`. Production clusters typically run dedicated cluster-manager-eligible nodes for quorum-based coordination, separate from data nodes.
- **Indices, shards, replicas:** Each index is divided into a fixed number of primary shards at creation time (changing later requires the split/shrink APIs or reindexing), and each primary can have replica shards for redundancy and read scaling. Replicas are never co-located with their primary on the same node.
- **Cluster coordination:** OpenSearch uses the same Raft-inspired consensus mechanism inherited from Elasticsearch 7.x for cluster-manager election and cluster-state publication, requiring a quorum of cluster-manager-eligible nodes to agree on state changes (mappings, shard allocation).
- **Lucene segments:** Each shard is a Lucene index composed of immutable segments. New documents go into an in-memory buffer plus a durability log (translog); a periodic **refresh** makes buffered documents searchable by creating a new segment; a **flush** persists segments to disk. Background **merges** consolidate smaller segments into larger ones, reclaiming space from deleted/updated documents (Lucene implements updates as delete + reinsert).
- **Horizontal scaling:** Add data nodes and OpenSearch rebalances shards automatically across the cluster; throughput scales with primary shard count and node count, but over-sharding (too many small shards) remains a common operational pitfall exactly as in Elasticsearch.
- **Divergence points to know:** Since the fork, OpenSearch has introduced its own extensions (e.g., a segment-replication model as an alternative to the traditional per-document replication, reducing indexing CPU cost on replicas) and its own plugin architecture, so internals have started to diverge from Elasticsearch's current implementation even though the shard/segment fundamentals remain shared ancestry.

## When to Use / When Not To

**Use OpenSearch when:**
- Licensing clarity matters — you need a guaranteed OSI-approved permissive license (Apache 2.0) with no SaaS-resale restriction, e.g., you're building a managed offering on top of it.
- You want built-in security, alerting, anomaly detection, and SQL/PPL support without paying for a commercial tier.
- You're already invested in the AWS ecosystem (Amazon OpenSearch Service) or want multi-cloud managed options (AWS, and increasingly other providers offer managed OpenSearch).
- You want vendor-neutral governance — since September 2024 the project is steered by the Linux Foundation-hosted OpenSearch Software Foundation rather than a single company.
- Your use case is log analytics, observability, or vector/RAG search and you don't require the very latest Elastic-exclusive features.

**Avoid or reconsider when:**
- You specifically need a feature that only ships in Elasticsearch (the two projects have diverged since 7.10.2; check current release notes for feature parity before committing).
- Your team already has deep Elasticsearch/Kibana operational expertise and tooling tightly coupled to Elastic-specific APIs, agents (Elastic Agent/Fleet), or commercial features (e.g., certain advanced ML or Elastic Security SIEM capabilities).
- You need strict transactional consistency — like Elasticsearch, OpenSearch is near-real-time (refresh-interval-bound), not a system of record for OLTP workloads.
- You lack the operational capacity for shard/cluster management — the same sharp edges (heap sizing, shard count, hot-node imbalance) apply as in Elasticsearch, since the runtime shares the same foundations.

## Installation & Setup

**Docker one-liner (single-node, dev mode):**

```bash
docker run -d --name opensearch-node \
  -p 9200:9200 -p 9600:9600 \
  -e "discovery.type=single-node" \
  -e "OPENSEARCH_INITIAL_ADMIN_PASSWORD=StrongPassword123!" \
  opensearchproject/opensearch:2.17.0
```

**Native install (Debian/Ubuntu, via APT repo):**

```bash
curl -o- https://artifacts.opensearch.org/publickeys/opensearch.pgp | sudo gpg --dearmor --batch --yes -o /usr/share/keyrings/opensearch-keyring
echo "deb [signed-by=/usr/share/keyrings/opensearch-keyring] https://artifacts.opensearch.org/releases/bundle/opensearch/2.x/apt stable main" | sudo tee /etc/apt/sources.list.d/opensearch-2.x.list
sudo apt-get update && sudo apt-get install opensearch
sudo systemctl enable --now opensearch
```

**Verify with the REST API (curl):**

```bash
# Security is enabled by default; use the admin user + the password you configured
curl -k -u admin:StrongPassword123! "https://localhost:9200/_cluster/health?pretty"

curl -k -u admin:StrongPassword123! "https://localhost:9200/"
```

## Working with Python

Install the official client: `pip install opensearch-py`

### 1. Connecting

```python
from opensearchpy import OpenSearch

client = OpenSearch(
    hosts=[{"host": "localhost", "port": 9200}],
    http_auth=("admin", "StrongPassword123!"),
    use_ssl=True,
    verify_certs=False,   # set True + provide ca_certs in production
    ssl_show_warn=False,
)

print(client.info())
```

### 2. Creating an index with a mapping

```python
index_name = "products"

index_body = {
    "settings": {
        "index": {
            "number_of_shards": 1,
            "number_of_replicas": 1,
            "knn": True  # enable the k-NN plugin for this index
        }
    },
    "mappings": {
        "properties": {
            "name":        {"type": "text", "analyzer": "english"},
            "description": {"type": "text", "analyzer": "english"},
            "category":    {"type": "keyword"},
            "price":       {"type": "float"},
            "in_stock":    {"type": "boolean"},
            "created_at":  {"type": "date"},
            "embedding": {
                "type": "knn_vector",
                "dimension": 384,
                "method": {
                    "name": "hnsw",
                    "space_type": "cosinesimil",
                    "engine": "lucene"
                }
            }
        }
    }
}

client.indices.create(index=index_name, body=index_body)
```

### 3. Indexing documents (bulk API)

```python
from opensearchpy.helpers import bulk

docs = [
    {"name": "Wireless Mouse", "description": "Ergonomic wireless mouse with USB-C charging",
     "category": "electronics", "price": 29.99, "in_stock": True, "created_at": "2026-01-10"},
    {"name": "Mechanical Keyboard", "description": "RGB backlit mechanical keyboard, hot-swappable switches",
     "category": "electronics", "price": 89.99, "in_stock": True, "created_at": "2026-02-15"},
    {"name": "Standing Desk", "description": "Electric height-adjustable standing desk",
     "category": "furniture", "price": 349.00, "in_stock": False, "created_at": "2025-11-20"},
]

actions = [
    {"_index": index_name, "_id": i, "_source": doc}
    for i, doc in enumerate(docs, start=1)
]

success, errors = bulk(client, actions)
print(f"Indexed {success} documents, errors: {errors}")
```

### 4. Full-text search query + aggregation

```python
response = client.search(
    index=index_name,
    body={
        "query": {
            "bool": {
                "must": [
                    {"match": {"description": "wireless keyboard"}}
                ],
                "filter": [
                    {"term": {"in_stock": True}}
                ]
            }
        },
        "aggs": {
            "by_category": {
                "terms": {"field": "category"},
                "aggs": {
                    "avg_price": {"avg": {"field": "price"}}
                }
            }
        },
        "size": 10
    }
)

for hit in response["hits"]["hits"]:
    print(hit["_score"], hit["_source"]["name"])

for bucket in response["aggregations"]["by_category"]["buckets"]:
    print(bucket["key"], bucket["doc_count"], bucket["avg_price"]["value"])
```

### 5. Advanced: hybrid keyword + kNN vector search

```python
# Assumes 'embedding' populated via a sentence-transformer model,
# e.g. model.encode(text) -> 384-dim vector (all-MiniLM-L6-v2)
query_vector = [0.012, -0.034, 0.098]  # truncated example; real vector has 384 dims

response = client.search(
    index=index_name,
    body={
        "size": 5,
        "query": {
            "hybrid": {
                "queries": [
                    {
                        "match": {
                            "description": "adjustable ergonomic desk setup"
                        }
                    },
                    {
                        "knn": {
                            "embedding": {
                                "vector": query_vector,
                                "k": 10
                            }
                        }
                    }
                ]
            }
        }
    },
    # The hybrid query requires a search pipeline with a normalization processor
    # (e.g. min-max or L2) configured on the index/cluster to combine BM25 and
    # kNN scores into a single ranked list.
    params={"search_pipeline": "nlp-search-pipeline"}
)

for hit in response["hits"]["hits"]:
    print(hit["_score"], hit["_source"]["name"])
```

## Project Ideas

1. **Log analytics platform.** Ship application/infrastructure logs via Data Prepper, Fluent Bit, or Logstash's OpenSearch output plugin into rollover-managed indices (`logs-app-*`) governed by an ISM policy. Mapping notes: `date` for `@timestamp`, `keyword` for `log.level`/`service.name` (aggregation/filter-friendly), `text` with a standard analyzer for the free-text `message` body, `ip` type for source/client addresses. Layer OpenSearch Dashboards on top, and optionally enable the Anomaly Detection plugin on error-rate time series for automatic alerting.

2. **E-commerce product search with facets.** Same modeling pattern as classic Elasticsearch facet search: `text` fields for relevance (name, description), `keyword` fields for exact-match facets (brand, category, color), numeric types for price with range-bucket aggregations, and a `completion` or edge-ngram field for autocomplete. Combine `bool` queries (`must` for relevance, `filter` for facet constraints, which are cacheable and score-neutral) with terms/range aggregations to drive the facet UI counts — fully feature-compatible with the Elasticsearch approach since the Query DSL lineage is shared.

3. **Semantic search over documents (RAG retrieval layer).** Use the ML Commons plugin to register and host an embedding model (locally deployed or pointed at an external inference endpoint), configure an ingest pipeline that auto-generates `knn_vector` embeddings for each chunked document field on write (via a `text_embedding` processor), and query with the `neural` query clause (semantic-only) or the `hybrid` query (semantic + BM25, example 5 above) behind a search pipeline with score normalization. Store `chunk_text` (text), `embedding` (`knn_vector`, HNSW), and `doc_id`/`chunk_index` (keyword/integer) metadata, then feed top-k retrieved chunks into an LLM prompt for RAG-style question answering.

## Official Resources

- OpenSearch project site: https://opensearch.org/
- Official documentation: https://opensearch.org/docs/latest/
- OpenSearch GitHub repository: https://github.com/opensearch-project/OpenSearch
- Python client (opensearch-py) docs: https://opensearch.org/docs/latest/clients/python-low-level/
- OpenSearch FAQ (fork/licensing history): https://opensearch.org/faq/
- Linux Foundation announcement of the OpenSearch Software Foundation: https://www.linuxfoundation.org/press/linux-foundation-announces-opensearch-software-foundation-to-foster-open-collaboration-in-search-and-analytics
