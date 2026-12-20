# Apache Kafka Fundamentals

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Lesson 2 of 5** · **Study time:** about 50 minutes
>
> **You will learn:**
> - how Kafka stores events: brokers, topics, partitions and offsets
> - how keys keep events in order, and how replication keeps them safe
> - how producers send records and how consumer groups share the reading
> - how to use Kafka from the command line and from Python

## 1. The big picture, in plain words

**Apache Kafka** is an open-source platform for storing and moving event streams. It was first built at LinkedIn and is now an Apache project. Companies use it to carry huge numbers of events, such as every sale from every till, between systems in real time.

At its heart, Kafka is a **log**: an ordered list of records where new records are only ever added at the end. Records are never changed. Kafka keeps the log on disk, across several machines, so it is **durable** (it survives crashes) and **distributed** (spread over many servers). Reading a record does not delete it. Each consumer reads at its own pace and remembers where it stopped.

> 💡 **Analogy:** A Kafka topic is like a notebook where new lines are only added at the end. Each reader keeps a bookmark (offset) of where they stopped.

## 2. Brokers and the cluster

A **broker** is one Kafka server. A **cluster** is a group of brokers working together; production clusters usually have three or more. Each broker stores part of the data.

Programs connect to the cluster through one or more **bootstrap servers**, such as `localhost:9092` on your own machine. The first broker they reach tells them about the rest of the cluster.

## 3. Topics, partitions and offsets

A **topic** is a named stream of records, such as `store-sales-events`. Each topic is split into **partitions**. A partition is one ordered log, stored on one broker. Each record in a partition gets an **offset**: its position number, starting at 0.

Kafka keeps order **inside a partition only**. Records in partition 1 are in order, but Kafka does not order records across partitions. The diagram below shows a producer writing to three partitions, and a consumer keeping a bookmark in each.

```mermaid
flowchart LR
    PR["Producer"] -->|"key 102"| P0["Partition 0<br/>offsets 0, 1, 2"]
    PR -->|"key 101"| P1["Partition 1<br/>offsets 0, 1, 2"]
    PR -->|"key 103"| P2["Partition 2<br/>offsets 0, 1"]
    P0 --> C["Consumer<br/>one bookmark per partition"]
    P1 --> C
    P2 --> C
```

Why split a topic at all? Because one partition can be read by only one consumer of a team at a time. More partitions let more consumers work in parallel.

> 💡 **Analogy:** Partitions are the same notebook split into several notebooks, so many people can write and read at once.

## 4. Records and keys

A **record** (also called a message or event) has four parts:

| Part | What it holds | Example |
|---|---|---|
| **Key** | Optional; decides the partition | `"101"` (the store ID) |
| **Value** | The data itself, often JSON | `{"sale_id": 1001, "store_id": 101, "sku_id": "SKU001", "qty": 2, "amount": 120.00}` |
| **Headers** | Optional extra labels | `source=pos` |
| **Timestamp** | When the record was created | `2025-03-01T09:01:10` |

When a record has a key, the producer turns the key into a number with a **hash function** and picks the partition from it, roughly `hash(key) % number_of_partitions`. The same key always gives the same partition. So if you use `store_id` as the key, every event of store 101 lands in the same partition and stays in order. Events of different stores go to different partitions and can be processed in parallel. Records without a key are spread across partitions, with no order between them.

> ⚠️ **Common mistake:** Choosing a key with a few huge values, such as one giant store. That store's partition gets far more data than the others, and its consumer becomes the bottleneck. This is data skew. Pick a key that spreads load evenly but still keeps the order you need.

## 5. Retention and log compaction

Kafka deletes old records by **retention** rules, not because someone read them. By default, records are kept for 7 days (`retention.ms`); a size limit (`retention.bytes`) is also possible. Within that time, any consumer can go back and replay records.

**Log compaction** (`cleanup.policy=compact`) is a different rule: Kafka keeps at least the latest record for each key and removes older ones. It suits "current state" topics, such as the latest stock level for each store and SKU.

## 6. Replication: keeping data safe

Each partition is copied to several brokers. The **replication factor** is the number of copies, often 3. One copy is the **leader**: it handles all writes and reads. The others are **followers**: they copy the leader. The diagram below shows partition 0 with three copies.

```mermaid
flowchart LR
    PR["Producer"] -->|"writes"| L["Partition 0 leader<br/>broker 1"]
    L -->|"copies"| F1["Follower<br/>broker 2"]
    L -->|"copies"| F2["Follower<br/>broker 3"]
```

The **ISR** (in-sync replicas) is the set of copies that are fully caught up with the leader. If the leader's broker fails, an in-sync follower becomes the new leader, and no confirmed data is lost.

The setting **`min.insync.replicas`** (often 2) says how many in-sync copies must hold a record before a write with `acks=all` counts as successful. With replication factor 3 and `min.insync.replicas=2`, the cluster survives one broker failure without losing any acknowledged record.

> 💡 **Analogy:** Replication is like keeping photocopies of an important register in three branch offices. If one branch burns down, the other two still have every page.

## 7. Producers

A **producer** sends records to a topic. Its settings decide the balance between safety and speed.

| Setting | What it does |
|---|---|
| `acks=0` | Does not wait for any confirmation. Fastest, but records can be lost. |
| `acks=1` | Waits for the leader only. A record can be lost if the leader dies before followers copy it. |
| `acks=all` | Waits for all in-sync replicas. Safest; the default since Kafka 3.0. |
| `retries` | Sends again after temporary errors, until a delivery timeout. |
| `enable.idempotence=true` | The broker drops duplicates caused by retries and keeps order. The default since Kafka 3.0. |
| `batch.size`, `linger.ms` | Groups records into batches; `linger.ms` is how long to wait to fill a batch. Bigger batches give more throughput, with a little delay. |
| `compression.type` | Compresses each batch (`snappy`, `lz4`, `zstd`, `gzip`) to save network and disk. |

Batching is the main speed lever. With `linger.ms=20`, the producer waits up to 20 ms, and all records for the same partition sent in that time travel to the broker in one request instead of many.

An **idempotent producer** solves a classic problem. The producer sends a record, the broker saves it, but the confirmation gets lost. The producer retries and sends it again. Without idempotence, the record is stored twice. With it, the broker recognizes the repeat and drops it.

## 8. Consumers and consumer groups

A **consumer** reads records by asking the broker for new ones in a loop (called **polling**). Consumers work in **consumer groups**, named by `group.id`. Kafka's main rule:

> 📌 **Remember:** Inside one consumer group, each partition is read by exactly one consumer. Different groups each read all the data, independently.

So a group with 2 consumers on a 3-partition topic splits the partitions between them. A group with 4 consumers leaves one consumer idle, because there are only 3 partitions. A second group, such as a fraud checker, reads every record again for its own purpose. The diagram below shows this.

```mermaid
flowchart LR
    P0["Partition 0"] --> A1["sales-stream-app<br/>consumer 1"]
    P1["Partition 1"] --> A1
    P2["Partition 2"] --> A2["sales-stream-app<br/>consumer 2"]
    P0 --> B1["fraud-checker<br/>consumer 1"]
    P1 --> B1
    P2 --> B1
```

This is how Kafka behaves like a queue inside a group (work is shared) and like publish-subscribe across groups (every group gets everything).

When a consumer joins, leaves or crashes, the group **rebalances**: Kafka hands the partitions out again. Processing pauses briefly during a rebalance.

## 9. Offsets, commits and consumer lag

Each consumer group saves its position per partition as a **committed offset**. Kafka stores these in an internal topic named `__consumer_offsets`. After a restart, the consumer continues from its committed offsets.

- **Auto commit** (`enable.auto.commit=true`, the default) saves positions every 5 seconds in the background. It is simple, but a crash can skip or repeat some records.
- **Manual commit** saves the position yourself, *after* processing each record or batch. This gives at-least-once delivery, so pair it with an idempotent consumer.
- **`auto.offset.reset`** decides where a brand-new group starts: `latest` (the default, only new records) or `earliest` (from the oldest record kept).

**Consumer lag** is how far behind a consumer is: the partition's newest offset minus the group's committed offset. Lag that keeps growing means the consumers cannot keep up.

> ⚠️ **Common mistake:** Leaving auto commit on while processing is slow or can fail. The background commit may save a position before the record is fully processed, so a crash loses that record. For data that must not be lost, turn auto commit off and commit after processing.

## 10. From ZooKeeper to KRaft

Older Kafka clusters needed a separate system, Apache ZooKeeper, to store cluster information and choose a controller broker. **KRaft** (Kafka Raft) moved this job inside Kafka itself, so there is one system to run instead of two. Kafka 4.0 (2025) removed ZooKeeper completely; KRaft is now the only mode.

## 11. Kafka Connect and Schema Registry

**Kafka Connect** is a framework with ready-made **connectors** that move data between Kafka and other systems, such as MySQL, GCS or BigQuery, using configuration instead of code.

**Schema Registry** is a separate service (Confluent's is the most common) that stores the schema of each topic's messages, in Avro, Protobuf or JSON Schema. It checks that a new schema version stays compatible, so a producer change cannot break the consumers.

## 12. Kafka from the command line

Kafka ships with shell scripts in its `bin` folder. Let's create the topic, look at it, and send and read a record.

```bash
# Create a topic with 3 partitions (replication factor 1 on a single local broker)
kafka-topics.sh --bootstrap-server localhost:9092 --create \
    --topic store-sales-events --partitions 3 --replication-factor 1

# Show its partitions, leaders and in-sync replicas
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic store-sales-events
```

**Example output (yours may look slightly different):**

```text
Created topic store-sales-events.
Topic: store-sales-events  TopicId: 7cTzXhGQQX2hN3dVb0qL8A  PartitionCount: 3  ReplicationFactor: 1
    Topic: store-sales-events  Partition: 0  Leader: 1  Replicas: 1  Isr: 1
    Topic: store-sales-events  Partition: 1  Leader: 1  Replicas: 1  Isr: 1
    Topic: store-sales-events  Partition: 2  Leader: 1  Replicas: 1  Isr: 1
```

```bash
# Type records as key:value, one per line (Ctrl+C to stop)
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic store-sales-events \
    --property parse.key=true --property key.separator=:

# Read everything from the start, showing the key and partition of each record
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic store-sales-events \
    --from-beginning --property print.key=true --property print.partition=true

# Show each partition's committed offset, newest offset and lag for a group
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group sales-stream-app
```

**Example output of the last command (yours may look slightly different):**

```text
GROUP             TOPIC               PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
sales-stream-app  store-sales-events  0          3               3               0
sales-stream-app  store-sales-events  1          3               5               2
sales-stream-app  store-sales-events  2          2               2               0
```

Partition 1 has a lag of 2: two records are waiting to be processed. (The real output also shows consumer ID, host and client ID columns.)

## 13. Kafka from Python

The `confluent-kafka` library is a common Python client for Kafka (`pip install confluent-kafka`). Here is a producer that sends three sale events, keyed by store:

```python
import json
from confluent_kafka import Producer

producer = Producer({
    "bootstrap.servers": "localhost:9092",
    "acks": "all",                # wait for all in-sync replicas
    "enable.idempotence": True,   # no duplicates from retries
    "linger.ms": 20,              # wait up to 20 ms to fill a batch
    "compression.type": "snappy",
})

def on_delivery(err, msg):
    # Called once per record, when the broker confirms it (or fails)
    if err is not None:
        print(f"delivery failed: {err}")
    else:
        print(f"key={msg.key().decode()} partition={msg.partition()} offset={msg.offset()}")

sales = [
    {"sale_id": 1001, "event_time": "2025-03-01T09:01:10", "store_id": 101, "sku_id": "SKU001", "qty": 2, "amount": 120.00},
    {"sale_id": 1002, "event_time": "2025-03-01T09:02:30", "store_id": 102, "sku_id": "SKU001", "qty": 1, "amount": 60.00},
    {"sale_id": 1003, "event_time": "2025-03-01T09:03:45", "store_id": 101, "sku_id": "SKU002", "qty": 3, "amount": 120.00},
]
for sale in sales:
    producer.produce("store-sales-events", key=str(sale["store_id"]),
                     value=json.dumps(sale), on_delivery=on_delivery)
producer.flush()   # wait until every record is confirmed
```

**Example output (yours may look slightly different):**

```text
key=101 partition=1 offset=0
key=101 partition=1 offset=1
key=102 partition=0 offset=0
```

Both store 101 records went to the same partition, in order. One detail for interviews: the Python client hashes keys differently from the Java client by default. If Java and Python producers write to the same topic, set `"partitioner": "murmur2_random"` in the Python config, so the same key lands in the same partition from both.

And here is a consumer that commits only after processing each record:

```python
import json
from confluent_kafka import Consumer

consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "sales-stream-app",
    "auto.offset.reset": "earliest",   # a new group starts from the oldest record
    "enable.auto.commit": False,       # we commit ourselves, after processing
})
consumer.subscribe(["store-sales-events"])

try:
    while True:
        msg = consumer.poll(1.0)       # wait up to 1 second for a record
        if msg is None:
            continue
        if msg.error():
            print(f"error: {msg.error()}")
            continue
        sale = json.loads(msg.value())
        print(f"partition={msg.partition()} offset={msg.offset()} "
              f"store={sale['store_id']} amount={sale['amount']:.2f}")
        consumer.commit(message=msg, asynchronous=False)   # at-least-once
finally:
    consumer.close()   # leave the group cleanly, which triggers a quick rebalance
```

**Example output (yours may look slightly different):**

```text
partition=0 offset=0 store=102 amount=60.00
partition=1 offset=0 store=101 amount=120.00
partition=1 offset=1 store=101 amount=120.00
```

## 14. Choosing a partition count (brief)

The number of partitions is the maximum number of consumers that can work in parallel inside one group. So size it for your peak load, with room to grow. Too many partitions add overhead: more files, more memory and slower recovery after a failure. You can add partitions later, but then some keys map to a new partition, which breaks per-key order around that moment. You cannot reduce the number of partitions. So choose with care at the start.

A quick way to reason about it: if one consumer can handle about 1,000 records per second and the busiest hour brings about 5,000 per second, you need at least 5 partitions. With room to grow, you might choose 6 or 8.

## 15. Where this shows up on your CV

> 🧾 **On your CV:** "Apache Kafka" in your skills, and the summary "batch and real-time ETL pipelines using PySpark, Kafka, and SQL".

Interviewers test Kafka with a fixed set of questions: partitions and ordering, consumer groups, offsets and commits, replication and `acks`, and delivery guarantees. This lesson covers all of them. When you describe your real-time work, use these exact terms: the topic, the key you chose and why, how the consumers were grouped, and when offsets were committed. This material uses example names such as `store-sales-events`; if your real project used different names or settings, use your real ones.

> 🎯 **Interview tip:** For "How do you guarantee order in Kafka?", say: "Kafka orders records only within a partition, so I use a key such as `store_id`. All events of one store go to the same partition and stay in order, while different stores are processed in parallel."

## Quick recap

- Kafka is a durable, distributed, append-only log; reading a record does not delete it.
- A topic is split into partitions; each record gets an offset; order holds only within a partition.
- The record key decides the partition, so the same key always keeps its order.
- Retention keeps records for a set time (7 days by default); compaction keeps the latest record per key.
- Replication with leaders, followers, ISR and `min.insync.replicas` protects data when a broker fails.
- `acks=all` and the idempotent producer are the safe defaults since Kafka 3.0.
- In a consumer group, each partition goes to exactly one consumer; other groups read everything again.
- Commit offsets after processing for at-least-once delivery, and watch consumer lag.

## Check yourself

**1. A topic has 4 partitions. A consumer group has 6 consumers. What happens?**

<details>
<summary>Show answer</summary>

Only 4 consumers get a partition each. The other 2 stay idle, because inside one group a partition is read by only one consumer. They take over if an active consumer fails.

</details>

**2. You need all events of each store in order. What do you do?**

<details>
<summary>Show answer</summary>

Use `store_id` as the record key. The same key always goes to the same partition, and Kafka keeps order within a partition.

</details>

**3. What do `acks=all` and `min.insync.replicas=2` give you together?**

<details>
<summary>Show answer</summary>

A write succeeds only when at least 2 in-sync copies hold it. So a confirmed record survives the loss of one broker.

</details>

**4. A consumer processes a record, then crashes before committing its offset. What happens after the restart?**

<details>
<summary>Show answer</summary>

It reads the record again, because the committed offset still points before it. This is at-least-once delivery, so the processing must be idempotent.

</details>

**5. Why does Kafka 4.0 not need ZooKeeper?**

<details>
<summary>Show answer</summary>

Kafka 4.0 runs only in KRaft mode, where Kafka stores its own cluster information and elects its controller itself. ZooKeeper support was removed.

</details>

**6. What does growing consumer lag tell you, and what can you do?**

<details>
<summary>Show answer</summary>

The consumers cannot keep up with incoming records. Add consumers (up to the number of partitions), make processing faster, or process in bigger batches.

</details>

---
⬅️ Previous: [Streaming and messaging basics](01_Streaming_And_Messaging_Basics.md) · 🏠 [Group home](README.md) · ➡️ Next: [Spark Structured Streaming with Kafka](03_Spark_Structured_Streaming_With_Kafka.md)
