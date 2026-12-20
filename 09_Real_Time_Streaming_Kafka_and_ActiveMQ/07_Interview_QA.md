# Real-Time Streaming: Kafka and ActiveMQ: Interview Questions and Answers

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Study time:** about 30 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is the difference between batch and streaming processing?

**Answer:** Batch processing collects data over a period and processes it together at a fixed time, such as a nightly job. Streaming processes each event seconds after it happens. The key difference is latency: hours for batch, seconds for streaming. Batch is simpler and cheaper; streaming is for needs like live dashboards or instant alerts.

### Q2. What is a message broker, and why use one?

**Answer:** A message broker is a server that receives messages from producers, stores them safely, and delivers them to consumers. It decouples the systems, so neither needs to know about the other. It also buffers spikes, lets producers work without waiting, and keeps messages safe if a consumer is down. Kafka and ActiveMQ are both brokers.

### Q3. What is the difference between a queue and a topic?

**Answer:** A queue gives each message to exactly one consumer, so several consumers share the work. A topic gives a copy of each message to every subscriber. I use a queue for commands that must run once, like "start the pipeline", and a topic for news that many systems need, like a sale event.

### Q4. Explain at-most-once, at-least-once and exactly-once delivery.

**Answer:** At-most-once means a message is never duplicated but can be lost, because it is marked done before processing. At-least-once means it is never lost but can be duplicated, because it is marked done after processing. Exactly-once means each message affects the result once. In practice, most systems get it with at-least-once delivery plus idempotent processing.

### Q5. What is an idempotent consumer?

**Answer:** It is a consumer that can receive the same message twice without changing the result twice. The usual way is to give every message a unique ID and skip IDs already processed. Other ways are to upsert by key, or to write absolute values like "stock is 8" instead of "remove 2".

### Q6. What is Apache Kafka?

**Answer:** Kafka is an open-source, distributed event streaming platform. It stores events in topics as an append-only log on disk, spread across several brokers, and copies them for safety. Reading does not delete records, so many consumers can read the same data at their own pace, and can replay it within the retention time.

### Q7. What are topics, partitions and offsets?

**Answer:** A topic is a named stream of records, like `store-sales-events`. Each topic is split into partitions, which are ordered logs that let Kafka spread load and work in parallel. An offset is the position of a record inside a partition. Kafka guarantees order only within one partition.

**If they dig deeper:** On disk, each partition is a series of segment files. New records go into the active segment, and retention deletes whole old segments, which is why deleting old data in Kafka is cheap.

### Q8. What is a consumer group?

**Answer:** A consumer group is a set of consumers that share the work of reading a topic, identified by a `group.id`. Each partition is read by exactly one consumer in the group. Different groups each read all the data independently, so a dashboard group and a fraud group can read the same topic.

**If they dig deeper:** The number of partitions caps the useful size of a group. With 3 partitions, a fourth consumer in the same group stays idle until another one leaves or fails.

### Q9. What is ActiveMQ?

**Answer:** ActiveMQ is an open-source message broker from Apache, written in Java. It supports queues and topics, the JMS standard, and protocols like OpenWire, STOMP, AMQP and MQTT. Companies use it for reliable business messages between systems. It has two versions, Classic and Artemis.

### Q10. What is JMS?

**Answer:** JMS, the Java Message Service, now called Jakarta Messaging, is a standard Java interface for messaging. It defines connections, sessions, producers, consumers, queues, topics and acknowledgment modes. A Java program written against JMS can use any broker that supports it, such as ActiveMQ.

### Q11. What is a dead letter queue?

**Answer:** A dead letter queue is where a broker puts messages that could not be processed after all retries, called poison messages. It keeps them out of the way, so they do not block other messages, but they are not lost. In ActiveMQ Classic, the default DLQ is `ActiveMQ.DLQ`, and you can inspect it in the web console.

**If they dig deeper:** One shared DLQ mixes failures from every queue. ActiveMQ can be configured with an individual dead letter strategy, which gives each queue its own DLQ, such as `DLQ.etl.job.trigger`.

### Q12. What is backpressure?

**Answer:** Backpressure is what happens when consumers cannot keep up with producers. The system must either slow the producers down or buffer the extra messages, and with a broker the consumer lag grows. Fixes include more consumers, faster processing, bigger batches, or limits such as `maxOffsetsPerTrigger` in Spark.

## Level 2: Working knowledge

### Q13. How does Kafka decide which partition a record goes to?

**Answer:** If the record has a key, the producer hashes the key and takes it modulo the number of partitions, so the same key always lands in the same partition. Without a key, records are spread across partitions. I use keys when order matters per entity, for example `store_id` for store sales.

### Q14. Explain replication in Kafka: leader, followers and ISR.

**Answer:** Each partition has several copies, set by the replication factor, often 3. One copy is the leader, which handles reads and writes; the followers copy it. The ISR, or in-sync replicas, are the copies that are fully caught up. If the leader fails, an in-sync follower takes over without losing acknowledged data.

### Q15. What do `acks=0`, `acks=1` and `acks=all` mean?

**Answer:** With `acks=0`, the producer does not wait for any confirmation, so data can be lost. With `acks=1`, it waits for the leader only, so data is lost if the leader dies before the followers copy it. With `acks=all`, it waits for all in-sync replicas, which is the safest and the default since Kafka 3.0.

**If they dig deeper:** Pair `acks=all` with `min.insync.replicas=2` and replication factor 3, so a write succeeds only if two copies have it, and the cluster survives one broker failure.

### Q16. What is an idempotent producer?

**Answer:** It is a producer whose retries can never create duplicates. If a confirmation is lost and the producer sends the same record again, the broker recognizes it by a producer ID and sequence number and drops the repeat. It also keeps the order. It is on by default since Kafka 3.0.

### Q17. What is the difference between auto commit and manual commit?

**Answer:** With auto commit, the consumer saves its offsets in the background every few seconds, which is simple but can commit records that were not processed yet. With manual commit, I commit after processing each record or batch. Manual commit gives at-least-once delivery, so I make the processing idempotent.

**If they dig deeper:** In Python with `confluent-kafka`, I set `"enable.auto.commit": False` and call `consumer.commit(message=msg, asynchronous=False)` after processing. A synchronous commit is slower, so for high volume I commit once per batch of records.

### Q18. What is consumer lag, and how do you monitor it?

**Answer:** Lag is the newest offset in a partition minus the group's committed offset: how many records are waiting. I check it with `kafka-consumer-groups.sh --describe` or a monitoring dashboard. Lag that keeps growing means the consumers cannot keep up, so I add consumers or speed up processing.

### Q19. What happens during a consumer group rebalance?

**Answer:** When a consumer joins, leaves or crashes, Kafka hands out the partitions again among the group's members. Processing pauses briefly. Records that were processed but not committed before the rebalance may be processed again by the new owner, which is another reason to keep processing idempotent.

### Q20. What is log compaction?

**Answer:** Log compaction is a cleanup policy that keeps at least the latest record for each key and removes older ones. It suits topics that hold current state, like the latest stock level per store and SKU. Normal retention, by contrast, deletes records by age or size.

### Q21. What is KRaft, and why did Kafka drop ZooKeeper?

**Answer:** KRaft is Kafka's built-in way to store cluster metadata and elect a controller, using the Raft consensus method. Before it, Kafka needed a separate ZooKeeper cluster for this, which meant two systems to run and tune. Kafka 4.0 removed ZooKeeper completely, so KRaft is the only mode now.

### Q22. How does Spark Structured Streaming work?

**Answer:** It treats a stream as an unbounded table: every new event is a new row. I write a normal DataFrame query, and Spark runs it in micro-batches, updating the result and writing the changes to a sink. The same DataFrame API works for batch and streaming, with `readStream` and `writeStream` instead of `read` and `write`.

**If they dig deeper:** With a Kafka source, Spark by default creates one task per Kafka partition in each micro-batch. So the topic's partition count also limits the reading parallelism; the `minPartitions` option can split partitions further.

### Q23. What is the difference between event time and processing time, and what is a watermark?

**Answer:** Event time is when the event happened, written in the event itself. Processing time is when Spark sees it. Business windows must use event time, or late events land in the wrong period. A watermark tells Spark how late an event may arrive: events older than the latest event time minus the delay are dropped, and old window state is freed.

### Q24. What are the output modes in Structured Streaming?

**Answer:** Append writes only new final rows, so with a windowed aggregation each window is written once, after the watermark passes its end. Update writes only the rows that changed in each micro-batch, which suits dashboards and MERGE. Complete rewrites the whole result each time, which is only practical for small aggregations.

### Q25. What is the checkpoint in Structured Streaming for?

**Answer:** The checkpoint folder stores the query's progress: the source offsets each micro-batch read, which batches completed, and the state of aggregations. After a restart, the query continues exactly where it stopped. Spark's Kafka source keeps its offsets in the checkpoint, not in a Kafka consumer group.

**If they dig deeper:** A checkpoint belongs to one query. If I change the query's stateful logic, such as the grouping keys or the aggregation, the old checkpoint may no longer fit, and I must start with a new checkpoint and a planned starting point.

### Q26. What are ActiveMQ's acknowledgment modes, and why do persistent messages matter?

**Answer:** JMS has AUTO, CLIENT, DUPS_OK and SESSION_TRANSACTED; STOMP has `auto`, `client` and `client-individual`. I use client-individual and ack after success, for at-least-once delivery. Persistent messages are written to disk, so they survive a broker restart, and in ActiveMQ a STOMP message is persistent only with the `persistent: true` header.

## Level 3: Advanced and scenario questions

### Q27. How do you get exactly-once results end to end in Structured Streaming?

**Answer:** Three parts work together. Kafka is a replayable source, the checkpoint records exactly which offsets each micro-batch covered, and the sink is idempotent, like the file sink or a Delta MERGE in `foreachBatch`. If a batch is replayed after a failure, the sink writes the same result again instead of duplicating it. The Kafka sink alone is only at-least-once.

### Q28. Your streaming job crashed at 3 AM. What happens when it restarts? Do you lose or duplicate data?

**Answer:** It reads its checkpoint and continues from the last completed micro-batch. The batch that was running during the crash is replayed from the same Kafka offsets, so nothing is lost. Whether anything is duplicated depends on the sink: with an idempotent sink, like a MERGE on window and store, the replay changes nothing. I also check that the restart happened within Kafka's retention time.

### Q29. One store's events arrive up to 8 minutes late because of a weak network. How do you count them correctly?

**Answer:** I aggregate by event time, not processing time, using windows on `event_time`. I set a watermark longer than the delay, for example 10 minutes, so late events still land in their correct window. In update mode, the late event updates the window total, and a MERGE sink writes the corrected value. I also watch `numRowsDroppedByWatermark` to see if events arrive even later.

### Q30. During a festival sale, consumer lag keeps growing. What do you do?

**Answer:** First I check where time goes: slow processing, a skewed partition, or simply more events. If there are fewer consumers than partitions, I add consumers. If they are already equal, I make the processing cheaper or add partitions, knowing that keys will map to new partitions. In Spark, I can also give the job more executors or tune `maxOffsetsPerTrigger`.

### Q31. One message has broken JSON and keeps failing. How should the system handle it?

**Answer:** It must not block the good messages, and it must not vanish. In ActiveMQ, the consumer sends a NACK; after the redeliveries, the broker moves it to `ActiveMQ.DLQ`, and an alert tells the team to inspect it. In Kafka, the consumer catches the error, writes the record to a dead letter topic with the error reason, commits the offset and continues.

### Q32. A bug in the window logic is fixed. How do you reprocess yesterday's events?

**Answer:** If the events are still within Kafka's retention, I start a fresh query with a new checkpoint that begins at yesterday, using `startingTimestamp` or specific offsets, and I overwrite yesterday's results. For a normal consumer group, I can move its offsets back with `kafka-consumer-groups.sh --reset-offsets --to-datetime`. ActiveMQ cannot do this, because acknowledged messages are deleted.

### Q33. A Java producer and a Python producer write the same keys, but the events land in different partitions. Why?

**Answer:** The two clients use different default partitioners. The Java client hashes keys with murmur2, while the Python `confluent-kafka` client uses a different hash by default. So the same key can map to different partitions, which breaks per-key ordering. The fix is to set `"partitioner": "murmur2_random"` in the Python producer.

### Q34. How do you choose the number of partitions for a topic?

**Answer:** The partition count is the maximum number of parallel consumers in one group. So I estimate the peak event rate and how much one consumer can handle, and add room to grow. Too many partitions add overhead and slower recovery. Partitions can be added later, but that remaps keys, and they can never be reduced.

### Q35. When would you choose Kafka, and when ActiveMQ?

**Answer:** Kafka for high-volume event streams that many teams read and may need to replay, like sales events for real-time analytics. ActiveMQ for reliable business messages between systems, where each message is handled once with acknowledgments, redelivery and a DLQ built in. In my work I used both, each for its own job.

## Questions about your CV

### Q36. Your CV says you build real-time ETL pipelines with Kafka and PySpark. Walk me through how you build one.

**Answer:** I start with the event: a clear JSON schema with a unique ID and an event time. Producers send events to a Kafka topic keyed by store, so each store's events stay in order. A Spark Structured Streaming job reads the topic, parses the JSON with an explicit schema, filters bad records, drops duplicates within a watermark, and aggregates by event-time windows. It writes with a checkpoint to an idempotent sink, such as a MERGE into a table, and I monitor lag and batch duration.

### Q37. How do you handle duplicates in your pipelines?

**Answer:** In streaming, I assume at-least-once delivery, so I drop repeated IDs within the watermark and write with an idempotent sink. In my batch pipeline for Fairway Stores, I drop exact duplicates and keep the latest record per `sale_id`. That rule came from a real case: validation showed one store's sales doubled for a day because the store system had resent its file.

### Q38. Explain the message bridge you built between the ETL pipelines and ActiveMQ.

**Answer:** It is a small Python service using the STOMP protocol with `stomp.py`, connecting our ETL pipelines to the client's ActiveMQ, which other enterprise systems such as the replenishment system use. Outbound, when a pipeline run ends, it publishes a JSON status message with the job name, business date, status, row count, output path and run ID to `etl.job.status`. Inbound, it listens on `etl.job.trigger` for messages like "files for 2025-03-01 are ready" or "re-run 2025-03-01", validates them, and starts the matching run.

**If they dig deeper:** Downstream systems start their work only after they receive `SUCCESS`. The full design, with sequence diagrams and code, is in [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md).

### Q39. How did you make the bridge reliable?

**Answer:** Messages are persistent, so they survive a broker restart. The bridge uses client acknowledgment and acks only after processing succeeds. Temporary errors get retries with backoff, and poison messages go through ActiveMQ's redelivery policy to the dead letter queue. Every trigger carries a message ID, so duplicates are ignored, and structured logs let us trace each message. The volume is small, tens of messages a day, but each one matters.

### Q40. Why do downstream systems wait for a SUCCESS message instead of just looking for the output files?

**Answer:** A file can exist while a run is still writing, or after a run failed halfway. The SUCCESS message is an explicit signal that the whole run, including its validation checks, finished correctly for that business date. It also carries the row count and output path, so the downstream system knows exactly what to read. That removes guessing and timing problems between teams.

---
⬅️ Previous: [Cheat sheet](06_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: AI and Data Science](../10_AI_and_Data_Science/README.md)
