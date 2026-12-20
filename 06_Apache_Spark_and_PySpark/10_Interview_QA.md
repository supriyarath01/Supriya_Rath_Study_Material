# Apache Spark and PySpark: Interview Questions and Answers

> **Group:** 06 · Apache Spark and PySpark · **Study time:** about 35 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is Apache Spark, and why use it instead of Pandas?

**Answer:** Apache Spark is an open-source engine for processing large data in parallel across a cluster of machines. Pandas runs on one machine and needs the data to fit in its memory. Spark splits the data into partitions and processes them on many executors at once, so it handles data far bigger than one machine. For a few megabytes Pandas is simpler; for millions of rows a day plus history, Spark is the right tool.

### Q2. How is Spark different from Hadoop MapReduce?

**Answer:** MapReduce writes intermediate results to disk after every map and reduce step, which is slow for multi-step jobs. Spark keeps intermediate data in memory where possible, and it plans the whole job as a DAG first, so it can combine steps and skip unneeded work. Spark also has much simpler APIs in Python and SQL, and it covers batch, streaming and machine learning in one engine.

### Q3. Explain the Spark architecture.

**Answer:** There are three parts. The driver runs my main program, builds the execution plan and schedules tasks. Executors are JVM processes on the worker nodes that run the tasks and can cache data. The cluster manager, which is YARN on Dataproc, hands out the machines and memory and starts the executors for the driver.

**If they dig deeper:** In PySpark, my Python driver talks to the JVM through Py4J. DataFrame operations run inside the JVM, but Python UDFs run in separate Python worker processes.

### Q4. What are SparkSession and SparkContext?

**Answer:** SparkSession is the single entry point for DataFrames and SQL, created with `SparkSession.builder.appName(...).getOrCreate()`. SparkContext is the older, lower-level entry point that connects to the cluster and works with RDDs. Since Spark 2.0, the SparkSession creates the SparkContext for you, and you reach it as `spark.sparkContext`.

### Q5. What is an RDD?

**Answer:** An RDD, or Resilient Distributed Dataset, is Spark's low-level collection of records split into partitions across the cluster. It is immutable: each transformation creates a new RDD. Spark remembers the lineage, the chain of steps that built it, so if a partition is lost, Spark recomputes just that partition. That is what "resilient" means.

### Q6. What is the difference between an RDD, a DataFrame and a Dataset?

**Answer:** An RDD holds any objects and Spark cannot see inside them, so it cannot optimize them. A DataFrame is a distributed table with named, typed columns, so the Catalyst optimizer can plan it efficiently. A Dataset is the typed version of a DataFrame, and it exists only in Scala and Java. In PySpark I use DataFrames almost always.

### Q7. What are transformations and actions?

**Answer:** Transformations, like `select`, `filter`, `withColumn`, `groupBy` and `join`, describe a new DataFrame and run nothing. Actions, like `show`, `count`, `collect` and `write`, ask for a result and trigger the actual work. A common trap is `df.groupBy("x").count()`: it is a transformation, while `df.count()` is an action.

### Q8. What is lazy evaluation, and why is it useful?

**Answer:** Lazy evaluation means Spark only records transformations in a plan and waits for an action before running anything. Because it sees the whole plan, Catalyst can push filters down, prune unused columns, and skip steps whose results are never used. The plan also serves as the lineage for recovering lost partitions.

### Q9. What is the DAG in Spark?

**Answer:** The DAG, a directed acyclic graph, is the plan of all the steps of a job, with arrows that never loop back. When an action runs, Spark builds the DAG, optimizes it, and cuts it into stages at shuffle boundaries. The Spark UI shows it as a diagram for each job.

### Q10. What is the difference between narrow and wide transformations?

**Answer:** A narrow transformation, like `filter` or `withColumn`, works on each partition by itself. A wide transformation, like `groupBy`, `join` or `distinct`, needs rows from many partitions, so Spark must shuffle data across the network. Shuffles are the slow part of most jobs, so I try to reduce them, for example by broadcasting small tables in joins.

### Q11. What is a shuffle, and why is it expensive?

**Answer:** A shuffle redistributes rows across partitions so that rows with the same key end up together, for a `groupBy` or a join. It is expensive because Spark writes the data to local disk, sends it over the network, and reads it back, and it starts a new stage. In an `explain()` plan, each shuffle shows up as an `Exchange`.

### Q12. What is the difference between a job, a stage and a task?

**Answer:** An action creates a job. A job is split into stages wherever a shuffle is needed. Each stage runs as many tasks as it has partitions, one task per partition, and each executor core runs one task at a time.

### Q13. What is a partition in Spark?

**Answer:** A partition is a slice of the data that one task processes. The number of partitions decides how much parallel work is possible. When reading files, Spark creates partitions of up to 128 MB by default; after a shuffle, it uses `spark.sql.shuffle.partitions`, which is 200 by default, and AQE can merge small ones.

### Q14. What is the difference between client mode and cluster mode?

**Answer:** In client mode, the driver runs on the machine that submitted the job, so the output appears in your terminal, which is good for interactive work. In cluster mode, the driver runs inside the cluster, so the job keeps running even if the submitting machine disconnects, which suits production. On Dataproc, jobs run their driver on the master node by default.

### Q15. Which file formats can Spark read, and which do you prefer for analytics?

**Answer:** Spark reads CSV, JSON, Parquet, ORC, Avro, text and more. For analytics I prefer Parquet: it is columnar and compressed, and it stores the schema inside the file. Spark reads only the needed columns and can skip row groups using min and max statistics, so queries read far less data than with CSV.

## Level 2: Working knowledge

### Q16. Why do you use an explicit schema instead of `inferSchema`?

**Answer:** `inferSchema` makes Spark scan the data an extra time, it can guess wrong types, like money as `double` or an ID with leading zeros as a number, and its guess can change when a file changes, which breaks later steps. An explicit `StructType` schema is faster, gives stable types such as `DecimalType(10, 2)` for amounts, and documents the contract with the source system.

### Q17. What are the CSV read modes, and how do you catch bad rows?

**Answer:** PERMISSIVE, the default, keeps a malformed row and sets the bad value to NULL. DROPMALFORMED silently drops it, and FAILFAST stops the job. In production I use PERMISSIVE with a `_corrupt_record` column in the schema and the `columnNameOfCorruptRecord` option, so the raw text of a broken line is kept, and I send those rows to quarantine.

**If they dig deeper:** Spark refuses a query that uses only the corrupt-record column straight from the file, so I cache the DataFrame before filtering on that column.

### Q18. What are the save modes, and why is `append` risky in a daily job?

**Answer:** The modes are `errorifexists` (the default), `append`, `overwrite` and `ignore`. With `append`, a re-run of the same day writes the rows again, so that day's totals double. A daily job should overwrite only its own date partition, which makes re-runs safe.

### Q19. What does `partitionBy` do when writing?

**Answer:** `df.write.partitionBy("sale_date")` writes one folder per date, like `sale_date=2025-03-01/`, and the date is stored in the folder name instead of inside the files. Later reads that filter on the date open only the matching folders, which is partition pruning. It is different from `repartition`, which changes in-memory partitions during the job.

### Q20. What is dynamic partition overwrite?

**Answer:** By default, `mode("overwrite")` with `partitionBy` is static: it deletes every partition under the path before writing. With `spark.sql.sources.partitionOverwriteMode` set to `dynamic`, Spark replaces only the partitions that appear in the new data and keeps all others. That is how a daily job re-runs one date without wiping the history.

### Q21. What is the difference between `repartition` and `coalesce`?

**Answer:** `repartition` does a full shuffle and gives evenly sized partitions; it can increase or decrease the count, and it can partition by a column. `coalesce` only merges existing partitions without a full shuffle, so it is cheaper, but it can only reduce the count and may leave partitions uneven. I use `coalesce` to cut the file count at the end, and `repartition("sale_date")` before a partitioned write.

### Q22. What is the difference between `distinct()` and `dropDuplicates()`?

**Answer:** `distinct()` removes rows identical in every column, and `dropDuplicates()` with no arguments does the same. `dropDuplicates(["sale_id"])` keeps one row per key even if other columns differ, but which row it keeps is not defined. When I need the latest version of a record, I use a window function instead.

### Q23. How do you keep the latest record per key?

**Answer:** I use `row_number()` over a window partitioned by the key and ordered by a timestamp descending, then keep the rows where the number is 1. For example: `Window.partitionBy("sale_id").orderBy(F.col("loaded_at").desc())`. This is deterministic, unlike `dropDuplicates` on the key.

### Q24. What is the difference between `row_number`, `rank` and `dense_rank`?

**Answer:** They differ only on ties. If two rows tie for 4th place, `row_number` gives them 4 and 5, `rank` gives both 4 and then skips to 6, and `dense_rank` gives both 4 and continues with 5. With `row_number`, I always add a tie-breaker column so the result does not change between runs.

### Q25. What is a broadcast join, and when do you use it?

**Answer:** In a broadcast join, Spark copies the small table to every executor, so each task joins its part of the big table locally and the big table is never shuffled. Spark does it automatically when a table is below `spark.sql.autoBroadcastJoinThreshold`, 10 MB by default, and I can force it with `F.broadcast(df)`. I use it for small lookup tables like stores and products.

### Q26. What join strategies does Spark use?

**Answer:** The main three are broadcast hash join, sort-merge join and shuffle hash join. Broadcast hash join copies the small side to all executors. Sort-merge join, the default for two large tables, shuffles both sides by the key, sorts them and merges them. Shuffle hash join shuffles both sides and builds a hash table from the smaller side in each partition, without sorting.

### Q27. What is the difference between `cache()` and `persist()`?

**Answer:** Both keep a computed DataFrame for reuse. `cache()` uses the default storage level, which for a PySpark DataFrame is memory and disk; `persist()` lets me choose the level, such as `MEMORY_ONLY` or `DISK_ONLY`. Both are lazy, so the data is stored by the first action, and I call `unpersist()` when I am done.

### Q28. What is a UDF, and why are Python UDFs slow?

**Answer:** A UDF is my own Python function wrapped so Spark can apply it to a column. Python UDFs are slow because every row is serialized, sent from the JVM to a Python worker, processed and sent back, and Catalyst cannot optimize inside the function. Pandas UDFs are faster because they move whole batches through Apache Arrow, but built-in functions are always the first choice.

### Q29. What are the Catalyst optimizer and Tungsten?

**Answer:** Catalyst is Spark SQL's optimizer: it turns my DataFrame code or SQL into a logical plan, improves it with rules like predicate pushdown and column pruning, and picks a physical plan. Tungsten is the execution engine: it stores data in a compact binary format, manages memory itself, and generates fast code for whole stages. Together they make DataFrame code fast even when written in Python.

### Q30. How do you handle nulls in PySpark?

**Answer:** First I measure them, for example by summing `isNull()` for each column. Then I decide per column: required values that are missing, like qty, go to quarantine with a reason; optional ones can get a business-approved default with `na.fill` or `coalesce`. I avoid filling required fields with zero, because it hides broken data.

### Q31. What is Adaptive Query Execution (AQE)?

**Answer:** AQE re-plans a query at runtime using the real data sizes after each shuffle. It merges small shuffle partitions, switches a sort-merge join to a broadcast join when one side turns out small, and splits skewed partitions in sort-merge joins. It is on by default since Spark 3.2.

### Q32. What is the difference between `union` and `unionByName`?

**Answer:** Both stack two DataFrames without removing duplicates. `union` matches columns by position, so if one file has its columns in a different order, values land in the wrong columns silently. `unionByName` matches by column name, and `allowMissingColumns=True` fills missing columns with NULL.

## Level 3: Advanced and scenario questions

### Q33. How do you optimize a slow Spark job?

**Answer:** First I measure in the Spark UI to find the slowest stage. Then I apply the usual checklist: filter early and select only needed columns, use Parquet with partition pruning, replace Python UDFs with built-ins, broadcast small tables, set sensible shuffle partitions, avoid `collect()` on big data, cache only reused DataFrames, and avoid small files. I change one thing at a time and measure again.

### Q34. What is data skew, and how do you fix it?

**Answer:** Skew means a few keys hold most of the rows, so a few tasks do most of the work and the stage waits for them. I spot it in the Spark UI when the maximum task time is far above the median, and confirm it by counting rows per key. Fixes are broadcasting the small side, letting AQE split skewed join partitions, sending NULL or junk keys to quarantine before the join, or salting the hot key.

**If they dig deeper:** Salting adds a random number from 0 to N−1 to the big side's key and copies each row of the small side N times, once per salt, then joins on key plus salt. The hot key's rows are spread over N partitions.

### Q35. A job fails with a driver `OutOfMemoryError` right after a `collect()`. What happened?

**Answer:** `collect()` pulled the whole DataFrame into the driver, which is one machine with limited memory. The fix is not to bring big data to the driver at all: write the result to storage, aggregate it first, or look at a sample with `take(n)` or `show()`. The same applies to `toPandas()` and to broadcasting a table that is too big.

### Q36. Your job fails with "Container killed by YARN for exceeding memory limits". What do you do?

**Answer:** It means the executor used more memory outside the JVM heap than YARN allowed; in PySpark, Python worker processes are a common cause. I raise `spark.executor.memoryOverhead`, reduce cores per executor if needed, and replace Python UDFs with built-in functions. I also check for skew, because one huge partition can push an executor over its limit.

### Q37. The output folder for each day contains hundreds of tiny files. Why, and how do you fix it?

**Answer:** Spark writes one file per task per partition folder, so a DataFrame with many partitions writes many small files into every date folder. Small files slow down every later read, because each file must be listed and opened. I fix it with `repartition("sale_date")` before the partitioned write, so each date gets one file, or `coalesce` to a sensible number.

### Q38. A stage has been stuck at 199 of 200 tasks for 30 minutes. What is going on?

**Answer:** Almost certainly skew: one partition holds far more data than the others. I open the stage in the Spark UI, compare median and maximum task duration and shuffle read size, then count rows per join or group key to find the hot key, often a NULL or default value. Then I apply a skew fix, such as quarantining bad keys before the join, a broadcast, or salting.

### Q39. After a join, your row count is higher than the input. Why?

**Answer:** The other table has duplicate keys, so each input row matched more than one row; this is row explosion. I check the join key's uniqueness with `groupBy(key).count().filter("count > 1")`, then fix the lookup table, for example by keeping the latest row per key. I also add a row-count check after joins in the pipeline.

### Q40. How would you size executors for worker nodes with 16 cores and 64 GB of memory?

**Answer:** I leave about 1 core and some memory for the operating system and cluster services, which leaves 15 cores and roughly 56 GB. With about 5 cores per executor, that is 3 executors per node, each with roughly 16 GB of executor memory plus about 2 GB of overhead. On Dataproc, sensible defaults and dynamic allocation are already set, so I tune only when the Spark UI shows a problem.

### Q41. How do you choose `spark.sql.shuffle.partitions`?

**Answer:** The default is 200. I aim for shuffle partitions of roughly 100 to 200 MB, so I divide the shuffled data size by that target, and keep the number at least a few times the total core count. With AQE on, I can set a generous number and let AQE merge small partitions at runtime.

### Q42. Why does `F.floor(F.col("x") * 100) / 100` turn 1.13 into 1.12, and how do you fix it?

**Answer:** A double stores 1.13 only approximately, so 1.13 × 100 becomes 112.99999999999999, and `floor` gives 112. The fix is to cast to an exact decimal first: `(F.floor(F.col("x").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)")`, which keeps 1.13. The scale must hold every digit, because the cast rounds anything beyond it: with `decimal(20,6)`, 4.999999999999 would become 5.00, which breaks a "never round up" rule.

### Q43. Why is `cast("decimal(18,2)")` alone not enough to truncate to 2 decimals?

**Answer:** Casting to a decimal type rounds half up, so 4.918273645123 becomes 4.92, not 4.91. If the business rule is truncation, never rounding up, I must use the floor-based decimal-safe expression and then cast the result to `DECIMAL(18,2)` for storage.

### Q44. What is the difference between `cache()` and `checkpoint()`?

**Answer:** `cache()` keeps the data in memory or on local disk but keeps the full lineage, so lost partitions are recomputed from the start. `checkpoint()` writes the data to reliable storage and cuts the lineage. I use checkpoints for very long lineages, such as iterative jobs, and Structured Streaming uses checkpoints to remember its progress.

## Questions about your CV

### Q45. Why did you use PySpark for the Fairway Stores pipeline?

**Answer:** The data is large: about 300 stores, around 4 million sales rows and about 2.5 million inventory rows every day, roughly 2 GB of raw CSV. On top of that, the job joins master data, aggregates, and must finish in a nightly window. PySpark on Dataproc lets me process that in parallel on a cluster, while I write the logic in Python and SQL.

### Q46. Walk me through your PySpark job, step by step.

**Answer:** First, I read the day's sales and inventory files from the GCS raw bucket with an explicit schema. Second, I cleanse: trim strings, cast types, standardize dates, handle nulls, and send rows that fail the rules, like a null qty or amount, an unknown store or a negative quantity, to a quarantine path. Third, I deduplicate: drop exact duplicates and keep the latest record per `sale_id`. Fourth, I broadcast-join store and product master data, derive region, category and the business date, apply the client's rules and aggregate to the daily store-SKU level. Fifth, I write curated Parquet to GCS, partitioned by date with dynamic partition overwrite. Finally, my BigQuery validation SQL checks the output before anyone uses it.

### Q47. How did you optimize your daily load?

**Answer:** I broadcast the small store and product tables, filtered early and selected only the needed columns, used partition pruning on the date, and replaced Python UDFs with built-in functions. I also cached a DataFrame that several aggregations reused, tuned `spark.sql.shuffle.partitions`, and repartitioned before writing to avoid many small files. The daily load went from about 50 minutes to about 30 minutes, with fewer failed runs and re-runs.

### Q48. How did you implement Precision Truncate in the Safety Stock merger?

**Answer:** The Safety Stock merger joins forecast quantities with safety stock values for each store-SKU-day, and the values had long decimals, like 4.918273645123. The client agreed to keep 2 decimals by truncating, never rounding up. I implemented decimal-safe truncation: cast to a decimal type first, then floor at 2 decimals, and store as `DECIMAL(18,2)`, which avoids the float trap where 1.13 becomes 1.12. I validated it in BigQuery: the same row count before and after, every value within 0.01 of the original, no new nulls, and I compared the totals. The output for that table became about 25% smaller.

### Q49. How do you handle duplicates when a store resends its file?

**Answer:** My BigQuery validation once showed one store's sales doubled for a day, because the store system had resent its file. Since then, the job drops exact duplicates and also keeps only the latest record per `sale_id`, using `row_number()` over a window ordered by load time. The duplicate-key check in the validation script makes sure it cannot happen silently again.

### Q50. What cluster did your job run on, and how is it managed?

**Answer:** Each run uses a Dataproc cluster of 1 master and 4 workers, created by a Dataproc workflow template and deleted when the run finishes, so we pay only while the job runs. Cloud Scheduler triggers the workflow template every day at about 2 AM, and one run takes about 30 minutes. YARN on that cluster manages the executors, and Jenkins deploys the job code to `gs://retail-code/`.

---
⬅️ Previous: [Cheat sheet](09_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Google Cloud (GCS, Dataproc, BigQuery)](../07_Google_Cloud_GCS_Dataproc_BigQuery/README.md)
