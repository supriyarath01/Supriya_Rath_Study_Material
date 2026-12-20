# 02 · Python for Data Engineering

> **Study time for this group:** about 3 hours 15 minutes · **Day:** 1 of the 7-day plan · **Files:** 9

## Why this matters for your interview

Python is the first language on your CV, and it sits under almost everything else you did. Your Fairway Stores pipeline is PySpark, your message bridge is a Python service, and your ai-analytics-agent is a Python application. Interviewers usually start with Python basics and a short coding problem, then ask how you used Python to prepare and check data. This group prepares you for all three.

## What your CV says

> - "Languages: Python, SQL, Java"
> - "Built ai-analytics-agent, an AI-assisted analytics tool in Python ... converts natural-language questions into SQL queries on Google BigQuery, and renders tabular or Matplotlib-based outputs"
> - "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

## Concept map

The diagram shows how the lessons build on each other, from core Python on the left to the work on your CV on the right.

```mermaid
flowchart LR
    A["Basics<br/>types, loops, functions"] --> B["Data structures<br/>list, set, dict"]
    B --> C["Files, errors,<br/>logging, modules"]
    C --> D["OOP, generators,<br/>decorators"]
    D --> E["Pandas and NumPy<br/>clean and prepare"]
    E --> F["BigQuery and GCS<br/>from Python"]
    F --> G["Your work<br/>PySpark, agent, bridge"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Python basics refresher](01_Python_Basics_Refresher.md) | Types, the float trap and `Decimal`, loops, functions, mutable vs immutable | 25 min |
| 2 | [Data structures and comprehensions](02_Data_Structures_And_Comprehensions.md) | Lists, tuples, sets, dicts, comprehensions, `Counter`, `defaultdict`, copies | 30 min |
| 3 | [Files, errors, logging and modules](03_Files_Errors_Logging_And_Modules.md) | CSV and JSON, exceptions, logging, packages, virtual environments, `argparse` | 25 min |
| 4 | [Functions, OOP, generators and decorators](04_Functions_OOP_Generators_And_Decorators.md) | Lambdas, classes and inheritance, `yield`, timing and retry decorators | 25 min |
| 5 | [Pandas and NumPy for data preparation](05_Pandas_And_NumPy_For_Data_Preparation.md) | Load, filter, clean, group, merge; clean `sales.csv` to 4,490.00 | 30 min |
| 6 | [Python with BigQuery and GCS](06_Python_With_BigQuery_And_GCS.md) | Client libraries, query parameters, dry runs, buckets and blobs, credentials | 15 min |
| 7 | [Python coding practice](07_Coding_Practice.md) | 14 interview-style problems with verified solutions | 25 min |
| 8 | [Cheat sheet](08_Cheat_Sheet.md) | The whole group on one page | 5 min |
| 9 | [Interview Q&A](09_Interview_QA.md) | 35 questions with model answers | 15 min |

## How to study this group

- Type and run every code block from the `00_Start_Here` folder, so `sample_data/...` paths work. Compare your output with the lesson.
- If you already know a topic well, read it quickly, but still answer every "Check yourself" question before opening the answer.
- Solve the practice problems with the solutions closed. Time yourself: about 2 minutes per problem.
- Say the Q&A answers out loud, especially the four questions about your CV.

---
⬅️ Previous group: [01 · Retail Domain Basics](../01_Retail_Domain_Basics/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [03 · SQL and MySQL](../03_SQL_and_MySQL/README.md)
