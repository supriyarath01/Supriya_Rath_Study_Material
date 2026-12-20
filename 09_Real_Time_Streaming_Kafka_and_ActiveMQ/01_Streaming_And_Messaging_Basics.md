# Streaming and Messaging Basics

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Lesson 1 of 5** · **Study time:** about 30 minutes
>
> **You will learn:**
> - the difference between batch, near-real-time and real-time processing
> - what events, producers, consumers and brokers are, and why companies use a message broker
> - the difference between a queue and publish-subscribe, and why ordering matters
> - the three delivery guarantees, and how an idempotent consumer handles duplicates

## 1. The big picture, in plain words

**Batch processing** collects data over a period and processes it all together at a fixed time, like your nightly Fairway Stores job. **Streaming** processes each piece of data seconds after it is created. You met both in [What is data engineering?](../05_Data_Engineering_Concepts/01_What_Is_Data_Engineering.md).

> 💡 **Analogy:** Batch is the postman who delivers all the day's letters once, in the morning. Streaming is a WhatsApp message that arrives the moment it is sent.

The key word is **latency**: the delay between the moment something happens and the moment its data is ready to use.

| Style | Typical latency | Retail example |
|---|---|---|
| **Batch** | Hours | Nightly sales and stock files for replenishment planning |
| **Near-real-time** | Seconds to a few minutes | A live sales dashboard that refreshes every minute; low-stock alerts |
| **Real-time** | Milliseconds to about a second | Checking a card payment for fraud at the till |

In everyday speech, people call both of the last two "real-time". An hourly job is still batch.

## 2. Events and event streams

An **event** is a record of something that happened, together with the time it happened. A sale scanned at the till is an event. So is a stock count change, a file landing in a bucket, or a pipeline run finishing.

An **event stream** is a never-ending sequence of events, in the order they happen. Here is one sale event as JSON, the format most streams use:

```json
{"sale_id": 1001, "event_time": "2025-03-01T09:01:10", "store_id": 101, "sku_id": "SKU001", "qty": 2, "amount": 120.00}
```

A batch pipeline sees yesterday's sales as one big file. A streaming pipeline sees each sale as a separate event, a moment after it happens.

## 3. Producers, consumers and brokers

Three roles appear in every messaging system:

- A **producer** is a program that sends events, for example the store's POS system.
- A **consumer** is a program that reads and processes events, for example a dashboard job or a stock alert service.
- A **broker** is a server in the middle. It receives events from producers, stores them safely, and hands them to consumers. Apache Kafka and ActiveMQ are both **message brokers**.

Each unit of data sent through a broker is a **message**. An event is usually sent as one message. The diagram below shows the three roles.

```mermaid
flowchart LR
    P1["POS system<br/>store 101"] -->|"send"| B["Message broker"]
    P2["POS system<br/>store 102"] -->|"send"| B
    B -->|"deliver"| C1["Sales dashboard"]
    B -->|"deliver"| C2["Stock alert service"]
```

> 💡 **Analogy:** A broker works like a post office. Senders drop letters there and leave. The post office keeps the letters safe until each receiver collects them. Senders and receivers never need to meet.

## 4. Why use a message broker?

Without a broker, each POS would call every consumer directly. If the dashboard were down, those sales would be lost. Adding a new consumer would mean changing every POS. A broker solves this:

- **Decoupling:** producers and consumers do not know about each other. You can add a new consumer without touching the producers.
- **Buffering spikes:** during a festival sale, events arrive faster than consumers can process them. The broker holds them until consumers catch up.
- **Asynchronous work:** the producer sends and moves on. It does not wait for the consumer to finish.
- **Reliability:** the broker stores messages on disk until consumers confirm they are done.
- **Fan-out:** one event can reach many consumers.

> 🎯 **Interview tip:** If asked "Why not just call the other system's API?", answer with decoupling and reliability: "With a broker, if the receiver is down, messages wait safely instead of being lost, and new receivers can join without changing the sender."

## 5. Queue and publish-subscribe

Brokers deliver messages in two basic ways.

A **queue** (also called **point-to-point**) gives each message to exactly one consumer. Several consumers can share the work, but no message is processed twice by different consumers.

> 💡 **Analogy:** A queue is like the token system at a bank counter: each token is served by exactly one clerk.

**Publish-subscribe** (or **pub-sub**) gives a copy of each message to every subscriber. The channel is usually called a **topic**.

> 💡 **Analogy:** A topic is like a radio broadcast: everyone tuned in hears the same message.

The diagram below shows both patterns side by side.

```mermaid
flowchart LR
    subgraph Q["Queue: one consumer per message"]
        QP["Producer"] --> QB["Queue"]
        QB -->|"message 1"| QC1["Worker A"]
        QB -->|"message 2"| QC2["Worker B"]
    end
    subgraph T["Topic: every subscriber gets a copy"]
        TP["Producer"] --> TB["Topic"]
        TB -->|"copy"| TC1["Dashboard"]
        TB -->|"copy"| TC2["Alert service"]
    end
```

| | Queue | Publish-subscribe (topic) |
|---|---|---|
| Who gets a message | Exactly one consumer | Every subscriber |
| Typical use | Sharing work among workers | Telling many systems about one event |
| Retail example | "Start the pipeline run for 2025-03-01" requests, handled once | One sale event goes to the dashboard, the stock service and the fraud service |

## 6. Ordering

For some data, order matters. Suppose the stock system sends two events for store 101 and SKU001: "stock is now 10", then "stock is now 8". If a consumer applies them in the wrong order, the store shows 10 units instead of 8.

Keeping one global order for all events is slow, because then only one consumer can work at a time. So most systems keep order **per key**: all events with the same key (for example, the same store) travel the same path and stay in order. Events of different stores can then be processed in parallel. Kafka works exactly this way, as you will see in the next lesson.

## 7. Delivery guarantees

A **delivery guarantee** says how many times a message can reach a consumer when things fail, for example when a consumer crashes halfway.

| Guarantee | Meaning | How it happens | Retail example |
|---|---|---|---|
| **At-most-once** | 0 or 1 times: may be lost, never duplicated | The consumer marks a message done *before* processing it; a crash loses it | A live "visitors in store" counter, where losing one update is fine |
| **At-least-once** | 1 or more times: never lost, may be duplicated | The consumer marks a message done *after* processing it; a crash before that means it is delivered again | Sales events for daily totals: none may be lost, so duplicates must be handled |
| **Exactly-once** | Processed once in effect: no loss, no duplicates | Needs support across the whole chain, or at-least-once plus an idempotent consumer | Deducting stock or recording a payment |

> 📌 **Remember:** Most real systems use at-least-once delivery plus idempotent consumers. Together they give exactly-once *results*.

## 8. Idempotent consumers

An operation is **idempotent** when doing it twice gives the same result as doing it once. An **idempotent consumer** can receive the same message twice without counting it twice. Three common techniques:

- Give every event a unique ID, and remember which IDs you have already processed.
- **Upsert** by key (update if it exists, insert if not), for example a Delta MERGE on `sale_id`.
- Write absolute values ("stock is 8") instead of changes ("remove 2"), so repeating a message changes nothing.

Let's see the first technique in plain Python. Event `e2` arrives twice, as it can with at-least-once delivery.

```python
events = [
    {"event_id": "e1", "store_id": 101, "amount": 120.00},
    {"event_id": "e2", "store_id": 102, "amount": 60.00},
    {"event_id": "e3", "store_id": 101, "amount": 120.00},
    {"event_id": "e2", "store_id": 102, "amount": 60.00},  # e2 delivered again after a crash
]

# Naive consumer: adds every message it receives
naive_total = sum(e["amount"] for e in events)

# Idempotent consumer: remembers processed event IDs and skips repeats
processed_ids = set()
safe_total = 0.0
for e in events:
    if e["event_id"] in processed_ids:
        print(f"skip duplicate {e['event_id']}")
        continue
    processed_ids.add(e["event_id"])
    safe_total += e["amount"]

print(f"naive total: {naive_total:.2f}")
print(f"idempotent total: {safe_total:.2f}")
```

**Output:**

```text
skip duplicate e2
naive total: 360.00
idempotent total: 300.00
```

The naive consumer counts 60.00 twice. The idempotent consumer skips the repeat. Notice that `e1` and `e3` look identical but have different IDs: they are two real sales, and both must count.

> ⚠️ **Common mistake:** Removing duplicates by comparing content. Two customers can buy the same item for the same amount. Always deduplicate by a unique ID, such as `event_id` or `sale_id`.

## 9. Backpressure

**Backpressure** is what happens when consumers cannot keep up with producers. Something must give: the system slows the producers down, or it stores the extra messages until consumers catch up. With a broker, messages pile up and the consumer's **lag** (how far behind the newest message it is) grows.

Common fixes are to add more consumers, process messages in bigger batches, make each step faster, or cap how much each processing round reads (Spark's Kafka source has the option `maxOffsetsPerTrigger` for this).

> 💡 **Analogy:** When the kitchen is overloaded, the head chef tells the waiters to stop taking new orders for a few minutes. That signal is backpressure.

## 10. Retention

**Retention** is how long a broker keeps messages. A traditional queue broker such as ActiveMQ deletes a message once a consumer confirms it. Kafka keeps every message for a set time (7 days by default), whether or not anyone has read it. So Kafka consumers can **replay** old events, for example to reprocess a day after fixing a bug.

## 11. Real-time use cases in retail

| Use case | Events | Why speed matters |
|---|---|---|
| Live sales dashboard | Sale events, totaled per store every few minutes | Managers react during the day, not tomorrow |
| Low-stock alerts | Sale and stock events | Refill the shelf before it is empty |
| Fraud checks at the till | Payment events | Block a stolen card within a second |
| Price and promotion updates | Price change events | Every till shows the new price at once |
| Event-driven pipelines | "Files ready" and "job finished" messages | The next step starts the moment the data is ready |

The last row is exactly what your ActiveMQ message bridge does.

## 12. Where this shows up on your CV

> 🧾 **On your CV:** "Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL", the skills "Apache Kafka" and "Real-time Data Streaming", and the bullet "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

This lesson gives you the vocabulary for both kinds of messaging work on your CV. Kafka carries high-volume event streams, which Spark processes in real time (lessons 2 and 3). ActiveMQ connects your ETL pipelines with other enterprise systems through small, important messages such as "files ready" and "job finished" (lesson 4).

## Quick recap

- Latency is the delay between an event and usable data: hours for batch, seconds for streaming.
- An event records something that happened; an event stream is a never-ending sequence of events.
- Producers send messages, consumers process them, and a broker stores and delivers them in between.
- A broker gives decoupling, buffering, asynchronous work, reliability and fan-out.
- A queue gives each message to one consumer; a topic gives every subscriber a copy.
- Order is usually kept per key, such as per store, so that work can still run in parallel.
- At-least-once delivery plus an idempotent consumer gives exactly-once results.
- Kafka keeps messages for a retention period, so consumers can replay them.

## Check yourself

**1. A planner needs yesterday's sales at 6 AM, and a store manager wants sales per store updated every minute. Which needs streaming?**

<details>
<summary>Show answer</summary>

The store manager's dashboard. It needs near-real-time data, within a minute. The planner's daily report is a batch need.

</details>

**2. What is the difference between a queue and a topic?**

<details>
<summary>Show answer</summary>

A queue gives each message to exactly one consumer, so consumers share the work. A topic gives a copy of each message to every subscriber.

</details>

**3. A consumer marks a message as done, then crashes before processing it. Which delivery guarantee is this, and what is lost?**

<details>
<summary>Show answer</summary>

At-most-once. The message counts as done, so it is never delivered again, and its data is lost.

</details>

**4. Why must an at-least-once consumer be idempotent?**

<details>
<summary>Show answer</summary>

At-least-once delivery can send the same message more than once, for example after a crash. An idempotent consumer makes sure the repeat does not change the result, such as counting a sale twice.

</details>

**5. Why do most systems keep order per key instead of one global order?**

<details>
<summary>Show answer</summary>

One global order forces one consumer to process everything in sequence, which is slow. Ordering per key (for example per store) keeps each store's events in order while different stores are processed in parallel.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Apache Kafka fundamentals](02_Apache_Kafka_Fundamentals.md)
