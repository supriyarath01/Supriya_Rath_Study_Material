# 08 · Databricks and Delta Lake

> **Study time for this group:** about 2 hours 45 minutes · **Day:** 5 of the 7-day plan · **Files:** 6

## Why this matters for your interview

Databricks is on your CV, and you are learning it now. Many data engineering teams use it, so interviewers like to ask about Delta Lake, MERGE, time travel and how Databricks compares with Dataproc. This group teaches the platform, the Delta table format and the pipeline tools. It also shows you how to answer Databricks questions honestly: your production Spark runs on Dataproc, and Databricks runs the same Spark.

## What your CV says

> - "Big Data & Data Engineering: Apache Spark (PySpark), Apache Kafka, Databricks, Real-time Data Streaming, Data Ingestion, ETL Pipeline Building, Data Warehousing, Data Transformation, Data Validation"
> - "writes curated, partitioned outputs back to GCS for downstream replenishment planning and reporting"

## Concept map

The diagram shows how the main ideas of this group fit together, from the platform to a daily pipeline.

```mermaid
flowchart LR
    A["Databricks platform<br/>workspace and compute"] --> B["Unity Catalog<br/>catalog.schema.table"]
    B --> C["Delta Lake tables<br/>Parquet plus log"]
    C --> D["MERGE, time travel,<br/>OPTIMIZE, VACUUM"]
    E["Auto Loader"] --> C
    F["Jobs and pipelines"] --> E
    C --> G["Databricks SQL<br/>and dashboards"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Databricks and the lakehouse](01_Databricks_And_The_Lakehouse.md) | The platform, compute types, notebooks, Unity Catalog, Free Edition | 35 min |
| 2 | [Delta Lake](02_Delta_Lake.md) | The transaction log, ACID, schema rules, MERGE, time travel, OPTIMIZE, VACUUM | 45 min |
| 3 | [Pipelines on Databricks](03_Pipelines_On_Databricks.md) | Medallion tables, Auto Loader, jobs, declarative pipelines, your pipeline on Databricks | 30 min |
| 4 | [Databricks vs Dataproc, and practice](04_Databricks_vs_Dataproc_And_Practice.md) | Platform comparison, an honest Databricks answer, six hands-on tasks | 20 min |
| 5 | [Cheat sheet](05_Cheat_Sheet.md) | Terms, syntax and numbers on one page | 10 min |
| 6 | [Interview questions and answers](06_Interview_QA.md) | 35 questions with model answers | 25 min |

## How to study this group

- Read lessons 1 to 3 in order; lesson 2 (Delta Lake) is the most important.
- Open a Databricks Free Edition workspace and do the six tasks in lesson 4; compare your results with the outputs shown.
- Learn the "How your GCP pipeline would look on Databricks" table in lesson 3 well; it answers many questions.
- Say the four "Questions about your CV" out loud until they feel natural and honest.

---
⬅️ Previous group: [Google Cloud: GCS, Dataproc, BigQuery](../07_Google_Cloud_GCS_Dataproc_BigQuery/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [Real-Time Streaming: Kafka and ActiveMQ](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/README.md)
