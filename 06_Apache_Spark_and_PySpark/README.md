# 06 · Apache Spark and PySpark

> **Study time for this group:** about 6 hours 30 minutes · **Day:** 3–4 of the 7-day plan · **Files:** 10

## Why this matters for your interview

PySpark is the main tool of your current job, so expect the deepest questions here. Interviewers will check that you understand how Spark works inside (driver, executors, lazy evaluation, shuffles), that you can write clean DataFrame code without looking things up, and that you can explain how you made a daily job correct, safe to re-run and fast. Every lesson ends by connecting the topic to your Fairway Stores pipeline.

## What your CV says

> - "Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL on Google Cloud (Dataproc, GCS, BigQuery)"
> - "Apache Spark (PySpark)"
> - "Built an automated PySpark batch pipeline for the client Fairway Stores … with cleansing, deduplication, and business-rule transformations"
> - "built and validated the change through Spark pipelines on Google Cloud"
> - "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting"

## Concept map

The diagram shows the order of the lessons, from how Spark works inside to tuning a real job.

```mermaid
flowchart LR
    A["Architecture<br/>driver and executors"] --> B["Lazy DataFrames<br/>and the DAG"]
    B --> C["Read with a schema<br/>write partitioned"]
    C --> D["Transformations<br/>joins, aggregates"]
    D --> E["Windows, UDFs<br/>and precision"]
    E --> F["Partitions, joins<br/>and caching"]
    F --> G["Tuning and<br/>troubleshooting"]
    G --> H["Practice, cheat sheet<br/>and interview Q and A"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Why Spark, and Spark architecture](01_Why_Spark_And_Spark_Architecture.md) | Distributed computing, driver and executors, jobs, stages and tasks, your first program | 40 min |
| 2 | [RDDs, DataFrames and lazy evaluation](02_RDDs_DataFrames_And_Lazy_Evaluation.md) | RDD vs DataFrame, Catalyst, transformations vs actions, narrow vs wide, reading `explain()` | 35 min |
| 3 | [Reading, writing and schemas](03_Reading_Writing_And_Schemas.md) | Explicit schemas, read modes, save modes, `partitionBy`, dynamic partition overwrite | 35 min |
| 4 | [DataFrame transformations](04_DataFrame_Transformations.md) | Columns, filters, nulls, duplicates, aggregations, every join type, the full cleaning step | 50 min |
| 5 | [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md) | Running totals, ranking, keep-latest, UDFs, rounding vs truncation, the float trap | 35 min |
| 6 | [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md) | Partition counts, `repartition` vs `coalesce`, join strategies, broadcast, cache and persist | 45 min |
| 7 | [Performance tuning and troubleshooting](07_Performance_Tuning_And_Troubleshooting.md) | Tuning checklist, data skew, AQE, executor sizing, Spark UI, common errors | 45 min |
| 8 | [PySpark coding practice](08_PySpark_Coding_Practice.md) | 18 problems on the practice dataset, with verified solutions | 60 min |
| 9 | [Cheat sheet](09_Cheat_Sheet.md) | One-page revision of the whole group | 10 min |
| 10 | [Interview questions and answers](10_Interview_QA.md) | 50 questions, from basics to scenarios and your CV | 35 min |

## How to study this group

- On Day 3, study lessons 1 to 7. On Day 4, start with the coding practice, then the cheat sheet and the Q&A.
- Install PySpark and run every code block on the practice dataset; your numbers should match the outputs (9 clean rows, a clean total of 4,490.00).
- Try each practice problem on your own before opening the solution.
- Learn the "keep the latest record per key" pattern and the decimal-safe truncation code by heart; both come straight from your projects.
- Say the Q&A answers out loud, especially "Questions about your CV", and mark the hard ones for Day 7.

---
⬅️ Previous group: [Data Engineering Concepts](../05_Data_Engineering_Concepts/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [Google Cloud (GCS, Dataproc, BigQuery)](../07_Google_Cloud_GCS_Dataproc_BigQuery/README.md)
