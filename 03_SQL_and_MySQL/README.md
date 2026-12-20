# 03 · SQL and MySQL

> **Study time for this group:** about 5 hours 50 minutes · **Day:** 1–2 of the 7-day plan · **Files:** 11

## Why this matters for your interview

SQL is in almost every data engineering interview, often as a live coding round. Your CV names SQL as a core language, lists MySQL, and describes two pieces of SQL work: a validation script in BigQuery for every PySpark job, and complex queries you wrote and optimized for reporting. This group takes you from your first `SELECT` to window functions, query tuning and the classic interview problems.

## What your CV says

> - "Languages: Python, SQL, Java"
> - "Cloud & Databases: Google Cloud (GCP), Dataproc, Cloud Storage (GCS), BigQuery, MySQL"
> - "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery to verify that each pipeline's output was in line with business requirements, catching mismatches before the data was used downstream."
> - "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

## Concept map

The diagram shows the order of the lessons, from basic queries on the left to the SQL work on your CV on the right.

```mermaid
flowchart LR
    A["Tables, types,<br/>first queries"] --> B["Aggregations<br/>GROUP BY"]
    B --> C["Joins"]
    C --> D["Subqueries,<br/>CTEs, views"]
    D --> E["Window<br/>functions"]
    E --> F["Functions and<br/>performance"]
    F --> G["MySQL<br/>essentials"]
    G --> H["Your CV<br/>validation and reporting"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Tables, data types and first queries](01_Tables_Data_Types_And_First_Queries.md) | Types (DECIMAL vs DOUBLE), constraints, INSERT/UPDATE/DELETE, SELECT and WHERE | 35 min |
| 2 | [Aggregations and GROUP BY](02_Aggregations_And_Group_By.md) | COUNT/SUM/AVG, NULLs, WHERE vs HAVING, order of execution | 25 min |
| 3 | [Joins](03_Joins.md) | All join types, FULL OUTER JOIN in MySQL, anti and semi joins, join traps | 40 min |
| 4 | [Subqueries, CTEs and set operations](04_Subqueries_CTEs_And_Set_Operations.md) | Subqueries, NOT IN trap, CTEs, recursive CTEs, UNION, the `clean_sales` view | 30 min |
| 5 | [Window functions](05_Window_Functions.md) | Ranking, top N, dedup, LAG/LEAD, running totals, frames, QUALIFY | 45 min |
| 6 | [Functions: dates, strings and NULLs](06_Functions_Dates_Strings_And_NULLs.md) | Date and string functions, ROUND vs TRUNCATE, COALESCE, MySQL vs BigQuery | 20 min |
| 7 | [Query performance and optimization](07_Query_Performance_And_Optimization.md) | EXPLAIN, sargable filters, composite and covering indexes, BigQuery tips | 30 min |
| 8 | [MySQL essentials](08_MySQL_Essentials.md) | InnoDB, users and grants, transactions, procedures, LOAD DATA, MySQL vs BigQuery | 20 min |
| 9 | [SQL practice problems](09_SQL_Practice_Problems.md) | 25 problems: 15 on the dataset, 10 classic interview problems | 65 min |
| 10 | [Cheat sheet](10_Cheat_Sheet.md) | The whole group on two pages | 10 min |
| 11 | [Interview Q&A](11_Interview_QA.md) | 45 questions with model answers | 30 min |

## How to study this group

- Day 1: lessons 1 to 4. Day 2: lessons 5 to 8, the practice problems, the cheat sheet and the Q&A.
- Run every query, in MySQL or in DuckDB (lesson 1 shows how). Outputs are shown as MySQL prints them; DuckDB may print `1980.0` where MySQL prints `1980.00`.
- Create the `clean_sales` view in lesson 4; lessons 5 to 9 use it.
- Write each practice query yourself before opening the solution. Joins and window functions are the most asked topics, so repeat problems 7 to 12.
- Say the Q&A answers out loud, especially the four about your CV.

---
⬅️ Previous group: [02 · Python for Data Engineering](../02_Python_for_Data_Engineering/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [04 · DBMS and Operating Systems](../04_DBMS_and_Operating_Systems/README.md)
