# Functions: Dates, Strings and NULLs

> **Group:** 03 · SQL and MySQL · **Lesson 6 of 8** · **Study time:** about 20 minutes
>
> **You will learn:**
> - the string functions you use to clean and label text
> - the date functions for adding days, finding differences and formatting dates
> - the difference between `ROUND` and `TRUNCATE`, with the forecast data
> - how `COALESCE`, `IFNULL` and `NULLIF` handle missing values, and how `CAST` changes types
> - the MySQL and BigQuery names for the same functions

## 1. The big picture, in plain words

Raw data rarely arrives in the exact shape a report needs. Names have extra spaces, dates must be grouped by month, numbers have too many decimals, and some values are missing. SQL has built-in **functions** for all of this. A function takes one or more values and returns a new value, row by row.

> 💡 **Analogy:** Functions are the tools on a kitchen counter. A peeler (`TRIM`), a knife (`SUBSTRING`), a measuring spoon (`ROUND`). Each does one small job, and you combine them to prepare the dish.

Most functions exist in every database, but their names and argument order differ. This lesson uses MySQL syntax and ends with a MySQL vs BigQuery table, because your validation scripts run in BigQuery.

## 2. String functions

```sql
SELECT
    store_id,
    CONCAT(store_name, ' (', city, ')') AS store_label,
    UPPER(region)                       AS region_upper,
    LENGTH(city)                        AS city_length,
    SUBSTRING(city, 1, 3)               AS city_code
FROM stores
ORDER BY store_id;
```

**Output:**

| store_id | store_label | region_upper | city_length | city_code |
|---|---|---|---|---|
| 101 | Downtown (Pune) | WEST | 4 | Pun |
| 102 | Lakeside (Mumbai) | WEST | 6 | Mum |
| 103 | Riverside (Bhubaneswar) | EAST | 11 | Bhu |

| Function | Example | Result |
|---|---|---|
| `TRIM(s)` | `TRIM('  SKU001 ')` | `'SKU001'` |
| `LOWER(s)` / `UPPER(s)` | `LOWER('SKU001')` | `'sku001'` |
| `REPLACE(s, from, to)` | `REPLACE('Milk 1L', '1L', '1 litre')` | `'Milk 1 litre'` |
| `LEFT(s, n)` / `RIGHT(s, n)` | `RIGHT('SKU001', 3)` | `'001'` |
| `LPAD(s, n, pad)` | `LPAD('7', 3, '0')` | `'007'` |
| `SUBSTRING(s, start, len)` | `SUBSTRING('Bhubaneswar', 1, 3)` | `'Bhu'` (positions start at 1) |

In MySQL, `LENGTH` counts bytes and `CHAR_LENGTH` counts characters. They differ only for non-English characters.

> ⚠️ **Common mistake:** Joining text with `||` in MySQL. By default, MySQL reads `||` as logical OR, not "join strings". Use `CONCAT()`. (BigQuery and PostgreSQL do accept `||` for strings.)

## 3. Date functions

```sql
SELECT DISTINCT
    sale_date,
    DATE_FORMAT(sale_date, '%Y-%m')      AS sale_month,
    DAYNAME(sale_date)                   AS day_name,
    DATEDIFF('2025-03-04', sale_date)    AS days_before_forecast,
    DATE_ADD(sale_date, INTERVAL 7 DAY)  AS same_day_next_week
FROM sales
ORDER BY sale_date;
```

**Output:**

| sale_date | sale_month | day_name | days_before_forecast | same_day_next_week |
|---|---|---|---|---|
| 2025-03-01 | 2025-03 | Saturday | 3 | 2025-03-08 |
| 2025-03-02 | 2025-03 | Sunday | 2 | 2025-03-09 |
| 2025-03-03 | 2025-03 | Monday | 1 | 2025-03-10 |

| Function (MySQL) | Example | Result |
|---|---|---|
| `CURRENT_DATE()` | `CURRENT_DATE()` | Today's date |
| `DATE_ADD(d, INTERVAL n unit)` | `DATE_ADD('2025-03-01', INTERVAL 7 DAY)` | `2025-03-08` |
| `DATE_SUB(d, INTERVAL n unit)` | `DATE_SUB('2025-03-01', INTERVAL 1 DAY)` | `2025-02-28` |
| `DATEDIFF(end, start)` | `DATEDIFF('2025-03-03', '2025-03-01')` | `2` (days) |
| `DATE_FORMAT(d, format)` | `DATE_FORMAT('2025-03-01', '%Y-%m')` | `'2025-03'` |
| `EXTRACT(part FROM d)` | `EXTRACT(MONTH FROM '2025-03-01')` | `3` |
| `LAST_DAY(d)` | `LAST_DAY('2025-02-10')` | `2025-02-28` |

`DATE_SUB('2025-03-01', INTERVAL 1 DAY)` correctly crosses into February. Always use date functions for date math, never string tricks.

> 📌 **Remember:** To filter one month, compare dates directly: `sale_date >= '2025-03-01' AND sale_date < '2025-04-01'`. Wrapping the column in a function, like `DATE_FORMAT(sale_date, '%Y-%m') = '2025-03'`, stops the database from using an index on `sale_date`. You will see why in [Query performance and optimization](07_Query_Performance_And_Optimization.md).

## 4. Numeric functions: ROUND vs TRUNCATE

**`ROUND(x, 2)`** rounds to 2 decimals: 4.999 becomes 5.00. **`TRUNCATE(x, 2)`** (MySQL) cuts off the extra digits without rounding: 4.999 becomes 4.99. Here they are on the forecast values, stored as `DECIMAL(20,12)`:

```sql
SELECT
    store_id,
    sku_id,
    forecast_qty,
    ROUND(forecast_qty, 2)     AS rounded_2,
    TRUNCATE(forecast_qty, 2)  AS truncated_2
FROM forecast
ORDER BY store_id, sku_id;
```

**Output:**

| store_id | sku_id | forecast_qty | rounded_2 | truncated_2 |
|---|---|---|---|---|
| 101 | SKU001 | 11.276543219876 | 11.28 | 11.27 |
| 101 | SKU002 | 4.999999999999 | 5.00 | 4.99 |
| 102 | SKU001 | 8.660254037844 | 8.66 | 8.66 |
| 102 | SKU003 | 4.333333333333 | 4.33 | 4.33 |
| 103 | SKU004 | 1.666666666667 | 1.67 | 1.66 |
| 103 | SKU005 | 3.005000000001 | 3.01 | 3.00 |

Rounding can move a value **up** (4.999999999999 became 5.00). Truncating never does. Other numeric functions:

| Function | Example | Result |
|---|---|---|
| `FLOOR(x)` | `FLOOR(4.99)` | `4` (largest whole number not above x) |
| `CEIL(x)` | `CEIL(4.01)` | `5` (smallest whole number not below x) |
| `ABS(x)` | `ABS(-190.00)` | `190.00` |

> ⚠️ **Common mistake:** Truncating a `DOUBLE` column. `TRUNCATE` then works on the binary value, so 1.13 (stored as 1.12999…) can come out as 1.12: the float trap from [Python basics](../02_Python_for_Data_Engineering/01_Python_Basics_Refresher.md). Store such values as `DECIMAL`, or cast to `DECIMAL` before you truncate.

## 5. NULL functions

| Function | Returns |
|---|---|
| `COALESCE(a, b, c, ...)` | The first value that is not NULL (standard SQL) |
| `IFNULL(a, b)` | `a`, or `b` if `a` is NULL (MySQL and BigQuery) |
| `NULLIF(a, b)` | NULL if `a = b`, otherwise `a` |

```sql
SELECT
    sale_id,
    qty,
    COALESCE(qty, 0)   AS qty_or_zero,
    IFNULL(amount, 0)  AS amount_or_zero,
    NULLIF(qty, 10)    AS null_if_ten
FROM sales
WHERE sale_id IN (1, 8)
ORDER BY sale_id;
```

**Output:**

| sale_id | qty | qty_or_zero | amount_or_zero | null_if_ten |
|---|---|---|---|---|
| 1 | 10 | 10 | 600.00 | NULL |
| 8 | NULL | 0 | 0.00 | NULL |

The most useful job of `NULLIF` is safe division. **Days of cover** (how many days the stock will last) is stock ÷ daily demand. If demand is 0, `on_hand_qty / NULLIF(forecast_qty, 0)` returns NULL instead of failing. BigQuery and PostgreSQL raise an error on division by zero; MySQL returns NULL with a warning. BigQuery also has `SAFE_DIVIDE(a, b)`.

## 6. CAST and CONVERT: changing types

**`CAST(value AS type)`** converts a value to another type. MySQL also accepts `CONVERT(value, type)`.

```sql
SELECT
    CAST('2025-03-01' AS DATE)   AS as_date,
    CAST('42' AS SIGNED)         AS as_integer,
    CAST(1520 AS DECIMAL(10,2))  AS as_decimal;
```

**Output:**

| as_date | as_integer | as_decimal |
|---|---|---|
| 2025-03-01 | 42 | 1520.00 |

MySQL casts to whole numbers with `SIGNED` or `UNSIGNED`, not `INT`. In BigQuery you write `CAST(x AS INT64)`, and **`SAFE_CAST`** returns NULL instead of failing when a value cannot be converted. That makes `SAFE_CAST` very handy on messy raw data.

## 7. MySQL vs BigQuery: the same job, different names

| Task | MySQL | BigQuery |
|---|---|---|
| Add days | `DATE_ADD(d, INTERVAL 7 DAY)` | `DATE_ADD(d, INTERVAL 7 DAY)` |
| Days between two dates | `DATEDIFF(end, start)` | `DATE_DIFF(end, start, DAY)` |
| Format a date | `DATE_FORMAT(d, '%Y-%m')` | `FORMAT_DATE('%Y-%m', d)` |
| First day of the month | `DATE_FORMAT(d, '%Y-%m-01')` | `DATE_TRUNC(d, MONTH)` |
| Last day of the month | `LAST_DAY(d)` | `LAST_DAY(d)` |
| Cut to 2 decimals | `TRUNCATE(x, 2)` | `TRUNC(x, 2)` |
| Round to 2 decimals | `ROUND(x, 2)` | `ROUND(x, 2)` |
| Replace NULL | `IFNULL(x, 0)` or `COALESCE(x, 0)` | `IFNULL(x, 0)` or `COALESCE(x, 0)` |
| Convert to integer | `CAST(x AS SIGNED)` | `CAST(x AS INT64)` |
| Convert without failing | (no direct equivalent) | `SAFE_CAST(x AS INT64)` |
| Divide without failing | `x / NULLIF(y, 0)` | `SAFE_DIVIDE(x, y)` |
| Part of a string | `SUBSTRING(s, 1, 3)` | `SUBSTR(s, 1, 3)` |
| Join strings | `CONCAT(a, b)` | `CONCAT(a, b)` or `a \|\| b` |
| Today | `CURRENT_DATE()` | `CURRENT_DATE()` |

> 🎯 **Interview tip:** If asked about a function you have not used in one database, say the idea and the name you know: "In MySQL I would use TRUNCATE(x, 2); in BigQuery the same is TRUNC(x, 2)." Interviewers care that you know what exists, not that you remember every spelling.

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Implemented Precision Truncate in the Safety Stock merger after forecasting, standardizing long decimals to 2-decimal business values across daily SKU-level flows"

The forecast table above is a tiny version of that work. The business rule agreed with the client was to **truncate** to 2 decimals, never round up, which is why the difference between `TRUNCATE` and `ROUND` matters. The values were cut with decimal-safe logic to avoid the float trap, and the result was checked in BigQuery, where the same function is `TRUNC`. The full story is in [Project: Precision Truncate](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md).

## Quick recap

- String functions (`TRIM`, `UPPER`, `CONCAT`, `SUBSTRING`, `REPLACE`, `LPAD`) clean and label text; use `CONCAT`, not `||`, in MySQL.
- Date functions (`DATE_ADD`, `DATE_SUB`, `DATEDIFF`, `DATE_FORMAT`, `EXTRACT`, `LAST_DAY`) do calendar math correctly.
- Filter dates with ranges on the raw column, not with functions on it.
- `ROUND` can move a value up; `TRUNCATE` (MySQL) or `TRUNC` (BigQuery) only cuts digits.
- Truncate `DECIMAL` values, not `DOUBLE`, to avoid the float trap.
- `COALESCE` and `IFNULL` replace NULLs; `NULLIF(y, 0)` makes division safe.
- `CAST` changes types; MySQL uses `SIGNED`, BigQuery uses `INT64` and offers `SAFE_CAST`.

## Check yourself

**1. What do `ROUND(4.999999999999, 2)` and `TRUNCATE(4.999999999999, 2)` return?**

<details>
<summary>Show answer</summary>

`ROUND` returns 5.00 and `TRUNCATE` returns 4.99. Rounding can move the value up; truncating only cuts the extra digits.

</details>

**2. How do you compute days of cover without failing when demand is 0?**

<details>
<summary>Show answer</summary>

Divide by `NULLIF(demand, 0)`: `on_hand_qty / NULLIF(forecast_qty, 0)`. When demand is 0, the result is NULL instead of a division error. In BigQuery you can also use `SAFE_DIVIDE`.

</details>

**3. What is the BigQuery version of `DATE_FORMAT(sale_date, '%Y-%m')`?**

<details>
<summary>Show answer</summary>

`FORMAT_DATE('%Y-%m', sale_date)`. Note that the format comes first in BigQuery.

</details>

**4. Why can truncating a `DOUBLE` value of 1.13 to 2 decimals give 1.12?**

<details>
<summary>Show answer</summary>

A `DOUBLE` stores 1.13 in binary as 1.12999…, and truncation cuts that stored value to 1.12. Store the value as `DECIMAL` or cast it to `DECIMAL` before truncating.

</details>

**5. What does `COALESCE(NULL, NULL, 5)` return?**

<details>
<summary>Show answer</summary>

5, the first value in the list that is not NULL.

</details>

---
⬅️ Previous: [Window functions](05_Window_Functions.md) · 🏠 [Group home](README.md) · ➡️ Next: [Query performance and optimization](07_Query_Performance_And_Optimization.md)
