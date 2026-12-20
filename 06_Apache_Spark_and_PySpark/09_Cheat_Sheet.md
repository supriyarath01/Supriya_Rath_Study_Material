# Apache Spark and PySpark: Cheat Sheet

> **Group:** 06 · Apache Spark and PySpark · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## Architecture

| Part | Role |
|---|---|
| Driver | Runs your script, builds the plan, schedules tasks (one per application) |
| Executors | JVM processes on worker nodes; run tasks, cache data |
| Cluster manager | Hands out resources: YARN (Dataproc), Kubernetes, Standalone; `local[*]` on a laptop |

- **Application → job → stage → task:** an action starts a job; a job splits into stages at shuffles; a stage runs one task per partition.
- **Client mode:** driver where you submit. **Cluster mode:** driver inside the cluster. Dataproc default: driver on the master node.
- **Why faster than MapReduce:** in-memory processing + DAG planning (Catalyst, Tungsten).

## Core ideas

- **RDD:** resilient (rebuilt from lineage), distributed, immutable. **DataFrame:** named, typed columns, optimized by Catalyst. **Dataset:** Scala/Java only.
- **Transformations** (lazy): `select`, `filter`, `withColumn`, `groupBy().agg()`, `join`, `orderBy`, `distinct`, `repartition`. **Actions:** `show`, `count`, `collect`, `take`, `write`.
- `df.groupBy("x").count()` is a transformation; `df.count()` is an action.
- **Narrow** (no shuffle): `filter`, `select`, `withColumn`. **Wide** (shuffle): `groupBy`, `join`, `distinct`, `orderBy`.
- In `explain()`, read bottom-up; every `Exchange` is a shuffle.

## Read and write

```python
sales_df = spark.read.csv("sample_data/sales.csv", header=True, schema=sales_schema)   # explicit schema for production data
bad_df = (spark.read.option("header", True).option("mode", "PERMISSIVE")
          .option("columnNameOfCorruptRecord", "_corrupt_record").schema(schema_with_corrupt).csv(path))

spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")
(df.repartition("sale_date").write.mode("overwrite")
   .partitionBy("sale_date").parquet("gs://retail-curated-data/daily_store_sku_sales/"))
```

| Read mode | Broken row | | Save mode | Existing data |
|---|---|---|---|---|
| PERMISSIVE (default) | Kept, bad value → NULL | | errorifexists (default) | Error |
| DROPMALFORMED | Dropped silently | | append | Add files |
| FAILFAST | Job stops | | overwrite | Replace (static = all partitions!) |
| | | | ignore | Do nothing |

## Everyday transformations

```python
df.select("a", "b").withColumn("c", F.col("a") * 2).withColumnRenamed("b", "bb").drop("x")
df.filter((F.col("amount") >= 500) & F.col("store_id").isin(101, 103))       # brackets!
F.when(F.col("amount").isNull(), "missing").when(F.col("amount") >= 600, "large").otherwise("small")
F.expr("try_cast(qty_text AS INT)")                                         # NULL instead of error
F.upper(F.trim("sku")), F.to_date("d", "dd/MM/yyyy"), F.date_format("d", "EEEE")
df.na.drop(subset=["qty", "amount"]); df.na.fill({"qty": 0}); F.coalesce(F.col("a"), F.lit(0))
df.groupBy("store_id").agg(F.sum("amount").alias("total_amount"), F.count("*").alias("n"))
```

| Join `how=` | Keeps |
|---|---|
| inner / left / right / full | As in SQL |
| left_semi | Left rows with a match (left columns only) |
| left_anti | Left rows with **no** match: orphans (store 999) |
| `crossJoin` | Every pair |

- Join on the column name (`on="store_id"`) to avoid ambiguous columns. `unionByName` matches by name; `union` by position.

## Windows and precision

```python
w = Window.partitionBy("sale_id").orderBy(F.col("loaded_at").desc())
latest_df = df.withColumn("rn", F.row_number().over(w)).filter(F.col("rn") == 1).drop("rn")   # keep latest

running = Window.partitionBy("store_id").orderBy("sale_date").rowsBetween(Window.unboundedPreceding, Window.currentRow)
F.sum("daily_amount").over(running); F.lag("daily_amount", 1).over(by_day)

# Decimal-safe truncation (1.13 stays 1.13; plain floor on a double gives 1.12)
(F.floor(F.col("safety_stock_qty").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)")
```

- Ties: `row_number` 4, 5 · `rank` 4, 4, then 6 · `dense_rank` 4, 4, then 5. Add a tie-breaker to `row_number`.
- `round` = HALF_UP (2.5 → 3); `bround` = HALF_EVEN (2.5 → 2); a cast to `DECIMAL` also rounds HALF_UP.
- Why `decimal(24,12)`: the cast rounds beyond its scale. `decimal(20,6)` rounds 4.999999999999 up to 5.00; `decimal(38,12)` overflows at `* 100` and gives 5.00 too.
- Python UDF = slow (rows travel JVM ↔ Python); pandas UDF = batches via Arrow; built-ins = fastest.

## Partitions, joins and caching

| Setting | Default |
|---|---|
| `spark.sql.files.maxPartitionBytes` | 128 MB per read partition |
| `spark.sql.shuffle.partitions` | 200 |
| `spark.sql.autoBroadcastJoinThreshold` | 10 MB |
| `spark.sql.adaptive.enabled` (AQE) | true since Spark 3.2 |
| AQE skew rule | 5 × median and over 256 MB |
| `spark.executor.memoryOverhead` | 10% of executor memory, min 384 MB |

- `repartition(n)` = full shuffle, up or down, even sizes. `coalesce(n)` = merge only, no full shuffle, down only.
- In-memory partitions = parallelism; `partitionBy` folders = pruning. One file per task per folder.
- Joins: **broadcast hash** (small side copied, no shuffle; `F.broadcast(df)`), **sort-merge** (default for two big tables), **shuffle hash**.
- `cache()` = `persist()` with `MEMORY_AND_DISK_DESER` (PySpark DataFrames); lazy; `unpersist()` when done.

## Tuning and errors

- **Checklist:** filter early, select needed columns, Parquet + pruning, no Python UDFs, broadcast small tables, right shuffle partitions, no big `collect()`/`toPandas()`, cache only reused data, compact small files.
- **Skew:** max task ≫ median. Fix: broadcast, AQE skew join, quarantine NULL keys, salting.
- **AQE:** coalesce partitions, switch to broadcast, split skewed partitions.
- **Executor sizing example:** 16 vCPU / 64 GB node → 3 executors × 5 cores, ~16 GB + ~2 GB overhead.

| Error | Fix |
|---|---|
| Driver OOM after `collect()` | Write out or `take(n)`; never broadcast big tables |
| Executor OOM | More partitions, fix skew, more memory |
| Container killed by YARN (memory limits) | Raise `spark.executor.memoryOverhead`; drop Python UDFs |
| `PicklingError` | Never use `spark` inside a UDF |
| `Py4JJavaError` | Read the `Caused by:` lines |
| `[UNRESOLVED_COLUMN...]` | Fix the column name |

## Version notes

- Practice outputs come from PySpark 4.3. Dataproc image 2.2 runs Spark 3.5.
- Spark 4: ANSI mode on (bad `cast` raises an error; use `try_cast`); `show()` prints `NULL` (Spark 3: `null`).
- `QUALIFY` works only in recent Spark 4 releases; use a subquery with `ROW_NUMBER()` on 3.5.

## Must remember

- Explicit schema, quarantine with a reason, dynamic partition overwrite = a safe, idempotent daily job.
- Keep latest per key = `row_number()` over `partitionBy(key).orderBy(ts.desc())`, keep 1.
- Broadcast the small master tables; every `Exchange` in a plan is a shuffle.
- Measure in the Spark UI before tuning: slowest stage, median vs max task, spill.

---
⬅️ Previous: [PySpark coding practice](08_PySpark_Coding_Practice.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](10_Interview_QA.md)
