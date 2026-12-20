# 04 · DBMS and Operating Systems

> **Study time for this group:** about 2 hours 15 minutes · **Day:** 2 of the 7-day plan · **Files:** 6

## Why this matters for your interview

Your CV lists Operating Systems and DBMS as CS fundamentals, and both are core subjects of your MCA. Interviewers use them to test your foundation with crisp questions: keys, normal forms, ACID, isolation levels, process vs thread, deadlock, paging. Clear, short answers here build trust quickly. This group also shows how the same ideas explain real pipeline problems, like out-of-memory errors and unsafe re-runs.

## What your CV says

> - "CS Fundamentals: Operating Systems, Database Management Systems (DBMS)"
> - "academic project: Online Food Ordering System in Java"

## Concept map

The diagram shows how the two subjects meet in your daily data engineering work.

```mermaid
flowchart LR
    A["DBMS basics<br/>ER model and keys"] --> B["Normalization,<br/>transactions, indexes"]
    C["OS basics<br/>processes and threads"] --> D["Scheduling, deadlock,<br/>memory"]
    B --> E["In data engineering<br/>Spark, loads, Linux"]
    D --> E
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [DBMS fundamentals and keys](01_DBMS_Fundamentals_And_Keys.md) | DBMS vs files, schema vs instance, three levels, ER model, every kind of key | 25 min |
| 2 | [Normalization, transactions and indexing](02_Normalization_Transactions_And_Indexing.md) | 1NF to BCNF, ACID, isolation levels, locks, deadlocks, B-tree indexes, CAP | 35 min |
| 3 | [Operating system essentials](03_Operating_System_Essentials.md) | Processes and threads, scheduling, synchronization, deadlock, paging, the GIL | 35 min |
| 4 | [OS and DBMS in data engineering](04_OS_And_DBMS_In_Data_Engineering.md) | Spark processes and memory, small files, idempotent loads, Linux commands | 15 min |
| 5 | [Cheat sheet](05_Cheat_Sheet.md) | The whole group on two pages | 5 min |
| 6 | [Interview Q&A](06_Interview_QA.md) | 35 questions with model answers | 20 min |

## How to study this group

- Learn the definitions word for word first (keys, normal forms, ACID, the four deadlock conditions), then the examples.
- Work through the scheduling example with pen and paper before you read the table.
- Run the lock example in lesson 3 and the Linux commands in lesson 4 on the practice data.
- Say the Q&A answers out loud. Most DBMS and OS questions expect a 20-second answer: a definition plus one example.

---
⬅️ Previous group: [03 · SQL and MySQL](../03_SQL_and_MySQL/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [05 · Data Engineering Concepts](../05_Data_Engineering_Concepts/README.md)
