# Elasticsearch

## Overview

Elasticsearch is a distributed, JSON-document search and analytics engine built on top of Apache Lucene. Originally released in 2010 by Shay Banon (via the company later named Elastic), it grew from a wrapper around Lucene's inverted-index search into the default engine for full-text search, log/metrics analytics, and — more recently — vector/semantic search and RAG pipelines. It is almost always deployed alongside Kibana (visualization) and, historically, Logstash and Beats (ingestion) as the "Elastic Stack" (formerly "ELK Stack").

**Licensing history (important for adoption decisions):**

- **2010–2021:** Elasticsearch and Kibana were licensed under **Apache License 2.0**, a fully open-source, permissive license.
- **January 14, 2021:** Elastic announced that, starting with version **7.11**, it would stop releasing new versions of Elasticsearch and Kibana under Apache 2.0. Instead, the source code was dual-licensed under the **Server Side Public License (SSPL) 1.0** and the **Elastic License (later Elastic License 2.0 / ELv2)**. Elastic's stated motivation was to stop cloud providers — specifically AWS, which offered a hosted "Amazon Elasticsearch Service" — from selling Elastic's own software as a competing managed service without contributing back. Both SSPL and ELv2 are "source-available" licenses, not OSI-approved open-source licenses, because they restrict offering the software as a competing hosted/SaaS product.
- **This split the community:** AWS, along with other contributors, forked the last Apache 2.0 versions of Elasticsearch and Kibana (**7.10.2**) to create **OpenSearch**, first released in 2021 under Apache 2.0 (see the companion OpenSearch chapter for that history).
- **August 2024 (ahead of 8.16 / 9.0):** Elastic added **AGPL v3** — an OSI-approved open-source license — as a third licensing option alongside SSPL and ELv2, effectively bringing Elasticsearch and Kibana back into the "open source" category (users can choose AGPLv3, SSPL, or ELv2 depending on their needs). Elastic framed this as reintroducing open source availability after establishing enough commercial differentiation.
- **Net effect for readers:** Modern Elasticsearch is available under AGPLv3 (open source), SSPL, or ELv2 depending on how you obtain/build it; Elastic Cloud and the default distributed binaries are commercially licensed (ELv2) unless you specifically build/select the AGPL or SSPL terms. If your organization needs a permissive, unambiguous, OSI-approved open-source license with no SaaS-resale restriction, OpenSearch (Apache 2.0) remains the cleaner choice; if you want Elastic's latest proprietary features (e.g., certain ML and security capabilities gated behind commercial tiers) and don't intend to resell it as a competing service, Elasticsearch is fully viable under ELv2/AGPL.

## Key Features

- **Full-text search built on Apache Lucene** — every index is a collection of Lucene segments providing scoring (BM25 by default), tokenization, analyzers, and multi-language text processing.
- **Inverted index** as the core data structure: terms map to the documents/positions containing them, enabling sub-second search over billions of documents.
- **Aggregations framework** — bucket (terms, histograms, date histograms, composite) and metric (avg, sum, percentiles, cardinality) aggregations computed at query time, without a separate OLAP layer.
- **Vector search / kNN and ANN** — native `dense_vector` field type with HNSW-based approximate nearest neighbor search, usable standalone or combined with lexical queries for hybrid search.
- **ES|QL** — a new SQL-like, pipe-based query language (in addition to classic Query DSL and SQL support) for ad hoc analytics.
- **Machine learning features** — built-in anomaly detection, forecasting, inference APIs for deploying supervised models (including NLP/transformer models via the Eland client), and semantic/rerank capabilities (many gated to the Platinum/Enterprise commercial tier).
- **Kibana** — the official visualization/dashboarding and management UI, including Discover, Lens, Dev Tools console, and stack management.
- **Security features** — role- and attribute-based access control, field- and document-level security, TLS everywhere, audit logging, and multiple auth realms (LDAP, SAML, Kerberos, OIDC, API keys) — now bundled free at the basic tier.
- **Index lifecycle management (ILM)** — automated hot/warm/cold/frozen tiering and rollover for time-series/log data.
- **Cross-cluster search and replication (CCR/CCS)** for federated querying and disaster recovery across clusters/regions.
- **Rich client ecosystem** — official clients for Python, Java, JavaScript/Node, Go, .NET, PHP, Ruby, plus Logstash/Beats/Elastic Agent for ingestion.
- **Horizontal scalability** — designed from day one to scale from a single laptop node to thousands-of-node clusters handling petabytes.

## Architecture Notes

- **Cluster:** A named collection of one or more nodes that together hold all data and provide unified search/indexing capability.
- **Nodes:** Each node is a running instance of Elasticsearch with a role — `master` (cluster state/coordination), `data` (holds shards), `ingest` (pre-processing pipelines), `ml`, `coordinating-only` (routes requests), or combinations thereof. Production clusters typically dedicate 3 master-eligible nodes (for quorum-based election) separate from data nodes.
- **Indices, shards, and replicas:** An index is split into a fixed number of **primary shards** (set at creation, expensive to change later — resharding requires reindexing or the newer split/shrink APIs) for horizontal write/read scaling. Each primary shard can have zero or more **replica shards** for high availability and read throughput; replicas are never placed on the same node as their primary.
- **Cluster coordination:** Since 7.x, Elasticsearch uses a Raft-inspired consensus protocol for master election and cluster state publishing, replacing the older Zen Discovery. A majority of master-eligible nodes must agree on cluster state changes (mappings, shard allocation, index creation).
- **Lucene segments:** Each shard is itself a Lucene index made of immutable **segments**. Writes go to an in-memory buffer plus a translog (for durability); a **refresh** (default every 1s) makes documents in the buffer searchable by writing a new segment; a **flush** fsyncs segments to disk and trims the translog. Background **merges** combine smaller segments into larger ones to bound segment count and reclaim space from deleted/updated documents (updates in Lucene are implemented as delete + reinsert).
- **Scaling out:** Add data nodes and Elasticsearch automatically rebalances shards across the cluster; query and indexing throughput scale roughly linearly with primary shard count and node count up to the point where shard-management overhead dominates (avoid excessive small shards — a common anti-pattern).
- **Routing:** Documents are routed to a specific primary shard by hashing the document `_id` (or a custom routing value), which is why shard count is hard to change after index creation without reindexing.

## When to Use / When Not To

**Use Elasticsearch when:**
- You need full-text search with relevance ranking (BM25, custom scoring, synonyms, fuzzy matching) over unstructured or semi-structured text.
- You're building log/metrics/observability pipelines (the classic ELK use case) and want integrated ingestion, storage, and Kibana dashboards.
- You need hybrid lexical + vector (semantic) search in one system, e.g., RAG retrieval layers.
- You want managed hosting (Elastic Cloud) with commercial support and enterprise security/ML features.
- Near-real-time (seconds, not milliseconds) search freshness is acceptable.

**Avoid or reconsider when:**
- You need strict ACID transactions or a system-of-record for financial/relational data — Elasticsearch is not a primary transactional database.
- You need true real-time (sub-second) consistency after writes for read-your-write correctness — the refresh interval introduces near-real-time (not immediate) visibility.
- Your workload is simple key-value lookups at massive scale with low operational overhead — a dedicated KV/document store may be cheaper and simpler.
- Licensing terms (SSPL/ELv2 restrictions on offering it as a competing managed service) are a blocker for your business model — consider OpenSearch instead.
- You lack operational capacity to manage shard sizing, JVM heap, and cluster topology — misconfigured clusters (too many shards, oversized heaps) are a common source of outages.

## Installation & Setup

**Docker one-liner (single-node, dev mode):**

```bash
docker run -d --name es01 \
  -p 9200:9200 -p 9300:9300 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  docker.elastic.co/elasticsearch/elasticsearch:8.15.0
```

**Native install (Debian/Ubuntu, via APT repo):**

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
sudo apt-get update && sudo apt-get install elasticsearch
sudo systemctl enable --now elasticsearch
```

**Verify with the REST API (curl):**

```bash
# Basic health/info check
curl -X GET "http://localhost:9200/?pretty"

# With security enabled (default in 8.x), use the elastic user + generated password
curl -u elastic:<password> -k "https://localhost:9200/_cluster/health?pretty"
```

## Working with Python

Install the official client: `pip install elasticsearch`

### 1. Connecting

```python
from elasticsearch import Elasticsearch

# Local dev cluster with security disabled
es = Elasticsearch("http://localhost:9200")

# Production / Elastic Cloud style connection
es = Elasticsearch(
    "https://localhost:9200",
    basic_auth=("elastic", "your_password"),
    verify_certs=True,
    ca_certs="/path/to/http_ca.crt",
)

print(es.info())
```

### 2. Creating an index with a mapping

```python
index_name = "products"

mapping = {
    "settings": {
        "number_of_shards": 1,
        "number_of_replicas": 1
    },
    "mappings": {
        "properties": {
            "name":        {"type": "text", "analyzer": "english"},
            "description": {"type": "text", "analyzer": "english"},
            "category":    {"type": "keyword"},
            "price":       {"type": "float"},
            "in_stock":    {"type": "boolean"},
            "created_at":  {"type": "date"},
            # vector field for semantic/hybrid search (see example 5)
            "embedding":   {
                "type": "dense_vector",
                "dims": 384,
                "index": True,
                "similarity": "cosine"
            }
        }
    }
}

es.indices.create(index=index_name, body=mapping)
```

### 3. Indexing documents (bulk API)

```python
from elasticsearch.helpers import bulk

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

success, errors = bulk(es, actions)
print(f"Indexed {success} documents, errors: {errors}")
```

### 4. Full-text search query + aggregation

```python
response = es.search(
    index=index_name,
    query={
        "bool": {
            "must": [
                {"match": {"description": "wireless keyboard"}}
            ],
            "filter": [
                {"term": {"in_stock": True}}
            ]
        }
    },
    aggs={
        "by_category": {
            "terms": {"field": "category"},
            "aggs": {
                "avg_price": {"avg": {"field": "price"}}
            }
        }
    },
    size=10
)

for hit in response["hits"]["hits"]:
    print(hit["_score"], hit["_source"]["name"])

for bucket in response["aggregations"]["by_category"]["buckets"]:
    print(bucket["key"], bucket["doc_count"], bucket["avg_price"]["value"])
```

### 5. Advanced: hybrid keyword + kNN vector search

```python
# Assumes 'embedding' field populated via a sentence-transformer model,
# e.g. model.encode(text) -> 384-dim vector (all-MiniLM-L6-v2)
query_vector = [0.012, -0.034, 0.098]  # truncated example; real vector has 384 dims

response = es.search(
    index=index_name,
    query={
        "match": {
            "description": "adjustable ergonomic desk setup"
        }
    },
    knn={
        "field": "embedding",
        "query_vector": query_vector,
        "k": 10,
        "num_candidates": 100,
        "boost": 0.6
    },
    size=5
)
# Elasticsearch combines the lexical 'query' score and the 'knn' score
# using Reciprocal Rank Fusion / weighted combination for a single ranked hybrid result set.
for hit in response["hits"]["hits"]:
    print(hit["_score"], hit["_source"]["name"])
```

## Project Ideas

1. **Log analytics platform.** Ingest application/infra logs (via Filebeat or Elastic Agent) into a time-series index pattern (`logs-app-*`) with ILM rollover. Mapping notes: use `date` for `@timestamp`, `keyword` for `log.level`/`service.name` (used in aggregations/filters), `text` with a standard analyzer for the free-text `message` field, and `ip` type for client IPs. Build Kibana dashboards on top with terms aggregations for error rates by service.

2. **E-commerce product search with facets.** Model each product with `text` fields (name, description) for relevance search, `keyword` fields (brand, category, color) for exact-match facet filters, `float`/`scaled_float` for price (facet as range buckets), and a `completion` field for autocomplete/type-ahead. Use `bool` queries combining `must` (relevance) with `filter` (facets, which don't affect score and are cacheable) plus terms/range aggregations to render the facet sidebar counts.

3. **Semantic search over documents (RAG retrieval layer).** Chunk documents (e.g., 200–500 tokens per chunk), embed each chunk with a sentence-transformer or Elastic's ELSER model, and store `chunk_text` (text field) alongside `embedding` (`dense_vector`, HNSW-indexed) plus `doc_id`/`chunk_index` metadata as `keyword`/`integer`. Query with the hybrid pattern from example 5 above so exact keyword matches (product codes, names) and semantic matches (paraphrases, conceptual queries) both surface, then feed top-k chunks into an LLM prompt.

## Official Resources

- Elasticsearch product page: https://www.elastic.co/elasticsearch
- Official documentation: https://www.elastic.co/guide/
- Elasticsearch GitHub repository: https://github.com/elastic/elasticsearch
- Python client (elasticsearch-py) docs: https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/index.html
- Elastic licensing FAQ: https://www.elastic.co/pricing/faq/licensing
