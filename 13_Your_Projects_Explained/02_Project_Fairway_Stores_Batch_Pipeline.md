# Project: Fairway Stores Daily Batch Pipeline

> **Group:** 13 · Your Projects Explained · **Lesson 2 of 8** · **Study time:** about 50 minutes
>
> **You will learn:**
> - how to explain your main project in 30 seconds and in 2 minutes
> - every step of the pipeline, from raw files in GCS to validated curated data in BigQuery
> - the PySpark job skeleton, and how to test its logic on the practice data
> - answers to the 15 follow-up questions interviewers ask most about this project

## 1. The project in one line

An automated daily PySpark batch pipeline on Google Cloud that turns Fairway Stores' raw sales and inventory files into clean, validated, store-SKU-day data for replenishment planning and reporting.

## 2. Your 30-second answer

> "At Intelligic Software, I built an automated PySpark batch pipeline for Fairway Stores, a retail chain. Every night the stores' systems drop sales and inventory files into a Cloud Storage bucket. My job runs on Dataproc: it reads the files with an explicit schema, cleans them, quarantines bad rows, removes duplicates, applies the business rules, and writes curated Parquet back to Cloud Storage, partitioned by date. After a BigQuery validation script passes, the replenishment planners and the reporting dashboards use the data."

## 3. Your 2-minute answer

> "Fairway Stores is a retail chain with about 300 stores, and my work feeds two things: replenishment planning, which decides how much stock each store gets, and reporting.
>
> Every night, the store systems drop the day's sales and inventory files as CSV into our raw bucket, one folder per business date. That's around 4 million sales rows and about 2.5 million inventory rows a day, roughly 2 GB of CSV.
>
> At about 2 AM, Cloud Scheduler starts a Dataproc workflow template. It creates a cluster of one master and four workers, runs my PySpark job, and deletes the cluster afterwards, so we pay only for the run. The job reads the files with an explicit schema. It cleanses them: trims strings, casts types, standardizes dates, and sends rows that break the rules, like a missing quantity, an unknown store or a negative quantity, to a quarantine path with the reason. Then it removes exact duplicates and keeps the latest record per sale_id, in case a store resends a file. It broadcast-joins the store and product master data, adds region and category, and aggregates to the store-SKU-day level.
>
> The output is Parquet in the curated bucket, partitioned by date, with dynamic partition overwrite, so a re-run replaces only that day. Then the job's BigQuery validation script checks the output before anyone uses it. A run takes about 30 minutes. The code is in Git, and Jenkins runs the tests and deploys the job to the code bucket."

## 4. Business context

Fairway Stores' planners decide every morning how much stock to send to each store for each SKU. Too little causes stock-outs and lost sales; too much locks up cash and wastes fresh goods (see [How a retail business runs](../01_Retail_Domain_Basics/01_How_A_Retail_Business_Runs.md)). Their decisions are only as good as yesterday's data, so the data must be:

- **Correct:** no duplicates, no bad rows, the same totals as the source.
- **Complete:** every store, every day.
- **On time:** ready before the planners start work.

You work in a data engineering team of about five engineers with a tech lead, together with the client's stakeholders and an analytics team. The consumers are the replenishment planning team and the reporting dashboards, which read the curated data through BigQuery.

## 5. Architecture

The diagram below shows the whole daily flow, including scheduling and deployment.

```mermaid
flowchart LR
    S["Store systems<br/>about 300 stores"] -->|"nightly CSV files"| R[("Raw bucket<br/>retail-raw-data")]
    CS["Cloud Scheduler<br/>about 2 AM"] -->|"starts"| W["Workflow template<br/>daily-sales-workflow"]
    W -->|"creates cluster, runs job"| D["PySpark on Dataproc<br/>1 master, 4 workers"]
    R -->|"read"| D
    D -->|"curated Parquet"| C[("Curated bucket<br/>retail-curated-data")]
    D -->|"bad rows"| Q["Quarantine path"]
    C -->|"external tables"| B["BigQuery<br/>validation SQL"]
    B --> P["Replenishment planning<br/>and reporting"]
    J["Git and Jenkins"] -->|"deploys job code"| K[("Code bucket<br/>retail-code")]
    K --> D
```

The paths, with the names used throughout this material:

| What | Path |
|---|---|
| Raw sales file | `gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv` |
| Raw inventory file | `gs://retail-raw-data/inventory/dt=2025-03-01/inventory_2025-03-01.csv` |
| Curated output | `gs://retail-curated-data/daily_store_sku_sales/sale_date=2025-03-01/part-00000-<id>.snappy.parquet` |
| Quarantine | `gs://retail-curated-data/quarantine/sales/dt=2025-03-01/` |
| Job code | `gs://retail-code/jobs/daily_sales_job.py` |
| Cluster, region, template | `retail-etl-cluster`, `us-central1`, `daily-sales-workflow` |

## 6. What you built, step by step

1. **Read** the day's files from the date folder with an explicit schema, so a malformed file fails loudly instead of being guessed.
2. **Cleanse:** trim strings, cast types and standardize dates. Rows that break a rule (missing qty or amount, unknown store, quantity not positive) go to the quarantine path with a `reject_reason`. They are never silently lost.
3. **Deduplicate:** drop exact duplicates, then keep the latest record per `sale_id` when a store resends a file.
4. **Business rules:** broadcast-join the small store and product master tables, derive region, category and the business date, apply the client's rules, and aggregate to one row per store, SKU and day.
5. **Write** curated Parquet to `gs://retail-curated-data/`, partitioned by date, with dynamic partition overwrite, so a re-run replaces only that day. That makes the job **idempotent**: running it twice gives the same result.
6. **Validate:** the job's BigQuery validation SQL checks the output before downstream teams use it ([BigQuery validation scripts](03_Project_BigQuery_Validation_Scripts.md)).
7. **Report:** when the run ends, its status (`SUCCESS` or `FAILED`, with the row count and output path) goes to the message bridge, which publishes it on ActiveMQ for downstream systems ([ActiveMQ message bridge](05_Project_ActiveMQ_Message_Bridge.md)).

The inventory files go through the same pattern, with checks that fit a stock snapshot, such as one row per store and SKU.

**Automation:** Cloud Scheduler starts the workflow template every day at about 2 AM. The template creates the cluster, runs the job and deletes the cluster ([Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md)). The code lives in Git; on every change, Jenkins runs the tests and copies the job to `gs://retail-code/` ([CI/CD and Jenkins](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/02_CI_CD_And_Jenkins.md)).

## 7. Code walkthrough

Here is a skeleton of the sales job, about 100 lines. It follows the PySpark style of this material; the Spark concepts behind each line are taught in [group 06](../06_Apache_Spark_and_PySpark/README.md).

```python
"""daily_sales_job.py: clean one business day of Fairway Stores sales and build daily store-SKU totals.

Run on Dataproc: daily_sales_job.py --run-date 2025-03-01
"""
import argparse
import logging
from datetime import date, timedelta

from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import DecimalType, IntegerType, StringType, StructField, StructType
from pyspark.sql.window import Window

RAW = "gs://retail-raw-data"
CURATED = "gs://retail-curated-data"

# Explicit schema: a wrong file fails loudly instead of being guessed
SALES_SCHEMA = StructType([
    StructField("sale_id", IntegerType()),
    StructField("sale_date", StringType()),   # standardized to a DATE in cleanse()
    StructField("store_id", IntegerType()),
    StructField("sku_id", StringType()),
    StructField("qty", IntegerType()),
    StructField("amount", DecimalType(10, 2)),
])
# Master files get explicit schemas too (a DDL string is a short way to write one)
STORES_SCHEMA = "store_id INT, store_name STRING, city STRING, region STRING"
PRODUCTS_SCHEMA = "sku_id STRING, product_name STRING, category STRING, unit_price DECIMAL(10,2)"
BUSINESS_COLS = ["sale_id", "sale_date", "store_id", "sku_id", "qty", "amount"]

log = logging.getLogger("daily-sales-job")


def cleanse(sales_df, stores_df, run_date=None):
    """Standardize values, then split rows into valid rows and quarantined rows with a reason."""
    typed_df = (sales_df
        .withColumn("sku_id", F.upper(F.trim(F.col("sku_id"))))
        .withColumn("sale_date", F.to_date(F.trim(F.col("sale_date")), "yyyy-MM-dd")))
    known_df = stores_df.select("store_id").withColumn("known_store", F.lit(True))
    # Tests may pass run_date=None to process several days at once
    wrong_day = (F.col("sale_date") != F.lit(run_date).cast("date")) if run_date else F.lit(False)
    checked_df = (typed_df
        .join(F.broadcast(known_df), "store_id", "left")
        .withColumn("reject_reason",
            F.when(F.col("qty").isNull() | F.col("amount").isNull(), "missing qty or amount")
             .when(F.col("qty") <= 0, "qty not positive")
             .when(F.col("sale_date").isNull(), "bad sale_date")
             .when(wrong_day, "sale_date is not the run date")
             .when(F.col("known_store").isNull(), "unknown store"))
        .drop("known_store"))
    valid_df = checked_df.where(F.col("reject_reason").isNull()).drop("reject_reason")
    quarantine_df = checked_df.where(F.col("reject_reason").isNotNull())
    return valid_df, quarantine_df


def deduplicate(valid_df):
    """Drop exact duplicates, then keep the latest record per sale_id (a store may resend a file)."""
    latest_first = Window.partitionBy("sale_id").orderBy(F.col("loaded_at").desc())
    return (valid_df
        .dropDuplicates(BUSINESS_COLS)
        .withColumn("rn", F.row_number().over(latest_first))
        .where(F.col("rn") == 1)
        .drop("rn"))


def build_daily_sales(clean_sales_df, stores_df, products_df):
    """Add region and category with broadcast joins, then aggregate to store x SKU x day."""
    return (clean_sales_df
        .join(F.broadcast(stores_df.select("store_id", "region")), "store_id")
        .join(F.broadcast(products_df.select("sku_id", "category")), "sku_id")
        # (the client's other business rules are applied here)
        .groupBy("sale_date", "store_id", "region", "sku_id", "category")
        .agg(F.sum("qty").alias("total_qty"),
             F.sum("amount").alias("total_amount"),
             F.count("*").alias("line_count")))   # sale lines behind each row, for validation


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--run-date", default=str(date.today() - timedelta(days=1)),
                        help="business date to process (default: yesterday)")
    run_date = parser.parse_args().run_date
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

    spark = (SparkSession.builder.appName("daily-sales-job")
             # overwrite only the date partitions this run writes, so a re-run is safe
             .config("spark.sql.sources.partitionOverwriteMode", "dynamic")
             .getOrCreate())

    sales_df = (spark.read.csv(f"{RAW}/sales/dt={run_date}/", header=True, schema=SALES_SCHEMA)
                .withColumn("loaded_at", F.col("_metadata.file_modification_time")))
    stores_df = spark.read.csv(f"{RAW}/master/stores.csv", header=True, schema=STORES_SCHEMA)
    products_df = spark.read.csv(f"{RAW}/master/products.csv", header=True, schema=PRODUCTS_SCHEMA)

    valid_df, quarantine_df = cleanse(sales_df, stores_df, run_date)
    clean_sales_df = deduplicate(valid_df).cache()      # reused for the aggregate and the counts
    daily_sales_df = build_daily_sales(clean_sales_df, stores_df, products_df)

    (daily_sales_df.repartition(8)                      # a few well-sized files, not hundreds of tiny ones
        .write.mode("overwrite")
        .partitionBy("sale_date")
        .parquet(f"{CURATED}/daily_store_sku_sales/"))
    quarantine_df.write.mode("overwrite").parquet(f"{CURATED}/quarantine/sales/dt={run_date}/")

    raw_rows, valid_rows = sales_df.count(), valid_df.count()
    clean_rows = clean_sales_df.count()
    log.info("run_date=%s raw=%d quarantined=%d duplicates_removed=%d clean=%d",
             run_date, raw_rows, raw_rows - valid_rows, valid_rows - clean_rows, clean_rows)
    clean_sales_df.unpersist()
    spark.stop()


if __name__ == "__main__":
    main()
```

The key design points, in the order an interviewer will ask:

- **`--run-date`** makes every run about one business date. A scheduled run processes yesterday; a re-run passes the date explicitly.
- **`loaded_at`** comes from Spark's hidden `_metadata` column (the file's modification time, so it says when that copy of the file arrived). It tells the deduplication which copy of a resent sale is the latest. The Spark lessons use the same column name.
- **The `wrong_day` rule** quarantines any row whose date is not the run date. Without it, a stray row from another day would make dynamic overwrite replace that other day's folder with almost nothing.
- **`line_count`** records how many sale lines are behind each output row, so the validation script can reconcile row counts.
- **`cache()`** keeps the cleaned data in memory, because it is used twice: for the aggregate and for the counts.
- **`repartition(8)` before the write** controls the number of output files per day. Do not confuse it with `partitionBy("sale_date")`, which creates one folder per date.

### Test the logic on the practice data

The functions do not depend on GCS, so you can test them locally. Save the skeleton as `daily_sales_job.py` next to your `sample_data` folder, and run this file:

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

from daily_sales_job import PRODUCTS_SCHEMA, SALES_SCHEMA, STORES_SCHEMA, build_daily_sales, cleanse, deduplicate

spark = SparkSession.builder.appName("daily-sales-job").getOrCreate()

sales_df = (spark.read.csv("sample_data/sales.csv", header=True, schema=SALES_SCHEMA)
            .withColumn("loaded_at", F.col("_metadata.file_modification_time")))
stores_df = spark.read.csv("sample_data/stores.csv", header=True, schema=STORES_SCHEMA)
products_df = spark.read.csv("sample_data/products.csv", header=True, schema=PRODUCTS_SCHEMA)

valid_df, quarantine_df = cleanse(sales_df, stores_df)      # all 3 practice days at once
clean_sales_df = deduplicate(valid_df)
daily_sales_df = build_daily_sales(clean_sales_df, stores_df, products_df)

raw_rows, valid_rows, clean_rows = sales_df.count(), valid_df.count(), clean_sales_df.count()
print(f"raw={raw_rows} quarantined={raw_rows - valid_rows} "
      f"duplicates_removed={valid_rows - clean_rows} clean={clean_rows}")
quarantine_df.select("sale_id", "store_id", "reject_reason").orderBy("sale_id").show(truncate=False)
(daily_sales_df
    .select("sale_date", "store_id", "region", "sku_id", "category", "total_qty", "total_amount", "line_count")
    .orderBy("sale_date", "store_id", "sku_id")
    .show())
print("total_amount:", daily_sales_df.agg(F.sum("total_amount")).first()[0])
```

**Output:**

```text
raw=12 quarantined=2 duplicates_removed=1 clean=9
+-------+--------+---------------------+
|sale_id|store_id|reject_reason        |
+-------+--------+---------------------+
|8      |101     |missing qty or amount|
|11     |999     |unknown store        |
+-------+--------+---------------------+

+----------+--------+------+------+--------+---------+------------+----------+
| sale_date|store_id|region|sku_id|category|total_qty|total_amount|line_count|
+----------+--------+------+------+--------+---------+------------+----------+
|2025-03-01|     101|  West|SKU001|   Dairy|       10|      600.00|         1|
|2025-03-01|     101|  West|SKU002|  Bakery|        5|      200.00|         1|
|2025-03-01|     102|  West|SKU001|   Dairy|        8|      480.00|         1|
|2025-03-01|     103|  East|SKU004| Grocery|        2|      700.00|         1|
|2025-03-02|     101|  West|SKU001|   Dairy|       12|      720.00|         1|
|2025-03-02|     102|  West|SKU003|   Dairy|        4|      360.00|         1|
|2025-03-02|     103|  East|SKU005| Produce|        3|      540.00|         1|
|2025-03-03|     102|  West|SKU001|   Dairy|        9|      540.00|         1|
|2025-03-03|     103|  East|SKU004| Grocery|        1|      350.00|         1|
+----------+--------+------+------+--------+---------+------------+----------+

total_amount: 4490.00
```

These are the reference numbers of the whole material: 12 raw rows, 2 quarantined with a reason, 1 duplicate removed, 9 clean rows, and a total of 4,490.00. A unit test in Jenkins can assert exactly these numbers.

## 8. Challenges and how you solved them

- **Resent files doubled a store's sales.** Validation once showed one store's sales doubled for a day: the store system had resent its file. Exact-duplicate removal was not enough, so you added the rule "keep the latest record per `sale_id`" (the window in `deduplicate`).
- **Re-runs had to be safe.** Planners need the right numbers even after a fix and re-run. Dynamic partition overwrite replaces only the re-run day, and the run-date rule protects all other days.
- **Bad rows must not disappear.** Quarantining with a `reject_reason` and logging the counts makes every row traceable: raw = clean + quarantined + duplicates removed.
- **The load had to finish early.** Broadcast joins, early filtering, built-in functions instead of Python UDFs, caching and fewer output files brought a run from about 50 to about 30 minutes ([SQL and PySpark optimization](06_Project_SQL_And_PySpark_Optimization.md)).

## 9. Impact

- Planners and dashboards get clean, validated store-SKU-day data every morning, with no manual steps.
- A run takes about 30 minutes on a cluster that exists only during the run, so compute cost stays low.
- Any day can be re-run safely, and bad data never silently reaches replenishment planning.

> 🧾 **On your CV:** "Built an automated PySpark batch pipeline for the client Fairway Stores that reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets, processes it on Google Cloud Dataproc with cleansing, deduplication, and business-rule transformations, and writes curated, partitioned outputs back to GCS for downstream replenishment planning and reporting."

## 10. Follow-up questions and answers

### Q1. Why PySpark on Dataproc, and not just SQL in BigQuery?

The cleansing, quarantine and deduplication logic is easier to write, test and reuse as code, with unit tests in Jenkins. Spark also handles millions of rows a day comfortably on a short-lived cluster. BigQuery is still part of the design: it runs the validation SQL and serves the curated data to planners and dashboards.

### Q2. Why do you read with an explicit schema?

Schema inference guesses types from the data, which is slow and can change from day to day. With an explicit schema, every run reads the same types, and a malformed file fails loudly or produces nulls that the quarantine rules catch, instead of quietly changing the output.

### Q3. How do you handle bad rows?

I never drop them silently. Each rule (missing quantity or amount, unknown store, quantity not positive, bad date) writes a `reject_reason`, and those rows go to the quarantine path for that date. The job logs the counts, so raw rows always equal clean rows plus quarantined rows plus duplicates removed.

### Q4. How does your deduplication work?

Two steps. First, I drop exact duplicate rows. Second, I keep the latest record per `sale_id`, using `row_number` over a window partitioned by `sale_id` and ordered by `loaded_at`, the time the file arrived. The second step came from a real case: validation showed one store's sales doubled for a day because the store system had resent its file.

### Q5. Why broadcast joins?

The store and product master tables are small, and the sales data is large. Broadcasting sends a full copy of each small table to every executor, so the big table is never shuffled across the network for the join. That removes the most expensive step of a normal join.

### Q6. How do you make re-runs safe?

The job writes with dynamic partition overwrite, so a run replaces only the date partitions it writes. Running the same date twice gives the same result, which makes the job idempotent. I also quarantine rows whose date is not the run date, so a stray row can never overwrite another day's partition.

### Q7. Why partition the output by date?

Almost every query filters on a date: planners want yesterday, and reports want a date range. With one folder per date, Spark and BigQuery external tables read only the folders they need, which is partition pruning. It also makes re-runs simple, because one run equals one partition.

### Q8. How big is the data, and how long does a run take?

About 300 stores send around 4 million sales rows and about 2.5 million inventory rows a day, roughly 2 GB of CSV. The workflow template runs it on a cluster of one master and four workers, and a run takes about 30 minutes.

### Q9. Why create and delete the cluster for every run?

The job runs once a day for about 30 minutes, so a cluster that runs all day would waste money. The workflow template creates the cluster, runs the job and deletes the cluster, so we pay only for the run. Every run also starts on a clean cluster with the same configuration.

### Q10. How is the job scheduled and deployed?

Cloud Scheduler starts the workflow template every day at about 2 AM. The code is in Git; when a change is merged, Jenkins runs the tests and copies the job file to `gs://retail-code/jobs/`, where the template picks it up. A scheduled run processes yesterday, and a re-run passes `--run-date`.

### Q11. What happens if the job fails at 3 AM?

The data for that date is not released: the bridge publishes `FAILED`, so downstream systems keep waiting and nobody uses a half-finished output. I check the driver logs and the Spark UI to find the failing step, fix the cause, and re-run that date. Because the job is idempotent, the re-run is safe, and the validation script must pass again before anyone uses the data.

### Q12. How do you test the job?

The transformation functions do not depend on GCS, so I test them with a local SparkSession on a small dataset with known answers, like the practice data: 12 rows in, 2 quarantined, 1 duplicate removed, 9 clean rows, and a known total. Jenkins runs these tests on every change, before the job is deployed.

### Q13. What was the hardest part of this project?

Making the output trustworthy every single day. The clearest example was the resent file that doubled one store's sales. Exact-duplicate removal did not catch it, but the validation did, before the data was used. Adding the "latest record per `sale_id`" rule fixed the cause, not just that one day.

### Q14. How did you make it faster?

I broadcast the small master tables, filtered early and selected only the needed columns, replaced Python UDFs with built-in functions, cached the DataFrame that several steps reuse, tuned the shuffle partitions, and repartitioned before writing to avoid many small files. Together, these brought the daily load from about 50 to about 30 minutes, with fewer failed runs.

### Q15. How is the inventory flow different from the sales flow?

It follows the same pattern: read the date folder with an explicit schema, validate, quarantine, deduplicate and write curated Parquet. The checks fit a snapshot instead of transactions; for example, there must be one row per store and SKU. Together with sales, it gives planners both what sold and what is on the shelf.

## 11. Traps to avoid

- **Calling this pipeline "real-time".** It is a daily batch pipeline. Your real-time skills are a separate topic ([group 09](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/README.md)).
- **Claiming work that is not yours.** You built the pipeline and its validation, not the forecasting models or the dashboards.
- **Mixing up `partitionBy` and `repartition`.** One creates folders on storage; the other sets in-memory partitions and the number of output files.
- **Saying bad rows are "deleted".** They are quarantined with a reason and counted.
- **Giving exact numbers you cannot defend.** Say "about 300 stores" and "around 4 million rows a day". If your real numbers differ, use your real numbers.

## Quick recap

- The pipeline turns nightly sales and inventory CSV files into curated, validated store-SKU-day Parquet.
- Steps: read with an explicit schema → cleanse and quarantine → deduplicate → broadcast joins and aggregate → write partitioned output → validate in BigQuery.
- Dynamic partition overwrite and the run-date rule make re-runs safe (idempotent).
- Keeping the latest record per `sale_id` came from a resent file that doubled one store's sales.
- A workflow template creates a 1-master, 4-worker cluster at about 2 AM, runs the job in about 30 minutes, and deletes the cluster.
- Jenkins tests and deploys the job code to `gs://retail-code/`.

## Check yourself

**1. Give your 30-second answer out loud. Which five steps of the job must it name?**

<details>
<summary>Show answer</summary>

Read with an explicit schema, cleanse (with quarantine), deduplicate, apply business rules (joins and aggregation), and write curated, date-partitioned output. Then mention validation and who uses the data.

</details>

**2. A store resends yesterday's file with the same sale IDs. Which part of the job protects the totals, and how?**

<details>
<summary>Show answer</summary>

`deduplicate()`. It drops exact duplicates, then keeps only the latest record per `sale_id`, ordered by `loaded_at`, the time the file arrived. Each sale is counted once.

</details>

**3. Why does the job quarantine rows whose date is not the run date?**

<details>
<summary>Show answer</summary>

With dynamic partition overwrite, any date present in the output gets its folder replaced. A stray row from another day would replace that day's full folder with almost nothing. Quarantining it protects the other days.

</details>

**4. In the practice run, show that raw = clean + quarantined + duplicates removed.**

<details>
<summary>Show answer</summary>

12 = 9 + 2 + 1. The quarantined rows are sale 8 (missing qty or amount) and sale 11 (unknown store 999), and the duplicate is the second copy of sale 7.

</details>

**5. What is the difference between `repartition(8)` and `partitionBy("sale_date")` in the job?**

<details>
<summary>Show answer</summary>

`repartition(8)` sets 8 in-memory partitions, which controls how many files each date folder gets. `partitionBy("sale_date")` writes one folder per date value, such as `sale_date=2025-03-01/`.

</details>

---
⬅️ Previous: [Tell me about yourself, and your CV walkthrough](01_Tell_Me_About_Yourself_And_CV_Walkthrough.md) · 🏠 [Group home](README.md) · ➡️ Next: [Project: BigQuery validation scripts](03_Project_BigQuery_Validation_Scripts.md)
