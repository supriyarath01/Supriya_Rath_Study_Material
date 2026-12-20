# Data Ingestion

> **Group:** 05 · Data Engineering Concepts · **Lesson 2 of 6** · **Study time:** about 30 minutes
>
> **You will learn:**
> - the four kinds of data sources, and the difference between push and pull
> - full load vs incremental load, the high-water mark, and change data capture (CDC)
> - how a landing zone is organized, and how to check that the right files arrived
> - what to do with late or missing files, and how to make ingestion safe to re-run

## 1. The big picture, in plain words

**Data ingestion** is the work of bringing data from the systems that create it into your data platform. A **data platform** is the set of storage and processing tools where a company keeps and prepares its data. Ingestion is the first stage of every pipeline. If it goes wrong, every later step works on wrong or missing data.

Ingestion sounds simple: "copy the data over". In practice, you must answer many questions. Who sends the data, and when? Do we copy everything, or only what changed? What if a file arrives late, half-written, or twice?

> 💡 **Analogy:** Think of the receiving dock at the back of a supermarket. Trucks drop boxes there every morning. A clerk checks the delivery note, counts the boxes, and stacks them in the back room. Nothing goes on the shelves until it has been checked. Ingestion is that receiving dock for data.

## 2. Where data comes from, and who sends it

Data reaches a platform from four main kinds of sources.

| Source type | Retail example | Common way to ingest |
|---|---|---|
| **Files** (CSV, JSON, Parquet) | Store systems export daily sales as CSV files | Copy into a storage bucket, then read with Spark |
| **Databases** (MySQL, PostgreSQL) | The online order system keeps orders in MySQL | Query and export, or use CDC (section 5) |
| **APIs** | A supplier's system returns delivery dates as JSON | A Python script calls the API and saves the reply |
| **Event streams** | Each checkout sends a sale event the moment it happens | A streaming platform such as Apache Kafka |

An **API** (application programming interface) lets one program ask another program for data over the network. An **event** is a small record of something that just happened, such as "store 101 sold 2 packets of milk at 10:15". Event streams are ingested continuously; Kafka is covered in [Apache Kafka fundamentals](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/02_Apache_Kafka_Fundamentals.md).

Data can move in two ways:

- **Push:** the source system sends the data to you. For example, store systems upload their files into your bucket.
- **Pull:** your pipeline fetches the data. For example, your job queries a MySQL database at 2 AM.

In your Fairway Stores project, ingestion is push-based. Every night, the client's store systems drop the daily sales and inventory CSV files into the Google Cloud Storage (GCS) raw bucket. You do not control when they arrive, so you need arrival checks (section 6).

## 3. Full load or incremental load?

A **full load** copies the whole source every time. An **incremental load** copies only the rows that are new or changed since the last run.

| | Full load | Incremental load |
|---|---|---|
| What is copied | Everything, every run | Only new or changed rows |
| Speed and cost | Slow and costly for big tables | Fast and cheap |
| Good for | Small master data: 3 stores, 5 products | Big, growing data: millions of sales rows a day |

Most pipelines use both. Small **master data** (reference data that changes rarely, such as the list of stores) is fully reloaded. Big **transaction data** (one row per business event, such as each sale) is loaded incrementally.

> 📌 **Remember:** Full load = copy everything. Incremental load = copy only what changed since last time. Use a full load for small tables and an incremental load for big, growing ones.

## 4. The high-water mark: remembering where you stopped

An incremental load must remember how far it got last time. That memory is called the **high-water mark**. It is usually the latest date or timestamp that was loaded successfully.

Let's see it in SQL on the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)). A small **control table** (a table that stores facts about the pipeline itself) remembers that sales were loaded up to 2025-03-02. The next run picks up only newer rows.

```sql
-- A small control table remembers how far each table was loaded
CREATE TABLE load_control (
    table_name       VARCHAR,
    last_loaded_date DATE
);
INSERT INTO load_control VALUES ('sales', DATE '2025-03-02');

-- Step 1: extract only rows newer than the high-water mark
SELECT s.sale_id, s.sale_date, s.store_id, s.sku_id, s.qty, s.amount
FROM sales AS s
WHERE s.sale_date > (
    SELECT last_loaded_date
    FROM load_control
    WHERE table_name = 'sales'
)
ORDER BY s.sale_id;

-- Step 2: after the load succeeds, move the mark forward
UPDATE load_control
SET last_loaded_date = (SELECT MAX(sale_date) FROM sales)
WHERE table_name = 'sales';

SELECT * FROM load_control;
```

**Output** (standard SQL). First the extracted rows, then the control table after the update:

| sale_id | sale_date | store_id | sku_id | qty | amount |
|---|---|---|---|---|---|
| 8 | 2025-03-03 | 101 | SKU002 | NULL | NULL |
| 9 | 2025-03-03 | 102 | SKU001 | 9 | 540.00 |
| 10 | 2025-03-03 | 103 | SKU004 | 1 | 350.00 |
| 11 | 2025-03-03 | 999 | SKU001 | 2 | 120.00 |

| table_name | last_loaded_date |
|---|---|
| sales | 2025-03-03 |

Only the 4 rows of 2025-03-03 were extracted. Notice that the bad rows came in too: sale 8 has no quantity, and sale 11 is from the unknown store 999. Ingestion brings data in as it is. Cleaning happens in the next stage.

The diagram below shows the loop that every incremental load follows.

```mermaid
flowchart LR
    A["Read the mark<br/>from the control table"] --> B["Extract rows<br/>newer than the mark"]
    B --> C["Load them into<br/>the platform"]
    C --> D{"Load<br/>succeeded?"}
    D -->|"yes"| E["Move the mark to<br/>the newest loaded date"]
    D -->|"no"| F["Keep the old mark<br/>and retry"]
```

> ⚠️ **Common mistake:** Moving the mark forward before the load has finished. If the load then fails, the next run starts after the lost rows, and they are never loaded. Always update the mark last, and only after success.

A date-based mark misses **late-arriving data**. If a store sends a correction for 2025-03-01 on 2025-03-04, a mark of "newer than 2025-03-03" skips it. Common fixes are a mark on a "last updated" timestamp, or re-reading a small window (for example, the last 3 days) on every run.

## 5. Change data capture (CDC)

A high-water mark only sees rows with a newer date or timestamp. It cannot see a row that was **deleted** in the source.

**Change data capture (CDC)** solves this. CDC captures every insert, update and delete in a source database and passes each change on as an event. Log-based CDC reads the database's **transaction log**: the file where a database records every change (in MySQL it is called the **binlog**). So it puts almost no extra load on the source tables.

| | Query-based incremental load | Log-based CDC |
|---|---|---|
| How it finds changes | `WHERE updated_at > last_mark` | Reads the database's change log |
| Sees deletes | No | Yes |
| Setup effort | Low | Higher: needs a CDC tool |

Common CDC tools are Debezium (which sends changes to Kafka) and Google Cloud Datastream.

> 🎯 **Interview tip:** If asked "How do you load only changed data?", give both answers: "For simple cases, I use a high-water mark on a date or updated_at column. When deletes matter, or the table is large and busy, I would use log-based CDC, which reads the database's change log."

## 6. The landing zone and file arrival checks

The **landing zone** (also called the **raw zone**) is the first place where ingested data is stored, exactly as it arrived. Nobody edits files there. If anything goes wrong later, you can always re-process from these originals.

A good landing zone uses one folder per source and per date, named with the pattern `dt=YYYY-MM-DD`. This is the layout in your project:

```text
gs://retail-raw-data/
├── sales/
│   ├── dt=2025-03-01/
│   │   └── sales_2025-03-01.csv
│   └── dt=2025-03-02/
│       └── sales_2025-03-02.csv
└── inventory/
    └── dt=2025-03-01/
        └── inventory_2025-03-01.csv
```

To process or re-run one day, a job reads one folder. Spark and BigQuery also understand `key=value` folder names and can skip folders they do not need. This idea, **partitioning**, is explained in [Storage formats, partitioning, lake and warehouse](04_Storage_Formats_Partitioning_Lake_And_Warehouse.md).

### Did the right file arrive?

With push-based ingestion, a file can be late, missing, half-written or empty. So a pipeline checks the files before it starts:

1. **The expected file is present** in the expected folder.
2. **A `_SUCCESS` marker exists.** This empty file is written last, after all data files are complete. If it is missing, the sender may still be writing. Spark writes the same marker after a successful write.
3. **The file is not empty**, and its **header** (the first line, with the column names) is correct.
4. **The row count matches** what the sender says it sent, for example in a small **manifest file** that lists what was sent.

Let's run some of these checks in Python on the practice file.

```python
import csv
from pathlib import Path

expected_columns = ["sale_id", "sale_date", "store_id", "sku_id", "qty", "amount"]
path = Path("sample_data/sales.csv")

# Check 1: the expected file is present
if not path.exists():
    raise FileNotFoundError(f"Expected file is missing: {path}")

with open(path, newline="") as f:
    reader = csv.reader(f)
    header = next(reader)                 # Check 3: the header is right
    row_count = sum(1 for _ in reader)    # Check 4: count the data rows

print("file found:", path.name)
print("header ok:", header == expected_columns)
print("data rows:", row_count)
```

**Output:**

```text
file found: sales.csv
header ok: True
data rows: 12
```

In the cloud, the same checks run against a GCS folder instead of a local file (see [Cloud Storage (GCS)](../07_Google_Cloud_GCS_Dataproc_BigQuery/02_Cloud_Storage_GCS.md)).

### Late and missing files

- **Wait and retry** for a fixed time, for example every 10 minutes until a cut-off time.
- **Alert** the team if the file has not arrived by the cut-off. Do not wait forever.
- **Never process a partial day silently.** If one store's file is missing, totals are too low and planners may order the wrong stock.
- **Re-run the day** when the late file arrives. This is safe only if the pipeline is idempotent (section 8).

## 7. Schema-on-write vs schema-on-read

A **schema** is the list of columns and their data types, for example `sale_id INT, sale_date DATE, amount DECIMAL(10,2)`.

- **Schema-on-write:** data must match the schema *before* it is stored. Rows that do not fit are rejected at load time. MySQL tables and BigQuery native tables work this way.
- **Schema-on-read:** data is stored exactly as it arrived, and the schema is applied *when a program reads it*. Data lakes work this way, for example CSV files in GCS read by Spark.

| | Schema-on-write | Schema-on-read |
|---|---|---|
| Bad data | Rejected at load | Stored; found when read |
| Flexibility | Low: changes need a schema change first | High: store first, decide later |
| Example | A MySQL table, a BigQuery native table | Raw CSV files in GCS, a BigQuery external table |

Your pipeline uses both ideas. Raw CSV files land in GCS untouched (schema-on-read). Your PySpark job then reads them with an **explicit schema**: a schema you write in code, instead of letting Spark guess. See [Reading, writing and schemas](../06_Apache_Spark_and_PySpark/03_Reading_Writing_And_Schemas.md).

## 8. Idempotent ingestion: safe to run twice

A pipeline step is **idempotent** if running it twice gives the same result as running it once. Pipelines are re-run all the time: after a failure, after a late file, or by mistake.

If an ingestion step **appends** the day's rows and runs twice for 2025-03-01, every sale is stored twice and the totals double. An idempotent step **replaces** that day's data instead, so a second run changes nothing. Common ways to get there:

- **Overwrite by date:** write each day to its own folder or partition, and replace only that folder on a re-run.
- **Use stable file names**, such as `sales_2025-03-01.csv`, never a name like `latest.csv`.
- **Remove duplicates by a business key**, such as `sale_id`, when the source may send a row again.

> 💡 **Analogy:** Pressing a lift button five times calls one lift, not five. An idempotent step works the same way: running it again does not create extra data.

Idempotency, re-runs and backfills are explained in full in [ETL, ELT and data transformation](03_ETL_ELT_And_Data_Transformation.md).

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Data Ingestion" is in your skills list, and your first job bullet says your pipeline "reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets".

Here is how this lesson maps to your Fairway Stores project:

- **Source and method:** files, pushed every night by the client's store systems into the GCS raw bucket.
- **Landing zone:** one folder per source and business date, such as `gs://retail-raw-data/sales/dt=2025-03-01/`.
- **Incremental by date:** each run processes one business date; the small store and product master data is read in full.
- **Schema-on-read:** raw CSV files stay untouched; PySpark applies an explicit schema when it reads them.
- **Idempotent:** a re-run for the same date replaces only that date's output.

The real-time pipelines with Kafka in your summary are streaming ingestion, covered in group 09.

## Quick recap

- Data ingestion brings data from source systems into the data platform; it is the first stage of every pipeline.
- Data comes from files, databases, APIs and event streams, either pushed by the source or pulled by your pipeline.
- A full load copies everything; an incremental load copies only new or changed rows.
- A high-water mark remembers how far the last successful load got; move it only after success.
- Log-based CDC reads a database's change log, so it also captures deletes.
- A landing zone keeps raw files untouched, one folder per source and date (`dt=YYYY-MM-DD`).
- Check that files arrived complete, and make ingestion idempotent so re-runs are safe.

## Check yourself

**1. Every day your pipeline loads a 3-row store list and 4 million sales rows. Which should be a full load, and which an incremental load?**

<details>
<summary>Show answer</summary>

The store list should be a full load: it is tiny, so copying it all is cheap and simple. The sales data should be an incremental load: copying all the history every day would be slow and costly, so you load only the new day.

</details>

**2. What is a high-water mark, and when should you update it?**

<details>
<summary>Show answer</summary>

It is the bookmark of how far the last successful load got, usually the latest loaded date or timestamp. Update it only after the load succeeds. If you update it first and the load fails, the next run skips the lost rows.

</details>

**3. Why can a query like `WHERE updated_at > last_mark` not catch deleted rows? What can?**

<details>
<summary>Show answer</summary>

A deleted row no longer exists in the source table, so no query on that table can return it. Log-based change data capture (CDC) can, because the database's change log records deletes too.

</details>

**4. Your ingestion job appends rows, and it ran twice for the same date by mistake. What happened, and how would you make it idempotent?**

<details>
<summary>Show answer</summary>

Every row for that date is now stored twice, so the totals are doubled. To make it idempotent, write each date to its own folder or partition and overwrite only that date on a re-run (or remove duplicates by `sale_id`).

</details>

---
⬅️ Previous: [What is data engineering?](01_What_Is_Data_Engineering.md) · 🏠 [Group home](README.md) · ➡️ Next: [ETL, ELT and data transformation](03_ETL_ELT_And_Data_Transformation.md)
