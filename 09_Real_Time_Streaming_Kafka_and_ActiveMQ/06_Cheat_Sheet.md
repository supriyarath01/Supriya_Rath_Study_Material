# Real-Time Streaming: Kafka and ActiveMQ: Cheat Sheet

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## Messaging basics

| Term | One line |
|---|---|
| Latency | Delay from event to usable data: batch = hours, near-real-time = seconds to minutes, real-time = under a second |
| Event / event stream | A record of something that happened / a never-ending sequence of events |
| Producer / consumer / broker | Sends / processes / stores and delivers messages in between |
| Queue | Each message to exactly one consumer (bank token system) |
| Topic (pub-sub) | Every subscriber gets a copy (radio broadcast) |
| Ordering | Kept per queue or per partition; design for order per key (store_id) |
| At-most-once | May lose, never duplicates (mark done before processing) |
| At-least-once | Never loses, may duplicate (mark done after processing) |
| Exactly-once | At-least-once + idempotent consumer, or full-chain support |
| Idempotent consumer | A repeat changes nothing: dedupe by unique ID, upsert, write absolute values |
| Backpressure | Consumers cannot keep up: slow producers or buffer; lag grows |
| Retention | How long messages are kept: Kafka keeps for a time (replay); ActiveMQ deletes after ack |

## Kafka

| Term | One line |
|---|---|
| Broker / cluster | One Kafka server / a group of brokers; clients use bootstrap servers (`localhost:9092`) |
| Topic → partitions → offsets | Named stream → ordered logs → position numbers; order only within a partition |
| Record | Key + value + headers + timestamp |
| Key | `hash(key) % partitions` → same key, same partition, same order |
| Retention / compaction | 7 days by default / keep the latest record per key |
| Replication | Leader + followers; ISR = in-sync copies; `min.insync.replicas` with `acks=all` |
| acks | 0 = no wait, 1 = leader only, all = all in-sync replicas (default since 3.0) |
| Idempotent producer | Broker drops retry duplicates; default since 3.0 |
| Batching | `batch.size`, `linger.ms`, `compression.type` |
| Consumer group | Each partition read by one consumer per group; other groups read everything |
| Rebalance | Partitions handed out again when consumers join or leave |
| Offsets | Committed in `__consumer_offsets`; auto commit every 5 s by default; manual commit after processing = at-least-once |
| `auto.offset.reset` | `latest` (default) or `earliest` for a new group |
| Lag | Newest offset − committed offset |
| KRaft | Kafka stores its own metadata; Kafka 4.0 removed ZooKeeper |
| Connect / Schema Registry | Ready-made connectors / stored schemas with compatibility checks |
| Partition count | Max parallel consumers per group; can increase (keys remap), never decrease |

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --create --topic store-sales-events --partitions 3 --replication-factor 1
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic store-sales-events
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic store-sales-events --property parse.key=true --property key.separator=:
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic store-sales-events --from-beginning --property print.key=true
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group sales-stream-app
```

```python
producer = Producer({"bootstrap.servers": "localhost:9092", "acks": "all", "enable.idempotence": True})
producer.produce("store-sales-events", key="101", value=json.dumps(sale), on_delivery=on_delivery); producer.flush()
consumer = Consumer({"bootstrap.servers": "localhost:9092", "group.id": "sales-stream-app",
                     "auto.offset.reset": "earliest", "enable.auto.commit": False})
consumer.subscribe(["store-sales-events"]); msg = consumer.poll(1.0); consumer.commit(message=msg, asynchronous=False)
```

## Spark Structured Streaming

```python
raw_df = (spark.readStream.format("kafka")
    .option("kafka.bootstrap.servers", "localhost:9092")
    .option("subscribe", "store-sales-events")
    .option("startingOffsets", "latest").load())
events_df = raw_df.select(F.from_json(F.col("value").cast("string"), event_schema).alias("sale")).select("sale.*")
sales_5min_df = (events_df.withWatermark("event_time", "10 minutes")
    .groupBy(F.window("event_time", "5 minutes"), "store_id")
    .agg(F.sum("amount").alias("total_amount")))
(sales_5min_df.writeStream.outputMode("update").format("console")
    .option("checkpointLocation", "/tmp/checkpoints/sales_5min")
    .trigger(processingTime="1 minute").start())
```

| Idea | One line |
|---|---|
| Unbounded table | Each event is a new row; the query result updates in micro-batches |
| Kafka columns | `key`, `value` (binary), `topic`, `partition`, `offset`, `timestamp` |
| Event vs processing time | When it happened vs when Spark saw it; windows use event time |
| Windows | Tumbling `window(t, "5 minutes")`; sliding `window(t, "10 minutes", "5 minutes")` |
| Watermark | Max event time − delay; older events dropped, old state freed |
| Output modes | append (final rows), update (changed rows), complete (whole result) |
| Sinks | console (test), files (exactly-once, append), Kafka (at-least-once), `foreachBatch` (Delta MERGE, BigQuery) |
| Triggers | default, `processingTime`, `availableNow=True` (then stop); `once` deprecated |
| Exactly-once | Replayable source + checkpoint + idempotent sink |
| Dedup in a stream | `withWatermark(...)` then `dropDuplicatesWithinWatermark(["sale_id"])` |
| Monitoring | `query.status`, `query.lastProgress`, Spark UI Structured Streaming tab |

## ActiveMQ

| Term | One line |
|---|---|
| ActiveMQ | Java message broker: Classic (KahaDB store) and Artemis |
| JMS | Standard Java messaging interface (Jakarta Messaging) |
| Durable subscription | Topic subscriber whose messages wait while it is offline |
| Persistent message | Saved to disk; STOMP needs header `persistent: true` |
| Ack modes (JMS) | AUTO, CLIENT, DUPS_OK, SESSION_TRANSACTED |
| Ack modes (STOMP) | `auto`, `client` (cumulative), `client-individual` (one message) |
| Redelivery | Up to 6 redeliveries by default (Classic JMS client); backoff possible |
| DLQ | Poison messages end in `ActiveMQ.DLQ`; non-persistent ones are not sent there by default |
| Ports | OpenWire 61616 · STOMP 61613 · AMQP 5672 · MQTT 1883 · web console 8161 |

## The message bridge

- **Outbound:** run ends → JSON status (`message_id`, `job_name`, `business_date`, `status`, `row_count`, `output_path`, `run_id`) → `etl.job.status`; downstream starts only on `SUCCESS`.
- **Inbound:** `etl.job.trigger` (`FILES_READY`, `RERUN`) → validate → start the matching run → ack.
- **Reliability:** persistent messages · `client-individual` ack after success · retries with backoff (2 s, 4 s) · NACK → redelivery → `ActiveMQ.DLQ` · idempotency by `message_id` · structured `key=value` logs.

## Kafka vs ActiveMQ

| | Kafka | ActiveMQ |
|---|---|---|
| Core idea | Keep and replay | Deliver, acknowledge, delete |
| Order | Per partition (key) | Per queue; `JMSXGroupID` per key |
| Failures | Dead letter topic (build it) | Redelivery + DLQ built in |
| Best for | High-volume streams | Business messages between systems |

## Must remember

- At-least-once + idempotent consumer = exactly-once results.
- Order per key: Kafka key `store_id`; ActiveMQ message groups.
- Commit offsets or ack messages only after processing succeeds.
- Never delete a running query's checkpoint.
- Use event time and a watermark for business windows.
- Bridge: two queues, JSON messages, ack after success, DLQ for poison messages.

---
⬅️ Previous: [Kafka vs ActiveMQ, and design choices](05_Kafka_vs_ActiveMQ_And_Design_Choices.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](07_Interview_QA.md)
