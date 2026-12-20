# Partitions, Shuffles, Joins and Caching

> **Group:** 06 · Apache Spark and PySpark · **Lesson 6 of 7** · **Study time:** about 45 minutes
>
> **You will learn:**
> - how Spark decides the number of partitions when it reads data and after a shuffle
> - the difference between `repartition` and `coalesce`, and between in-memory partitions and `partitionBy` folders
> - the three main join strategies, and how to make Spark broadcast a small table
> - when to cache or persist a DataFrame, which storage level to pick, and what a checkpoint is

## 1. The big picture, in plain words

Spark's speed depends on four things you control: how the data is split into **partitions** (slices of data that one task processes), how often data is **shuffled** (moved between executors over the network), how **joins** are executed, and whether reused results are **cached** (kept in memory). This lesson covers all four. Most of the tuning you did in your project comes from here.

> 💡 **Analogy:** A partition is a pile of exam papers given to one teacher to check. More teachers and more piles = faster. But piles that are too small waste time on handing them out, and one giant pile makes everyone wait for one teacher.

Let's set up the data for this lesson:

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv(
    "sample_data/sales.csv", header=True,
    schema="sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)",
)
stores_df = spark.read.csv(
    "sample_data/stores.csv", header=True,
    schema="store_id INT, store_name STRING, city STRING, region STRING",
)
print("partitions after read:", sales_df.rdd.getNumPartitions())
print("maxPartitionBytes:", spark.conf.get("spark.sql.files.maxPartitionBytes"))
print("shuffle partitions:", spark.conf.get("spark.sql.shuffle.partitions"))
```

**Output:**

```text
partitions after read: 1
maxPartitionBytes: 134217728b
shuffle partitions: 200
```

## 2. Partitions when Spark reads files

When Spark reads files, it cuts them into pieces of at most **`spark.sql.files.maxPartitionBytes`**, which is **128 MB by default** (134,217,728 bytes, as printed above). Each piece becomes one partition, and one task reads it.

- A 2 GB splittable file becomes **at least 16 partitions** (2,048 MB ÷ 128 MB). Spark may cut smaller pieces so that every core gets work.
- Many tiny files are packed together, several per partition, up to the same limit.
- A **gzip** CSV file cannot be split, so it always becomes one partition, however big it is.
- Our practice file is a few hundred bytes, so it fits in **1 partition**.

A common rule of thumb: aim for partitions of roughly 100 to 200 MB, and at least 2 to 3 times as many partitions as the total number of cores, so no core sits idle.

## 3. Partitions after a shuffle

After a wide transformation such as `groupBy` or `join`, the number of partitions is set by **`spark.sql.shuffle.partitions`**, which is **200 by default**. On big data, 200 may be too few (huge partitions that spill to disk); on small data, 200 is far too many (hundreds of tiny tasks).

Since Spark 3.2, **Adaptive Query Execution (AQE)** is on by default. It looks at the real data size after each shuffle and merges small partitions. Let's see it:

```python
totals_df = sales_df.groupBy("store_id").agg(F.sum("amount").alias("total_amount"))
print("after groupBy, AQE on:", totals_df.rdd.getNumPartitions())

spark.conf.set("spark.sql.adaptive.enabled", "false")   # only for this demo
totals_df = sales_df.groupBy("store_id").agg(F.sum("amount").alias("total_amount"))
print("after groupBy, AQE off:", totals_df.rdd.getNumPartitions())
spark.conf.set("spark.sql.adaptive.enabled", "true")
```

**Output:**

```text
after groupBy, AQE on: 1
after groupBy, AQE off: 200
```

Without AQE, a 12-row result would be spread over 200 partitions, most of them empty. With AQE, Spark merged them into 1. AQE is covered fully in [Performance tuning and troubleshooting](07_Performance_Tuning_And_Troubleshooting.md).

> 📌 **Remember:** Read partitions follow `spark.sql.files.maxPartitionBytes` (128 MB). Shuffle partitions follow `spark.sql.shuffle.partitions` (200). AQE then merges small shuffle partitions at runtime.

## 4. `repartition` vs `coalesce`

Sometimes you change the number of partitions yourself.

| | `repartition(n)` or `repartition("col")` | `coalesce(n)` |
|---|---|---|
| What it does | Redistributes all rows into new partitions | Merges existing partitions into fewer |
| Shuffle | Yes, a full shuffle | No full shuffle |
| Can increase partitions | Yes | No, only decrease |
| Result | Evenly sized partitions (or grouped by a column) | Possibly uneven partitions |
| Typical use | Spread data before heavy work; group by key before writing | Reduce the file count cheaply at the end |

The diagram shows the difference for 3 partitions going down to 2.

```mermaid
flowchart LR
    subgraph REP["repartition(2): full shuffle"]
        A1["P1"] --> B1["New P1"]
        A1 --> B2["New P2"]
        A2["P2"] --> B1
        A2 --> B2
        A3["P3"] --> B1
        A3 --> B2
    end
    subgraph COA["coalesce(2): merge, no shuffle"]
        C1["P1"] --> D1["New P1"]
        C2["P2"] --> D1
        C3["P3"] --> D2["New P2"]
    end
```

```python
print("repartition(4):", sales_df.repartition(4).rdd.getNumPartitions())
print("then coalesce(2):", sales_df.repartition(4).coalesce(2).rdd.getNumPartitions())
print("coalesce(8) on 1 partition:", sales_df.coalesce(8).rdd.getNumPartitions())
```

**Output:**

```text
repartition(4): 4
then coalesce(2): 2
coalesce(8) on 1 partition: 1
```

`coalesce(8)` could not raise 1 partition to 8: coalesce only merges. When you repartition **by a column**, Spark sends every row with the same key to the same partition by **hashing** the key (turning it into a number and taking the remainder). Several keys can land together, and some partitions can stay empty:

```python
(
    sales_df.repartition(3, "store_id")
    .groupBy(F.spark_partition_id().alias("partition_id"))
    .agg(F.array_sort(F.collect_set("store_id")).alias("stores"), F.count("*").alias("rows"))
    .orderBy("partition_id")
    .show()
)
```

**Output:**

```text
+------------+----------+----+
|partition_id|    stores|rows|
+------------+----------+----+
|           0|[102, 999]|   4|
|           2|[101, 103]|   8|
+------------+----------+----+
```

Partition 1 got no rows at all, and partition 2 got twice as many rows as partition 0. On real data, this unevenness is the start of **data skew**, covered in lesson 7.

> ⚠️ **Common mistake:** Using `coalesce(1)` to get "one output file" on a big DataFrame. Spark may pull the earlier work into that single task too, so the whole job runs on one core. If you truly need one file, use `repartition(1)` just before the write, and only for small results.

## 5. In-memory partitions vs `partitionBy` folders

These two ideas share a word, and interviewers love to check whether you mix them up.

| | In-memory partitions | `partitionBy` folders |
|---|---|---|
| What it is | Slices of a DataFrame inside Spark while the job runs | Folders on disk, such as `sale_date=2025-03-01/` |
| Set by | Reading, shuffles, `repartition`, `coalesce` | `df.write.partitionBy("sale_date")` |
| Purpose | Parallel processing | Partition pruning when reading later |
| Lifetime | Only during the job | Permanent, part of the stored dataset |

They meet at write time: Spark writes **one file per in-memory partition per folder**. That is why `df.repartition("sale_date").write.partitionBy("sale_date")` gives one file per date folder (see [Reading, writing and schemas](03_Reading_Writing_And_Schemas.md)).

## 6. Join strategies

When you join two DataFrames, Spark picks a **join strategy**: the physical way it brings matching rows together.

| Strategy | How it works | When Spark uses it |
|---|---|---|
| **Broadcast hash join** | Copies the small table to every executor; each task joins its partition of the big table locally. **No shuffle** of the big table. | One side is small (below `spark.sql.autoBroadcastJoinThreshold`, **10 MB** by default) or you add a broadcast hint |
| **Sort-merge join** | Shuffles both sides by the join key, sorts each partition, then walks both sorted lists together | The default for two large tables |
| **Shuffle hash join** | Shuffles both sides, then builds a hash table from the smaller side in each partition (no sort) | One side is much smaller but too big to broadcast, or a `shuffle_hash` hint |

The diagram shows a broadcast hash join with the store table.

```mermaid
flowchart LR
    S["Small stores table<br/>3 rows"] -->|"copy to every executor"| E1["Executor 1<br/>sales partition 1"]
    S -->|"copy to every executor"| E2["Executor 2<br/>sales partition 2"]
    S -->|"copy to every executor"| E3["Executor 3<br/>sales partition 3"]
    E1 --> R["Joined rows<br/>no shuffle of sales"]
    E2 --> R
    E3 --> R
```

> 💡 **Analogy:** A broadcast join is like giving every cook a photocopy of a small recipe card, instead of making them all walk to one shared copy.

Let's look at the plans. The store table is tiny, so Spark broadcasts it on its own. Then we switch auto-broadcast off to see a sort-merge join, and finally force a broadcast with the **`F.broadcast()`** hint.

```python
sales_df.join(stores_df, on="store_id", how="inner").explain()        # automatic broadcast

spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)              # demo only: auto-broadcast off
sales_df.join(stores_df, on="store_id", how="inner").explain()        # now a sort-merge join
sales_df.join(F.broadcast(stores_df), on="store_id", how="inner").explain()  # the hint forces broadcast
```

**Example output (trimmed to the join lines; the numbers after `#` differ on your machine):**

```text
+- BroadcastHashJoin [store_id#2], [store_id#6], Inner, BuildRight, false, false
   +- BroadcastExchange HashedRelationBroadcastMode(...)

+- SortMergeJoin [store_id#2], [store_id#6], Inner
   :- Sort [store_id#2 ASC NULLS FIRST], false, 0
   :  +- Exchange hashpartitioning(store_id#2, 200), ENSURE_REQUIREMENTS
   +- Sort [store_id#6 ASC NULLS FIRST], false, 0
      +- Exchange hashpartitioning(store_id#6, 200), ENSURE_REQUIREMENTS

+- BroadcastHashJoin [store_id#2], [store_id#6], Inner, BuildRight, false, false
   +- BroadcastExchange HashedRelationBroadcastMode(...)
```

The sort-merge plan has two `Exchange` lines (both tables shuffled) and two `Sort` lines. The broadcast plans have none: only a `BroadcastExchange`, which copies the small table. Other hints you can pass with `df.hint(...)` are `"merge"` (sort-merge) and `"shuffle_hash"`. With AQE on, Spark can also switch a sort-merge join to a broadcast join at runtime, if one side turns out to be small after filtering.

> ⚠️ **Common mistake:** Broadcasting a table that is not small. The driver first collects the whole table, then sends a copy to every executor. A multi-GB "small" table can crash the driver with an out-of-memory error. Broadcast only true lookup tables, like stores and products.

> 🎯 **Interview tip:** Say it with your project: "Our store and product master tables are small, so I broadcast them. The big sales table is then joined locally on each executor, with no shuffle for the join."

## 7. Caching and persisting

By default, Spark recomputes a DataFrame from the start every time an action uses it. If you use the same cleaned DataFrame for three aggregations, Spark reads and cleans the files three times. **Caching** keeps the computed result so later actions reuse it.

- **`cache()`** stores the DataFrame with the default storage level.
- **`persist(level)`** does the same, but you choose the **storage level**: where and how the data is kept.
- Both are **lazy**: the data is stored by the first action that computes it.
- **`unpersist()`** frees the memory when you are done.

```python
from pyspark import StorageLevel

print("before:", sales_df.storageLevel)
sales_df.cache()
print("after cache():", sales_df.storageLevel)
sales_df.count()           # the first action fills the cache
sales_df.unpersist()       # free the memory when you are done

stores_df.persist(StorageLevel.DISK_ONLY)
print("persist(DISK_ONLY):", stores_df.storageLevel)
```

**Output:**

```text
before: Serialized 1x Replicated
after cache(): Disk Memory Deserialized 1x Replicated
persist(DISK_ONLY): Disk Serialized 1x Replicated
```

"Disk Memory Deserialized 1x Replicated" is the level `MEMORY_AND_DISK_DESER`: keep the data in memory, spill what does not fit to local disk, one copy.

| Storage level | Where the data is kept |
|---|---|
| `MEMORY_ONLY` | Memory only; partitions that do not fit are recomputed when needed |
| `MEMORY_AND_DISK` | Memory first, the rest on the executor's local disk |
| `MEMORY_AND_DISK_DESER` | Like `MEMORY_AND_DISK`; the default for a DataFrame's `cache()` in PySpark |
| `DISK_ONLY` | Local disk only |
| `..._2` (for example `MEMORY_AND_DISK_2`) | The same, with a second copy on another executor |

> 💡 **Analogy:** Caching is keeping chopped onions in the fridge because you need them for three dishes. Chopping once saves time, but only if you really reuse them, and the fridge has limited space.

When to cache, and when not to:

- **Cache** a DataFrame that is expensive to compute and used **more than once**, such as the cleaned daily sales feeding several aggregations.
- **Do not cache** a DataFrame used only once; it costs memory and time to store.
- **Do not cache** something too big for the cluster's memory "just in case"; it pushes other data out and spills to disk.
- **Always `unpersist()`** when you are finished, especially in long jobs.

## 8. Checkpointing, briefly

A **checkpoint** saves a DataFrame to reliable storage (such as HDFS or GCS) and **cuts its lineage**, so Spark forgets the long chain of steps that built it. Caching keeps the lineage; checkpointing does not. It is useful when the lineage becomes very long, for example in loops that transform the same data many times, and Structured Streaming uses checkpoints to remember its progress (see [Spark Structured Streaming with Kafka](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/03_Spark_Structured_Streaming_With_Kafka.md)). You set a folder with `spark.sparkContext.setCheckpointDir(...)` and call `df.checkpoint()`. `localCheckpoint()` is faster but stores the data on executors, so it is less safe.

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

Several of your optimizations come straight from this lesson:

- **Broadcast joins** for the small store and product tables, so the large sales data is never shuffled for those joins.
- **Caching** a DataFrame that several aggregations reuse, instead of recomputing it each time.
- **Tuning `spark.sql.shuffle.partitions`** to suit the real data size.
- **Repartitioning before writing**, to avoid many small files.

Together with the other changes, the daily load went from about 50 minutes to about 30 minutes. The full story is in [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md).

## Quick recap

- Read partitions are cut at `spark.sql.files.maxPartitionBytes` (128 MB by default); a gzip file is always one partition.
- After a shuffle, the partition count is `spark.sql.shuffle.partitions` (200 by default); AQE merges small ones at runtime.
- `repartition` does a full shuffle and can increase or decrease; `coalesce` only merges, without a full shuffle.
- In-memory partitions drive parallel work; `partitionBy` creates folders for pruning; Spark writes one file per in-memory partition per folder.
- Broadcast hash join copies a small table to every executor (threshold 10 MB, or `F.broadcast()`); sort-merge join shuffles and sorts both sides.
- `cache()` is `persist()` with the default level (`MEMORY_AND_DISK_DESER` for PySpark DataFrames); both are lazy.
- Cache only what is reused and affordable, and `unpersist()` when done; a checkpoint also cuts the lineage.

## Check yourself

**1. A job reads one 1 GB uncompressed CSV file and one 1 GB gzip CSV file. Roughly how many read partitions does each give?**

<details>
<summary>Show answer</summary>

The uncompressed file is splittable, so it gives at least 8 partitions (1,024 MB ÷ 128 MB). The gzip file cannot be split, so it gives exactly 1 partition, read by one task.

</details>

**2. What is the difference between `repartition(10)` and `coalesce(10)`?**

<details>
<summary>Show answer</summary>

`repartition(10)` does a full shuffle and produces 10 evenly sized partitions; it can increase or decrease the count. `coalesce(10)` merges existing partitions without a full shuffle, so it is cheaper, but it can only reduce the count and the partitions may be uneven.

</details>

**3. You join a 500 GB sales table to a 2 MB store table. Which join strategy should Spark use, and how can you make sure it does?**

<details>
<summary>Show answer</summary>

A broadcast hash join: the 2 MB table is copied to every executor, and the 500 GB table is joined locally with no shuffle. It is under the 10 MB default threshold, so Spark should choose it on its own; you can make sure with `sales_df.join(F.broadcast(stores_df), "store_id")`.

</details>

**4. Your teammate calls `df.cache()` but the job is not faster. Give two possible reasons.**

<details>
<summary>Show answer</summary>

The DataFrame may be used only once, so the cache is never reused. Or it may be too big for memory, so most of it spills to disk or is evicted. (Also, `cache()` is lazy: nothing is stored until an action runs.)

</details>

**5. What is the difference between `df.repartition(10)` and `df.write.partitionBy("sale_date")`?**

<details>
<summary>Show answer</summary>

`repartition(10)` changes the in-memory partitions used for parallel processing during the job. `partitionBy("sale_date")` creates one folder per date on disk, so later reads can skip folders (partition pruning).

</details>

---
⬅️ Previous: [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md) · 🏠 [Group home](README.md) · ➡️ Next: [Performance tuning and troubleshooting](07_Performance_Tuning_And_Troubleshooting.md)
