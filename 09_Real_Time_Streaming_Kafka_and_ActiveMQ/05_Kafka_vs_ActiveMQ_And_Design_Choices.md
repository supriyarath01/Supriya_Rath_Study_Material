# Kafka vs ActiveMQ, and Design Choices

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Lesson 5 of 5** · **Study time:** about 20 minutes
>
> **You will learn:**
> - how Kafka and ActiveMQ differ, and when to choose each one
> - where RabbitMQ and Google Cloud Pub/Sub fit
> - how to answer five common streaming design questions

## 1. The big picture, in plain words

Kafka and ActiveMQ are both message brokers, but they are built on different ideas. Kafka is a **log**: it keeps every record for a set time, and each consumer reads at its own pace and can read again. ActiveMQ is a **classic broker**: it delivers each message, waits for the acknowledgment, and then deletes it.

> 💡 **Analogy:** A Kafka topic is a notebook where new lines are only added at the end, and each reader keeps a bookmark. An ActiveMQ queue is the token system at a bank counter: each token is served by exactly one clerk, and then it is gone.

Your CV has both, and they do different jobs in your work. Kafka carries high-volume event streams for real-time processing. ActiveMQ carries a few important business messages between your pipelines and other enterprise systems.

## 2. Kafka and ActiveMQ side by side

| | Apache Kafka | ActiveMQ |
|---|---|---|
| **Model** | Distributed, append-only log; topics split into partitions | Classic broker with queues and topics (JMS) |
| **Storage and replay** | Keeps records for the retention time, read or not; consumers can replay | Deletes a message once it is acknowledged; no replay |
| **Throughput** | Very high; built for large, continuous event streams | Moderate; built for reliable business messages |
| **Ordering** | Per partition, so per key | Per queue; message groups keep order per key |
| **How consumers get data** | Consumers pull records; groups share partitions; many groups read the same data | The broker pushes messages; competing consumers share a queue |
| **Tracking progress** | Each consumer group commits offsets | The broker tracks the ack of each message |
| **Failed messages** | No built-in DLQ; teams write failures to a dead letter topic | Redelivery policy and DLQ built in |
| **Typical use** | Event streaming, real-time analytics, feeding data lakes | Commands and notifications between business systems |
| **On your CV** | Real-time ETL with PySpark | The ETL ↔ ActiveMQ message bridge |

## 3. When to choose which

- Choose **Kafka** when many events arrive continuously, several teams need the same stream, or you may need to replay history.
- Choose **ActiveMQ** (or a similar broker) when systems exchange business commands and notifications that must each be handled once, with acknowledgments, redelivery and a DLQ out of the box.
- Many companies run both, just as in your work.

Two other names you may hear:

- **RabbitMQ** is a popular open-source broker in the same family as ActiveMQ, with flexible routing of messages to queues.
- **Google Cloud Pub/Sub** is Google's fully managed publish-subscribe service: no servers to run, at-least-once delivery by default, with ordering keys and dead-letter topics. On Google Cloud, it is the usual managed choice.

> 🎯 **Interview tip:** Never say one is simply "better". Say which problem each solves: "Kafka for high-volume streams I may need to replay; ActiveMQ for reliable business messages between systems." Then give your own example of each.

## 4. Five design scenarios

Interviewers like short design questions. Use this pattern for each: the situation, your design, and why.

### Scenario 1. Exactly-once, end to end

**Situation:** Every sale must be counted exactly once in a 5-minute sales table.

**Design:** The producer uses `acks=all` and idempotence, so retries never duplicate. Spark Structured Streaming reads the topic with a checkpoint. It drops repeated `sale_id` values within the watermark and writes with a Delta MERGE on window and store.

**Why:** Kafka can replay, the checkpoint knows exactly which offsets each micro-batch covered, and the MERGE makes a replayed batch harmless. Together they give exactly-once results.

### Scenario 2. Keeping order per store

**Situation:** Stock updates for each store must be applied in the order they happened.

**Design:** In Kafka, use `store_id` as the record key, so each store's events go to one partition, which only one consumer of the group reads. In ActiveMQ, set the message group header `JMSXGroupID` to the store ID, so one consumer handles each store in order.

**Why:** Both systems keep order only within one partition or one group. Per-store order is enough, and different stores still run in parallel.

### Scenario 3. Scaling consumers

**Situation:** On festival days, consumer lag keeps growing.

**Design:** Add consumers to the group, up to the number of partitions. If consumers already equal partitions, make the processing faster or add partitions, but plan for the key-to-partition change. In ActiveMQ, add more competing consumers to the queue.

**Why:** In Kafka, the partition count is the limit of parallel consumers in one group. Extra consumers beyond it stay idle.

### Scenario 4. A poison message

**Situation:** One message has broken JSON and fails every time.

**Design:** In ActiveMQ, the bridge sends a NACK. After the redeliveries, the broker moves the message to `ActiveMQ.DLQ`. An alert tells the team, who inspects it in the web console, fixes the cause and resends it. In Kafka, the consumer catches the error, writes the record to a dead letter topic, commits the offset and moves on.

**Why:** One bad message must never block all the good ones, and it must never disappear silently.

### Scenario 5. Replaying a day of events

**Situation:** A bug in the window logic is fixed, and the results for 2025-03-01 must be rebuilt.

**Design:** In Kafka, the events are still kept (within the 7-day default retention). Start a fresh query with a new checkpoint that begins at that day, for example with the source option `startingTimestamp`, and overwrite that day's results. A normal consumer group can be moved back with `kafka-consumer-groups.sh --reset-offsets --to-datetime`. In ActiveMQ, acknowledged messages are gone, so the source system would have to resend them.

**Why:** Replay is Kafka's special strength, because reading a record never deletes it.

> 📌 **Remember:** Kafka = keep and replay. ActiveMQ = deliver, acknowledge, delete. Most design answers follow from this one difference.

## 5. Where this shows up on your CV

> 🧾 **On your CV:** "batch and real-time ETL pipelines using PySpark, Kafka, and SQL" and "message bridge solution … between ETL pipelines and ActiveMQ messaging systems".

An interviewer may ask why you used two messaging systems. The honest answer is that they serve different needs. Real-time event streams fit Kafka: high volume, many readers, replay. The integration with the client's enterprise systems uses ActiveMQ, because those systems already exchange messages through it. The bridge carries only tens of messages a day, but each one matters: it tells the replenishment system that the data is ready.

## Quick recap

- Kafka keeps records for a retention period and lets consumers replay; ActiveMQ deletes messages after acknowledgment.
- Kafka orders per partition (per key); ActiveMQ orders per queue, with message groups for per-key order.
- Kafka consumers pull and commit offsets; ActiveMQ pushes messages and tracks acks.
- ActiveMQ has redelivery and a DLQ built in; with Kafka, teams build a dead letter topic.
- Choose Kafka for high-volume streams and replay; choose ActiveMQ for reliable business messages.
- RabbitMQ is a similar broker to ActiveMQ; Google Cloud Pub/Sub is Google's managed publish-subscribe service.

## Check yourself

**1. A team needs to rebuild last Tuesday's results from the original events. Kafka or ActiveMQ? Why?**

<details>
<summary>Show answer</summary>

Kafka, as long as the events are still within the retention period. Kafka keeps records after they are read, so a new query can read that day again. ActiveMQ deletes messages once they are acknowledged.

</details>

**2. How do you keep events in order per store in Kafka, and in ActiveMQ?**

<details>
<summary>Show answer</summary>

In Kafka, use `store_id` as the key, so each store's events go to one partition. In ActiveMQ, set `JMSXGroupID` to the store ID, so one consumer handles each store in order.

</details>

**3. A Kafka topic has 6 partitions and the group has 6 consumers, but lag still grows. What are your options?**

<details>
<summary>Show answer</summary>

Adding consumers will not help, because they would be idle. Make processing faster (cheaper logic, more resources per consumer) or increase the partition count, keeping in mind that keys will map to new partitions.

</details>

**4. Why does your bridge use ActiveMQ and not Kafka?**

<details>
<summary>Show answer</summary>

Because the client's enterprise systems, such as the replenishment system, already exchange messages through ActiveMQ. The bridge sends a few important business messages that need acknowledgments, redelivery and a DLQ, which ActiveMQ provides.

</details>

---
⬅️ Previous: [ActiveMQ and the message bridge pattern](04_ActiveMQ_And_The_Message_Bridge_Pattern.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](06_Cheat_Sheet.md)
