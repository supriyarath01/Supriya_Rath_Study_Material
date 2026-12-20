# Reading, Writing and Schemas

> **Group:** 06 · Apache Spark and PySpark · **Lesson 3 of 7** · **Study time:** about 35 minutes
>
> **You will learn:**
> - how to read CSV, JSON and Parquet with `spark.read`, and the most useful options
> - why production jobs use an explicit schema, and how to write one with `StructType`
> - how the read modes PERMISSIVE, DROPMALFORMED and FAILFAST handle broken rows
> - how to write data safely: save modes, `partitionBy`, dynamic partition overwrite and file counts

## 1. The big picture, in plain words

Every pipeline starts with a read and ends with a write. Both look like one line of code, and both hide traps. A read that guesses the column types can turn money into imprecise numbers or break when a file changes. A write with the wrong mode can wipe out months of history, or double a day's data.

This lesson teaches two production habits. First, **tell Spark the schema** instead of letting it guess. Second, **write in a way that is safe to re-run**: partitioned by date, replacing only the day you processed.

> 💡 **Analogy:** A schema is the delivery note that lists what each box should contain. When boxes arrive, the clerk checks them against the note. Guessing the contents from the shape of each box is how mistakes slip through.

## 2. Reading data with `spark.read`

`spark.read` returns a **DataFrameReader**: an object you configure step by step, then point at a path. The general form and the shortcuts look like this (syntax only):

```python
# General form
df = spark.read.format("csv").option("header", True).load("sample_data/sales.csv")

# Shortcuts for the common formats
sales_df = spark.read.csv("sample_data/sales.csv", header=True, inferSchema=True)
events_df = spark.read.json("events/2025-03-01.json")   # one JSON object per line
curated_df = spark.read.parquet("gs://retail-curated-data/daily_store_sku_sales/")
```

The most useful options:

| Option | Format | What it does |
|---|---|---|
| `header` | CSV | Treat the first line as column names |
| `inferSchema` | CSV, JSON | Scan the data and guess the types (slow, risky) |
| `sep` | CSV | The column separator, such as `","` or `"\|"` |
| `nullValue` | CSV | Text that means "missing", such as `"NA"` |
| `dateFormat` | CSV, JSON | Pattern for dates, such as `"yyyy-MM-dd"` |
| `mode` | CSV, JSON | What to do with broken rows (section 4) |
| `multiLine` | JSON | Read pretty-printed JSON that spans many lines |

Parquet needs almost no options, because the schema is stored inside the files (see [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md)).

## 3. Explicit schemas with `StructType`

In lesson 1, `inferSchema=True` guessed `amount` as `double`. Guessing has four problems in production:

1. **It is slow:** Spark reads the data an extra time just to guess the types.
2. **It can be wrong:** money becomes `double`, which is imprecise; an ID like `007` becomes the number 7.
3. **It can change from day to day:** if one day's file has `N/A` in the qty column, qty becomes a string, and every later step breaks.
4. **It documents nothing:** an explicit schema is a written contract with the source system.

An **explicit schema** is one you write in code. In PySpark you build it with **`StructType`** (the whole row) and **`StructField`** (one column: name, type, and whether nulls are allowed).

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import StructType, StructField, StringType, IntegerType, DateType, DecimalType

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_schema = StructType([
    StructField("sale_id", IntegerType(), True),
    StructField("sale_date", DateType(), True),
    StructField("store_id", IntegerType(), True),
    StructField("sku_id", StringType(), True),
    StructField("qty", IntegerType(), True),
    StructField("amount", DecimalType(10, 2), True),   # exact money, not double
])

sales_df = spark.read.csv("sample_data/sales.csv", header=True, schema=sales_schema)
sales_df.printSchema()
sales_df.show()
```

**Output:**

```text
root
 |-- sale_id: integer (nullable = true)
 |-- sale_date: date (nullable = true)
 |-- store_id: integer (nullable = true)
 |-- sku_id: string (nullable = true)
 |-- qty: integer (nullable = true)
 |-- amount: decimal(10,2) (nullable = true)

+-------+----------+--------+------+----+------+
|sale_id| sale_date|store_id|sku_id| qty|amount|
+-------+----------+--------+------+----+------+
|      1|2025-03-01|     101|SKU001|  10|600.00|
|      2|2025-03-01|     101|SKU002|   5|200.00|
|      3|2025-03-01|     102|SKU001|   8|480.00|
|      4|2025-03-01|     103|SKU004|   2|700.00|
|      5|2025-03-02|     101|SKU001|  12|720.00|
|      6|2025-03-02|     102|SKU003|   4|360.00|
|      7|2025-03-02|     103|SKU005|   3|540.00|
|      7|2025-03-02|     103|SKU005|   3|540.00|
|      8|2025-03-03|     101|SKU002|NULL|  NULL|
|      9|2025-03-03|     102|SKU001|   9|540.00|
|     10|2025-03-03|     103|SKU004|   1|350.00|
|     11|2025-03-03|     999|SKU001|   2|120.00|
+-------+----------+--------+------+----+------+
```

Two things to notice. `amount` is now `decimal(10,2)`, so it prints as `600.00` and adds up exactly. And sale 8's empty fields became `NULL`: in a CSV file, an empty field is read as a missing value. (Spark 3.x prints it as `null`.) DECIMAL vs floating-point types are explained in [Tables, data types and first queries](../03_SQL_and_MySQL/01_Tables_Data_Types_And_First_Queries.md).

A shorter way to write the same schema is a **DDL string**, the same words you would use in SQL: `"sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)"`. Both work. `StructType` is easier to reuse and to build in code.

> 🎯 **Interview tip:** When asked "Why not just use inferSchema?", give the four reasons: it costs an extra pass over the data, it can guess wrong, it can change when the data changes, and an explicit schema documents the contract with the source.

## 4. Read modes: what happens to broken rows

A **malformed row** is a row that does not fit the schema, for example the text `five` in an integer column. Save these 4 lines as `bad_sales.csv` next to your script:

```text
sale_id,sale_date,store_id,sku_id,qty,amount
1,2025-03-01,101,SKU001,10,600.00
2,2025-03-01,101,SKU002,five,200.00
3,2025-03-01,102,SKU001,8,480.00
```

The `mode` option decides what Spark does with row 2:

| Mode | What happens to a malformed row |
|---|---|
| **PERMISSIVE** (the default) | Keeps the row; the bad value becomes `NULL` |
| **DROPMALFORMED** | Silently drops the row |
| **FAILFAST** | Stops the job with an error at the first bad row |

PERMISSIVE can also keep the raw text of a broken line in an extra column. You add a string column to the schema and name it with `columnNameOfCorruptRecord` (the usual name is `_corrupt_record`):

```python
# Same schema plus one extra column that receives the broken line
bad_schema = StructType(sales_schema.fields + [StructField("_corrupt_record", StringType(), True)])

permissive_df = (
    spark.read
    .option("header", True)
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt_record")
    .schema(bad_schema)
    .csv("bad_sales.csv")
)
permissive_df.show(truncate=False)
```

**Output:**

```text
+-------+----------+--------+------+----+------+-----------------------------------+
|sale_id|sale_date |store_id|sku_id|qty |amount|_corrupt_record                    |
+-------+----------+--------+------+----+------+-----------------------------------+
|1      |2025-03-01|101     |SKU001|10  |600.00|NULL                               |
|2      |2025-03-01|101     |SKU002|NULL|200.00|2,2025-03-01,101,SKU002,five,200.00|
|3      |2025-03-01|102     |SKU001|8   |480.00|NULL                               |
+-------+----------+--------+------+----+------+-----------------------------------+
```

With `.option("mode", "DROPMALFORMED")` (and the plain `sales_schema`), only rows 1 and 3 come back. With FAILFAST, the job stops:

**Example output (trimmed; the wording differs between Spark versions):**

```text
[MALFORMED_RECORD_IN_PARSING.WITHOUT_SUGGESTION] Malformed records are detected in record parsing ...
Parse Mode: FAILFAST. To process malformed records as null result, try setting the option 'mode' as 'PERMISSIVE'.
Caused by: java.lang.NumberFormatException: For input string: "five"
```

> ⚠️ **Common mistake:** Using PERMISSIVE without a corrupt-record column. Then `five` quietly becomes `NULL` and nobody knows a row was damaged. Use DROPMALFORMED even less: it deletes rows silently. In production, keep the corrupt-record column and send those rows to quarantine.

Here is that quarantine pattern. Spark refuses a query that uses only the corrupt-record column straight from the file, so we cache the DataFrame first. (`cache()` keeps it in memory; see [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md).)

```python
permissive_df = permissive_df.cache()   # Spark needs this before a filter on _corrupt_record alone
bad_rows_df = permissive_df.filter(F.col("_corrupt_record").isNotNull())
good_df = permissive_df.filter(F.col("_corrupt_record").isNull()).drop("_corrupt_record")

print("bad rows:", bad_rows_df.count())
good_df.show()
```

**Output:**

```text
bad rows: 1
+-------+----------+--------+------+---+------+
|sale_id| sale_date|store_id|sku_id|qty|amount|
+-------+----------+--------+------+---+------+
|      1|2025-03-01|     101|SKU001| 10|600.00|
|      3|2025-03-01|     102|SKU001|  8|480.00|
+-------+----------+--------+------+---+------+
```

`bad_rows_df` would then be written to the quarantine path with the date, so someone can inspect it.

## 5. Reading many files and folders

A path can point to one file, a whole folder, or a pattern. These are the common forms (syntax only):

```python
# A whole folder: every file inside it
spark.read.csv("gs://retail-raw-data/sales/dt=2025-03-01/", header=True, schema=sales_schema)

# Wildcards: all days of March 2025
spark.read.csv("gs://retail-raw-data/sales/dt=2025-03-*/", header=True, schema=sales_schema)

# A list of exact folders
spark.read.csv(["gs://retail-raw-data/sales/dt=2025-03-01/",
                "gs://retail-raw-data/sales/dt=2025-03-02/"], header=True, schema=sales_schema)
```

When you read the **parent** folder of `key=value` subfolders, Spark adds the key as a column. This is called **partition discovery**. If you read only one subfolder, the column is missing, unless you set the `basePath` option to the parent folder.

To know which file each row came from, read the hidden **`_metadata`** column, which file sources provide (Spark 3.3 and later):

```python
sales_df.select("sale_id", F.col("_metadata.file_name").alias("source_file")).show(3)
```

**Output:**

```text
+-------+-----------+
|sale_id|source_file|
+-------+-----------+
|      1|  sales.csv|
|      2|  sales.csv|
|      3|  sales.csv|
+-------+-----------+
only showing top 3 rows
```

Storing the source file name with each row makes it easy to trace a bad value back to the exact file.

## 6. Writing data: save modes and `partitionBy`

`df.write` returns a **DataFrameWriter**. The **save mode** says what to do if data already exists at the path:

| Mode | If the path already has data |
|---|---|
| `errorifexists` (the default) | Stop with an error |
| `append` | Add new files next to the old ones |
| `overwrite` | Replace the existing data |
| `ignore` | Do nothing, silently |

`partitionBy` writes one folder per value of a column. Spark writes **one file per task per folder**, named like `part-00000-<id>.snappy.parquet`:

```python
(
    sales_df.write
    .mode("overwrite")
    .partitionBy("sale_date")
    .parquet("output/daily_sales")
)
```

This produces the layout below. (Writing may need extra setup on some Windows machines; if it fails, read along.)

```text
output/daily_sales/
├── _SUCCESS
├── sale_date=2025-03-01/
│   └── part-00000-<id>.snappy.parquet
├── sale_date=2025-03-02/
│   └── part-00000-<id>.snappy.parquet
└── sale_date=2025-03-03/
    └── part-00000-<id>.snappy.parquet
```

> ⚠️ **Common mistake:** Using `append` in a daily job. If the job is re-run for the same day, the day's rows are written twice and the totals double. A daily job should overwrite its own date instead, as the next section shows.

## 7. Dynamic partition overwrite

Here is a trap that has deleted many datasets. By default, `mode("overwrite")` with `partitionBy` is **static**: it deletes **everything** under the output path, then writes the new data. If your DataFrame holds only 2025-03-03, the folders for 2025-03-01 and 2025-03-02 are gone.

**Dynamic partition overwrite** replaces only the partitions that appear in the new data and leaves all others untouched. You turn it on with one setting:

```python
day_df = sales_df.filter(F.col("sale_date") == "2025-03-03")

spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")
(
    day_df.write
    .mode("overwrite")
    .partitionBy("sale_date")
    .parquet("output/daily_sales")
)
```

Starting from the three folders above, the two modes leave this behind:

| Folder | After a **static** overwrite with 2025-03-03 only | After a **dynamic** overwrite with 2025-03-03 only |
|---|---|---|
| `sale_date=2025-03-01/` | Deleted | Kept |
| `sale_date=2025-03-02/` | Deleted | Kept |
| `sale_date=2025-03-03/` | Rewritten | Rewritten |

You can also set it for one write only, with `.option("partitionOverwriteMode", "dynamic")` on the writer.

> 📌 **Remember:** Daily job + `partitionBy("sale_date")` + `mode("overwrite")` + dynamic partition overwrite = a re-run replaces only that day. This is what makes the job **idempotent**: running it twice gives the same result as running it once (see [ETL, ELT and data transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md)).

## 8. Controlling the number of output files

Because Spark writes one file per task per folder, the number of in-memory partitions decides how many files you get. A DataFrame spread over many partitions can write many small files into every date folder, which causes the small files problem.

```python
# 4 partitions, each holding rows of every date: up to 4 small files per date folder
sales_df.repartition(4).write.mode("overwrite").partitionBy("sale_date").parquet("output/many_files")

# All rows of a date in one partition: exactly 1 file per date folder
sales_df.repartition("sale_date").write.mode("overwrite").partitionBy("sale_date").parquet("output/one_per_date")
```

In a test run, the first write produced 9 files across the 3 date folders; the second produced exactly 3, one per folder. Other tools:

- **`coalesce(n)`** reduces the number of partitions without a full shuffle (good for shrinking the file count at the end).
- **`maxRecordsPerFile`** (a write option) caps the rows per file, so one huge date is split into several files.

`repartition` vs `coalesce` is explained in [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md).

## 9. Reading and writing `gs://` paths on Dataproc

On Dataproc, the same code works with `gs://` paths, because the **Cloud Storage connector** (the library that lets Spark read and write GCS) comes preinstalled. The cluster's service account provides the permissions, so there are no keys in your code. A daily job reads and writes like this (syntax only):

```python
run_date = "2025-03-01"
raw_sales_df = spark.read.csv(
    f"gs://retail-raw-data/sales/dt={run_date}/", header=True, schema=sales_schema
)

spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")
(
    daily_sales_df.write
    .mode("overwrite")
    .partitionBy("sale_date")
    .parquet("gs://retail-curated-data/daily_store_sku_sales/")
)
```

On your own laptop, `gs://` paths need the connector jar and credentials, which is why practice code reads local files. Dataproc itself is covered in [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md).

## 10. Where this shows up on your CV

> 🧾 **On your CV:** Your pipeline "reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets" and "writes curated, partitioned outputs back to GCS".

- **Reads with an explicit schema:** the first step of your job reads the day's files from `gs://retail-raw-data/` with an explicit schema, so types never change by surprise.
- **Rows that fail rules go to quarantine**, such as `gs://retail-curated-data/quarantine/sales/dt=2025-03-01/`, never silently dropped.
- **"curated, partitioned outputs"**: Parquet written with `partitionBy` on the date into `gs://retail-curated-data/`.
- **Safe re-runs:** dynamic partition overwrite replaces only the run date, so the job is idempotent.
- **Fewer small files:** repartitioning before the write was part of your optimization work.

The full job skeleton is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- `spark.read` reads CSV, JSON and Parquet; options such as `header`, `nullValue` and `mode` control how.
- Production jobs use an explicit `StructType` schema: faster, correct types, stable, and documented.
- Empty CSV fields become `NULL`; use `DecimalType` for money.
- PERMISSIVE keeps broken rows (best with a `_corrupt_record` column), DROPMALFORMED drops them, FAILFAST stops the job.
- Save modes are errorifexists (default), append, overwrite and ignore; daily jobs should not blindly append.
- Static overwrite deletes every partition; dynamic partition overwrite replaces only the dates in the new data.
- Spark writes one file per task per folder; `repartition("sale_date")` before the write gives one file per date.

## Check yourself

**1. Give three reasons to use an explicit schema instead of `inferSchema`.**

<details>
<summary>Show answer</summary>

`inferSchema` needs an extra pass over the data, it can guess wrong types (money as double, `007` as 7), and its guesses can change when a file changes. An explicit schema is also a written contract with the source.

</details>

**2. A file has the text `five` in the integer qty column. What does each read mode do with that row?**

<details>
<summary>Show answer</summary>

PERMISSIVE keeps the row with qty as `NULL` (and the raw line in `_corrupt_record` if you add that column). DROPMALFORMED silently drops the row. FAILFAST stops the job with an error.

</details>

**3. Your output has folders for 90 dates. You re-run one date with `mode("overwrite")` and `partitionBy("sale_date")`, using the default settings. What happens?**

<details>
<summary>Show answer</summary>

The default overwrite is static, so Spark deletes all 90 date folders and writes only the one re-run date. To replace only that date, set `spark.sql.sources.partitionOverwriteMode` to `dynamic`.

</details>

**4. Each date folder of your output contains 200 tiny files. Why, and how do you fix it?**

<details>
<summary>Show answer</summary>

Spark writes one file per task per folder, and the DataFrame had 200 partitions (for example, after a shuffle with the default setting), each holding rows for the date. Repartition by the date column before writing, for example `df.repartition("sale_date")`, so each date is written by one task as one file.

</details>

**5. Write the line that reads only the 2025-03-01 folder of raw sales from GCS with your schema.**

<details>
<summary>Show answer</summary>

```python
sales_df = spark.read.csv("gs://retail-raw-data/sales/dt=2025-03-01/", header=True, schema=sales_schema)
```

</details>

---
⬅️ Previous: [RDDs, DataFrames and lazy evaluation](02_RDDs_DataFrames_And_Lazy_Evaluation.md) · 🏠 [Group home](README.md) · ➡️ Next: [DataFrame transformations](04_DataFrame_Transformations.md)
