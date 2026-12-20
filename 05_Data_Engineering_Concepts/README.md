# 05 · Data Engineering Concepts

> **Study time for this group:** about 3 hours 45 minutes · **Day:** 2–3 of the 7-day plan · **Files:** 8

## Why this matters for your interview

Every data engineering interview tests the core ideas behind pipelines: how data comes in, how it is cleaned and shaped, how it is stored, how it is modeled for reports, and how you prove it is correct. These ideas sit under every tool on your CV. If you can explain them with your Fairway Stores pipeline as the example, the Spark and Google Cloud questions that follow become much easier.

## What your CV says

> - "Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL on Google Cloud"
> - "Data Ingestion, ETL Pipeline Building, Data Warehousing, Data Transformation, Data Validation"
> - "processes it on Google Cloud Dataproc with cleansing, deduplication, and business-rule transformations, and writes curated, partitioned outputs back to GCS"
> - "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery"

## Concept map

The diagram shows how the lessons follow data from its source to the people who use it, with validation checking the data along the way.

```mermaid
flowchart LR
    A["Sources<br/>files, databases, events"] -->|"lesson 2"| B["Ingestion<br/>landing zone"]
    B -->|"lesson 3"| C["Transformation<br/>ETL, medallion"]
    C -->|"lesson 4"| D["Storage<br/>Parquet, partitions"]
    D -->|"lesson 5"| E["Warehouse<br/>star schema"]
    E --> F["Reports and<br/>replenishment"]
    V["Validation<br/>lesson 6"] -->|"checks"| C
    V -->|"checks"| E
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [What is data engineering?](01_What_Is_Data_Engineering.md) | The role, data pipelines, the data lifecycle, batch vs streaming | 25 min |
| 2 | [Data ingestion](02_Data_Ingestion.md) | Sources, full vs incremental loads, high-water mark, CDC, landing zones, arrival checks | 30 min |
| 3 | [ETL, ELT and data transformation](03_ETL_ELT_And_Data_Transformation.md) | ETL vs ELT, transformation types, quarantine, medallion, idempotency, backfills, orchestration | 35 min |
| 4 | [Storage formats, partitioning, lake and warehouse](04_Storage_Formats_Partitioning_Lake_And_Warehouse.md) | Row vs columnar, Parquet, codecs, partitioning, small files, lake vs warehouse vs lakehouse | 30 min |
| 5 | [Data warehousing and data modeling](05_Data_Warehousing_And_Data_Modeling.md) | OLTP vs OLAP, facts and dimensions, grain, star schema, surrogate keys, SCD types | 35 min |
| 6 | [Data validation and data quality](06_Data_Validation_And_Data_Quality.md) | Quality dimensions, validation checks in SQL, reconciliation, tolerance, failure handling | 35 min |
| 7 | [Cheat sheet](07_Cheat_Sheet.md) | One-page revision of the whole group | 10 min |
| 8 | [Interview questions and answers](08_Interview_QA.md) | 35 questions, from basics to scenarios and your CV | 25 min |

## How to study this group

- On Day 2, study lessons 1 to 3. On Day 3, study lessons 4 to 6, then the cheat sheet and the Q&A.
- Run every SQL and Python example on the practice dataset, and check that you get the same numbers (12 raw rows, 9 clean rows, a clean total of 4,490.00).
- Answer each "Check yourself" question out loud before opening the answer.
- For every concept, practice one sentence that links it to your Fairway Stores pipeline.
- Say the Q&A answers out loud, and mark the hard ones for Day 7.

---
⬅️ Previous group: [DBMS and Operating Systems](../04_DBMS_and_Operating_Systems/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [Apache Spark and PySpark](../06_Apache_Spark_and_PySpark/README.md)
