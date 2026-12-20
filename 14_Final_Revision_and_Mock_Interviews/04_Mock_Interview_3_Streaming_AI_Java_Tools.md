# Mock Interview 3: Streaming, AI, Java and Tools

> **Group:** 14 · Final Revision and Mock Interviews · **Mock interview 3 of 3** · **Study time:** about 30 minutes
>
> **You will practice:**
> - answering Kafka, Structured Streaming and ActiveMQ questions, including your own message bridge
> - explaining ai-analytics-agent and your Java project under follow-up questions
> - one live PySpark task, questions on Git, Jenkins and Agile, two scenarios and a behavioral question

## How to run this mock interview

- Set a timer for 30 minutes. Ask a friend to read the questions to you, or read them yourself and answer out loud while recording on your phone.
- Answer each question **before** you open the model answer. Then compare, and mark the question "Good" or "Repeat" in your notes.
- For live tasks, write the code or SQL on paper or in your editor first, then check.

The live task uses the eight sale events from [Spark Structured Streaming with Kafka](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/03_Spark_Structured_Streaming_With_Kafka.md), including the late sale 1008.

## Round 1: Warm-up

### Q1. Your CV says you build real-time pipelines with Kafka. What is Kafka, and why put it between the stores and your processing?

**What the interviewer is checking:** whether you understand Kafka's role, not just its name.

<details>
<summary>Model answer</summary>

Kafka is a distributed, durable, append-only log for event streams. The stores' POS systems produce sale events to a topic such as `store-sales-events`, and consumers, like a Spark Structured Streaming job, read them at their own pace. Kafka in the middle decouples the two sides: if the processing job is down, events wait safely instead of being lost, busy days are buffered, and new consumers can read the same stream. And because reading does not delete records, events can be replayed within the retention period, 7 days by default.

**Likely follow-up:** "How is that different from ActiveMQ?" Kafka keeps records and lets consumers replay them; a classic queue like ActiveMQ deletes a message once it is acknowledged.

</details>

### Q2. What is a consumer group? What happens if a topic has 3 partitions and your group has 5 consumers?

**What the interviewer is checking:** how Kafka shares work, and what limits parallelism.

<details>
<summary>Model answer</summary>

A consumer group is a set of consumers that share the reading of a topic, identified by a `group.id` such as `sales-stream-app`. Kafka gives each partition to exactly one consumer in the group. With 3 partitions, only 3 consumers get work; the other 2 stay idle and take over if an active one fails. A different group, for example a fraud checker, reads all partitions again, independently.

**Likely follow-up:** "What is a rebalance?" When a consumer joins, leaves or crashes, Kafka hands the partitions out again. Processing pauses briefly, and records that were processed but not committed may be processed again, so the processing must be idempotent.

</details>

### Q3. Tell me about your Online Food Ordering System.

**What the interviewer is checking:** a clear, structured project summary.

<details>
<summary>Model answer</summary>

It was my MCA project, a Java application with a MySQL database accessed through JDBC. Customers register, log in, browse the menu, add items to a cart, place an order and see its status; admins manage menu items and update order status. I used a layered design: a simple user interface, a service layer for the business rules, and DAO classes such as MenuItemDao and OrderDao that hold all the JDBC code. Placing an order is one database transaction, so an order and its items are saved together or not at all.

**Likely follow-up:** "How did you design the tables?" Four normalized tables: customers, menu_items, orders and order_items. order_items is the junction table between orders and menu items, and it stores the unit price at the time of the order.

</details>

### Q4. How do you work with Git day to day? What is a pull request?

**What the interviewer is checking:** an everyday, safe Git workflow.

<details>
<summary>Model answer</summary>

Our pipeline code lives in Git. I keep `main` deployable and make each change on its own feature branch, with small commits that each hold one logical change. Then I open a pull request: a request to merge my branch, where teammates review the changes line by line and CI runs the tests. It is merged only after the checks pass and a reviewer approves.

**Likely follow-up:** "Merge or rebase?" Merge keeps the true history with a merge commit; rebase replays my commits for a straight history but new commit IDs. I rebase only my own unshared branch, never a branch others use.

</details>

## Round 2: Core questions

### Q5. How do you keep events in order per store in Kafka? And what do `acks=all` and `min.insync.replicas` do?

**What the interviewer is checking:** partitions and keys, and durability settings.

<details>
<summary>Model answer</summary>

Kafka keeps order only within a partition, so I use `store_id` as the record key. The producer hashes the key, so every event of one store goes to the same partition and stays in order, while different stores are processed in parallel. For durability, `acks=all` makes the producer wait until all in-sync replicas have the record. With replication factor 3 and `min.insync.replicas=2`, a write succeeds only when at least two copies have it, so the cluster survives the loss of one broker.

**Likely follow-up:** "What is an idempotent producer?" If a confirmation is lost and the producer retries, the broker recognizes the repeat by a producer ID and sequence number and drops it, so retries never create duplicates. Since Kafka 3.0, `acks=all` and idempotence are on by default.

</details>

### Q6. How does Spark Structured Streaming work, and why do you need a watermark?

**What the interviewer is checking:** micro-batches, event time and late data.

<details>
<summary>Model answer</summary>

Structured Streaming treats a stream as an unbounded table. I write a normal DataFrame query, and Spark runs it in micro-batches, writes the changes to a sink, and records its progress in a checkpoint. For business numbers, I group by event time, the time written in the event, not the time Spark sees it. A watermark, such as `withWatermark("event_time", "10 minutes")`, says how late an event may arrive. Windows stay open until the latest event time minus 10 minutes passes them; later events are dropped and the old state is freed, so memory stays bounded.

**Likely follow-up:** "Which output mode would you use?" Update mode to MERGE changing window totals into a table; append mode when each window should be written once, after the watermark passes its end; complete mode only for small results.

</details>

### Q7. Explain the four pillars of OOP with examples from your project.

**What the interviewer is checking:** OOP concepts tied to real code.

<details>
<summary>Model answer</summary>

Encapsulation: MenuItem keeps its fields private and changes the price only through a method that checks the value. Inheritance: Customer and Admin extend a common User base class. Polymorphism: each user type overrides getRole(), and Cart has overloaded addItem methods. Abstraction: the service layer calls `OrderDao.saveOrder()` without knowing any SQL. I also used composition, since a Cart and an Order are made of OrderItem objects, and an enum, OrderStatus, so only valid statuses exist.

**Likely follow-up:** "Overloading or overriding?" Overloading is the same method name with different parameters in one class, chosen at compile time. Overriding is a child class redefining a parent method with the same signature, chosen at runtime; I mark it with `@Override`.

</details>

### Q8. How did you make sure an order was saved correctly?

**What the interviewer is checking:** transactions and JDBC in practice.

<details>
<summary>Model answer</summary>

The order row and all its order item rows are written in one JDBC transaction. OrderDao turns off auto-commit, inserts the order, uses the generated order ID to insert the items, and commits. If any insert fails, it calls rollback, so the database never holds half an order; that is the atomicity in ACID. All values go through PreparedStatement placeholders, which also blocks SQL injection, and try-with-resources always closes the connection.

**Likely follow-up:** "Why BigDecimal for prices?" It stores exact decimal values and matches MySQL's DECIMAL, while binary floats are not exact. It is the same reason I truncate in decimal, not in float, in my Precision Truncate work.

</details>

### Q9. Walk me through the CI/CD of your Fairway Stores pipeline.

**What the interviewer is checking:** how your code reaches production safely.

<details>
<summary>Model answer</summary>

Our pipeline code lives in Git. On every change, Jenkins runs the tests and copies the job code to `gs://retail-code/`, for example `jobs/daily_sales_job.py`. The Dataproc workflow template runs the job from there, and Cloud Scheduler triggers it every day at about 2 AM. The tests run the transformation functions with pytest and a local SparkSession on tiny data with known answers, such as a duplicate, a null and an unknown store, so a broken rule fails before it reaches the daily run.

**Likely follow-up:** "A deployment broke last night's job. What do you do?" Redeploy the previous good version through the pipeline, re-run the affected dates (the job is idempotent, so a re-run replaces only those dates), check that validation passes, and inform the stakeholders.

</details>

### Q10. How does your team work in Agile, and how do you handle requirements?

**What the interviewer is checking:** process and stakeholder skills.

<details>
<summary>Model answer</summary>

We work in 2-week sprints and track the work in Jira. I have regular calls with the client's planning and reporting stakeholders and with the analytics team. I turn their requirements into acceptance criteria and into validation rules, so we can prove the data meets them, for example "quantity greater than zero" or "every expected store has data for the date". If a requirement changes in the middle of a sprint, I take it to the Product Owner instead of silently absorbing it.

**Likely follow-up:** "What is the Definition of Done?" The team's checklist for every story, such as code reviewed, tests passing, validation added and documentation updated.

</details>

## Round 3: Deep dive and live tasks

### Q11. Explain the message bridge you built between the ETL pipelines and ActiveMQ.

**What the interviewer is checking:** whether you can explain your own integration design clearly.

<details>
<summary>Model answer</summary>

The client's enterprise systems, such as the replenishment system, talk through ActiveMQ, so I built a small Python service with the STOMP protocol and the `stomp.py` library to connect our pipelines to it. Outbound: when a pipeline run ends, the bridge publishes a JSON status message to `etl.job.status`, with the job name, business date, status, row count, output path and run ID. Downstream systems start only after they receive SUCCESS. Inbound: the bridge listens on `etl.job.trigger` for messages like "files for 2025-03-01 are ready" or "re-run 2025-03-01", validates them, and starts the matching pipeline run. The volume is tens of messages a day, but each one matters.

**Likely follow-up:** "Why ActiveMQ and not Kafka here?" The client's systems already communicate through ActiveMQ, and these are a few important business messages that need acknowledgments, redelivery and a dead letter queue, which ActiveMQ provides.

</details>

### Q12. How did you make the bridge reliable? What if it crashes halfway through a trigger?

**What the interviewer is checking:** delivery guarantees, applied to your own system.

<details>
<summary>Model answer</summary>

Messages are persistent, so they survive a broker restart. The bridge subscribes with `client-individual` acknowledgment and acks a message only after it has processed it successfully. Temporary errors get retries with backoff; a message that keeps failing is rejected with a NACK, and ActiveMQ's redelivery policy finally moves it to the dead letter queue, `ActiveMQ.DLQ`. Every trigger has a message ID, so duplicates are ignored, and structured logs trace each message. If the bridge crashes before the ack, ActiveMQ redelivers the trigger, so nothing is lost; even if a run had already started, a second start is safe because the pipeline is idempotent.

**Likely follow-up:** "So is it exactly-once?" Delivery is at-least-once; message-ID checks and the idempotent pipeline make the effect exactly-once.

</details>

### Q13. Walk me through ai-analytics-agent and how you validated it.

**What the interviewer is checking:** end-to-end understanding of an AI project, including evaluation.

<details>
<summary>Model answer</summary>

Business users asked questions in plain English and got answers without writing SQL. First, a Hugging Face intent classifier, DistilBERT fine-tuned on about 400 labeled questions with three intents (visualization, table query, out of scope), reached about 90% accuracy on a held-out test set. Then a pre-trained T5-based Text-to-SQL model turned the question, plus the table and column names with friendly descriptions, into BigQuery SQL. Checks made the SQL safe: SELECT-only, known tables, a LIMIT and a dry run. The agent ran it and showed a Pandas table or a Matplotlib chart. I prepared clean tables and simple views for it, and validated it with about 50 questions with known answers, comparing its SQL results with the expected results and checking the charts.

**Likely follow-up:** "Why compare results and not SQL text?" Two different queries can both be right. Comparing results, called execution accuracy, is the fair test.

</details>

### Q14. Live PySpark task: here are eight sale events, one of which arrived late. Using event time, compute the total amount per store in 5-minute tumbling windows.

**What the interviewer is checking:** windowed aggregation by event time, and reading the result.

<details>
<summary>Model answer</summary>

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

events = [
    (1001, "2025-03-01 09:01:10", 101, 120.00),
    (1002, "2025-03-01 09:02:30", 102, 60.00),
    (1003, "2025-03-01 09:03:45", 101, 120.00),
    (1004, "2025-03-01 09:06:05", 103, 350.00),
    (1005, "2025-03-01 09:07:20", 101, 60.00),
    (1006, "2025-03-01 09:08:55", 102, 180.00),
    (1007, "2025-03-01 09:11:40", 103, 180.00),
    (1008, "2025-03-01 09:04:50", 102, 60.00),   # arrived late
]
events_df = (spark.createDataFrame(events, "sale_id INT, event_time STRING, store_id INT, amount DOUBLE")
    .withColumn("event_time", F.to_timestamp("event_time"))
    .withColumn("amount", F.col("amount").cast("decimal(10,2)")))

(events_df
    .groupBy(F.window("event_time", "5 minutes"), "store_id")   # windows by event time
    .agg(F.sum("amount").alias("total_amount"))
    .select(F.col("window.start").alias("window_start"), "store_id", "total_amount")
    .orderBy("window_start", "store_id")
    .show(truncate=False))
```

**Output:**

```text
+-------------------+--------+------------+
|window_start       |store_id|total_amount|
+-------------------+--------+------------+
|2025-03-01 09:00:00|101     |240.00      |
|2025-03-01 09:00:00|102     |120.00      |
|2025-03-01 09:05:00|101     |60.00       |
|2025-03-01 09:05:00|102     |180.00      |
|2025-03-01 09:05:00|103     |350.00      |
|2025-03-01 09:10:00|103     |180.00      |
+-------------------+--------+------------+
```

Point out the late sale: 1008 happened at 09:04:50, so it counts in store 102's 09:00–09:05 window (60.00 + 60.00 = 120.00), even though it arrived after 09:11. In a streaming query, the same code with `withWatermark("event_time", "10 minutes")` before the `groupBy` would accept it, because it is within 10 minutes of the latest event.

</details>

## Round 4: Scenario questions

### Q15. Your streaming job that totals sales every 5 minutes crashed at 3 AM. When it restarts, do you lose data, or count some sales twice?

**What the interviewer is checking:** checkpoints and end-to-end exactly-once.

<details>
<summary>Model answer</summary>

Neither, if it is built right. On restart, the query reads its checkpoint and continues from the last completed micro-batch. The batch that was running during the crash is replayed from the same Kafka offsets, so nothing is lost. Whether anything is counted twice depends on the sink: with an idempotent sink, such as a MERGE on window and store in `foreachBatch`, the replay writes the same values again. I would also check that the restart happened within Kafka's retention time, so the offsets still exist.

**Likely follow-up:** "And with a Kafka sink?" The Kafka sink is at-least-once, so its consumers must handle duplicates, for example by dropping repeated IDs.

</details>

### Q16. Tell me about a time something went wrong with your data. What did you do, and what did you learn?

**What the interviewer is checking:** a clear STAR story, ownership and a real lesson.

<details>
<summary>Model answer</summary>

One morning, the BigQuery validation for our daily sales job failed: one store's sales for one day came out doubled, although the job had finished without errors. My task was to find the cause before the planners used the data. I compared the raw files with the curated output and found that the store's system had resent its file, so the same sales arrived twice. Our deduplication removed only exact duplicate rows, so the resent copies got through. I added the rule to keep the latest record per sale_id, re-ran that day, and the validation passed. No wrong data reached the planners, and my lesson was to define duplicates by the business key, not the whole row, and to keep validation independent of the job.

**Likely follow-up:** "How do you make sure it cannot happen again?" The new rule is in the job, unit tests cover a resent file, and the validation script still compares the output with each sale counted once.

</details>

## Score yourself

| Area | Questions | Score (0, 1 or 2 per question) |
|---|---|---|
| Kafka and Structured Streaming | Q1, Q2, Q5, Q6, Q14, Q15 | ___ / 12 |
| ActiveMQ and the message bridge | Q11, Q12 | ___ / 4 |
| AI analytics agent | Q13 | ___ / 2 |
| Java and the food ordering project | Q3, Q7, Q8 | ___ / 6 |
| Git, Jenkins, CI/CD and Agile | Q4, Q9, Q10 | ___ / 6 |
| Behavioral | Q16 | ___ / 2 |
| **Total** | Q1–Q16 | ___ / 32 |

0 = could not answer · 1 = partly right or unclear · 2 = clear, correct and with an example.
A total of 25 or more means you are ready for this round. Revise every "Repeat" question from the files below, then answer it out loud again.

## Quick recap

- Kafka weak? Revise [Apache Kafka fundamentals](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/02_Apache_Kafka_Fundamentals.md) and [Kafka vs ActiveMQ, and design choices](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/05_Kafka_vs_ActiveMQ_And_Design_Choices.md).
- Streaming or the live task weak? Revise [Spark Structured Streaming with Kafka](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/03_Spark_Structured_Streaming_With_Kafka.md).
- Bridge answers unclear? Revise [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md) and [ActiveMQ and the message bridge pattern](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/04_ActiveMQ_And_The_Message_Bridge_Pattern.md).
- Agent answers unclear? Revise [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md) and [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md).
- Java weak? Revise [OOP in Java](../11_Java/02_OOP_In_Java.md) and [Your project: Online Food Ordering System](../11_Java/04_Your_Project_Online_Food_Ordering_System.md).
- Tools, Agile or the story weak? Revise [Git version control](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/01_Git_Version_Control.md), [CI/CD and Jenkins](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/02_CI_CD_And_Jenkins.md), [Agile and working with stakeholders](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/04_Agile_And_Working_With_Stakeholders.md) and [Behavioral questions from your CV](../13_Your_Projects_Explained/08_Behavioral_Questions_From_Your_CV.md).

---
⬅️ Previous: [Mock interview 2: Spark, Google Cloud and your projects](03_Mock_Interview_2_Spark_GCP_Projects.md) · 🏠 [Group home](README.md) · ➡️ Next: [Last-day summary](05_Last_Day_Summary.md)
