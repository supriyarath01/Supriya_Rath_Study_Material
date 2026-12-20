# Databricks and Delta Lake: Cheat Sheet

> **Group:** 08 · Databricks and Delta Lake · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## Databricks in one breath

A cloud data and AI platform built around Apache Spark by Spark's creators (founded 2013), on AWS, Azure and Google Cloud. A **lakehouse** = cheap lake storage + warehouse features (transactions, schemas, governance), given by **Delta Lake** and **Unity Catalog**.

## Platform terms

| Term | One line |
|---|---|
| Control plane | What Databricks runs for you: web app, notebooks, jobs, Unity Catalog metadata |
| Compute plane | Where data is processed: classic (your cloud account) or serverless (Databricks' account) |
| All-purpose compute | Interactive clusters for notebooks; you start and stop them |
| Job compute | Created for a job run, deleted after; cheaper; use in production |
| Serverless compute | Databricks manages it; starts in seconds |
| SQL warehouse | Compute for SQL queries and dashboards |
| Databricks Runtime | Cluster software: Spark + Delta + libraries; LTS versions last longest |
| Photon | Fast C++ query engine for SQL and DataFrames |
| Autoscaling / auto-termination | Add or remove workers with load / stop idle clusters |
| Unity Catalog | Governs all data: names, permissions, lineage, audit |
| Metastore → catalog → schema → table | Three-level name: `retail.silver.sales` |
| Managed table | Unity Catalog owns the files; DROP removes data |
| External table | Files in your own path; DROP removes only the definition |
| Volume | Governed folder for files: `/Volumes/retail/bronze/raw_files/` |
| DBFS | Older built-in file system (`dbfs:/`); legacy, use volumes |
| Free Edition | Free serverless workspace for practice (replaced Community Edition) |

## Notebook essentials

```python
%sql            # also %python, %md, %sh, %pip, %run ./config
display(df)     # interactive table or chart
dbutils.fs.ls("/Volumes/retail/bronze/raw_files/")
dbutils.widgets.text("run_date", "2025-03-01"); run_date = dbutils.widgets.get("run_date")
dbutils.secrets.get(scope="retail-secrets", key="mq-password")   # prints [REDACTED]
```

## Delta Lake essentials

| Idea | One line |
|---|---|
| Delta table | Parquet files + `_delta_log` (one JSON commit per version; checkpoint every 10 commits) |
| ACID | A change is visible only after its commit; readers read a snapshot |
| Optimistic concurrency | No locks; conflicting second commit fails and retries |
| Schema enforcement | Mismatched writes fail; `mergeSchema` adds expected new columns |
| Time travel | Query old versions until VACUUM removes their files |
| Data skipping | Per-file min/max stats let queries skip files |
| VACUUM retention | 7 days (168 hours) by default |

```sql
MERGE INTO retail.silver.sales AS t
USING corrections AS c
    ON t.sale_id = c.sale_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

DESCRIBE HISTORY retail.silver.sales;
SELECT * FROM retail.silver.sales VERSION AS OF 0;
SELECT * FROM retail.silver.sales TIMESTAMP AS OF '2025-03-04 08:10:00';
RESTORE TABLE retail.silver.sales TO VERSION AS OF 0;
OPTIMIZE retail.silver.sales ZORDER BY (store_id);
VACUUM retail.silver.sales DRY RUN;
ALTER TABLE retail.silver.sales SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
CREATE TABLE t (...) CLUSTER BY (sale_date, store_id);   -- liquid clustering
```

```python
df.write.format("delta").mode("append").option("mergeSchema", "true").saveAsTable("retail.bronze.sales")
df.write.format("delta").mode("overwrite").option("replaceWhere", "sale_date = '2025-03-01'").saveAsTable("retail.gold.daily_store_sku_sales")
DeltaTable.forName(spark, "retail.silver.sales").alias("t").merge(c_df.alias("c"), "t.sale_id = c.sale_id") \
    .whenMatchedUpdateAll().whenNotMatchedInsertAll().execute()
spark.read.option("versionAsOf", 0).table("retail.silver.sales")
```

## Pipelines on Databricks

```python
(spark.readStream.format("cloudFiles")                     # Auto Loader
    .option("cloudFiles.format", "csv")
    .option("cloudFiles.schemaLocation", "<schema folder>")
    .load("gs://retail-raw-data/sales/")
    .writeStream.option("checkpointLocation", "<checkpoint folder>")
    .trigger(availableNow=True)                             # process new files, then stop
    .toTable("retail.bronze.sales"))
```

| Tool | One line |
|---|---|
| Auto Loader | Loads only new files; checkpoint = which files are done; `_rescued_data` keeps misfits |
| Schema evolution (Auto Loader) | Default `addNewColumns`: stops once, then restarts with the new column |
| Lakeflow Jobs (Workflows) | Tasks + dependencies + schedule (Quartz cron `0 0 2 * * ?`) + retries + alerts |
| Lakeflow Declarative Pipelines (DLT) | Declare tables; expectations warn, `DROP ROW` or `FAIL UPDATE` |
| Databricks SQL | SQL warehouses, dashboards, alerts, Genie (plain-English questions) |
| Git folders | Connect workspace folders to Git |
| Asset Bundles | Jobs as code in `databricks.yml`; `databricks bundle deploy -t prod` |

## Your GCP pipeline on Databricks

| GCP | Databricks |
|---|---|
| `gs://retail-raw-data/` | Unity Catalog external location |
| Read the day's files | Auto Loader into `retail.bronze.sales` |
| Dataproc workflow template | Lakeflow Job on job compute or serverless |
| Partitioned Parquet + dynamic overwrite | Delta table + `replaceWhere` or MERGE |
| BigQuery validation SQL | SQL check task or expectations |
| Cloud Scheduler about 2 AM | Job schedule |
| Jenkins → `gs://retail-code/` | Jenkins → `databricks bundle deploy` |

## Platform comparison

| | Databricks | Dataproc | BigQuery |
|---|---|---|---|
| Is | Multi-cloud lakehouse platform | Managed Spark on Google Cloud | Serverless SQL warehouse |
| Pays | DBUs + machines (or serverless) | Machines per second + small fee | Bytes scanned or slots |
| Effort | Low | Medium | Very low |

## Practice numbers

Bronze 12 rows (5,150.00) · silver 9 rows (4,490.00) · lesson MERGE (sale 9 updated, sale 8 inserted) → 10 rows (4,670.00) · practice MERGE (sale 10 updated, sale 12 inserted) → 10 rows (5,080.00).

## Must remember

- Same Spark everywhere: your PySpark skills move to Databricks unchanged.
- Job compute or serverless for production; all-purpose for development.
- Delta = Parquet + log: ACID, MERGE, time travel, schema enforcement.
- MERGE and `replaceWhere` keep re-runs idempotent.
- VACUUM ends time travel for old versions (default 7 days).
- Auto Loader + checkpoint + `availableNow` = incremental batch.
- Be honest: production on Dataproc, hands-on practice on Databricks.

---
⬅️ Previous: [Databricks vs Dataproc, and practice](04_Databricks_vs_Dataproc_And_Practice.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](06_Interview_QA.md)
