# Storage Formats, Partitioning, Lake and Warehouse

> **Group:** 05 · Data Engineering Concepts · **Lesson 4 of 6** · **Study time:** about 30 minutes
>
> **You will learn:**
> - the difference between row and columnar storage, and why Parquet is the standard for analytics
> - how CSV, JSON, Avro, Parquet and ORC compare, and what snappy and gzip do
> - Hive-style partitioning, partition pruning, and the small files problem
> - the difference between a data lake, a data warehouse and a lakehouse

## 1. The big picture, in plain words

How you store data decides how fast and how cheaply you can read it later. A data engineer makes three storage choices for every dataset:

1. **The file format:** CSV, JSON, Parquet, and so on.
2. **The layout:** how files are split into folders, for example one folder per date.
3. **The place:** a data lake, a data warehouse, or a mix of both.

A good choice can make a query read 1% of the data instead of 100%. On Google Cloud you pay for the data you scan and store, so good storage saves both time and money.

## 2. Row storage vs columnar storage

**Row storage** keeps all the values of one row together. CSV files and MySQL tables work this way. **Columnar storage** keeps all the values of one column together. Parquet, ORC and BigQuery's internal storage work this way.

The diagram shows the same three sales rows stored both ways.

```mermaid
flowchart LR
    subgraph ROW["Row storage, like CSV"]
        R1["1, 101, SKU001, 600.00"] --> R2["2, 101, SKU002, 200.00"] --> R3["3, 102, SKU001, 480.00"]
    end
    subgraph COL["Columnar storage, like Parquet"]
        C1["sale_id: 1, 2, 3"] --> C2["store_id: 101, 101, 102"] --> C3["sku_id: SKU001, SKU002, SKU001"] --> C4["amount: 600.00, 200.00, 480.00"]
    end
```

Now think about the query "total sales amount". Row storage must read every full row to find the amounts. Columnar storage reads only the `amount` column and skips the rest.

> 💡 **Analogy:** Row storage is a stack of paper sales receipts. To total the amounts, you flip through every receipt. Columnar storage is a ledger with one column per field. To total the amounts, you run your finger down one column.

| | Row storage | Columnar storage |
|---|---|---|
| Best at | Reading or writing whole rows: "save this one sale" | Reading a few columns of many rows: "total sales per store" |
| Typical use | **OLTP** systems (apps that record each transaction) | **OLAP** systems (analysis and reports) |
| Compression | Moderate | Very good: similar values sit side by side |
| Examples | CSV, Avro, MySQL | Parquet, ORC, BigQuery |

OLTP and OLAP are explained in [Data warehousing and data modeling](05_Data_Warehousing_And_Data_Modeling.md).

## 3. The five common file formats

| Format | Storage | Schema inside the file? | Human-readable? | Best for |
|---|---|---|---|---|
| **CSV** | Row, text | No (only a header line) | Yes | Exchanging data between systems, like the raw store files |
| **JSON** | Row, text | No, but each record names its fields | Yes | APIs, events, nested data |
| **Avro** | Row, binary | Yes | No | Streaming messages (for example in Kafka), write-heavy data |
| **Parquet** | Columnar, binary | Yes | No | Analytics with Spark, BigQuery and Databricks |
| **ORC** | Columnar, binary | Yes | No | Analytics, popular in the older Hadoop and Hive world |

A **binary** format stores data in a compact machine form, so you cannot read it in a text editor. Another word you will hear is **splittable**: a file is splittable if Spark can cut one big file into pieces and read them in parallel. Plain CSV and Parquet are splittable. A gzip-compressed CSV file is not, so one task must read it from start to end.

## 4. Why Parquet wins for analytics

**Parquet** is the default format for analytics. It has four strengths:

1. **Column pruning:** the reader loads only the columns the query needs.
2. **Predicate pushdown:** a **predicate** is a filter condition, such as `amount > 300`. Parquet stores the minimum and maximum value of each column for every **row group** (a block of rows inside the file). The reader checks these first and skips any block where no row can match.
3. **Compression:** values in one column look alike, so they compress very well. Repeated values such as `SKU001` are stored once, with a small code for each row (**dictionary encoding**).
4. **Embedded schema:** column names and types travel inside the file. Nobody has to guess whether `amount` is text or a number.

Let's see this in Spark. The code writes the sales data as Parquet with one folder per date, then reads it back with two filters. (If writing fails on your Windows laptop, just read along; the layout below is what Spark produces.)

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv("sample_data/sales.csv", header=True, inferSchema=True)
sales_df.write.mode("overwrite").partitionBy("sale_date").parquet("output/sales_parquet")

sales_pq_df = spark.read.parquet("output/sales_parquet")
result_df = (
    sales_pq_df
    .filter((F.col("sale_date") == "2025-03-03") & (F.col("amount") > 300))
    .select("store_id", "amount")
)
result_df.explain()
```

**Example output (trimmed: the real plan is one long line, and the numbers after `#` differ on your machine):**

```text
FileScan parquet [store_id#1,amount#4,sale_date#5]
  PartitionFilters: [isnotnull(sale_date#5), (sale_date#5 = 2025-03-03)]
  PushedFilters: [IsNotNull(amount), GreaterThan(amount,300.0)]
  ReadSchema: struct<store_id:int,amount:double>
```

Read it line by line. `PartitionFilters` means Spark opens only the 2025-03-03 folder. `PushedFilters` means the `amount > 300` check is pushed down into the Parquet reader. `ReadSchema` lists only `store_id` and `amount`: column pruning at work.

## 5. Compression codecs: snappy vs gzip

A **codec** is the method used to compress and decompress data.

| Codec | File size | Speed | Typical use |
|---|---|---|---|
| **snappy** | Medium | Very fast | Spark's default for Parquet; daily pipelines |
| **gzip** | Smaller | Slower, uses more CPU | Archives and data sent over slow networks |
| **zstd** | Small | Fast | A newer, balanced choice that is becoming popular |

Inside Parquet, compression is applied to small pieces of each column, so a Parquet file stays splittable with any codec. That is why output files from Spark have names like `part-00000-<id>.snappy.parquet`.

> 📌 **Remember:** Parquet + snappy is the usual default for analytics: fast to read, much smaller than CSV, and splittable. A gzipped CSV is small but not splittable.

## 6. Hive-style partitioning and partition pruning

**Partitioning** means splitting a dataset into folders by the value of a column. The folder names use the pattern `column=value`, called **Hive-style partitioning** (named after Apache Hive, which made the pattern popular). The code in section 4 produced this layout:

```text
output/sales_parquet/
├── _SUCCESS
├── sale_date=2025-03-01/
│   └── part-00000-<id>.snappy.parquet
├── sale_date=2025-03-02/
│   └── part-00000-<id>.snappy.parquet
└── sale_date=2025-03-03/
    └── part-00000-<id>.snappy.parquet
```

The partition column lives in the folder name, not inside the files. When Spark reads the folder, it adds `sale_date` back as a column.

**Partition pruning** means the engine skips every folder that cannot match the filter. A query for one day reads one folder, not the whole history. This is the `PartitionFilters` line you saw in section 4.

> 💡 **Analogy:** Partitioning is a cupboard with one labeled drawer per date. To find 2025-03-03, you open only that drawer.

### Choosing a partition column

- Pick the column that **most queries filter on**. For daily retail data, that is almost always the date.
- Pick a column with a **moderate number of distinct values**. Dates give 365 folders a year. Never partition by `sale_id`: that means one folder per sale.
- Make sure each partition holds **enough data**. Partitioning a tiny table only adds overhead.

## 7. Over-partitioning and the small files problem

**Over-partitioning** means creating far too many partitions. Suppose you partition by store and date. With about 300 stores, that is about 109,500 folders a year, each holding a tiny file.

This causes the **small files problem**. Every file has a fixed cost: the engine must list it, open it and read its **footer** (the block of metadata at the end of a Parquet file) before it reads any data. With thousands of tiny files, the job spends more time on this overhead than on real work, and compression gets worse. Cloud storage also bills per operation, so listing and opening many files costs money too.

Common causes and fixes:

| Cause | Fix |
|---|---|
| Partitioning on too many columns, or on a column with too many values | Partition by date only, or by a coarser value |
| Spark writes one file per task, so many tasks means many files per folder | Repartition by the partition column before writing, for about one file per date |
| Many small appends, such as frequent micro-batches | Run a **compaction** job that rewrites small files into bigger ones |

A common target is files of roughly 128 MB to 1 GB. The Spark code for these fixes is in [Partitions, shuffles, joins and caching](../06_Apache_Spark_and_PySpark/06_Partitions_Shuffles_Joins_And_Caching.md).

> ⚠️ **Common mistake:** Adding more partition columns "to make queries faster". Past a point, more partitions make everything slower, because the job drowns in tiny files.

## 8. Data lake, data warehouse and lakehouse

A **data lake** is cheap storage that holds data of any kind, in its original files. A **data warehouse** is a system that stores clean, structured tables and answers SQL queries fast. A **lakehouse** keeps data as files in the lake, but adds warehouse features on top.

| | Data lake | Data warehouse | Lakehouse |
|---|---|---|---|
| What it stores | Any files: CSV, JSON, Parquet, images | Structured tables | Files (usually Parquet) plus a table layer |
| Schema | On read | On write | Enforced by the table layer |
| Strengths | Cheap, flexible, holds raw history | Fast SQL, easy for analysts, strong governance | Cheap storage with reliable, table-like updates |
| Risk | Becomes a messy "data swamp" | Less flexible for raw and non-tabular data | More moving parts to learn |
| Example | GCS buckets | BigQuery | Databricks with Delta Lake |

> 💡 **Analogy:** A data lake is a big storeroom that holds everything as it arrived. A data warehouse is a well-organized library. A lakehouse is the storeroom with a library catalog and a check-out register added.

The table layer in a lakehouse is an **open table format** such as Delta Lake or Apache Iceberg. It adds a transaction log to plain Parquet files, which brings safe updates, deletes and time travel. See [Delta Lake](../08_Databricks_and_Delta_Lake/02_Delta_Lake.md).

### Object storage as a lake

**Object storage** keeps each file as an object in a **bucket** (a named container), and you reach it over the network. Google Cloud Storage (GCS) is object storage. It is cheap, very durable, and has no practical size limit, which makes it the natural home of a data lake on Google Cloud. Spark reads it directly with `gs://` paths. See [Cloud Storage (GCS)](../07_Google_Cloud_GCS_Dataproc_BigQuery/02_Cloud_Storage_GCS.md).

## 9. Where this shows up on your CV

> 🧾 **On your CV:** Your pipeline "writes curated, partitioned outputs back to GCS", and your Precision Truncate work delivered "lower storage usage without data loss".

- **"partitioned outputs"**: curated Parquet files, partitioned by date, such as `gs://retail-curated-data/daily_store_sku_sales/sale_date=2025-03-01/part-00000-<id>.snappy.parquet`. Report queries for one day read one folder (partition pruning).
- **"back to GCS"**: GCS is your data lake. BigQuery reads the curated files through external tables, so lake and warehouse work together.
- **"lower storage usage"**: Parquet compresses 2-decimal values far better than long decimals. See [Project: Precision Truncate in the Safety Stock merger](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md).
- **Optimization work**: repartitioning before writing avoids many small files. See [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md).

## Quick recap

- Row storage keeps rows together (good for single records); columnar storage keeps columns together (good for analytics).
- Parquet is columnar, compressed, splittable and carries its own schema.
- Column pruning reads only needed columns; predicate pushdown skips blocks that cannot match a filter.
- snappy is fast and Spark's default; gzip is smaller but slower; a gzipped CSV is not splittable.
- Hive-style partitioning uses `column=value` folders, so queries can skip folders (partition pruning).
- Partition by a column that most queries filter on and that has a moderate number of values, like the date; too many partitions cause the small files problem.
- A lake stores raw files cheaply, a warehouse serves clean tables fast, and a lakehouse adds table features to lake files.

## Check yourself

**1. Why does a query like "total amount per store" run faster on Parquet than on CSV?**

<details>
<summary>Show answer</summary>

Parquet is columnar, so the reader loads only the `store_id` and `amount` columns instead of every full row. The data is also compressed and already typed, so there is less to read and nothing to parse.

</details>

**2. What is the difference between partition pruning and predicate pushdown?**

<details>
<summary>Show answer</summary>

Partition pruning skips whole folders, using a filter on the partition column (for example, only the `sale_date=2025-03-03` folder). Predicate pushdown sends other filters into the file reader, which uses the min and max statistics inside Parquet files to skip blocks of rows.

</details>

**3. A teammate wants to partition the sales table by `sale_date` and `store_id`. What would you say?**

<details>
<summary>Show answer</summary>

With about 300 stores, that creates about 300 folders per day, each with tiny files. That is over-partitioning, and it causes the small files problem. Partition by date only, and let filters on `store_id` use predicate pushdown (or clustering in BigQuery).

</details>

**4. Is a gzip-compressed CSV file splittable? Why does it matter?**

<details>
<summary>Show answer</summary>

No. Spark must read it from start to end in one task, so a big gzipped file cannot be processed in parallel and becomes a bottleneck.

</details>

**5. In one line each: data lake, data warehouse, lakehouse.**

<details>
<summary>Show answer</summary>

A data lake is cheap storage of raw files of any kind, like GCS. A data warehouse stores structured tables for fast SQL, like BigQuery. A lakehouse keeps files in the lake but adds a table format, like Delta Lake, for warehouse-style features.

</details>

---
⬅️ Previous: [ETL, ELT and data transformation](03_ETL_ELT_And_Data_Transformation.md) · 🏠 [Group home](README.md) · ➡️ Next: [Data warehousing and data modeling](05_Data_Warehousing_And_Data_Modeling.md)
