# Subqueries, CTEs and Set Operations

> **Group:** 03 · SQL and MySQL · **Lesson 4 of 8** · **Study time:** about 30 minutes
>
> **You will learn:**
> - how to use subqueries in `WHERE`, `FROM` and `SELECT`, including correlated subqueries
> - when to use `IN` or `EXISTS`, and why `NOT IN` breaks when NULLs appear
> - how CTEs (`WITH`) turn a long query into readable steps, and how a recursive CTE builds a date series
> - how `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT` combine results
> - how views and temporary tables save a query for reuse; you will create the `clean_sales` view used in later lessons

## 1. The big picture, in plain words

Some questions need an answer to a smaller question first. "Which products cost more than the average?" needs the average before it can compare. SQL lets you put a query inside another query. The inner one is a **subquery**.

When a query has many steps, nesting gets hard to read. A **CTE** (Common Table Expression) lets you name each step and write the steps in order, top to bottom.

> 💡 **Analogy:** A subquery is like asking a colleague a quick question in the middle of your work ("What is the average price?") and using the answer straight away. A CTE is like writing your plan on a whiteboard first: step 1 remove duplicates, step 2 drop bad rows, step 3 total per store.

## 2. Subqueries in WHERE, FROM and SELECT

**In `WHERE`:** compare each row with a value computed by a subquery.

```sql
SELECT sku_id, product_name, unit_price
FROM products
WHERE unit_price > (SELECT AVG(unit_price) FROM products)
ORDER BY unit_price DESC;
```

**Output:**

| sku_id | product_name | unit_price |
|---|---|---|
| SKU004 | Rice 5kg | 350.00 |
| SKU005 | Apples 1kg | 180.00 |

The subquery returns one value, the average price (144.00). A subquery that returns exactly one value is called a **scalar subquery**.

**In `FROM`:** use a subquery's result as a table. This is a **derived table**, and it needs an alias.

```sql
SELECT store_id, total_on_hand
FROM (
    SELECT store_id, SUM(on_hand_qty) AS total_on_hand
    FROM inventory
    GROUP BY store_id
) AS store_stock
WHERE total_on_hand > 20
ORDER BY store_id;
```

**Output:**

| store_id | total_on_hand |
|---|---|
| 101 | 29 |
| 102 | 30 |

**In `SELECT`:** add a computed value to every row.

```sql
SELECT
    store_id,
    SUM(on_hand_qty)                          AS store_stock,
    (SELECT SUM(on_hand_qty) FROM inventory)  AS chain_stock
FROM inventory
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | store_stock | chain_stock |
|---|---|---|
| 101 | 29 | 77 |
| 102 | 30 | 77 |
| 103 | 18 | 77 |

## 3. Correlated subqueries

A **correlated subquery** refers to a column of the outer query, so it runs once for each outer row. Here it finds the largest sale of each row's own store:

```sql
SELECT s.store_id, s.sale_id, s.amount
FROM sales AS s
WHERE s.amount = (
    SELECT MAX(s2.amount)
    FROM sales AS s2
    WHERE s2.store_id = s.store_id
)
ORDER BY s.store_id;
```

**Output:**

| store_id | sale_id | amount |
|---|---|---|
| 101 | 5 | 720.00 |
| 102 | 9 | 540.00 |
| 103 | 4 | 700.00 |
| 999 | 11 | 120.00 |

`s2.store_id = s.store_id` is the link to the outer row. Correlated subqueries are easy to read but can be slow on big tables, because the inner query runs again and again. Window functions, in the next lesson, often do the same job faster.

## 4. IN vs EXISTS

Both find rows that have a match somewhere else. These two queries return the same 6 Dairy sales:

```sql
SELECT sale_id, store_id, sku_id
FROM sales
WHERE sku_id IN (
    SELECT sku_id
    FROM products
    WHERE category = 'Dairy'
)
ORDER BY sale_id;
```

```sql
SELECT s.sale_id, s.store_id, s.sku_id
FROM sales AS s
WHERE EXISTS (
    SELECT 1
    FROM products AS p
    WHERE p.sku_id = s.sku_id
      AND p.category = 'Dairy'
)
ORDER BY s.sale_id;
```

**Output:**

| sale_id | store_id | sku_id |
|---|---|---|
| 1 | 101 | SKU001 |
| 3 | 102 | SKU001 |
| 5 | 101 | SKU001 |
| 6 | 102 | SKU003 |
| 9 | 102 | SKU001 |
| 11 | 999 | SKU001 |

- **`IN`** builds a list of values and checks membership. It reads naturally for a short list or a simple subquery.
- **`EXISTS`** checks, row by row, whether at least one matching row exists, and stops at the first match. It is the safer choice for "not in" questions, as the next section shows.

Modern optimizers often run `IN` and `EXISTS` the same way, so choose the one that is clearer, and check the plan when speed matters.

## 5. The NOT IN + NULL trap

Question: "Which sales on 2025-03-01 had a quantity that store 101 never sold?" Store 101 sold quantities 10, 5 and 12, plus one NULL (sale_id 8). The answer should be sale 3 (qty 8) and sale 4 (qty 2).

```sql
SELECT sale_id, qty
FROM sales
WHERE sale_date = '2025-03-01'
  AND qty NOT IN (SELECT qty FROM sales WHERE store_id = 101);
```

**Output:**

| sale_id | qty |
|---|---|

No rows at all, and no error. Here is why. `8 NOT IN (10, 5, 12, NULL)` means `8 <> 10 AND 8 <> 5 AND 8 <> 12 AND 8 <> NULL`. The last test is *unknown*, so the whole condition can never be true. One NULL in the subquery silently empties the result.

The fix is `NOT EXISTS`, which is not affected by NULLs:

```sql
SELECT s.sale_id, s.qty
FROM sales AS s
WHERE s.sale_date = '2025-03-01'
  AND NOT EXISTS (
      SELECT 1
      FROM sales AS s101
      WHERE s101.store_id = 101
        AND s101.qty = s.qty
  )
ORDER BY s.sale_id;
```

**Output:**

| sale_id | qty |
|---|---|
| 3 | 8 |
| 4 | 2 |

Adding `AND qty IS NOT NULL` inside the `NOT IN` subquery also works, but `NOT EXISTS` protects you even when you forget.

> ⚠️ **Common mistake:** Using `NOT IN (subquery)` on a column that can be NULL. Prefer `NOT EXISTS` or a `LEFT JOIN ... IS NULL` anti join.

## 6. CTEs: a query in readable steps

A **CTE** starts with `WITH name AS (...)`. Each later step can use the earlier ones, like temporary named tables that live only for this one query. Here are the three standard cleaning rules, written as steps:

```sql
WITH dedup AS (
    SELECT DISTINCT sale_id, sale_date, store_id, sku_id, qty, amount
    FROM sales
),
valid AS (
    SELECT d.*
    FROM dedup AS d
    JOIN stores AS st
        ON st.store_id = d.store_id
    WHERE d.qty IS NOT NULL
      AND d.amount IS NOT NULL
),
store_totals AS (
    SELECT
        store_id,
        COUNT(*)     AS clean_rows,
        SUM(amount)  AS total_amount
    FROM valid
    GROUP BY store_id
)
SELECT store_id, clean_rows, total_amount
FROM store_totals
ORDER BY store_id;
```

**Output:**

| store_id | clean_rows | total_amount |
|---|---|---|
| 101 | 3 | 1520.00 |
| 102 | 3 | 1380.00 |
| 103 | 3 | 1590.00 |

These are the clean numbers: store 103 is back to 1,590.00. `dedup` removed the exact duplicate. In `valid`, the inner join to `stores` dropped store 999, and the `WHERE` dropped the row with missing values. Each step can be tested on its own by selecting from it, which makes debugging easy.

> 🎯 **Interview tip:** If asked "CTE or subquery?", say: "They usually perform the same. I prefer CTEs for multi-step logic because each step has a name, reads top to bottom, and can be reused within the query."

## 7. Views: save the clean data

A **view** is a saved query with a name. It stores no data; each time you select from it, the database runs its query. Let's save the cleaning logic as a view. **Create it now: the next lessons use it.**

```sql
CREATE VIEW clean_sales AS
SELECT DISTINCT
    s.sale_id,
    s.sale_date,
    s.store_id,
    s.sku_id,
    s.qty,
    s.amount
FROM sales AS s
JOIN stores AS st
    ON st.store_id = s.store_id
WHERE s.qty IS NOT NULL
  AND s.amount IS NOT NULL;

SELECT COUNT(*) AS clean_rows, SUM(amount) AS clean_total
FROM clean_sales;
```

**Output:**

| clean_rows | clean_total |
|---|---|
| 9 | 4490.00 |

12 raw rows became 9 clean rows with a total of 4,490.00, matching the reference numbers. Views hide complex logic, give every report the same definition of "clean", and let you grant access to a view without exposing the raw table.

A **materialized view** stores the query's result physically and refreshes it, so reads are fast. MySQL does not have them; BigQuery does.

## 8. Recursive CTEs: generate a date series

A **recursive CTE** refers to itself. It has a starting row (the **anchor**) and a step that runs again and again until a condition stops it. A common use is a calendar of dates (MySQL syntax):

```sql
WITH RECURSIVE dates AS (
    SELECT CAST('2025-03-01' AS DATE) AS d          -- anchor: the first date
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY)              -- step: the next date
    FROM dates
    WHERE d < '2025-03-03'                          -- stop condition
)
SELECT d FROM dates;
```

**Output:**

| d |
|---|
| 2025-03-01 |
| 2025-03-02 |
| 2025-03-03 |

This query also runs in DuckDB. BigQuery has a ready-made function for date series, `GENERATE_DATE_ARRAY`.

Now a real check. Every store should have valid sales on every day. Cross join stores with dates to build the full grid, then anti join to the clean sales:

```sql
WITH RECURSIVE dates AS (
    SELECT CAST('2025-03-01' AS DATE) AS d
    UNION ALL
    SELECT DATE_ADD(d, INTERVAL 1 DAY)
    FROM dates
    WHERE d < '2025-03-03'
)
SELECT st.store_id, dt.d AS missing_date
FROM stores AS st
CROSS JOIN dates AS dt
LEFT JOIN clean_sales AS c
    ON c.store_id = st.store_id
   AND c.sale_date = dt.d
WHERE c.sale_id IS NULL
ORDER BY st.store_id, dt.d;
```

**Output:**

| store_id | missing_date |
|---|---|
| 101 | 2025-03-03 |

Store 101's only row on 2025-03-03 was the one with missing values, so the store has no valid sales that day. A daily pipeline should flag this for a person to check.

## 9. Set operations: UNION, INTERSECT, EXCEPT

**Set operations** stack the results of two queries. Both queries must return the same number of columns, with compatible types.

| Operation | Returns |
|---|---|
| `UNION` | All rows from both queries, duplicates removed |
| `UNION ALL` | All rows from both queries, duplicates kept (faster: no duplicate check) |
| `INTERSECT` | Rows that appear in both queries |
| `EXCEPT` | Rows in the first query that are not in the second |

```sql
SELECT store_id FROM stores
UNION
SELECT store_id FROM sales
ORDER BY store_id;
```

**Output:**

| store_id |
|---|
| 101 |
| 102 |
| 103 |
| 999 |

With `UNION ALL`, the same two queries return all 15 rows (3 stores + 12 sales). `EXCEPT` finds the orphan store in one line:

```sql
SELECT store_id FROM sales
EXCEPT
SELECT store_id FROM stores;
```

**Output:**

| store_id |
|---|
| 999 |

`INTERSECT` and `EXCEPT` exist in MySQL from version 8.0.31. BigQuery requires you to say `INTERSECT DISTINCT` and `EXCEPT DISTINCT`.

> 📌 **Remember:** Use `UNION ALL` unless you really need duplicates removed. `UNION` must compare every row to remove duplicates, which costs time on big data.

## 10. Temporary tables

A **temporary table** is a real table that exists only for your session and disappears when you disconnect. Use it to store an intermediate result that several later queries reuse.

```sql
CREATE TEMPORARY TABLE store_totals_tmp AS
SELECT store_id, SUM(amount) AS total_amount
FROM clean_sales
GROUP BY store_id;
```

| | CTE | View | Temporary table |
|---|---|---|---|
| Stores data? | No | No | Yes |
| Lives for | One query | Until dropped | Your session |
| Good for | Readable steps | Shared, reusable logic | Reusing a heavy result many times |

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery to verify that each pipeline's output was in line with business requirements, catching mismatches before the data was used downstream."

Validation scripts are built from exactly these pieces. CTEs organize the checks into named steps. `EXCEPT` and `NOT EXISTS` find keys present in one place but not the other. A date grid with an anti join answers "does every expected store have data for the date?". Your own scripts are explained in [Project: BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md).

## Quick recap

- A subquery is a query inside a query: in `WHERE` (compare), `FROM` (derived table) or `SELECT` (one value per row).
- A correlated subquery uses the outer row's columns and runs once per row.
- `IN` checks a list; `EXISTS` checks for any match; use `NOT EXISTS` instead of `NOT IN` when NULLs are possible.
- CTEs (`WITH`) name each step and read top to bottom; recursive CTEs generate series like dates.
- The `clean_sales` view holds the 9 clean rows (total 4,490.00) and is used in the next lessons.
- `UNION` removes duplicates, `UNION ALL` keeps them; `INTERSECT` and `EXCEPT` find common and missing rows.
- A temporary table stores a result for your session; a view stores only the query.

## Check yourself

**1. What is a correlated subquery, and why can it be slow?**

<details>
<summary>Show answer</summary>

A subquery that uses a column of the outer query, like `WHERE s2.store_id = s.store_id`. It runs once for every outer row, so on a big table it can run millions of times.

</details>

**2. Why does `qty NOT IN (SELECT qty FROM sales WHERE store_id = 101)` return no rows?**

<details>
<summary>Show answer</summary>

Store 101's quantities include a NULL. `x NOT IN (..., NULL)` includes the test `x <> NULL`, which is unknown, so the whole condition is never true. Use `NOT EXISTS`, or filter out NULLs inside the subquery.

</details>

**3. What is the difference between `UNION` and `UNION ALL`? Which is faster?**

<details>
<summary>Show answer</summary>

`UNION` removes duplicate rows; `UNION ALL` keeps them all. `UNION ALL` is faster because it skips the duplicate check.

</details>

**4. Write a query with `EXCEPT` that finds SKUs in `sales` that are missing from `products`.**

<details>
<summary>Show answer</summary>

```sql
SELECT sku_id FROM sales
EXCEPT
SELECT sku_id FROM products;
```

On the practice data it returns no rows: every sold SKU exists in `products`.

</details>

**5. What is the difference between a view and a temporary table?**

<details>
<summary>Show answer</summary>

A view stores only a query and runs it every time you use it; it lasts until it is dropped. A temporary table stores actual rows and disappears when your session ends.

</details>

---
⬅️ Previous: [Joins](03_Joins.md) · 🏠 [Group home](README.md) · ➡️ Next: [Window functions](05_Window_Functions.md)
