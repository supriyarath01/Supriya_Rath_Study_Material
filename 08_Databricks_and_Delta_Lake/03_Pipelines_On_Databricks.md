# Pipelines on Databricks

> **Group:** 08 · Databricks and Delta Lake · **Lesson 3 of 4** · **Study time:** about 30 minutes
>
> **You will learn:**
> - how the medallion layers (bronze, silver, gold) map to Unity Catalog tables
> - how Auto Loader picks up new files, and how `trigger(availableNow=True)` runs it like a batch
> - how Databricks Jobs, Lakeflow Declarative Pipelines and Asset Bundles run and deploy pipelines
> - how your GCP pipeline would look if it were built on Databricks

## 1. The big picture, in plain words

A data pipeline on Databricks follows the same steps you already know: read raw files, clean them, apply business rules, aggregate, validate, and serve. Only the tools change. The diagram below shows a typical daily pipeline on Databricks, from raw files to dashboards.

```mermaid
flowchart LR
    A[("Raw CSV files<br/>cloud storage")] -->|"Auto Loader"| B["Bronze table<br/>raw as it arrived"]
    B -->|"clean and MERGE"| C["Silver table<br/>clean, deduplicated"]
    C -->|"aggregate"| D["Gold table<br/>store x SKU x day"]
    D --> E["Databricks SQL<br/>reports and dashboards"]
    J["Databricks Job<br/>daily schedule"] -.->|"runs each step"| B
```

## 2. The medallion layers as Unity Catalog tables

The **medallion architecture** organizes data in three layers: **bronze** (raw data as it arrived), **silver** (cleaned and deduplicated) and **gold** (aggregated and ready for business use). You learned it in [ETL, ELT and data transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md). On Databricks, each layer is simply a schema in Unity Catalog, and each step writes a Delta table.

| Layer | Table in this material | What it holds |
|---|---|---|
| Bronze | `retail.bronze.sales` | Every raw line as it arrived, plus the source file name and load time |
| Silver | `retail.silver.sales` | Clean lines: duplicates removed, bad rows quarantined, latest record per `sale_id` |
| Gold | `retail.gold.daily_store_sku_sales` | One row per store, SKU and day, with region and category added |

Small master tables (`stores`, `products`) need no cleaning in this material, so they stay in bronze and are joined from there.

> 💡 **Analogy:** Bronze, silver and gold are vegetables from the market (raw), washed and cut (clean), and the cooked dish (ready to serve).

## 3. Auto Loader: picking up new files

**Auto Loader** is a Databricks feature that finds new files in cloud storage and loads only those, every time it runs. You use it with the source format `cloudFiles`. It remembers which files it has already loaded, so a file is never loaded twice and never missed.

```python
from pyspark.sql import functions as F

(spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("cloudFiles.inferColumnTypes", "true")
    .option("cloudFiles.schemaLocation", "/Volumes/retail/bronze/checkpoints/sales_schema")
    .load("gs://retail-raw-data/sales/")
    .withColumn("source_file", F.col("_metadata.file_path"))  # which file each row came from
    .withColumn("ingested_at", F.current_timestamp())         # when we loaded it
    .writeStream
    .option("checkpointLocation", "/Volumes/retail/bronze/checkpoints/sales")
    .trigger(availableNow=True)
    .toTable("retail.bronze.sales"))
```

The important options:

- **`cloudFiles.schemaLocation`**: Auto Loader **infers** the schema (works out column names and types) from the first files and saves it here. With `inferColumnTypes`, numbers become numbers instead of text.
- **Schema evolution**: by default (`addNewColumns` mode), when a file brings a new column, the stream stops once, saves the new schema, and includes the column after a restart. A job with retries restarts by itself.
- **`_rescued_data`**: when Auto Loader infers the schema, it adds this column. Values that do not fit the schema land there instead of being lost.
- **`checkpointLocation`**: the **checkpoint** is a folder where the stream records which files it has finished. It is what makes "never twice, never missed" work.

> 💡 **Analogy:** Auto Loader is like a mailroom clerk who opens only the new letters each morning and writes every opened letter's number in a register. The register is the checkpoint, so no letter is opened twice or forgotten.

On Databricks for Google Cloud, a bucket like `gs://retail-raw-data/` is registered in Unity Catalog as an **external location**, which controls who may read it.

## 4. Streaming code that runs like a batch

Auto Loader is a **Structured Streaming** source: it uses `readStream` and `writeStream`. You will study streaming fully in [Spark Structured Streaming with Kafka](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/03_Spark_Structured_Streaming_With_Kafka.md). Here you only need the **trigger**, which decides when the stream processes data:

| Trigger | What happens | Typical use |
|---|---|---|
| Default (no trigger) | Runs micro-batches one after another, forever | Near-real-time loading |
| `processingTime="5 minutes"` | Runs one micro-batch every 5 minutes, forever | Regular small loads |
| `availableNow=True` | Processes all new files, then stops | Scheduled daily or hourly jobs |

`availableNow=True` gives you the best of both worlds. The job runs once a day like a batch job, but thanks to the checkpoint it loads only the files that arrived since the last run. That is **incremental** loading, with no high-water-mark code to write yourself.

> 📌 **Remember:** Auto Loader + checkpoint + `trigger(availableNow=True)` = a daily batch job that loads only new files, exactly once.

## 5. Building silver and gold

The silver step applies the same rules as your Dataproc job: cast types, quarantine bad rows, remove duplicates, keep the latest record per `sale_id`, then MERGE into `retail.silver.sales` (see [Delta Lake](02_Delta_Lake.md)). The gold step aggregates silver to the store-SKU-day grain. In SQL:

```sql
CREATE OR REPLACE TABLE retail.gold.daily_store_sku_sales AS
SELECT
    s.sale_date,
    s.store_id,
    st.region,
    s.sku_id,
    p.category,
    SUM(s.qty) AS total_qty,
    SUM(s.amount) AS total_amount
FROM retail.silver.sales s
JOIN retail.bronze.stores st
    ON s.store_id = st.store_id
JOIN retail.bronze.products p
    ON s.sku_id = p.sku_id
GROUP BY s.sale_date, s.store_id, st.region, s.sku_id, p.category;
```

With the 9 clean practice rows, gold has 9 rows. A finance view by region reads from gold:

```sql
SELECT
    region,
    SUM(total_amount) AS total_amount
FROM retail.gold.daily_store_sku_sales
GROUP BY region
ORDER BY total_amount DESC;
```

**Output:**

| region | total_amount |
|---|---|
| West | 2900.00 |
| East | 1590.00 |

For a daily production job, you would rebuild only the run date in gold with `replaceWhere`, instead of replacing the whole table.

## 6. Databricks Jobs: running the steps in order

A **job** (Databricks calls the feature **Lakeflow Jobs**; older screens say **Workflows**) runs one or more **tasks** on a schedule. A task can be a notebook, a Python file, a SQL query or a pipeline. Tasks can depend on each other, forming a graph. The diagram below shows a daily job for the retail pipeline.

```mermaid
flowchart LR
    A["ingest_bronze<br/>Auto Loader"] --> B["build_silver<br/>clean and MERGE"]
    B --> C["build_gold<br/>aggregate"]
    C --> D["validate<br/>SQL checks"]
```

| Job setting | What it does | Example |
|---|---|---|
| **Tasks and dependencies** | Which steps run, and in what order | `build_silver` waits for `ingest_bronze` |
| **Schedule** | When the job starts (Quartz cron syntax) | `0 0 2 * * ?` = every day at 2:00 AM |
| **Parameters** | Values passed to every task; notebooks read them with widgets | `run_date = 2025-03-01` |
| **Retries** | Re-run a failed task automatically | 2 retries, a few minutes apart |
| **Timeout** | Stop a task that runs too long | Fail after 1 hour |
| **Notifications** | Tell people when something fails | Email the team on failure |
| **Compute** | Where tasks run | Job compute or serverless, created for the run |

If the validate task fails, the job fails and sends its alert, so nobody uses the gold data until someone checks it. That is the same rule your BigQuery validation scripts follow.

## 7. Lakeflow Declarative Pipelines (brief)

**Lakeflow Declarative Pipelines** (formerly **Delta Live Tables**, or DLT) let you declare *what* each table should contain. Databricks works out the order, the compute, the retries and the incremental processing. You can attach **expectations**, which are data quality rules on each table:

```sql
CREATE OR REFRESH STREAMING TABLE sales_bronze
AS SELECT * FROM STREAM read_files('gs://retail-raw-data/sales/', format => 'csv');

CREATE OR REFRESH MATERIALIZED VIEW sales_silver (
    CONSTRAINT qty_present EXPECT (qty IS NOT NULL) ON VIOLATION DROP ROW,
    CONSTRAINT qty_positive EXPECT (qty > 0) ON VIOLATION DROP ROW
)
AS SELECT DISTINCT * FROM sales_bronze;
```

An expectation can only record a failed row (the default), drop the row (`ON VIOLATION DROP ROW`), or stop the update (`ON VIOLATION FAIL UPDATE`). The pipeline shows how many rows failed each rule.

## 8. Databricks SQL and dashboards (brief)

**Databricks SQL** is the part of Databricks for analysts. You write queries in the SQL editor and run them on a **SQL warehouse**, which is compute made for SQL. You can build **dashboards** on top of queries and set **alerts** that email someone when a result crosses a limit. **Genie** lets business users ask questions in plain English and get SQL answers, the same idea as your ai-analytics-agent.

## 9. Git folders and Asset Bundles (brief)

**Git folders** (formerly Repos) connect a workspace folder to a Git repository, so you can pull, commit and push notebooks from the Databricks UI.

**Databricks Asset Bundles** describe jobs and pipelines as code, in a `databricks.yml` file kept in Git. A CI/CD tool such as Jenkins then deploys them the same way every time (see [CI/CD and Jenkins](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/02_CI_CD_And_Jenkins.md)).

```yaml
bundle:
  name: retail-pipeline

resources:
  jobs:
    daily_sales_job:
      name: daily-sales-job
      schedule:
        quartz_cron_expression: "0 0 2 * * ?"
        timezone_id: "Asia/Kolkata"
      tasks:
        - task_key: ingest_bronze
          notebook_task:
            notebook_path: ./notebooks/ingest_bronze.py
        - task_key: build_silver
          depends_on:
            - task_key: ingest_bronze
          notebook_task:
            notebook_path: ./notebooks/build_silver.py

targets:
  dev:
    default: true
  prod:
    mode: production
```

The CI pipeline runs `databricks bundle validate`, then `databricks bundle deploy -t prod`. These tasks run on serverless compute; for classic job compute, you add a cluster definition to the job.

## 10. How your GCP pipeline would look on Databricks

This table is your best tool for Databricks questions. It shows that you can carry your real design to a new platform.

| Your Fairway Stores pipeline on GCP | The same step on Databricks |
|---|---|
| Raw CSV files in `gs://retail-raw-data/` | Same bucket, registered as a Unity Catalog external location |
| Read the day's files with an explicit schema | Auto Loader into `retail.bronze.sales`, with a schema location and checkpoint |
| PySpark job code | The same PySpark code, in a notebook or Python file |
| Dataproc workflow template: create cluster, run, delete | A Lakeflow Job on job compute or serverless, created per run |
| Quarantine path for bad rows | A quarantine Delta table, or expectations that drop rows |
| Dedup: keep the latest record per `sale_id` | The same window logic, then MERGE into `retail.silver.sales` |
| Curated partitioned Parquet with dynamic partition overwrite | Delta table `retail.gold.daily_store_sku_sales`, rebuilt per day with `replaceWhere` |
| BigQuery validation SQL | A SQL validation task in the job, or pipeline expectations |
| Cloud Scheduler at about 2 AM | The job's own schedule |
| Jenkins copies code to `gs://retail-code/` | Jenkins runs `databricks bundle deploy` |
| ActiveMQ bridge starts a run | The bridge calls the Jobs API "run now" |

> 🎯 **Interview tip:** When asked "How would you build this on Databricks?", walk through this table row by row. Start with what stays the same (the PySpark logic, the cleaning rules, idempotent re-runs), then name the Databricks tool for each step.

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Databricks", "Data Ingestion", "ETL Pipeline Building" and "Data Validation" in your skills.

Each skill has a Databricks form. Data ingestion becomes Auto Loader. ETL pipeline building becomes jobs over bronze, silver and gold Delta tables. Data validation becomes SQL check tasks or expectations. Your real experience is the GCP version of the same pipeline. With the mapping in section 10, you can explain both versions.

## Quick recap

- The medallion layers become Unity Catalog schemas: `retail.bronze`, `retail.silver`, `retail.gold`.
- Auto Loader (`cloudFiles`) loads only new files and tracks them in a checkpoint.
- Auto Loader infers and evolves the schema, and keeps unfitting values in `_rescued_data`.
- `trigger(availableNow=True)` processes all new data, then stops: incremental loading on a schedule.
- A Databricks job runs dependent tasks with a schedule, parameters, retries and alerts.
- Lakeflow Declarative Pipelines declare tables and expectations; Databricks handles the rest.
- Asset Bundles keep jobs as code, and CI/CD deploys them with `databricks bundle deploy`.

## Check yourself

**1. What problem does the Auto Loader checkpoint solve?**

<details>
<summary>Show answer</summary>

It records which files have already been loaded. So each run loads only new files: no file is loaded twice, and no file is missed, even after a failure.

</details>

**2. You want a job that runs at 2 AM, loads all new files, and then stops. Which trigger do you use?**

<details>
<summary>Show answer</summary>

`trigger(availableNow=True)`. It processes everything that is new since the last run and then stops, so a scheduled job can run it like a batch.

</details>

**3. A new column appears in tomorrow's sales files. What does Auto Loader do by default?**

<details>
<summary>Show answer</summary>

In the default `addNewColumns` mode, the stream stops once, saves the new schema in the schema location, and includes the column after it restarts. A job with retries restarts it automatically.

</details>

**4. What are expectations in Lakeflow Declarative Pipelines?**

<details>
<summary>Show answer</summary>

Data quality rules attached to a table, such as `qty > 0`. A failed row can be only recorded, dropped, or made to stop the update, and the pipeline reports how many rows failed each rule.

</details>

**5. Name three parts of your GCP pipeline and their Databricks equivalents.**

<details>
<summary>Show answer</summary>

For example: Dataproc workflow template → a Lakeflow Job on job compute; partitioned Parquet with dynamic overwrite → a Delta table with `replaceWhere`; Cloud Scheduler → the job's schedule. BigQuery validation SQL → a SQL validation task is another good answer.

</details>

---
⬅️ Previous: [Delta Lake](02_Delta_Lake.md) · 🏠 [Group home](README.md) · ➡️ Next: [Databricks vs Dataproc, and practice](04_Databricks_vs_Dataproc_And_Practice.md)
