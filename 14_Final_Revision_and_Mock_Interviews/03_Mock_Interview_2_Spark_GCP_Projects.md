# Mock Interview 2: Spark, Google Cloud and Your Projects

> **Group:** 14 · Final Revision and Mock Interviews · **Mock interview 2 of 3** · **Study time:** about 40 minutes
>
> **You will practice:**
> - telling your Fairway Stores story, then defending each design choice when the interviewer drills in
> - answering Spark, Dataproc, GCS and BigQuery questions with examples from your own pipeline
> - solving one live PySpark task and two production scenarios out loud

## How to run this mock interview

- Set a timer for 40 minutes. Ask a friend to read the questions to you, or read them yourself and answer out loud while recording on your phone.
- Answer each question **before** you open the model answer. Then compare, and mark the question "Good" or "Repeat" in your notes.
- For live tasks, write the code or SQL on paper or in your editor first, then check.

This round is the one most interviewers spend the longest on, because it is your current job. Every answer about your work must match your project files: [Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md), [BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md), [Precision Truncate](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md) and [SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md). The live task uses the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)): 12 raw rows, 9 clean rows, clean total 4,490.00.

## Round 1: Warm-up

### Q1. Walk me through the project you are working on now.

**What the interviewer is checking:** a clear story: the business problem, the data flow, your part, and the result.

<details>
<summary>Model answer</summary>

At Intelligic Software, I built an automated PySpark batch pipeline for Fairway Stores, a retail chain with about 300 stores. It feeds replenishment planning, which decides how much stock each store gets, and reporting. Every night, the store systems drop the day's sales and inventory CSV files into our raw Cloud Storage bucket, one folder per business date: around 4 million sales rows and about 2.5 million inventory rows, roughly 2 GB. At about 2 AM, Cloud Scheduler starts a Dataproc workflow template, which creates a cluster of one master and four workers, runs my job, and deletes the cluster. The job reads the files with an explicit schema, cleanses them and quarantines bad rows with a reason, removes duplicates, broadcast-joins the store and product master data, and aggregates to the store-SKU-day level. It writes Parquet to the curated bucket, partitioned by date, and then my BigQuery validation script checks the output before the planners and dashboards use it. A run takes about 30 minutes.

**Likely follow-up:** "What exactly was your part?" I built the pipeline and its validation. I did not build the forecasting models or the dashboards; they use the data the pipeline delivers.

</details>

### Q2. Why PySpark on Dataproc? Why not Pandas, or just SQL in BigQuery?

**What the interviewer is checking:** whether you chose the tool for a reason.

<details>
<summary>Model answer</summary>

Pandas runs on one machine, and millions of rows a day plus history, joins and a fixed nightly window are too much for that. Spark splits the data into partitions and processes them in parallel on a cluster, and Dataproc gives me that cluster only for the half hour I need it. Compared with doing everything in BigQuery SQL, the cleansing, quarantine and deduplication logic is easier to write, test and reuse as code, with unit tests in Jenkins. BigQuery is still part of the design: it runs the validation SQL and serves the curated data to planners and dashboards.

</details>

### Q3. Which Google Cloud services does your pipeline use, and what does each one do?

**What the interviewer is checking:** that you know the role of each service, not just its name.

<details>
<summary>Model answer</summary>

Cloud Storage is the data lake: the raw bucket receives the store files, the curated bucket holds the partitioned Parquet output and the quarantined rows, and a code bucket holds the job file. Dataproc runs the PySpark job on a short-lived cluster created by a workflow template. Cloud Scheduler triggers that template every day at about 2 AM. BigQuery reads the curated files through external tables, runs the validation script, and serves the data to reporting and planning. Dataproc also sends the job logs to Cloud Logging, so they survive after the cluster is deleted.

**Likely follow-up:** "What is a GCS folder?" There are no real folders; `sales/dt=2025-03-01/` is just a prefix of object names that tools show as a folder.

</details>

### Q4. What is the difference between a transformation and an action in Spark?

**What the interviewer is checking:** lazy evaluation, the base of every Spark answer.

<details>
<summary>Model answer</summary>

A transformation, like `filter`, `withColumn`, `join` or `groupBy`, only adds a step to the plan and returns a new DataFrame; nothing runs. An action, like `show`, `count` or `write`, asks for a result, so Spark builds the DAG, optimizes the whole plan, and runs it. That laziness is what lets Catalyst push filters down and drop unused columns before reading anything.

**Likely follow-up:** "Is `df.groupBy("store_id").count()` an action?" No. It returns a new DataFrame with a count column; only `df.count()` on the DataFrame itself is an action.

</details>

## Round 2: Core questions

### Q5. Explain the Spark architecture. On your Dataproc cluster, where do the driver and the executors run?

**What the interviewer is checking:** driver, executors and cluster manager, tied to a real cluster.

<details>
<summary>Model answer</summary>

The driver runs my main program: it builds the plan, splits it into stages and tasks, and schedules them. The executors are JVM processes on the worker nodes; they run the tasks and can cache data. The cluster manager hands out the resources, and on Dataproc that is YARN. When a job is submitted to Dataproc, the driver runs on the master node by default, and YARN starts the executors on the four workers. An action creates a job, the job is cut into stages at every shuffle, and each stage runs one task per partition.

</details>

### Q6. What is a shuffle, and how did you reduce shuffles in your job?

**What the interviewer is checking:** narrow vs wide transformations and practical tuning.

<details>
<summary>Model answer</summary>

A shuffle moves rows between partitions, over the network, so that rows with the same key meet; wide transformations like `groupBy`, `join` and `distinct` need one. It is expensive because Spark writes the data to disk, sends it across the network and reads it back, and it starts a new stage. In my job, the biggest win was broadcasting the small store and product master tables: each executor gets a full copy, so the large sales data is never shuffled for those joins. I also filter early and select only the needed columns, so less data reaches the shuffles that remain, like the final aggregation.

**Likely follow-up:** "How do you see a shuffle?" In `explain()` or the Spark UI's SQL tab: each `Exchange` is a shuffle.

</details>

### Q7. How does your job handle bad rows and duplicates?

**What the interviewer is checking:** that bad data is never silently lost, and the real story behind your dedup rule.

<details>
<summary>Model answer</summary>

Bad rows are never dropped silently. Each rule writes a `reject_reason`, such as a missing quantity or amount, an unknown store, a quantity that is not positive, or a bad date, and those rows go to the quarantine path for that date. The job logs the counts, so raw rows always equal clean rows plus quarantined rows plus duplicates removed. For duplicates, I first drop exact duplicates, then keep the latest record per `sale_id`, using `row_number` over a window partitioned by `sale_id` and ordered by the file's modification time. That second rule came from a real case: validation showed one store's sales doubled for a day, because the store system had resent its file.

</details>

### Q8. How did you make the job safe to re-run?

**What the interviewer is checking:** idempotency, and whether you understand dynamic partition overwrite.

<details>
<summary>Model answer</summary>

Every run processes one business date, passed as `--run-date`; a scheduled run defaults to yesterday, and a re-run passes the date explicitly. The output is partitioned by `sale_date` and written with dynamic partition overwrite, so a run replaces only the date partitions it writes and leaves every other day untouched. I also quarantine any row whose date is not the run date, because with dynamic overwrite a stray row from another day would replace that day's whole folder. Together with keeping the latest record per `sale_id`, running the same date twice gives the same result: the job is idempotent.

**Likely follow-up:** "What does a plain `mode("overwrite")` do?" With the default static mode, it deletes every partition under the path, not just the one you re-ran.

</details>

### Q9. What does your BigQuery validation script check, and what happens when a check fails?

**What the interviewer is checking:** concrete checks, and that failures actually stop bad data.

<details>
<summary>Model answer</summary>

Each PySpark job has its own script, such as `validate_daily_sales.sql`, which runs in BigQuery after the job on external tables over the raw CSV, the quarantine files and the curated Parquet, all for one business date. It reconciles row counts (raw rows equal the sale lines in the output, plus quarantined rows, plus duplicates removed), checks that each sale is counted once, that there are no duplicate business keys and no null keys, that quantity is above zero, and that amount equals quantity times unit price within 0.01. It also reconciles the total amount with the valid raw data, checks that every expected store has data and that the date partition exists. Every result goes into `validation.check_results`, and an `ASSERT` at the end fails the script if any check failed, so the data is not used downstream until the team checks it.

**Likely follow-up:** "Why `line_count`?" The output is aggregated, so the job writes `line_count`, the number of sale lines behind each row; that lets SQL compare the output with the raw sale IDs.

</details>

### Q10. How is your Dataproc cluster created, scheduled and paid for?

**What the interviewer is checking:** workflow templates, scheduling and the ephemeral-cluster idea.

<details>
<summary>Model answer</summary>

We have no permanent cluster. A Dataproc workflow template defines a managed cluster of one master and four workers plus the PySpark job. Cloud Scheduler calls the Dataproc API every day at about 2 AM to instantiate the template; Dataproc creates the cluster, runs the job, and deletes the cluster even if the job fails. A run takes about 30 minutes, so we pay only for that half hour, and every run starts from the same clean setup. The job code itself lives in `gs://retail-code/`, where Jenkins copies it after the tests pass.

**Likely follow-up:** "Why is deleting the cluster safe?" All the data lives in Cloud Storage and BigQuery, and the logs in Cloud Logging, so nothing is stored only on the cluster.

</details>

### Q11. How do partitioning and clustering work in BigQuery, and how did you use them?

**What the interviewer is checking:** cost awareness: on-demand BigQuery bills the bytes scanned.

<details>
<summary>Model answer</summary>

Partitioning splits a table by one column, usually a date, so a query that filters on that column reads only the matching partitions. Clustering sorts the data inside each partition by up to four columns, so filters on them skip blocks. With on-demand pricing you pay per byte scanned, so both cut cost. On the reporting side, I moved reports to partitioned and clustered tables and pre-aggregated tables, removed `SELECT *`, and made sure every query filters directly on the partition column. Report queries now scan much less data, which I checked by comparing the bytes processed before and after.

**Likely follow-up:** "Does `LIMIT 10` make a query cheaper?" No. `LIMIT` cuts the rows returned, not the bytes scanned.

</details>

## Round 3: Deep dive and live tasks

### Q12. Tell me about Precision Truncate. Isn't truncation data loss?

**What the interviewer is checking:** whether you can explain a business-driven change and defend "without data loss".

<details>
<summary>Model answer</summary>

After the forecasting step, which the forecasting side owns, a Spark step called the Safety Stock merger joins the forecast quantities with the safety stock values for each store, SKU and day, about 2 to 3 million rows a day. The values had long decimals, like 4.918273645123, while planners only need 2 decimals, and the long values made files bigger and comparisons noisy. The client's rule was to truncate to 2 decimals, never round up, so I implemented decimal-safe truncation and stored the result as `DECIMAL(18,2)`. It is not data loss: no rows were lost, and every value was kept to the precision the business uses. In BigQuery I compared the old and new output for the same day: the same row count, every value within 0.01 of the original, no new nulls, and the totals compared. The output for that table became about 25% smaller, because 2-decimal values compress much better in Parquet.

</details>

### Q13. Why does `floor(x × 100) / 100` turn 1.13 into 1.12 in Spark, and how did you avoid it?

**What the interviewer is checking:** the floating-point trap, and the exact fix.

<details>
<summary>Model answer</summary>

A `double` stores 1.13 in binary, slightly below 1.13, so 1.13 × 100 becomes 112.99999999999999, and `floor` gives 112. The fix is to cast to an exact decimal type before cutting:

```python
(F.floor(F.col("safety_stock_qty").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)")
```

This keeps 1.13 as 1.13. A plain `cast("decimal(18,2)")` would not truncate at all, because a cast to a decimal type rounds half up: 4.918273645123 would become 4.92 instead of 4.91.

**Likely follow-up:** "Why `decimal(24,12)`?" The cast rounds anything beyond its scale. With `decimal(20,6)`, a forecast of 4.999999999999 would become 5.00, which breaks the never-round-up rule; `decimal(38,12)` leaves no room for the `* 100`, so Spark drops the scale back to 6 and gives 5.00 again. `decimal(24,12)` holds all 12 decimals and the multiplication, so 4.999999999999 correctly becomes 4.99.

</details>

### Q14. Live PySpark task: read `sales.csv` and `stores.csv` with explicit schemas, apply the standard cleaning rules, and return each store's total amount and its top SKU by amount, highest total first.

**What the interviewer is checking:** fluent DataFrame code: schemas, cleaning, joins, aggregation and a window function.

<details>
<summary>Model answer</summary>

I will clean first (exact duplicates out, missing values out, only known stores), then total per store, and find the top SKU with `row_number` inside each store.

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv("sample_data/sales.csv", header=True,
    schema="sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)")
stores_df = spark.read.csv("sample_data/stores.csv", header=True,
    schema="store_id INT, store_name STRING, city STRING, region STRING")

# Standard cleaning rules: exact duplicates out, missing values out, only known stores
clean_sales_df = (
    sales_df.dropDuplicates()
    .filter(F.col("qty").isNotNull() & F.col("amount").isNotNull())
    .join(F.broadcast(stores_df.select("store_id")), "store_id", "left_semi")
)

# Top SKU per store: total per store and SKU, then row_number inside each store
sku_totals_df = clean_sales_df.groupBy("store_id", "sku_id").agg(F.sum("amount").alias("sku_amount"))
best_first = Window.partitionBy("store_id").orderBy(F.col("sku_amount").desc(), F.col("sku_id"))
top_sku_df = (
    sku_totals_df.withColumn("rn", F.row_number().over(best_first))
    .filter(F.col("rn") == 1)
    .select("store_id", F.col("sku_id").alias("top_sku"), "sku_amount")
)

store_totals_df = clean_sales_df.groupBy("store_id").agg(F.sum("amount").alias("total_amount"))
store_totals_df.join(top_sku_df, "store_id").orderBy(F.col("total_amount").desc()).show()
print("clean rows:", clean_sales_df.count())
```

**Output:**

```text
+--------+------------+-------+----------+
|store_id|total_amount|top_sku|sku_amount|
+--------+------------+-------+----------+
|     103|     1590.00| SKU004|   1050.00|
|     101|     1520.00| SKU001|   1320.00|
|     102|     1380.00| SKU001|   1020.00|
+--------+------------+-------+----------+

clean rows: 9
```

`dropDuplicates()` removes the second copy of sale 7, the filter drops sale 8, and the left semi join drops sale 11 from store 999, so 9 clean rows remain and the store totals add up to 4,490.00. `sku_id` in the window ordering is a tie-breaker, so the result never changes between runs. In the real job, the rejected rows would go to quarantine with a reason instead of being filtered away.

**Likely follow-up:** "Why `left_semi`?" It keeps only sales whose store exists and adds no store columns, so there are no duplicate `store_id` columns to worry about.

</details>

### Q15. How did you bring the daily load from about 50 to about 30 minutes, and how did you measure it?

**What the interviewer is checking:** evidence-based tuning, not a list of buzzwords.

<details>
<summary>Model answer</summary>

I started in the Spark UI: the slowest stages, the largest shuffles, the task times, and the join types in the SQL tab. The joins with the master tables were sort-merge joins that shuffled the sales data, so I broadcast the small store and product tables. I made every step read less: only the needed date partitions and columns, with filters as early as possible. A Python UDF that cleaned SKU codes row by row became built-in `upper` and `trim`. A cleaned DataFrame that was computed twice is now cached, the shuffle partitions are sized for our data instead of the default 200, and I repartition before writing, so each date gets a few well-sized files. The daily load went from about 50 to about 30 minutes, with fewer failed runs and re-runs; I compared run durations and failure counts before and after.

**Likely follow-up:** "Did you just add machines?" No. The improvement came from the code and settings; the cluster stayed one master and four workers.

</details>

### Q16. In a plan you see `BroadcastHashJoin [store_id], [store_id], Inner, BuildRight` and later `Exchange hashpartitioning(store_id, 200)`. What do they tell you?

**What the interviewer is checking:** whether you can read a physical plan.

<details>
<summary>Model answer</summary>

`BroadcastHashJoin` means the join was done by broadcasting one side, and `BuildRight` says the right side, the small table, is the one copied to every executor, so the big side is not shuffled for this join. An `Exchange` is a shuffle: `hashpartitioning(store_id, 200)` means rows are redistributed by a hash of `store_id` into 200 partitions, the default `spark.sql.shuffle.partitions`, usually for a `groupBy` or a sort-merge join. I read plans from the bottom up and count the `Exchange` lines, because shuffles are usually where the time goes. With AQE on, the final plan in the SQL tab may show fewer partitions, because AQE merges small ones at runtime.

</details>

## Round 4: Scenario questions

### Q17. Yesterday's validation failed on `all_stores_present`: one store has no rows in the curated output. The planners start in two hours. What do you do?

**What the interviewer is checking:** calm troubleshooting, and that you protect the planners from bad data.

<details>
<summary>Model answer</summary>

First, the data stays held back: the failed `ASSERT` already stops it from being used downstream. Then I find out why the store is missing. I check the store's raw folder for that date to see whether its file arrived, and the quarantine for that date to see whether all its rows were rejected. On the practice data, that is exactly what happened to store 101 on 2025-03-03: its only sale line had no quantity, so it went to quarantine. I tell the stakeholders and the analytics team what I found and when they can expect the data. If the store sends a corrected or late file, I re-run that date, which is safe because the job is idempotent, and the validation must pass again. If the business confirms the store really had no valid sales, for example because it was closed, the team releases the data with that note.

</details>

### Q18. Today the daily job took 2 hours instead of 30 minutes, and one stage sat at 199 of 200 tasks for most of that time. How do you find and fix the problem?

**What the interviewer is checking:** a structured method for skew, measured before fixed.

<details>
<summary>Model answer</summary>

One task holding up a stage is the classic sign of data skew. First I compare today's input size with a normal day, to rule out simple growth. Then, in the Spark UI, I open the slow stage and compare the median and maximum task times and the shuffle read per task; if one task reads most of the data, it is skew. Next I count rows per join or grouping key to find the hot key, which is often a NULL or a default value, for example many rows arriving with an empty `store_id`. Rows like that fail validation anyway, so I send them to quarantine before the join, and for a genuinely large key I rely on a broadcast join, AQE's skew-join handling or, if needed, salting. Then I re-run the date, check that the time is back to normal and that the row counts reconcile, and add an alert on the share of rows with missing keys so it is caught early next time.

</details>

## Score yourself

| Area | Questions | Score (0, 1 or 2 per question) |
|---|---|---|
| Your projects | Q1, Q2, Q7, Q8, Q12 | ___ / 10 |
| Spark | Q4, Q5, Q6, Q13, Q14, Q16 | ___ / 12 |
| Google Cloud (GCS, Dataproc, BigQuery) | Q3, Q9, Q10, Q11, Q15 | ___ / 10 |
| Scenarios | Q17, Q18 | ___ / 4 |
| **Total** | Q1–Q18 | ___ / 36 |

0 = could not answer · 1 = partly right or unclear · 2 = clear, correct and with an example.
A total of 28 or more means you are ready for this round. Revise every "Repeat" question from the files below, then answer it out loud again.

## Quick recap

- Project stories weak? Re-read the 30-second and 2-minute answers in [Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md), [BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md), [Precision Truncate](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md) and [SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md).
- Spark internals weak? Revise [Why Spark, and Spark architecture](../06_Apache_Spark_and_PySpark/01_Why_Spark_And_Spark_Architecture.md), [RDDs, DataFrames and lazy evaluation](../06_Apache_Spark_and_PySpark/02_RDDs_DataFrames_And_Lazy_Evaluation.md) and [Partitions, shuffles, joins and caching](../06_Apache_Spark_and_PySpark/06_Partitions_Shuffles_Joins_And_Caching.md).
- Live PySpark slow? Repeat problems 7 to 14 in [PySpark coding practice](../06_Apache_Spark_and_PySpark/08_PySpark_Coding_Practice.md) and revise [Window functions, UDFs and Spark SQL](../06_Apache_Spark_and_PySpark/05_Window_Functions_UDFs_And_Spark_SQL.md).
- Tuning and scenarios weak? Revise [Performance tuning and troubleshooting](../06_Apache_Spark_and_PySpark/07_Performance_Tuning_And_Troubleshooting.md).
- Google Cloud weak? Revise [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md), [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md) and [BigQuery SQL, validation and connectors](../07_Google_Cloud_GCS_Dataproc_BigQuery/05_BigQuery_SQL_Validation_And_Connectors.md), then draw the [end-to-end pipeline](../07_Google_Cloud_GCS_Dataproc_BigQuery/06_End_To_End_Pipeline_On_GCP.md) from memory.

---
⬅️ Previous: [Mock interview 1: Python, SQL, DBMS and OS](02_Mock_Interview_1_Python_SQL_DBMS.md) · 🏠 [Group home](README.md) · ➡️ Next: [Mock interview 3: streaming, AI, Java and tools](04_Mock_Interview_3_Streaming_AI_Java_Tools.md)
