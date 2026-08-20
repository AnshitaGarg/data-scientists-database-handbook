# Snowflake

## Overview

A cloud data warehouse is a database system purpose-built for **analytical (OLAP)** workloads rather than **transactional (OLTP)** ones. Where an OLTP database (Postgres, MySQL, SQL Server) is optimized for many small, concurrent reads and writes on individual rows (placing an order, updating a user profile), an OLAP warehouse is optimized for scanning and aggregating huge volumes of historical data across few, wide, ad-hoc queries (revenue by region over three years, a feature aggregation across a billion events). Warehouses achieve this with a few structural choices that OLTP databases don't make:

- **Columnar storage** — data is stored column-by-column rather than row-by-row, so a query that touches 3 of 200 columns only reads those 3 columns off disk, and similar values compress extremely well.
- **Separation of storage and compute** — the data lives independently from the machines that query it, so compute capacity can be scaled up, down, or out without moving or reloading data, and multiple compute clusters can read the same data concurrently without contention.
- **Massively parallel, distributed query execution** — a single query is broken into fragments and run across many nodes simultaneously.

Snowflake, launched in 2014, was the first major warehouse built from scratch for the public cloud (running on AWS, Azure, or GCP) around this separation-of-storage-and-compute idea, packaged as a fully managed SaaS product — there is no cluster to patch, tune, or manually shard. Its distinguishing traits versus other warehouses are elastic, independently-scalable "virtual warehouses" for compute, a SQL dialect with strong semi-structured data support (native `VARIANT` type for JSON/Avro/Parquet), and a growing platform layer (Snowpark, Cortex, Marketplace) that pushes beyond pure SQL analytics into general data engineering and ML.

## Key Features

- **Separation of storage and compute** — data is stored once in a shared, compressed, columnar micro-partition format; any number of independent compute clusters can query it simultaneously without contending for resources.
- **Multi-cluster virtual warehouses** — a "warehouse" is a named, resizable compute cluster (XSMALL to 6XLARGE); multi-cluster warehouses can spin additional clusters up or down automatically to absorb concurrency spikes (many simultaneous users/queries) under Standard or Economy scaling policies.
- **Per-second, credit-based billing with auto-suspend/auto-resume** — warehouses bill in Snowflake credits while running and can be configured to suspend automatically after a period of inactivity and resume instantly when a new query arrives, so idle compute stops costing money.
- **Time Travel** — query, clone, or restore historical versions of a table, schema, or database as it existed at a past timestamp, offset, or statement ID (up to 90 days on higher editions), which is invaluable for recovering from bad loads or accidental drops.
- **Zero-copy cloning** — `CREATE TABLE ... CLONE` (or `CREATE DATABASE ... CLONE`) creates an instant, metadata-only copy of an object with no additional storage cost until the clone diverges from the source, enabling cheap dev/test/staging environments from production data.
- **Snowpark** — a DataFrame API and UDF/stored-procedure framework for Python, Java, and Scala that lets data engineers write native code that is pushed down and executed inside Snowflake's compute layer, instead of pulling data out to a separate cluster.
- **Snowflake Marketplace and Secure Data Sharing** — live, governed data can be shared or monetized across Snowflake accounts and organizations without copying or moving it, including cross-cloud and cross-region sharing.
- **Native semi-structured data support** — the `VARIANT`, `OBJECT`, and `ARRAY` types along with `FLATTEN` and dot-notation let you query JSON, Avro, ORC, Parquet, and XML directly in SQL without a rigid upfront schema.
- **Support for multiple table types** — standard Snowflake-managed tables, externally managed Apache Iceberg tables, and row-locking "Hybrid Tables" for light transactional/lookup workloads alongside analytics.
- **Cortex AI and Snowpark ML** — built-in large language model functions and ML/feature-engineering primitives that run next to the data, avoiding data egress for common AI/ML tasks.
- **Fine-grained governance** — role-based access control, dynamic data masking, row access policies, object tagging, and a data-classification layer usable across all data in the account.
- **Cross-cloud, cross-region replication and failover** — databases can be replicated across cloud providers/regions for disaster recovery and global data distribution.

## Architecture Notes

Snowflake's architecture is described as a hybrid of shared-disk and shared-nothing designs, organized into three logically independent layers:

1. **Storage layer** — all table data is persisted in cloud object storage (S3, Azure Blob, or GCS depending on the deployment) reorganized into Snowflake's compressed, columnar **micro-partition** format. This layer is shared by every compute cluster in the account; nothing about it is tied to a specific warehouse.
2. **Compute layer (virtual warehouses)** — each virtual warehouse is an independent MPP (massively parallel processing) compute cluster that reads micro-partitions from storage, executes SQL/Snowpark, and caches recently used data locally for speed. Because warehouses are independent, a heavy ELT job, a BI dashboard, and a data science notebook can each run on their own warehouse, sized appropriately, without competing for the same compute.
3. **Cloud services layer** — a layer of stateless services (not billed as compute) that handles authentication, access control, query parsing and optimization, metadata management, and infrastructure coordination across the whole account. This layer is what allows features like Time Travel and zero-copy cloning to work purely via metadata operations rather than data movement.

Because compute and storage are decoupled, resizing a warehouse (say, from Small to Large) does not require reloading or repartitioning data — it simply changes how many nodes are attached to process the same underlying micro-partitions.

## When to Use / When Not To

**Good fit:**
- SQL-first analytics, BI dashboards, and ELT pipelines where multiple teams need independent, predictably-billed compute against a shared copy of the data.
- Workloads with highly variable concurrency (e.g., dashboards hit by hundreds of users at 9am) where multi-cluster auto-scaling absorbs spikes without manual intervention.
- Organizations needing to share or monetize live data externally (Secure Data Sharing/Marketplace) without building and maintaining APIs.
- Teams that want managed infrastructure with minimal tuning (no indexes, no manual partitioning required for most workloads) and strong governance controls.

**Weaker fit / considerations:**
- **Cost model**: Snowflake bills **compute** by the second (in credits, converted to a dollar rate by cloud platform/edition) for however long a virtual warehouse is running, plus separate **storage** costs for data at rest. This means cost is a function of warehouse *size* and *runtime*, not directly of bytes scanned — a forgotten warehouse left running (or auto-suspend disabled) burns credits even on trivial queries, so cost discipline requires warehouse sizing, auto-suspend timeouts, and query/warehouse-usage monitoring. High-concurrency multi-cluster scaling can also multiply costs quickly if scaling policies aren't tuned.
- Very low-latency, high-throughput OLTP-style point lookups and updates are not the target workload (Hybrid Tables narrow this gap somewhat, but Snowflake is not a general-purpose transactional database).
- Extremely small, ad-hoc, infrequent querying may make an on-demand/serverless model (like BigQuery's default) cheaper, since Snowflake still requires a running (even if auto-resumed) warehouse per query.
- Heavy custom infrastructure control (e.g., pinning specific hardware, exotic storage formats outside Iceberg/Snowflake native) is intentionally abstracted away — that's a feature for most users, but a limitation for a few.

## Installation & Setup

There is no local "install" of Snowflake itself — it is a managed SaaS service. Setup is at the account level:

1. Sign up for a Snowflake account (trial or paid) on a chosen cloud platform/region.
2. In Snowsight (the web UI) or via SQL, create a **warehouse**, **database**, and **schema** to work in, and a **role** with appropriate grants for your user.
3. For programmatic/Python access, install the official connector and (optionally) Snowpark:

```bash
pip install snowflake-connector-python
pip install snowflake-connector-python[pandas]   # adds fast pandas fetch support
pip install snowflake-snowpark-python            # DataFrame API / UDFs
```

4. Configure authentication. Username/password works for quick starts, but **key pair authentication** is the recommended, non-interactive approach for services and scripts:

```bash
# Generate an unencrypted 2048-bit RSA private key
openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt

# Derive the corresponding public key
openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub
```

```sql
-- In Snowflake, register the public key against your user
ALTER USER my_user SET RSA_PUBLIC_KEY='<contents of rsa_key.pub, without header/footer lines>';
```

The private key file (`rsa_key.p8`) then stays on the client machine/service and is referenced directly by the Python connector — no password is transmitted.

## Working with Python

### 1. Connecting / authenticating (key pair auth)

```python
import snowflake.connector
from cryptography.hazmat.primitives import serialization

# Load the private key generated during setup
with open("rsa_key.p8", "rb") as key_file:
    p_key = serialization.load_pem_private_key(
        key_file.read(),
        password=None,  # set to your passphrase (as bytes) if the key is encrypted
    )

private_key_bytes = p_key.private_bytes(
    encoding=serialization.Encoding.DER,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.NoEncryption(),
)

conn = snowflake.connector.connect(
    user="MY_USER",
    account="MY_ORG-MY_ACCOUNT",   # e.g. "xy12345.us-east-1"
    private_key=private_key_bytes,
    warehouse="ANALYTICS_WH",
    database="SALES_DB",
    schema="PUBLIC",
    role="ANALYST",
)

print("Connected:", conn.session_id)
```

### 2. Running a query and pulling results into pandas

```python
import pandas as pd

query = """
    SELECT region, product_id, SUM(amount) AS total_sales
    FROM sales_data
    WHERE transaction_date >= '2026-01-01'
    GROUP BY region, product_id
"""

cur = conn.cursor()
try:
    cur.execute(query)
    df: pd.DataFrame = cur.fetch_pandas_all()   # requires the [pandas] extra
finally:
    cur.close()

print(df.head())
print(df.dtypes)
```

### 3. Loading data (bulk load via an internal/external stage)

Bulk loading in Snowflake is a two-step `PUT` (upload to a stage) + `COPY INTO` (load into a table) pattern — far more efficient than row-by-row `INSERT`s for anything beyond trivial volumes.

```python
cur = conn.cursor()
try:
    # 1. Ensure the target table exists
    cur.execute("""
        CREATE TABLE IF NOT EXISTS raw_events (
            event_id STRING,
            event_ts TIMESTAMP_NTZ,
            payload VARIANT
        )
    """)

    # 2. Upload a local file to the table's internal stage
    cur.execute("PUT file:///data/events_2026_08_18.json.gz @%raw_events AUTO_COMPRESS=FALSE")

    # 3. Copy the staged file into the table
    cur.execute("""
        COPY INTO raw_events
        FROM @%raw_events
        FILE_FORMAT = (TYPE = 'JSON')
        ON_ERROR = 'CONTINUE'
    """)
finally:
    cur.close()
```

To load directly from cloud storage instead of a local file, point `COPY INTO` at an external stage backed by an S3 bucket or GCS/Azure container:

```sql
CREATE STAGE IF NOT EXISTS s3_events_stage
  URL = 's3://my-bucket/events/'
  CREDENTIALS = (AWS_KEY_ID = '...' AWS_SECRET_KEY = '...');

COPY INTO raw_events
FROM @s3_events_stage
FILE_FORMAT = (TYPE = 'JSON')
ON_ERROR = 'CONTINUE';
```

### 4. Advanced: Snowpark DataFrame + a Python UDF

Snowpark lets you express transformations as a DataFrame API that compiles down to SQL executed inside Snowflake, and register ordinary Python functions as UDFs that run row-wise inside the same engine — avoiding any data movement to a client machine.

```python
from snowflake.snowpark import Session
from snowflake.snowpark.functions import col, udf
from snowflake.snowpark.types import FloatType

session = Session.builder.configs({
    "account": "MY_ORG-MY_ACCOUNT",
    "user": "MY_USER",
    "private_key": private_key_bytes,   # from step 1
    "warehouse": "ANALYTICS_WH",
    "database": "SALES_DB",
    "schema": "PUBLIC",
}).create()

# DataFrame API: filter + aggregate, pushed down and executed server-side
sales_df = session.table("sales_data")
region_totals = (
    sales_df
    .filter(col("transaction_date") >= "2026-01-01")
    .group_by("region")
    .sum("amount")
    .sort(col("SUM(AMOUNT)").desc())
)
region_totals.show()

# Register a Python UDF that runs inside Snowflake's compute layer
@udf(name="apply_discount", is_permanent=True, stage_location="@my_udf_stage", replace=True)
def apply_discount(amount: float, discount_pct: float) -> float:
    return round(amount * (1 - discount_pct), 2)

discounted = sales_df.select(
    col("product_id"),
    apply_discount(col("amount"), 0.1).alias("discounted_amount"),
)
discounted.show()
```

## Project Ideas

1. **BI/analytics pipeline** — Land raw events from an app or CRM into a `RAW` schema via `COPY INTO` from an S3/GCS stage, transform into a `STAGING` schema with `dbt` (or plain SQL views) into a dimensional star schema (`FACT_SALES`, `DIM_CUSTOMER`, `DIM_PRODUCT`, `DIM_DATE`), and expose a `MARTS` schema for BI tools (Looker, Tableau, Sigma). Use a small warehouse for scheduled transforms and a separate, auto-suspending warehouse for BI query traffic so the two workloads never contend or show up on the same cost line.

2. **ML feature store on Snowflake** — Build feature tables (e.g., `CUSTOMER_FEATURES`, `PRODUCT_FEATURES`) refreshed on a schedule by Snowpark Python stored procedures/tasks, with point-in-time correctness handled via a `feature_ts` column and Time Travel used to reproduce a training set exactly as it looked at a past date. Train models with Snowpark ML or export a Snowpark DataFrame directly to pandas/scikit-learn for offline training, then write predictions back to a `PREDICTIONS` table for downstream consumption.

3. **Cost-optimized ELT pipeline** — Use zero-copy cloning to spin up a full-scale `DEV` clone of `PROD` for testing transformations with zero extra storage cost, run transformations on a right-sized, auto-suspend warehouse (e.g., suspend after 60 seconds idle), and use resource monitors plus `ACCOUNT_USAGE`/`WAREHOUSE_METERING_HISTORY` views to track credit consumption per pipeline stage and catch runaway warehouses before they inflate the bill.

## Official Resources

- Snowflake homepage: https://www.snowflake.com/
- Snowflake documentation: https://docs.snowflake.com/
- Key concepts & architecture: https://docs.snowflake.com/en/user-guide/intro-key-concepts
- Multi-cluster warehouses: https://docs.snowflake.com/en/user-guide/warehouses-multicluster
- Time Travel: https://docs.snowflake.com/en/user-guide/data-time-travel
- Key pair authentication: https://docs.snowflake.com/en/user-guide/key-pair-auth
- Python Connector guide: https://docs.snowflake.com/en/developer-guide/python-connector/python-connector-example
- Snowpark Python developer guide: https://docs.snowflake.com/en/developer-guide/snowpark/python/index
- Snowflake Marketplace: https://www.snowflake.com/en/data-cloud/marketplace/
