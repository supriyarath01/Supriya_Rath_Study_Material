# Joins

> **Group:** 03 · SQL and MySQL · **Lesson 3 of 8** · **Study time:** about 40 minutes
>
> **You will learn:**
> - how INNER, LEFT, RIGHT, FULL OUTER, CROSS and SELF joins work, with results you can check
> - how to write a FULL OUTER JOIN in MySQL, which does not have one
> - how anti joins and semi joins find orphan rows and matching rows
> - two classic traps: row explosion from duplicate keys, and a filter in `ON` vs `WHERE`
> - how to combine joins with aggregation

## 1. The big picture, in plain words

In a relational database, each fact is stored once, in its own table. Sales rows hold only a `store_id`; the store's name and region live in `stores`. To answer "sales by region", you must combine the two tables. A **join** combines rows from two tables by matching a **key**: a column, like `store_id`, that appears in both.

> 💡 **Analogy:** A school has two lists. One has roll numbers and marks; the other has roll numbers and names. To print a mark sheet with names, you match the roll numbers. That matching is a join.

The join condition goes after `ON`. Every example uses short table aliases: `s` for sales, `st` for stores, `p` for products, `i` for inventory and `f` for forecast.

## 2. INNER JOIN: only the matches

An **INNER JOIN** keeps only the rows that have a match in **both** tables. Writing just `JOIN` means the same thing.

```sql
SELECT
    s.sale_id,
    s.store_id,
    st.store_name,
    st.region
FROM sales AS s
INNER JOIN stores AS st
    ON st.store_id = s.store_id
WHERE s.sale_date = '2025-03-03'
ORDER BY s.sale_id;
```

**Output:**

| sale_id | store_id | store_name | region |
|---|---|---|---|
| 8 | 101 | Downtown | West |
| 9 | 102 | Lakeside | West |
| 10 | 103 | Riverside | East |

There were 4 sales on 2025-03-03, but only 3 came back. Sale 11 belongs to store 999, which has no row in `stores`, so the inner join silently dropped it. Over the whole table, the join returns 11 of the 12 sales rows.

## 3. LEFT JOIN and RIGHT JOIN: keep one side complete

A **LEFT JOIN** keeps **every** row of the left table (the one after `FROM`). Where there is no match, the right table's columns are NULL.

```sql
SELECT
    s.sale_id,
    s.store_id,
    st.store_name,
    st.region
FROM sales AS s
LEFT JOIN stores AS st
    ON st.store_id = s.store_id
WHERE s.sale_date = '2025-03-03'
ORDER BY s.sale_id;
```

**Output:**

| sale_id | store_id | store_name | region |
|---|---|---|---|
| 8 | 101 | Downtown | West |
| 9 | 102 | Lakeside | West |
| 10 | 103 | Riverside | East |
| 11 | 999 | NULL | NULL |

Now sale 11 is kept, and its missing store shows up as NULLs. A **RIGHT JOIN** is the mirror image: it keeps every row of the right table. `sales LEFT JOIN stores` and `stores RIGHT JOIN sales` give the same rows. Most people write LEFT JOINs only, because they read more naturally.

> 📌 **Remember:** An INNER JOIN can hide bad data, because unmatched rows simply disappear. When you are not sure every key matches, use a LEFT JOIN first and count the NULLs.

## 4. FULL OUTER JOIN, and how to write it in MySQL

A **FULL OUTER JOIN** keeps every row from **both** tables, matched where possible. Let's compare what sold on 2025-03-03 with the stock list of the same day:

```sql
SELECT
    COALESCE(s.store_id, i.store_id) AS store_id,
    COALESCE(s.sku_id, i.sku_id)     AS sku_id,
    s.sale_id,
    i.on_hand_qty
FROM (SELECT * FROM sales WHERE sale_date = '2025-03-03') AS s
FULL OUTER JOIN inventory AS i
    ON i.store_id = s.store_id
   AND i.sku_id = s.sku_id
ORDER BY store_id, sku_id;
```

The part in brackets is a **derived table**: a small query used as a table. Here it keeps only that day's sales. You will learn it properly in the next lesson.

**MySQL has no FULL OUTER JOIN.** You build it from two parts: a LEFT JOIN for all left rows, plus the right rows that had no match, glued together with `UNION ALL`:

```sql
SELECT s.store_id, s.sku_id, s.sale_id, i.on_hand_qty
FROM (SELECT * FROM sales WHERE sale_date = '2025-03-03') AS s
LEFT JOIN inventory AS i
    ON i.store_id = s.store_id
   AND i.sku_id = s.sku_id
UNION ALL
SELECT i.store_id, i.sku_id, s.sale_id, i.on_hand_qty
FROM (SELECT * FROM sales WHERE sale_date = '2025-03-03') AS s
RIGHT JOIN inventory AS i
    ON i.store_id = s.store_id
   AND i.sku_id = s.sku_id
WHERE s.sale_id IS NULL
ORDER BY store_id, sku_id;
```

Both queries return the same rows.

**Output:**

| store_id | sku_id | sale_id | on_hand_qty |
|---|---|---|---|
| 101 | SKU001 | NULL | 25 |
| 101 | SKU002 | 8 | 4 |
| 102 | SKU001 | 9 | 30 |
| 102 | SKU003 | NULL | 0 |
| 103 | SKU004 | 10 | 12 |
| 103 | SKU005 | NULL | 6 |
| 999 | SKU001 | 11 | NULL |

Three items were in stock but did not sell that day (`sale_id` is NULL). One sale has no stock row at all (`on_hand_qty` is NULL): the orphan store 999. `WHERE s.sale_id IS NULL` in the second part keeps only the unmatched inventory rows, so matched rows are not counted twice.

## 5. Choosing the right join

| Join | Keeps | Typical use |
|---|---|---|
| `INNER JOIN` | Only rows that match in both tables | Enrich clean rows with names, categories, regions |
| `LEFT JOIN` | All left rows, plus matches (else NULL) | Keep every fact row; find missing lookups |
| `RIGHT JOIN` | All right rows, plus matches | Same as LEFT with the tables swapped |
| `FULL OUTER JOIN` | All rows from both tables | Compare two lists, reconcile two systems |
| `CROSS JOIN` | Every combination of rows | Build a complete grid, like every store × every date |

The diagram shows how to pick one.

```mermaid
flowchart TD
    A["Do you need rows<br/>that have no match?"] -->|"no"| B["INNER JOIN"]
    A -->|"yes, from one table"| C["LEFT JOIN"]
    A -->|"yes, from both tables"| D["FULL OUTER JOIN"]
    A -->|"only the unmatched rows"| E["Anti join<br/>LEFT JOIN plus IS NULL<br/>or NOT EXISTS"]
```

## 6. CROSS JOIN and SELF JOIN

A **CROSS JOIN** pairs every row of one table with every row of the other. 3 stores × 5 products gives 15 pairs:

```sql
SELECT COUNT(*) AS store_product_pairs
FROM stores
CROSS JOIN products;
```

**Output:**

| store_product_pairs |
|---|
| 15 |

It sounds useless, but it builds a complete grid. A grid of every store × every date, LEFT JOINed to the sales, shows which store sent no data on which day. You will build that check in the next lesson.

A **SELF JOIN** joins a table to itself, using two aliases. Here we find pairs of stores in the same region:

```sql
SELECT
    a.store_name AS store,
    b.store_name AS same_region_store,
    a.region
FROM stores AS a
JOIN stores AS b
    ON a.region = b.region
   AND a.store_id < b.store_id;
```

**Output:**

| store | same_region_store | region |
|---|---|---|
| Downtown | Lakeside | West |

`a.store_id < b.store_id` stops a store from pairing with itself and stops each pair from appearing twice. The classic self-join question, "employees who earn more than their manager", is in the [SQL practice problems](09_SQL_Practice_Problems.md).

## 7. Joining on several columns

Some tables need more than one column to match. Inventory and forecast both have one row per store and SKU, so the join uses both columns:

```sql
SELECT
    i.store_id,
    i.sku_id,
    i.on_hand_qty,
    f.forecast_qty
FROM inventory AS i
JOIN forecast AS f
    ON f.store_id = i.store_id
   AND f.sku_id = i.sku_id
ORDER BY i.store_id, i.sku_id;
```

**Output:**

| store_id | sku_id | on_hand_qty | forecast_qty |
|---|---|---|---|
| 101 | SKU001 | 25 | 11.276543219876 |
| 101 | SKU002 | 4 | 4.999999999999 |
| 102 | SKU001 | 30 | 8.660254037844 |
| 102 | SKU003 | 0 | 4.333333333333 |
| 103 | SKU004 | 12 | 1.666666666667 |
| 103 | SKU005 | 6 | 3.005000000001 |

If you joined on `sku_id` alone, store 101's SKU001 stock would also match store 102's SKU001 forecast. Always join on the full key.

## 8. Anti join and semi join

An **anti join** returns rows from one table that have **no** match in the other. It is how you find orphans. There are two common ways to write it:

```sql
SELECT s.sale_id, s.store_id
FROM sales AS s
LEFT JOIN stores AS st
    ON st.store_id = s.store_id
WHERE st.store_id IS NULL;
```

```sql
SELECT s.sale_id, s.store_id
FROM sales AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM stores AS st
    WHERE st.store_id = s.store_id
);
```

Both queries return the same row.

**Output:**

| sale_id | store_id |
|---|---|
| 11 | 999 |

**`NOT EXISTS (subquery)`** is true when the subquery returns no rows. `SELECT 1` is a convention: the database only checks *whether* a row exists, not what it contains.

A **semi join** returns rows from one table that **have** a match, but returns each row only once, however many matches it has. Compare an inner join with `EXISTS` for "stores with at least one sale of 600 or more":

```sql
SELECT st.store_id, st.store_name
FROM stores AS st
JOIN sales AS s
    ON s.store_id = st.store_id
WHERE s.amount >= 600
ORDER BY st.store_id;
```

**Output:**

| store_id | store_name |
|---|---|
| 101 | Downtown |
| 101 | Downtown |
| 103 | Riverside |

```sql
SELECT st.store_id, st.store_name
FROM stores AS st
WHERE EXISTS (
    SELECT 1
    FROM sales AS s
    WHERE s.store_id = st.store_id
      AND s.amount >= 600
)
ORDER BY st.store_id;
```

**Output:**

| store_id | store_name |
|---|---|
| 101 | Downtown |
| 103 | Riverside |

Store 101 has two such sales (600.00 and 720.00), so the inner join repeats it. `EXISTS` answers the yes-or-no question and returns each store once.

> 🎯 **Interview tip:** "How do you find records in table A that are not in table B?" is asked in almost every SQL round. Give both answers, `LEFT JOIN ... WHERE b.key IS NULL` and `NOT EXISTS`, and add that `NOT IN` is risky when the subquery can return NULL (next lesson).

## 9. Two classic join traps

### Trap 1: row explosion from duplicate keys

A join returns one row for **every matching pair**. If a key appears twice on one side, each match is doubled. Here are the sales of 2025-03-02 joined to inventory:

```sql
SELECT
    s.sale_id,
    s.store_id,
    s.sku_id,
    s.amount,
    i.on_hand_qty
FROM sales AS s
JOIN inventory AS i
    ON i.store_id = s.store_id
   AND i.sku_id = s.sku_id
WHERE s.sale_date = '2025-03-02'
ORDER BY s.sale_id;
```

**Output:**

| sale_id | store_id | sku_id | amount | on_hand_qty |
|---|---|---|---|---|
| 5 | 101 | SKU001 | 720.00 | 25 |
| 6 | 102 | SKU003 | 360.00 | 0 |
| 7 | 103 | SKU005 | 540.00 | 6 |
| 7 | 103 | SKU005 | 540.00 | 6 |

The duplicate sale row matched the same inventory row twice. If you now total `on_hand_qty`, you get 37 instead of the true 31 (25 + 0 + 6), and store 103's amount doubles too. On real data, one duplicated key can silently inflate a report. Before a join, check that the key is unique on the side where it should be, and remove duplicates first.

### Trap 2: a filter in ON vs in WHERE with a LEFT JOIN

We want **every store**, with its sales above 600 if it has any. Version A puts the filter in `ON`:

```sql
SELECT st.store_id, s.sale_id, s.amount
FROM stores AS st
LEFT JOIN sales AS s
    ON s.store_id = st.store_id
   AND s.amount > 600
ORDER BY st.store_id;
```

**Output:**

| store_id | sale_id | amount |
|---|---|---|
| 101 | 5 | 720.00 |
| 102 | NULL | NULL |
| 103 | 4 | 700.00 |

Version B puts the same filter in `WHERE`:

```sql
SELECT st.store_id, s.sale_id, s.amount
FROM stores AS st
LEFT JOIN sales AS s
    ON s.store_id = st.store_id
WHERE s.amount > 600
ORDER BY st.store_id;
```

**Output:**

| store_id | sale_id | amount |
|---|---|---|
| 101 | 5 | 720.00 |
| 103 | 4 | 700.00 |

Store 102 vanished. The LEFT JOIN did keep it, with NULL sales columns. But `WHERE` runs after the join, and `NULL > 600` is not true, so the row was removed. The LEFT JOIN quietly became an INNER JOIN.

> ⚠️ **Common mistake:** Filtering the right-hand table of a LEFT JOIN in `WHERE`. Conditions on the right table belong in `ON` when you want to keep unmatched left rows. Conditions on the left table belong in `WHERE`.

## 10. Joins with aggregation

Joins and `GROUP BY` work together: join first to get the columns you need, then group. Here is the stock value per region, using three tables:

```sql
SELECT
    st.region,
    SUM(i.on_hand_qty * p.unit_price) AS stock_value
FROM inventory AS i
JOIN stores AS st
    ON st.store_id = i.store_id
JOIN products AS p
    ON p.sku_id = i.sku_id
GROUP BY st.region
ORDER BY stock_value DESC;
```

**Output:**

| region | stock_value |
|---|---|
| East | 5280.00 |
| West | 3460.00 |

Each inventory row gets its region from `stores` and its price from `products`, and then the rows are grouped by region. Store 103 holds 12 bags of rice at 350.00 each, which is why East is higher.

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Built an automated PySpark batch pipeline ... with cleansing, deduplication, and business-rule transformations" and "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery"

Your pipeline joins every sales row to the store and product master data to add region and category. A referential check in your validation scripts, "every sale belongs to a known store", is an anti join. And the row-explosion trap is one reason your pipeline removes duplicates before joining. Spark uses the same join types; you will see them in [DataFrame transformations](../06_Apache_Spark_and_PySpark/04_DataFrame_Transformations.md).

## Quick recap

- A join matches rows from two tables on a key in the `ON` clause.
- INNER keeps only matches; LEFT keeps all left rows; FULL OUTER keeps all rows from both sides.
- MySQL has no FULL OUTER JOIN: use LEFT JOIN `UNION ALL` the unmatched rows of a RIGHT JOIN.
- CROSS JOIN builds every combination; SELF JOIN joins a table to itself with two aliases.
- Join on the full key, for example both `store_id` and `sku_id`.
- Anti join (`LEFT JOIN ... IS NULL` or `NOT EXISTS`) finds orphans; semi join (`EXISTS`) returns each matching row once.
- Duplicate keys multiply rows after a join; dedupe first.
- With a LEFT JOIN, filters on the right table go in `ON`, not `WHERE`.

## Check yourself

**1. An INNER JOIN of `sales` with `stores` returns 11 rows, but `sales` has 12. Which row is missing, and why?**

<details>
<summary>Show answer</summary>

Sale 11, from store 999. Store 999 has no row in `stores`, so an inner join has nothing to match it with and drops it.

</details>

**2. How do you write a FULL OUTER JOIN in MySQL?**

<details>
<summary>Show answer</summary>

Take a LEFT JOIN for all left rows, then `UNION ALL` a RIGHT JOIN filtered with `WHERE left_key IS NULL`, so you only add the right rows that had no match.

</details>

**3. Write a query that lists products that never appear in `sales`.**

<details>
<summary>Show answer</summary>

```sql
SELECT p.sku_id, p.product_name
FROM products AS p
WHERE NOT EXISTS (
    SELECT 1
    FROM sales AS s
    WHERE s.sku_id = p.sku_id
);
```

On the practice data it returns no rows, because all 5 products were sold at least once.

</details>

**4. You LEFT JOIN `stores` to `sales` and add `WHERE s.amount > 600`. Store 102 disappears. Why, and how do you fix it?**

<details>
<summary>Show answer</summary>

`WHERE` runs after the join. Store 102's sales columns are NULL, and `NULL > 600` is not true, so `WHERE` removes the row. Move the condition into `ON` to keep every store.

</details>

**5. After joining sales to inventory, the total stock looks too high. What is the likely cause?**

<details>
<summary>Show answer</summary>

Row explosion. An inventory row matched several sales rows (for example, a duplicated sale or several sales of the same item), so its stock was counted more than once. Check key uniqueness and dedupe or aggregate before joining.

</details>

---
⬅️ Previous: [Aggregations and GROUP BY](02_Aggregations_And_Group_By.md) · 🏠 [Group home](README.md) · ➡️ Next: [Subqueries, CTEs and set operations](04_Subqueries_CTEs_And_Set_Operations.md)
