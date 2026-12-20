# 01 · Retail Domain Basics

> **Study time for this group:** about 1 hour 15 minutes · **Day:** 1 of the 7-day plan · **Files:** 5

## Why this matters for your interview

Your CV says you build data pipelines "for the retail domain". Interviewers will check that you understand the business behind the data: what a SKU is, why stock-outs matter, and what replenishment and safety stock mean. This group gives you those words in one short session. After it, every later topic (PySpark, BigQuery, your projects) makes sense in business terms.

## What your CV says

> - "Data Engineer with 2+ years of experience building data pipelines and analytics solutions for the retail domain."
> - "reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets … for downstream replenishment planning and reporting."
> - "Implemented Precision Truncate in the Safety Stock merger after forecasting, standardizing long decimals to 2-decimal business values across daily SKU-level flows"
> - "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting"

## Concept map

The diagram shows how the ideas in this group connect, from a sale at the counter to new stock arriving at the store.

```mermaid
flowchart LR
    A["Sale at the POS"] --> B["Daily sales lines"]
    B --> D["Demand forecast"]
    D --> F["Safety Stock merger"]
    G["Safety stock values"] --> F
    F --> E["Replenishment plan"]
    C["Stock snapshot"] --> E
    E -->|"order qty"| H["Stock sent to store"]
    B --> I["Reports and KPIs"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [How a retail business runs](01_How_A_Retail_Business_Runs.md) | Suppliers, DCs and stores; SKU; POS; stock terms; the store × SKU × day grain | 20 min |
| 2 | [Forecasting, safety stock and replenishment](02_Forecasting_Safety_Stock_And_Replenishment.md) | Forecast, lead time, safety stock, reorder point, order quantity, the Safety Stock merger | 25 min |
| 3 | [Retail metrics and reports](03_Retail_Metrics_And_Reports.md) | KPIs, days of cover, a daily store-SKU sales report in SQL | 15 min |
| 4 | [Cheat sheet](04_Cheat_Sheet.md) | All terms, formulas and dataset numbers on one page | 5 min |
| 5 | [Interview questions and answers](05_Interview_QA.md) | 18 questions with model answers | 10 min |

## How to study this group

- Read the lessons in order; each one builds on the one before.
- Work out the store 101 reorder point by hand before you run the Python code.
- Answer every "Check yourself" question before you open the answer.
- Say the Q&A answers out loud, especially the three "Questions about your CV".
- Come back to the cheat sheet on Day 7 for revision.

---
⬅️ Previous group: [Start Here](../00_Start_Here/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [Python for Data Engineering](../02_Python_for_Data_Engineering/README.md)
