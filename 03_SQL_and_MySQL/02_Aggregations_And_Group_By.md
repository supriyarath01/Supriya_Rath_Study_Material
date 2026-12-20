# Aggregations and GROUP BY

> **Group:** 03 · SQL and MySQL · **Lesson 2 of 8** · **Study time:** about 25 minutes
>
> **You will learn:**
> - how `COUNT`, `SUM`, `AVG`, `MIN` and `MAX` work, and how they treat NULLs
> - how `GROUP BY` turns many rows into one result per group
> - the difference between `WHERE` and `HAVING`
> - the logical order in which a query runs, and why it explains many errors
> - how to count and total by condition with `SUM(CASE WHEN ...)`

## 1. The big picture, in plain words

Most business questions are about totals, not single rows. "How much did each store sell?" "How many sales lines had no quantity?" An **aggregate function** turns many rows into one value. **`GROUP BY`** splits the rows into groups first, so you get one value per group.

> 💡 **Analogy:** At closing time, a shopkeeper sorts the day's receipts into piles, one pile per counter, then adds up each pile. Sorting into piles is `GROUP BY`. Adding up each pile is `SUM`.

All queries in this lesson run on the **raw** `sales` table, problem rows included. Watch how those rows change the numbers.

## 2. The aggregate functions

| Function | Returns |
|---|---|
| `COUNT(*)` | The number of rows |
| `COUNT(col)` | The number of rows where `col` is not NULL |
| `COUNT(DISTINCT col)` | The number of different non-NULL values |
| `SUM(col)` | The total |
| `AVG(col)` | The average |
| `MIN(col)` / `MAX(col)` | The smallest / largest value |

```sql
SELECT
    COUNT(*)                  AS all_rows,
    COUNT(qty)                AS rows_with_qty,
    COUNT(DISTINCT store_id)  AS stores,
    SUM(amount)               AS total_amount,
    ROUND(AVG(amount), 2)     AS avg_amount,
    MIN(amount)               AS min_amount,
    MAX(amount)               AS max_amount
FROM sales;
```

**Output:**

| all_rows | rows_with_qty | stores | total_amount | avg_amount | min_amount | max_amount |
|---|---|---|---|---|---|---|
| 12 | 11 | 4 | 5150.00 | 468.18 | 120.00 | 720.00 |

`COUNT(*)` counts all 12 rows, but `COUNT(qty)` counts 11, because sale_id 8 has no qty. `stores` is 4, because the unknown store 999 is counted too. And 5,150.00 is the raw total: it includes the duplicate row and store 999. The clean total, after the cleaning rules, is 4,490.00.

## 3. NULLs in aggregates

Every aggregate function **skips NULLs**, except `COUNT(*)`. Usually that is what you want. But it quietly changes averages:

```sql
SELECT
    ROUND(AVG(amount), 2)               AS avg_ignoring_nulls,
    ROUND(SUM(amount) / COUNT(*), 2)    AS avg_over_all_rows,
    ROUND(AVG(COALESCE(amount, 0)), 2)  AS avg_nulls_as_zero
FROM sales;
```

**Output:**

| avg_ignoring_nulls | avg_over_all_rows | avg_nulls_as_zero |
|---|---|---|
| 468.18 | 429.17 | 429.17 |

`AVG(amount)` divides 5,150.00 by 11 (the non-NULL values). Dividing by all 12 rows gives a different answer. **`COALESCE(a, b)`** returns the first value that is not NULL, so `COALESCE(amount, 0)` treats a missing amount as 0. Which answer is right depends on the business meaning. Here the amount is unknown, not zero, so the row belongs in quarantine.

> 📌 **Remember:** `COUNT(*)` counts rows; `COUNT(col)` counts non-NULL values. `SUM`, `AVG`, `MIN` and `MAX` ignore NULLs. `SUM` over only NULLs returns NULL, not 0.

## 4. GROUP BY: one result per group

```sql
SELECT
    store_id,
    COUNT(*)     AS sales_lines,
    SUM(qty)     AS total_qty,
    SUM(amount)  AS total_amount
FROM sales
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | sales_lines | total_qty | total_amount |
|---|---|---|---|
| 101 | 4 | 27 | 1520.00 |
| 102 | 3 | 21 | 1380.00 |
| 103 | 4 | 9 | 2130.00 |
| 999 | 1 | 2 | 120.00 |

Store 103 shows 2,130.00. Its clean total is 1,590.00: the extra 540.00 is the duplicate row of sale_id 7. This is why pipelines remove duplicates *before* they aggregate.

You can group by several columns. `GROUP BY sale_date, store_id` gives one row per date and store, which is the daily store-level grain of retail reports.

**The GROUP BY rule:** every column in `SELECT` must either be in `GROUP BY` or sit inside an aggregate function. `SELECT store_id, sku_id, SUM(amount) ... GROUP BY store_id` fails, because one store has many SKUs and the database cannot choose one. MySQL enforces this rule by default with the `ONLY_FULL_GROUP_BY` mode.

## 5. WHERE vs HAVING

**`WHERE`** filters **rows**, before grouping. **`HAVING`** filters **groups**, after grouping, so it can use aggregates.

```sql
SELECT
    store_id,
    SUM(amount) AS total_amount
FROM sales
WHERE sale_date >= '2025-03-02'
GROUP BY store_id
HAVING SUM(amount) > 500
ORDER BY total_amount DESC;
```

**Output:**

| store_id | total_amount |
|---|---|
| 103 | 1430.00 |
| 102 | 900.00 |
| 101 | 720.00 |

`WHERE` first kept only the rows from 2025-03-02 onwards. `GROUP BY` then totaled each store. Finally, `HAVING` removed store 999, whose total (120.00) is not above 500.

> ⚠️ **Common mistake:** Writing `WHERE SUM(amount) > 500`. It fails, because `WHERE` runs before the groups exist. Aggregates in a filter belong in `HAVING`. Also, filter rows in `WHERE` whenever you can: fewer rows to group means a faster query.

## 6. The logical order of a query

You write `SELECT` first, but the database **logically** runs the clauses in a different order. The diagram shows that order.

```mermaid
flowchart LR
    A["FROM"] --> B["JOIN"]
    B --> C["WHERE"]
    C --> D["GROUP BY"]
    D --> E["HAVING"]
    E --> F["SELECT"]
    F --> G["DISTINCT"]
    G --> H["ORDER BY"]
    H --> I["LIMIT"]
```

This order explains many errors and rules:

- `WHERE` cannot use an alias from `SELECT`, because `SELECT` has not run yet.
- `WHERE` cannot use aggregates, because the groups do not exist yet; `HAVING` can.
- `ORDER BY` **can** use a `SELECT` alias, because it runs after `SELECT`.
- `LIMIT` runs last, so it cuts the final, sorted result.

The optimizer may physically do the work in a smarter order, but the result is always as if it followed these steps.

> 🎯 **Interview tip:** "What is the order of execution of a SQL query?" is a very common question. Say the nine steps, then give one consequence: "That is why I cannot use a SELECT alias in WHERE."

## 7. Conditional aggregation

Put a `CASE WHEN` inside an aggregate to total only the rows you choose. This is called **conditional aggregation**. It can turn rows into columns (a **pivot**) or count problem rows per group.

```sql
SELECT
    store_id,
    SUM(CASE WHEN sale_date = '2025-03-01' THEN amount ELSE 0 END) AS day_1,
    SUM(CASE WHEN sale_date = '2025-03-02' THEN amount ELSE 0 END) AS day_2,
    SUM(CASE WHEN sale_date = '2025-03-03' THEN amount ELSE 0 END) AS day_3,
    SUM(CASE WHEN qty IS NULL THEN 1 ELSE 0 END)                   AS missing_qty_rows
FROM sales
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | day_1 | day_2 | day_3 | missing_qty_rows |
|---|---|---|---|---|
| 101 | 800.00 | 720.00 | 0.00 | 1 |
| 102 | 480.00 | 360.00 | 540.00 | 0 |
| 103 | 700.00 | 1080.00 | 350.00 | 0 |
| 999 | 0.00 | 0.00 | 120.00 | 0 |

One pass over the table gives a store-by-day grid and a data quality count. Store 101's only row on 2025-03-03 is the one with missing values, so its day 3 total is 0.00. Store 103's day 2 shows 1,080.00 because of the duplicate.

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

Aggregation is the heart of reporting: totals per store, per day, per category. Your validation scripts also rely on it. A row-count check is a `COUNT(*)`, a null-key check is `COUNT(*) - COUNT(col)`, and a total reconciliation compares two `SUM`s. Conditional aggregation lets one query compute many checks at once. Validation queries are covered in [Data validation and data quality](../05_Data_Engineering_Concepts/06_Data_Validation_And_Data_Quality.md).

## Quick recap

- Aggregates turn many rows into one value; `GROUP BY` gives one value per group.
- `COUNT(*)` counts rows; `COUNT(col)` skips NULLs; all other aggregates skip NULLs too.
- Every selected column must be grouped or aggregated.
- `WHERE` filters rows before grouping; `HAVING` filters groups after it.
- Logical order: FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.
- `SUM(CASE WHEN ... THEN ... ELSE 0 END)` totals or counts only chosen rows.
- Duplicates inflate totals: remove them before aggregating.

## Check yourself

**1. On the raw sales table, `COUNT(*)` is 12 but `COUNT(qty)` is 11. Why?**

<details>
<summary>Show answer</summary>

`COUNT(*)` counts every row. `COUNT(qty)` counts only rows where qty is not NULL, and sale_id 8 has a NULL qty.

</details>

**2. What is wrong with this query, and how do you fix it?**

```sql
SELECT store_id, SUM(amount) AS total_amount
FROM sales
WHERE SUM(amount) > 1000
GROUP BY store_id;
```

<details>
<summary>Show answer</summary>

`WHERE` runs before grouping, so it cannot use `SUM`. Move the condition to `HAVING`: `GROUP BY store_id HAVING SUM(amount) > 1000`.

</details>

**3. Why can `ORDER BY` use a column alias from `SELECT`, but `WHERE` cannot?**

<details>
<summary>Show answer</summary>

In the logical order, `WHERE` runs before `SELECT`, so the alias does not exist yet. `ORDER BY` runs after `SELECT`, so the alias is available.

</details>

**4. Write a query that counts, per store, how many sales lines are above 500.**

<details>
<summary>Show answer</summary>

```sql
SELECT
    store_id,
    SUM(CASE WHEN amount > 500 THEN 1 ELSE 0 END) AS big_sales
FROM sales
GROUP BY store_id;
```

</details>

**5. Store 103's raw total is 2,130.00, but its clean total is 1,590.00. What causes the difference?**

<details>
<summary>Show answer</summary>

The duplicate row of sale_id 7 (540.00) is counted twice in the raw data. 2,130.00 − 540.00 = 1,590.00.

</details>

---
⬅️ Previous: [Tables, data types and first queries](01_Tables_Data_Types_And_First_Queries.md) · 🏠 [Group home](README.md) · ➡️ Next: [Joins](03_Joins.md)
