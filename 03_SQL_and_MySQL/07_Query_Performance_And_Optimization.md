# Query Performance and Optimization

> **Group:** 03 · SQL and MySQL · **Lesson 7 of 8** · **Study time:** about 30 minutes
>
> **You will learn:**
> - how a database runs a query: parse, optimize, execute
> - how to read MySQL's `EXPLAIN` output (`type`, `key`, `rows`)
> - what makes a filter "sargable", and how composite and covering indexes help
> - practical rules for faster SQL: no `SELECT *`, filter early, keyset pagination, summary tables
> - why BigQuery has no indexes, and what it uses instead

## 1. The big picture, in plain words

Two queries can return the same answer, yet one finishes in a second and the other takes ten minutes. The difference is how much data the database must read and move. **Query optimization** means writing queries, and designing tables, so the database reads as little as possible.

On a 12-row table, everything is fast. On the 4 million sales rows your pipeline handles each day, a careless query can slow the whole daily load or make reports late.

> 💡 **Analogy:** An index is like the index at the back of a book. To find "safety stock", you jump straight to page 214 instead of reading every page. A query without a useful index has to read every page.

## 2. How a database runs a query

The diagram shows the three steps every SQL query goes through.

```mermaid
flowchart LR
    A["SQL text"] --> B["Parse<br/>check syntax and names"]
    B --> C["Optimize<br/>choose the cheapest plan"]
    C --> D["Execute<br/>read rows, join, sort"]
    D --> E["Result"]
```

- **Parse:** the database checks the grammar and that every table and column exists.
- **Optimize:** the **optimizer** considers several ways to run the query (which index, which join order, which join method) and estimates the cost of each, using **statistics** about the tables, such as row counts. It picks the cheapest **execution plan**.
- **Execute:** the plan runs and produces the result.

You cannot control the optimizer directly, but you can help it: give it useful indexes and write filters it can use.

## 3. Indexes in practice

An **index** is a separate, sorted structure that points to rows, so the database can find matching rows without scanning the whole table. How it works inside (the B-tree) is explained in [Normalization, transactions and indexing](../04_DBMS_and_Operating_Systems/02_Normalization_Transactions_And_Indexing.md). Here is how you use it:

```sql
CREATE INDEX idx_sales_store_date ON sales (store_id, sale_date);
```

Indexes speed up `WHERE` filters, `JOIN` conditions and `ORDER BY` on the indexed columns. But every index has a cost: each `INSERT`, `UPDATE` and `DELETE` must also update it, and it takes disk space. Index the columns your important queries filter and join on, not every column.

## 4. Reading EXPLAIN in MySQL

**`EXPLAIN`** shows the plan the optimizer chose, without running the query.

```sql
EXPLAIN
SELECT sale_id, amount
FROM sales
WHERE store_id = 101
  AND sale_date = '2025-03-01';
```

Before the index exists:

**Example output (yours may look slightly different; some columns are hidden):**

| id | select_type | table | type | possible_keys | key | rows | Extra |
|---|---|---|---|---|---|---|---|
| 1 | SIMPLE | sales | ALL | NULL | NULL | 12 | Using where |

After `CREATE INDEX idx_sales_store_date`:

**Example output (yours may look slightly different; some columns are hidden):**

| id | select_type | table | type | possible_keys | key | rows | Extra |
|---|---|---|---|---|---|---|---|
| 1 | SIMPLE | sales | ref | idx_sales_store_date | idx_sales_store_date | 2 | NULL |

Read three columns first:

| Column | Meaning | Good sign | Bad sign |
|---|---|---|---|
| `type` | How rows are accessed | `const`, `eq_ref`, `ref`, `range` | `ALL` = full table scan |
| `key` | The index actually used | An index name | `NULL` = no index used |
| `rows` | Estimated rows to examine | Close to the rows you need | Close to the whole table |

`Extra` adds hints: `Using index` (good, see section 6), `Using filesort` (an extra sort step) and `Using temporary` (a temporary table, common with `GROUP BY`). On a tiny table, MySQL may still choose a full scan because it is cheap; the index pays off on big tables. **`EXPLAIN ANALYZE`** (MySQL 8.0.18 and later) actually runs the query and shows real times and row counts.

> 🎯 **Interview tip:** If asked "How do you find out why a query is slow?", answer: "I run EXPLAIN and look at type, key and rows. A full scan (`type = ALL`) on a big table with `key = NULL` tells me an index is missing or not usable. Then I fix the filter or add an index, and compare again."

## 5. Sargable filters

A filter is **sargable** (from "Search ARGument ABLE") when the database can use an index for it. The rule: **keep the indexed column alone on one side of the comparison.** If you wrap the column in a function or calculation, the database must compute it for every row, so the index is useless.

| Non-sargable (slow) | Sargable (fast) |
|---|---|
| `WHERE YEAR(sale_date) = 2025` | `WHERE sale_date >= '2025-01-01' AND sale_date < '2026-01-01'` |
| `WHERE DATE_FORMAT(sale_date, '%Y-%m') = '2025-03'` | `WHERE sale_date >= '2025-03-01' AND sale_date < '2025-04-01'` |
| `WHERE amount * 2 > 1000` | `WHERE amount > 500` |
| `WHERE sku_id LIKE '%001'` | `WHERE sku_id LIKE 'SKU0%'` (a fixed start can use the index) |
| `WHERE store_id = '101'` on an `INT` column | `WHERE store_id = 101` (no hidden type conversion) |

> ⚠️ **Common mistake:** Writing `WHERE DATE(created_at) = '2025-03-01'` on a `DATETIME` column. It reads well but cannot use the index. Use a half-open range instead: `created_at >= '2025-03-01' AND created_at < '2025-03-02'`.

## 6. Composite and covering indexes

A **composite index** covers several columns, in a fixed order. Like a phone book sorted by last name and then first name, it helps only when you search from the **left**. This is the **leftmost-prefix rule**. For the index on `(store_id, sale_date)`:

| Filter | Uses the index? |
|---|---|
| `WHERE store_id = 101` | Yes: the leftmost column |
| `WHERE store_id = 101 AND sale_date = '2025-03-01'` | Yes: both columns |
| `WHERE store_id = 101 ORDER BY sale_date` | Yes, and it also avoids a separate sort |
| `WHERE sale_date = '2025-03-01'` | Usually not: the leftmost column is missing |

So put the column you filter on most, usually with `=`, first. If many queries filter by date alone, they need their own index starting with `sale_date`.

A **covering index** contains every column a query needs, so the database answers from the index alone and never reads the table rows. `EXPLAIN` then shows `Using index` in `Extra`. For example, an index on `(store_id, sale_date, amount)` covers `SELECT sale_date, amount FROM sales WHERE store_id = 101`.

## 7. Rules for faster SQL

1. **Avoid `SELECT *`.** Name only the columns you need. Less data is read and sent, and covering indexes become possible. In BigQuery, this directly lowers the bytes you pay for.
2. **Filter early.** Put filters in `WHERE` (not `HAVING`) and filter before joins and aggregations, for example in a CTE. Fewer rows flow into the expensive steps.
3. **No functions on indexed columns** in `WHERE` and `JOIN` (section 5).
4. **Prefer `EXISTS` / `NOT EXISTS`** for "has a match" questions on big tables. They stop at the first match and are safe with NULLs.
5. **Use `UNION ALL`** instead of `UNION` when duplicates are impossible or allowed.
6. **Aggregate before joining** when you can. Joining 300 store totals is far cheaper than joining 4 million sales rows.
7. **Use keyset pagination** for large lists instead of a big `OFFSET`:

```sql
-- OFFSET: the database reads and throws away 100,000 rows first
SELECT sale_id, amount
FROM sales
ORDER BY sale_id
LIMIT 100 OFFSET 100000;

-- Keyset: continue after the last sale_id of the previous page (here 100100)
SELECT sale_id, amount
FROM sales
WHERE sale_id > 100100
ORDER BY sale_id
LIMIT 100;
```

The keyset version uses the index on `sale_id` to jump straight to the next page, so page 1,000 is as fast as page 1.

## 8. Summary tables and denormalization

If many reports ask the same question, compute the answer once. A **summary table** (or **aggregate table**) stores pre-computed totals and is refreshed by the pipeline, for example daily:

```sql
CREATE TABLE daily_store_sales AS
SELECT
    c.sale_date,
    c.store_id,
    st.region,
    SUM(c.qty)     AS total_qty,
    SUM(c.amount)  AS total_amount
FROM clean_sales AS c
JOIN stores AS st
    ON st.store_id = c.store_id
GROUP BY c.sale_date, c.store_id, st.region;

SELECT region, SUM(total_amount) AS region_amount
FROM daily_store_sales
GROUP BY region
ORDER BY region_amount DESC;
```

**Output:**

| region | region_amount |
|---|---|
| West | 2900.00 |
| East | 1590.00 |

At your project's scale, about 4 million sales rows a day shrink to about 300 store rows a day, so every report on this table is tiny and fast.

Notice that `region` was copied into the summary table, so reports need no join to `stores`. Storing the same fact in more than one place on purpose is called **denormalization**. It speeds up reads, but the copy must be kept in sync. It suits reporting tables and warehouses, not tables that are updated all day. The theory is in [Normalization, transactions and indexing](../04_DBMS_and_Operating_Systems/02_Normalization_Transactions_And_Indexing.md) and [Data warehousing and data modeling](../05_Data_Engineering_Concepts/05_Data_Warehousing_And_Data_Modeling.md).

## 9. BigQuery: no indexes, different tools

**BigQuery has no B-tree indexes** like MySQL's. (It offers special search and vector indexes, but everyday reporting does not need them.) It is a columnar warehouse that reads only the columns a query uses, and you pay for the bytes it reads. So optimization in BigQuery means **reading fewer bytes**:

| MySQL idea | BigQuery equivalent |
|---|---|
| Index on a date column | **Partition** the table by date, then filter on the partition column |
| Composite index | **Cluster** the table on up to 4 columns you often filter on |
| Avoid `SELECT *` | Even more important: every extra column adds bytes billed |
| `EXPLAIN` | A dry run shows bytes processed; the query plan shows the steps |

`LIMIT` does not reduce the bytes BigQuery scans. Partitioning and clustering are taught in [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md).

> 📌 **Remember:** Always measure before and after. In MySQL compare `EXPLAIN` output and timings; in BigQuery compare bytes processed and slot time. An optimization you cannot measure is only a guess.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

On the BigQuery side, your optimization work used exactly these ideas: partitioned and clustered reporting tables, no `SELECT *`, filters on the partition column, and pre-aggregated tables, so report queries scan much less data. On the Spark side, the same thinking (filter early, read only needed columns, aggregate before joining) helped bring the daily load from about 50 minutes to about 30 minutes. The full story is in [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md).

## Quick recap

- Every query is parsed, optimized (cheapest plan chosen with statistics) and executed.
- Indexes speed up filters, joins and sorts but slow down writes and use space.
- `EXPLAIN`: check `type` (`ALL` = full scan), `key` (index used) and `rows`; `EXPLAIN ANALYZE` shows real times.
- Keep indexed columns alone in comparisons (sargable); use date ranges, not functions on dates.
- Composite indexes follow the leftmost-prefix rule; covering indexes answer from the index alone.
- Avoid `SELECT *`, filter early, aggregate before joining, use keyset pagination.
- Summary tables and denormalization trade storage for fast, simple reports.
- BigQuery has no indexes: partition, cluster, select fewer columns, and measure bytes processed.

## Check yourself

**1. `EXPLAIN` shows `type = ALL` and `key = NULL` on a 4-million-row table. What does it mean?**

<details>
<summary>Show answer</summary>

The query does a full table scan and uses no index. Either a suitable index is missing, or the filter is written in a way that cannot use the index (for example, a function on the column).

</details>

**2. Rewrite `WHERE YEAR(sale_date) = 2025` so it can use an index on `sale_date`.**

<details>
<summary>Show answer</summary>

```sql
WHERE sale_date >= '2025-01-01'
  AND sale_date < '2026-01-01'
```

The column stays alone, so the index can find the range directly.

</details>

**3. You have an index on `(store_id, sale_date)`. Will `WHERE sale_date = '2025-03-01'` use it? Why?**

<details>
<summary>Show answer</summary>

Usually not. A composite index is sorted by `store_id` first, so it helps only when the filter includes the leftmost column. A query filtering by date alone needs an index that starts with `sale_date`.

</details>

**4. Why is `LIMIT 100 OFFSET 100000` slow, and what is the alternative?**

<details>
<summary>Show answer</summary>

The database must read and discard the first 100,000 rows before returning 100. Keyset pagination (`WHERE sale_id > last_seen_id ORDER BY sale_id LIMIT 100`) jumps straight to the next page using the index.

</details>

**5. BigQuery has no indexes. How do you make a BigQuery query cheaper and faster?**

<details>
<summary>Show answer</summary>

Read fewer bytes: select only the needed columns, filter on the partition column of a partitioned table, cluster on common filter columns, and query pre-aggregated tables. Check the bytes with a dry run before and after.

</details>

---
⬅️ Previous: [Functions: dates, strings and NULLs](06_Functions_Dates_Strings_And_NULLs.md) · 🏠 [Group home](README.md) · ➡️ Next: [MySQL essentials](08_MySQL_Essentials.md)
