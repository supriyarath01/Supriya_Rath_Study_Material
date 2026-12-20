# Delta Lake

> **Group:** 08 · Databricks and Delta Lake · **Lesson 2 of 4** · **Study time:** about 45 minutes
>
> **You will learn:**
> - what goes wrong with a plain folder of Parquet files, and how Delta Lake fixes it
> - how the transaction log (`_delta_log`) gives ACID transactions and time travel
> - how to change data with UPDATE, DELETE and MERGE, in SQL and in Python
> - how to keep tables fast and small with OPTIMIZE, Z-ORDER and VACUUM

## 1. The big picture, in plain words

Your Fairway Stores pipeline writes curated data as Parquet files in GCS. **Parquet** is a columnar file format: fast to read and well compressed (see [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md)). A folder of Parquet files works well, but it has real limits:

- **No all-or-nothing writes.** If a job dies halfway, readers may see half of the new files.
- **No easy updates.** To fix one sale, you must rewrite whole files or whole date folders yourself.
- **No schema rules.** A file with a missing or extra column can land in the folder and break readers later.
- **No history.** Once a file is overwritten, the old data is gone.
- **Many small files.** Frequent small writes slowly make reads slow.

**Delta Lake** is an open-source storage layer that fixes these problems. A **Delta table** is a folder of ordinary Parquet files plus a **transaction log**: a sub-folder named `_delta_log` that records every change made to the table. On Databricks, every new table is a Delta table by default.

## 2. How Delta works: Parquet files plus a log

Here is what a Delta table looks like in storage:

```text
sales/
├── _delta_log/
│   ├── 00000000000000000000.json    version 0: table created
│   ├── 00000000000000000001.json    version 1: MERGE
│   └── 00000000000000000002.json    version 2: OPTIMIZE
├── part-00000-1a2b3c.snappy.parquet
├── part-00001-4d5e6f.snappy.parquet
└── part-00000-7g8h9i.snappy.parquet
```

Each JSON file in `_delta_log` is one **commit**, which creates a new **version** of the table. A commit lists which Parquet files were added and which were removed, plus the schema and some statistics. Parquet files are never edited in place. A change writes new files and records in the log that the old ones are no longer part of the table.

To read the table, Spark first reads the log. The log says exactly which Parquet files make up the latest version, and Spark reads only those. Every 10 commits, Delta also writes a **checkpoint** file that sums up the log, so readers never have to read thousands of small JSON files.

The diagram below shows how writers and readers use the log.

```mermaid
flowchart LR
    W["Writer job"] -->|"1. writes new files"| F[("Parquet data files")]
    W -->|"2. commits version N"| L["_delta_log"]
    R["Reader job"] -->|"reads log first"| L
    L -->|"lists current files"| R
    R -->|"reads only those"| F
```

> 💡 **Analogy:** The Delta transaction log is like a bank passbook that records every change, so you can see the balance at any earlier date (time travel).

## 3. ACID transactions and optimistic concurrency

The log gives Delta tables **ACID transactions**, the same guarantee databases give:

| Letter | Meaning | How Delta does it |
|---|---|---|
| **A**tomicity | A change happens fully or not at all | A change becomes visible only when its log file is written; a job that dies earlier leaves no trace for readers |
| **C**onsistency | Data always follows the table's rules | The schema is checked on every write |
| **I**solation | Readers and writers do not disturb each other | A reader works on one version (a snapshot) while writers add new ones |
| **D**urability | Committed data is not lost | Files and log live in cloud storage |

What if two jobs write to the same table at the same time? Delta uses **optimistic concurrency**: writers do not lock the table. Each writer prepares its files, then tries to commit the next version. If another writer committed first, Delta checks whether the two changes touch the same data. If not (for example, two appends), the second writer simply commits the version after it. If they conflict (for example, both updated the same rows), the second commit fails with a concurrent modification error, and the job can retry.

> 📌 **Remember:** Delta = Parquet files + `_delta_log`. The log makes writes all-or-nothing and keeps every version.

## 4. Creating a Delta table

Let's create the silver sales table from bronze, using the standard cleaning rules: remove exact duplicates, drop rows with missing qty or amount, and keep only known stores. On Databricks, `CREATE TABLE` makes a Delta table by default.

```sql
CREATE OR REPLACE TABLE retail.silver.sales AS
SELECT DISTINCT
    s.sale_id, s.sale_date, s.store_id, s.sku_id, s.qty, s.amount
FROM retail.bronze.sales s
JOIN retail.bronze.stores st
    ON s.store_id = st.store_id
WHERE s.qty IS NOT NULL
    AND s.amount IS NOT NULL;
```

From PySpark, you write a DataFrame as a Delta table like this:

```python
clean_sales_df.write.format("delta").mode("overwrite").saveAsTable("retail.silver.sales")
```

The table now has version 0, with 9 rows and a total amount of 4,490.00.

## 5. Schema enforcement and schema evolution

**Schema enforcement** means Delta refuses a write whose columns do not match the table. Suppose the stores start sending a new column, `channel` ("store" or "online"), from 2025-03-04. You read the new file with an explicit schema and append it to bronze:

```python
from pyspark.sql.types import StructType, StructField, StringType, IntegerType, DateType, DecimalType

new_schema = StructType([
    StructField("sale_id", IntegerType()),
    StructField("sale_date", DateType()),
    StructField("store_id", IntegerType()),
    StructField("sku_id", StringType()),
    StructField("qty", IntegerType()),
    StructField("amount", DecimalType(10, 2)),
    StructField("channel", StringType()),  # the new column
])
new_sales_df = spark.read.csv(
    "/Volumes/retail/bronze/raw_files/sales_2025-03-04.csv", header=True, schema=new_schema
)
new_sales_df.write.format("delta").mode("append").saveAsTable("retail.bronze.sales")
```

**Example output (shortened):**

```text
AnalysisException: A schema mismatch detected when writing to the Delta table ...
To enable schema migration using DataFrameWriter or DataStreamWriter, please set:
'.option("mergeSchema", "true")'.
```

The write fails, and nothing reaches the table. That protects every reader. If the new column is expected, you allow **schema evolution**, which adds the column to the table:

```python
(new_sales_df.write.format("delta")
    .mode("append")
    .option("mergeSchema", "true")
    .saveAsTable("retail.bronze.sales"))
```

Old rows now show NULL for `channel`. Schema evolution can add columns, but it does not silently change a column's type, such as text to number.

> ⚠️ **Common mistake:** Turning on `mergeSchema` everywhere "so jobs never fail". Then a typo in a source column name quietly creates a new column. Use it only where new columns are expected, such as bronze.

## 6. UPDATE, DELETE and MERGE

Plain Parquet cannot change single rows. Delta can, with normal SQL:

```sql
-- Examples of the syntax (we do not run these on our table)
UPDATE retail.silver.sales
SET qty = 2, amount = 700.00
WHERE sale_id = 10;

DELETE FROM retail.silver.sales
WHERE sale_date < '2025-01-01';
```

### MERGE: upsert late sales corrections

**MERGE** (also called an **upsert**) updates rows that already exist and inserts rows that are new, in one transaction. It is the most useful Delta command for pipelines.

Here is the situation. On 2025-03-04, corrections arrive for 2025-03-03. Store 102 says sale 9 was really 10 units, not 9. Store 101 resends sale 8, which earlier had missing values and was quarantined. First, put the corrections in a temporary view:

```sql
CREATE OR REPLACE TEMPORARY VIEW corrections AS
SELECT * FROM VALUES
    (9, DATE '2025-03-03', 102, 'SKU001', 10, 600.00),
    (8, DATE '2025-03-03', 101, 'SKU002', 3, 120.00)
AS c(sale_id, sale_date, store_id, sku_id, qty, amount);
```

Then merge them into silver, matching on `sale_id`:

```sql
MERGE INTO retail.silver.sales AS t
USING corrections AS c
    ON t.sale_id = c.sale_id
WHEN MATCHED THEN
    UPDATE SET *
WHEN NOT MATCHED THEN
    INSERT *;
```

**Example output (yours may look slightly different):**

| num_affected_rows | num_updated_rows | num_deleted_rows | num_inserted_rows |
|---|---|---|---|
| 2 | 1 | 0 | 1 |

Sale 9 matched, so it was updated. Sale 8 did not exist in silver, so it was inserted. Let's check the table:

```sql
SELECT
    COUNT(*) AS row_count,
    SUM(amount) AS total_amount
FROM retail.silver.sales;
```

**Output:**

| row_count | total_amount |
|---|---|
| 10 | 4670.00 |

The same MERGE in Python uses the `DeltaTable` API:

```python
from delta.tables import DeltaTable

target = DeltaTable.forName(spark, "retail.silver.sales")
(target.alias("t")
    .merge(corrections_df.alias("c"), "t.sale_id = c.sale_id")
    .whenMatchedUpdateAll()
    .whenNotMatchedInsertAll()
    .execute())
```

> 🎯 **Interview tip:** MERGE makes a pipeline **idempotent**: running it twice with the same corrections gives the same table, because the second run only updates rows to the values they already have. Say this word in interviews; it is what they listen for.

### Re-running one day: replaceWhere

Your GCP pipeline re-runs a day with dynamic partition overwrite. The Delta way to replace exactly one day is `replaceWhere`. It deletes and rewrites only the rows that match the condition, in one transaction:

```python
(daily_sales_df.write.format("delta")
    .mode("overwrite")
    .option("replaceWhere", "sale_date = '2025-03-01'")
    .saveAsTable("retail.gold.daily_store_sku_sales"))
```

## 7. Time travel

Because every version is kept in the log, you can query the table as it was in the past. This is called **time travel**. First, look at the history:

```sql
DESCRIBE HISTORY retail.silver.sales;
```

**Example output (selected columns; yours may look slightly different):**

| version | timestamp | operation | operationMetrics (short) |
|---|---|---|---|
| 2 | 2025-03-04 08:20:11 | OPTIMIZE | numRemovedFiles: 2, numAddedFiles: 1 |
| 1 | 2025-03-04 08:12:45 | MERGE | numTargetRowsUpdated: 1, numTargetRowsInserted: 1 |
| 0 | 2025-03-04 08:05:30 | CREATE OR REPLACE TABLE AS SELECT | numOutputRows: 9 |

(Version 2 comes from the OPTIMIZE command in section 8.) Now read version 0, before the corrections:

```sql
SELECT
    COUNT(*) AS row_count,
    SUM(amount) AS total_amount
FROM retail.silver.sales VERSION AS OF 0;
```

**Output:**

| row_count | total_amount |
|---|---|
| 9 | 4490.00 |

Other forms you should know:

```sql
-- The table as it was at a point in time
SELECT * FROM retail.silver.sales TIMESTAMP AS OF '2025-03-04 08:10:00';

-- Undo a bad change: make an old version the current one (this adds a new version)
RESTORE TABLE retail.silver.sales TO VERSION AS OF 0;
```

In Python: `spark.read.option("versionAsOf", 0).table("retail.silver.sales")`.

Time travel is useful for audits ("what did the planners see on Monday?"), for comparing before and after a change, and for undoing a bad load.

## 8. OPTIMIZE, Z-ORDER and liquid clustering

Daily appends and MERGEs create many small files over time, and many small files make reads slow (the **small files problem**). **OPTIMIZE** rewrites small files into fewer large ones (about 1 GB each by default). **Z-ORDER** sorts rows inside those files so that rows with similar values of a column sit together.

```sql
OPTIMIZE retail.silver.sales
ZORDER BY (store_id);
```

**Example output (shortened):**

```text
path: .../silver/sales
metrics: {numFilesAdded: 1, numFilesRemoved: 2, ...}
```

Why does Z-ORDER help? Delta keeps the minimum and maximum value of each column for every file. A query with `WHERE store_id = 101` skips every file whose range cannot contain 101. This is called **data skipping**. When rows for the same store sit together, many more files can be skipped.

> 💡 **Analogy:** Z-ORDER is like keeping the papers sorted by store inside each drawer. You can skip whole bundles at a glance instead of checking every sheet.

**Liquid clustering** is the newer option for new tables. You declare clustering columns with `CLUSTER BY (sale_date, store_id)` when you create the table, and Databricks keeps the data organized as it grows. It replaces both date-folder partitioning and Z-ORDER for new tables, and you can change the clustering columns later without rewriting the table.

## 9. VACUUM: cleaning up old files

OPTIMIZE and MERGE never delete old files immediately, because time travel may still need them. **VACUUM** deletes data files that are no longer part of any recent version.

```sql
VACUUM retail.silver.sales DRY RUN;        -- only lists the files it would delete
VACUUM retail.silver.sales;                -- deletes unused files older than 7 days
VACUUM retail.silver.sales RETAIN 168 HOURS;
```

The default **retention** is 7 days (168 hours). After VACUUM, you can no longer time travel to versions whose files were deleted. Delta also blocks a retention shorter than 7 days unless you switch off a safety check, because a running job might still be reading those files.

> ⚠️ **Common mistake:** Running `VACUUM ... RETAIN 0 HOURS` to "save space". It deletes the files that time travel and running readers need. Keep the default unless you have a strong reason.

## 10. Change Data Feed (brief)

**Change Data Feed (CDF)** makes a Delta table record which rows changed in each version. Downstream jobs can then read only the changes instead of the whole table.

```sql
ALTER TABLE retail.silver.sales
SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

SELECT sale_id, qty, amount, _change_type, _commit_version
FROM table_changes('retail.silver.sales', 3);
```

`_change_type` shows `insert`, `delete`, `update_preimage` (the old row) or `update_postimage` (the new row). CDF records changes only from the version where you switch it on, which is why the example reads from version 3.

## 11. Delta table vs plain Parquet folder

| Feature | Plain Parquet folder | Delta table |
|---|---|---|
| Storage | Parquet files | Parquet files + `_delta_log` |
| All-or-nothing writes | No | Yes (ACID) |
| UPDATE, DELETE, MERGE | Rewrite files yourself | Built in |
| Schema enforcement | No | Yes; evolution with `mergeSchema` |
| History and time travel | No | Yes, until VACUUM removes old files |
| Two writers at once | Unsafe | Optimistic concurrency |
| Small files | Fix by hand | OPTIMIZE, liquid clustering |
| Data skipping | Partition folders only | Per-file min/max statistics too |

## 12. Where this shows up on your CV

> 🧾 **On your CV:** "Databricks" in your skills, and in your first job bullet: "writes curated, partitioned outputs back to GCS".

Your curated outputs are partitioned Parquet with dynamic partition overwrite, so a re-run replaces only that day. That is a good design for a plain Parquet lake. If an interviewer asks how Delta would change it, compare them: `replaceWhere` replaces one day in a single transaction, MERGE applies late corrections without rewriting the whole day, time travel shows what planners saw before a fix, and OPTIMIZE handles small files. This answer shows you understand both worlds.

## Quick recap

- A plain Parquet folder has no transactions, updates, schema rules or history.
- A Delta table is Parquet files plus a `_delta_log` that records every commit as a new version.
- The log gives ACID transactions; optimistic concurrency handles two writers at once.
- Schema enforcement blocks mismatched writes; `mergeSchema` allows expected new columns.
- MERGE updates matching rows and inserts new ones in one transaction; it keeps pipelines idempotent.
- Time travel reads old versions with `VERSION AS OF` or `TIMESTAMP AS OF`; RESTORE undoes changes.
- OPTIMIZE compacts small files, Z-ORDER helps data skipping, and liquid clustering is the newer option.
- VACUUM deletes unused files older than the retention, 7 days by default.

## Check yourself

**1. What is inside a Delta table's folder, and what does the `_delta_log` do?**

<details>
<summary>Show answer</summary>

Parquet data files plus the `_delta_log` folder. The log records every commit: which files were added and removed, and the schema. Readers use it to find the files of the current (or any earlier) version.

</details>

**2. A job writing to a Delta table crashes halfway. What do readers see?**

<details>
<summary>Show answer</summary>

They see the last committed version, unchanged. The crashed job never wrote its commit file, so its half-written Parquet files are not part of any version.

</details>

**3. Write a MERGE that updates matching `sale_id` rows in `retail.silver.sales` from a view `corrections`, and inserts the rest.**

<details>
<summary>Show answer</summary>

```sql
MERGE INTO retail.silver.sales AS t
USING corrections AS c
    ON t.sale_id = c.sale_id
WHEN MATCHED THEN
    UPDATE SET *
WHEN NOT MATCHED THEN
    INSERT *;
```

</details>

**4. After the corrections, the silver table has 10 rows and 4,670.00. How do you see the numbers from before the MERGE?**

<details>
<summary>Show answer</summary>

Use time travel: `SELECT COUNT(*), SUM(amount) FROM retail.silver.sales VERSION AS OF 0;` returns 9 rows and 4,490.00.

</details>

**5. Someone ran `VACUUM ... RETAIN 0 HOURS` last week. Today you need version 0. What happens, and why?**

<details>
<summary>Show answer</summary>

The time travel query fails. VACUUM deleted the old data files that version 0 needed; the log still lists the version, but its files are gone.

</details>

**6. When does Z-ORDER BY (store_id) make a query faster?**

<details>
<summary>Show answer</summary>

When the query filters on `store_id`. Z-ORDER puts rows of the same store together in fewer files, so Delta's per-file min/max statistics let the query skip most files.

</details>

---
⬅️ Previous: [Databricks and the lakehouse](01_Databricks_And_The_Lakehouse.md) · 🏠 [Group home](README.md) · ➡️ Next: [Pipelines on Databricks](03_Pipelines_On_Databricks.md)
