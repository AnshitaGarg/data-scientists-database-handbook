# Google BigQuery

## Overview

A cloud data warehouse is built for **OLAP** (online analytical processing) rather than **OLTP** (online transaction processing): instead of optimizing for many small, concurrent row-level reads/writes like a transactional database, it optimizes for scanning and aggregating massive volumes of data across broad, ad-hoc analytical queries. Warehouses do this through **columnar storage** (reading only the columns a query needs, and compressing similar values well), and by **separating storage from compute** so the two can scale independently and multiple queries can run concurrently against the same data without contention.

BigQuery is Google Cloud's fully managed, **serverless** data warehouse. It is the productized, externally-facing version of Dremel, the query engine Google built internally over a decade ago to run interactive SQL over petabyte-scale datasets. Its defining trait relative to other warehouses is that there are no clusters, nodes, or instances for the user to provision, size, or manage at all by default: you load or reference data, run SQL, and Google's infrastructure allocates whatever compute the query needs behind the scenes. This serverless posture, combined with tight native integration across the rest of Google Cloud (Dataflow, Looker, Vertex AI, Pub/Sub) and a mature in-database ML layer (BigQuery ML), makes it a common default warehouse for teams already on GCP or wanting to minimize infrastructure operations.

## Key Features

- **Serverless architecture** — no clusters or instances to provision, size, patch, or scale; Google's infrastructure allocates compute per query automatically.
- **Separation of storage and compute** — data sits in Google's distributed storage layer (Colossus) independent of the query engine (Dremel-based), connected by Google's internal high-speed network (Jupiter), so each layer scales independently.
- **Two pricing models** — on-demand pricing (pay per amount of data scanned per query) and capacity-based/slot pricing (reserve a pool of query-processing units — "slots" — for predictable, flat-rate cost regardless of bytes scanned), selectable per workload via BigQuery reservations.
- **BigQuery ML (BQML)** — train, evaluate, and run inference for a range of model types (linear/logistic regression, k-means, matrix factorization, time-series/ARIMA, boosted trees, and imported TensorFlow/scikit-learn models) using plain SQL (`CREATE MODEL`, `ML.PREDICT`) directly against warehouse data, with no data export required.
- **Native GCP integration** — first-class connectivity with Dataflow (batch/stream ETL), Pub/Sub (event ingestion), Looker/Looker Studio (BI), Vertex AI (ML platform), Dataproc/Spark, and Cloud Composer for orchestration.
- **Federated queries** — query external data in place (Cloud Storage, Bigtable, Cloud SQL, Spanner, AlloyDB, Google Drive/Sheets) via external tables or connections, without first loading it into BigQuery-managed storage.
- **Streaming inserts** — the Storage Write API (and legacy `tabledata.insertAll`) allows near-real-time ingestion of individual rows or micro-batches so data is queryable seconds after being produced.
- **Partitioning and clustering** — tables can be partitioned (commonly by date/timestamp or an integer range) and clustered by one or more columns; queries with matching filters prune partitions/blocks and scan dramatically less data, directly reducing on-demand cost.
- **ANSI-standard SQL with rich nested/repeated data support** — native `STRUCT` and `ARRAY` types let you model and query semi-structured/nested JSON-like data without unnesting into separate tables.
- **BigQuery Omni and multi-cloud analytics** — query data sitting in AWS S3 or Azure Blob Storage from BigQuery without moving it.
- **Materialized views and BI Engine** — precomputed, automatically refreshed views and an in-memory analysis layer accelerate repeated dashboard-style queries.
- **Fine-grained governance** — IAM-based access control down to column and row level (column-level security, row-level security policies), data masking, and integration with Dataplex for cataloging and lineage.
- **Automatic backup via time travel and snapshots** — BigQuery retains a change history for a configurable window (default 7 days), enabling querying or restoring table state as of a past point in time.

## Architecture Notes

BigQuery's execution engine descends from **Dremel**, Google's distributed, multi-level execution tree for SQL: a query is parsed and broken into stages, distributed across a tree of "mixer" and "leaf" worker nodes that each process a slice of the data in parallel, with intermediate results aggregated up the tree — allowing interactive-speed SQL over enormous datasets without a single node ever handling the whole scan.

Storage is handled by **Colossus**, Google's distributed file system, which holds table data in a compressed, columnar format (built on the same lineage as the Capacitor storage format) and automatically manages replication and durability across the region/multi-region a dataset is created in. The two layers — Dremel-style compute and Colossus storage — are connected by **Jupiter**, Google's petabit-scale internal network, which is fast enough that compute and storage can live on physically separate machines and still deliver interactive query performance. This is what makes the serverless model practical: BigQuery can attach as many (or as few) compute "slots" to a query as needed at execution time, entirely independent of how or where the underlying table data is stored, and release that compute the instant the query finishes.

## When to Use / When Not To

**Good fit:**
- Teams already on Google Cloud who want a warehouse with no infrastructure to manage — no cluster sizing, no idle-warehouse cost, nothing to pause/resume.
- Spiky, unpredictable, or exploratory query patterns, since on-demand pricing means you pay only for bytes scanned per query with no minimum running compute.
- Workloads that benefit from tight integration with GCP's data/ML stack (Dataflow pipelines feeding BigQuery, Vertex AI training against BigQuery tables, Looker dashboards).
- Semi-structured/nested data (deeply nested JSON-like event data) thanks to native `STRUCT`/`ARRAY` support.
- Real-time-ish analytics via streaming inserts feeding directly into query-able tables.

**Weaker fit / considerations:**
- **Cost model**: on-demand pricing bills by *bytes scanned per query*, not by time compute runs — this is excellent for bursty, ad-hoc use but means an unpartitioned, unclustered table scanned repeatedly by a dashboard can get surprisingly expensive; the mitigations are partitioning/clustering, materialized views, BI Engine, and query cost estimation via dry runs. Predictable, heavy, always-on workloads are often cheaper under capacity-based (slot) pricing/reservations than on-demand, but that requires estimating and managing a slot commitment (similar in spirit to sizing a Snowflake warehouse, but purchased in slots rather than warehouse-size credits).
- Because compute is not something you provision, there is less direct control over per-query performance isolation compared to picking a dedicated warehouse size for a specific workload — heavy concurrent usage under on-demand pricing draws from a shared project-level slot pool unless reservations are configured.
- Not designed for OLTP-style single-row transactional updates at low latency; use Spanner, Cloud SQL, Bigtable, or AlloyDB for that and federate/query into BigQuery for analytics.
- Very small teams doing infrequent, small-scale analysis may find on-demand's simplicity ideal, whereas large, steady enterprise workloads should model out slot reservations before committing, since on-demand costs scale directly with data scanned and can be harder to forecast than a fixed compute footprint.

## Installation & Setup

BigQuery has no local install — it is a fully managed GCP service. Setup is at the project level:

1. Create (or select) a Google Cloud project and enable billing and the BigQuery API.
2. Create a **dataset** (BigQuery's namespace for tables) in a chosen region/multi-region.
3. Install the official Python client:

```bash
pip install google-cloud-bigquery
pip install google-cloud-bigquery[pandas]   # adds pandas/pyarrow-based fetch helpers
pip install google-cloud-bigquery-storage   # faster bulk reads via the Storage API
```

4. Set up authentication. For local development, **Application Default Credentials (ADC)** via the `gcloud` CLI is the simplest path:

```bash
gcloud auth application-default login
gcloud config set project MY_PROJECT_ID
```

For services and production workloads, use a **service account** with a scoped IAM role (e.g., `roles/bigquery.dataViewer`, `roles/bigquery.jobUser`), pointing the client at its key via an environment variable:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"
```

On GCP compute (Compute Engine, Cloud Run, GKE, Cloud Functions), the attached service account's credentials are picked up automatically with no key file needed.

## Working with Python

### 1. Connecting / authenticating

```python
from google.cloud import bigquery

# Uses Application Default Credentials (gcloud login, service account env var,
# or the attached service account if running on GCP infrastructure)
client = bigquery.Client(project="my-project-id")

print("Connected to project:", client.project)
```

### 2. Running a query and pulling results into pandas

```python
query = """
    SELECT
        region,
        product_id,
        SUM(amount) AS total_sales
    FROM `my-project-id.sales.sales_data`
    WHERE transaction_date >= '2026-01-01'
    GROUP BY region, product_id
    ORDER BY total_sales DESC
"""

query_job = client.query(query)          # starts the query job (async under the hood)
df = query_job.result().to_dataframe()   # blocks until done, returns a pandas DataFrame

print(df.head())
print(df.dtypes)
```

### 3. Loading data (bulk load from a local file and from GCS)

```python
from google.cloud import bigquery

table_id = "my-project-id.sales.raw_events"

# --- Load from a local newline-delimited JSON file ---
job_config = bigquery.LoadJobConfig(
    source_format=bigquery.SourceFormat.NEWLINE_DELIMITED_JSON,
    autodetect=True,
    write_disposition=bigquery.WriteDisposition.WRITE_APPEND,
)

with open("events_2026_08_18.json", "rb") as source_file:
    load_job = client.load_table_from_file(source_file, table_id, job_config=job_config)

load_job.result()  # wait for the job to complete
print(f"Loaded {load_job.output_rows} rows into {table_id}")

# --- Bulk load directly from Google Cloud Storage (typically much faster) ---
gcs_job_config = bigquery.LoadJobConfig(
    source_format=bigquery.SourceFormat.PARQUET,
    write_disposition=bigquery.WriteDisposition.WRITE_APPEND,
)

gcs_uri = "gs://my-bucket/events/2026-08-18/*.parquet"
load_job = client.load_table_from_uri(gcs_uri, table_id, job_config=gcs_job_config)
load_job.result()
print(f"Loaded from GCS into {table_id}, total rows now: {client.get_table(table_id).num_rows}")
```

### 4. Advanced: partitioned/clustered tables and BigQuery ML in SQL

Creating a partitioned and clustered table keeps future query costs down by letting BigQuery skip data that can't match a query's filters:

```python
schema = [
    bigquery.SchemaField("transaction_date", "DATE"),
    bigquery.SchemaField("region", "STRING"),
    bigquery.SchemaField("product_id", "STRING"),
    bigquery.SchemaField("amount", "FLOAT64"),
]

table = bigquery.Table("my-project-id.sales.sales_data", schema=schema)
table.time_partitioning = bigquery.TimePartitioning(
    type_=bigquery.TimePartitioningType.DAY,
    field="transaction_date",
)
table.clustering_fields = ["region", "product_id"]

table = client.create_table(table, exists_ok=True)
print(f"Created partitioned/clustered table {table.table_id}")
```

Training and using a model with BigQuery ML is expressed entirely in SQL and can be issued through the same Python client — no data ever leaves BigQuery:

```python
create_model_sql = """
CREATE OR REPLACE MODEL `my-project-id.sales.churn_model`
OPTIONS(
    model_type = 'LOGISTIC_REG',
    input_label_cols = ['churned']
) AS
SELECT
    tenure_months,
    monthly_spend,
    support_tickets,
    churned
FROM `my-project-id.sales.customer_features`
WHERE snapshot_date < '2026-07-01'
"""
client.query(create_model_sql).result()

predict_sql = """
SELECT
    customer_id,
    predicted_churned,
    predicted_churned_probs
FROM ML.PREDICT(
    MODEL `my-project-id.sales.churn_model`,
    (
        SELECT customer_id, tenure_months, monthly_spend, support_tickets
        FROM `my-project-id.sales.customer_features`
        WHERE snapshot_date = '2026-08-01'
    )
)
"""
predictions_df = client.query(predict_sql).result().to_dataframe()
print(predictions_df.head())
```

## Project Ideas

1. **BI/analytics pipeline** — Ingest raw events via Pub/Sub + Dataflow (or a scheduled batch load) into a `raw` dataset, transform into a partitioned/clustered star schema (`fct_sales` partitioned by day, `dim_customer`, `dim_product`) in a `marts` dataset using scheduled queries or `dbt-bigquery`, and connect Looker Studio or Looker for dashboards. Add a materialized view for the dashboard's most common aggregation to cut both latency and scan cost.

2. **ML feature store built on BigQuery** — Maintain feature tables (e.g., `customer_features`) partitioned by a daily `snapshot_date`, refreshed by scheduled queries or a Dataflow/Cloud Composer pipeline, giving natural point-in-time correctness for training-set generation (just filter `snapshot_date <= training_cutoff`). Train directly in-warehouse with BigQuery ML for tabular models, or export via `to_dataframe()`/BigQuery Storage API to train in scikit-learn/XGBoost, writing predictions back to a `predictions` table that downstream services or Vertex AI endpoints can consume.

3. **Cost-optimized ELT pipeline** — Land data first into a partitioned, clustered `raw` layer, use `--dry_run` query execution (or the client's `QueryJobConfig(dry_run=True)`) in CI to estimate bytes-scanned cost before merging new transformation SQL, and evaluate whether steady scheduled-query workloads should move from on-demand to a BigQuery flat-rate/autoscaling reservation. Track cost with `INFORMATION_SCHEMA.JOBS` views to attribute bytes-scanned spend per pipeline stage or team.

## Official Resources

- BigQuery product page: https://cloud.google.com/bigquery
- BigQuery documentation: https://cloud.google.com/bigquery/docs
- BigQuery introduction / architecture: https://cloud.google.com/bigquery/docs/introduction
- BigQuery ML introduction: https://cloud.google.com/bigquery/docs/bqml-introduction
- Partitioned tables guide: https://cloud.google.com/bigquery/docs/partitioned-tables
- google-cloud-bigquery Python client reference: https://cloud.google.com/python/docs/reference/bigquery/latest
- BigQuery pricing overview: https://cloud.google.com/bigquery/pricing
