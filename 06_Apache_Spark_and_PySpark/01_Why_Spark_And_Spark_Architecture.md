# Why Spark, and Spark Architecture

> **Group:** 06 · Apache Spark and PySpark · **Lesson 1 of 7** · **Study time:** about 40 minutes
>
> **You will learn:**
> - why one machine is not enough for big data, and how distributed computing helps
> - what MapReduce was, and why Spark is faster
> - the parts of a Spark cluster: driver, executors and cluster manager
> - how Spark splits your program into jobs, stages and tasks
> - how to install PySpark and run your first program on the practice data

## 1. The big picture, in plain words

Your Fairway Stores pipeline handles around 4 million sales rows and about 2.5 million inventory rows every day, roughly 2 GB of raw CSV. A laptop with Pandas might manage one day. But reports need months of history, joins multiply the work, and the job must finish in a fixed time window every night. One machine has a fixed amount of memory and CPU. Sooner or later, the data outgrows it.

There are two ways to get more power. **Scaling up** means buying a bigger machine; it gets expensive fast, and there is always a limit. **Scaling out** means using many ordinary machines together. **Distributed computing** is the second way: a **cluster** (a group of machines, each called a **node**) splits the data into pieces and works on all pieces at the same time.

**Apache Spark** is an open-source engine for distributed data processing. You write the logic once, and Spark splits the data, sends the work to the machines, handles failures and collects the results. **PySpark** is the Python interface to Spark.

> 💡 **Analogy:** One teacher checking 10,000 exam papers needs a week. Give 20 teachers a pile each, and the checking is done in an afternoon. Each pile is a **partition**: a slice of the data that one worker handles at a time. More teachers and more piles = faster.

## 2. MapReduce, in short

Before Spark, the common tool was **Hadoop MapReduce**. Hadoop stored files across many machines with **HDFS** (Hadoop Distributed File System) and processed them in two phases:

1. **Map:** each machine processes its own piece of data and emits key-value pairs, for example `(store_id, amount)`.
2. **Reduce:** pairs with the same key are brought together (this movement is called the **shuffle**) and combined, for example summed per store.

The diagram shows one MapReduce job.

```mermaid
flowchart LR
    A["Input piece 1"] --> M1["Map"]
    B["Input piece 2"] --> M2["Map"]
    M1 --> S["Shuffle<br/>group by key"]
    M2 --> S
    S --> R1["Reduce"]
    S --> R2["Reduce"]
    R1 --> O["Output<br/>written to disk"]
    R2 --> O
```

MapReduce worked, but it was slow for multi-step work. Every job wrote its full result to disk, and the next job read it back. A pipeline with ten steps meant ten rounds of disk writes and reads. Code was also long and hard to write.

## 3. Why Spark is faster

Spark keeps the good idea (split the work across machines) and fixes the slow parts.

| | Hadoop MapReduce | Apache Spark |
|---|---|---|
| Intermediate results | Written to disk after every job | Kept in memory where possible |
| Planning | One map and one reduce at a time | Plans the whole job as a graph first |
| Optimization | Mostly by hand | Automatic, by Spark's built-in optimizer (Catalyst) |
| APIs | Long Java code | Python, SQL, Scala, Java, R |
| Workloads | Batch only | Batch, SQL, streaming, machine learning |

Two ideas explain most of the speed:

- **In-memory processing:** Spark passes data between steps in memory instead of writing it to disk each time. If memory runs out, it spills to disk, so the job still finishes.
- **The DAG:** a **DAG** (directed acyclic graph) is a plan of steps with arrows that never loop back. Spark builds the DAG of your whole job before running anything. It can then combine steps, skip work that is not needed, and run independent parts in parallel. You will see this in [RDDs, DataFrames and lazy evaluation](02_RDDs_DataFrames_And_Lazy_Evaluation.md).

> 📌 **Remember:** Spark is faster than MapReduce for two main reasons: it keeps intermediate data in memory, and it plans the whole job as a DAG before running it.

## 4. The parts of Spark

Spark is one engine with several libraries on top.

| Component | What it does | Where you use it |
|---|---|---|
| **Spark Core** | Runs tasks, manages memory, recovers from failures; provides RDDs (the low-level data structure, lesson 2) | Under everything |
| **Spark SQL** | DataFrames and SQL queries, optimized by Catalyst | Your batch pipeline (most of your code) |
| **Structured Streaming** | Processes live data streams as a growing table | Real-time pipelines with Kafka |
| **MLlib** | Machine learning at scale | Models on large datasets |

You will meet Structured Streaming in [Spark Structured Streaming with Kafka](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/03_Spark_Structured_Streaming_With_Kafka.md).

## 5. Spark architecture: driver, executors and cluster manager

A running Spark program has three kinds of parts.

- **Driver:** the process that runs your main program (your PySpark script). It creates the SparkSession, turns your code into a plan, splits the plan into tasks, and schedules them. There is one driver per program.
- **Executors:** worker processes that run on the cluster's worker nodes. Each executor runs tasks and can keep data in memory for reuse. Each executor has some **cores** (each core runs one task at a time) and some memory.
- **Cluster manager:** the system that hands out machines and memory. The driver asks it for executors, and it starts them on the worker nodes.

The diagram shows how these parts talk to each other.

```mermaid
flowchart TD
    D["Driver<br/>runs your PySpark script,<br/>plans and schedules tasks"]
    CM["Cluster manager<br/>YARN on Dataproc"]
    subgraph W1["Worker node 1"]
        E1["Executor<br/>runs tasks, caches data"]
    end
    subgraph W2["Worker node 2"]
        E2["Executor<br/>runs tasks, caches data"]
    end
    D -->|"1. asks for executors"| CM
    CM -->|"2. starts executors"| E1
    CM -->|"2. starts executors"| E2
    D -->|"3. sends tasks"| E1
    D -->|"3. sends tasks"| E2
```

> 💡 **Analogy:** A Spark cluster is a restaurant kitchen. The head chef (the driver) reads the order and splits it into tasks. The cooks (the executors) work on their tasks in parallel. The manager (the cluster manager) decides how many cooks you get.

Spark can use several cluster managers:

| Cluster manager | Where you meet it |
|---|---|
| **YARN** (Yet Another Resource Negotiator, from Hadoop) | Dataproc clusters, so your Fairway Stores jobs |
| **Kubernetes** | Companies that run everything in containers |
| **Standalone** | Spark's own simple manager, for small setups |
| **Local mode** (not a real manager) | Your laptop: driver and executors in one process |

Spark itself runs on the **JVM** (Java Virtual Machine, the program that runs Java code). In PySpark, your Python driver talks to the JVM driver through a bridge library called **Py4J**. DataFrame operations run inside the JVM, which is why they are fast even when you write them in Python.

> ⚠️ **Common mistake:** Thinking the driver does the heavy work. The driver only plans and coordinates. If you pull a huge dataset back to the driver (for example with `collect()`), it runs out of memory, because it was never meant to hold the data.

## 6. SparkSession and SparkContext

The **SparkSession** is the single entry point to Spark for DataFrames and SQL. Every PySpark program starts by creating one:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("retail-practice").getOrCreate()
```

`appName` is the name you will see in monitoring screens. `getOrCreate()` returns the existing session if one is already running, or creates a new one.

The **SparkContext** is the older, lower-level entry point. It connects to the cluster and works with RDDs (lesson 2). Since Spark 2.0, the SparkSession creates the SparkContext for you, and you reach it as `spark.sparkContext`. There is only one SparkContext per program.

## 7. From your code to tasks: application, job, stage, task

Spark breaks your program into four levels of work:

- **Application:** your whole program, from creating the SparkSession to stopping it.
- **Job:** created each time you call an **action**: an operation that needs a result, such as `count()`, `show()` or `write`. One program can run many jobs, and some actions start more than one.
- **Stage:** a job is split into stages wherever data must be shuffled between machines, for example before a `groupBy` total.
- **Task:** the smallest unit of work: one stage running on one partition. One executor core runs one task at a time.

The diagram shows the four levels for a program with two actions.

```mermaid
flowchart TD
    A["Application<br/>one SparkSession program"] --> J1["Job 1<br/>triggered by count"]
    A --> J2["Job 2<br/>triggered by write"]
    J2 --> S1["Stage 1<br/>read and filter"]
    J2 --> S2["Stage 2<br/>aggregate after shuffle"]
    S1 --> T1["Task<br/>partition 1"]
    S1 --> T2["Task<br/>partition 2"]
    S2 --> T3["Task<br/>partition 1"]
    S2 --> T4["Task<br/>partition 2"]
```

So the number of tasks in a stage equals the number of partitions it works on. If a stage has 200 partitions and your executors have 16 cores in total, the tasks run in waves of 16. You can watch jobs, stages and tasks in the Spark UI (see [Performance tuning and troubleshooting](07_Performance_Tuning_And_Troubleshooting.md)).

> 🎯 **Interview tip:** A favorite question is "What is the difference between a job, a stage and a task?" Answer in one breath: "An action creates a job. A job is split into stages at shuffle boundaries. A stage runs as many tasks as it has partitions, one task per partition."

## 8. Deploy modes and local mode

The **deploy mode** says where the driver runs:

| | Client mode | Cluster mode |
|---|---|---|
| Where the driver runs | On the machine that submitted the job | On a node inside the cluster |
| Output of `print()` and `show()` | Appears in your terminal | Goes to the cluster's logs |
| If the submitting machine disconnects | The job dies | The job keeps running |
| Good for | Interactive work, notebooks, debugging | Long production jobs |

On Dataproc, a job submitted with `gcloud dataproc jobs submit pyspark` runs its driver on the cluster's master node by default, and Dataproc collects the driver output for you. You can switch to cluster mode with the property `spark.submit.deployMode=cluster`. See [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md).

**Local mode** runs the driver and the executors inside one process on your own computer. The master setting `local[*]` means "use all CPU cores". It is perfect for learning and for unit tests. Every example in this material runs in local mode.

## 9. Installing PySpark and running your first program

You need two things:

1. **Java**, because Spark runs on the JVM. PySpark 4.x needs Java 17 or newer. PySpark 3.5 works with Java 8, 11 or 17.
2. **PySpark** from pip: `pip install pyspark`.

> 📌 **Remember:** The outputs in this material come from PySpark 4.3 in local mode. Dataproc image 2.2 runs Spark 3.5, where `show()` prints missing values as `null` instead of `NULL`. Where versions behave differently in a way that matters, the lesson says so.

Now let's run a first program on the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)). It reads `sales.csv`, prints the schema, counts the rows, and totals the amount per store.

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv("sample_data/sales.csv", header=True, inferSchema=True)

sales_df.printSchema()
print("rows:", sales_df.count())
print("partitions:", sales_df.rdd.getNumPartitions())

(
    sales_df
    .groupBy("store_id")
    .agg(F.sum("amount").alias("total_amount"))
    .orderBy("store_id")
    .show()
)

spark.stop()
```

**Output:**

```text
root
 |-- sale_id: integer (nullable = true)
 |-- sale_date: date (nullable = true)
 |-- store_id: integer (nullable = true)
 |-- sku_id: string (nullable = true)
 |-- qty: integer (nullable = true)
 |-- amount: double (nullable = true)

rows: 12
partitions: 1
+--------+------------+
|store_id|total_amount|
+--------+------------+
|     101|      1520.0|
|     102|      1380.0|
|     103|      2130.0|
|     999|       120.0|
+--------+------------+
```

Let's read the result:

- `inferSchema=True` made Spark guess the types by scanning the file. It guessed `amount` as `double`. In production you write the schema yourself (lesson 3).
- The file is tiny, so Spark made only 1 partition.
- These are **raw** totals. Store 103 shows 2,130.0 because sale 7 is counted twice, and the unknown store 999 appears. After cleaning, store 103 drops to 1,590.00 and store 999 disappears. You will clean the data in [DataFrame transformations](04_DataFrame_Transformations.md).
- `spark.stop()` ends the application and frees its resources.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Built an automated PySpark batch pipeline for the client Fairway Stores that reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets, processes it on Google Cloud Dataproc…"

In your project, your PySpark script is the driver program. A Dataproc workflow template creates a cluster of 1 master and 4 workers for each run, and YARN on that cluster starts the executors on the workers. Each run takes about 30 minutes, then the cluster is deleted. When an interviewer asks "Why Spark and not Pandas?", your answer is the size: millions of rows a day, plus history, joins and a fixed nightly time window. The full project story is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- When data outgrows one machine, distributed computing splits it into partitions processed in parallel on a cluster.
- MapReduce wrote results to disk between every job; Spark keeps data in memory and plans the whole job as a DAG.
- Spark Core, Spark SQL, Structured Streaming and MLlib are the main parts of Spark.
- The driver plans and schedules; executors run tasks and cache data; the cluster manager (YARN on Dataproc) hands out resources.
- SparkSession is the entry point; `spark.sparkContext` is the lower-level one.
- An action creates a job, a job splits into stages at shuffles, and a stage runs one task per partition.
- Client mode runs the driver where you submit; cluster mode runs it inside the cluster; local mode runs everything on your laptop.

## Check yourself

**1. Give two reasons why Spark is usually faster than Hadoop MapReduce.**

<details>
<summary>Show answer</summary>

Spark keeps intermediate data in memory instead of writing it to disk after every step, and it plans the whole job as a DAG first, so it can combine steps and skip unneeded work.

</details>

**2. What does the driver do, and what do the executors do?**

<details>
<summary>Show answer</summary>

The driver runs your main program, builds the plan, splits it into tasks and schedules them. The executors run on the worker nodes, execute the tasks, and can keep data in memory for reuse.

</details>

**3. A job reads a file, filters it, then groups by store and sums. How many stages do you expect, and why?**

<details>
<summary>Show answer</summary>

Two stages. Reading and filtering happen together in the first stage. The `groupBy` needs a shuffle to bring rows with the same store together, which starts a second stage.

</details>

**4. A stage has 200 partitions, and the cluster has 4 executors with 4 cores each. How do the tasks run?**

<details>
<summary>Show answer</summary>

There are 200 tasks and 16 cores, so at most 16 tasks run at the same time. The tasks run in waves: 200 ÷ 16 is 12.5, so about 13 waves.

</details>

**5. In the first program, why is store 103's total 2,130.0 and not 1,590.00?**

<details>
<summary>Show answer</summary>

The data is not cleaned yet. Sale 7 (540.00) appears twice in the raw file, so it is counted twice: 1,590.00 + 540.00 = 2,130.00. Removing the duplicate brings it back to 1,590.00.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [RDDs, DataFrames and lazy evaluation](02_RDDs_DataFrames_And_Lazy_Evaluation.md)
