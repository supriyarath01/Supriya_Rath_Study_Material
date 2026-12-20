# Spark Structured Streaming with Kafka

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Lesson 3 of 5** · **Study time:** about 45 minutes
>
> **You will learn:**
> - how Spark treats a stream as a table that keeps growing, and processes it in micro-batches
> - how to read a Kafka topic, parse JSON events, and total them in 5-minute windows
> - what output modes, sinks, triggers, checkpoints and watermarks do
> - how to monitor a streaming query, and how streaming code differs from batch code

## 1. The big picture, in plain words

**Structured Streaming** is Spark's engine for processing streams. Its big idea is simple: treat a stream as a table that keeps growing. Every new event is a new row added to an **unbounded table** (a table with no end). You write a normal DataFrame query on it, and Spark keeps the result up to date as rows arrive.

Spark does this in **micro-batches**: every few seconds or minutes it takes the newly arrived rows, runs the query on them, updates the result, and writes the changes to a **sink** (the place where the output goes). The diagram below shows the flow.

```mermaid
flowchart LR
    K["Kafka topic<br/>store-sales-events"] -->|"new events"| I["Input table<br/>grows forever"]
    I -->|"each micro-batch"| Q["Your DataFrame query"]
    Q --> R["Result table<br/>sales per 5 minutes"]
    R -->|"changes"| S["Sink<br/>console, files, Delta"]
```

The good news: you already know the API. Streaming code is almost the same as the PySpark batch code you write every day.

## 2. Batch and streaming code side by side

| Step | Batch | Streaming |
|---|---|---|
| Read | `spark.read` | `spark.readStream` |
| Write | `df.write ... .save()` | `df.writeStream ... .start()` |
| How often it runs | Once | Again and again, one micro-batch at a time |
| Write behavior | `mode("overwrite")`, `mode("append")` | `outputMode("append")`, `"update"`, `"complete"` |
| When it runs | When you call it | Set by `trigger(...)` |
| Remembering progress | Not needed | `checkpointLocation` (required for real sinks) |

Most transformations (`select`, `filter`, `withColumn`, joins with static tables, `groupBy`) work the same in both.

## 3. Reading from Kafka

The Kafka source needs the broker address and the topic. Here we also define the schema of our sale events.

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import StructType, StructField, StringType, IntegerType, TimestampType, DecimalType

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

event_schema = StructType([
    StructField("sale_id", IntegerType()),
    StructField("event_time", TimestampType()),
    StructField("store_id", IntegerType()),
    StructField("sku_id", StringType()),
    StructField("qty", IntegerType()),
    StructField("amount", DecimalType(10, 2)),
])

raw_df = (spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "localhost:9092")
    .option("subscribe", "store-sales-events")
    .option("startingOffsets", "latest")       # where a brand-new query starts
    .option("maxOffsetsPerTrigger", 10000)     # cap per micro-batch (backpressure)
    .load())
```

`startingOffsets` can be `latest` (only new events) or `earliest` (everything Kafka still keeps). It matters only the first time; after that, the query continues from its checkpoint.

Outside Databricks, Spark needs the Kafka connector package that matches your Spark and Scala versions. For Spark 3.5 with Scala 2.12, for example:

```bash
spark-submit --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1 stream_sales.py
```

Every Kafka record arrives as a row with fixed columns:

| Column | Type | Meaning |
|---|---|---|
| `key` | binary | The record key, such as the store ID |
| `value` | binary | The record data, here our JSON event |
| `topic` | string | The topic name |
| `partition` | int | The partition number |
| `offset` | long | The offset inside the partition |
| `timestamp` | timestamp | The time Kafka stored the record |
| `timestampType` | int | Whether that time came from the producer or the broker |

## 4. Parsing the JSON value

`value` is raw bytes. We cast it to a string and parse the JSON with `from_json` and our explicit schema:

```python
events_df = (raw_df
    .select(F.from_json(F.col("value").cast("string"), event_schema).alias("sale"))
    .select("sale.*"))
```

You can test this parsing without Kafka. If you build `raw_df` with `spark.createDataFrame` from two JSON strings (sales 1001 and 1008) and run the same code with `show()`, you get:

**Output:**

```text
+-------+-------------------+--------+------+---+------+
|sale_id|event_time         |store_id|sku_id|qty|amount|
+-------+-------------------+--------+------+---+------+
|1001   |2025-03-01 09:01:10|101     |SKU001|2  |120.00|
|1008   |2025-03-01 09:04:50|102     |SKU001|1  |60.00 |
+-------+-------------------+--------+------+---+------+
```

> ⚠️ **Common mistake:** Letting Spark guess the schema of streaming JSON. A stream has no complete file to inspect, and a wrong guess breaks the query later. Always give `from_json` an explicit schema. A record that does not match it becomes NULL values, so count and check those.

### Cleaning, enriching and removing duplicates

Real-time ETL applies the same steps as your batch pipeline. Here are three of them on the event stream:

```python
stores_df = spark.read.csv("sample_data/stores.csv", header=True, inferSchema=True)

clean_events_df = (events_df
    .where(F.col("qty") > 0)                          # drop bad rows
    .withWatermark("event_time", "10 minutes")
    .dropDuplicatesWithinWatermark(["sale_id"])      # a resent sale counts once
    .join(F.broadcast(stores_df), "store_id", "left"))  # add store name and region
```

The join is a **stream-static join**: each micro-batch is joined with a normal DataFrame, here the small store master, so broadcasting it is cheap. `dropDuplicatesWithinWatermark` (Spark 3.5 and later, streaming only) drops repeats of the same `sale_id` that arrive within the watermark time. So Kafka's at-least-once delivery does not double count a sale.

## 5. Event time and processing time

There are two clocks in streaming:

- **Event time** is when the event really happened, written by the POS into the `event_time` field.
- **Processing time** is when Spark processes the event.

They differ because events can arrive late. Sale 1008 happened at 09:04:50, but the store's network was slow, and it reached Kafka after sale 1007 (09:11:40). For business numbers, such as "sales between 09:00 and 09:05", you must use event time. Otherwise a late sale is counted in the wrong period.

## 6. Windows

A **window** groups events into time buckets by event time.

- A **tumbling window** has a fixed size and no overlap: 09:00–09:05, 09:05–09:10, and so on. Each event falls into exactly one window. Code: `F.window("event_time", "5 minutes")`.
- A **sliding window** has a fixed size but starts more often than its size, so windows overlap. `F.window("event_time", "10 minutes", "5 minutes")` makes 10-minute windows every 5 minutes, so each event falls into two windows. Use it for moving totals.

> 💡 **Analogy:** A tumbling window is like a shop counting customers on a tally sheet and starting a fresh sheet every 5 minutes. A sliding window is like a "last 10 minutes" sign that the shop updates every 5 minutes.

## 7. Watermarks: how long to wait for late events

Spark cannot keep every window open forever, waiting for late events; memory would fill up. A **watermark** tells Spark how late an event may be and still count.

```python
events_df.withWatermark("event_time", "10 minutes")
```

Spark tracks the latest event time it has seen. The watermark is that time minus 10 minutes. Events older than the watermark are dropped, and windows that end before the watermark are closed for good, so their memory (the **state**) can be freed.

In our example, after Spark sees sale 1007 at 09:11:40, the watermark is about 09:01:40. Sale 1008 (09:04:50) is newer than that, so it still counts in the 09:00–09:05 window. A sale stamped 08:58:00 arriving at that point would be dropped.

> 💡 **Analogy:** A watermark is like a train that waits a few minutes for late passengers, then leaves. Passengers who come within the waiting time still catch it; anyone later misses it.

## 8. Output modes

The **output mode** decides what Spark writes to the sink after each micro-batch.

| Mode | What is written each time | Notes |
|---|---|---|
| **append** | Only new rows that will never change | With a window and a watermark, each window is written once, after the watermark passes its end |
| **update** | Only rows that changed in this micro-batch | Good for dashboards and for MERGE into a table |
| **complete** | The whole result table, every time | Only for aggregations, and only when the result stays small |

## 9. Sinks: where the results go

| Sink | Code | Delivery |
|---|---|---|
| Console | `.format("console")` | For testing only |
| Files (Parquet on GCS) | `.format("parquet").option("path", "gs://...")` | Exactly-once; append mode only |
| Kafka | `.format("kafka").option("topic", ...)` | At-least-once |
| Any batch writer | `.foreachBatch(my_function)` | As safe as your function |

**`foreachBatch`** hands you each micro-batch as a normal DataFrame, so you can use any batch writer, such as a Delta MERGE or the BigQuery connector. Here a MERGE makes the write idempotent: if Spark replays a micro-batch after a failure, the rows are updated again, not duplicated.

```python
from delta.tables import DeltaTable

def write_batch(batch_df, batch_id):
    # MERGE on the window and store, so a replayed batch changes nothing
    (DeltaTable.forName(spark, "retail.silver.sales_5min").alias("t")
        .merge(batch_df.alias("s"),
               "t.window_start = s.window_start AND t.store_id = s.store_id")
        .whenMatchedUpdateAll()
        .whenNotMatchedInsertAll()
        .execute())

(sales_5min_df.writeStream
    .foreachBatch(write_batch)
    .outputMode("update")
    .option("checkpointLocation", "gs://retail-curated-data/checkpoints/sales_5min/")
    .start())
```

To load BigQuery instead, the function would call `batch_df.write.format("bigquery")` with the options `table` and `temporaryGcsBucket` (`retail-temp`).

## 10. Triggers

A **trigger** decides when the next micro-batch runs.

| Trigger | Behavior |
|---|---|
| Default (none set) | Start the next micro-batch as soon as the last one finishes |
| `trigger(processingTime="1 minute")` | Run one micro-batch every minute |
| `trigger(availableNow=True)` | Process everything available now, then stop; good for scheduled jobs |
| `trigger(once=True)` | Older version of `availableNow`; deprecated |
| `trigger(continuous="1 second")` | Experimental low-latency mode with limited features |

## 11. Checkpoints and exactly-once

The **checkpoint** (`checkpointLocation`) is a folder where the query saves its progress: which Kafka offsets each micro-batch read, which batches finished, and the current state of the windows. After a crash or restart, the query continues exactly where it stopped, and replays the unfinished batch.

This gives **end-to-end exactly-once** results when three things come together:

1. A **replayable source**: Kafka can give the same offsets again.
2. The **checkpoint**: Spark knows exactly which offsets each batch covered.
3. An **idempotent sink**: the file sink, or a Delta MERGE, writes a replayed batch without duplicates.

The Kafka sink is only at-least-once, so its consumers must handle duplicates.

> 📌 **Remember:** Spark's Kafka source keeps its offsets in the checkpoint, not in a Kafka consumer group. Never delete a checkpoint folder of a running pipeline: the query would lose its place in the stream.

## 12. Full example: store sales per 5 minutes

Now let's put everything together. The query reads `store-sales-events`, parses each sale, and totals quantity and amount per store in 5-minute windows. It uses the `events_df` from section 4.

```python
sales_5min_df = (events_df
    .withWatermark("event_time", "10 minutes")      # accept events up to 10 minutes late
    .groupBy(F.window("event_time", "5 minutes"), "store_id")
    .agg(F.sum("qty").alias("total_qty"), F.sum("amount").alias("total_amount"))
    .select(F.col("window.start").alias("window_start"),
            F.col("window.end").alias("window_end"),
            "store_id", "total_qty", "total_amount"))

query = (sales_5min_df.writeStream
    .outputMode("update")
    .format("console")
    .option("truncate", False)
    .option("checkpointLocation", "/tmp/checkpoints/sales_5min")
    .trigger(processingTime="1 minute")
    .start())

query.awaitTermination()
```

Suppose sales 1001 to 1004 arrive in the first micro-batch, and sales 1005 to 1008 (with the late sale 1008) in the second. In update mode, the second micro-batch prints only the rows that changed:

**Example output (yours may look slightly different):**

```text
-------------------------------------------
Batch: 1
-------------------------------------------
+-------------------+-------------------+--------+---------+------------+
|window_start       |window_end         |store_id|total_qty|total_amount|
+-------------------+-------------------+--------+---------+------------+
|2025-03-01 09:00:00|2025-03-01 09:05:00|102     |2        |120.00      |
|2025-03-01 09:05:00|2025-03-01 09:10:00|101     |1        |60.00       |
|2025-03-01 09:05:00|2025-03-01 09:10:00|102     |2        |180.00      |
|2025-03-01 09:10:00|2025-03-01 09:15:00|103     |1        |180.00      |
+-------------------+-------------------+--------+---------+------------+
```

Notice the first row: the late sale 1008 updated store 102's 09:00–09:05 window from 60.00 to 120.00.

### Check the logic in batch mode

You can test the same window logic on your laptop without Kafka. Build a static DataFrame of the eight events and run the same `groupBy`:

```python
events = [
    (1001, "2025-03-01 09:01:10", 101, "SKU001", 2, "120.00"),
    (1002, "2025-03-01 09:02:30", 102, "SKU001", 1, "60.00"),
    (1003, "2025-03-01 09:03:45", 101, "SKU002", 3, "120.00"),
    (1004, "2025-03-01 09:06:05", 103, "SKU004", 1, "350.00"),
    (1005, "2025-03-01 09:07:20", 101, "SKU001", 1, "60.00"),
    (1006, "2025-03-01 09:08:55", 102, "SKU003", 2, "180.00"),
    (1007, "2025-03-01 09:11:40", 103, "SKU005", 1, "180.00"),
    (1008, "2025-03-01 09:04:50", 102, "SKU001", 1, "60.00"),   # arrives late
]
batch_df = (spark.createDataFrame(events, "sale_id INT, event_time STRING, store_id INT, sku_id STRING, qty INT, amount STRING")
    .withColumn("event_time", F.to_timestamp("event_time"))
    .withColumn("amount", F.col("amount").cast("decimal(10,2)")))

(batch_df
    .groupBy(F.window("event_time", "5 minutes"), "store_id")
    .agg(F.sum("qty").alias("total_qty"), F.sum("amount").alias("total_amount"))
    .select(F.col("window.start").alias("window_start"),
            F.col("window.end").alias("window_end"),
            "store_id", "total_qty", "total_amount")
    .orderBy("window_start", "store_id")
    .show(truncate=False))
```

**Output:**

```text
+-------------------+-------------------+--------+---------+------------+
|window_start       |window_end         |store_id|total_qty|total_amount|
+-------------------+-------------------+--------+---------+------------+
|2025-03-01 09:00:00|2025-03-01 09:05:00|101     |5        |240.00      |
|2025-03-01 09:00:00|2025-03-01 09:05:00|102     |2        |120.00      |
|2025-03-01 09:05:00|2025-03-01 09:10:00|101     |1        |60.00       |
|2025-03-01 09:05:00|2025-03-01 09:10:00|102     |2        |180.00      |
|2025-03-01 09:05:00|2025-03-01 09:10:00|103     |1        |350.00      |
|2025-03-01 09:10:00|2025-03-01 09:15:00|103     |1        |180.00      |
+-------------------+-------------------+--------+---------+------------+
```

This is the final state the streaming query reaches after both micro-batches. Testing the logic in batch first is a good habit before you run it as a stream.

## 13. Monitoring a streaming query

A running query object tells you how it is doing:

```python
print(query.status)         # is it running, waiting for data, or processing?
print(query.lastProgress)   # numbers about the last micro-batch
```

**Example output of `lastProgress` (shortened; yours may look slightly different):**

```json
{
  "batchId": 1,
  "numInputRows": 4,
  "inputRowsPerSecond": 0.07,
  "processedRowsPerSecond": 2.9,
  "durationMs": {"triggerExecution": 1380},
  "eventTime": {"watermark": "2025-03-01T08:56:05.000Z"},
  "stateOperators": [{"numRowsTotal": 6, "numRowsUpdated": 4, "numRowsDroppedByWatermark": 0}],
  "sources": [{"description": "KafkaV2[Subscribe[store-sales-events]]",
               "endOffset": {"store-sales-events": {"0": 3, "1": 3, "2": 2}}}]
}
```

Watch three things. If `processedRowsPerSecond` stays below `inputRowsPerSecond`, the query is falling behind. If `triggerExecution` grows longer than the trigger interval, micro-batches are too slow. If `numRowsDroppedByWatermark` rises, events arrive later than your watermark allows. The Spark UI also has a **Structured Streaming** tab with charts of input rate, processing rate and batch duration.

## 14. Where this shows up on your CV

> 🧾 **On your CV:** "Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL" and "Real-time Data Streaming".

"Real-time ETL with PySpark and Kafka" means exactly this lesson: Structured Streaming reads a Kafka topic, parses and cleans events with an explicit schema, aggregates them by event-time windows with a watermark, and writes to a sink with a checkpoint. When asked to describe a real-time pipeline, walk through these steps in order: source, schema, transformations, windows and watermark, output mode, sink, checkpoint and monitoring.

> 🎯 **Interview tip:** A favorite question is "How do you get exactly-once in Structured Streaming?" Answer in one line: "A replayable source like Kafka, plus the checkpoint, plus an idempotent sink such as a Delta MERGE." Then explain each part briefly.

## Quick recap

- Structured Streaming treats a stream as an unbounded table and processes it in micro-batches.
- Streaming code uses `readStream` and `writeStream`; most transformations are the same as in batch.
- Kafka rows have `key`, `value`, `topic`, `partition`, `offset` and `timestamp`; parse `value` with `from_json` and an explicit schema.
- Use event time for business windows; tumbling windows do not overlap, sliding windows do.
- A watermark says how late an event may be; older events are dropped and old state is freed.
- Output modes are append, update and complete; triggers decide when micro-batches run.
- Replayable source + checkpoint + idempotent sink = end-to-end exactly-once.
- Monitor with `lastProgress` and the Spark UI's Structured Streaming tab.

## Check yourself

**1. What does "a stream is an unbounded table" mean?**

<details>
<summary>Show answer</summary>

Every new event is treated as a new row appended to a table that never ends. You write a normal query on that table, and Spark keeps the result up to date as new rows arrive.

</details>

**2. Sale 1008 happened at 09:04:50 but arrived after a sale from 09:11:40. With a 10-minute watermark, is it counted? In which window?**

<details>
<summary>Show answer</summary>

Yes. The watermark is about 09:01:40, and 09:04:50 is newer than that. It is counted in the 09:00–09:05 window, because windows use event time.

</details>

**3. Which output mode would you use to MERGE window totals into a Delta table, and why?**

<details>
<summary>Show answer</summary>

Update mode. It writes only the windows that changed in each micro-batch, and the MERGE updates those rows in the table.

</details>

**4. What three things together give end-to-end exactly-once results?**

<details>
<summary>Show answer</summary>

A replayable source (such as Kafka), the checkpoint (which records the offsets of each micro-batch), and an idempotent sink (such as the file sink or a Delta MERGE).

</details>

**5. Write the line that turns the Kafka `value` column into typed columns using `event_schema`.**

<details>
<summary>Show answer</summary>

```python
events_df = raw_df.select(F.from_json(F.col("value").cast("string"), event_schema).alias("sale")).select("sale.*")
```

</details>

**6. Your query's `processedRowsPerSecond` is lower than `inputRowsPerSecond` for an hour. What does it mean, and what can you do?**

<details>
<summary>Show answer</summary>

The query is falling behind, so lag grows. Give it more resources, make the transformations cheaper, use a topic with more partitions for more parallel tasks, or tune `maxOffsetsPerTrigger` and the trigger interval.

</details>

---
⬅️ Previous: [Apache Kafka fundamentals](02_Apache_Kafka_Fundamentals.md) · 🏠 [Group home](README.md) · ➡️ Next: [ActiveMQ and the message bridge pattern](04_ActiveMQ_And_The_Message_Bridge_Pattern.md)
