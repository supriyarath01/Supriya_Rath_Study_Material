# PySpark Coding Practice

> **Group:** 06 · Apache Spark and PySpark · **Practice** · **Study time:** about 60 minutes
>
> **How to use this file:** Try each problem yourself first, using only the hint if you are stuck. Then open the solution and compare. The problems build on each other, so run them in order in one script or notebook. Every output below was produced by running the solution on the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)).

## Setup

Run this once. It creates the SparkSession and reads the four small tables. You will read `sales.csv` yourself in Problem 1.

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

stores_df = spark.read.csv("sample_data/stores.csv", header=True,
    schema="store_id INT, store_name STRING, city STRING, region STRING")
products_df = spark.read.csv("sample_data/products.csv", header=True,
    schema="sku_id STRING, product_name STRING, category STRING, unit_price DECIMAL(10,2)")
inventory_df = spark.read.csv("sample_data/inventory.csv", header=True,
    schema="snapshot_date DATE, store_id INT, sku_id STRING, on_hand_qty INT")
forecast_df = spark.read.csv("sample_data/forecast.csv", header=True,
    schema="forecast_date DATE, store_id INT, sku_id STRING, forecast_qty DOUBLE, safety_stock_qty DOUBLE")
```

### Problem 1 (easy). Read sales with an explicit schema

**Task:** Read `sales.csv` into `sales_df` with a `StructType` schema. Store `amount` as an exact decimal with 2 decimal places. Print the schema.

**Data:** `sales.csv`

<details>
<summary>Hint</summary>

Build a `StructType` of six `StructField`s, and pass it with `schema=`. Use `DecimalType(10, 2)` for money.

</details>

<details>
<summary>Solution</summary>

```python
from pyspark.sql.types import StructType, StructField, StringType, IntegerType, DateType, DecimalType

sales_schema = StructType([
    StructField("sale_id", IntegerType(), True),
    StructField("sale_date", DateType(), True),
    StructField("store_id", IntegerType(), True),
    StructField("sku_id", StringType(), True),
    StructField("qty", IntegerType(), True),
    StructField("amount", DecimalType(10, 2), True),
])
sales_df = spark.read.csv("sample_data/sales.csv", header=True, schema=sales_schema)
sales_df.printSchema()
```

**Output:**

```text
root
 |-- sale_id: integer (nullable = true)
 |-- sale_date: date (nullable = true)
 |-- store_id: integer (nullable = true)
 |-- sku_id: string (nullable = true)
 |-- qty: integer (nullable = true)
 |-- amount: decimal(10,2) (nullable = true)
```

**Why it works:** With an explicit schema, Spark does not scan the file to guess types, and `amount` is an exact decimal instead of a `double`.

</details>

### Problem 2 (easy). Count rows and nulls per column

**Task:** Print the number of rows, then show how many nulls each column has.

**Data:** `sales_df`

<details>
<summary>Hint</summary>

`F.col(c).isNull()` is true or false; cast it to `int` and sum it, for every column in `sales_df.columns`.

</details>

<details>
<summary>Solution</summary>

```python
print("rows:", sales_df.count())
sales_df.select(
    [F.sum(F.col(c).isNull().cast("int")).alias(c) for c in sales_df.columns]
).show()
```

**Output:**

```text
rows: 12
+-------+---------+--------+------+---+------+
|sale_id|sale_date|store_id|sku_id|qty|amount|
+-------+---------+--------+------+---+------+
|      0|        0|       0|     0|  1|     1|
+-------+---------+--------+------+---+------+
```

**Why it works:** The list comprehension builds one aggregate per column, and a single `select` computes them all in one pass. Sale 8 is the row with the empty qty and amount.

</details>

### Problem 3 (easy). Remove exact duplicates

**Task:** Remove rows that are identical in every column, and print the row counts before and after.

**Data:** `sales_df`

<details>
<summary>Hint</summary>

One method with no arguments does it.

</details>

<details>
<summary>Solution</summary>

```python
deduped_df = sales_df.dropDuplicates()
print("before:", sales_df.count(), "| after:", deduped_df.count())
```

**Output:**

```text
before: 12 | after: 11
```

**Why it works:** `dropDuplicates()` with no column list compares whole rows (like `distinct()`), so the second copy of sale 7 is removed.

</details>

### Problem 4 (easy). Find orphan stores with a left anti join

**Task:** Find the sales rows whose `store_id` does not exist in the store master list.

**Data:** `sales_df`, `stores_df`

<details>
<summary>Hint</summary>

A left anti join keeps left rows that have **no** match on the right.

</details>

<details>
<summary>Solution</summary>

```python
orphans_df = sales_df.join(stores_df, on="store_id", how="left_anti")
orphans_df.select("sale_id", "sale_date", "store_id", "amount").show()
```

**Output:**

```text
+-------+----------+--------+------+
|sale_id| sale_date|store_id|amount|
+-------+----------+--------+------+
|     11|2025-03-03|     999|120.00|
+-------+----------+--------+------+
```

**Why it works:** `left_anti` returns only the sales columns of rows with no matching store, so store 999 stands out at once.

</details>

### Problem 5 (easy). Find stock-outs

**Task:** List every store-SKU pair whose on-hand stock is 0.

**Data:** `inventory_df`

<details>
<summary>Hint</summary>

A simple filter on `on_hand_qty`.

</details>

<details>
<summary>Solution</summary>

```python
inventory_df.filter(F.col("on_hand_qty") == 0).show()
```

**Output:**

```text
+-------------+--------+------+-----------+
|snapshot_date|store_id|sku_id|on_hand_qty|
+-------------+--------+------+-----------+
|   2025-03-03|     102|SKU003|          0|
+-------------+--------+------+-----------+
```

**Why it works:** A **stock-out** means a store has none of a product left; store 102 has no eggs (SKU003) on 2025-03-03.

</details>

### Problem 6 (easy). RDD word count

**Task:** Using the RDD API, count how often each word appears in these three lines, most frequent first: `"milk bread eggs"`, `"milk rice"`, `"milk apples bread"`.

**Data:** an inline Python list

<details>
<summary>Hint</summary>

`parallelize` → `flatMap` (split into words) → `map` to `(word, 1)` → `reduceByKey` (add) → sort.

</details>

<details>
<summary>Solution</summary>

```python
lines = ["milk bread eggs", "milk rice", "milk apples bread"]
counts = (
    spark.sparkContext.parallelize(lines)
    .flatMap(lambda line: line.split(" "))
    .map(lambda word: (word, 1))
    .reduceByKey(lambda a, b: a + b)
    .sortBy(lambda pair: (-pair[1], pair[0]))
    .collect()
)
print(counts)
```

**Output:**

```text
[('milk', 3), ('bread', 2), ('apples', 1), ('eggs', 1), ('rice', 1)]
```

**Why it works:** `flatMap` turns each line into many words, and `reduceByKey` adds the 1s per word. Sorting by negative count, then by word, gives a stable order for ties.

</details>

### Problem 7 (medium). Split valid and quarantined rows

**Task:** Apply the standard cleaning rules. Remove exact duplicates, then tag rows with a null qty or amount, or an unknown store, with a `reject_reason`. Build `quarantine_df` and `clean_sales_df` (good rows, with the store's `region`), and print their counts.

**Data:** `sales_df`, `stores_df`

<details>
<summary>Hint</summary>

A left join to stores keeps unknown stores with a `NULL` region. A `when` chain with no `otherwise` returns `NULL` for good rows.

</details>

<details>
<summary>Solution</summary>

```python
checked_df = (
    sales_df.dropDuplicates()
    .join(stores_df.select("store_id", "region"), on="store_id", how="left")
    .withColumn(
        "reject_reason",
        F.when(F.col("qty").isNull() | F.col("amount").isNull(), "missing qty or amount")
         .when(F.col("region").isNull(), "unknown store"),
    )
)
quarantine_df = checked_df.filter(F.col("reject_reason").isNotNull())
clean_sales_df = checked_df.filter(F.col("reject_reason").isNull()).drop("reject_reason")

print("clean:", clean_sales_df.count(), "| quarantined:", quarantine_df.count())
quarantine_df.select("sale_id", "store_id", "reject_reason").orderBy("sale_id").show(truncate=False)
```

**Output:**

```text
clean: 9 | quarantined: 2
+-------+--------+---------------------+
|sale_id|store_id|reject_reason        |
+-------+--------+---------------------+
|8      |101     |missing qty or amount|
|11     |999     |unknown store        |
+-------+--------+---------------------+
```

**Why it works:** Every row is either clean or quarantined with a reason, so nothing is lost: 12 raw = 9 clean + 2 quarantined + 1 duplicate removed.

</details>

### Problem 8 (medium). Totals per store, per date and per category

**Task:** Using the clean rows, compute the total amount per store, per sale date, and per product category (highest category first).

**Data:** `clean_sales_df`, `products_df`

<details>
<summary>Hint</summary>

Three `groupBy(...).agg(F.sum("amount"))` calls; join `products_df` for the category.

</details>

<details>
<summary>Solution</summary>

```python
clean_sales_df.groupBy("store_id").agg(F.sum("amount").alias("total_amount")).orderBy("store_id").show()
clean_sales_df.groupBy("sale_date").agg(F.sum("amount").alias("total_amount")).orderBy("sale_date").show()
(
    clean_sales_df.join(products_df, on="sku_id")
    .groupBy("category").agg(F.sum("amount").alias("total_amount"))
    .orderBy(F.col("total_amount").desc())
    .show()
)
```

**Output:**

```text
+--------+------------+
|store_id|total_amount|
+--------+------------+
|     101|     1520.00|
|     102|     1380.00|
|     103|     1590.00|
+--------+------------+

+----------+------------+
| sale_date|total_amount|
+----------+------------+
|2025-03-01|     1980.00|
|2025-03-02|     1620.00|
|2025-03-03|      890.00|
+----------+------------+

+--------+------------+
|category|total_amount|
+--------+------------+
|   Dairy|     2700.00|
| Grocery|     1050.00|
| Produce|      540.00|
|  Bakery|      200.00|
+--------+------------+
```

**Why it works:** Each grouping adds up the same 9 clean rows in a different way, so every result totals 4,490.00.

</details>

### Problem 9 (medium). Percent of total per store

**Task:** For each store, show its total and its share of all clean sales, as a percentage with 2 decimals.

**Data:** `clean_sales_df`

<details>
<summary>Hint</summary>

`F.sum("total_amount").over(Window.partitionBy())` puts the grand total on every row.

</details>

<details>
<summary>Solution</summary>

```python
store_totals_df = clean_sales_df.groupBy("store_id").agg(F.sum("amount").alias("total_amount"))
(
    store_totals_df
    .withColumn("pct_of_total",
                F.round(F.col("total_amount") * 100 / F.sum("total_amount").over(Window.partitionBy()), 2))
    .orderBy("store_id")
    .show()
)
```

**Output:**

```text
+--------+------------+------------+
|store_id|total_amount|pct_of_total|
+--------+------------+------------+
|     101|     1520.00|       33.85|
|     102|     1380.00|       30.73|
|     103|     1590.00|       35.41|
+--------+------------+------------+
```

**Why it works:** An empty `partitionBy()` makes one window over all rows, so each row sees the grand total of 4,490.00. The shares add up to 99.99 because of rounding. (A window over all rows runs in one partition, which is fine here because the input is a tiny aggregate.)

</details>

### Problem 10 (medium). Pivot sales by category

**Task:** Build a table with one row per store and one column per category, holding the total amount; show 0 where a store sold nothing in a category.

**Data:** `clean_sales_df`, `products_df`

<details>
<summary>Hint</summary>

`groupBy("store_id").pivot("category", [list of values]).agg(...)`, then `na.fill(0)`.

</details>

<details>
<summary>Solution</summary>

```python
(
    clean_sales_df.join(products_df, on="sku_id")
    .groupBy("store_id")
    .pivot("category", ["Bakery", "Dairy", "Grocery", "Produce"])
    .agg(F.sum("amount"))
    .na.fill(0)
    .orderBy("store_id")
    .show()
)
```

**Output:**

```text
+--------+------+-------+-------+-------+
|store_id|Bakery|  Dairy|Grocery|Produce|
+--------+------+-------+-------+-------+
|     101|200.00|1320.00|   0.00|   0.00|
|     102|  0.00|1380.00|   0.00|   0.00|
|     103|  0.00|   0.00|1050.00| 540.00|
+--------+------+-------+-------+-------+
```

**Why it works:** `pivot` turns category values into columns. Listing the values yourself saves Spark an extra pass to find them, and `na.fill(0)` replaces the empty cells.

</details>

### Problem 11 (medium). Top SKU per store

**Task:** For each store, find the SKU with the highest total amount.

**Data:** `clean_sales_df`

<details>
<summary>Hint</summary>

Total per store and SKU first, then `row_number()` over a window partitioned by store, ordered by the total descending.

</details>

<details>
<summary>Solution</summary>

```python
sku_totals_df = clean_sales_df.groupBy("store_id", "sku_id").agg(F.sum("amount").alias("sku_amount"))
best_first = Window.partitionBy("store_id").orderBy(F.col("sku_amount").desc(), F.col("sku_id"))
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

**Why it works:** `row_number` gives 1 to the best SKU in each store; `sku_id` as a tie-breaker keeps the result stable if two SKUs ever tie.

</details>

### Problem 12 (medium). Running total per store

**Task:** Compute daily totals per store, then a running total within each store, by date.

**Data:** `clean_sales_df`

<details>
<summary>Hint</summary>

Frame: `rowsBetween(Window.unboundedPreceding, Window.currentRow)`.

</details>

<details>
<summary>Solution</summary>

```python
daily_df = clean_sales_df.groupBy("store_id", "sale_date").agg(F.sum("amount").alias("daily_amount"))
running = (
    Window.partitionBy("store_id").orderBy("sale_date")
    .rowsBetween(Window.unboundedPreceding, Window.currentRow)
)
daily_df.withColumn("running_total", F.sum("daily_amount").over(running)) \
    .orderBy("store_id", "sale_date").show()
```

**Output:**

```text
+--------+----------+------------+-------------+
|store_id| sale_date|daily_amount|running_total|
+--------+----------+------------+-------------+
|     101|2025-03-01|      800.00|       800.00|
|     101|2025-03-02|      720.00|      1520.00|
|     102|2025-03-01|      480.00|       480.00|
|     102|2025-03-02|      360.00|       840.00|
|     102|2025-03-03|      540.00|      1380.00|
|     103|2025-03-01|      700.00|       700.00|
|     103|2025-03-02|      540.00|      1240.00|
|     103|2025-03-03|      350.00|      1590.00|
+--------+----------+------------+-------------+
```

**Why it works:** The window restarts for each store and adds every earlier day to the current one; each store's last running total equals its store total.

</details>

### Problem 13 (medium). Day-over-day change with `lag`

**Task:** For each store and day, show the previous day's amount and the change from it.

**Data:** `daily_df` from Problem 12

<details>
<summary>Hint</summary>

`F.lag("daily_amount", 1)` over a window partitioned by store and ordered by date.

</details>

<details>
<summary>Solution</summary>

```python
by_day = Window.partitionBy("store_id").orderBy("sale_date")
(
    daily_df
    .withColumn("prev_day_amount", F.lag("daily_amount", 1).over(by_day))
    .withColumn("change", F.col("daily_amount") - F.col("prev_day_amount"))
    .orderBy("store_id", "sale_date")
    .show()
)
```

**Output:**

```text
+--------+----------+------------+---------------+-------+
|store_id| sale_date|daily_amount|prev_day_amount| change|
+--------+----------+------------+---------------+-------+
|     101|2025-03-01|      800.00|           NULL|   NULL|
|     101|2025-03-02|      720.00|         800.00| -80.00|
|     102|2025-03-01|      480.00|           NULL|   NULL|
|     102|2025-03-02|      360.00|         480.00|-120.00|
|     102|2025-03-03|      540.00|         360.00| 180.00|
|     103|2025-03-01|      700.00|           NULL|   NULL|
|     103|2025-03-02|      540.00|         700.00|-160.00|
|     103|2025-03-03|      350.00|         540.00|-190.00|
+--------+----------+------------+---------------+-------+
```

**Why it works:** `lag` reads the previous row inside each store's window. The first day has no previous row, so the change is `NULL`, not 0.

</details>

### Problem 14 (medium). Keep the latest record per `sale_id`

**Task:** A store resent sale 5 later with a corrected qty of 13 and amount 780.00. Combine the original rows (loaded at 2025-03-04 02:00:00) with the correction (loaded at 2025-03-04 09:30:00), and keep only the latest record per `sale_id`.

**Data:** `sales_df` plus one inline correction row

<details>
<summary>Hint</summary>

Add a `loaded_at` column to both sides, `unionByName` them, then `row_number()` over `partitionBy("sale_id").orderBy(loaded_at desc)` and keep 1.

</details>

<details>
<summary>Solution</summary>

```python
from decimal import Decimal
import datetime

correction_df = spark.createDataFrame(
    [(5, datetime.date(2025, 3, 2), 101, "SKU001", 13, Decimal("780.00"))],
    schema="sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)",
)
all_versions_df = (
    sales_df.withColumn("loaded_at", F.to_timestamp(F.lit("2025-03-04 02:00:00")))
    .unionByName(correction_df.withColumn("loaded_at", F.to_timestamp(F.lit("2025-03-04 09:30:00"))))
)
newest_first = Window.partitionBy("sale_id").orderBy(F.col("loaded_at").desc())
latest_df = (
    all_versions_df
    .withColumn("rn", F.row_number().over(newest_first))
    .filter(F.col("rn") == 1)
    .drop("rn")
)
print("rows:", all_versions_df.count(), "->", latest_df.count())
latest_df.filter(F.col("sale_id").isin(5, 7)).select("sale_id", "qty", "amount", "loaded_at").orderBy("sale_id").show()
```

**Output:**

```text
rows: 13 -> 11
+-------+---+------+-------------------+
|sale_id|qty|amount|          loaded_at|
+-------+---+------+-------------------+
|      5| 13|780.00|2025-03-04 09:30:00|
|      7|  3|540.00|2025-03-04 02:00:00|
+-------+---+------+-------------------+
```

**Why it works:** Each `sale_id` keeps only its newest version: sale 5 now has the correction, and the two identical copies of sale 7 collapse into one. 13 rows become 11, one per `sale_id`.

</details>

### Problem 15 (medium). Days of cover

**Task:** Join inventory with the forecast and compute **days of cover** (on-hand stock ÷ forecast daily demand), rounded to 2 decimals, lowest first.

**Data:** `inventory_df`, `forecast_df`

<details>
<summary>Hint</summary>

Join on both `store_id` and `sku_id`: pass a list to `on=`.

</details>

<details>
<summary>Solution</summary>

```python
(
    inventory_df.join(forecast_df, on=["store_id", "sku_id"])
    .withColumn("days_of_cover", F.round(F.col("on_hand_qty") / F.col("forecast_qty"), 2))
    .select("store_id", "sku_id", "on_hand_qty", "forecast_qty", "days_of_cover")
    .orderBy("days_of_cover")
    .show()
)
```

**Output:**

```text
+--------+------+-----------+---------------+-------------+
|store_id|sku_id|on_hand_qty|   forecast_qty|days_of_cover|
+--------+------+-----------+---------------+-------------+
|     102|SKU003|          0| 4.333333333333|          0.0|
|     101|SKU002|          4| 4.999999999999|          0.8|
|     103|SKU005|          6| 3.005000000001|          2.0|
|     101|SKU001|         25|11.276543219876|         2.22|
|     102|SKU001|         30| 8.660254037844|         3.46|
|     103|SKU004|         12| 1.666666666667|          7.2|
+--------+------+-----------+---------------+-------------+
```

**Why it works:** Days of cover says how many days the current stock lasts at the forecast rate. Store 102 has 0 days of eggs (the stock-out from Problem 5), and store 101's bread runs out within a day. The retail meaning is explained in [Retail metrics and reports](../01_Retail_Domain_Basics/03_Retail_Metrics_And_Reports.md).

</details>

### Problem 16 (hard). Decimal-safe truncation vs round

**Task:** For `safety_stock_qty`, show three versions side by side: truncation with plain `floor` on the double, decimal-safe truncation to 2 places stored as `DECIMAL(18,2)`, and normal rounding to 2 places. Which row shows the float trap?

**Data:** `forecast_df`

<details>
<summary>Hint</summary>

Cast to `decimal(24,12)` (a scale that holds every digit) **before** multiplying by 100 and taking `floor`; cast the result to `decimal(18,2)`.

</details>

<details>
<summary>Solution</summary>

```python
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

**Why it works:** The last row shows the float trap: as a double, 1.13 × 100 is 112.99999999999999, so plain `floor` gives 1.12. Casting to a decimal first keeps 1.13 exact. Truncation and rounding also differ for 4.918… and 0.707…. See [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md) for why the scale is `decimal(24,12)`, and [Project: Precision Truncate in the Safety Stock merger](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md) for the project story.

</details>

### Problem 17 (hard). Read an `explain()` plan and spot the broadcast

**Task:** Join `clean_sales_df` (from Problem 7) with `products_df`, call `explain()`, and answer: how many joins does the plan contain, which strategy does each use, and where is the only shuffle?

**Data:** `clean_sales_df`, `products_df`

<details>
<summary>Hint</summary>

Search the plan for `Join` and for `Exchange`. Remember that `clean_sales_df` already contains a join and a `dropDuplicates`.

</details>

<details>
<summary>Solution</summary>

```python
enriched_df = clean_sales_df.join(products_df, on="sku_id", how="inner")
enriched_df.explain()
```

**Example output (trimmed to the key lines; the numbers after `#` differ on your machine):**

```text
AdaptiveSparkPlan isFinalPlan=false
+- BroadcastHashJoin [sku_id#20], [sku_id#4], Inner, BuildRight, false, false
   :- Filter CASE WHEN (isnull(qty#21) OR isnull(amount#22)) THEN false WHEN isnull(region#3) THEN false ELSE true END
   :  +- BroadcastHashJoin [store_id#19], [store_id#0], LeftOuter, BuildRight, false, false
   :     :- HashAggregate(keys=[sale_id#17, sale_date#18, store_id#19, sku_id#20, qty#21, amount#22], functions=[])
   :     :  +- Exchange hashpartitioning(sale_id#17, sale_date#18, store_id#19, sku_id#20, qty#21, amount#22, 200)
   :     +- BroadcastExchange HashedRelationBroadcastMode(...)
   +- BroadcastExchange HashedRelationBroadcastMode(...)
```

**Why it works:** There are two joins, and both are `BroadcastHashJoin`: the left join to stores (from Problem 7) and the inner join to products. `BuildRight` means the right side, the small table, is the one broadcast. The only `Exchange` (shuffle) comes from `dropDuplicates`, which must bring identical rows together. Spark chose the broadcasts by itself because both master tables are far below the 10 MB threshold.

</details>

### Problem 18 (hard). Write partitioned Parquet with dynamic overwrite

**Task:** Write `clean_sales_df` as Parquet, partitioned by `sale_date`, with exactly one file per date folder, so that a re-run of one date replaces only that date. Do not run the write; describe the folder layout it creates.

**Data:** `clean_sales_df`

<details>
<summary>Hint</summary>

Set `spark.sql.sources.partitionOverwriteMode` to `dynamic`, `repartition("sale_date")` before the write, then `mode("overwrite")` and `partitionBy("sale_date")`.

</details>

<details>
<summary>Solution</summary>

```python
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")
(
    clean_sales_df
    .repartition("sale_date")
    .write
    .mode("overwrite")
    .partitionBy("sale_date")
    .parquet("output/clean_sales")
)
```

**Folder layout it creates:**

```text
output/clean_sales/
├── sale_date=2025-03-01/
│   └── part-00000-<id>.snappy.parquet
├── sale_date=2025-03-02/
│   └── part-00000-<id>.snappy.parquet
└── sale_date=2025-03-03/
    └── part-00000-<id>.snappy.parquet
```

**Why it works:** `repartition("sale_date")` puts all rows of a date in one task, so each folder gets one file. Dynamic overwrite replaces only the dates present in the DataFrame, so re-running one day never deletes the others. In a test run, this write produced exactly the layout above and read back 9 rows. Notice there is no `_SUCCESS` file at the top: with dynamic overwrite, Spark writes through a temporary staging folder, and in that test the marker was not created. Do not rely on `_SUCCESS` for jobs like this; rely on the job status and the validation step.

</details>

---
⬅️ Previous: [Performance tuning and troubleshooting](07_Performance_Tuning_And_Troubleshooting.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](09_Cheat_Sheet.md)
