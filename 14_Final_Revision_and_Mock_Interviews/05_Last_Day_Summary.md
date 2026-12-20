# Last-Day Summary

> **Group:** 14 · Final Revision and Mock Interviews · **Study time:** about 15 minutes · Use this for revision, not first-time learning.

## Your 60-second introduction (outline)

Remember the order of the ideas, not the exact words. Say it in about 60 seconds, calmly. The full script is in [Tell me about yourself](../13_Your_Projects_Explained/01_Tell_Me_About_Yourself_And_CV_Walkthrough.md).

1. **Who you are:** Supriya Rath, Data Engineer, over two years of experience building data pipelines for the retail domain.
2. **Now:** Intelligic Software, Pune, on the retail client Fairway Stores. Automated PySpark pipelines on Google Cloud: daily sales and inventory files from Cloud Storage, cleaned and transformed on Dataproc, curated data for replenishment planning and reporting.
3. **Quality and integration:** a BigQuery validation script for every job, and a message bridge between the pipelines and the client's ActiveMQ systems.
4. **Before:** Data Engineer Intern at Juvennilia Technology: ai-analytics-agent, which turns plain-English questions into BigQuery SQL, tables and charts.
5. **Education:** an MCA.
6. **Next:** a role where you keep building reliable batch and real-time pipelines at scale.

## Project numbers to remember

| Project | Numbers |
|---|---|
| Fairway Stores batch pipeline | About 300 stores · about 4 million sales rows and 2.5 million inventory rows a day · roughly 2 GB of raw CSV a day · Dataproc cluster of 1 master + 4 workers, created and deleted per run · about 30 minutes per run · triggered at about 2 AM by Cloud Scheduler · team of about 5 engineers and a tech lead |
| SQL and PySpark optimization | Daily load from about 50 minutes to about 30 minutes · fewer failed runs and re-runs · report queries scan much less data |
| Validation scripts | One script per PySpark job · amounts reconciled within 0.01 · caught one store's sales doubled for a day (a resent file) → keep the latest record per sale_id |
| Precision Truncate | 2 decimals by truncating, never rounding up · stored as DECIMAL(18,2) · about 2 to 3 million store-SKU rows a day · output about 25% smaller · same row count, every value within 0.01 |
| Message bridge | Queues `etl.job.status` (out) and `etl.job.trigger` (in) · dead letter queue `ActiveMQ.DLQ` · tens of messages a day |
| ai-analytics-agent | DistilBERT fine-tuned on about 400 labeled questions · 3 intents · about 90% accuracy · T5-based Text-to-SQL · validated on about 50 questions |
| Your dates | Intelligic: Feb 2025 to now (Pune) · Juvennilia: Feb to Oct 2023 (Bhubaneswar) · MCA 2023, CGPA 8.89 · BSc Biotechnology 2021, CGPA 8.42 |

If your real number is different, use your real number.

## 25 must-know facts

1. Retail data lives at the grain store × SKU × day; reorder point = daily forecast × lead time + safety stock.
2. Truncating never rounds up: 4.918 becomes 4.91; rounding gives 4.92.
3. Practice data: 12 raw rows → 1 duplicate removed, 2 rejected → 9 clean rows → 4,490.00 (101: 1,520.00 · 102: 1,380.00 · 103: 1,590.00).
4. The float trap: 1.13 × 100 = 112.99999999999999 in binary, so floor gives 1.12. Use decimal types.
5. Python: sets and dicts use hashing, so lookups stay fast; never use `[]` as a default argument.
6. SQL runs FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.
7. `NOT IN` with a NULL in the subquery returns nothing; use `NOT EXISTS`.
8. For 100, 100, 90: ROW_NUMBER 1, 2, 3 · RANK 1, 1, 3 · DENSE_RANK 1, 1, 2.
9. Keep the latest record: `ROW_NUMBER() OVER (PARTITION BY key ORDER BY newest DESC) = 1`.
10. ACID = atomicity, consistency, isolation, durability; MySQL InnoDB defaults to REPEATABLE READ.
11. A deadlock needs mutual exclusion, hold and wait, no preemption and circular wait; lock rows in the same order.
12. An idempotent load replaces its date; it never appends the same day twice.
13. ETL transforms before loading (Spark); ELT transforms inside the warehouse (SQL). Medallion = bronze, silver, gold.
14. Parquet is columnar, compressed and self-describing; partition by date for partition pruning.
15. Spark is lazy: actions start jobs, wide transformations cause shuffles, and each shuffle is an `Exchange` in the plan.
16. Spark defaults: 200 shuffle partitions · 10 MB broadcast threshold · 128 MB read partitions · AQE on since Spark 3.2.
17. Dynamic partition overwrite replaces only the dates in the new data.
18. GCS has a flat namespace; storage classes Standard, Nearline (30 days), Coldline (90), Archive (365).
19. BigQuery charges for bytes scanned; `LIMIT` does not reduce them; partition by date, cluster by up to 4 columns; result cache lasts 24 hours.
20. Delta Lake = Parquet + `_delta_log`; MERGE for upserts; VACUUM keeps 7 days by default.
21. Kafka keeps order per partition, so key events by `store_id`; `acks=all` is the default since Kafka 3.0; Kafka 4.0 removed ZooKeeper.
22. Exactly-once results = at-least-once delivery + an idempotent consumer or sink.
23. Logistic regression is classification; never tune on the test set; precision and recall beat accuracy alone.
24. Java: the JDK contains the JRE, which contains the JVM; override `equals()` and `hashCode()` together; use `PreparedStatement` against SQL injection.
25. Git: `revert` for shared history, `reset` only for local work; an `input` approval step makes a Jenkins pipeline continuous delivery.

## 10 traps interviewers set

| Trap | The right answer |
|---|---|
| "Your pipeline is real-time, right?" | No: it is a daily batch pipeline. Hourly is still batch. Your real-time skills are Kafka and Structured Streaming. |
| `COUNT(*)` vs `COUNT(qty)` on data with NULLs | They differ: `COUNT(col)` skips NULLs (12 vs 11 on raw sales). |
| `WHERE SUM(amount) > 1000` | Not allowed: aggregates go in HAVING, because WHERE runs before grouping. |
| A LEFT JOIN with a right-table filter in WHERE | It silently becomes an INNER JOIN; put the condition in ON. |
| A running total with only `ORDER BY` in `OVER` | The default RANGE frame gives tied rows the same total; write a ROWS frame. |
| "`df.groupBy('x').count()` is an action?" | No, it is a transformation; `df.count()` is the action. |
| "Add LIMIT to make BigQuery cheaper?" | No: billing is by bytes scanned. Select fewer columns and filter on the partition column. |
| "Isn't truncation data loss?" | No rows lost, no new nulls, every value within 0.01, at the 2-decimal business precision. |
| "Is logistic regression regression?" | No, it is classification. |
| "Where have you used Databricks?" | Honestly: production Spark on Dataproc; Databricks runs the same Spark, plus your hands-on practice with Delta. |

## Interview-day checklist

**Before the interview**

- Read this page, then the cheat sheets of the two or three groups the role needs most.
- Say your 60-second introduction out loud twice, and the 30-second answer for each project.
- Look at the project numbers table once more, so no number surprises you.
- Prepare two questions to ask, for example about the team's data stack and how data quality is checked.

**Setup**

- Your CV open on screen or printed, a quiet room, water, and a charged laptop.
- For online rounds: camera, microphone and internet tested; a code editor or SQL tool ready for live tasks.

**During the interview**

- Listen to the whole question. If it is unclear, ask one clarifying question.
- Answer in one line first, then explain, then give an example from your project.
- In live coding: repeat the task, say your plan, write simple code, test it on a tiny example, and mention edge cases such as nulls, duplicates and ties.
- Never invent a number or a tool. If you do not know, say so, and explain how you would find out.
- Keep calm on hard questions: think aloud, because interviewers score your reasoning, not only the final answer.

**After the interview**

- Write down every question you found hard, and revise it the same day using the Q&A files.

---
⬅️ Previous: [Mock interview 3: streaming, AI, Java and tools](04_Mock_Interview_3_Streaming_AI_Java_Tools.md) · 🏠 [Group home](README.md) · ➡️ Next: [Back to the start](../README.md)
