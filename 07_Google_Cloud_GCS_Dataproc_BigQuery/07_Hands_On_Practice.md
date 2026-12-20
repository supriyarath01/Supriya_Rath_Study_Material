# Google Cloud Hands-On Practice

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Practice** · **Study time:** about 35 minutes
>
> **How to use this file:** Try each problem first, then open the solution. Parts A and B use real Google Cloud commands; Part C is ten BigQuery SQL exercises on the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)); Part D asks you to write Dataproc commands without running them.

## Before you start

- **Part A (Cloud Storage)** needs a Google Cloud project with billing turned on; the free trial works. If you do not have one, read the commands and their example outputs.
- **Parts B and C** run in the free **BigQuery sandbox**: open the BigQuery page of the Google Cloud console with a Google account, and create a project; no credit card is needed. Its limits: 10 GiB of storage, 1 TiB of queries per month, tables and partitions expire after 60 days, and no `INSERT`, `UPDATE` or `DELETE`.
- Use **Cloud Shell** (the terminal button in the console) for `gcloud` and `bq`; it has both installed. Upload the `sample_data` folder to it with the editor's Upload option.
- **Bucket names are global.** If `retail-raw-data` is taken, add your own suffix everywhere, such as `retail-raw-data-sr01`.
- Results in Part C were checked by running the same logic on the practice data. BigQuery may show `NUMERIC` values without trailing zeros (5150 instead of 5150.00).

## Part A. Cloud Storage: build the bucket layout

### Problem 1. Create the four buckets

**Task:** Create the buckets `retail-raw-data`, `retail-curated-data`, `retail-code` and `retail-temp` in `us-central1`, with uniform bucket-level access.

**Data:** none

<details>
<summary>Hint</summary>

`gcloud storage buckets create` with `--location` and `--uniform-bucket-level-access`; a shell loop saves typing.

</details>

<details>
<summary>Solution</summary>

```bash
for b in retail-raw-data retail-curated-data retail-code retail-temp; do
  gcloud storage buckets create gs://$b --location=us-central1 --uniform-bucket-level-access
done
```

**Example output (yours may look slightly different):**

```text
Creating gs://retail-raw-data/...
Creating gs://retail-curated-data/...
Creating gs://retail-code/...
Creating gs://retail-temp/...
```

**Why it works:** One bucket per purpose keeps permissions and lifecycle rules simple, and putting them all in the cluster's region avoids network egress charges.

</details>

### Problem 2. Copy the practice files into the raw layout

**Task:** Copy `sales.csv` and `inventory.csv` into their `dt=` folders following the naming convention, copy `stores.csv` and `products.csv` into a `master/` prefix, then list the bucket.

**Data:** `sample_data/`

<details>
<summary>Hint</summary>

`gcloud storage cp <local file> gs://<bucket>/<prefix>/<name>`; list everything with `gcloud storage ls --recursive`.

</details>

<details>
<summary>Solution</summary>

```bash
gcloud storage cp sample_data/sales.csv gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv
gcloud storage cp sample_data/inventory.csv gs://retail-raw-data/inventory/dt=2025-03-03/inventory_2025-03-03.csv
gcloud storage cp sample_data/stores.csv sample_data/products.csv gs://retail-raw-data/master/
gcloud storage ls --recursive gs://retail-raw-data/
```

**Example output of the last command (yours may look slightly different):**

```text
gs://retail-raw-data/inventory/dt=2025-03-03/inventory_2025-03-03.csv
gs://retail-raw-data/master/products.csv
gs://retail-raw-data/master/stores.csv
gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv
```

**Why it works:** The "folders" are only prefixes of object names, so copying to a new path creates them. (The practice sales file holds three days; in real life each `dt=` folder holds one day's file.)

</details>

### Problem 3. Delete temporary files automatically

**Task:** Add a lifecycle rule that deletes every object in `retail-temp` after 7 days.

**Data:** none

<details>
<summary>Hint</summary>

Write a JSON file with a `Delete` action and an `age` condition, then `gcloud storage buckets update --lifecycle-file`.

</details>

<details>
<summary>Solution</summary>

Save this as `temp_lifecycle.json`:

```json
{
  "lifecycle": {
    "rule": [
      {"action": {"type": "Delete"}, "condition": {"age": 7}}
    ]
  }
}
```

```bash
gcloud storage buckets update gs://retail-temp --lifecycle-file=temp_lifecycle.json
gcloud storage buckets describe gs://retail-temp --format="default(lifecycle_config)"
```

**Example output of the last command (yours may look slightly different):**

```text
lifecycle_config:
  rule:
  - action:
      type: Delete
    condition:
      age: 7
```

**Why it works:** Google applies the rule in the background, so old temporary files disappear without any job or script.

</details>

## Part B. BigQuery sandbox: load the data

### Problem 4. Create the datasets and load the five CSV files

**Task:** Create the datasets `raw` and `curated` (location `US`), then load the five practice files into `raw` with explicit schemas. Check that `raw.sales` has 12 rows.

**Data:** `sample_data/` uploaded to Cloud Shell

<details>
<summary>Hint</summary>

`bq mk --dataset --location=US raw`; then `bq load --source_format=CSV --skip_leading_rows=1 <table> <file> <schema>`.

</details>

<details>
<summary>Solution</summary>

```bash
bq mk --dataset --location=US raw
bq mk --dataset --location=US curated

bq load --source_format=CSV --skip_leading_rows=1 raw.sales sample_data/sales.csv \
    sale_id:INTEGER,sale_date:DATE,store_id:INTEGER,sku_id:STRING,qty:INTEGER,amount:NUMERIC
bq load --source_format=CSV --skip_leading_rows=1 raw.stores sample_data/stores.csv \
    store_id:INTEGER,store_name:STRING,city:STRING,region:STRING
bq load --source_format=CSV --skip_leading_rows=1 raw.products sample_data/products.csv \
    sku_id:STRING,product_name:STRING,category:STRING,unit_price:NUMERIC
bq load --source_format=CSV --skip_leading_rows=1 raw.inventory sample_data/inventory.csv \
    snapshot_date:DATE,store_id:INTEGER,sku_id:STRING,on_hand_qty:INTEGER
bq load --source_format=CSV --skip_leading_rows=1 raw.forecast sample_data/forecast.csv \
    forecast_date:DATE,store_id:INTEGER,sku_id:STRING,forecast_qty:FLOAT,safety_stock_qty:FLOAT

bq query --use_legacy_sql=false 'SELECT COUNT(*) AS raw_rows FROM raw.sales'
```

**Example output of the last command (yours may look slightly different):**

```text
+----------+
| raw_rows |
+----------+
|       12 |
+----------+
```

**Why it works:** Each load job reads one local file with the schema you gave, so money is `NUMERIC` (exact) and dates are `DATE`. Sale 8's empty qty and amount are loaded as `NULL`.

</details>

## Part C. BigQuery SQL exercises

Run these in the BigQuery console's query editor, in order.

### Problem 5. Row count, nulls and raw total

**Task:** In one query, return the number of rows, the number of rows with a NULL qty, and the raw total amount of `raw.sales`.

<details>
<summary>Hint</summary>

`COUNTIF(condition)` counts the rows where the condition is true.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT COUNT(*) AS raw_rows, COUNTIF(qty IS NULL) AS null_qty, SUM(amount) AS raw_total
FROM raw.sales;
```

**Output:**

| raw_rows | null_qty | raw_total |
|---|---|---|
| 12 | 1 | 5150.00 |

**Why it works:** `SUM` skips the NULL amount, but the raw total still includes the duplicate and the unknown store, so it is higher than the clean 4,490.00.

</details>

### Problem 6. Build a clean, partitioned and clustered table

**Task:** Create `curated.clean_sales` holding the clean rows (no exact duplicates, no NULL qty or amount, only known stores), partitioned and clustered. Then count its rows and total.

<details>
<summary>Hint</summary>

`CREATE TABLE ... PARTITION BY ... CLUSTER BY ... AS SELECT DISTINCT ...` with a join to `raw.stores`. In the sandbox, partitions older than 60 days expire at once, and our dates are from 2025, so partition by an integer range there.

</details>

<details>
<summary>Solution</summary>

```sql
-- Sandbox version: integer-range partitions (a date-partitioned table of 2025 data would expire at once)
CREATE TABLE curated.clean_sales
PARTITION BY RANGE_BUCKET(store_id, GENERATE_ARRAY(100, 110, 1))
CLUSTER BY sku_id
AS
SELECT DISTINCT s.*
FROM raw.sales AS s
JOIN raw.stores AS st USING (store_id)
WHERE s.qty IS NOT NULL AND s.amount IS NOT NULL;

-- With billing enabled, use date partitions instead:
--   PARTITION BY sale_date  CLUSTER BY store_id, sku_id

SELECT COUNT(*) AS clean_rows, SUM(amount) AS clean_total
FROM curated.clean_sales;
```

**Output:**

| clean_rows | clean_total |
|---|---|
| 9 | 4490.00 |

**Why it works:** `DISTINCT` removes the second copy of sale 7, the `WHERE` drops sale 8, and the inner join drops sale 11 from store 999. Partition expiry is measured from each partition's date, which is why old dates disappear in a 60-day sandbox.

</details>

### Problem 7. Deduplicate with `QUALIFY`

**Task:** Keep one row per `sale_id` from `raw.sales` using `ROW_NUMBER()` and `QUALIFY`, and count the result.

<details>
<summary>Hint</summary>

`QUALIFY ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY ...) = 1` inside a subquery.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT COUNT(*) AS rows_after_dedup
FROM (
    SELECT *
    FROM raw.sales
    WHERE sale_id IS NOT NULL
    QUALIFY ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY sale_date DESC) = 1
);
```

**Output:**

| rows_after_dedup |
|---|
| 11 |

**Why it works:** Each `sale_id` keeps exactly one row; with a load timestamp column you would order by it to keep the latest version.

</details>

### Problem 8. `SAFE_CAST` and `SAFE_DIVIDE`

**Task:** Show what `SAFE_CAST('five' AS INT64)`, `SAFE_CAST('10' AS INT64)` and `SAFE_DIVIDE(10, 0)` return.

<details>
<summary>Hint</summary>

The `SAFE_` functions return NULL instead of an error.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    SAFE_CAST('five' AS INT64) AS bad_qty,
    SAFE_CAST('10' AS INT64) AS good_qty,
    SAFE_DIVIDE(10, 0) AS safe_ratio;
```

**Output:**

| bad_qty | good_qty | safe_ratio |
|---|---|---|
| NULL | 10 | NULL |

**Why it works:** A plain `CAST('five' AS INT64)` or `10 / 0` would stop the query with an error; the safe versions let you catch bad values and handle them, for example by sending them to quarantine.

</details>

### Problem 9. Arrays: `ARRAY_AGG` and `UNNEST`

**Task:** Build one row per store with an array of the SKUs it sold, then use `UNNEST` to count the store-SKU pairs.

<details>
<summary>Hint</summary>

`ARRAY_AGG(DISTINCT sku_id ORDER BY sku_id)` builds the list; `FROM t, UNNEST(skus)` turns it back into rows.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT store_id, ARRAY_AGG(DISTINCT sku_id ORDER BY sku_id) AS skus
FROM curated.clean_sales
GROUP BY store_id
ORDER BY store_id;

SELECT COUNT(*) AS store_sku_pairs
FROM (
    SELECT store_id, ARRAY_AGG(DISTINCT sku_id) AS skus
    FROM curated.clean_sales
    GROUP BY store_id
) AS t, UNNEST(t.skus) AS sku_id;
```

**Output:**

| store_id | skus |
|---|---|
| 101 | [SKU001, SKU002] |
| 102 | [SKU001, SKU003] |
| 103 | [SKU004, SKU005] |

| store_sku_pairs |
|---|
| 6 |

**Why it works:** An array keeps a whole list in one cell; `UNNEST` expands each element into its own row, so 3 stores × 2 SKUs become 6 rows.

</details>

### Problem 10. Validation: duplicate keys

**Task:** Find every `sale_id` that appears more than once in `raw.sales`.

<details>
<summary>Hint</summary>

`GROUP BY sale_id HAVING COUNT(*) > 1`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT sale_id, COUNT(*) AS copies
FROM raw.sales
GROUP BY sale_id
HAVING COUNT(*) > 1;
```

**Output:**

| sale_id | copies |
|---|---|
| 7 | 2 |

**Why it works:** A business key must be unique; any row here is a uniqueness failure. In a validation script, the number of such keys must be 0.

</details>

### Problem 11. Validation: orphan stores

**Task:** Find sales whose `store_id` is not in `raw.stores`.

<details>
<summary>Hint</summary>

`LEFT JOIN` the stores and keep rows where the store side is NULL.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT s.sale_id, s.store_id
FROM raw.sales AS s
LEFT JOIN raw.stores AS st
    ON s.store_id = st.store_id
WHERE st.store_id IS NULL;
```

**Output:**

| sale_id | store_id |
|---|---|
| 11 | 999 |

**Why it works:** The left join keeps every sale; only sales with no matching store have NULL store columns.

</details>

### Problem 12. Validation: reconcile the row counts

**Task:** Return the raw row count, the row count after removing exact duplicates, and the clean row count, and explain how they reconcile.

<details>
<summary>Hint</summary>

Three scalar subqueries in one `SELECT`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    (SELECT COUNT(*) FROM raw.sales) AS raw_rows,
    (SELECT COUNT(*) FROM (SELECT DISTINCT * FROM raw.sales)) AS deduped_rows,
    (SELECT COUNT(*) FROM curated.clean_sales) AS clean_rows;
```

**Output:**

| raw_rows | deduped_rows | clean_rows |
|---|---|---|
| 12 | 11 | 9 |

**Why it works:** 12 − 11 = 1 duplicate removed, and 11 − 9 = 2 rows quarantined, so raw = clean + quarantined + duplicates: 12 = 9 + 2 + 1. Any other result means rows were lost.

</details>

### Problem 13. `TRUNC` vs `ROUND` on `NUMERIC`

**Task:** For each forecast row, show the safety stock truncated and rounded to 2 decimals as `NUMERIC`, and the "float" truncation `TRUNC(x * 100) / 100` on the `FLOAT64` value.

<details>
<summary>Hint</summary>

`CAST(safety_stock_qty AS NUMERIC)` first, then `TRUNC(..., 2)` and `ROUND(..., 2)`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    store_id, sku_id, safety_stock_qty,
    TRUNC(CAST(safety_stock_qty AS NUMERIC), 2) AS truncated,
    ROUND(CAST(safety_stock_qty AS NUMERIC), 2) AS rounded,
    TRUNC(safety_stock_qty * 100) / 100 AS float_truncated
FROM raw.forecast
ORDER BY store_id, sku_id;
```

**Output:**

| store_id | sku_id | safety_stock_qty | truncated | rounded | float_truncated |
|---|---|---|---|---|---|
| 101 | SKU001 | 4.918273645123 | 4.91 | 4.92 | 4.91 |
| 101 | SKU002 | 2.123456789012 | 2.12 | 2.12 | 2.12 |
| 102 | SKU001 | 3.141592653589 | 3.14 | 3.14 | 3.14 |
| 102 | SKU003 | 1.732050807568 | 1.73 | 1.73 | 1.73 |
| 103 | SKU004 | 0.707106781186 | 0.70 | 0.71 | 0.7 |
| 103 | SKU005 | 1.13 | 1.13 | 1.13 | 1.12 |

**Why it works:** The last row shows the float trap: as a `FLOAT64`, 1.13 × 100 is 112.99999999999999, so it truncates to 1.12. Cast to `NUMERIC` first and `TRUNC` keeps 1.13. Remember that `NUMERIC` keeps 9 decimal places, so the cast rounds anything beyond that; it does not affect these 2-decimal results.

</details>

### Problem 14. Dry run before you query

**Task:** Find out how many bytes `SELECT store_id, amount FROM raw.sales` would scan, without running it.

<details>
<summary>Hint</summary>

`bq query --dry_run`, or look at the estimate in the console before pressing Run.

</details>

<details>
<summary>Solution</summary>

```bash
bq query --use_legacy_sql=false --dry_run 'SELECT store_id, amount FROM raw.sales'
```

**Example output (yours may look slightly different):**

```text
Query successfully validated. Assuming the tables are not modified, running this query will process 272 bytes of data.
```

**Why it works:** BigQuery counts only the selected columns: 12 `INT64` store IDs at 8 bytes each (96) plus 11 non-NULL `NUMERIC` amounts at 16 bytes each (176). `SELECT *` would read every column. (On-demand billing still charges a 10 MB minimum per table.)

</details>

## Part D. Write (do not run) the Dataproc commands

### Problem 15. Submit the PySpark job

**Task:** Write the command that submits `gs://retail-code/jobs/daily_sales_job.py` to the cluster `retail-etl-cluster` in `us-central1`, with dynamic partition overwrite turned on and the run date 2025-03-01 passed to the script.

<details>
<summary>Hint</summary>

Spark settings go in `--properties`; script arguments go after a lone `--`.

</details>

<details>
<summary>Solution</summary>

```bash
gcloud dataproc jobs submit pyspark gs://retail-code/jobs/daily_sales_job.py \
    --cluster=retail-etl-cluster \
    --region=us-central1 \
    --properties=spark.sql.sources.partitionOverwriteMode=dynamic \
    -- --run-date=2025-03-01
```

**Why it works:** Everything before `--` is read by `gcloud`; everything after it reaches the script's `argparse`. See [Dataproc](03_Dataproc.md).

</details>

### Problem 16. Create and run a workflow template

**Task:** Write the commands to create the template `daily-sales-workflow` with a managed cluster `retail-etl-cluster` of 4 workers, add the PySpark job as step `daily-sales`, and run it once.

<details>
<summary>Hint</summary>

Four commands: `create`, `set-managed-cluster`, `add-job pyspark`, `instantiate`.

</details>

<details>
<summary>Solution</summary>

```bash
gcloud dataproc workflow-templates create daily-sales-workflow --region=us-central1

gcloud dataproc workflow-templates set-managed-cluster daily-sales-workflow \
    --region=us-central1 --cluster-name=retail-etl-cluster \
    --image-version=2.2-debian12 --num-workers=4

gcloud dataproc workflow-templates add-job pyspark gs://retail-code/jobs/daily_sales_job.py \
    --workflow-template=daily-sales-workflow --region=us-central1 --step-id=daily-sales

gcloud dataproc workflow-templates instantiate daily-sales-workflow --region=us-central1
```

**Why it works:** Instantiating the template creates the cluster, runs the step, and deletes the cluster at the end, which is exactly what Cloud Scheduler triggers every night in your pipeline (see [End-to-end pipeline on GCP](06_End_To_End_Pipeline_On_GCP.md)).

</details>

---
⬅️ Previous: [End-to-end pipeline on GCP](06_End_To_End_Pipeline_On_GCP.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](08_Cheat_Sheet.md)
