# 07 · Google Cloud (GCS, Dataproc, BigQuery)

> **Study time for this group:** about 5 hours · **Day:** 4 of the 7-day plan · **Files:** 9

## Why this matters for your interview

Your CV says you build pipelines "on Google Cloud (Dataproc, GCS, BigQuery)", so interviewers will test all three: how GCS stores your raw and curated data, how Dataproc runs and schedules your PySpark job, and how BigQuery validates and serves the output. They will also check the cloud basics behind them, such as regions, IAM and service accounts, and they love cost questions. This group teaches each service, then puts them together into the daily pipeline you built.

## What your CV says

> - "Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL on Google Cloud (Dataproc, GCS, BigQuery)"
> - "Google Cloud (GCP), Dataproc, Cloud Storage (GCS), BigQuery"
> - "reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets, processes it on Google Cloud Dataproc … and writes curated, partitioned outputs back to GCS"
> - "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery"
> - "built and validated the change through Spark pipelines on Google Cloud"
> - "converts natural-language questions into SQL queries on Google BigQuery"

## Concept map

The diagram shows how the lessons build up to the end-to-end pipeline.

```mermaid
flowchart LR
    A["Cloud and GCP basics<br/>IAM, service accounts"] --> B["Cloud Storage<br/>buckets and layout"]
    B --> C["Dataproc<br/>clusters, jobs, templates"]
    C --> D["BigQuery<br/>partitions, clustering, SQL"]
    D --> E["Validation in BigQuery<br/>external tables, ASSERT"]
    E --> F["End-to-end pipeline<br/>one daily run"]
    F --> G["Hands-on practice<br/>and interview Q and A"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Cloud and GCP basics](01_Cloud_And_GCP_Basics.md) | IaaS, PaaS, serverless, regions, the resource hierarchy, IAM, service accounts, the GCP data services | 30 min |
| 2 | [Cloud Storage (GCS)](02_Cloud_Storage_GCS.md) | Buckets and prefixes, storage classes, lifecycle rules, access, `gcloud storage` commands, the bucket layout | 35 min |
| 3 | [Dataproc](03_Dataproc.md) | Cluster nodes, image versions, ephemeral clusters, Serverless, job submission, workflow templates, scheduling | 45 min |
| 4 | [BigQuery fundamentals](04_BigQuery_Fundamentals.md) | Architecture, table types, pricing, partitioning, clustering, best practices, GoogleSQL | 50 min |
| 5 | [BigQuery SQL, validation and connectors](05_BigQuery_SQL_Validation_And_Connectors.md) | External tables, validation scripts with `ASSERT`, `INFORMATION_SCHEMA`, parameters, the Spark-BigQuery connector | 40 min |
| 6 | [End-to-end pipeline on GCP](06_End_To_End_Pipeline_On_GCP.md) | One daily run step by step, IAM per pipeline, deployment, monitoring, cost and reliability | 25 min |
| 7 | [Hands-on practice](07_Hands_On_Practice.md) | Build the bucket layout, load the data into the BigQuery sandbox, 10 SQL exercises, Dataproc commands | 35 min |
| 8 | [Cheat sheet](08_Cheat_Sheet.md) | One-page revision of the whole group | 10 min |
| 9 | [Interview questions and answers](09_Interview_QA.md) | 45 questions, from basics to scenarios and your CV | 30 min |

## How to study this group

- Study this whole group on Day 4, after finishing the Spark group, then read your Fairway Stores project file.
- Open the free BigQuery sandbox and do the hands-on SQL exercises yourself; check that you get the same numbers.
- Read each `gcloud` and `bq` command slowly, and say what every flag does.
- Practice drawing the end-to-end pipeline from memory: raw bucket, Dataproc job, curated bucket, BigQuery validation, reports.
- Say the Q&A answers out loud, especially "Questions about your CV", and mark the hard ones for Day 7.

---
⬅️ Previous group: [Apache Spark and PySpark](../06_Apache_Spark_and_PySpark/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [Databricks and Delta Lake](../08_Databricks_and_Delta_Lake/README.md)
