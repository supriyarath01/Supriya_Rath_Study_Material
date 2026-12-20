# Project: SQL and PySpark Optimization

> **Group:** 13 · Your Projects Explained · **Lesson 6 of 8** · **Study time:** about 30 minutes
>
> **You will learn:**
> - how to explain your optimization work in 30 seconds and in 2 minutes
> - five before-and-after optimizations in PySpark and BigQuery, with code
> - how you measured the improvements with the Spark UI and BigQuery's bytes processed
> - answers to 10 follow-up questions on performance

## 1. The project in one line

A set of PySpark and SQL optimizations on the daily data loads for aggregation and reporting, which cut the daily load from about 50 to about 30 minutes, reduced failed runs and re-runs, and made report queries scan much less data.

## 2. Your 30-second answer

> "I optimized our daily PySpark loads and the SQL behind our reports. In Spark, I broadcast the small store and product tables, filtered early and read only the columns and dates we needed, replaced Python UDFs with built-in functions, cached a DataFrame that several steps reuse, tuned the shuffle partitions, and repartitioned before writing to avoid small files. In BigQuery, I moved reports to partitioned and clustered tables, removed SELECT *, filtered on the partition column and used pre-aggregated tables. The daily load went from about 50 minutes to about 30, with fewer failed runs and re-runs."

## 3. Your 2-minute answer

> "Our daily load feeds replenishment planning, so it has to finish early and reliably. It took about 50 minutes and sometimes failed, which meant re-runs.
>
> I used the Spark UI to find where the time went. Most of it was in shuffles and in repeated work. First, the joins with the store and product master tables were shuffling the large sales data, so I broadcast the small tables. Second, I made every step read less: only the needed date partitions and only the needed columns, with filters as early as possible. Third, a Python UDF was cleaning a text column row by row; I replaced it with built-in functions, which run inside Spark's engine. Fourth, a cleaned DataFrame was being computed twice, so I cached it, and I tuned spark.sql.shuffle.partitions to fit our data instead of the default 200. Finally, I repartitioned before writing, so each day's output is a few well-sized files instead of many small ones.
>
> On the reporting side in BigQuery, I created partitioned and clustered reporting tables and pre-aggregated tables, removed SELECT *, and made sure queries filter on the partition column.
>
> The result: the daily load went from about 50 minutes to about 30, with fewer failed runs and re-runs, and the report queries scan much less data."

## 4. Business context

Planners make replenishment decisions early in the morning, so every minute of the daily load matters, and a failed run is worse than a slow one: it needs a re-run, and the data arrives late. Reports also run every day on growing history, and BigQuery charges on-demand queries by the bytes they scan. So the goals were faster and more reliable loads, and cheaper report queries.

The Spark concepts behind this project are taught in [Partitions, shuffles, joins and caching](../06_Apache_Spark_and_PySpark/06_Partitions_Shuffles_Joins_And_Caching.md) and [Performance tuning and troubleshooting](../06_Apache_Spark_and_PySpark/07_Performance_Tuning_And_Troubleshooting.md); the BigQuery ones in [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md).

## 5. Architecture

The diagram below shows where each optimization sits in the daily flow.

```mermaid
flowchart LR
    A["Read<br/>only the needed folders<br/>and columns"] --> B["Cleanse<br/>built-in functions"]
    B --> C["Join masters<br/>broadcast"]
    C --> D["Aggregate<br/>tuned shuffle partitions"]
    D --> E["Write<br/>repartition, fewer files"]
    E --> F["BigQuery reports<br/>partitioned, clustered,<br/>pre-aggregated"]
    B -.->|"cached and reused"| D
```

## 6. What you built, step by step

1. **Measured first:** found the slowest stages, the biggest shuffles and the join types in the Spark UI.
2. **Broadcast joins** for the small store and product tables.
3. **Read less:** partition pruning on the date, only the needed columns, filters as early as possible.
4. **Built-in functions** instead of Python UDFs.
5. **Spark tuning:** cache the reused DataFrame, size `spark.sql.shuffle.partitions` for the data, and repartition before writing.
6. **BigQuery:** partitioned and clustered reporting tables, pre-aggregated tables, no `SELECT *`, filters on the partition column.
7. **Measured again** and compared run times, failures and bytes scanned.

## 7. Code walkthrough: five before-and-after stories

### Story 1: broadcast the small master tables

**Before:** a normal join. With millions of sales rows, Spark may choose a sort-merge join, which shuffles both sides across the network.

```python
daily_df = (clean_sales_df
    .join(stores_df, "store_id")
    .join(products_df, "sku_id"))
```

**After:** the small tables are broadcast, so every executor gets its own copy, and the big sales data never moves for the join.

```python
daily_df = (clean_sales_df
    .join(F.broadcast(stores_df.select("store_id", "region")), "store_id")
    .join(F.broadcast(products_df.select("sku_id", "category")), "sku_id"))
```

> 💡 **Analogy:** A broadcast join is like giving every cook a photocopy of a small recipe card, instead of making them walk to one shared copy.

Spark broadcasts tables smaller than `spark.sql.autoBroadcastJoinThreshold` (10 MB by default) by itself when it knows their size. The explicit `F.broadcast()` makes the choice certain, and selecting only the needed columns keeps the copy small.

### Story 2: read less data

**Before:** a reporting aggregation read the whole curated history, joined it, and filtered at the end.

```python
history_df = spark.read.parquet("gs://retail-curated-data/daily_store_sku_sales/")
recent_df = (history_df
    .join(stores_df, "store_id")
    .where(F.col("sale_date") >= "2025-02-01"))
```

**After:** the date filter comes first, so Spark reads only the matching `sale_date=` folders (**partition pruning**), and the select keeps only the needed columns, which Parquet can skip on disk (**column pruning**).

```python
recent_df = (spark.read.parquet("gs://retail-curated-data/daily_store_sku_sales/")
    .where(F.col("sale_date") >= "2025-02-01")                                  # partition pruning
    .select("sale_date", "store_id", "sku_id", "total_qty", "total_amount")      # column pruning
    .join(F.broadcast(stores_df.select("store_id", "region")), "store_id"))
```

Spark's optimizer often moves simple filters earlier by itself, but not past every kind of step, such as a Python UDF. Writing filters early makes the plan predictable.

### Story 3: built-in functions instead of a Python UDF

**Before:** a Python UDF cleaned the SKU codes. Every row travels from the JVM to a Python worker and back, and the optimizer cannot see inside the function.

```python
@F.udf("string")
def clean_sku(sku):
    return sku.strip().upper() if sku else None

sales_df = sales_df.withColumn("sku_id", clean_sku(F.col("sku_id")))
```

**After:** the same logic with built-in functions, which run inside Spark's engine.

```python
sales_df = sales_df.withColumn("sku_id", F.upper(F.trim(F.col("sku_id"))))
```

On the practice data, both versions give identical rows (`exceptAll` between them returns 0 rows), so the change is safe as well as faster.

### Story 4: cache the reused DataFrame, tune shuffles, write fewer files

**Before:** the cleaned data was computed twice (once for the output, once for the counts), the aggregation used the default 200 shuffle partitions, and the write produced one small file per task.

```python
clean_sales_df = deduplicate(valid_df)
daily_df = build_daily_sales(clean_sales_df, stores_df, products_df)
daily_df.write.mode("overwrite").partitionBy("sale_date").parquet(out_path)
print(clean_sales_df.count())   # recomputes the whole cleaning again
```

**After:**

```python
spark.conf.set("spark.sql.shuffle.partitions", "64")   # example value, sized to one day of data
clean_sales_df = deduplicate(valid_df).cache()          # reused below: compute it once
daily_df = build_daily_sales(clean_sales_df, stores_df, products_df)
daily_df.repartition(8).write.mode("overwrite").partitionBy("sale_date").parquet(out_path)
print(clean_sales_df.count())                           # served from the cache
clean_sales_df.unpersist()                              # free the memory when done
```

With Adaptive Query Execution (on by default since Spark 3.2), Spark also merges small shuffle partitions by itself, but a sensible starting value still helps. `repartition(8)` before the write gives each date folder a few well-sized files instead of many tiny ones.

### Story 5: cheaper BigQuery report queries

**Before:** a monthly report selected every column, and wrapped the partition column in a function, which stops BigQuery from pruning partitions.

```sql
SELECT *
FROM `retail-project.curated.daily_store_sku_sales`
WHERE FORMAT_DATE('%Y-%m', sale_date) = '2025-03';
```

**After:** a pre-aggregated reporting table, partitioned by date and clustered by store, and a query that reads only the needed columns and filters directly on the partition column (BigQuery):

```sql
CREATE TABLE IF NOT EXISTS `retail-project.curated.store_daily_sales`
PARTITION BY sale_date
CLUSTER BY store_id
AS
SELECT sale_date, store_id, region, SUM(total_qty) AS total_qty, SUM(total_amount) AS total_amount
FROM `retail-project.curated.daily_store_sku_sales`
WHERE sale_date >= '2025-03-01'   -- the curated table requires a filter on its partition column
GROUP BY sale_date, store_id, region;

SELECT store_id, SUM(total_amount) AS total_sales
FROM `retail-project.curated.store_daily_sales`
WHERE sale_date BETWEEN '2025-03-01' AND '2025-03-31'
GROUP BY store_id
ORDER BY store_id;
```

**Output (the same query on the practice data):**

| store_id | total_sales |
|---|---|
| 101 | 1520.00 |
| 102 | 1380.00 |
| 103 | 1590.00 |

On the practice data, the pre-aggregated table has 8 store-day rows instead of 9 store-SKU-day rows; on a real chain with thousands of SKUs, the difference is huge. Remember that `LIMIT` does not reduce the bytes BigQuery scans; only fewer columns, partition filters and smaller tables do.

### How you measured

- **Spark UI:** the duration of each job and stage, the shuffle read and write sizes, the task times (to spot skew), and the SQL tab, which shows whether a join is a `BroadcastHashJoin` or a `SortMergeJoin`.
- **Run history:** the duration of each daily run, and how often runs failed and had to be re-run, before and after.
- **BigQuery:** the "bytes processed" of each report query, shown in the job details and by a dry run, compared before and after.

> 🎯 **Interview tip:** Always say how you measured. "I made it faster" is weak; "I found the biggest shuffle stages in the Spark UI, fixed them, and the daily run went from about 50 to about 30 minutes" is strong.

## 8. Challenges and how you solved them

- **Finding the real bottleneck.** Guessing wastes time, so every change started from the Spark UI: the slowest stages and the largest shuffles.
- **Changing logic safely.** Replacing a UDF or moving a filter must not change results, so outputs were compared before and after, and the validation scripts had to pass.
- **One setting does not fit every day.** Data volumes vary, so shuffle partitions were sized for normal days, with AQE adjusting the rest.

## 9. Impact

- The daily load went from about 50 minutes to about 30 minutes.
- Fewer failed runs and fewer re-runs, so data reached planners on time more often.
- Report queries scan much less data, which makes them faster and cheaper.

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

## 10. Follow-up questions and answers

### Q1. How did you bring the daily load from about 50 to about 30 minutes?

By removing wasted work: broadcast joins for the small tables, reading only the needed dates and columns, built-in functions instead of Python UDFs, caching the DataFrame used twice, sizing the shuffle partitions, and repartitioning before writing. No single change did it all; together they cut about 20 minutes.

### Q2. How did you find what was slow?

In the Spark UI. I looked for the stages that took longest and had the largest shuffle read and write, checked the task times for skew, and used the SQL tab to see the join strategy. That showed the sort-merge joins with the master tables and the recomputed cleaning step.

### Q3. When does a broadcast join help, and when is it risky?

It helps when one side is small, like our store and product tables: the small table is copied to every executor, and the big table is not shuffled. It is risky when the "small" table is actually large, because every executor must hold a full copy, which can cause out-of-memory errors.

### Q4. Why are Python UDFs slow?

Each row must be serialized, sent from the JVM to a Python worker, processed, and sent back. The optimizer also cannot see inside a UDF, so it cannot optimize around it. Built-in functions run inside the JVM and are fully optimized, so I use them whenever the logic allows.

### Q5. What does `spark.sql.shuffle.partitions` control, and how do you choose it?

It sets how many partitions Spark creates after a shuffle, such as a join or a group by; the default is 200. Too many means many tiny tasks and small files; too few means huge tasks that spill or fail. I size it to the data volume, and AQE merges small partitions on top of that.

### Q6. When should you cache, and when not?

Cache a DataFrame that is expensive to compute and used more than once, like our cleaned sales used for both the output and the counts. Do not cache something used only once, or something too large for memory, and always unpersist it when done.

### Q7. Why repartition before writing?

The number of in-memory partitions decides the number of output files. Without control, a write can produce hundreds of tiny files per day, which slows every later read. Repartitioning before the write gives a few well-sized files per date folder.

### Q8. How did you make the BigQuery reports cheaper?

I created partitioned and clustered reporting tables and pre-aggregated tables, so reports read small, organized tables. I removed `SELECT *`, so BigQuery reads only the needed columns, and made sure every query filters directly on the partition column, so only the needed days are scanned.

### Q9. How did you measure the BigQuery improvement?

By the bytes processed of each report query, which BigQuery shows in the job details and in a dry run before running. With on-demand pricing, fewer bytes means lower cost and usually faster queries. I compared the same reports before and after the change.

### Q10. Why did the changes also make the loads more reliable?

Smaller shuffles and no repeated computation mean less memory pressure on the executors, which is a common cause of failed Spark runs. Fewer small files also make reads lighter. So the same changes that made runs faster also meant fewer failed runs and fewer re-runs.

## 11. Traps to avoid

- **Listing techniques without evidence.** Tie each change to what you saw in the Spark UI or in bytes processed.
- **Saying "I increased the cluster size".** The improvement came from better code and settings, not more machines.
- **Claiming `LIMIT` makes BigQuery cheaper.** It does not reduce the bytes scanned.
- **Broadcasting a large table.** Say you broadcast only small master tables.
- **Inventing extra numbers.** The facts are about 50 to about 30 minutes, fewer failed runs and re-runs, and much less data scanned by reports.

## Quick recap

- Measure first: Spark UI stages, shuffles, task times and join types; BigQuery bytes processed.
- Broadcast small master tables so the large data is not shuffled.
- Read less: partition pruning on the date, column pruning, early filters.
- Prefer built-in functions to Python UDFs.
- Cache reused DataFrames, size shuffle partitions, and repartition before writing.
- In BigQuery: partitioned and clustered tables, pre-aggregation, no `SELECT *`, partition filters.
- Result: about 50 to about 30 minutes, fewer failed runs, much less data scanned.

## Check yourself

**1. Name three Spark changes that cut the daily load time, and say why each helps.**

<details>
<summary>Show answer</summary>

Broadcast joins (no shuffle of the big table), built-in functions instead of Python UDFs (no row-by-row trips to Python), and caching the reused DataFrame (no recomputation). Reading only the needed dates and columns, and repartitioning before writing, are also good answers.

</details>

**2. Why does `WHERE FORMAT_DATE('%Y-%m', sale_date) = '2025-03'` scan more data than `WHERE sale_date BETWEEN '2025-03-01' AND '2025-03-31'`?**

<details>
<summary>Show answer</summary>

Wrapping the partition column in a function stops BigQuery from pruning partitions, so it scans every day. A direct range filter on the partition column lets it read only March's partitions.

</details>

**3. Where in the Spark UI do you see whether a join was broadcast?**

<details>
<summary>Show answer</summary>

In the SQL tab, in the query's plan: a broadcast join shows as `BroadcastHashJoin` (with a `BroadcastExchange`), while a shuffled join shows as `SortMergeJoin`.

</details>

**4. When should you not cache a DataFrame?**

<details>
<summary>Show answer</summary>

When it is used only once, when it is too large to fit in memory, or when it is cheap to recompute. Caching then only wastes memory.

</details>

---
⬅️ Previous: [Project: ActiveMQ message bridge](05_Project_ActiveMQ_Message_Bridge.md) · 🏠 [Group home](README.md) · ➡️ Next: [Project: AI analytics agent](07_Project_AI_Analytics_Agent.md)
