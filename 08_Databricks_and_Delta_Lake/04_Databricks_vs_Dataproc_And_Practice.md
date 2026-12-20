# Databricks vs Dataproc, and Practice

> **Group:** 08 · Databricks and Delta Lake · **Lesson 4 of 4** · **Study time:** about 20 minutes
>
> **You will learn:**
> - how Databricks, Dataproc and BigQuery differ, and when to choose each one
> - how to answer "Where have you used Databricks?" honestly and well
> - how to practice Delta Lake hands-on in Databricks Free Edition, with results you can check

## 1. The big picture, in plain words

Your CV names three platforms that process big data: Dataproc, BigQuery and Databricks. They solve different problems, and many companies use two of them together. Your own pipeline does exactly that: Spark on Dataproc for heavy transformation, BigQuery for SQL validation and reports.

## 2. Databricks vs Dataproc vs BigQuery

| | Databricks | Dataproc | BigQuery |
|---|---|---|---|
| **What it is** | Spark-based data and AI platform (a lakehouse) | Managed Spark and Hadoop clusters on Google Cloud | Serverless SQL data warehouse |
| **Runs on** | AWS, Azure and Google Cloud | Google Cloud only | Google Cloud only |
| **Best at** | End-to-end pipelines on Delta tables, notebooks, governance, ML, teamwork | Running Spark jobs on short-lived clusters at low cost | Fast SQL over huge tables with no servers to manage |
| **Cost model** | DBUs (Databricks units of processing) plus cloud machine cost, or serverless DBUs | Virtual machines billed per second, plus a small Dataproc fee per vCPU | On-demand: per bytes scanned; or reserved capacity (slots) |
| **Management effort** | Low: compute, Delta and Unity Catalog are built in | Medium: you choose cluster size and image, and add the other pieces | Very low: no clusters at all |
| **Where data lives** | Delta tables in your cloud storage | Files in GCS (for example, Parquet) | BigQuery storage, or external tables over GCS |

How to choose, in one line each:

- **Dataproc:** you are on Google Cloud, you have Spark jobs, and you want low cost and full control. This is your Fairway Stores setup.
- **Databricks:** you want one platform for the whole lakehouse, with Delta, governance, notebooks and ML, possibly across clouds.
- **BigQuery:** the work is mostly SQL analytics and reporting.

> 💡 **Analogy:** Dataproc is renting a ready-made kitchen with cooks by the hour. Databricks is a full restaurant service with recipe books and a pantry system included. BigQuery is a giant library with very fast librarians, where you pay for the pages they read.

## 3. Answering "Where have you used Databricks?"

> 🎯 **Interview tip:** Never claim production Databricks work you have not done. Say where your production Spark runs, explain that Databricks runs the same Spark, and describe what you have built in Databricks yourself. A clear, honest answer that shows real understanding beats a vague claim every time.

A model answer you can adapt:

> "My production Spark work is on Google Cloud. I build PySpark pipelines on Dataproc for Fairway Stores. Databricks runs the same Apache Spark, so my PySpark code, joins, window functions and tuning carry over directly. I have also worked hands-on with Databricks: bronze, silver and gold Delta tables, MERGE for late corrections, time travel, OPTIMIZE, Auto Loader and jobs. If we moved my pipeline to Databricks, the Dataproc workflow would become a Databricks job, and the partitioned Parquet output would become a Delta table rebuilt per day with replaceWhere."

Do the tasks below, so every word of this answer is true for you.

## 4. Practice in Databricks Free Edition

### Setup

1. In Databricks Free Edition, open **Catalog** and create the catalog `retail` with the schemas `bronze`, `silver` and `gold`. (If you cannot create a catalog, use the existing one, such as `workspace`, in every query.)
2. Create the volume `retail.bronze.raw_files` and upload `sales.csv` and `stores.csv` into it.
3. Create a notebook on serverless compute and use `%sql` cells.

Query results below were checked on the same data, so yours must match. Outputs of MERGE, OPTIMIZE and DESCRIBE HISTORY are example outputs.

### Task 1. Load the bronze tables

**Task:** Load `sales.csv` into `retail.bronze.sales` with an explicit schema, and `stores.csv` into `retail.bronze.stores`. Count the sales rows and total the amount.

**Data:** `sales.csv`, `stores.csv` in the volume.

<details>
<summary>Hint</summary>

Use `read_files(...)` with `format => 'csv'`, `header => true`, and a `schema => '...'` string for sales.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR REPLACE TABLE retail.bronze.sales AS
SELECT *
FROM read_files(
    '/Volumes/retail/bronze/raw_files/sales.csv',
    format => 'csv',
    header => true,
    schema => 'sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)'
);

CREATE OR REPLACE TABLE retail.bronze.stores AS
SELECT *
FROM read_files('/Volumes/retail/bronze/raw_files/stores.csv', format => 'csv', header => true);

SELECT
    COUNT(*) AS row_count,
    SUM(amount) AS total_amount
FROM retail.bronze.sales;
```

**Output:**

| row_count | total_amount |
|---|---|
| 12 | 5150.00 |

**Why it works:** Bronze keeps every raw line, bad ones included. SUM ignores the NULL amount of sale 8, so the total is 5,150.00.

</details>

### Task 2. Build the silver table

**Task:** Create `retail.silver.sales` from bronze using the three cleaning rules: remove exact duplicates, drop rows with missing qty or amount, and keep only known stores.

**Data:** `retail.bronze.sales`, `retail.bronze.stores`.

<details>
<summary>Hint</summary>

`SELECT DISTINCT`, an inner `JOIN` with stores, and `IS NOT NULL` filters.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR REPLACE TABLE retail.silver.sales AS
SELECT DISTINCT
    s.sale_id, s.sale_date, s.store_id, s.sku_id, s.qty, s.amount
FROM retail.bronze.sales s
JOIN retail.bronze.stores st
    ON s.store_id = st.store_id
WHERE s.qty IS NOT NULL
    AND s.amount IS NOT NULL;

SELECT
    COUNT(*) AS row_count,
    SUM(amount) AS total_amount
FROM retail.silver.sales;
```

**Output:**

| row_count | total_amount |
|---|---|
| 9 | 4490.00 |

**Why it works:** DISTINCT removes the duplicate sale 7, the filter removes sale 8, and the join removes sale 11 from store 999. This creates version 0 of the silver table.

</details>

### Task 3. MERGE a correction

**Task:** Store 103 says sale 10 was 2 units (700.00), not 1. Store 101 sends a late sale: sale 12 on 2025-03-03, SKU001, 4 units, 240.00. Upsert both into silver, then count and total again.

**Data:** a temporary view of the two corrections.

<details>
<summary>Hint</summary>

`MERGE INTO ... USING ... ON t.sale_id = c.sale_id`, with `WHEN MATCHED THEN UPDATE SET *` and `WHEN NOT MATCHED THEN INSERT *`.

</details>

<details>
<summary>Solution</summary>

```sql
CREATE OR REPLACE TEMPORARY VIEW corrections AS
SELECT * FROM VALUES
    (10, DATE '2025-03-03', 103, 'SKU004', 2, 700.00),
    (12, DATE '2025-03-03', 101, 'SKU001', 4, 240.00)
AS c(sale_id, sale_date, store_id, sku_id, qty, amount);

MERGE INTO retail.silver.sales AS t
USING corrections AS c
    ON t.sale_id = c.sale_id
WHEN MATCHED THEN
    UPDATE SET *
WHEN NOT MATCHED THEN
    INSERT *;
```

**Example output (yours may look slightly different):**

| num_affected_rows | num_updated_rows | num_deleted_rows | num_inserted_rows |
|---|---|---|---|
| 2 | 1 | 0 | 1 |

Then run the count and total query from Task 2 again.

**Output:**

| row_count | total_amount |
|---|---|
| 10 | 5080.00 |

**Why it works:** Sale 10 matched and was updated (+350.00). Sale 12 was new and was inserted (+240.00). 4,490.00 + 350.00 + 240.00 = 5,080.00.

</details>

### Task 4. Time travel

**Task:** Show the row count and total of the silver table before and after the MERGE, in one query.

**Data:** `retail.silver.sales`, version 0 and the current version.

<details>
<summary>Hint</summary>

`FROM retail.silver.sales VERSION AS OF 0`, combined with the current table by `UNION ALL`. If you ran Task 2 more than once, find the right version number with DESCRIBE HISTORY (Task 6).

</details>

<details>
<summary>Solution</summary>

```sql
SELECT 'version 0' AS version, COUNT(*) AS row_count, SUM(amount) AS total_amount
FROM retail.silver.sales VERSION AS OF 0
UNION ALL
SELECT 'current', COUNT(*), SUM(amount)
FROM retail.silver.sales;
```

**Output:**

| version | row_count | total_amount |
|---|---|---|
| version 0 | 9 | 4490.00 |
| current | 10 | 5080.00 |

**Why it works:** The transaction log still lists the files of version 0, so Delta can read the table exactly as it was before the MERGE.

</details>

### Task 5. OPTIMIZE with Z-ORDER

**Task:** Compact the silver table's files and sort them by `store_id`.

**Data:** `retail.silver.sales`.

<details>
<summary>Solution</summary>

```sql
OPTIMIZE retail.silver.sales
ZORDER BY (store_id);
```

**Example output (shortened; yours may look slightly different):**

```text
path: .../silver/sales
metrics: {numFilesAdded: 1, numFilesRemoved: 2, ...}
```

**Why it works:** The MERGE wrote a new file next to the original one; OPTIMIZE combines them into one file sorted by store. On a real table with thousands of small files, this makes reads much faster.

</details>

### Task 6. Read the table history

**Task:** List every version of the silver table and the operation that created it.

**Data:** `retail.silver.sales`.

<details>
<summary>Solution</summary>

```sql
DESCRIBE HISTORY retail.silver.sales;
```

**Example output (selected columns; yours may look slightly different):**

| version | operation | operationMetrics (short) |
|---|---|---|
| 2 | OPTIMIZE | numRemovedFiles: 2, numAddedFiles: 1 |
| 1 | MERGE | numTargetRowsUpdated: 1, numTargetRowsInserted: 1 |
| 0 | CREATE OR REPLACE TABLE AS SELECT | numOutputRows: 9 |

**Why it works:** Each command you ran is one commit in `_delta_log`. You may also see extra rows from automatic maintenance that Databricks runs on managed tables; that is normal.

</details>

## Quick recap

- Databricks is a multi-cloud lakehouse platform; Dataproc is managed Spark on Google Cloud; BigQuery is a serverless SQL warehouse.
- Databricks bills DBUs plus machines; Dataproc bills machines plus a small fee; BigQuery bills bytes scanned or slots.
- Your pipeline combines Dataproc (Spark) with BigQuery (SQL), a common pairing.
- Answer "Where have you used Databricks?" honestly: production on Dataproc, same Spark on Databricks, plus your hands-on Databricks work.
- In practice: bronze 12 rows (5,150.00), silver 9 rows (4,490.00), after MERGE 10 rows (5,080.00).

## Check yourself

**1. Your team is all on Google Cloud, runs nightly Spark jobs, and wants the lowest cost with full control. Which platform fits best, and why?**

<details>
<summary>Show answer</summary>

Dataproc. It runs Spark on short-lived clusters billed per second, with full control over cluster settings, as in your Fairway Stores pipeline.

</details>

**2. Why does BigQuery not appear as a place to run your PySpark cleaning job?**

<details>
<summary>Show answer</summary>

BigQuery is a SQL warehouse, not a Spark engine. It is best for SQL validation and reporting; Spark transformations run on Dataproc or Databricks.

</details>

**3. In Task 3, why does the total rise by 590.00 and not by 940.00?**

<details>
<summary>Show answer</summary>

Sale 10 already existed with 350.00, so the update adds only the difference (700.00 − 350.00 = 350.00). Sale 12 is new and adds 240.00. 350.00 + 240.00 = 590.00.

</details>

**4. You run the MERGE from Task 3 a second time. What changes?**

<details>
<summary>Show answer</summary>

Nothing in the data: sale 10 gets the same values again, and sale 12 now matches, so it is updated, not inserted twice. The table still has 10 rows and 5,080.00. That is what idempotent means.

</details>

---
⬅️ Previous: [Pipelines on Databricks](03_Pipelines_On_Databricks.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](05_Cheat_Sheet.md)
