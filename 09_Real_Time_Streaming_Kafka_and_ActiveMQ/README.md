# 09 · Real-Time Streaming: Kafka and ActiveMQ

> **Study time for this group:** about 3 hours 45 minutes · **Day:** 5–6 of the 7-day plan · **Files:** 7

## Why this matters for your interview

Your CV summary says you build "batch and real-time ETL pipelines using PySpark, Kafka, and SQL", and one of your job bullets is a message bridge with ActiveMQ. So interviewers will test both kinds of messaging: Kafka with Spark Structured Streaming for real-time data, and ActiveMQ for reliable messages between systems. This group teaches the shared basics, each technology in depth, the bridge design you built, and how to choose between them.

## What your CV says

> - "Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL on Google Cloud"
> - "Big Data & Data Engineering: Apache Spark (PySpark), Apache Kafka, … Real-time Data Streaming"
> - "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

## Concept map

The diagram shows how the topics of this group connect: shared messaging ideas lead to two technologies, each with its own use in your work.

```mermaid
flowchart LR
    A["Messaging basics<br/>events, brokers, guarantees"] --> B["Apache Kafka<br/>topics, partitions, offsets"]
    A --> C["ActiveMQ<br/>queues, acks, DLQ"]
    B --> D["Spark Structured Streaming<br/>windows, watermarks"]
    D --> E["Real-time ETL"]
    C --> F["Message bridge<br/>ETL and ActiveMQ"]
    E --> G["Kafka vs ActiveMQ<br/>design choices"]
    F --> G
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Streaming and messaging basics](01_Streaming_And_Messaging_Basics.md) | Latency, brokers, queues vs topics, delivery guarantees, idempotent consumers | 30 min |
| 2 | [Apache Kafka fundamentals](02_Apache_Kafka_Fundamentals.md) | Partitions, keys, replication, producers, consumer groups, offsets, CLI and Python | 50 min |
| 3 | [Spark Structured Streaming with Kafka](03_Spark_Structured_Streaming_With_Kafka.md) | Reading Kafka, windows, watermarks, output modes, sinks, checkpoints, monitoring | 45 min |
| 4 | [ActiveMQ and the message bridge pattern](04_ActiveMQ_And_The_Message_Bridge_Pattern.md) | JMS, acks, redelivery, DLQ, `stomp.py`, the bridge design and code | 40 min |
| 5 | [Kafka vs ActiveMQ, and design choices](05_Kafka_vs_ActiveMQ_And_Design_Choices.md) | Comparison and five design scenarios | 20 min |
| 6 | [Cheat sheet](06_Cheat_Sheet.md) | Terms, commands and settings on one page | 10 min |
| 7 | [Interview questions and answers](07_Interview_QA.md) | 40 questions with model answers | 30 min |

## How to study this group

- Read lessons 1 to 5 in order on Days 5 and 6; lesson 1 gives the words that every later lesson uses.
- Run the Python idempotency example (lesson 1) and the batch window check (lesson 3) yourself.
- Draw the bridge design from memory: two queues, the JSON status message, and the reliability features.
- After lesson 4, study [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md), as the 7-day plan suggests.
- Say the five "Questions about your CV" out loud until they sound natural.

---
⬅️ Previous group: [Databricks and Delta Lake](../08_Databricks_and_Delta_Lake/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [AI and Data Science](../10_AI_and_Data_Science/README.md)
