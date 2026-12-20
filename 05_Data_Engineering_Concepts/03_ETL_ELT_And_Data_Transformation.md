# ETL, ELT and Data Transformation

> **Group:** 05 · Data Engineering Concepts · **Lesson 3 of 6** · **Study time:** about 35 minutes
>
> **You will learn:**
> - the difference between ETL and ELT, and when to use each
> - the main types of data transformation, including quarantine for bad rows
> - the medallion architecture: bronze, silver and gold
> - how to make pipelines safe to re-run, how to backfill, and how orchestration ties the steps together

## 1. The big picture, in plain words

Raw data is almost never ready to use. It has duplicates, missing values, wrong types and codes that only a computer understands. **Data transformation** is the work of turning raw data into clean, useful data. It is the heart of every pipeline.

**ETL** stands for **Extract, Transform, Load**. You **extract** data from a source, **transform** it (clean, join, aggregate), and **load** the result into a target system where people can use it. A **target system** is the place where the finished data lives, such as a data warehouse or a curated storage bucket.

> 💡 **Analogy:** A pipeline is a factory line. Raw material comes in at one end, gets cleaned and shaped at each station, and leaves at the other end as a packed product. Transformation is everything that happens at the stations.

## 2. ETL vs ELT

There is a second pattern called **ELT**: **Extract, Load, Transform**. The same three steps happen, but in a different order.

- **ETL:** transform the data *before* loading it. A separate processing engine, such as Spark, does the work.
- **ELT:** load the raw data into the warehouse *first*, then transform it *inside* the warehouse with SQL.

A **data warehouse** is a database built for analysis of large amounts of data, such as BigQuery. The diagram shows both patterns side by side.

```mermaid
flowchart LR
    subgraph ETL["ETL"]
        A1["Source"] -->|"extract"| B1["Spark engine<br/>transforms"]
        B1 -->|"load clean data"| C1[("Target")]
    end
    subgraph ELT["ELT"]
        A2["Source"] -->|"extract and load"| C2[("Warehouse<br/>raw tables")]
        C2 -->|"transform with SQL"| D2[("Warehouse<br/>clean tables")]
    end
```

| | ETL | ELT |
|---|---|---|
| Where transformation happens | In a separate engine (Spark, Python) | Inside the warehouse (SQL) |
| What the target receives | Only clean, shaped data | Raw data first, cleaned later |
| Good for | Heavy cleaning, complex logic, very large files, non-SQL work | Teams strong in SQL, powerful warehouses like BigQuery |
| Raw data kept in the target | Usually not | Yes, so you can re-transform later |
| Typical tools | PySpark on Dataproc or Databricks | BigQuery SQL, dbt |

Your Fairway Stores pipeline is **ETL**. PySpark on Dataproc cleans and shapes the data first, and writes curated files that BigQuery then reads. Many companies mix both: Spark for heavy cleaning, then SQL in the warehouse for reporting tables.

> 🎯 **Interview tip:** Do not say one is always better. Say: "ETL transforms before loading, in an engine like Spark. ELT loads raw data into a warehouse like BigQuery and transforms it there with SQL. I choose based on data size, how complex the logic is, and where the team's skills are."

## 3. Types of transformation

Most transformations fall into eight types. Learn the names; interviewers use them.

| Type | What it does | Retail example |
|---|---|---|
| **Cleansing** | Fixes format problems: trims spaces, casts types, fixes date formats | `" SKU001 "` becomes `"SKU001"`; text `"600.00"` becomes a number |
| **Standardization** | Makes the same thing look the same everywhere | `"pune"`, `"PUNE"` and `"Pune "` all become `"Pune"` |
| **Deduplication** | Removes repeated rows | Sale 7 arrived twice; keep one copy |
| **Validation and quarantine** | Checks rules and moves failing rows aside, with a reason | Sale 8 has no quantity, so it goes to quarantine |
| **Enrichment** | Adds information by joining **master data** (reference tables such as stores and products) | Add the store's region and the product's category |
| **Derived columns** | Computes new columns from existing ones | Unit price = amount ÷ qty |
| **Aggregation** | Summarizes many rows into fewer | Total sales per store, SKU and day |
| **Business rules** | Applies the client's own logic | Keep the latest record per `sale_id`; keep 2 decimals |

A **quarantine** (also called a **bad-records path**) is a separate place where rows that fail a rule are stored, together with the reason. Rows are never silently deleted. Someone can inspect them, fix the source, and reload them. In your project, the quarantine path looks like `gs://retail-curated-data/quarantine/sales/dt=2025-03-01/`.

> ⚠️ **Common mistake:** Dropping bad rows with a filter and moving on. The totals look smaller, nobody knows why, and nobody can fix the source. Always count the rejected rows and keep them with a reason.

## 4. A worked walk-through on the practice data

Let's push `sales.csv` from the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)) through four steps:

1. **Deduplicate:** 12 raw rows. Sale 7 appears twice, so 11 rows remain.
2. **Validate:** sale 8 has no qty and no amount, and sale 11 comes from store 999, which is not in `stores.csv`. Both go to quarantine. 9 clean rows remain.
3. **Enrich:** join with `products.csv` to add each SKU's category.
4. **Aggregate:** total the amount per category.

Here are steps 1 and 2 in SQL (standard SQL). A temporary table holds every row with a `reject_reason`, which stays empty for good rows.

```sql
-- Steps 1 and 2: remove exact duplicates, then tag every bad row with a reason
CREATE TEMPORARY TABLE checked_sales AS
SELECT
    d.*,
    CASE
        WHEN d.qty IS NULL OR d.amount IS NULL THEN 'missing qty or amount'
        WHEN st.store_id IS NULL THEN 'unknown store'
    END AS reject_reason
FROM (SELECT DISTINCT * FROM sales) AS d
LEFT JOIN stores AS st
    ON d.store_id = st.store_id;

-- Quarantine: the bad rows, kept with their reason
SELECT sale_id, store_id, reject_reason
FROM checked_sales
WHERE reject_reason IS NOT NULL
ORDER BY sale_id;

-- Clean rows and their total
SELECT COUNT(*) AS clean_rows, SUM(amount) AS clean_total
FROM checked_sales
WHERE reject_reason IS NULL;
```

**Output:**

| sale_id | store_id | reject_reason |
|---|---|---|
| 8 | 101 | missing qty or amount |
| 11 | 999 | unknown store |

| clean_rows | clean_total |
|---|---|
| 9 | 4490.00 |

The `LEFT JOIN` keeps every sales row. When a store is unknown, the store columns come back empty, and that is how the `CASE` spots sale 11. Now steps 3 and 4:

```sql
-- Steps 3 and 4: enrich with product category, then aggregate
SELECT p.category, SUM(c.amount) AS total_amount
FROM checked_sales AS c
JOIN products AS p
    ON c.sku_id = p.sku_id
WHERE c.reject_reason IS NULL
GROUP BY p.category
ORDER BY total_amount DESC;
```

**Output:**

| category | total_amount |
|---|---|
| Dairy | 2700.00 |
| Grocery | 1050.00 |
| Produce | 540.00 |
| Bakery | 200.00 |

The four categories add up to 4,490.00, the clean total. Every row is accounted for: 12 raw = 9 clean + 2 quarantined + 1 duplicate removed. Joins and `GROUP BY` are taught in [Joins](../03_SQL_and_MySQL/03_Joins.md) and [Aggregations and GROUP BY](../03_SQL_and_MySQL/02_Aggregations_And_Group_By.md). The same steps in PySpark are in [DataFrame transformations](../06_Apache_Spark_and_PySpark/04_DataFrame_Transformations.md).

## 5. The medallion architecture: bronze, silver, gold

As data moves through a pipeline, it is common to store it in three layers of rising quality. This design is called the **medallion architecture**.

| Layer | What it holds | Example |
|---|---|---|
| **Bronze** | Raw data, exactly as received. Never edited. | The daily sales CSV files |
| **Silver** | Cleaned, typed, deduplicated and validated rows | The 9 clean sales rows, with bad rows in quarantine |
| **Gold** | Business-ready tables: joined and aggregated | Daily sales per store and SKU; totals per category |

> 💡 **Analogy:** Vegetables from the market are bronze. Washed and cut vegetables are silver. The cooked dish is gold, ready to serve.

The diagram shows how data flows through the layers.

```mermaid
flowchart LR
    A["Store systems<br/>daily files"] --> B["Bronze<br/>raw, as received"]
    B -->|"clean and dedupe"| C["Silver<br/>clean, validated rows"]
    C -->|"join and aggregate"| D["Gold<br/>business tables"]
    D --> E["Reports and<br/>replenishment"]
    C -->|"bad rows"| Q["Quarantine<br/>with a reason"]
```

Why three layers? If a business rule changes, you rebuild silver and gold from bronze without asking the source to send anything again. Each layer is also easy to test on its own. The names are popular on Databricks (see [Pipelines on Databricks](../08_Databricks_and_Delta_Lake/03_Pipelines_On_Databricks.md)), but the idea works anywhere. In your project, the GCS raw bucket plays the bronze role, the cleaned and deduplicated rows play the silver role, and the curated daily store-SKU output in `gs://retail-curated-data/` plays the gold role.

## 6. Idempotency, re-runs and backfills

A pipeline is **idempotent** if running it twice for the same input gives the same result as running it once. Pipelines are re-run often: after a failure, after a late file, or after a bug fix. So idempotency is not optional.

The two common ways to write output behave very differently:

- **Append** adds new rows to what is already there. A second run for 2025-03-01 doubles that day's sales. Not idempotent.
- **Overwrite the date's partition** replaces only the data for 2025-03-01. A **partition** here is the folder (or table slice) that holds one date's data. A second run gives the same result. Idempotent.

Other tools that help: removing duplicates by a business key (such as keeping the latest record per `sale_id`), and **upserts** (update the row if it exists, insert it if it does not), for example with `MERGE` in [Delta Lake](../08_Databricks_and_Delta_Lake/02_Delta_Lake.md). In Spark, replacing one date folder is done with dynamic partition overwrite, shown in [Reading, writing and schemas](../06_Apache_Spark_and_PySpark/03_Reading_Writing_And_Schemas.md).

A **re-run** processes one date again. A **backfill** processes many past dates, for example after you fix a bug or add a new column. The safe way is one independent run per date, each controlled by a **run date parameter** (an input such as `--run-date=2025-03-01` that tells the job which day to process).

```python
from datetime import date, timedelta

start, end = date(2025, 3, 1), date(2025, 3, 3)
run_date = start
while run_date <= end:
    # One independent, idempotent run per business date
    print(f"run daily_sales_job --run-date={run_date.isoformat()}")
    run_date += timedelta(days=1)
```

**Output:**

```text
run daily_sales_job --run-date=2025-03-01
run daily_sales_job --run-date=2025-03-02
run daily_sales_job --run-date=2025-03-03
```

> 📌 **Remember:** Idempotent = safe to run again. Process one date per run, overwrite only that date's output, and a re-run or backfill can never create duplicates.

## 7. Error handling, logging, monitoring and alerting

A pipeline runs at 2 AM when nobody is watching. It must tell you clearly when something goes wrong.

- **Error handling:** decide which problems stop the run and which only warn. A missing input file or a broken schema should **fail fast**: stop at once with a clear message. A few bad rows can go to quarantine while the run continues.
- **Logging:** write what happened at each step, with counts: raw rows, duplicates removed, rows quarantined, clean rows written. When a number looks wrong next week, the logs tell you where it changed. See [Files, errors, logging and modules](../02_Python_for_Data_Engineering/03_Files_Errors_Logging_And_Modules.md).
- **Monitoring:** watch the pipeline over time: did it run, how long did it take, how many rows did it write? A sudden drop in row count is often the first sign of a problem.
- **Alerting:** send a message (email or chat) to the team when a run fails, when a validation check fails, or when data is not ready by the agreed time.

On Google Cloud, these jobs are done by Cloud Logging and Cloud Monitoring (see [End-to-end pipeline on GCP](../07_Google_Cloud_GCS_Dataproc_BigQuery/06_End_To_End_Pipeline_On_GCP.md)).

## 8. Orchestration: running the steps in the right order

A real pipeline has several steps that depend on each other. **Orchestration** is the automatic running of these steps: in the right order, at the right time, with retries and alerts. An **orchestrator** is the tool that does it. It handles three things:

- **Scheduling:** start the pipeline at a fixed time, for example every day at 2 AM.
- **Dependencies:** start a step only after the steps before it succeed.
- **Retries:** if a step fails for a temporary reason (a network blip), try again a few times before alerting.

The diagram shows the dependencies of a typical daily run.

```mermaid
flowchart LR
    A["Check that files<br/>arrived"] --> B["Run the<br/>Spark job"]
    B --> C["Run validation<br/>SQL"]
    C -->|"all checks pass"| D["Mark data ready<br/>for consumers"]
    C -->|"a check fails"| E["Alert the team<br/>and stop"]
```

In your project, Cloud Scheduler starts a Dataproc workflow template every day at about 2 AM (see [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md)). Cloud Composer (managed Apache Airflow) and Databricks Workflows are other common orchestrators.

## 9. Where this shows up on your CV

> 🧾 **On your CV:** Your skills list "ETL Pipeline Building" and "Data Transformation", and your first job bullet says the pipeline runs "cleansing, deduplication, and business-rule transformations".

Each phrase maps to this lesson:

- **"cleansing"**: trimming strings, casting types, standardizing dates and handling nulls, with failing rows (null qty or amount, unknown store, negative quantity) sent to quarantine.
- **"deduplication"**: dropping exact duplicates and keeping the latest record per `sale_id` when a store resends a file.
- **"business-rule transformations"**: joining store and product master data, deriving columns such as region and category, applying client rules, and aggregating to the daily store-SKU level.
- **"automated"** and **"daily"**: orchestration by Cloud Scheduler and a Dataproc workflow template, with re-runs made safe by overwriting only the run date's output.

The full project story is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- ETL transforms data in a separate engine before loading; ELT loads raw data into the warehouse and transforms it there with SQL.
- The main transformation types are cleansing, standardization, deduplication, validation with quarantine, enrichment, derived columns, aggregation and business rules.
- Bad rows go to a quarantine with a reason; they are never silently dropped.
- On the practice data, 12 raw rows become 9 clean rows with a total of 4,490.00.
- The medallion architecture stores data as bronze (raw), silver (clean) and gold (business-ready).
- Idempotent pipelines overwrite only the run date's output, so re-runs and backfills are safe.
- Orchestration runs the steps on a schedule, in dependency order, with retries and alerts.

## Check yourself

**1. In one sentence each, what are ETL and ELT? Which one is your Fairway Stores pipeline?**

<details>
<summary>Show answer</summary>

ETL transforms data in a separate engine such as Spark, then loads the clean result. ELT loads raw data into a warehouse first and transforms it there with SQL. The Fairway Stores pipeline is ETL: PySpark on Dataproc transforms the data before it is served through BigQuery.

</details>

**2. What is a quarantine, and why is it better than simply filtering bad rows out?**

<details>
<summary>Show answer</summary>

A quarantine is a separate place where rows that fail a rule are stored with the reason. Unlike a plain filter, it keeps the evidence: you can count the rejects, explain the totals, fix the source and reload the rows.

</details>

**3. Name the three medallion layers and what each holds.**

<details>
<summary>Show answer</summary>

Bronze holds raw data exactly as received. Silver holds cleaned, typed, deduplicated and validated rows. Gold holds business-ready, joined and aggregated tables for reports and planning.

</details>

**4. Your job writes with append mode. It failed halfway on 2025-03-01, and you re-ran it. What can go wrong, and how do you fix the design?**

<details>
<summary>Show answer</summary>

The rows written before the failure stay, and the re-run writes them again, so that day has duplicates and inflated totals. Fix it by overwriting only the 2025-03-01 partition on each run (dynamic partition overwrite), so a re-run replaces the day instead of adding to it.

</details>

**5. In the walk-through, 12 raw rows became 9 clean rows. Account for the other 3.**

<details>
<summary>Show answer</summary>

One was an exact duplicate (sale 7 sent twice) and was removed. Two went to quarantine: sale 8 had no qty or amount, and sale 11 came from the unknown store 999. So 12 = 9 clean + 2 quarantined + 1 duplicate.

</details>

---
⬅️ Previous: [Data ingestion](02_Data_Ingestion.md) · 🏠 [Group home](README.md) · ➡️ Next: [Storage formats, partitioning, lake and warehouse](04_Storage_Formats_Partitioning_Lake_And_Warehouse.md)
