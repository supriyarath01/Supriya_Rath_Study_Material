# Performance Tuning and Troubleshooting

> **Group:** 06 · Apache Spark and PySpark · **Lesson 7 of 7** · **Study time:** about 45 minutes
>
> **You will learn:**
> - a checklist of the tuning moves that matter most
> - how to spot and fix data skew, and what Adaptive Query Execution (AQE) does for you
> - the basics of executor sizing, and how to pass settings with `spark-submit`
> - how to read the Spark UI and fix the most common errors
> - a step-by-step method for answering "my job became slow"

## 1. The big picture, in plain words

A slow Spark job is almost always doing one of three things: reading or moving **too much data**, spreading the work **unevenly**, or running **short of memory**. Tuning means fixing those three. The golden rule is to measure first: find the slow part in the Spark UI, change one thing, and measure again.

> 💡 **Analogy:** Tuning is like a doctor's visit. The doctor checks the symptoms and runs tests before prescribing anything. Changing random Spark settings without looking at the Spark UI is like taking random medicine.

## 2. The tuning checklist

These moves solve most performance problems. Learn them as a list; interviewers often ask "How do you optimize a Spark job?"

| Move | Why it helps | How |
|---|---|---|
| **Filter early, select only needed columns** | Less data flows through every later step | Put `filter` and `select` before joins and aggregations |
| **Use Parquet, with partition pruning and predicate pushdown** | Spark reads only the folders, columns and row groups it needs | Store curated data as Parquet partitioned by date; filter on the date |
| **Avoid Python UDFs** | No row-by-row trips between the JVM and Python | Use built-in functions (`when`, `round`, `regexp_replace`...) |
| **Broadcast small tables** | Removes the shuffle from a join | `F.broadcast(stores_df)` |
| **Right number of shuffle partitions** | No tiny tasks and no giant tasks | Tune `spark.sql.shuffle.partitions`; keep AQE on |
| **Never `collect()` or `toPandas()` big data** | The driver is one machine with limited memory | Write results to storage; use `show()` or `take(n)` to look |
| **Cache only reused DataFrames** | Avoids recomputing, without wasting memory | `cache()` before reuse, `unpersist()` after |
| **Compact small files** | Fewer files to list and open | Repartition before writing; merge small files |

Most of these were explained in earlier lessons: Parquet and pruning in [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md), UDFs in [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md), and broadcasting, shuffle partitions and caching in [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md).

## 3. Data skew

**Data skew** means the data is spread unevenly across partitions: a few partitions hold far more rows than the rest. Because a stage finishes only when its slowest task finishes, one overloaded task holds up the whole job.

> 💡 **Analogy:** One teacher gets 500 exam papers while the others get 20 each. Everyone waits for the slow one.

**Symptoms:**

- A stage stays at 199 of 200 tasks for a long time.
- In the Spark UI, the **maximum** task duration is far above the **median** (for example 25 minutes vs 20 seconds).
- One task reads far more shuffle data than the others, or spills to disk, or runs out of memory.

**Causes:** a "hot" key that owns most rows (one very large store), many `NULL` keys (all nulls hash to the same partition), or a default value such as `UNKNOWN` used for missing keys.

**Detection** is simple: count rows per key. Let's build 100,000 synthetic sales rows where 9 out of every 10 belong to store 101:

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()
stores_df = spark.read.csv(
    "sample_data/stores.csv", header=True,
    schema="store_id INT, store_name STRING, city STRING, region STRING",
)
# 100,000 synthetic sales rows: 9 out of every 10 belong to store 101
skewed_df = spark.range(100000).select(
    F.when(F.col("id") % 10 < 9, F.lit(101))
     .otherwise(F.lit(102) + F.floor(F.col("id") / 10) % 2)
     .alias("store_id"),
    F.lit(1).alias("qty"),
)
skewed_df.groupBy("store_id").count().orderBy(F.col("count").desc(), "store_id").show()
```

**Output:**

```text
+--------+-----+
|store_id|count|
+--------+-----+
|     101|90000|
|     102| 5000|
|     103| 5000|
+--------+-----+
```

In a sort-merge join on `store_id`, every row of store 101 goes to the same partition, so one task would do 90% of the work.

**Fixes, from simplest to most manual:**

1. **Broadcast the small side.** If the other table is small, a broadcast join needs no shuffle, so the skew does not matter.
2. **Let AQE split skewed partitions** (section 4). For sort-merge joins, Spark detects oversized partitions and splits them automatically.
3. **Handle bad keys separately.** Rows with `NULL` or `UNKNOWN` keys usually fail validation anyway, so send them to quarantine before the join.
4. **Salting.** Add a random number (the **salt**) to the hot key, so its rows spread over several partitions. The other table must then contain every salt value for each key:

```python
N = 8  # number of salt values
salted_sales_df = skewed_df.withColumn("salt", (F.rand(seed=7) * N).cast("int"))
salted_stores_df = stores_df.withColumn("salt", F.explode(F.array([F.lit(i) for i in range(N)])))

joined_df = salted_sales_df.join(salted_stores_df, on=["store_id", "salt"]).drop("salt")
print("store rows after explode:", salted_stores_df.count())
print("rows after salted join:", joined_df.count())
joined_df.groupBy("region").agg(F.sum("qty").alias("units")).orderBy("region").show()
```

**Output:**

```text
store rows after explode: 24
rows after salted join: 100000
+------+-----+
|region|units|
+------+-----+
|  East| 5000|
|  West|95000|
+------+-----+
```

The store table grew from 3 to 24 rows (3 stores × 8 salts), and store 101's rows are now joined in 8 smaller groups instead of one. The result is unchanged: all 100,000 rows, the same totals. Salting costs extra work, so use it only when the simpler fixes are not enough.

## 4. Adaptive Query Execution (AQE)

**Adaptive Query Execution (AQE)** re-plans a query while it runs, using the real sizes of the data after each shuffle. It is on by default since Spark 3.2. It does three things:

1. **Coalesces shuffle partitions:** merges many small partitions into fewer, right-sized ones (you saw 200 become 1 in lesson 6).
2. **Switches join strategy:** turns a sort-merge join into a broadcast join if one side turns out to be small.
3. **Splits skewed partitions** in sort-merge joins.

| Setting | Default | Meaning |
|---|---|---|
| `spark.sql.adaptive.enabled` | `true` | AQE on or off |
| `spark.sql.adaptive.coalescePartitions.enabled` | `true` | Merge small shuffle partitions |
| `spark.sql.adaptive.advisoryPartitionSizeInBytes` | 64 MB | The target size when merging or splitting |
| `spark.sql.adaptive.skewJoin.enabled` | `true` | Split skewed join partitions |
| `spark.sql.adaptive.skewJoin.skewedPartitionFactor` | 5 | A partition is skewed if it is 5 times the median... |
| `spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes` | 256 MB | ...and also larger than 256 MB |

In `explain()`, AQE shows up as `AdaptiveSparkPlan isFinalPlan=false`. After the query runs, the SQL tab of the Spark UI shows the final plan that AQE chose.

> 📌 **Remember:** AQE = coalesce small partitions + switch to broadcast at runtime + split skewed join partitions. It is on by default since Spark 3.2, so keep it on.

## 5. Executor sizing and `spark-submit`

Each **executor** is a JVM process with some cores and some memory. Its memory has two parts:

- **Executor memory** (`spark.executor.memory`): the JVM heap, used for processing and caching.
- **Memory overhead** (`spark.executor.memoryOverhead`): memory outside the heap, for the JVM itself, network buffers and, in PySpark, the Python worker processes. The default is 10% of the executor memory, with a minimum of 384 MB.

A classic worked example: a worker node has 16 virtual CPUs and 64 GB of memory.

1. Leave 1 core and some memory for the operating system and the cluster's own services: 15 cores and about 56 GB remain.
2. Use about **5 cores per executor** (a common guideline: enough to share work, not so many that tasks fight over disk and network): 15 ÷ 5 = **3 executors** per node.
3. Memory per executor: 56 GB ÷ 3 ≈ 18 GB, split into about **16 GB** of executor memory plus about **2 GB** of overhead.

**Dynamic allocation** (`spark.dynamicAllocation.enabled`) lets Spark add executors when there is a backlog of tasks and release them when they sit idle. Dataproc turns it on by default.

You pass these settings when you submit the job. With plain `spark-submit` on a YARN cluster (syntax only):

```bash
spark-submit \
  --master yarn \
  --deploy-mode cluster \
  --num-executors 6 \
  --executor-cores 5 \
  --executor-memory 16g \
  --conf spark.executor.memoryOverhead=2g \
  --driver-memory 4g \
  --conf spark.sql.shuffle.partitions=400 \
  --py-files jobs_lib.zip \
  daily_sales_job.py --run-date=2025-03-01
```

Everything after the script name is passed to your script as its own arguments. On Dataproc, the same settings go into `--properties` of `gcloud dataproc jobs submit pyspark` (see [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md)).

## 6. A tour of the Spark UI

The **Spark UI** is a web page that shows everything your application is doing. While a job runs locally, open `http://localhost:4040`. After an application ends, the **Spark History Server** shows the same pages. On Dataproc, you open both through the **Component Gateway** links in the Google Cloud console.

| Tab | What it shows | What to look for |
|---|---|---|
| **Jobs** | One row per job (one per action) | Which job is slow; failed jobs |
| **Stages** | The stages of each job, with shuffle read and write sizes | The slowest stage; huge shuffle sizes |
| **Tasks** (inside a stage) | Summary metrics: min, median and max duration, input, shuffle read, spill, GC time | Max far above median = skew; any **spill** = memory pressure |
| **Storage** | Cached DataFrames and how much is in memory or on disk | Caches you forgot to unpersist; partial caching |
| **Environment** | All Spark settings in effect | Check that your settings were actually applied |
| **Executors** | Each executor's memory, cores, task counts, failures | Lost executors; very high GC time |
| **SQL / DataFrame** | Each query's plan as a diagram, with row counts per step | Which join strategy ran; where rows explode |

**Spill** means Spark ran out of execution memory and wrote temporary data to disk; some spill is normal, a lot of it slows the stage. **GC time** is the time the JVM spends on garbage collection (cleaning unused memory); high GC time means memory pressure.

> 🎯 **Interview tip:** When asked "How do you debug a slow Spark job?", start with the Spark UI: "I find the slowest stage, then compare the median and maximum task times. If the maximum is much higher, it is skew. If there is a lot of spill, it is memory. Then I check the SQL tab to see which join strategy actually ran."

## 7. Common errors and how to fix them

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `java.lang.OutOfMemoryError: Java heap space` on the **driver**, often after `collect()` or `toPandas()` | All the data was pulled to one machine | Do not collect big data; write it out, or use `take(n)`. Do not broadcast big tables |
| **Executor** out of memory, `ExecutorLostFailure` | Partitions too big, skew, or too many cores per executor | More partitions, fix skew, more executor memory |
| `Container killed by YARN for exceeding memory limits ... Consider boosting spark.executor.memoryOverhead` | Memory **outside** the heap ran out (often Python workers in PySpark) | Raise `spark.executor.memoryOverhead`; avoid Python UDFs |
| Job slow to start; thousands of tiny tasks | Too many small input files | Compact the files; repartition before writing |
| `PicklingError: Could not serialize object` | A UDF uses something that cannot be sent to executors, such as the SparkSession | Use only plain values inside UDFs; never use `spark` inside a UDF |
| `Py4JJavaError: An error occurred while calling ...` | A Java-side error, wrapped for Python | Scroll down to the `Caused by:` lines for the real reason |
| `AnalysisException: [UNRESOLVED_COLUMN...]` | A misspelled or missing column | Check the name; the message suggests close matches |

Here is what two of these look like in PySpark 4.3:

**Example output (the wording differs slightly between versions):**

```text
AnalysisException: [UNRESOLVED_COLUMN.WITH_SUGGESTION] A column, variable, or function parameter with name `store_nme` cannot be resolved. Did you mean one of the following? [`store_name`, `store_id`, `region`, `city`].

PicklingError: Could not serialize object: PySparkRuntimeError: [CONTEXT_ONLY_VALID_ON_DRIVER] It appears that you are attempting to reference SparkContext from a broadcast variable, action, or transformation. SparkContext can only be used on the driver, not in code that runs on workers.
```

> ⚠️ **Common mistake:** Fixing every memory error by raising memory. More memory hides the problem and costs money. First ask why the memory ran out: a `collect()`, a skewed key, a big broadcast or a Python UDF. Fix the cause, then size the memory.

## 8. "My job became slow": a step-by-step method

Suppose a daily job that normally takes 30 minutes took 2 hours today. Work through it like this. The diagram shows the decision path.

```mermaid
flowchart TD
    A["Job slower than usual"] --> B{"Input much bigger?"}
    B -->|"yes"| C["Scale the cluster or<br/>raise shuffle partitions"]
    B -->|"no"| D{"One stage much slower?"}
    D -->|"yes"| E{"Max task far<br/>above median?"}
    E -->|"yes"| F["Skew: broadcast, AQE,<br/>or salting"]
    E -->|"no"| G["Check spill, plan changes<br/>and small files"]
    D -->|"no"| H["Check the cluster:<br/>lost or fewer executors"]
```

1. **Check the input.** Compare today's input size and file count with a normal day. Ten times more files may mean the source started sending many small files.
2. **Find the slow stage.** In the Jobs and Stages tabs, compare today's stage times with a normal run.
3. **Look inside that stage.** Here, the median task took 20 seconds but one task took 80 minutes and read most of the shuffle data: that is skew.
4. **Find the skewed key.** Count rows per join key. Suppose a change in a source system sent half of today's rows with `store_id` empty, so all those `NULL` keys landed in one partition.
5. **Fix the cause.** Rows without a store fail validation anyway, so send them to quarantine **before** the join. Tell the source team, too.
6. **Re-run and verify.** Re-run the date (safe, because the job is idempotent), confirm the time is back to normal, and reconcile the row counts.
7. **Prevent it next time.** Add a check that alerts when the share of rows with missing keys jumps.

The same method answers a common interview prompt: "Walk me through how you would troubleshoot a slow Spark job."

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

The optimizations in your Fairway Stores pipeline map to the checklist: broadcast joins for the small store and product tables, filtering early and selecting only the needed columns, partition pruning on the date, replacing Python UDFs with built-in functions, repartitioning before writing to avoid small files, caching a DataFrame reused by several aggregations, and tuning `spark.sql.shuffle.partitions`. The daily load went from about 50 minutes to about 30 minutes, with fewer failed runs and re-runs. That last part is the "reliability" in your CV line. The full story is in [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md).

## Quick recap

- Slow jobs read or move too much data, spread work unevenly, or run short of memory; measure in the Spark UI before changing anything.
- The checklist: filter early, select needed columns, Parquet with pruning, no Python UDFs, broadcast small tables, right shuffle partitions, no big `collect()`, cache only reused data, compact small files.
- Skew shows up as one task far slower than the median; fix it with a broadcast, AQE skew join, quarantining bad keys, or salting.
- AQE (on by default since Spark 3.2) coalesces partitions, switches to broadcast joins, and splits skewed partitions at runtime.
- Executors have cores, heap memory and memory overhead; about 5 cores per executor is a common guideline.
- The Spark UI's Stages and SQL tabs reveal skew, spill and the join strategy that actually ran.
- "Container killed by YARN" means memory outside the heap ran out: raise `spark.executor.memoryOverhead` and avoid Python UDFs.

## Check yourself

**1. Name five items from the Spark tuning checklist.**

<details>
<summary>Show answer</summary>

Any five of: filter early and select only needed columns; use Parquet with partition pruning and predicate pushdown; avoid Python UDFs; broadcast small tables; set the right number of shuffle partitions; avoid `collect()` and `toPandas()` on big data; cache only reused DataFrames; compact small files.

</details>

**2. A stage has 200 tasks. The median task takes 15 seconds, but one task takes 20 minutes. What is the likely problem, and what are your options?**

<details>
<summary>Show answer</summary>

Data skew: one key owns most of the rows, so one task does most of the work. Options: broadcast the smaller table, rely on AQE's skew join handling, quarantine `NULL` or junk keys before the join, or salt the hot key.

</details>

**3. What three things does AQE do?**

<details>
<summary>Show answer</summary>

It merges small shuffle partitions, switches a sort-merge join to a broadcast join when one side turns out to be small, and splits skewed partitions in sort-merge joins, all at runtime.

</details>

**4. Your PySpark job fails with "Container killed by YARN for exceeding memory limits". What does it mean, and what do you change?**

<details>
<summary>Show answer</summary>

The executor used more memory outside the JVM heap than YARN allowed, often because of Python worker processes. Raise `spark.executor.memoryOverhead`, and remove Python UDFs where a built-in function can do the job.

</details>

**5. Why does `toPandas()` on a 50 GB DataFrame crash the job?**

<details>
<summary>Show answer</summary>

`toPandas()` pulls every row to the driver, which is a single machine with limited memory, so the driver runs out of memory. Keep big data distributed: aggregate it first, write it to storage, or look at a sample with `take(n)`.

</details>

---
⬅️ Previous: [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md) · 🏠 [Group home](README.md) · ➡️ Next: [PySpark coding practice](08_PySpark_Coding_Practice.md)
