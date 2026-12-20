# Window Functions

> **Group:** 03 · SQL and MySQL · **Lesson 5 of 8** · **Study time:** about 45 minutes
>
> **You will learn:**
> - how a window function differs from `GROUP BY`, and how `OVER`, `PARTITION BY` and `ORDER BY` work
> - how `ROW_NUMBER`, `RANK` and `DENSE_RANK` treat ties, and how to get the top N per group
> - how to remove duplicates with `ROW_NUMBER`
> - how to use `LAG`, `LEAD`, running totals, moving averages and frames (`ROWS` vs `RANGE`)
> - how `FIRST_VALUE`, `LAST_VALUE`, `NTILE`, percent of total and `QUALIFY` work

## 1. The big picture, in plain words

`GROUP BY` collapses many rows into one row per group. Often you want something else: keep every row, but add information about its group, such as the store's total, the row's rank, or yesterday's value. A **window function** does exactly that. It calculates over a set of related rows, called the **window**, and writes the result on every row.

> 💡 **Analogy:** A class teacher writes each student's mark on its own line and, next to it, the class average and the student's rank in the class. Every student keeps their own line. The extra columns describe the student's "window": their class.

The diagram shows the difference on the 9 clean sales rows.

```mermaid
flowchart LR
    A["9 clean sales rows"] -->|"GROUP BY store_id"| B["3 rows<br/>one total per store"]
    A -->|"SUM OVER PARTITION BY"| C["9 rows<br/>each with its store total"]
```

Every query in this lesson uses the `clean_sales` view from [Subqueries, CTEs and set operations](04_Subqueries_CTEs_And_Set_Operations.md): 9 clean rows, total 4,490.00. Window functions need MySQL 8.0 or later.

## 2. The OVER clause

A window function is followed by **`OVER (...)`**, which defines the window:

- **`PARTITION BY`** splits rows into groups. The function restarts for each group. Without it, the whole result is one window.
- **`ORDER BY`** sets the order of rows inside each window. Ranking, `LAG` and running totals need it.
- A **frame** (for example `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`) limits which rows around the current row are used.

```sql
SELECT
    sale_id,
    store_id,
    amount,
    SUM(amount) OVER (PARTITION BY store_id) AS store_total
FROM clean_sales
ORDER BY store_id, sale_id;
```

**Output:**

| sale_id | store_id | amount | store_total |
|---|---|---|---|
| 1 | 101 | 600.00 | 1520.00 |
| 2 | 101 | 200.00 | 1520.00 |
| 5 | 101 | 720.00 | 1520.00 |
| 3 | 102 | 480.00 | 1380.00 |
| 6 | 102 | 360.00 | 1380.00 |
| 9 | 102 | 540.00 | 1380.00 |
| 4 | 103 | 700.00 | 1590.00 |
| 7 | 103 | 540.00 | 1590.00 |
| 10 | 103 | 350.00 | 1590.00 |

All 9 rows are still there, and each one carries its store's total. With `GROUP BY` you would get only 3 rows.

## 3. ROW_NUMBER, RANK and DENSE_RANK

The three ranking functions differ only in how they handle **ties** (equal values). Two clean sales have the same amount, 540.00, so let's rank all sales by amount.

```sql
SELECT
    sale_id,
    amount,
    ROW_NUMBER() OVER (ORDER BY amount DESC, sale_id) AS row_num,
    RANK()       OVER (ORDER BY amount DESC)          AS rnk,
    DENSE_RANK() OVER (ORDER BY amount DESC)          AS dense_rnk
FROM clean_sales
ORDER BY amount DESC, sale_id;
```

**Output:**

| sale_id | amount | row_num | rnk | dense_rnk |
|---|---|---|---|---|
| 5 | 720.00 | 1 | 1 | 1 |
| 4 | 700.00 | 2 | 2 | 2 |
| 1 | 600.00 | 3 | 3 | 3 |
| 7 | 540.00 | 4 | 4 | 4 |
| 9 | 540.00 | 5 | 4 | 4 |
| 3 | 480.00 | 6 | 6 | 5 |
| 6 | 360.00 | 7 | 7 | 6 |
| 10 | 350.00 | 8 | 8 | 7 |
| 2 | 200.00 | 9 | 9 | 8 |

| Function | Ties get | After a tie | Numbers for 540, 540, 480 |
|---|---|---|---|
| `ROW_NUMBER()` | Different numbers | Continues | 4, 5, 6 |
| `RANK()` | The same number | **Skips** (gaps) | 4, 4, 6 |
| `DENSE_RANK()` | The same number | No gaps | 4, 4, 5 |

`ROW_NUMBER` must break the tie somehow. Without a tie-breaker, the database may number the two 540.00 rows in any order, and the result can change between runs. That is why `sale_id` was added to its `ORDER BY`.

The aliases are `rnk` and `dense_rnk` because `RANK` is a reserved word in MySQL 8.

> 🎯 **Interview tip:** Explain the three with one example: "For salaries 100, 100, 90: ROW_NUMBER gives 1, 2, 3; RANK gives 1, 1, 3; DENSE_RANK gives 1, 1, 2." Then say which you would use: DENSE_RANK for "the Nth highest value".

## 4. Top N per group

"Which SKU sold the most in each store?" First total each store-SKU pair, then rank the SKUs inside each store, then keep rank 1.

```sql
WITH sku_totals AS (
    SELECT store_id, sku_id, SUM(amount) AS sku_amount
    FROM clean_sales
    GROUP BY store_id, sku_id
),
ranked AS (
    SELECT
        store_id,
        sku_id,
        sku_amount,
        ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY sku_amount DESC) AS rn
    FROM sku_totals
)
SELECT store_id, sku_id, sku_amount
FROM ranked
WHERE rn = 1
ORDER BY store_id;
```

**Output:**

| store_id | sku_id | sku_amount |
|---|---|---|
| 101 | SKU001 | 1320.00 |
| 102 | SKU001 | 1020.00 |
| 103 | SKU004 | 1050.00 |

Why the extra CTE? Window functions are calculated in the `SELECT` step, after `WHERE`. So you cannot write `WHERE ROW_NUMBER() OVER (...) = 1` in the same query. Compute the rank in one step, filter in the next. For the top 3 per group, use `WHERE rn <= 3`. Use `RANK()` instead of `ROW_NUMBER()` if tied items should all be kept.

## 5. Removing duplicates with ROW_NUMBER

`ROW_NUMBER` is the standard way to keep **one row per key**. Number the rows inside each key, then keep row 1:

```sql
WITH numbered AS (
    SELECT
        sale_id,
        sale_date,
        store_id,
        amount,
        ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY sale_date DESC) AS rn
    FROM sales
)
SELECT COUNT(*) AS all_rows, SUM(CASE WHEN rn = 1 THEN 1 ELSE 0 END) AS kept_rows
FROM numbered;
```

**Output:**

| all_rows | kept_rows |
|---|---|
| 12 | 11 |

The two copies of sale_id 7 got numbers 1 and 2, so one was dropped. Unlike `DISTINCT`, this works even when the copies are **not** identical. In a real pipeline, a store may resend a corrected file, and you want the **latest** version of each sale. Then you order by a load timestamp: `ORDER BY loaded_at DESC`, and row 1 is the newest version.

> 📌 **Remember:** Dedup pattern: `ROW_NUMBER() OVER (PARTITION BY <key> ORDER BY <newest first>)`, then keep `rn = 1`. The `ORDER BY` decides which copy survives, so choose it on purpose.

## 6. LAG and LEAD: compare with the previous or next row

**`LAG(col)`** returns the value from the **previous** row in the window. **`LEAD(col)`** returns the value from the **next** row. Both need `ORDER BY`. A classic use is day-over-day change:

```sql
WITH daily AS (
    SELECT store_id, sale_date, SUM(amount) AS daily_amount
    FROM clean_sales
    GROUP BY store_id, sale_date
)
SELECT
    store_id,
    sale_date,
    daily_amount,
    LAG(daily_amount) OVER (PARTITION BY store_id ORDER BY sale_date) AS prev_day,
    daily_amount
        - LAG(daily_amount) OVER (PARTITION BY store_id ORDER BY sale_date) AS change_vs_prev
FROM daily
ORDER BY store_id, sale_date;
```

**Output:**

| store_id | sale_date | daily_amount | prev_day | change_vs_prev |
|---|---|---|---|---|
| 101 | 2025-03-01 | 800.00 | NULL | NULL |
| 101 | 2025-03-02 | 720.00 | 800.00 | -80.00 |
| 102 | 2025-03-01 | 480.00 | NULL | NULL |
| 102 | 2025-03-02 | 360.00 | 480.00 | -120.00 |
| 102 | 2025-03-03 | 540.00 | 360.00 | 180.00 |
| 103 | 2025-03-01 | 700.00 | NULL | NULL |
| 103 | 2025-03-02 | 540.00 | 700.00 | -160.00 |
| 103 | 2025-03-03 | 350.00 | 540.00 | -190.00 |

The first day of each store has no previous row, so `LAG` returns NULL. `LAG(daily_amount, 1, 0)` would return 0 instead: the second argument is how many rows back, the third is the default. Notice that store 101 has no row for 2025-03-03 at all (its only sale that day was rejected). `LAG` looks at the previous **row**, not the previous calendar day, so gaps in dates can mislead you.

## 7. Running totals

A **running total** (cumulative sum) adds each row to everything before it. Use `SUM` with `ORDER BY` and a frame that starts at the first row:

```sql
WITH daily AS (
    SELECT store_id, sale_date, SUM(amount) AS daily_amount
    FROM clean_sales
    GROUP BY store_id, sale_date
)
SELECT
    store_id,
    sale_date,
    daily_amount,
    SUM(daily_amount) OVER (
        PARTITION BY store_id
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM daily
ORDER BY store_id, sale_date;
```

**Output:**

| store_id | sale_date | daily_amount | running_total |
|---|---|---|---|
| 101 | 2025-03-01 | 800.00 | 800.00 |
| 101 | 2025-03-02 | 720.00 | 1520.00 |
| 102 | 2025-03-01 | 480.00 | 480.00 |
| 102 | 2025-03-02 | 360.00 | 840.00 |
| 102 | 2025-03-03 | 540.00 | 1380.00 |
| 103 | 2025-03-01 | 700.00 | 700.00 |
| 103 | 2025-03-02 | 540.00 | 1240.00 |
| 103 | 2025-03-03 | 350.00 | 1590.00 |

The last running total of each store equals its full total: 1,520.00, 1,380.00 and 1,590.00.

## 8. Frames and moving averages

A **frame** picks the rows around the current row that the function uses:

| Frame | Rows used |
|---|---|
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | From the first row up to this row (running total) |
| `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` | This row and the 2 before it (3-row moving window) |
| `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` | The row before, this row, and the row after |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | Every row in the partition |

A **moving average** smooths daily ups and downs. Here is a 3-day moving average of the chain's daily sales:

```sql
WITH chain_daily AS (
    SELECT sale_date, SUM(amount) AS daily_amount
    FROM clean_sales
    GROUP BY sale_date
)
SELECT
    sale_date,
    daily_amount,
    ROUND(AVG(daily_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 2) AS moving_avg_3d
FROM chain_daily
ORDER BY sale_date;
```

**Output:**

| sale_date | daily_amount | moving_avg_3d |
|---|---|---|
| 2025-03-01 | 1980.00 | 1980.00 |
| 2025-03-02 | 1620.00 | 1800.00 |
| 2025-03-03 | 890.00 | 1496.67 |

On the first day, only one row is available, so the average is just 1,980.00. On the third day, the frame holds all three days: (1,980 + 1,620 + 890) ÷ 3 = 1,496.67.

## 9. ROWS vs RANGE: the default frame trap

If you write `ORDER BY` in `OVER` but no frame, SQL uses a default frame: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. **`RANGE`** treats rows with the same `ORDER BY` value (called **peers**) as one block. **`ROWS`** counts physical rows, one by one.

```sql
SELECT
    sale_id,
    sale_date,
    amount,
    SUM(amount) OVER (ORDER BY sale_date) AS default_frame,
    SUM(amount) OVER (
        ORDER BY sale_date, sale_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS rows_frame
FROM clean_sales
WHERE sale_date <= '2025-03-02'
ORDER BY sale_date, sale_id;
```

**Output:**

| sale_id | sale_date | amount | default_frame | rows_frame |
|---|---|---|---|---|
| 1 | 2025-03-01 | 600.00 | 1980.00 | 600.00 |
| 2 | 2025-03-01 | 200.00 | 1980.00 | 800.00 |
| 3 | 2025-03-01 | 480.00 | 1980.00 | 1280.00 |
| 4 | 2025-03-01 | 700.00 | 1980.00 | 1980.00 |
| 5 | 2025-03-02 | 720.00 | 3600.00 | 2700.00 |
| 6 | 2025-03-02 | 360.00 | 3600.00 | 3060.00 |
| 7 | 2025-03-02 | 540.00 | 3600.00 | 3600.00 |

With the default frame, all four sales of 2025-03-01 are peers, so each one shows the whole day's total. If you wanted a row-by-row running total, the default gives a surprising answer.

> ⚠️ **Common mistake:** Relying on the default frame for running totals. Write the frame explicitly with `ROWS`, and make the `ORDER BY` unique (add a tie-breaker like `sale_id`) so the result is the same on every run.

## 10. FIRST_VALUE and LAST_VALUE

**`FIRST_VALUE(col)`** and **`LAST_VALUE(col)`** return the first and last value in the frame. `LAST_VALUE` has a famous trap, caused by the same default frame:

```sql
WITH daily AS (
    SELECT store_id, sale_date, SUM(amount) AS daily_amount
    FROM clean_sales
    GROUP BY store_id, sale_date
)
SELECT
    sale_date,
    daily_amount,
    FIRST_VALUE(daily_amount) OVER (ORDER BY sale_date) AS first_day,
    LAST_VALUE(daily_amount) OVER (ORDER BY sale_date) AS last_default,
    LAST_VALUE(daily_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_full
FROM daily
WHERE store_id = 103
ORDER BY sale_date;
```

**Output:**

| sale_date | daily_amount | first_day | last_default | last_full |
|---|---|---|---|---|
| 2025-03-01 | 700.00 | 700.00 | 700.00 | 350.00 |
| 2025-03-02 | 540.00 | 700.00 | 540.00 | 350.00 |
| 2025-03-03 | 350.00 | 700.00 | 350.00 | 350.00 |

The default frame ends at the current row, so `last_default` is just the current row's value. Only with the full frame (`UNBOUNDED FOLLOWING`) do you get the real last day, 350.00. A simple alternative is `FIRST_VALUE(...)` with the order reversed (`ORDER BY sale_date DESC`).

## 11. NTILE: split rows into buckets

**`NTILE(n)`** splits the ordered rows into `n` groups of nearly equal size and numbers them 1 to n.

```sql
SELECT
    sale_id,
    amount,
    NTILE(3) OVER (ORDER BY amount DESC, sale_id) AS amount_band
FROM clean_sales
ORDER BY amount DESC, sale_id;
```

**Output:**

| sale_id | amount | amount_band |
|---|---|---|
| 5 | 720.00 | 1 |
| 4 | 700.00 | 1 |
| 1 | 600.00 | 1 |
| 7 | 540.00 | 2 |
| 9 | 540.00 | 2 |
| 3 | 480.00 | 2 |
| 6 | 360.00 | 3 |
| 10 | 350.00 | 3 |
| 2 | 200.00 | 3 |

Band 1 is the top third of sales. `NTILE(4)` gives quartiles and `NTILE(100)` gives percentiles.

## 12. Percent of total

An empty `OVER ()` makes the whole result one window. Combined with `GROUP BY`, it gives each group's share of the grand total:

```sql
SELECT
    store_id,
    SUM(amount) AS store_total,
    ROUND(100 * SUM(amount) / SUM(SUM(amount)) OVER (), 2) AS pct_of_total
FROM clean_sales
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | store_total | pct_of_total |
|---|---|---|
| 101 | 1520.00 | 33.85 |
| 102 | 1380.00 | 30.73 |
| 103 | 1590.00 | 35.41 |

`SUM(SUM(amount)) OVER ()` looks odd, but read it from the inside: `SUM(amount)` is each store's total from `GROUP BY`, and the outer `SUM(...) OVER ()` adds those totals across all stores (4,490.00). Window functions run after `GROUP BY`, so they can work on aggregated values.

## 13. QUALIFY: filtering on a window function

Some databases (BigQuery, Databricks, Snowflake, DuckDB) have a **`QUALIFY`** clause. It filters rows on a window function's result, the way `HAVING` filters groups, so the top-N query needs no extra CTE:

```sql
SELECT store_id, sku_id, SUM(amount) AS sku_amount
FROM clean_sales
GROUP BY store_id, sku_id
QUALIFY ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY SUM(amount) DESC) = 1
ORDER BY store_id;
```

**Output:**

| store_id | sku_id | sku_amount |
|---|---|---|
| 101 | SKU001 | 1320.00 |
| 102 | SKU001 | 1020.00 |
| 103 | SKU004 | 1050.00 |

MySQL has no `QUALIFY`, so in MySQL you use the CTE pattern from section 4. In BigQuery, `QUALIFY` is the usual way to deduplicate: `QUALIFY ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY loaded_at DESC) = 1`.

## 14. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

Window functions are the main tool behind "complex SQL" in reporting: rankings, running totals, day-over-day changes and shares of total. They also power your deduplication rule. After a store resent its file and one day's sales doubled, your pipeline started keeping the **latest record per sale_id**, which is the `ROW_NUMBER` pattern from section 5. PySpark has the same functions; see [Window functions, UDFs and Spark SQL](../06_Apache_Spark_and_PySpark/05_Window_Functions_UDFs_And_Spark_SQL.md).

## Quick recap

- A window function calculates over related rows but keeps every row; `GROUP BY` collapses rows.
- `OVER (PARTITION BY ... ORDER BY ... frame)` defines the window.
- `ROW_NUMBER` gives unique numbers; `RANK` gives ties the same number with gaps; `DENSE_RANK` has no gaps.
- Top N per group and dedup both use `ROW_NUMBER` in a CTE, then filter `rn = 1` (or `QUALIFY` where supported).
- `LAG`/`LEAD` read the previous/next row: day-over-day change.
- Running totals and moving averages use frames like `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`.
- The default frame is `RANGE ... CURRENT ROW`: peers share a value and `LAST_VALUE` returns the current row. Write frames explicitly.
- `SUM(SUM(x)) OVER ()` gives the grand total for percent-of-total.

## Check yourself

**1. For amounts 720, 540, 540, 480 (highest first), what do ROW_NUMBER, RANK and DENSE_RANK return?**

<details>
<summary>Show answer</summary>

ROW_NUMBER: 1, 2, 3, 4. RANK: 1, 2, 2, 4. DENSE_RANK: 1, 2, 2, 3.

</details>

**2. Why can't you write `WHERE ROW_NUMBER() OVER (...) = 1`?**

<details>
<summary>Show answer</summary>

Window functions are calculated in the `SELECT` step, which runs after `WHERE`. Compute the row number in a CTE or subquery and filter in the outer query, or use `QUALIFY` where it exists.

</details>

**3. Write the pattern to keep the latest record per `sale_id`, given a `loaded_at` column.**

<details>
<summary>Show answer</summary>

```sql
WITH numbered AS (
    SELECT
        s.*,
        ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY loaded_at DESC) AS rn
    FROM sales AS s
)
SELECT *
FROM numbered
WHERE rn = 1;
```

</details>

**4. Your running total shows the same number on every row of the same day. What happened?**

<details>
<summary>Show answer</summary>

The query used `ORDER BY sale_date` without a frame, so the default `RANGE` frame treated all rows of the same date as peers. Add `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` and a tie-breaker in `ORDER BY`.

</details>

**5. Why does `LAST_VALUE(x) OVER (ORDER BY d)` return the current row's value?**

<details>
<summary>Show answer</summary>

The default frame ends at the current row, so the "last" row of the frame is the current row. Use `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, or `FIRST_VALUE` with the order reversed.

</details>

---
⬅️ Previous: [Subqueries, CTEs and set operations](04_Subqueries_CTEs_And_Set_Operations.md) · 🏠 [Group home](README.md) · ➡️ Next: [Functions: dates, strings and NULLs](06_Functions_Dates_Strings_And_NULLs.md)
