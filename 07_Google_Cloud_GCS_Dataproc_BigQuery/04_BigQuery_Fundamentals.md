# BigQuery Fundamentals

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Lesson 4 of 6** · **Study time:** about 50 minutes
>
> **You will learn:**
> - what BigQuery is, and how its architecture separates storage from compute
> - projects, datasets and tables, the table types, and the ways to load data
> - how BigQuery is priced, and how partitioning and clustering cut the bytes a query scans
> - the cost and speed best practices, dry runs and the result cache
> - the GoogleSQL features you will use most: backticks, `SAFE_CAST`, `QUALIFY`, `EXCEPT`/`REPLACE`, arrays, dates, `TRUNC` and `ROUND`

## 1. The big picture, in plain words

**BigQuery** is Google Cloud's **data warehouse**: a database built for analyzing large amounts of data with SQL. It is **serverless**: you never create, size or patch any machines. You load or point to data, write SQL, and BigQuery runs the query on as much computing power as it needs, often scanning billions of rows in seconds.

BigQuery stores data in **columnar** form: each column is stored separately, so a query reads only the columns it mentions (see [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md)).

> 💡 **Analogy:** BigQuery is a giant library with very fast librarians. You ask a question, and thousands of librarians read the relevant pages at the same time. You pay for the pages they read, which in BigQuery means the bytes scanned.

## 2. The architecture, in plain words

BigQuery's key design idea is the **separation of storage and compute**. Data sits in one place; the machines that run queries are a separate, shared pool. Each side scales on its own.

- **Storage:** tables are kept in Google's distributed file system, **Colossus**, in a compressed columnar format called **Capacitor**.
- **Compute:** the query engine, **Dremel**, splits each query into many small pieces of work. Each piece runs in a **slot**: a unit of computing power (some CPU and memory). A large query may use thousands of slots at once.
- **Network:** a very fast internal network connects the two, so reading data from storage is quick.

The diagram shows one query.

```mermaid
flowchart LR
    Q["Your SQL query"] --> D["Dremel engine<br/>splits the work"]
    subgraph COMPUTE["Compute: slots"]
        S1["Slot"]
        S2["Slot"]
        S3["Slot"]
    end
    subgraph STORAGE["Storage: Colossus"]
        C[("Columnar files<br/>Capacitor format")]
    end
    D --> S1
    D --> S2
    D --> S3
    C -->|"only needed columns"| S1
    C -->|"only needed columns"| S2
    C -->|"only needed columns"| S3
    S1 --> R["Result"]
    S2 --> R
    S3 --> R
```

Because compute is not tied to storage, you can store a lot of data cheaply and pay for compute only when you query it.

## 3. Projects, datasets and tables

BigQuery names follow three levels: **project.dataset.table**.

- The **project** is the GCP project, such as `retail-project`.
- A **dataset** is a container of tables and views, with its own **location** (such as `US` or `us-central1`) and access rules. This material uses the datasets `raw`, `curated` and `validation`.
- A **table** holds the rows.

In SQL you wrap the full name in **backticks**, which is required when a name has a hyphen: `` `retail-project.curated.daily_store_sku_sales` ``.

| Table type | What it is | Typical use |
|---|---|---|
| **Native table** | Data stored inside BigQuery | Reporting tables; fastest to query |
| **External table** | A table definition over files that stay in GCS (CSV, Parquet...) | Query the data lake without loading it |
| **View** | A saved query, run each time you use it | Simple names over complex SQL; limit what users see |
| **Materialized view** | A saved query whose result BigQuery stores and refreshes automatically | Speed up repeated aggregations |

In your project, the curated Parquet files in GCS are exposed as external tables, so validation SQL can run on them right after the Spark job. External tables are covered in [BigQuery SQL, validation and connectors](05_BigQuery_SQL_Validation_And_Connectors.md).

## 4. Getting data in

| Method | How | Notes |
|---|---|---|
| **Load job** | `bq load`, the console, or the `LOAD DATA` SQL statement, from GCS or a local file | Batch loading uses a shared, free pool of slots |
| **External table** | Define a table over files in GCS | No copy; good for the lake |
| **Query results** | `CREATE TABLE ... AS SELECT` or `INSERT ... SELECT` | Build tables from other tables |
| **Streaming** | The Storage Write API sends rows one by one | For near-real-time data; paid per volume |

A load job from GCS, creating a table partitioned by date (syntax only):

```bash
bq load \
    --source_format=CSV \
    --skip_leading_rows=1 \
    --time_partitioning_field=sale_date \
    --time_partitioning_type=DAY \
    raw.sales \
    gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv \
    sale_id:INTEGER,sale_date:DATE,store_id:INTEGER,sku_id:STRING,qty:INTEGER,amount:NUMERIC
```

**Example output (yours may look slightly different):**

```text
Waiting on bqjob_r1a2b3c4d5_000001_1 ... (1s) Current status: DONE
```

The last argument is the schema, written as `name:TYPE` pairs. You will run a load like this in [Hands-on practice](07_Hands_On_Practice.md).

## 5. How BigQuery is priced

BigQuery charges separately for compute and storage.

**Compute (running queries)** has two models:

- **On-demand:** you pay per **byte processed** (scanned) by each query; the first 1 TiB per month is free. Simple, and you pay nothing when idle. Each table a query reads is billed at least 10 MB, so even tiny queries have a small minimum.
- **Capacity (editions):** you pay for a number of slots per hour, through the Standard, Enterprise or Enterprise Plus editions, with optional autoscaling. Predictable cost for heavy, steady use.

**Storage** is billed per GB per month. A table or partition that has not been modified for 90 days in a row becomes **long-term storage** and costs about half as much. Loading data in batch is free; streaming inserts are not.

> 📌 **Remember:** On-demand BigQuery bills the **bytes scanned**, not the rows returned. Partitioning, clustering and selecting fewer columns cut the bill; `LIMIT` does not.

## 6. Partitioned tables

A **partitioned table** is split into segments, usually one per day. When a query filters on the partition column, BigQuery reads only the matching partitions: this is **partition pruning**, and it reduces both time and bytes billed.

There are three ways to partition:

| Partitioning | Based on | Example |
|---|---|---|
| **Time-unit column** | A `DATE`, `TIMESTAMP` or `DATETIME` column, by hour, day, month or year | `PARTITION BY sale_date` |
| **Ingestion time** | When the row was loaded; queried through the pseudo-columns `_PARTITIONTIME` and `_PARTITIONDATE` | `PARTITION BY _PARTITIONDATE` |
| **Integer range** | An integer column cut into ranges | `PARTITION BY RANGE_BUCKET(store_id, GENERATE_ARRAY(0, 1000, 100))` |

The option **`require_partition_filter = TRUE`** makes BigQuery reject any query on the table that does not filter on the partition column, so nobody scans the whole history by accident.

> 💡 **Analogy:** Table partitioning is a cupboard with one labeled drawer per date. You open only the drawer you need.

## 7. Clustering

**Clustering** sorts the data inside each partition by up to **4 columns**, and stores it in blocks. When a query filters on a clustered column, BigQuery skips the blocks that cannot match. The order of the columns matters: filters on the first column help the most. BigQuery re-clusters new data automatically, at no cost.

Cluster on columns that are often used in filters, joins or `GROUP BY` and have many distinct values, such as `store_id` and `sku_id`.

> 💡 **Analogy:** Clustering keeps the files inside each drawer sorted by name, so finding one is quick.

Here is a reporting table that uses both (BigQuery):

```sql
CREATE TABLE `retail-project.curated.daily_sales_report`
PARTITION BY sale_date
CLUSTER BY store_id, sku_id
OPTIONS (require_partition_filter = TRUE)
AS
SELECT sale_date, store_id, region, sku_id, category, total_qty, total_amount, line_count
FROM `retail-project.curated.daily_store_sku_sales`
WHERE sale_date >= '2025-03-01';
```

The source, `daily_store_sku_sales`, is the curated output of the Spark job: one row per store, SKU and day, with `total_qty`, `total_amount` and `line_count` (the number of sale lines behind each row). A daily report now reads a single partition (BigQuery):

```sql
SELECT store_id, SUM(total_amount) AS total_amount
FROM `retail-project.curated.daily_sales_report`
WHERE sale_date = '2025-03-03'
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | total_amount |
|---|---|
| 102 | 540.00 |
| 103 | 350.00 |

(The results in this lesson were checked by running the same logic on the practice dataset. BigQuery may show `NUMERIC` values without trailing zeros, for example `540` instead of `540.00`.) Store 101 has no row for 2025-03-03, because its only sale that day went to quarantine.

| | Partitioning | Clustering |
|---|---|---|
| Splits data by | One column (date, ingestion time or integer range) | Up to 4 columns, sorted inside partitions |
| Cost known before running | Yes: a dry run shows the exact bytes | No: the dry run shows an upper bound |
| Best for | Date filters; dropping old data by partition | Filters on high-cardinality columns like store or SKU |

> ⚠️ **Common mistake:** Wrapping the partition column in a function, such as `WHERE FORMAT_DATE('%Y-%m', sale_date) = '2025-03'`. BigQuery may then be unable to prune partitions and scans everything. Write a plain range instead: `WHERE sale_date BETWEEN '2025-03-01' AND '2025-03-31'`.

## 8. Best practices for cost and speed

- **Avoid `SELECT *`.** Name only the columns you need; in a columnar store, every extra column is extra bytes. `SELECT * EXCEPT (...)` helps when you need most columns.
- **`LIMIT` does not reduce bytes scanned** on a normal table. `SELECT * ... LIMIT 10` still reads every column of every row. To look at data, use the free **table preview** in the console, or `bq head`.
- **Filter on the partition column** in every query, and use clustered columns in filters.
- **Pre-aggregate:** build daily summary tables (or materialized views) once, instead of re-scanning raw rows in every report.
- **Use approximate functions** when an estimate is enough, such as `APPROX_COUNT_DISTINCT(sku_id)`.
- **Check the cost first** with a dry run, and set a limit with the `maximum_bytes_billed` setting, so a query that would scan too much fails instead of costing money.

## 9. Dry runs and the result cache

A **dry run** checks a query and reports how many bytes it would scan, without running it and without cost:

```bash
bq query --use_legacy_sql=false --dry_run \
    'SELECT store_id, total_amount FROM `retail-project.curated.daily_sales_report` WHERE sale_date = "2025-03-03"'
```

**Example output (yours may look slightly different):**

```text
Query successfully validated. Assuming the tables are not modified, running this query will process 48 bytes of data.
```

Here the query reads only two columns of one small partition (2 rows × 24 bytes). The console shows the same estimate before you press Run. Your internship project also used dry runs, to check AI-generated SQL before running it (see [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md)).

BigQuery also keeps a **result cache**: if you run the exact same query again within about **24 hours** and the tables have not changed, BigQuery returns the stored result for free. The cache is not used when a query uses non-deterministic functions such as `CURRENT_TIMESTAMP()` or `RAND()`, when the tables have changed, or when the results are written to a destination table.

## 10. GoogleSQL basics

**GoogleSQL** is BigQuery's SQL dialect (it used to be called standard SQL). Most of it is the SQL you already know, and [Functions, dates, strings and NULLs](../03_SQL_and_MySQL/06_Functions_Dates_Strings_And_NULLs.md) compares MySQL and BigQuery functions side by side. These are the parts interviewers like to check.

### Data types

| Type | Holds |
|---|---|
| `INT64` | Whole numbers |
| `FLOAT64` | Approximate decimals (floating point) |
| `NUMERIC` | Exact decimals: 38 digits, up to 9 after the point; also written `NUMERIC(18, 2)` |
| `BIGNUMERIC` | Exact decimals with more digits (up to 38 after the point) |
| `STRING`, `BOOL`, `BYTES` | Text, true/false, binary data |
| `DATE`, `DATETIME`, `TIMESTAMP` | A calendar date; date and time; an exact moment in UTC |
| `ARRAY`, `STRUCT` | A list of values; a record with named fields |

### `SAFE_CAST`, `QUALIFY`, `EXCEPT` and `REPLACE`

`SAFE_CAST` returns `NULL` instead of failing when a value cannot be converted: `SAFE_CAST('five' AS INT64)` is `NULL`, while `SAFE_CAST('10' AS INT64)` is 10. (`SAFE_DIVIDE(a, b)` similarly returns `NULL` instead of a divide-by-zero error.)

`QUALIFY` filters on a window function result, like `HAVING` does for `GROUP BY`. Here is the latest row per store (BigQuery):

```sql
SELECT store_id, sale_date, sku_id, total_amount
FROM `retail-project.curated.daily_sales_report`
WHERE sale_date BETWEEN '2025-03-01' AND '2025-03-03'
QUALIFY ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY sale_date DESC, sku_id) = 1
ORDER BY store_id;
```

**Output:**

| store_id | sale_date | sku_id | total_amount |
|---|---|---|---|
| 101 | 2025-03-02 | SKU001 | 720.00 |
| 102 | 2025-03-03 | SKU001 | 540.00 |
| 103 | 2025-03-03 | SKU004 | 350.00 |

The `WHERE` on `sale_date` is needed anyway, because this table requires a partition filter. Window functions themselves are explained in [Window functions](../03_SQL_and_MySQL/05_Window_Functions.md).

`SELECT * EXCEPT (region, category)` returns every column except those two. `SELECT * REPLACE (UPPER(region) AS region)` returns every column, but with `region` replaced by the new expression.

### Arrays, structs and `UNNEST`

An **ARRAY** is a list of values in one cell, and a **STRUCT** is a group of named fields in one cell. BigQuery tables often store nested data this way to avoid joins. **`UNNEST`** turns an array into rows (BigQuery):

```sql
WITH store_skus AS (
    SELECT 101 AS store_id, ['SKU001', 'SKU002'] AS skus
    UNION ALL
    SELECT 103, ['SKU004', 'SKU005']
)
SELECT store_id, sku_id
FROM store_skus, UNNEST(skus) AS sku_id
ORDER BY store_id, sku_id;
```

**Output:**

| store_id | sku_id |
|---|---|
| 101 | SKU001 |
| 101 | SKU002 |
| 103 | SKU004 |
| 103 | SKU005 |

### Date functions

| Expression (BigQuery) | Result |
|---|---|
| `FORMAT_DATE('%A', DATE '2025-03-01')` | `Saturday` |
| `FORMAT_DATE('%Y-%m', DATE '2025-03-03')` | `2025-03` |
| `DATE_TRUNC(DATE '2025-03-03', MONTH)` | `2025-03-01` |
| `DATE_SUB(DATE '2025-03-03', INTERVAL 1 DAY)` | `2025-03-02` |
| `DATE_DIFF(DATE '2025-03-31', DATE '2025-03-01', DAY)` | `30` |
| `PARSE_DATE('%d/%m/%Y', '01/03/2025')` | `2025-03-01` |
| `EXTRACT(YEAR FROM DATE '2025-03-03')` | `2025` |
| `CURRENT_DATE()` | Today's date |

### `TRUNC` and `ROUND` on `NUMERIC`

`ROUND(x, 2)` rounds half away from zero (`ROUND_HALF_AWAY_FROM_ZERO`); for `NUMERIC` you can pass `'ROUND_HALF_EVEN'` as a third argument. `TRUNC(x, 2)` cuts extra digits without rounding (BigQuery):

```sql
SELECT
    TRUNC(NUMERIC '4.918273645', 2) AS truncated,
    ROUND(NUMERIC '4.918273645', 2) AS rounded,
    TRUNC(NUMERIC '1.13', 2) AS exact_truncated,
    TRUNC(1.13 * 100) / 100 AS float_truncated;
```

**Output:**

| truncated | rounded | exact_truncated | float_truncated |
|---|---|---|---|
| 4.91 | 4.92 | 1.13 | 1.12 |

The last column shows the same **float trap** as in Spark: `1.13 * 100` is a `FLOAT64` and becomes 112.99999999999999, so truncation gives 1.12. On exact `NUMERIC` values, `TRUNC` is safe. Note that `NUMERIC` keeps only 9 decimal places, so a `FLOAT64` with more digits is rounded when it is converted; this is the same scale rule as in [Window functions, UDFs and Spark SQL](../06_Apache_Spark_and_PySpark/05_Window_Functions_UDFs_And_Spark_SQL.md).

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery…", and at your internship, ai-analytics-agent "converts natural-language questions into SQL queries on Google BigQuery".

- **Validation:** your BigQuery SQL checks the curated output of each PySpark job before anyone uses it (lesson 5).
- **Reporting:** the replenishment planning team and the reporting dashboards read the curated data through BigQuery. Your optimization work used partitioned and clustered reporting tables, no `SELECT *`, filters on the partition column, and pre-aggregated tables, so report queries scan much less data (see [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md)).
- **Internship:** ai-analytics-agent generated BigQuery SQL from questions and checked it with a dry run before running it (see [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md)).

## Quick recap

- BigQuery is a serverless, columnar data warehouse; storage (Colossus) and compute (Dremel slots) are separate.
- Names are `project.dataset.table`, in backticks; tables can be native, external, views or materialized views.
- Data arrives by load jobs (free in batch), external tables, query results, or streaming.
- On-demand pricing bills bytes scanned (first 1 TiB per month free); capacity pricing bills slots; untouched data becomes cheaper long-term storage after 90 days.
- Partition by a date column (or ingestion time, or integer range), require a partition filter, and cluster by up to 4 filter columns.
- Avoid `SELECT *`; `LIMIT` does not cut bytes scanned; use dry runs, previews and the 24-hour result cache.
- GoogleSQL extras: `SAFE_CAST`, `QUALIFY`, `SELECT * EXCEPT/REPLACE`, `ARRAY`/`STRUCT`/`UNNEST`, `FORMAT_DATE`, `DATE_TRUNC`, `TRUNC` and `ROUND` on `NUMERIC`.

## Check yourself

**1. What does "separation of storage and compute" mean in BigQuery, and why is it useful?**

<details>
<summary>Show answer</summary>

Data is stored in Colossus, while queries run on a separate pool of slots in the Dremel engine. Each side scales on its own, so you can keep lots of data cheaply and pay for compute only when you query.

</details>

**2. A teammate runs `SELECT * FROM big_table LIMIT 10` to "save money". Does it?**

<details>
<summary>Show answer</summary>

No. On-demand pricing bills the bytes scanned, and `LIMIT` does not reduce them: BigQuery still reads every column of every row. Use the free table preview or `bq head`, or select a few columns with a partition filter.

</details>

**3. What is the difference between partitioning and clustering?**

<details>
<summary>Show answer</summary>

Partitioning splits a table into segments by one column, usually a date, so filters on it skip whole partitions, and a dry run can show the exact cost. Clustering sorts data inside partitions by up to 4 columns, so filters on those columns skip blocks; the dry run shows only an upper bound.

</details>

**4. Write a `QUALIFY` query that keeps the most recent row per store from a table with `store_id` and `sale_date`.**

<details>
<summary>Show answer</summary>

```sql
SELECT *
FROM `retail-project.curated.daily_sales_report`
WHERE sale_date >= '2025-03-01'
QUALIFY ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY sale_date DESC) = 1;
```

</details>

**5. Why does `TRUNC(1.13 * 100) / 100` return 1.12, and how do you avoid it?**

<details>
<summary>Show answer</summary>

`1.13 * 100` is computed as a `FLOAT64`, which stores 112.99999999999999, so `TRUNC` cuts it to 112. Use exact `NUMERIC` values instead, such as `TRUNC(NUMERIC '1.13', 2)`, which returns 1.13.

</details>

---
⬅️ Previous: [Dataproc](03_Dataproc.md) · 🏠 [Group home](README.md) · ➡️ Next: [BigQuery SQL, validation and connectors](05_BigQuery_SQL_Validation_And_Connectors.md)
