# RDDs, DataFrames and Lazy Evaluation

> **Group:** 06 · Apache Spark and PySpark · **Lesson 2 of 7** · **Study time:** about 35 minutes
>
> **You will learn:**
> - what an RDD, a DataFrame and a Dataset are, and when to use each
> - how the Catalyst optimizer and Tungsten make DataFrames fast
> - the difference between transformations and actions, and what lazy evaluation means
> - narrow vs wide transformations, the shuffle, and how to read a simple `explain()` plan

## 1. The big picture, in plain words

In [lesson 1](01_Why_Spark_And_Spark_Architecture.md) you saw that Spark splits data into **partitions** (slices of the data) and processes them on many machines. This lesson answers two questions. First, in what form does Spark hold your data? Second, when does Spark actually do the work?

The answer to the second question surprises most beginners. When you write `filter` or `withColumn`, Spark does nothing yet. It only writes the step into a plan. The work starts when you ask for a result.

> 💡 **Analogy:** Lazy evaluation is like writing a shopping list. Writing "milk, bread, eggs" buys nothing. Only when you go to the shop (an action) does anything happen. And because you see the whole list first, you can plan the shortest route through the shop.

## 2. RDD: the foundation

An **RDD** (Resilient Distributed Dataset) is Spark's original, low-level data structure. Each word in the name means something:

- **Resilient:** if a machine fails, Spark can rebuild the lost partitions.
- **Distributed:** the data is split into partitions spread across the cluster.
- **Dataset:** it is a collection of records, such as lines of text or Python tuples.

RDDs are also **immutable**: you never change an RDD. Each step creates a new RDD from the old one. Spark remembers the chain of steps that built each RDD. This chain is called the **lineage**. If a partition is lost, Spark replays the lineage for that partition only. That is how "resilient" works.

Let's total the raw sales per store with an RDD. Notice how much work you do by hand: skip the header, split each line, pick columns by position, and convert text to numbers.

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("retail-practice").getOrCreate()
sc = spark.sparkContext

lines_rdd = sc.textFile("sample_data/sales.csv")
header = lines_rdd.first()
rows_rdd = lines_rdd.filter(lambda line: line != header).map(lambda line: line.split(","))

# (store_id, amount) pairs; skip rows with an empty amount
pairs_rdd = rows_rdd.filter(lambda cols: cols[5] != "").map(lambda cols: (cols[2], float(cols[5])))
totals_rdd = pairs_rdd.reduceByKey(lambda a, b: a + b)

print(sorted(totals_rdd.collect()))
```

**Output:**

```text
[('101', 1520.0), ('102', 1380.0), ('103', 2130.0), ('999', 120.0)]
```

These are the same raw totals as in lesson 1 (not yet cleaned). `reduceByKey` adds up all values that share a key. Spark cannot look inside your `lambda` functions, so it cannot optimize them. It runs them exactly as written.

## 3. DataFrame: the everyday tool

A **DataFrame** is a distributed table with named columns and types, like a SQL table or a Pandas DataFrame spread across a cluster. Because Spark knows the columns and types, it can understand your query and optimize it. That is why almost all modern PySpark code, including your pipeline, uses DataFrames.

A **Dataset** is the typed version of a DataFrame, available only in Scala and Java. Python has no compile-time types, so PySpark has only DataFrames. In Scala, a DataFrame is simply a Dataset of generic rows.

| | RDD | DataFrame | Dataset |
|---|---|---|---|
| What it holds | Any objects (tuples, text) | Rows with named, typed columns | Typed objects |
| Languages | Python, Scala, Java | Python, Scala, Java, R, SQL | Scala and Java only |
| Optimized by Catalyst | No | Yes | Yes |
| Typical use today | Unstructured data, low-level control, old code | Almost everything | Scala projects that want type safety |

> 🎯 **Interview tip:** If asked "RDD or DataFrame?", answer: "DataFrame, almost always. Spark knows the schema, so the Catalyst optimizer can plan the query and Tungsten can run it efficiently. I would use an RDD only for unstructured data or very low-level control."

## 4. Catalyst and Tungsten, in plain words

Two parts of Spark SQL make DataFrames fast.

The **Catalyst optimizer** turns your DataFrame code or SQL into the best plan it can find. It works in steps: it checks your code against the schema (the **logical plan**: *what* to compute), improves that plan, then chooses *how* to run it (the **physical plan**). Typical improvements are reading only the columns you use (**column pruning**) and moving filters as close to the data source as possible (**predicate pushdown**).

**Tungsten** is Spark's execution engine. It stores rows in a compact binary format, manages memory itself, and generates fast code for whole chains of steps at once (**whole-stage code generation**).

The diagram shows the path from your code to running tasks.

```mermaid
flowchart LR
    A["Your DataFrame<br/>or SQL code"] --> B["Logical plan<br/>what to compute"]
    B -->|"Catalyst optimizes"| C["Optimized<br/>logical plan"]
    C --> D["Physical plan<br/>how to compute"]
    D -->|"Tungsten generates code"| E["Tasks on<br/>executors"]
```

> 📌 **Remember:** DataFrame code in Python runs as fast as Scala code, because Catalyst and Tungsten run inside the JVM. The exception is Python UDFs, which you will meet in [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md).

## 5. Transformations and actions

Every DataFrame operation is one of two kinds.

- A **transformation** describes a new DataFrame built from an existing one. It returns a DataFrame and runs nothing.
- An **action** asks for a result: it shows rows, counts them, brings them to the driver, or writes them out. An action starts the real work.

| Transformations (lazy) | Actions (run the plan) |
|---|---|
| `select`, `filter` / `where`, `withColumn` | `show()` |
| `groupBy(...).agg(...)`, `join`, `orderBy` | `count()` |
| `distinct`, `dropDuplicates`, `union` | `collect()`, `take(n)`, `first()` |
| `repartition`, `coalesce` | `write...` (save to files or tables) |

> ⚠️ **Common mistake:** Thinking `df.groupBy("store_id").count()` is an action because it says "count". It is a transformation: it returns a new DataFrame with a `count` column. Only `df.count()`, called on the DataFrame itself, is an action.

## 6. Lazy evaluation and the DAG

**Lazy evaluation** means Spark waits until an action before doing any work. Each transformation only adds a step to the plan. When the action arrives, Spark builds the **DAG** (directed acyclic graph: the full map of steps with no loops), optimizes it as a whole, and runs it.

Let's prove that nothing runs before the action. Spark keeps a list of the jobs it has run. We note how many jobs exist at the start, read the file with a fixed schema (so Spark does not need to scan the file to guess types), add two transformations, and count the new jobs before and after `show()`.

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

schema = "sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DOUBLE"
tracker = spark.sparkContext.statusTracker()
jobs_at_start = len(tracker.getJobIdsForGroup())   # jobs that ran before this example

sales_df = spark.read.csv("sample_data/sales.csv", header=True, schema=schema)
big_sales_df = (
    sales_df
    .filter(F.col("amount") > 500)
    .withColumn("amount_with_tax", F.col("amount") * 1.05)
)
print("new jobs after the transformations:", len(tracker.getJobIdsForGroup()) - jobs_at_start)

big_sales_df.show()
print("new jobs after show():", len(tracker.getJobIdsForGroup()) - jobs_at_start)
```

**Output:**

```text
new jobs after the transformations: 0
+-------+----------+--------+------+---+------+---------------+
|sale_id| sale_date|store_id|sku_id|qty|amount|amount_with_tax|
+-------+----------+--------+------+---+------+---------------+
|      1|2025-03-01|     101|SKU001| 10| 600.0|          630.0|
|      4|2025-03-01|     103|SKU004|  2| 700.0|          735.0|
|      5|2025-03-02|     101|SKU001| 12| 720.0|          756.0|
|      7|2025-03-02|     103|SKU005|  3| 540.0|          567.0|
|      7|2025-03-02|     103|SKU005|  3| 540.0|          567.0|
|      9|2025-03-03|     102|SKU001|  9| 540.0|          567.0|
+-------+----------+--------+------+---+------+---------------+

new jobs after show(): 1
```

The read, the filter and the new column ran zero jobs. Only `show()` started one. The schema here is written as a short text string; [Reading, writing and schemas](03_Reading_Writing_And_Schemas.md) shows the full `StructType` way.

Why is laziness useful?

- **Optimization:** Spark sees the whole plan, so it can push filters down and drop unused columns.
- **Less work:** steps whose results are never used are never run.
- **Fault tolerance:** the plan doubles as the lineage, so lost partitions can be rebuilt.

One side effect: an error in a transformation may appear only when the action runs. If `show()` fails, the bug may be in any step before it.

## 7. Narrow and wide transformations, and the shuffle

Transformations come in two shapes.

- A **narrow transformation** needs only the data in its own partition. Each input partition feeds one output partition. Examples: `filter`, `select`, `withColumn`.
- A **wide transformation** needs data from many partitions. Rows with the same key must be brought together first. Examples: `groupBy`, `join`, `distinct`, `orderBy`.

Moving rows between partitions, usually across the network, is called the **shuffle**. The diagram shows the difference.

```mermaid
flowchart LR
    subgraph NARROW["Narrow: filter, withColumn"]
        P1["Partition 1"] --> Q1["Partition 1"]
        P2["Partition 2"] --> Q2["Partition 2"]
    end
    subgraph WIDE["Wide: groupBy, join"]
        P3["Partition 1"] --> R1["All store 101 rows"]
        P3 --> R2["All store 102 rows"]
        P4["Partition 2"] --> R1
        P4 --> R2
    end
```

A shuffle is expensive. Spark writes data to local disk, sends it across the network, and reads it back. It also starts a new **stage**, as you learned in lesson 1. So most Spark tuning is about avoiding or shrinking shuffles.

> 💡 **Analogy:** A shuffle is cooks walking across the kitchen to swap ingredients. It is needed sometimes, but it is slow, so a good head chef plans to keep it rare.

## 8. Reading a simple `explain()` plan

`explain()` prints the physical plan without running the query. Let's total the amount per store, skipping empty amounts, using the `sales_df` from section 6.

```python
store_totals_df = (
    sales_df
    .filter(F.col("amount").isNotNull())
    .groupBy("store_id")
    .agg(F.sum("amount").alias("total_amount"))
)
store_totals_df.explain()
```

**Example output (the numbers after `#`, the `plan_id` and the file path differ on your machine):**

```text
== Physical Plan ==
AdaptiveSparkPlan isFinalPlan=false
+- HashAggregate(keys=[store_id#2], functions=[sum(amount#5)])
   +- Exchange hashpartitioning(store_id#2, 200), ENSURE_REQUIREMENTS, [plan_id=93]
      +- HashAggregate(keys=[store_id#2], functions=[partial_sum(amount#5)])
         +- Filter isnotnull(amount#5)
            +- FileScan csv [store_id#2,amount#5] ... PushedFilters: [IsNotNull(amount)], ReadSchema: struct<store_id:int,amount:double>
```

Read a plan **from the bottom up**, because data flows upward:

1. **FileScan csv:** reads the file. `ReadSchema` lists only `store_id` and `amount`: Catalyst pruned the other columns.
2. **Filter:** drops rows with an empty amount. The filter is also pushed into the scan (`PushedFilters`).
3. **HashAggregate (partial_sum):** each partition sums its own rows first, so less data is shuffled.
4. **Exchange hashpartitioning(store_id, 200):** this is the shuffle. Rows move so that each store's partial sums meet in one partition. 200 is the default number of shuffle partitions.
5. **HashAggregate (sum):** adds the partial sums into the final total per store.
6. **AdaptiveSparkPlan:** Adaptive Query Execution may still change the plan while it runs (see [Performance tuning and troubleshooting](07_Performance_Tuning_And_Troubleshooting.md)).

> 🎯 **Interview tip:** In any plan, look for the word **Exchange**: each one is a shuffle. Fewer exchanges usually mean a faster job.

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

Optimizing PySpark starts with the ideas in this lesson. You write DataFrame code (not RDDs), so Catalyst can prune columns and push filters down. You keep shuffles rare, because every `groupBy` and `join` adds an Exchange. In your pipeline, broadcasting the small store and product tables removed shuffles from the joins, which you will study in [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md). The optimization story is in [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md).

## Quick recap

- An RDD is a resilient, distributed, immutable collection with a lineage; you rarely need it today.
- A DataFrame is a distributed table with named, typed columns; Datasets exist only in Scala and Java.
- Catalyst optimizes the plan (column pruning, predicate pushdown); Tungsten runs it efficiently.
- Transformations build the plan and return DataFrames; actions such as `show()`, `count()` and `write` run it.
- Lazy evaluation lets Spark see and optimize the whole DAG before doing any work.
- Narrow transformations stay inside a partition; wide ones need a shuffle, which is slow and starts a new stage.
- Read `explain()` from the bottom up; each `Exchange` is a shuffle.

## Check yourself

**1. What do the three words in "Resilient Distributed Dataset" mean?**

<details>
<summary>Show answer</summary>

Resilient: lost partitions can be rebuilt from the lineage. Distributed: the data is split into partitions across the cluster. Dataset: it is a collection of records.

</details>

**2. Why is DataFrame code usually faster than the same logic written with RDDs and lambdas?**

<details>
<summary>Show answer</summary>

Spark knows a DataFrame's columns and types, so Catalyst can optimize the plan and Tungsten can run it efficiently inside the JVM. Lambda functions on RDDs are a black box to Spark, so it cannot optimize them.

</details>

**3. Is `df.groupBy("store_id").count()` a transformation or an action?**

<details>
<summary>Show answer</summary>

A transformation. It returns a new DataFrame with a `count` column and runs nothing until an action such as `show()` is called.

</details>

**4. Sort these into narrow and wide: `filter`, `join`, `withColumn`, `groupBy`, `select`, `distinct`.**

<details>
<summary>Show answer</summary>

Narrow: `filter`, `withColumn`, `select`. Wide: `join`, `groupBy`, `distinct`. The wide ones need a shuffle to bring rows with the same key together.

</details>

**5. You see two `Exchange` lines in a plan. What does that tell you?**

<details>
<summary>Show answer</summary>

The query shuffles data twice, so it has at least three stages. Shuffles are the expensive part, so these are the first places to look when tuning, for example by broadcasting a small table to remove a join shuffle.

</details>

---
⬅️ Previous: [Why Spark, and Spark architecture](01_Why_Spark_And_Spark_Architecture.md) · 🏠 [Group home](README.md) · ➡️ Next: [Reading, writing and schemas](03_Reading_Writing_And_Schemas.md)
