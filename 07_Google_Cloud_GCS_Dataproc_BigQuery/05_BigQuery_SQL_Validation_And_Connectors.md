# BigQuery SQL, Validation and Connectors

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Lesson 5 of 6** · **Study time:** about 40 minutes
>
> **You will learn:**
> - how to query curated Parquet files in GCS through hive-partitioned external tables
> - how to write validation checks in BigQuery SQL, and stop a bad day with scripting and `ASSERT`
> - how to store check results, schedule queries, use query parameters, and read `INFORMATION_SCHEMA`
> - how Spark on Dataproc reads and writes BigQuery with the Spark-BigQuery connector
> - when to use external tables and when to use native tables

## 1. The big picture, in plain words

After your PySpark job writes the curated Parquet files to GCS, nobody should use them until they have been checked. BigQuery is where that check happens. It can read the files where they are, run your validation SQL, record the results, and fail loudly when something is wrong.

The checks themselves (row counts, duplicates, nulls, reconciliation and so on) were explained in [Data validation and data quality](../05_Data_Engineering_Concepts/06_Data_Validation_And_Data_Quality.md). This lesson shows the BigQuery tools that turn those checks into an automatic gate.

> 💡 **Analogy:** Think of the quality inspector at the end of the factory line again. External tables let her inspect the boxes right where they are stacked, the validation script is her checklist, and `ASSERT` is her red stamp: "do not ship".

## 2. External tables over curated Parquet

An **external table** is a BigQuery table definition whose data stays in GCS. Queries read the files directly; nothing is copied into BigQuery storage. Because your curated output uses Hive-style folders (`sale_date=2025-03-01/`), BigQuery can turn the folder name into a column and skip folders, exactly like partition pruning (BigQuery):

```sql
CREATE OR REPLACE EXTERNAL TABLE `retail-project.curated.daily_store_sku_sales`
WITH PARTITION COLUMNS (sale_date DATE)
OPTIONS (
    format = 'PARQUET',
    uris = ['gs://retail-curated-data/daily_store_sku_sales/*'],
    hive_partition_uri_prefix = 'gs://retail-curated-data/daily_store_sku_sales',
    require_hive_partition_filter = TRUE
);
```

- `WITH PARTITION COLUMNS (sale_date DATE)` declares the folder key and its type.
- `uris` lists the files; `hive_partition_uri_prefix` is the part of the path just before `sale_date=`.
- `require_hive_partition_filter = TRUE` rejects queries that do not filter on `sale_date`, so nobody scans every day by accident.
- The other columns come from the schema stored inside the Parquet files.

The raw CSV files can be exposed the same way, with the columns written out because CSV has no embedded schema (BigQuery):

```sql
CREATE OR REPLACE EXTERNAL TABLE `retail-project.raw.sales_external` (
    sale_id INT64, sale_date DATE, store_id INT64, sku_id STRING, qty INT64, amount NUMERIC
)
WITH PARTITION COLUMNS (dt DATE)
OPTIONS (
    format = 'CSV',
    skip_leading_rows = 1,
    uris = ['gs://retail-raw-data/sales/*'],
    hive_partition_uri_prefix = 'gs://retail-raw-data/sales'
);
```

A first sanity check counts rows per day. On the practice data, the curated table holds one row per store, SKU and day (BigQuery):

```sql
SELECT sale_date, COUNT(*) AS curated_rows, SUM(line_count) AS sale_lines, SUM(total_amount) AS total_amount
FROM `retail-project.curated.daily_store_sku_sales`
WHERE sale_date BETWEEN '2025-03-01' AND '2025-03-03'
GROUP BY sale_date
ORDER BY sale_date;
```

**Output:**

| sale_date | curated_rows | sale_lines | total_amount |
|---|---|---|---|
| 2025-03-01 | 4 | 4 | 1980.00 |
| 2025-03-02 | 3 | 3 | 1620.00 |
| 2025-03-03 | 2 | 2 | 890.00 |

(The results in this lesson were checked by running the same logic on the practice dataset; BigQuery may show `NUMERIC` values without trailing zeros.) `line_count` is written by the Spark job: the number of sale lines behind each output row. Its sum is the curated side of the row-count reconciliation: raw rows = sale lines in the output + quarantined rows + duplicates removed.

## 3. BigQuery scripting: `DECLARE`, `SET`, `IF` and `ASSERT`

A **script** (also called a multi-statement query) runs several SQL statements in order, with variables and control flow:

- **`DECLARE`** creates a variable, such as the business date to check. All `DECLARE` statements must come first.
- **`SET`** gives a variable a value, often from a query.
- **`IF ... THEN ... END IF`** runs statements only when a condition is true.
- **`RAISE USING MESSAGE = '...'`** stops the script with your own error.
- **`ASSERT condition AS 'message'`** stops the script with that message if the condition is false (or NULL). If the condition is true, nothing happens.

Here is the start of a validation script for one business date. It checks that the date partition exists, then reconciles the total amount of the valid raw rows with the curated total, within a tolerance of 0.01 (BigQuery):

```sql
DECLARE run_date DATE DEFAULT DATE '2025-03-03';
DECLARE raw_total NUMERIC;
DECLARE curated_total NUMERIC;

ASSERT (
    SELECT COUNT(*) FROM `retail-project.curated.daily_store_sku_sales` WHERE sale_date = run_date
) > 0 AS 'No curated rows for the run date';

SET raw_total = (
    SELECT SUM(s.amount)
    FROM (SELECT DISTINCT * FROM `retail-project.raw.sales_external` WHERE dt = run_date) AS s
    JOIN `retail-project.curated.stores` AS st ON s.store_id = st.store_id
    WHERE s.qty IS NOT NULL AND s.amount IS NOT NULL
);
SET curated_total = (
    SELECT SUM(total_amount) FROM `retail-project.curated.daily_store_sku_sales` WHERE sale_date = run_date
);

IF ABS(raw_total - curated_total) > 0.01 THEN
    RAISE USING MESSAGE = FORMAT('Total mismatch: raw %t vs curated %t', raw_total, curated_total);
END IF;
```

On the practice data, both totals for 2025-03-03 are 890.00 (sale 9 for 540.00 plus sale 10 for 350.00; sale 8 has no amount and sale 11 is from the unknown store 999), so the script continues. `curated.stores` is the store master table; `FORMAT('%t', ...)` turns any value into text.

> 📌 **Remember:** `ASSERT` = "stop here if this is not true". Put it after each blocking check, so a bad day fails the script, and the pipeline step that ran the script fails with it.

## 4. Row-level checks and a results table

Next, the script computes the row-level checks into a **temporary table** (it lives only while the script runs), records them in a permanent results table, and asserts that every check passed. Each check has an **expected value** and an **actual value**. The results table, `validation.check_results`, is created once with the columns `run_date`, `job_name`, `check_name`, `expected_value`, `actual_value`, `passed` and `checked_at` (BigQuery, continuing the same script):

```sql
CREATE TEMP TABLE check_results AS
WITH day AS (
    SELECT * FROM `retail-project.curated.daily_store_sku_sales` WHERE sale_date = run_date
),
checks AS (
    SELECT 'no_duplicate_business_keys' AS check_name, 0 AS expected_value,
           (SELECT COUNT(*) FROM (SELECT store_id, sku_id FROM day
                                  GROUP BY store_id, sku_id HAVING COUNT(*) > 1)) AS actual_value
    UNION ALL
    SELECT 'no_null_keys', 0, (SELECT COUNTIF(store_id IS NULL OR sku_id IS NULL) FROM day)
    UNION ALL
    SELECT 'qty_positive', 0, (SELECT COUNTIF(total_qty <= 0) FROM day)
    UNION ALL
    SELECT 'amount_matches_price', 0,
           (SELECT COUNTIF(ABS(d.total_amount - d.total_qty * p.unit_price) > 0.01)
            FROM day AS d JOIN `retail-project.curated.products` AS p ON d.sku_id = p.sku_id)
    UNION ALL
    SELECT 'all_stores_present', (SELECT COUNT(*) FROM `retail-project.curated.stores`),
           (SELECT COUNT(DISTINCT store_id) FROM day)
)
SELECT check_name, expected_value, actual_value, expected_value = actual_value AS passed
FROM checks;

INSERT INTO `retail-project.validation.check_results`
    (run_date, job_name, check_name, expected_value, actual_value, passed, checked_at)
SELECT run_date, 'daily-sales-job', check_name, expected_value, actual_value, passed, CURRENT_TIMESTAMP()
FROM check_results;

ASSERT (SELECT COUNTIF(NOT passed) FROM check_results) = 0
    AS 'daily-sales-job validation failed: see validation.check_results';
```

`COUNTIF(condition)` counts the rows where the condition is true; it is BigQuery's short form of `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`. `curated.products` and `curated.stores` are the product and store master tables. The rows recorded for 2025-03-03 are:

| check_name | expected_value | actual_value | passed |
|---|---|---|---|
| no_duplicate_business_keys | 0 | 0 | true |
| no_null_keys | 0 | 0 | true |
| qty_positive | 0 | 0 | true |
| amount_matches_price | 0 | 0 | true |
| all_stores_present | 3 | 2 | false |

So the final `ASSERT` stops the script:

**Example output (yours may look slightly different):**

```text
Error: daily-sales-job validation failed: see validation.check_results
```

To see which store is missing, compare the master list with that day's output (BigQuery):

```sql
SELECT st.store_id
FROM `retail-project.curated.stores` AS st
WHERE NOT EXISTS (
    SELECT 1
    FROM `retail-project.curated.daily_store_sku_sales` AS d
    WHERE d.sale_date = '2025-03-03' AND d.store_id = st.store_id
);
```

**Output:**

| store_id |
|---|
| 101 |

Store 101 has no curated rows for 2025-03-03, because its only sale that day (sale 8) had no quantity and went to quarantine. This is exactly the kind of mismatch the gate exists for: the data is held back, the team looks at the quarantine and the source, and the day is released once the business agrees. The results table keeps the history of every check, which makes trends easy to spot. Your project's full script, with nine checks including the row-count reconciliation, is in [Project: BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md).

> ⚠️ **Common mistake:** Writing the missing-store query with `NOT IN (SELECT store_id FROM ...)`. If the subquery returns any NULL `store_id`, `NOT IN` returns no rows, and a missing store goes unnoticed. `NOT EXISTS` does not have this trap.

## 5. Scheduled queries, query parameters and `INFORMATION_SCHEMA`

### Scheduled queries

A **scheduled query** runs SQL on a timetable (for example, every day at 3 AM), using the BigQuery Data Transfer Service. It can write its result to a table, and it gets the built-in parameters `@run_date` and `@run_time`. It suits simple, time-based SQL. A validation that must run **right after** a Spark job is better started by the pipeline itself, so it never runs on half-written data.

### Query parameters

A **query parameter** is a placeholder, such as `@run_date`, whose value you pass separately from the SQL text. The SQL stays the same every day, and values can never inject extra SQL (syntax only):

```bash
bq query --use_legacy_sql=false \
    --parameter=run_date:DATE:2025-03-03 \
    'SELECT store_id, SUM(total_amount) AS total_amount
     FROM `retail-project.curated.daily_store_sku_sales`
     WHERE sale_date = @run_date
     GROUP BY store_id'
```

The Python client passes parameters the same way, and a failed `ASSERT` raises an exception in Python, so a pipeline step that runs the validation script fails automatically. See [Python with BigQuery and GCS](../02_Python_for_Data_Engineering/06_Python_With_BigQuery_And_GCS.md).

### `INFORMATION_SCHEMA`

**`INFORMATION_SCHEMA`** is a set of read-only views that describe your BigQuery objects and jobs:

| View | Answers |
|---|---|
| `` `retail-project`.curated.INFORMATION_SCHEMA.TABLES `` | Which tables exist, and of what type (`BASE TABLE`, `EXTERNAL`, `VIEW`) |
| `` `retail-project`.curated.INFORMATION_SCHEMA.PARTITIONS `` | Rows and bytes per partition of a native table |
| `` `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT `` | Every query job: who ran it, bytes processed and billed |

The partitions of the native reporting table from [BigQuery fundamentals](04_BigQuery_Fundamentals.md) (BigQuery):

```sql
SELECT partition_id, total_rows
FROM `retail-project`.curated.INFORMATION_SCHEMA.PARTITIONS
WHERE table_name = 'daily_sales_report'
ORDER BY partition_id;
```

**Output:**

| partition_id | total_rows |
|---|---|
| 20250301 | 4 |
| 20250302 | 3 |
| 20250303 | 2 |

A day partition's ID is the date as `YYYYMMDD`. A missing ID means a missing day. To find the most expensive queries of the last day, query the jobs view; replace `region-us` with your datasets' location, for example `region-us-central1` (BigQuery):

```sql
SELECT user_email, job_id, total_bytes_billed
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
  AND job_type = 'QUERY'
ORDER BY total_bytes_billed DESC
LIMIT 10;
```

## 6. The Spark-BigQuery connector on Dataproc

Sometimes Spark itself needs BigQuery: to read a BigQuery table into a DataFrame, or to write a DataFrame into a native table. The **Spark-BigQuery connector** does this, and it is preinstalled on Dataproc image 2.1 and later (syntax only):

```python
# Read a BigQuery table; filters and column selection are pushed down to BigQuery
report_df = (
    spark.read.format("bigquery")
    .option("table", "retail-project.curated.daily_sales_report")
    .load()
    .filter("sale_date = '2025-03-03'")
    .select("store_id", "total_amount")
)

# Write a DataFrame to a BigQuery table, staging files in the temp bucket
(
    daily_sales_df.write.format("bigquery")
    .option("table", "retail-project.curated.daily_sales_report")
    .option("temporaryGcsBucket", "retail-temp")
    .mode("append")
    .save()
)
```

- **Reading** uses the BigQuery Storage Read API, which streams only the needed columns and rows to the executors in parallel.
- **Writing** by default is **indirect**: Spark first writes temporary files to the bucket named in `temporaryGcsBucket` (a bucket name, without `gs://`), then BigQuery loads them in one load job. The option `.option("writeMethod", "direct")` writes through the BigQuery Storage Write API instead, with no temporary files.

In your pipeline, Spark writes Parquet to GCS and BigQuery reads it through external tables, so the connector is not on the main path. It is still a common interview question.

## 7. External tables vs native tables

| | External table | Native table |
|---|---|---|
| Where the data lives | In GCS (or another source) | Inside BigQuery storage |
| Storage cost in BigQuery | None (you pay GCS) | BigQuery storage price |
| Freshness | Always sees the latest files | Only what was loaded |
| Query speed | Slower: reads files on every query | Fastest: optimized columnar storage |
| Features | Hive-partition pruning; no DML, no result cache | Partitioning, clustering, DML, caching, `PARTITIONS` view |
| Best for | Checking lake data right after a job; rarely queried data | Reporting tables queried many times a day |

A common pattern, and the one in your project: validate the curated files through external tables, and serve heavy, repeated reporting from partitioned and clustered native tables.

> 🎯 **Interview tip:** If asked "Why external tables for validation?", answer: "The Spark job writes Parquet to GCS. An external table lets BigQuery check those exact files right after the job, without loading or copying anything, so the check sees what downstream teams will see."

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery to verify that each pipeline's output was in line with business requirements, catching mismatches before the data was used downstream."

You wrote one SQL script per PySpark job, such as `validate_daily_sales.sql`, run in BigQuery on the curated output exposed as external tables over the GCS Parquet. It checks row-count reconciliation (raw = curated input + quarantined + duplicates removed), duplicate business keys, nulls in key columns, business rules (qty > 0; amount = qty × unit price within 0.01), the total amount between raw-valid and curated data, that every expected store has data, and that the date partition exists. A failed check stops the data from being used downstream until the team checks it. Once, validation showed one store's sales doubled for a day because its system had resent the file, which led to the rule "keep the latest record per `sale_id`". The full script and story are in [Project: BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md).

## Quick recap

- External tables let BigQuery query files in GCS in place; `WITH PARTITION COLUMNS` turns `sale_date=` folders into a prunable column.
- `require_hive_partition_filter = TRUE` forces every query to filter on the partition column.
- Scripts use `DECLARE` (first), `SET`, `IF`, `RAISE` and `ASSERT`; a false `ASSERT` stops the script with your message.
- Compute checks into a temp table, insert them into a results table, then `ASSERT` that all passed.
- Scheduled queries run SQL on a timetable; query parameters like `@run_date` keep SQL fixed and safe.
- `INFORMATION_SCHEMA` shows tables, partitions (`YYYYMMDD` IDs with row counts) and jobs (bytes billed).
- The Spark-BigQuery connector reads with the Storage Read API and writes indirectly through `temporaryGcsBucket`, or directly.

## Check yourself

**1. What do `hive_partition_uri_prefix` and `WITH PARTITION COLUMNS` do in an external table?**

<details>
<summary>Show answer</summary>

`hive_partition_uri_prefix` tells BigQuery where the path ends and the `key=value` folders begin. `WITH PARTITION COLUMNS` declares the folder key, such as `sale_date DATE`, so it becomes a column that queries can filter on, and BigQuery reads only the matching folders.

</details>

**2. What happens when `ASSERT (SELECT COUNT(*) FROM t WHERE sale_date = run_date) > 0 AS 'No rows'` runs on a day with no data?**

<details>
<summary>Show answer</summary>

The condition is false, so the script stops with an error containing "No rows". If the script is a pipeline step, that step fails, and the bad day never reaches downstream users.

</details>

**3. Why use `NOT EXISTS` instead of `NOT IN` when you look for stores with no data?**

<details>
<summary>Show answer</summary>

If the subquery returns a NULL, `NOT IN` evaluates to unknown for every row and returns nothing, so a missing store goes unnoticed. `NOT EXISTS` is not affected by NULLs.

</details>

**4. How would you find which partitions of a native table exist, and how many rows each has?**

<details>
<summary>Show answer</summary>

Query `INFORMATION_SCHEMA.PARTITIONS` for the dataset, filtered on the table name: it returns one row per partition, with `partition_id` (such as `20250303`) and `total_rows`.

</details>

**5. When writing a DataFrame to BigQuery with the connector, what is `temporaryGcsBucket` for?**

<details>
<summary>Show answer</summary>

In the default indirect write, Spark first writes the data as temporary files to that GCS bucket, then BigQuery loads them into the table in a single load job.

</details>

---
⬅️ Previous: [BigQuery fundamentals](04_BigQuery_Fundamentals.md) · 🏠 [Group home](README.md) · ➡️ Next: [End-to-end pipeline on GCP](06_End_To_End_Pipeline_On_GCP.md)
