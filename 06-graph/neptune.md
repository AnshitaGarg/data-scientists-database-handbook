# Amazon Neptune

## Overview

Amazon Neptune is AWS's fully managed **graph database service**, purpose-built to store and query highly connected data — data whose value comes as much from the relationships between records as from the records themselves ([aws.amazon.com/neptune](https://aws.amazon.com/neptune/)). The official documentation describes it as "a fast, reliable, fully managed graph database service that makes it easy to build and run applications that work with highly connected datasets," powered by a purpose-built graph engine "optimized for storing billions of relationships and querying the graph with milliseconds latency" ([docs.aws.amazon.com/neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)). AWS built Neptune because relational and document databases model relationships awkwardly — a many-hop query ("friends of friends who bought products similar to mine") turns into a cascade of self-joins or application-side fan-out that gets slower and harder to write as the hop count grows. A graph engine instead stores relationships as first-class citizens (edges with their own properties) so that traversing three, five, or ten hops is a matter of following pointers rather than re-joining tables, and stays fast as the dataset scales.

The graph database category itself splits into two dominant data models, and Neptune is notable for supporting both natively on the same managed service:

- **Property graphs** model data as **vertices** (nodes) and **edges** (relationships), where both vertices and edges can carry arbitrary key/value properties. This is the model used by Apache TinkerPop's Gremlin and by Neo4j's openCypher, and it's the more intuitive model for most application developers — a `Person` vertex connected to another `Person` vertex by a `KNOWS` edge, each with their own properties, maps directly onto how people already sketch a graph on a whiteboard.
- **RDF triple stores** model data as **subject-predicate-object triples** (e.g., `<Alice> <knows> <Bob>`), following the W3C Resource Description Framework standard. RDF is the model of choice for semantic web and formal knowledge-graph work, because it comes with standardized vocabularies (RDF Schema, OWL), reasoning/inference support, and a query language — SPARQL — designed around federated, standards-based data interchange rather than application-specific traversal.

Most graph databases pick one model and query language and commit to it (Neo4j is property-graph/Cypher only; RDF stores like Stardog or GraphDB are RDF/SPARQL only). Neptune's differentiating design choice is to run both models — and three query languages — on the same managed infrastructure, letting a team choose the model that fits their use case without standing up a second database. In the broader database landscape, Neptune sits alongside Neo4j, TigerGraph, and ArangoDB as production-grade graph engines, but it is unique among them in being a fully AWS-native, storage/compute-separated managed service rather than a self-hosted or single-vendor cloud offering.

## Key Features

- **Three supported query languages on one engine** — Apache TinkerPop **Gremlin** and Neo4j's **openCypher** for the property-graph model, and W3C **SPARQL** for the RDF model; you pick the Property Graph (PG) or RDF model per cluster, and PG clusters can be queried with either Gremlin or openCypher against the same underlying data ([docs.aws.amazon.com/neptune — feature overview](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)).
- **Decoupled storage and compute** — a distributed, SSD-backed cluster storage volume is shared by the primary instance and all read replicas, so scaling reads out (or failing over) does not require copying the dataset.
- **Up to 15 low-latency read replicas** per cluster, each connecting to the same shared storage volume, distributing read load across Availability Zones and providing sub-30-second failover if the primary fails ([docs.aws.amazon.com/neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)).
- **Neptune Serverless** — an on-demand, auto-scaling configuration billed in Neptune Capacity Units (NCUs, ~2 GiB memory each) that scales compute and memory up and down with workload, removing the need to provision or size instances manually.
- **Neptune Analytics** — a separate, memory-optimized analytics engine for running graph algorithms (PageRank, connected components, similarity, path-finding) and low-latency analytic queries over billions of relationships, either loaded from a Neptune database or directly from a data lake.
- **Neptune ML** — an integration with Amazon SageMaker that automatically builds and trains **Graph Neural Networks (GNNs)** on your graph, enabling predictions (node classification, link prediction, property prediction) that account for the graph's structure, including on nodes/edges added after training.
- **High availability with up to 99.99% design availability** — automatic detection of instance failure, fast failover to a replica, and self-healing, fault-tolerant storage that repairs disk failures in the background without downtime ([docs.aws.amazon.com/neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)).
- **Continuous backup and point-in-time recovery** — automatic, continuous backup of the cluster volume to Amazon S3 with no performance impact, enabling restore to any point within the retention window.
- **Encryption at rest and in transit** — AWS KMS-managed encryption keys cover the storage volume, automated backups, snapshots, and read replicas within the same cluster; network isolation is provided via Amazon VPC.
- **Global Database** — a primary cluster in one AWS Region can replicate to up to five secondary (read-only) clusters in other Regions, giving low-latency global reads with typical replication lag in the low single-digit seconds and a documented recovery path for regional failover.
- **Fully managed operations** — AWS handles hardware provisioning, OS and engine patching, and routine backups, so there is no server to install or patch, consistent with AWS's general RDS-style managed-database model.
- **Jupyter notebook workbench** — a managed, pre-configured Jupyter environment (Neptune Workbench) with `%%gremlin`, `%%opencypher`, and `%%sparql` magics for interactively exploring and visualizing a Neptune graph.

## Architecture Notes

Neptune's cluster architecture separates the **compute layer** (database instances that execute queries) from the **storage layer** (a distributed, multi-AZ cluster volume that persists the actual graph data). Each Neptune cluster has exactly one **primary instance**, which is the only instance that accepts writes, and up to 15 **Neptune Replicas**, which accept only reads. Critically, every instance in the cluster — primary and replicas alike — connects to the *same* shared cluster volume rather than each holding its own copy of the data; the storage layer replicates data six ways across three Availability Zones automatically. This means adding a read replica is a compute-only operation (spin up an instance and point it at the existing volume) rather than a data-copying operation, which is what makes Neptune's failover fast: a promoted replica does not need to catch up on replication lag from a separate copy, it is already reading the current storage state.

This storage/compute split mirrors the broader AWS managed-database pattern seen in Aurora (in fact Neptune's storage engine descends from the same lineage as Aurora's) — the database engine is tightly integrated with a purpose-built, SSD-backed virtualized storage service rather than relying on a generic block volume, which is how Neptune achieves both high write durability and rapid failover. On top of that shared architecture, Neptune Serverless adds a capacity-management layer that continuously monitors workload and adjusts NCUs, and Neptune Analytics adds an entirely separate, memory-optimized engine for bulk analytical/algorithmic workloads that would be inefficient to run against the transactional storage engine.

This differs meaningfully from a self-hosted graph engine like Neo4j. Neo4j (in its Causal Cluster / clustering model) replicates by shipping transaction logs between independently-storing nodes — each core or read-replica instance holds its own full copy of the graph and applies changes via consensus or catch-up replication, meaning storage scales with the number of nodes you run, and you are responsible for provisioning, patching, and scaling that fleet yourself (or via Neo4j Aura, their own managed offering). Neptune, by contrast, decouples storage capacity from the number of compute instances entirely: storage grows automatically as data grows (up to very large per-cluster limits), and you add or remove compute instances purely to add read throughput or change instance size, with AWS handling all patching, provisioning, and the underlying replication mechanics. The tradeoff is the usual managed-service one — less operational control and no ability to run Neptune outside AWS, in exchange for not having to run a distributed graph engine yourself.

## When to Use / When Not To

| Use Neptune when... | Consider something else when... |
|---|---|
| Your core queries are multi-hop traversals (e.g., "friends of friends," shortest path, N-degree network reach) that would require repeated joins in SQL | Your relationships are shallow and mostly single-hop (e.g., simple foreign-key lookups) — a relational database handles this more simply |
| You're building fraud-ring or anomaly detection over transaction/identity networks, where the fraud signal *is* the connection pattern | Your workload is primarily document retrieval or nested JSON storage with light relational structure — a document database is a better fit |
| You're building a knowledge graph that needs standardized RDF vocabularies, ontologies, or SPARQL federation with other RDF datasets | You need heavy write-throughput key/value access at massive scale with no traversal requirements — DynamoDB or a wide-column store fits better |
| You need recommendation or "customers who bought X also bought Y" style traversal blended with graph-ML predictions (Neptune ML) | Your analytics are tabular aggregations over large flat datasets — a data warehouse (Redshift, Snowflake, BigQuery) is simpler and cheaper |
| You're modeling IT/network topology, social graphs, or supply chains where entities and their relationships both carry rich attributes | You just need full-text search or simple filtering over documents — a search engine or document store adds less operational overhead |
| You're already on AWS and want a managed graph engine without running your own cluster | You need graph capability alongside an existing self-managed Neo4j/Cypher investment outside AWS, or need on-prem/multi-cloud portability |

## Installation & Setup

Neptune is AWS-managed — there is no local Neptune binary to install for production use. You provision a cluster through the AWS Console, CLI, CloudFormation, or an IaC tool, inside a VPC. Conceptually, provisioning involves: (1) creating a Neptune DB subnet group across at least two Availability Zones, (2) creating the DB cluster (choosing the Property Graph or RDF-only cluster parameter group, and provisioned vs. serverless capacity), and (3) adding one or more DB instances to that cluster.

```bash
# Create a Neptune DB subnet group spanning multiple AZs
aws neptune create-db-subnet-group \
  --db-subnet-group-name my-neptune-subnet-group \
  --db-subnet-group-description "Neptune subnet group" \
  --subnet-ids subnet-0aaa1111 subnet-0bbb2222

# Create a provisioned Neptune DB cluster
aws neptune create-db-cluster \
  --db-cluster-identifier my-neptune-cluster \
  --engine neptune \
  --db-subnet-group-name my-neptune-subnet-group \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --storage-encrypted

# Add a primary writer instance to the cluster
aws neptune create-db-instance \
  --db-instance-identifier my-neptune-instance-1 \
  --db-cluster-identifier my-neptune-cluster \
  --engine neptune \
  --db-instance-class db.r6g.large

# --- OR: provision the same cluster as Neptune Serverless ---
aws neptune create-db-cluster \
  --db-cluster-identifier my-neptune-serverless-cluster \
  --engine neptune \
  --serverless-v2-scaling-configuration MinCapacity=1,MaxCapacity=16 \
  --db-subnet-group-name my-neptune-subnet-group \
  --vpc-security-group-ids sg-0123456789abcdef0
```

The same boto3 client (`boto3.client("neptune")`) exposes these as `create_db_cluster`, `create_db_instance`, and `create_db_subnet_group` calls for provisioning from Python/infra automation.

**Connecting via a managed Jupyter notebook.** Rather than installing anything, AWS provides a preconfigured **Neptune Workbench** — a SageMaker-notebook-backed Jupyter environment with the Neptune Gremlin/openCypher/SPARQL clients and `%%gremlin`, `%%opencypher`, and `%%sparql` cell magics already installed, launched directly against a running cluster from the Neptune console. This is the officially recommended way to "get started using Amazon Neptune Jupyter notebooks for learning and developing without incurring [instance] costs" beyond the notebook itself ([docs.aws.amazon.com/neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)).

**Local prototyping without AWS.** Because Neptune's Gremlin and openCypher support are built on the open Apache TinkerPop standard, you can prototype query logic locally against a TinkerPop-compatible **Gremlin Server** before ever touching a real Neptune endpoint — the same Gremlin/openCypher code you write locally is portable to a live Neptune cluster with only the connection string changed (Neptune-specific extensions aside):

```bash
# Run a local TinkerPop Gremlin Server in Docker for offline dev/prototyping
docker run --name gremlin-server -p 8182:8182 -d tinkerpop/gremlin-server:3.7.2

# Confirm it's listening (WebSocket endpoint used by gremlinpython)
# ws://localhost:8182/gremlin
```

## Working with Python

The examples below use **gremlinpython** (the official Apache TinkerPop Python driver, also used to talk to Neptune) — install with `pip install gremlinpython`. Swap the `wss://<neptune-endpoint>:8182/gremlin` connection string for `ws://localhost:8182/gremlin` to run the same code against the local Gremlin Server from the setup section.

### 1. Connecting

```python
from gremlin_python.driver.driver_remote_connection import DriverRemoteConnection
from gremlin_python.process.anonymous_traversal import traversal
from gremlin_python.process.graph_traversal import __

# Against a real Neptune cluster endpoint (IAM-authenticated clusters need a signed
# request; for a VPC-internal, non-IAM-auth cluster this is enough):
NEPTUNE_ENDPOINT = "wss://my-neptune-cluster.cluster-abcdefg.us-east-1.neptune.amazonaws.com:8182/gremlin"

# For local TinkerPop testing, use: "ws://localhost:8182/gremlin"
connection = DriverRemoteConnection(NEPTUNE_ENDPOINT, "g")
g = traversal().with_remote(connection)

print("Connected. Vertex count:", g.V().count().next())
```

### 2. Creating vertices and edges

```python
# Create two "person" vertices and a KNOWS edge between them
alice = (
    g.add_v("person")
     .property("name", "Alice")
     .property("id", "person-1")
     .next()
)
bob = (
    g.add_v("person")
     .property("name", "Bob")
     .property("id", "person-2")
     .next()
)

g.V().has("person", "id", "person-1").as_("a") \
    .V().has("person", "id", "person-2").as_("b") \
    .add_e("knows").from_("a").to("b") \
    .property("since", 2021) \
    .next()

connection.close()
```

### 3. A traversal query — friends-of-friends

```python
connection = DriverRemoteConnection(NEPTUNE_ENDPOINT, "g")
g = traversal().with_remote(connection)

# Find friends-of-friends of "Alice" who are not already her direct friends
foaf = (
    g.V().has("person", "name", "Alice")
     .out("knows")            # Alice's direct friends
     .out("knows")            # their friends (2 hops out)
     .dedup()
     .where(__.not_(__.in_("knows").has("name", "Alice")))  # exclude direct friends
     .values("name")
     .to_list()
)
print("Friend-of-friend suggestions:", foaf)

connection.close()
```

### 4. Advanced example — fraud-ring detection pattern

A common fraud-detection traversal looks for **tight cycles of shared attributes** (e.g., accounts sharing a device, phone number, or payment instrument within a short number of hops) — a pattern that's expensive to express in SQL but natural as a graph traversal:

```python
connection = DriverRemoteConnection(NEPTUNE_ENDPOINT, "g")
g = traversal().with_remote(connection)

# Starting from a flagged account, find other accounts that share a device or
# payment instrument within 2 hops, and count shared attributes as a simple
# fraud-ring signal
suspicious_account_id = "acct-9001"

ring_candidates = (
    g.V().has("account", "id", suspicious_account_id)
     .both("used_device", "used_payment_instrument")   # shared attribute nodes
     .in_("used_device", "used_payment_instrument")     # other accounts touching them
     .where(__.values("id").is_(P.neq(suspicious_account_id)))
     .group()
     .by("id")
     .by(__.count())
     .order(Scope.local).by(Column.values, Order.desc)
     .to_list()
)
print("Accounts sharing identifiers with flagged account:", ring_candidates)

connection.close()
```

*(Requires `from gremlin_python.process.traversal import P, Scope, Column, Order` for the operators used above.)*

### openCypher equivalent

Neptune supports openCypher over the same property-graph data, which is convenient for teams coming from Neo4j. The same three operations expressed in Cypher (run via Neptune's openCypher HTTPS endpoint, e.g. with `requests`, or via `%%opencypher` in the Workbench):

```cypher
// Create vertices and an edge (equivalent to step 2 above)
CREATE (a:person {id: 'person-1', name: 'Alice'})
CREATE (b:person {id: 'person-2', name: 'Bob'})
CREATE (a)-[:knows {since: 2021}]->(b);

// Friends-of-friends, excluding direct friends (equivalent to step 3)
MATCH (a:person {name: 'Alice'})-[:knows]->()-[:knows]->(foaf)
WHERE NOT (a)-[:knows]->(foaf) AND foaf <> a
RETURN DISTINCT foaf.name;

// Fraud-ring style shared-attribute traversal (equivalent to step 4)
MATCH (flagged:account {id: 'acct-9001'})-[:used_device|used_payment_instrument]-(shared)
      -[:used_device|used_payment_instrument]-(other:account)
WHERE other.id <> 'acct-9001'
RETURN other.id, count(shared) AS shared_identifiers
ORDER BY shared_identifiers DESC;
```

## Project Ideas

**1. Fraud-ring detection over a transaction network**
Model accounts, devices, payment instruments, and transactions as vertices, with edges like `used_device`, `used_payment_instrument`, and `sent_payment_to`. Build a Gremlin traversal that starts from accounts flagged by a rules engine and walks 2–3 hops to find clusters of accounts sharing devices or payment instruments — a classic graph-native fraud signal that's near-impossible to express efficiently in SQL joins. Schema: `account(id, risk_score, created_at)`, `device(id, fingerprint)`, `payment_instrument(id, last4)`, edges `used_device`, `used_payment_instrument`, `sent_payment_to(amount, timestamp)`.

**2. Knowledge-graph Q&A system**
Ingest a domain corpus (e.g., product documentation or a company's internal wiki) into an RDF graph — entities as subjects/objects, relationships as predicates — and query it with SPARQL to answer structured questions ("which products depend on component X and were shipped after date Y"). Pair this with a GraphRAG-style pattern: retrieve a relevant subgraph via SPARQL/openCypher, then feed it as context to an LLM for natural-language answers grounded in the graph rather than free-text retrieval alone. Schema (RDF triples): `<Product> <dependsOn> <Component>`, `<Product> <shippedOn> <Date>`, `<Component> <manufacturedBy> <Supplier>`.

**3. Social/product recommendation engine with Neptune ML**
Build a bipartite graph of `user` and `product` vertices connected by `purchased`/`viewed`/`rated` edges, then use Neptune ML to train a Graph Neural Network for link prediction — predicting which unseen `user`–`product` edges are likely to form (i.e., "customers who bought X also bought Y," but learned from graph structure rather than co-occurrence counting). Combine with a Gremlin traversal that blends the ML-predicted edges with real-time "people you follow also liked" traversals for a hybrid recommendation query. Schema: `user(id, signup_date)`, `product(id, category)`, edges `purchased(timestamp, amount)`, `viewed(timestamp)`, `rated(score)`.

## Official Resources

- [aws.amazon.com/neptune](https://aws.amazon.com/neptune/) — product overview, positioning, and top-level feature summary
- [aws.amazon.com/neptune/features](https://aws.amazon.com/neptune/features/) — detailed feature list including Neptune Analytics and serverless
- [aws.amazon.com/neptune/faqs](https://aws.amazon.com/neptune/faqs/) — frequently asked questions covering pricing model, limits, and capabilities
- [docs.aws.amazon.com/neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html) — official user guide: "What Is Amazon Neptune?" and full documentation index
- [docs.aws.amazon.com/neptune/.../instance-types.html](https://docs.aws.amazon.com/neptune/latest/userguide/instance-types.html) — supported instance types (including Graviton3/R7g and Graviton4/R8g families)
- [docs.aws.amazon.com/neptune/.../neptune-global-database.html](https://docs.aws.amazon.com/neptune/latest/userguide/neptune-global-database.html) — Global Database cross-Region replication
- [docs.aws.amazon.com/neptune-analytics](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html) — Neptune Analytics user guide
- [github.com/aws-samples/aws-dbs-refarch-graph](https://github.com/aws-samples/aws-dbs-refarch-graph) — AWS reference architectures for graph data modeling and query-language selection
