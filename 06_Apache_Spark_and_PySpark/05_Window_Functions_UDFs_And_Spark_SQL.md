# Window Functions, UDFs and Spark SQL

> **Group:** 06 · Apache Spark and PySpark · **Lesson 5 of 7** · **Study time:** about 35 minutes
>
> **You will learn:**
> - how to write window functions in PySpark: running totals, `lag`, `lead` and ranking
> - how to keep only the latest record per key with `row_number`
> - what Python UDFs and pandas UDFs are, why Python UDFs are slow, and what to use instead
> - how rounding, truncation and decimals work in Spark, including the float trap
> - how to use Spark SQL with temporary and global temporary views

## 1. The big picture, in plain words

`groupBy` collapses many rows into one row per group. Often you want something different: keep every row, but add a value computed from its neighbors, such as a running total, yesterday's sales, or a rank within the store. That is what a **window function** does. The **window** is the set of related rows that the function looks at for each row.

The idea is the same as in SQL, explained in [Window functions in SQL](../03_SQL_and_MySQL/05_Window_Functions.md). This lesson shows the PySpark way, plus two topics that matter in your work: user-defined functions and numeric precision.

> 💡 **Analogy:** Think of a class register. Each student keeps their own row, but a teacher can add columns such as "rank in the class" or "marks of the student before me". Nobody's row is merged away. A window function adds columns like these.

## 2. Defining a window

A window has up to three parts:

- **`partitionBy(...)`:** split rows into groups, for example one group per store. (This is not the same as file partitions; it only groups rows for the calculation.)
- **`orderBy(...)`:** sort rows inside each group, for example by date.
- **A frame**, such as `rowsBetween(start, end)`: which rows around the current row to include. `Window.unboundedPreceding` means "from the first row of the group"; `Window.currentRow` means "up to this row".

Let's set up the 9 clean rows from [DataFrame transformations](04_DataFrame_Transformations.md) and total them per store and day:

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv(
    "sample_data/sales.csv", header=True,
    schema="sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)",
)
stores_df = spark.read.csv(
    "sample_data/stores.csv", header=True,
    schema="store_id INT, store_name STRING, city STRING, region STRING",
)
# The 9 clean rows: no duplicates, no missing values, only known stores
clean_sales_df = (
    sales_df.dropDuplicates()
    .filter(F.col("qty").isNotNull() & F.col("amount").isNotNull())
    .join(stores_df, on="store_id", how="left_semi")
)
daily_df = clean_sales_df.groupBy("store_id", "sale_date").agg(F.sum("amount").alias("daily_amount"))
```

## 3. Running totals, `lag` and `lead`

```python
by_day = Window.partitionBy("store_id").orderBy("sale_date")
running = by_day.rowsBetween(Window.unboundedPreceding, Window.currentRow)

daily_df.select(
    "store_id", "sale_date", "daily_amount",
    F.sum("daily_amount").over(running).alias("running_total"),
    F.lag("daily_amount", 1).over(by_day).alias("prev_day"),
    (F.col("daily_amount") - F.lag("daily_amount", 1).over(by_day)).alias("change"),
).orderBy("store_id", "sale_date").show()
```

**Output:**

```text
+--------+----------+------------+-------------+--------+-------+
|store_id| sale_date|daily_amount|running_total|prev_day| change|
+--------+----------+------------+-------------+--------+-------+
|     101|2025-03-01|      800.00|       800.00|    NULL|   NULL|
|     101|2025-03-02|      720.00|      1520.00|  800.00| -80.00|
|     102|2025-03-01|      480.00|       480.00|    NULL|   NULL|
|     102|2025-03-02|      360.00|       840.00|  480.00|-120.00|
|     102|2025-03-03|      540.00|      1380.00|  360.00| 180.00|
|     103|2025-03-01|      700.00|       700.00|    NULL|   NULL|
|     103|2025-03-02|      540.00|      1240.00|  700.00|-160.00|
|     103|2025-03-03|      350.00|      1590.00|  540.00|-190.00|
+--------+----------+------------+-------------+--------+-------+
```

- The running total restarts for each store, because the window is partitioned by `store_id`.
- **`lag(col, 1)`** returns the value from the previous row in the window; the first day has no previous row, so it is `NULL`. **`lead`** looks at the next row instead.
- Store 101 has no clean sale on 2025-03-03 (sale 8 went to quarantine), so it has only two days.

## 4. Ranking: `row_number`, `rank` and `dense_rank`

The three ranking functions differ only when values tie. Two clean sales have an amount of 540.00, so let's rank all 9 rows by amount:

```python
by_amount = Window.orderBy(F.col("amount").desc())
by_amount_then_id = Window.orderBy(F.col("amount").desc(), F.col("sale_id"))  # tie-breaker

clean_sales_df.select(
    "sale_id", "amount",
    F.row_number().over(by_amount_then_id).alias("row_number"),
    F.rank().over(by_amount).alias("rank"),
    F.dense_rank().over(by_amount).alias("dense_rank"),
).orderBy("row_number").show()
```

**Output:**

```text
+-------+------+----------+----+----------+
|sale_id|amount|row_number|rank|dense_rank|
+-------+------+----------+----+----------+
|      5|720.00|         1|   1|         1|
|      4|700.00|         2|   2|         2|
|      1|600.00|         3|   3|         3|
|      7|540.00|         4|   4|         4|
|      9|540.00|         5|   4|         4|
|      3|480.00|         6|   6|         5|
|      6|360.00|         7|   7|         6|
|     10|350.00|         8|   8|         7|
|      2|200.00|         9|   9|         8|
+-------+------+----------+----+----------+
```

| Function | On a tie | After the tie |
|---|---|---|
| `row_number()` | Different numbers (4, 5) | Continues: 6 |
| `rank()` | Same number (4, 4) | Skips: 6 |
| `dense_rank()` | Same number (4, 4) | No gap: 5 |

> ⚠️ **Common mistake:** Using `row_number` without a tie-breaker. With only `amount` in the order, Spark may number the two 540.00 rows either way, and the result can change between runs. Add a unique column, such as `sale_id`, to the ordering.

A window without `partitionBy`, like `by_amount`, moves all rows into one partition. That is fine for 9 rows, but on big data it is slow, and Spark prints a warning.

The classic **top-N per group** question uses `row_number` inside each group. Here is the top SKU per store by total amount:

```python
sku_totals_df = clean_sales_df.groupBy("store_id", "sku_id").agg(F.sum("amount").alias("sku_amount"))
best_first = Window.partitionBy("store_id").orderBy(F.col("sku_amount").desc())

(
    sku_totals_df
    .withColumn("rn", F.row_number().over(best_first))
    .filter(F.col("rn") == 1)
    .drop("rn")
    .orderBy("store_id")
    .show()
)
```

**Output:**

```text
+--------+------+----------+
|store_id|sku_id|sku_amount|
+--------+------+----------+
|     101|SKU001|   1320.00|
|     102|SKU001|   1020.00|
|     103|SKU004|   1050.00|
+--------+------+----------+
```

## 5. Keeping the latest record per key

When a store system resends a file, the same `sale_id` can arrive twice with different values, for example a corrected quantity. `dropDuplicates(["sale_id"])` would keep an arbitrary copy. To keep the **latest** one, number the copies newest-first and keep number 1. Here, `loaded_at` records when each copy arrived:

```python
versions_df = spark.createDataFrame(
    [(5, 101, 12, 720.00, "2025-03-02 23:10:00"),
     (5, 101, 13, 780.00, "2025-03-03 01:05:00"),    # resent with a correction
     (6, 102, 4, 360.00, "2025-03-02 23:10:00")],
    ["sale_id", "store_id", "qty", "amount", "loaded_at"],
).withColumn("loaded_at", F.to_timestamp("loaded_at"))

newest_first = Window.partitionBy("sale_id").orderBy(F.col("loaded_at").desc())
latest_df = (
    versions_df
    .withColumn("rn", F.row_number().over(newest_first))
    .filter(F.col("rn") == 1)
    .drop("rn")
)
latest_df.orderBy("sale_id").show()
```

**Output:**

```text
+-------+--------+---+------+-------------------+
|sale_id|store_id|qty|amount|          loaded_at|
+-------+--------+---+------+-------------------+
|      5|     101| 13| 780.0|2025-03-03 01:05:00|
|      6|     102|  4| 360.0|2025-03-02 23:10:00|
+-------+--------+---+------+-------------------+
```

> 📌 **Remember:** "Keep the latest record per key" = `row_number()` over `partitionBy(key).orderBy(timestamp.desc())`, then keep `rn == 1`. Memorize this pattern; it is asked in almost every data engineering interview.

## 6. User-defined functions (UDFs)

A **UDF** (user-defined function) is your own Python function, wrapped so that Spark can apply it to a column. Here is the size-band rule from lesson 4 as a UDF:

```python
from pyspark.sql.types import StringType

@F.udf(returnType=StringType())
def size_band_udf(amount):
    if amount is None:
        return "missing"
    if amount >= 600:
        return "large"
    return "medium" if amount >= 300 else "small"

udf_df = sales_df.filter(F.col("sale_id").isin(1, 2, 3, 8)).select(
    "sale_id", "amount", size_band_udf("amount").alias("size_band")
)
udf_df.show()
```

**Output:**

```text
+-------+------+---------+
|sale_id|amount|size_band|
+-------+------+---------+
|      1|600.00|    large|
|      2|200.00|    small|
|      3|480.00|   medium|
|      8|  NULL|  missing|
+-------+------+---------+
```

It works, but it is slow. Spark runs on the JVM, and your function runs in a separate Python process. For every row, Spark must **serialize** the value (convert it into bytes), send it to Python, run your function, and send the answer back. Catalyst also cannot see inside your function, so it cannot optimize it. You can see the extra step in `udf_df.explain()`: the plan contains a node called `BatchEvalPython`.

A **pandas UDF** (also called a vectorized UDF) is faster: Spark sends whole batches of rows at once, using Apache Arrow (a fast, column-based format for moving data between programs), and your function works on a Pandas Series. It is the better choice when you truly need custom Python logic (shown here without output):

```python
import pandas as pd

@F.pandas_udf("string")
def size_band_pandas(amount: pd.Series) -> pd.Series:
    return amount.apply(lambda a: "missing" if pd.isna(a) else "large" if a >= 600 else "medium" if a >= 300 else "small")
```

| Option | Speed | When to use |
|---|---|---|
| Built-in functions (`F.when`, `F.round`, ...) | Fastest: run in the JVM, optimized by Catalyst | Always, if a built-in can do it |
| pandas UDF | Good: batches through Arrow | Custom logic that needs Python libraries |
| Python UDF | Slowest: row by row through Python | Last resort |

> 🎯 **Interview tip:** If asked "Why are Python UDFs slow?", say: "Each row is serialized, sent from the JVM to a Python worker, processed, and sent back, and Catalyst cannot optimize inside the function. I replace UDFs with built-in functions like `when`/`otherwise` wherever I can."

## 7. Numeric precision: round, bround, floor, ceil and decimals

Spark has several ways to cut a number to fewer digits, and they do not agree:

```python
nums_df = spark.createDataFrame([(2.5,), (3.5,), (0.125,), (-2.5,)], ["value"])
nums_df.select(
    "value",
    F.round("value", 0).alias("round_0"),
    F.bround("value", 0).alias("bround_0"),
    F.round("value", 2).alias("round_2"),
    F.bround("value", 2).alias("bround_2"),
    F.floor("value").alias("floor"),
    F.ceil("value").alias("ceil"),
).show()
```

**Output:**

```text
+-----+-------+--------+-------+--------+-----+----+
|value|round_0|bround_0|round_2|bround_2|floor|ceil|
+-----+-------+--------+-------+--------+-----+----+
|  2.5|    3.0|     2.0|    2.5|     2.5|    2|   3|
|  3.5|    4.0|     4.0|    3.5|     3.5|    3|   4|
|0.125|    0.0|     0.0|   0.13|    0.12|    0|   1|
| -2.5|   -3.0|    -2.0|   -2.5|    -2.5|   -3|  -2|
+-----+-------+--------+-------+--------+-----+----+
```

| Function | Rule | 2.5 becomes |
|---|---|---|
| `round` | **HALF_UP**: a half goes away from zero | 3 |
| `bround` | **HALF_EVEN** ("banker's rounding"): a half goes to the even neighbor | 2 |
| `floor` | Always down | 2 |
| `ceil` | Always up | 3 |

One more rule to know: **casting to `DecimalType` also rounds HALF_UP**. `F.col("x").cast("decimal(18,2)")` turns 4.918273645123 into 4.92, not 4.91. So a cast alone never truncates.

## 8. The float trap and decimal-safe truncation

**Truncation** means cutting off extra digits without rounding: 4.918273645123 becomes 4.91. The obvious way is `floor(x × 100) / 100`. But a `double` (a **floating-point** number) stores most decimals only approximately, in binary. Python shows the problem directly (the basics are in [Python basics refresher](../02_Python_for_Data_Engineering/01_Python_Basics_Refresher.md)):

```python
import math
print(1.13 * 100)
print(math.floor(1.13 * 100) / 100)
```

**Output:**

```text
112.99999999999999
1.12
```

1.13 × 100 is stored as 112.99999999999999, so `floor` gives 112, and 1.13 becomes 1.12. That is the **float trap**. The fix is to convert to an exact **decimal** type first, then truncate, then store the result as `DECIMAL(18,2)`. Let's compare on the safety stock values in `forecast.csv`:

```python
forecast_df = spark.read.csv(
    "sample_data/forecast.csv", header=True,
    schema="forecast_date DATE, store_id INT, sku_id STRING, forecast_qty DOUBLE, safety_stock_qty DOUBLE",
)
forecast_df.select(
    "store_id", "sku_id", "safety_stock_qty",
    (F.floor(F.col("safety_stock_qty") * 100) / 100).alias("float_trunc"),
    (F.floor(F.col("safety_stock_qty").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)").alias("safe_trunc"),
    F.round("safety_stock_qty", 2).alias("rounded"),
).show()
```

**Output:**

```text
+--------+------+----------------+-----------+----------+-------+
|store_id|sku_id|safety_stock_qty|float_trunc|safe_trunc|rounded|
+--------+------+----------------+-----------+----------+-------+
|     101|SKU001|  4.918273645123|       4.91|      4.91|   4.92|
|     101|SKU002|  2.123456789012|       2.12|      2.12|   2.12|
|     102|SKU001|  3.141592653589|       3.14|      3.14|   3.14|
|     102|SKU003|  1.732050807568|       1.73|      1.73|   1.73|
|     103|SKU004|  0.707106781186|        0.7|      0.70|   0.71|
|     103|SKU005|            1.13|       1.12|      1.13|   1.13|
+--------+------+----------------+-----------+----------+-------+
```

Read the last row: the float version turns 1.13 into **1.12**, while the decimal-safe version keeps **1.13**. Notice also that rounding and truncation differ (4.92 vs 4.91, 0.71 vs 0.70); the business must choose which rule it wants. Why `DECIMAL` is exact and `FLOAT`/`DOUBLE` is not is explained in [Tables, data types and first queries](../03_SQL_and_MySQL/01_Tables_Data_Types_And_First_Queries.md).

> 📌 **Remember:** Why `decimal(24,12)`? A cast to a decimal type rounds anything beyond its scale, so the scale must hold every digit of the data. With `decimal(20,6)`, `forecast_qty` 4.999999999999 (store 101, SKU002) would become 5.000000 and then 5.00, which breaks the "truncate, never round up" rule. `decimal(38,12)` keeps the digits, but the `* 100` then goes past Spark's 38-digit limit, so Spark cuts the scale back to 6 and gives 5.00 again; `decimal(24,12)` holds 12 decimals and leaves room for the multiplication.

```python
forecast_df.filter(F.col("sku_id") == "SKU002").select(
    "forecast_qty",
    (F.floor(F.col("forecast_qty").cast("decimal(20,6)") * 100) / 100).cast("decimal(18,2)").alias("trunc_20_6"),
    (F.floor(F.col("forecast_qty").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)").alias("trunc_24_12"),
    (F.floor(F.col("forecast_qty").cast("decimal(38,12)") * 100) / 100).cast("decimal(18,2)").alias("trunc_38_12"),
).show()
```

**Output:**

```text
+--------------+----------+-----------+-----------+
|  forecast_qty|trunc_20_6|trunc_24_12|trunc_38_12|
+--------------+----------+-----------+-----------+
|4.999999999999|      5.00|       4.99|       5.00|
+--------------+----------+-----------+-----------+
```

Only `decimal(24,12)` gives the true truncated value, 4.99. On the safety stock values all three scales agree, which is why this problem is easy to miss: test truncation code on values like 4.999999999999, not only on typical ones.

The story of how this was used in your project, and the answer to "Isn't truncation data loss?", is in [Project: Precision Truncate in the Safety Stock merger](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md). What safety stock means for a store is in [Forecasting, safety stock and replenishment](../01_Retail_Domain_Basics/02_Forecasting_Safety_Stock_And_Replenishment.md).

## 9. Spark SQL with temporary views

Any DataFrame can be queried with SQL once you give it a name:

- A **temporary view** (`createOrReplaceTempView("name")`) lives as long as your SparkSession.
- A **global temporary view** (`createOrReplaceGlobalTempView("name")`) is shared by all sessions in the same Spark application. You must query it with the `global_temp.` prefix, for example `global_temp.clean_sales`.

Window functions work in Spark SQL exactly as in standard SQL. Here is "top sale per store" with a subquery:

```python
clean_sales_df.createOrReplaceTempView("clean_sales")
spark.sql("""
    SELECT sale_id, store_id, amount
    FROM (
        SELECT sale_id, store_id, amount,
               ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY amount DESC, sale_id) AS rn
        FROM clean_sales
    ) AS ranked
    WHERE rn = 1
    ORDER BY store_id
""").show()
```

**Output:**

```text
+-------+--------+------+
|sale_id|store_id|amount|
+-------+--------+------+
|      5|     101|720.00|
|      9|     102|540.00|
|      4|     103|700.00|
+-------+--------+------+
```

Recent Spark 4 releases, BigQuery and Databricks also accept the shorter `QUALIFY ROW_NUMBER() OVER (...) = 1`, but Spark 3.5 (Dataproc image 2.2) does not, so the subquery is the safe form.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Implemented Precision Truncate in the Safety Stock merger after forecasting, standardizing long decimals to 2-decimal business values across daily SKU-level flows; built and validated the change through Spark pipelines on Google Cloud, delivering lower storage usage without data loss."

- **Precision Truncate:** the decimal-safe code from section 8: cast to a decimal type first, truncate to 2 places, store as `DECIMAL(18,2)`. The client agreed on truncation, never rounding up.
- **Deduplication:** validation once caught one store's sales doubled for a day because its file was resent; that led to the "keep the latest record per `sale_id`" rule from section 5.
- **Optimization:** replacing Python UDFs with built-in functions was part of making the daily load faster.

## Quick recap

- A window function adds a value computed from related rows without collapsing them; define it with `partitionBy`, `orderBy` and an optional frame.
- `sum(...).over(rowsBetween(unboundedPreceding, currentRow))` gives a running total; `lag` and `lead` read the previous and next rows.
- On ties, `row_number` gives different numbers, `rank` skips, `dense_rank` does not skip; always add a tie-breaker to `row_number`.
- Keep the latest record per key with `row_number()` ordered by a timestamp descending, then `rn == 1`.
- Python UDFs are slow (row-by-row trips between the JVM and Python); prefer built-ins, then pandas UDFs.
- `round` is HALF_UP, `bround` is HALF_EVEN, and a cast to `DecimalType` also rounds.
- `floor(x * 100) / 100` on a double turns 1.13 into 1.12; cast to a decimal with enough scale first.
- Temporary views live for one session; global temporary views use the `global_temp.` prefix.

## Check yourself

**1. What is the difference between `rank()` and `dense_rank()` when two rows tie for 4th place?**

<details>
<summary>Show answer</summary>

Both give the two rows rank 4. `rank()` then skips to 6, while `dense_rank()` continues with 5.

</details>

**2. Write the window and filter that keep the latest row per `sale_id`, using a `loaded_at` column.**

<details>
<summary>Show answer</summary>

```python
w = Window.partitionBy("sale_id").orderBy(F.col("loaded_at").desc())
latest_df = df.withColumn("rn", F.row_number().over(w)).filter(F.col("rn") == 1).drop("rn")
```

</details>

**3. Why is a Python UDF slower than `F.when(...).otherwise(...)` doing the same job?**

<details>
<summary>Show answer</summary>

The built-in runs inside the JVM and Catalyst can optimize it. The UDF sends every row from the JVM to a Python process and back, with serialization both ways, and Catalyst cannot see inside it.

</details>

**4. Why does `F.floor(F.col("x") * 100) / 100` turn 1.13 into 1.12, and what is the fix?**

<details>
<summary>Show answer</summary>

As a double, 1.13 × 100 is 112.99999999999999, so `floor` gives 112. Cast to an exact decimal first: `(F.floor(F.col("x").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)")`. The scale must hold every digit of the data; `decimal(24,12)` holds 12 decimals and leaves room for the `* 100`.

</details>

**5. Does `F.col("x").cast("decimal(18,2)")` truncate 4.918273645123 to 4.91?**

<details>
<summary>Show answer</summary>

No. A cast to a decimal type rounds HALF_UP, so it gives 4.92. To truncate, use the floor-based decimal-safe expression.

</details>

---
⬅️ Previous: [DataFrame transformations](04_DataFrame_Transformations.md) · 🏠 [Group home](README.md) · ➡️ Next: [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md)
