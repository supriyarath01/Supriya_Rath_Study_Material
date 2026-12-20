# Rapid-Fire Questions

> **Group:** 14 · Final Revision and Mock Interviews · **Study time:** about 45 minutes
>
> **How to use this file:** Cover the Answer column. Read each question and answer out loud within 5 seconds. Mark every miss, then repeat the missed questions until you answer them at once.

## 01 · Retail Domain Basics

| # | Question | Answer |
|---|---|---|
| 1 | What is a SKU? | A stock keeping unit: the code for one exact version of a product, like "Milk 1L". Stock and sales are tracked per SKU. |
| 2 | What are on-hand, on-order and in-transit stock? | On-hand is in the store now, on-order is ordered but not shipped, in-transit is on the way. Together: available stock. |
| 3 | What is a stock-out, and why is overstock also bad? | A stock-out is zero units on hand, so sales are lost. Overstock locks up cash and storage, and fresh goods expire. |
| 4 | What is the usual grain of retail planning data? | Store × SKU × day: one row per store, product and day. |
| 5 | What is replenishment? | Deciding how much stock of each SKU to send to each store, and when. |
| 6 | What is lead time? | The time between placing an order and having the stock on the shelf, for example 2 days. |
| 7 | What is safety stock? | Extra buffer stock for demand above the forecast or late deliveries. A common formula is Z × σ × √(lead time). |
| 8 | How do you calculate a reorder point? | Daily forecast × lead time + safety stock. For store 101's milk: about 27.47 units, and it holds 25, so order now. |
| 9 | What is days of cover? | On-hand stock ÷ average daily demand: how many days the stock will last. Store 101's milk: 25 ÷ 11.28 ≈ 2.22 days. |
| 10 | What is the Safety Stock merger? | A Spark step after forecasting that joins forecast quantities with safety stock values for each store, SKU and day. |
| 11 | Truncate or round 4.918 to 2 decimals? | Truncating gives 4.91, because it cuts and never rounds up. Rounding gives 4.92. The client chose truncation. |

## 02 · Python for Data Engineering

| # | Question | Answer |
|---|---|---|
| 12 | Why is `0.1 + 0.2` not `0.3` in Python? | Floats are binary approximations, so it gives 0.30000000000000004. Use `Decimal`, built from strings, for exact business values. |
| 13 | List vs tuple? | Both are ordered. A list can change; a tuple cannot, so a tuple can be a dict key, like `(store_id, sku_id)`. |
| 14 | Why check membership in a set instead of a list? | A set uses a hash, so a lookup stays fast at any size. A list checks items one by one. |
| 15 | What is wrong with the default argument `items=[]`? | The list is created once, when `def` runs, so every call shares it. Use `None` and create the list inside. |
| 16 | What type is every value from `csv.DictReader`? | A string, and an empty field is `''`, not `None`. Check for `''`, then convert with `int()` or `float()`. |
| 17 | What does `if __name__ == "__main__":` do? | It runs the code below it only when the file is run directly, not when imported, so tests can import the functions. |
| 18 | Why `logging` instead of `print` in a pipeline? | Log lines carry a time, a level and a logger name; you can hide DEBUG and send logs to Cloud Logging. |
| 19 | What is a generator? | A function that uses `yield` to hand out one value at a time, so it processes huge files with little memory. It works only once. |
| 20 | What is a decorator? | A function that wraps another function to add behavior, like timing or retries with backoff, without changing its code. |
| 21 | Why does `qty` load as `float64` in Pandas? | Sale 8 has an empty qty, stored as NaN, and NaN is a float. Convert back with `astype("int64")` after handling it. |
| 22 | How do you find orphan rows in Pandas? | A left `merge` with `indicator=True`, keeping `left_only` rows, or `~df["store_id"].isin(...)`. Both find store 999. |
| 23 | Pandas or PySpark? | Pandas when the data fits one machine's memory; PySpark for big or growing data, like 4 million sales rows a day. |

## 03 · SQL and MySQL

| # | Question | Answer |
|---|---|---|
| 24 | WHERE vs HAVING? | WHERE filters rows before grouping. HAVING filters groups after GROUP BY, so it can use aggregates. |
| 25 | What is the logical order of a query? | FROM, JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT. |
| 26 | `COUNT(*)` vs `COUNT(col)`? | `COUNT(*)` counts all rows; `COUNT(col)` skips NULLs. On raw sales: 12 rows, but 11 for qty. |
| 27 | DELETE vs TRUNCATE vs DROP? | DELETE removes chosen rows and can roll back. TRUNCATE quickly empties the table. DROP removes the table itself. |
| 28 | Why does `WHERE qty = NULL` return nothing? | Any comparison with NULL is unknown, which WHERE treats as false. Use `IS NULL`. |
| 29 | How do you find sales from stores missing in `stores`? | An anti join: LEFT JOIN `stores` and keep rows where the store side IS NULL, or NOT EXISTS. Both find store 999. |
| 30 | Why avoid `NOT IN` with a subquery? | If the subquery returns even one NULL, NOT IN returns no rows at all, with no error. Use NOT EXISTS. |
| 31 | UNION vs UNION ALL? | UNION removes duplicate rows; UNION ALL keeps every row and is faster. |
| 32 | ROW_NUMBER, RANK, DENSE_RANK for 100, 100, 90? | ROW_NUMBER: 1, 2, 3. RANK: 1, 1, 3. DENSE_RANK: 1, 1, 2. |
| 33 | How do you keep the latest record per sale_id? | `ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY loaded_at DESC)` in a CTE, then keep row number 1. |
| 34 | What makes a filter sargable? | The indexed column stays alone in the comparison, so an index can be used. Use a date range, not `YEAR(sale_date) = 2025`. |
| 35 | InnoDB vs MyISAM? | InnoDB, the default, has transactions, row-level locks, foreign keys and crash recovery. MyISAM has none of these. |

## 04 · DBMS and Operating Systems

| # | Question | Answer |
|---|---|---|
| 36 | Super key vs candidate key vs primary key? | A super key identifies rows uniquely; a candidate key is a minimal super key; the primary key is the chosen candidate key. |
| 37 | What is a foreign key? | A column whose value must exist in another table's key, like `inventory.store_id` pointing to `stores.store_id`. |
| 38 | 1NF, 2NF and 3NF in one line each? | 1NF: atomic values. 2NF: no partial dependency on a composite key. 3NF: no transitive dependency between non-key columns. |
| 39 | What does ACID stand for? | Atomicity (all or nothing), consistency (rules hold), isolation (no half-done views), durability (survives a crash). |
| 40 | What is MySQL InnoDB's default isolation level? | REPEATABLE READ. Its MVCC snapshots and gap locks also prevent most phantom reads. |
| 41 | Dirty read vs phantom read? | A dirty read sees another transaction's uncommitted change. A phantom read finds new rows when the same query runs again. |
| 42 | Clustered vs non-clustered index? | A clustered index stores the rows in index order, one per table (InnoDB's primary key). A secondary index is separate and points to rows. |
| 43 | Process vs thread? | A process is a running program with its own memory. Threads run inside a process and share its memory. |
| 44 | The four conditions for a deadlock? | Mutual exclusion, hold and wait, no preemption, circular wait. Break one, for example by always locking in the same order. |
| 45 | Which scheduling algorithm minimizes average waiting time? | Shortest Job First. For bursts 6, 3 and 1, SJF averages 1.67 against 5.00 for FCFS. |
| 46 | What is thrashing? | Memory is so overloaded that the OS keeps swapping pages between RAM and disk and does almost no useful work. |

## 05 · Data Engineering Concepts

| # | Question | Answer |
|---|---|---|
| 47 | What is a data pipeline? | Automated steps that move data from where it is created to where it is used: read, clean, transform, write, validate. |
| 48 | What are the five stages of the data lifecycle? | Generate, ingest, store, transform, serve. |
| 49 | Batch vs streaming? | Batch processes data at fixed times, with minutes to hours of delay; streaming within seconds. Hourly is still batch. |
| 50 | ETL vs ELT? | ETL transforms in a separate engine, like Spark, then loads. ELT loads raw data first and transforms it inside the warehouse with SQL. |
| 51 | Full load vs incremental load? | A full load copies everything every run; an incremental load copies only new or changed rows. |
| 52 | What is a high-water mark? | The last successfully loaded date or timestamp. Move it only after the load succeeds. |
| 53 | What is a quarantine? | A separate place for rejected rows, kept with a reason, so nothing is silently dropped. |
| 54 | What is the medallion architecture? | Bronze for raw data, silver for clean and validated data, gold for business-ready tables. |
| 55 | What is an idempotent pipeline? | Running it twice gives the same result as running it once: overwrite the run date's partition, never blindly append. |
| 56 | Why Parquet over CSV for analytics? | It is columnar, compressed and stores its schema, so column pruning and predicate pushdown read far less data. |
| 57 | Fact table vs dimension table? | A fact table holds measures and keys, like sales amount. A dimension table holds context: store, product, date. |
| 58 | What is SCD type 2? | A changed dimension row gets a new row with a new surrogate key and `valid_from`, `valid_to`, `is_current`, keeping full history. |

## 06 · Apache Spark and PySpark

| # | Question | Answer |
|---|---|---|
| 59 | Driver vs executors? | The driver builds the plan and schedules tasks. Executors are JVM processes on the workers that run the tasks. |
| 60 | Transformation vs action? | Transformations, like `select`, `filter` and `join`, are lazy. Actions, like `show`, `count`, `collect` and `write`, run the work. |
| 61 | What is lazy evaluation? | Spark records the steps in a plan and runs nothing until an action, so Catalyst can optimize the whole plan. |
| 62 | Narrow vs wide transformation? | Narrow works within each partition, like `filter`. Wide needs a shuffle across partitions, like `groupBy`, `join` or `distinct`. |
| 63 | What is the default for `spark.sql.shuffle.partitions`? | 200. Adaptive Query Execution can merge small partitions at runtime. |
| 64 | What is a broadcast join? | Spark copies a small table to every executor, so the big table is not shuffled. It happens automatically below 10 MB by default. |
| 65 | `repartition` vs `coalesce`? | `repartition` does a full shuffle and can go up or down. `coalesce` only merges partitions, goes down only, and is cheaper. |
| 66 | Why an explicit schema instead of `inferSchema`? | No extra scan of the data, stable and correct types like `DecimalType` for money, and a clear contract with the source. |
| 67 | What is dynamic partition overwrite? | With `partitionOverwriteMode` set to `dynamic`, an overwrite replaces only the partitions in the new data, so re-running a date is safe. |
| 68 | Why are Python UDFs slow? | Every row travels between the JVM and a Python worker, and Catalyst cannot optimize inside the function. Prefer built-ins. |
| 69 | How do you spot data skew? | In the Spark UI, the slowest task takes far longer than the median. Fix it with a broadcast, AQE skew join or salting. |
| 70 | Why does `F.floor(x * 100) / 100` turn 1.13 into 1.12? | A double stores 1.13 as 1.12999…, so 1.13 × 100 is 112.99999999999999. Cast to decimal first, then floor. |

## 07 · Google Cloud (GCS, Dataproc, BigQuery)

| # | Question | Answer |
|---|---|---|
| 71 | What is a service account? | An identity for a program, not a person. A pipeline runs as one with only the roles it needs, and no key files in the code. |
| 72 | Are there folders in GCS? | No. GCS has a flat namespace; a "folder" like `sales/dt=2025-03-01/` is just a prefix of object names. |
| 73 | GCS storage classes and their minimum storage durations? | Standard (none), Nearline (30 days), Coldline (90 days), Archive (365 days). Colder is cheaper to store but costlier to read. |
| 74 | What is Dataproc? | Google's managed Spark and Hadoop service: clusters of VMs with Spark preinstalled, created in minutes and deleted after use. |
| 75 | What is a Dataproc workflow template? | A saved cluster plus jobs. Instantiating it creates the cluster, runs the jobs in order, and deletes the cluster, even on failure. |
| 76 | How do you pass your own arguments to a Dataproc PySpark job? | After a lone `--` in `gcloud dataproc jobs submit pyspark`, for example `-- --run-date=2025-03-01`. |
| 77 | Why pin the Dataproc image version? | The image decides the Spark version (2.2 ships Spark 3.5), so pinning stops a new default from changing a running pipeline. |
| 78 | What is a slot in BigQuery? | A unit of compute, CPU and memory, that runs part of a query. On-demand shares a pool; capacity pricing reserves slots. |
| 79 | How is BigQuery on-demand compute priced? | By bytes scanned per query, with the first 1 TiB per month free. Storage is charged separately. |
| 80 | Does `LIMIT` make a BigQuery query cheaper? | No, the scan still happens. Select fewer columns and filter on the partition column instead. |
| 81 | Partitioning vs clustering in BigQuery? | Partitioning splits a table by one column, usually a date. Clustering sorts data inside partitions by up to 4 columns. |
| 82 | External table vs native table? | An external table reads files in GCS: always fresh, but slower. A native table stores data in BigQuery: fastest, with caching and DML. |

## 08 · Databricks and Delta Lake

| # | Question | Answer |
|---|---|---|
| 83 | What is Databricks? | A cloud data and AI platform built around Apache Spark by Spark's creators. It runs on AWS, Azure and Google Cloud. |
| 84 | What is a lakehouse? | Cheap lake storage plus warehouse features like ACID transactions, schemas and governance, given by Delta Lake and Unity Catalog. |
| 85 | What is Delta Lake? | Parquet files plus a `_delta_log` transaction log, which adds ACID, MERGE, schema enforcement and time travel. |
| 86 | What is in the `_delta_log`? | One JSON commit file per version, listing added and removed data files, with a checkpoint file every 10 commits. |
| 87 | All-purpose compute vs job compute? | All-purpose is for interactive notebooks. Job compute is created for a job run and deleted after; it is cheaper for production. |
| 88 | What is Unity Catalog? | Databricks' governance layer: three-level names (catalog.schema.table), permissions with GRANT, lineage and audit logs. |
| 89 | Managed table vs external table? | For a managed table, Unity Catalog owns the files and DROP deletes them. For an external table, DROP removes only the definition. |
| 90 | What does MERGE INTO do? | Updates matching rows and inserts new ones in one transaction. It suits late corrections and is idempotent. |
| 91 | What is VACUUM's default retention? | 7 days (168 hours). After VACUUM, time travel to versions that needed the deleted files fails. |
| 92 | What is Auto Loader? | The `cloudFiles` source that loads only new files, tracked in a checkpoint. With `availableNow`, it runs as an incremental batch. |
| 93 | Where have you used Databricks? | My production Spark runs on Dataproc. Databricks runs the same Spark, and I have hands-on practice with Delta, MERGE, time travel and jobs. |

## 09 · Real-Time Streaming: Kafka and ActiveMQ

| # | Question | Answer |
|---|---|---|
| 94 | Queue vs topic? | A queue gives each message to exactly one consumer. A topic gives every subscriber its own copy. |
| 95 | At-most-once vs at-least-once? | At-most-once may lose messages but never duplicates. At-least-once never loses but may duplicate, because it acks after processing. |
| 96 | How do you get exactly-once results? | At-least-once delivery plus an idempotent consumer or sink, for example skipping repeated message IDs or writing with MERGE. |
| 97 | Topic, partition and offset? | A topic is a named stream, partitions are ordered logs inside it, and an offset is a record's position. Order holds within a partition. |
| 98 | Why key Kafka records by store_id? | The same key always goes to the same partition, so each store's events stay in order. |
| 99 | What is a consumer group? | Consumers that share a topic's work; each partition is read by exactly one consumer in the group. |
| 100 | What does `acks=all` mean? | The producer waits until all in-sync replicas have the record. It is the safest setting and the default since Kafka 3.0. |
| 101 | What is a watermark in Structured Streaming? | How late an event may arrive: older events are dropped, and old window state is freed. |
| 102 | What is the streaming checkpoint for? | It stores the offsets read, the finished micro-batches and the state, so a restarted query continues where it stopped. |
| 103 | What is a dead letter queue? | Where poison messages go after all retries, so they block nothing and are not lost. ActiveMQ's default is `ActiveMQ.DLQ`. |
| 104 | Which two queues does your message bridge use? | Outbound `etl.job.status` for JSON status messages, and inbound `etl.job.trigger` for "files ready" or "re-run" requests. |

## 10 · AI and Data Science

| # | Question | Answer |
|---|---|---|
| 105 | What are the four types of analytics? | Descriptive (what happened), diagnostic (why), predictive (what will happen) and prescriptive (what to do). |
| 106 | Regression vs classification? | Regression predicts a number, like units sold. Classification predicts a category, like chart or table. |
| 107 | Is logistic regression a regression model? | No. Despite its name, it is a classification model that predicts class probabilities. |
| 108 | What is overfitting? | Great scores on training data but poor scores on new data. Fix it with a simpler model, more data or regularization. |
| 109 | MAE vs RMSE? | MAE is the average absolute error. RMSE is the square root of the mean squared error and punishes big errors more. Both are in label units. |
| 110 | Precision vs recall? | Precision: of the items predicted for a class, how many are right. Recall: of the real items, how many were found. F1 combines both. |
| 111 | Encoder vs decoder vs encoder-decoder models? | Encoders like DistilBERT understand and classify, decoders like GPT generate text, and encoder-decoders like T5 transform text, as in text-to-SQL. |
| 112 | What is fine-tuning? | Training a pre-trained model a little more, on a small labeled dataset, for one specific task. |
| 113 | Why is Text-to-SQL hard? | Questions are ambiguous, the model must know the schema, it can invent columns, dialects differ, and bad queries can be unsafe or costly. |
| 114 | What is an AI agent? | A model with tools, memory and a loop: plan, act, observe. Tool calling lets it ask the application to run a tool. |
| 115 | Your intent classifier in numbers? | DistilBERT fine-tuned on about 400 labeled questions with 3 intents, reaching about 90% accuracy on a held-out test set. |

## 11 · Java

| # | Question | Answer |
|---|---|---|
| 116 | JDK vs JRE vs JVM? | The JVM runs bytecode, the JRE adds the standard libraries, and the JDK adds developer tools like `javac`. |
| 117 | What does "write once, run anywhere" mean? | `javac` compiles code to bytecode, which runs on any JVM, on any operating system, without recompiling. |
| 118 | `==` vs `.equals()` for Strings? | `==` compares references; `.equals()` compares the text. Always compare Strings with `.equals()`. |
| 119 | Why use `StringBuilder`? | Strings are immutable, so `+` in a loop creates a new object each time. `StringBuilder` changes one buffer in place. |
| 120 | What are the four pillars of OOP? | Encapsulation, inheritance, polymorphism and abstraction. |
| 121 | Overloading vs overriding? | Overloading: same name, different parameters, chosen at compile time. Overriding: a child redefines a parent method, chosen at runtime. |
| 122 | Abstract class vs interface? | An abstract class can hold state and constructors, and a class extends only one. An interface is a contract, and a class can implement many. |
| 123 | What is the `equals()`/`hashCode()` contract? | Equal objects must have equal hash codes. Override both, or a HashSet can keep duplicates. |
| 124 | Checked vs unchecked exceptions? | Checked ones, like `IOException` and `SQLException`, must be caught or declared. Unchecked ones extend `RuntimeException`. |
| 125 | Why use `PreparedStatement`? | Values are sent separately from the SQL, which blocks SQL injection and lets the database reuse the plan. |
| 126 | How did your Java project save an order? | In one JDBC transaction: auto-commit off, insert the order and its items, commit, and roll back on any error. |

## 12 · Git, Jenkins, CI/CD, AI Tools and Agile

| # | Question | Answer |
|---|---|---|
| 127 | `git fetch` vs `git pull`? | `fetch` downloads new commits without changing your files. `pull` fetches and then merges them into your branch. |
| 128 | Merge vs rebase? | Merge keeps the true history with a merge commit. Rebase replays commits for a straight line and rewrites their IDs. |
| 129 | `git reset` vs `git revert`? | `reset` moves the branch back and rewrites local history. `revert` adds a new commit that undoes an old one, safe on shared branches. |
| 130 | A key was committed to Git. What do you do? | Treat it as leaked: disable it, create a new one, add the pattern to `.gitignore`, and prefer attached service accounts. |
| 131 | CI vs continuous delivery vs continuous deployment? | CI builds and tests every change. Delivery makes it releasable with one approval. Deployment releases it automatically. |
| 132 | Jenkins freestyle job vs pipeline job? | A freestyle job is set up by clicking in the UI. A pipeline job is code in a `Jenkinsfile` stored in Git. |
| 133 | How do you test PySpark code? | Small functions tested with pytest on a local SparkSession and tiny edge-case data. Jenkins runs the tests on every change. |
| 134 | What must you never paste into an AI tool? | Client data, credentials or keys, and confidential code, unless the company has approved the tool. |
| 135 | What are the Scrum roles and events? | Product Owner, Scrum Master and Developers. Sprint planning, daily scrum, sprint review and retrospective. |
| 136 | Acceptance criteria vs Definition of Done? | Acceptance criteria belong to one story. The Definition of Done is the checklist that every story must meet. |
| 137 | How do you troubleshoot a data issue? | Reproduce it, check the inputs, read the logs, isolate the step, fix, validate, and communicate. |

## 13 · Your Projects Explained

| # | Question | Answer |
|---|---|---|
| 138 | How is "Tell me about yourself" structured? | Present (role and main work), then past (internship and education), then why this role. |
| 139 | Your Fairway Stores pipeline in one line? | A daily PySpark job on Dataproc: reads GCS files, cleans, quarantines, dedupes, transforms, and writes date-partitioned Parquet for planning and reports. |
| 140 | How much data does it handle? | About 300 stores, around 4 million sales rows and 2.5 million inventory rows a day, roughly 2 GB of raw CSV. |
| 141 | What does it run on, and how long does it take? | A workflow template creates a cluster of 1 master and 4 workers per run, then deletes it. A run takes about 30 minutes. |
| 142 | How is it scheduled and deployed? | Cloud Scheduler triggers it daily at about 2 AM. Jenkins runs the tests and copies the job code to `gs://retail-code/`. |
| 143 | How are re-runs made safe? | Each run processes one business date and writes with dynamic partition overwrite, so a re-run replaces only that date. |
| 144 | What do your validation scripts check? | Row-count reconciliation, duplicate and null keys, qty above 0, amount = qty × price within 0.01, totals, every store present, partition exists. |
| 145 | Which mismatch did validation catch? | One store's sales doubled for a day because its file was resent. It led to the rule "keep the latest record per sale_id". |
| 146 | What did Precision Truncate deliver? | 2-decimal values by truncating decimal-safely, stored as DECIMAL(18,2), on 2 to 3 million rows a day. Output about 25% smaller. |
| 147 | Isn't truncation data loss? | No: the same row count, no new nulls, and every value within 0.01 of the original, at the 2-decimal business precision. |
| 148 | How is the message bridge reliable? | Persistent messages, ack after success, retries with backoff, redelivery to the DLQ, message-ID idempotency and structured logs. |
| 149 | What did your optimization achieve? | The daily load went from about 50 to about 30 minutes, with fewer failed runs, and BigQuery reports scan much less data. |
| 150 | How did you validate the AI agent? | With about 50 test questions with known answers: I compared its query results with the expected results and checked the charts. |

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Mock interview 1: Python, SQL, DBMS and OS](02_Mock_Interview_1_Python_SQL_DBMS.md)
