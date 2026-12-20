# DataFrame Transformations

> **Group:** 06 · Apache Spark and PySpark · **Lesson 4 of 7** · **Study time:** about 50 minutes
>
> **You will learn:**
> - how to choose, add, rename and drop columns, and how to filter rows
> - conditional columns, casts, string and date functions, and null handling
> - how to remove duplicates, sort, and aggregate with `groupBy` and `agg`
> - every join type, how to avoid ambiguous columns, and how to combine DataFrames safely
> - how to build the complete cleaning step: 12 raw rows in, 9 clean rows out

## 1. The big picture, in plain words

Transformations are the "T" in ETL. Each one takes a DataFrame and returns a **new** DataFrame; the original never changes. You chain them one after another to clean and shape the data. Remember from [lesson 2](02_RDDs_DataFrames_And_Lazy_Evaluation.md) that they are lazy: nothing runs until an action such as `show()`.

> 💡 **Analogy:** A pipeline is a factory line. Raw material comes in, gets cleaned and shaped at each station, and leaves as a packed product. Each transformation is one station: one small, clear job.

This lesson is long because it is the toolbox you will use every day. Type and run each block. Every example uses the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)).

## 2. Setup: the three practice tables

All later examples use these three DataFrames. The schemas are short DDL strings (see [Reading, writing and schemas](03_Reading_Writing_And_Schemas.md)).

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv(
    "sample_data/sales.csv", header=True,
    schema="sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2)",
)
stores_df = spark.read.csv(
    "sample_data/stores.csv", header=True,
    schema="store_id INT, store_name STRING, city STRING, region STRING",
)
products_df = spark.read.csv(
    "sample_data/products.csv", header=True,
    schema="sku_id STRING, product_name STRING, category STRING, unit_price DECIMAL(10,2)",
)
print("sales:", sales_df.count(), "| stores:", stores_df.count(), "| products:", products_df.count())
```

**Output:**

```text
sales: 12 | stores: 3 | products: 5
```

## 3. Choosing and shaping columns

| Method | What it does |
|---|---|
| `select(...)` | Keep only the listed columns or expressions |
| `selectExpr(...)` | Same, but each expression is a SQL string |
| `withColumn(name, expr)` | Add a column, or replace one with the same name |
| `withColumnRenamed(old, new)` | Rename a column |
| `drop(...)` | Remove columns |

```python
shaped_df = (
    sales_df
    .select("sale_id", "store_id", "sku_id", "qty", "amount")
    .withColumn("price_per_unit", F.round(F.col("amount") / F.col("qty"), 2))
    .withColumnRenamed("amount", "sales_amount")
    .drop("sale_id")
)
shaped_df.show(3)
```

**Output:**

```text
+--------+------+---+------------+--------------+
|store_id|sku_id|qty|sales_amount|price_per_unit|
+--------+------+---+------------+--------------+
|     101|SKU001| 10|      600.00|         60.00|
|     101|SKU002|  5|      200.00|         40.00|
|     102|SKU001|  8|      480.00|         60.00|
+--------+------+---+------------+--------------+
only showing top 3 rows
```

`F.col("amount")` refers to a column. You may also see `sales_df["amount"]` or `sales_df.amount`; they mean the same thing, but `F.col` works everywhere, even before the DataFrame has a name. The same derived column as a SQL string would be `sales_df.selectExpr("sale_id", "round(amount / qty, 2) AS price_per_unit")`.

## 4. Filtering rows

`filter` and `where` are the same method. Combine conditions with `&` (and), `|` (or) and `~` (not), and put **each condition in brackets**, because Python evaluates `&` before `>=`.

```python
sales_df.filter(
    (F.col("amount") >= 500) & F.col("store_id").isin(101, 103)
).select("sale_id", "store_id", "amount").show()

sales_df.where("qty BETWEEN 3 AND 5").select("sale_id", "qty").show()   # a SQL string works too
```

**Output:**

```text
+-------+--------+------+
|sale_id|store_id|amount|
+-------+--------+------+
|      1|     101|600.00|
|      4|     103|700.00|
|      5|     101|720.00|
|      7|     103|540.00|
|      7|     103|540.00|
+-------+--------+------+

+-------+---+
|sale_id|qty|
+-------+---+
|      2|  5|
|      6|  4|
|      7|  3|
|      7|  3|
+-------+---+
```

> ⚠️ **Common mistake:** Writing Python's `and` / `or` between column conditions, or forgetting the brackets: `F.col("amount") >= 500 & F.col("qty") > 2` fails or gives the wrong result. Always write `(cond1) & (cond2)`.

## 5. Conditional columns with `when` and `otherwise`

`F.when(...).when(...).otherwise(...)` is the DataFrame version of SQL's `CASE WHEN`. The first true condition wins.

```python
sales_df.filter(F.col("sale_id").isin(1, 2, 3, 8)).select(
    "sale_id", "amount",
    F.when(F.col("amount").isNull(), "missing")
     .when(F.col("amount") >= 600, "large")
     .when(F.col("amount") >= 300, "medium")
     .otherwise("small").alias("size_band"),
).show()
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

Check for `NULL` first. Without that line, sale 8 would fall through to `otherwise` and be called "small", which is wrong.

## 6. Casts, strings and dates

### Casting types

`cast` changes a column's type, for example `F.col("store_id").cast("string")`. What happens with a value that cannot be converted depends on the Spark version. Spark 4 turns on **ANSI mode** by default (strict SQL rules), so `cast` stops the job with a `CAST_INVALID_INPUT` error. Spark 3.5, as on Dataproc image 2.2, quietly returns `NULL`. **`try_cast`** returns `NULL` in both versions, so your code behaves the same everywhere:

```python
raw_df = spark.createDataFrame([("10",), ("five",)], ["qty_text"])
raw_df.select("qty_text", F.expr("try_cast(qty_text AS INT)").alias("qty")).show()
```

**Output:**

```text
+--------+----+
|qty_text| qty|
+--------+----+
|      10|  10|
|    five|NULL|
+--------+----+
```

### Cleaning text and dates

Raw files often have extra spaces, mixed case and odd date formats. This is the **cleansing** and **standardization** you learned in [ETL, ELT and data transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md):

```python
messy_df = spark.createDataFrame(
    [("  sku001 ", " pune", "01/03/2025"), ("SKU002", "PUNE ", "02/03/2025")],
    ["raw_sku", "raw_city", "raw_date"],
)
messy_df.select(
    F.upper(F.trim("raw_sku")).alias("sku_id"),
    F.initcap(F.trim("raw_city")).alias("city"),
    F.to_date("raw_date", "dd/MM/yyyy").alias("sale_date"),
).show()
```

**Output:**

```text
+------+----+----------+
|sku_id|city| sale_date|
+------+----+----------+
|SKU001|Pune|2025-03-01|
|SKU002|Pune|2025-03-02|
+------+----+----------+
```

`to_date` needs the pattern of the incoming text: `dd/MM/yyyy` means day, month, then a 4-digit year. Here are the functions you will use most:

| Need | Function |
|---|---|
| Remove spaces | `F.trim`, `F.ltrim`, `F.rtrim` |
| Change case | `F.upper`, `F.lower`, `F.initcap` |
| Join strings | `F.concat`, `F.concat_ws(" - ", ...)` (with a separator) |
| Part of a string | `F.substring(col, start, length)` (positions start at 1) |
| Replace by pattern | `F.regexp_replace(col, "SKU", "")` |
| Text to date | `F.to_date(col, "dd/MM/yyyy")` |
| Date to text | `F.date_format(col, "yyyy-MM")` |
| Parts of a date | `F.year`, `F.month`, `F.dayofmonth`, `F.dayofweek` |
| Date arithmetic | `F.date_add`, `F.date_sub`, `F.datediff`, `F.add_months` |
| Today's date | `F.current_date()` |

Date functions work on real date columns:

```python
sales_df.select(
    "sale_id", "sale_date",
    F.date_format("sale_date", "EEEE").alias("day_name"),
    F.date_add("sale_date", 1).alias("next_day"),
    F.datediff(F.lit("2025-03-31").cast("date"), F.col("sale_date")).alias("days_to_month_end"),
).show(2)
```

**Output:**

```text
+-------+----------+--------+----------+-----------------+
|sale_id| sale_date|day_name|  next_day|days_to_month_end|
+-------+----------+--------+----------+-----------------+
|      1|2025-03-01|Saturday|2025-03-02|               30|
|      2|2025-03-01|Saturday|2025-03-02|               30|
+-------+----------+--------+----------+-----------------+
only showing top 2 rows
```

## 7. Handling nulls

First, measure the problem. This one-liner counts the nulls in every column (it turns each "is null" into 1 or 0 and sums them):

```python
sales_df.select([F.sum(F.col(c).isNull().cast("int")).alias(c) for c in sales_df.columns]).show()
print("after na.drop:", sales_df.na.drop(subset=["qty", "amount"]).count())
```

**Output:**

```text
+-------+---------+--------+------+---+------+
|sale_id|sale_date|store_id|sku_id|qty|amount|
+-------+---------+--------+------+---+------+
|      0|        0|       0|     0|  1|     1|
+-------+---------+--------+------+---+------+

after na.drop: 11
```

Your null tools:

| Tool | What it does |
|---|---|
| `F.col("qty").isNull()` / `.isNotNull()` | Test for null in a filter or `when` |
| `df.na.drop(subset=[...])` | Drop rows with a null in the listed columns |
| `df.na.fill({"qty": 0})` | Replace nulls with a fixed value, per column |
| `F.coalesce(F.col("a"), F.lit(0))` | Return the first non-null value |

> ⚠️ **Common mistake:** Filling a missing qty with 0 "to make the job pass". Sale 8 would then look like a real sale of zero packets, and nobody would know the data was broken. Required values that are missing go to quarantine; fill only values with a business-approved default.

## 8. Duplicates: `distinct` vs `dropDuplicates`

```python
print("all rows:", sales_df.count())
print("distinct():", sales_df.distinct().count())
print("dropDuplicates():", sales_df.dropDuplicates().count())
print("dropDuplicates(['sale_id']):", sales_df.dropDuplicates(["sale_id"]).count())
```

**Output:**

```text
all rows: 12
distinct(): 11
dropDuplicates(): 11
dropDuplicates(['sale_id']): 11
```

- `distinct()` and `dropDuplicates()` with no arguments do the same thing: remove rows that are identical in **every** column.
- `dropDuplicates(["sale_id"])` keeps one row per `sale_id`, even if other columns differ. But it keeps **any** one of them, not the newest. To keep the latest record per key, use a window function (see [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md)).

Both are wide transformations: Spark must shuffle rows with the same values together.

## 9. Sorting and aggregating

`orderBy` sorts. Use `F.col("amount").desc()` for descending order, and `asc_nulls_last()` or `desc_nulls_last()` to control where nulls go. A global sort is a wide transformation, so sort only when you need it, usually at the end.

`groupBy(...).agg(...)` groups rows and computes totals. Always name results with `alias`. Watch how the count functions treat nulls:

```python
sales_df.agg(
    F.count("*").alias("all_rows"),
    F.count("qty").alias("rows_with_qty"),
    F.countDistinct("sale_id").alias("distinct_sale_ids"),
    F.sum("amount").alias("raw_total"),
).show()

(
    products_df
    .groupBy("category")
    .agg(F.count("*").alias("num_products"), F.avg("unit_price").alias("avg_price"),
         F.max("unit_price").alias("max_price"))
    .orderBy(F.col("avg_price").desc())
    .show()
)
```

**Output:**

```text
+--------+-------------+-----------------+---------+
|all_rows|rows_with_qty|distinct_sale_ids|raw_total|
+--------+-------------+-----------------+---------+
|      12|           11|               11|  5150.00|
+--------+-------------+-----------------+---------+

+--------+------------+----------+---------+
|category|num_products| avg_price|max_price|
+--------+------------+----------+---------+
| Grocery|           1|350.000000|   350.00|
| Produce|           1|180.000000|   180.00|
|   Dairy|           2| 75.000000|    90.00|
|  Bakery|           1| 40.000000|    40.00|
+--------+------------+----------+---------+
```

`count("*")` counts all rows; `count("qty")` skips the null; `sum` ignores the null amount, so the raw total is 5,150.00 (it still includes the duplicate and the unknown store). `GROUP BY` ideas are explained in [Aggregations and GROUP BY](../03_SQL_and_MySQL/02_Aggregations_And_Group_By.md).

## 10. Joins

The syntax is `left_df.join(right_df, on="key", how="type")`. The join ideas are the same as in SQL (see [Joins](../03_SQL_and_MySQL/03_Joins.md)). Here is what each type returns when you join the 12 raw sales rows to the 3 stores on `store_id`:

| `how=` | Keeps | Rows here |
|---|---|---|
| `"inner"` | Only matching rows | 11 (store 999 has no match) |
| `"left"` | All sales; store columns are NULL when no match | 12 |
| `"right"` | All stores; sales columns are NULL when no match | 11 |
| `"full"` | Everything from both sides | 12 |
| `"left_semi"` | Sales that **have** a match; only the sales columns | 11 |
| `"left_anti"` | Sales that have **no** match; only the sales columns | 1 |
| `crossJoin` | Every row with every row | 3 stores × 5 products = 15 |

The **left anti join** is the cleanest way to find **orphan** rows (rows whose key is missing from the master table):

```python
sales_df.join(stores_df, on="store_id", how="left_anti").select("sale_id", "store_id", "amount").show()
```

**Output:**

```text
+-------+--------+------+
|sale_id|store_id|amount|
+-------+--------+------+
|     11|     999|120.00|
+-------+--------+------+
```

A cross join looks useless at first, but it builds a full grid, for example every store × every product, so that you can spot pairs with no sales at all.

### Ambiguous columns after a join

If you join with a condition, both `store_id` columns survive, and Spark cannot tell which one you mean:

```python
joined_df = sales_df.join(stores_df, sales_df["store_id"] == stores_df["store_id"], "inner")
joined_df.select("store_id").show()
```

**Example output (the error text differs slightly between versions):**

```text
AnalysisException: [AMBIGUOUS_REFERENCE] Reference `store_id` is ambiguous, could be: [`store_id`, `store_id`].
```

Three fixes:

1. **Join on the column name**, `on="store_id"` (or a list of names). Spark keeps a single `store_id` column. This is the simplest fix when the key names match.
2. **Give each DataFrame an alias** and qualify the columns: `sales_df.alias("s").join(stores_df.alias("st"), F.col("s.store_id") == F.col("st.store_id")).select("s.sale_id", "st.region")`.
3. **Drop or rename** one of the columns right after the join.

## 11. `union` vs `unionByName`

Both stack two DataFrames on top of each other, like SQL's `UNION ALL` (neither removes duplicates). The difference is how columns are matched:

```python
day1_df = spark.createDataFrame([("101", "SKU001")], ["store_id", "sku_id"])
day2_df = spark.createDataFrame([("SKU002", "102")], ["sku_id", "store_id"])   # columns in another order

day1_df.union(day2_df).show()         # matches by POSITION
day1_df.unionByName(day2_df).show()   # matches by NAME
```

**Output:**

```text
+--------+------+
|store_id|sku_id|
+--------+------+
|     101|SKU001|
|  SKU002|   102|
+--------+------+

+--------+------+
|store_id|sku_id|
+--------+------+
|     101|SKU001|
|     102|SKU002|
+--------+------+
```

`union` silently put `SKU002` into the `store_id` column. Use `unionByName` whenever files might arrive with columns in a different order. Add `allowMissingColumns=True` if one side lacks some columns; they are filled with `NULL`.

## 12. SQL on DataFrames: temporary views

You can register any DataFrame as a **temporary view** (a name that SQL can query, valid until the SparkSession ends) and then use plain SQL:

```python
sales_df.createOrReplaceTempView("sales")
spark.sql("SELECT store_id, COUNT(*) AS num_rows FROM sales GROUP BY store_id ORDER BY store_id").show()
```

**Output:**

```text
+--------+--------+
|store_id|num_rows|
+--------+--------+
|     101|       4|
|     102|       3|
|     103|       4|
|     999|       1|
+--------+--------+
```

Both styles produce the same plan and the same speed, so pick whichever is clearer for the step. More on Spark SQL in [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md).

## 13. Putting it together: the complete cleaning step

Now let's apply the standard cleaning rules: remove exact duplicates, send rows with a null qty or amount and rows from unknown stores to quarantine with a reason, then enrich the clean rows with the product category.

```python
# Step 1: remove exact duplicates
deduped_df = sales_df.dropDuplicates()

# Step 2: tag bad rows with a reason (a left join keeps unknown stores, with a NULL region)
checked_df = (
    deduped_df
    .join(stores_df.select("store_id", "region"), on="store_id", how="left")
    .withColumn(
        "reject_reason",
        F.when(F.col("qty").isNull() | F.col("amount").isNull(), "missing qty or amount")
         .when(F.col("region").isNull(), "unknown store"),
    )
)
quarantine_df = checked_df.filter(F.col("reject_reason").isNotNull())

# Step 3: keep good rows and add the product category
clean_sales_df = (
    checked_df
    .filter(F.col("reject_reason").isNull())
    .drop("reject_reason")
    .join(products_df.select("sku_id", "category"), on="sku_id", how="inner")
)

print("raw:", sales_df.count(), "| deduped:", deduped_df.count(),
      "| quarantined:", quarantine_df.count(), "| clean:", clean_sales_df.count())
quarantine_df.select("sale_id", "store_id", "reject_reason").orderBy("sale_id").show(truncate=False)
```

**Output:**

```text
raw: 12 | deduped: 11 | quarantined: 2 | clean: 9
+-------+--------+---------------------+
|sale_id|store_id|reject_reason        |
+-------+--------+---------------------+
|8      |101     |missing qty or amount|
|11     |999     |unknown store        |
+-------+--------+---------------------+
```

A `when` chain with no `otherwise` returns `NULL` when no condition is true, so good rows get a `NULL` reason. Now the totals:

```python
clean_sales_df.agg(F.sum("amount").alias("clean_total"), F.sum("qty").alias("clean_qty")).show()

(
    clean_sales_df
    .groupBy("store_id")
    .agg(F.sum("amount").alias("total_amount"), F.count("*").alias("num_sales"))
    .orderBy("store_id")
    .show()
)

clean_sales_df.createOrReplaceTempView("clean_sales")
spark.sql("""
    SELECT category, SUM(amount) AS total_amount
    FROM clean_sales
    GROUP BY category
    ORDER BY total_amount DESC
""").show()
```

**Output:**

```text
+-----------+---------+
|clean_total|clean_qty|
+-----------+---------+
|    4490.00|       54|
+-----------+---------+

+--------+------------+---------+
|store_id|total_amount|num_sales|
+--------+------------+---------+
|     101|     1520.00|        3|
|     102|     1380.00|        3|
|     103|     1590.00|        3|
+--------+------------+---------+

+--------+------------+
|category|total_amount|
+--------+------------+
|   Dairy|     2700.00|
| Grocery|     1050.00|
| Produce|      540.00|
|  Bakery|      200.00|
+--------+------------+
```

These are the reference numbers: 9 clean rows, a clean total of 4,490.00, 54 units, store 103 the highest at 1,590.00, and Dairy the top category. In production, `quarantine_df` is written to the quarantine path and `clean_sales_df` moves on to aggregation and the partitioned write.

> 🎯 **Interview tip:** When you describe cleaning, give the numbers: "Of 12 raw rows, 1 was an exact duplicate, 1 had a null qty and amount, and 1 came from an unknown store. Those 2 went to quarantine with a reason, and 9 clean rows remained." Precise counts show that you reconcile your data.

## 14. Where this shows up on your CV

> 🧾 **On your CV:** "…processes it on Google Cloud Dataproc with cleansing, deduplication, and business-rule transformations…" and "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting."

- **Cleansing:** `trim`, `upper`, `to_date`, casts and null checks; rows that fail (null qty or amount, unknown store, negative quantity) go to quarantine with a reason.
- **Deduplication:** `dropDuplicates()` for exact copies, plus "keep the latest record per `sale_id`" for resent files (lesson 5).
- **Business-rule transformations:** joining store and product master data (region, category), deriving columns, and aggregating to the daily store-SKU level with `groupBy` and `agg`.
- **Joins in your job:** the store and product tables are small, so you broadcast them (see [Partitions, shuffles, joins and caching](06_Partitions_Shuffles_Joins_And_Caching.md)).

The full job is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- `select`, `withColumn`, `withColumnRenamed` and `drop` shape columns; `filter` / `where` keep rows, with each condition in brackets.
- `when`/`otherwise` builds conditional columns; check for `NULL` first.
- Spark 4 (ANSI mode) fails on a bad `cast`; `try_cast` returns `NULL` in every version.
- `trim`, `upper`, `initcap` and `to_date(col, pattern)` standardize messy text and dates.
- `distinct()` removes fully identical rows; `dropDuplicates([key])` keeps an arbitrary row per key.
- `count("*")` counts rows; `count(col)` and `sum(col)` skip nulls.
- `left_anti` finds orphans, `left_semi` filters by existence; joining on the column name avoids ambiguous columns.
- `unionByName` matches columns by name; `union` matches by position.

## Check yourself

**1. Why does `sales_df.filter(F.col("amount") > 500 & F.col("qty") > 5)` fail, and how do you fix it?**

<details>
<summary>Show answer</summary>

Python applies `&` before `>`, so it tries to compute `500 & F.col("qty")` first. Put each condition in brackets: `sales_df.filter((F.col("amount") > 500) & (F.col("qty") > 5))`.

</details>

**2. What is the difference between `distinct()` and `dropDuplicates(["sale_id"])`?**

<details>
<summary>Show answer</summary>

`distinct()` removes rows that are identical in every column. `dropDuplicates(["sale_id"])` keeps one row per `sale_id` even when other columns differ, but which row it keeps is not defined. To keep the latest version of each sale, use `row_number()` over a window.

</details>

**3. Which join type finds sales whose `store_id` is not in the store list? Write it.**

<details>
<summary>Show answer</summary>

A left anti join: `sales_df.join(stores_df, on="store_id", how="left_anti")`. On the practice data it returns sale 11 from store 999.

</details>

**4. After `sales_df.join(stores_df, sales_df["store_id"] == stores_df["store_id"])`, selecting `"store_id"` fails. Why, and what are two fixes?**

<details>
<summary>Show answer</summary>

Joining with a condition keeps both `store_id` columns, so the name is ambiguous. Fix it by joining on the name (`on="store_id"`), which keeps one column, or by aliasing the DataFrames and selecting `F.col("s.store_id")`.

</details>

**5. Why is the raw `SUM(amount)` 5,150.00 while the clean total is 4,490.00?**

<details>
<summary>Show answer</summary>

`sum` skips the null amount of sale 8, but the raw total still includes the duplicate of sale 7 (540.00) and the sale from unknown store 999 (120.00). 5,150.00 − 540.00 − 120.00 = 4,490.00.

</details>

---
⬅️ Previous: [Reading, writing and schemas](03_Reading_Writing_And_Schemas.md) · 🏠 [Group home](README.md) · ➡️ Next: [Window functions, UDFs and Spark SQL](05_Window_Functions_UDFs_And_Spark_SQL.md)
