# Project: Precision Truncate in the Safety Stock Merger

> **Group:** 13 · Your Projects Explained · **Lesson 4 of 8** · **Study time:** about 35 minutes
>
> **You will learn:**
> - how to explain Precision Truncate in 30 seconds and in 2 minutes
> - the difference between truncating and rounding, and the floating-point trap that breaks naive truncation
> - the decimal-safe PySpark code, and the BigQuery checks that proved nothing was lost
> - why storage dropped, and how to answer "Isn't truncation data loss?"

## 1. The project in one line

A change to the Spark-based Safety Stock merger that standardizes long decimal values to 2-decimal business values by decimal-safe truncation, validated in BigQuery, which made the output smaller without losing any rows.

## 2. Your 30-second answer

> "After the forecasting step, a Spark step called the Safety Stock merger joins forecast quantities with safety stock values for each store, SKU and day. The values had long decimals, like 4.918273645123, but planners only need 2 decimals. The client's rule was to truncate, never round up. I implemented it in a decimal-safe way, casting to a decimal type before cutting, so we avoid the floating-point trap where 1.13 becomes 1.12. I validated it in BigQuery: same row count, every value within 0.01 of the original, no new nulls. The output for that table became about 25% smaller."

## 3. Your 2-minute answer

> "Fairway Stores' replenishment planning uses forecasts and safety stock for every store and SKU. The forecasting itself is owned by the forecasting side. My part comes after it: a Spark step called the Safety Stock merger joins the forecast quantities with the safety stock values per store-SKU-day, about 2 to 3 million rows a day.
>
> The values came with long decimals, like 4.918273645123. Planners and the downstream system only need 2 decimals, and the long values made files bigger and comparisons noisy. We agreed a business rule with the client: keep 2 decimals by truncating, which means cutting the extra digits and never rounding up.
>
> The obvious code, floor of the value times 100, divided by 100, has a trap. In floating point, 1.13 times 100 is 112.99999999999999, so it becomes 1.12, which is wrong. So I cast the value to a decimal type first, then truncated, and stored the result as DECIMAL(18,2).
>
> I built and validated the change through our Spark pipelines on Google Cloud. In BigQuery, I compared the old and new outputs for the same day: the same row count, so no rows were lost; every value within 0.01 of the original; no new nulls; and the totals compared. The output for this table became about 25% smaller, because 2-decimal values compress much better in Parquet. That is what 'without data loss' means: no rows lost, and every value kept to the business precision."

## 4. Business context

Replenishment planning needs two numbers for every store, SKU and day: the forecast demand and the safety stock (see [Forecasting, safety stock and replenishment](../01_Retail_Domain_Basics/02_Forecasting_Safety_Stock_And_Replenishment.md)). The forecasting models produce values such as 11.276543219876 units. Nobody sends 0.000000000001 of a milk packet, so the business works with 2 decimal places. Long decimals caused three problems:

- **Bigger files:** long, random-looking digits compress badly.
- **Noisy comparisons:** two systems could show 4.918273645123 and 4.918273645124 and flag a false mismatch.
- **Harder checks:** reports and reconciliations were harder to read and compare.

> 💡 **Analogy:** Precision truncate is like writing 4.91 instead of 4.918273645123 on a price tag: the shop only needs 2 decimal places.

## 5. Architecture

The diagram below shows where Precision Truncate sits.

```mermaid
flowchart LR
    F["Forecasting step<br/>forecasting side"] -->|"forecast qty"| M["Safety Stock merger<br/>Spark, per store-SKU-day"]
    S["Safety stock values"] -->|"safety stock qty"| M
    M --> T["Precision Truncate<br/>decimal-safe, 2 decimals"]
    T -->|"Parquet"| G[("Merged output<br/>in GCS")]
    G --> B["BigQuery checks<br/>old vs new output"]
    G --> P["Replenishment planning"]
```

## 6. What you built, step by step

1. **Agreed the rule** with the client: 2 decimals, by truncation (cut, never round up).
2. **Found the trap:** naive truncation on floating-point values gives wrong answers for some values.
3. **Implemented decimal-safe truncation** in the merger: cast to `decimal(24,12)`, cut with `floor(x × 100) / 100`, store as `DECIMAL(18,2)`.
4. **Built and validated** it through the Spark pipelines on Google Cloud: ran the old and the new code on the same day's input and compared both outputs in BigQuery.
5. **Checked** four things: same row count, every value within 0.01 of the original, no new nulls, and the totals.

## 7. Code walkthrough

### Truncate vs round, exactly

Python's `decimal` module can read the numbers exactly as they are written in `forecast.csv`, with no floating point involved. This gives the true answer for both rules:

```python
import csv
from decimal import ROUND_DOWN, ROUND_HALF_UP, Decimal

CENT = Decimal("0.01")

print("store sku     forecast truncated rounded | safety stock truncated rounded")
with open("sample_data/forecast.csv", newline="") as f:
    for r in csv.DictReader(f):
        fq = Decimal(r["forecast_qty"])          # exact value from the text, no float involved
        ss = Decimal(r["safety_stock_qty"])
        print(f"{r['store_id']}   {r['sku_id']}  "
              f"{fq.quantize(CENT, rounding=ROUND_DOWN):>17} {fq.quantize(CENT, rounding=ROUND_HALF_UP):>7} | "
              f"{ss.quantize(CENT, rounding=ROUND_DOWN):>22} {ss.quantize(CENT, rounding=ROUND_HALF_UP):>7}")
```

**Output:**

```text
store sku     forecast truncated rounded | safety stock truncated rounded
101   SKU001              11.27   11.28 |                   4.91    4.92
101   SKU002               4.99    5.00 |                   2.12    2.12
102   SKU001               8.66    8.66 |                   3.14    3.14
102   SKU003               4.33    4.33 |                   1.73    1.73
103   SKU004               1.66    1.67 |                   0.70    0.71
103   SKU005               3.00    3.01 |                   1.13    1.13
```

Truncation never goes up: 4.918273645123 becomes 4.91, while rounding gives 4.92. For 1.13, both rules give 1.13.

### The float trap

Spark reads these columns as `double`: binary floating-point numbers, which cannot store most decimal fractions exactly (see [Python basics refresher](../02_Python_for_Data_Engineering/01_Python_Basics_Refresher.md)).

```python
import math
from decimal import Decimal

print(1.13 * 100)                          # the float is not exactly 113
print(math.floor(1.13 * 100) / 100)        # so cutting gives the wrong answer
print(Decimal("1.13") * 100)               # a decimal is exact
```

**Output:**

```text
112.99999999999999
1.12
113.00
```

### Decimal-safe truncation in PySpark

The same trap happens in Spark. Here is the naive version next to the decimal-safe version, on `safety_stock_qty`. The decimal-safe code is the same one taught in [Window functions, UDFs and Spark SQL](../06_Apache_Spark_and_PySpark/05_Window_Functions_UDFs_And_Spark_SQL.md).

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

forecast_df = spark.read.csv("sample_data/forecast.csv", header=True, inferSchema=True)

result_df = forecast_df.select(
    "store_id", "sku_id", "safety_stock_qty",
    # Naive: multiply the float by 100, cut, divide. Falls into the float trap.
    (F.floor(F.col("safety_stock_qty") * 100) / 100).alias("naive_truncate"),
    # Decimal-safe: cast to DECIMAL first, then cut, and store as DECIMAL(18,2)
    (F.floor(F.col("safety_stock_qty").cast("decimal(24,12)") * 100) / 100)
        .cast("decimal(18,2)").alias("safe_truncate"),
)
result_df.show()
result_df.printSchema()
```

**Output:**

```text
+--------+------+----------------+--------------+-------------+
|store_id|sku_id|safety_stock_qty|naive_truncate|safe_truncate|
+--------+------+----------------+--------------+-------------+
|     101|SKU001|  4.918273645123|          4.91|         4.91|
|     101|SKU002|  2.123456789012|          2.12|         2.12|
|     102|SKU001|  3.141592653589|          3.14|         3.14|
|     102|SKU003|  1.732050807568|          1.73|         1.73|
|     103|SKU004|  0.707106781186|           0.7|         0.70|
|     103|SKU005|            1.13|          1.12|         1.13|
+--------+------+----------------+--------------+-------------+

root
 |-- store_id: integer (nullable = true)
 |-- sku_id: string (nullable = true)
 |-- safety_stock_qty: double (nullable = true)
 |-- naive_truncate: double (nullable = true)
 |-- safe_truncate: decimal(18,2) (nullable = true)
```

Look at the last row: the naive version turns 1.13 into 1.12. The decimal-safe version keeps 1.13. Also notice the types: `naive_truncate` is still a `double` (and prints 0.7), while `safe_truncate` is `decimal(18,2)`, which always holds exactly 2 decimals.

Why does the cast fix it? Spark converts the double to a decimal through its normal printed form, 1.13, so `cast("decimal(24,12)")` gives exactly 1.130000000000, with no binary error left. The floor then works on an exact decimal. The size of the decimal matters too: `decimal(24,12)` holds all 12 decimal places of the forecast data, so nothing is rounded before the cut (see Q11).

In the merger, the same expression is applied to both columns with a small helper (a sketch; `safety_stock_df` is the safety stock input):

```python
def truncate_2dp(col_name):
    """Cut to 2 decimals without rounding up: decimal first, then floor, stored as DECIMAL(18,2)."""
    return ((F.floor(F.col(col_name).cast("decimal(24,12)") * 100) / 100)
            .cast("decimal(18,2)").alias(col_name))

merged_df = (forecast_df.select("forecast_date", "store_id", "sku_id", "forecast_qty")
    .join(safety_stock_df, ["forecast_date", "store_id", "sku_id"])
    .select("forecast_date", "store_id", "sku_id",
            truncate_2dp("forecast_qty"), truncate_2dp("safety_stock_qty")))
```

### The BigQuery before/after checks

To validate the change, the old code and the new code ran on the same day's input, and both outputs were made available in BigQuery. One query compares them (BigQuery):

```sql
SELECT
    COUNT(*) AS rows_before,
    (SELECT COUNT(*) FROM `retail-project.validation.safety_stock_merger_new`) AS rows_after,
    COUNT(n.store_id) AS rows_matched,
    COUNTIF(n.safety_stock_qty IS NULL AND o.safety_stock_qty IS NOT NULL) AS new_nulls,
    ROUND(MAX(ABS(o.safety_stock_qty - CAST(n.safety_stock_qty AS FLOAT64))), 6) AS max_diff,
    ROUND(SUM(o.safety_stock_qty), 6) AS total_before,
    SUM(n.safety_stock_qty) AS total_after
FROM `retail-project.validation.safety_stock_merger_old` o
LEFT JOIN `retail-project.validation.safety_stock_merger_new` n
    ON o.store_id = n.store_id
    AND o.sku_id = n.sku_id
    AND o.forecast_date = n.forecast_date;
```

**Example output (the same query on the practice data; BigQuery may format it slightly differently):**

| rows_before | rows_after | rows_matched | new_nulls | max_diff | total_before | total_after |
|---|---|---|---|---|---|---|
| 6 | 6 | 6 | 0 | 0.008274 | 13.752481 | 13.73 |

Read it as four checks. Row counts are equal and every row matched, so no rows were lost. There are no new nulls. The largest change is 0.008274, below 0.01. The totals differ by about 0.02 over 6 rows, which is expected: each value can drop by less than 0.01. The same query runs for `forecast_qty`.

## 8. Challenges and how you solved them

- **The float trap.** Naive truncation turned values like 1.13 into 1.12. Casting to a decimal type before cutting fixed it.
- **Proving "no data loss".** The change had to be safe for planners, so it was validated on the same input with the old and new code side by side: same rows, every value within 0.01, no new nulls, totals compared.
- **Scale.** The merger handles about 2 to 3 million store-SKU rows a day. The fix uses built-in Spark functions only, no Python UDF, so it adds almost no run time.

### Why storage dropped

Parquet stores data column by column and compresses each column. A column of long, random-looking doubles, such as 4.918273645123, has almost no repetition, so it compresses badly. After the change, values are `DECIMAL(18,2)`, which Parquet stores as whole numbers of cents (4.91 is stored as 491). Short whole numbers with many repeats compress far better. That is why the output for this table became about 25% smaller.

### "Isn't truncation data loss?"

This is the question interviewers like most. Answer calmly:

> "No. 'Without data loss' means two things. First, no rows were lost: the row counts before and after were identical. Second, every value was kept to the precision the business actually uses, 2 decimals, which the client chose. The removed digits were smaller than one hundredth of a unit, below anything a planner can order, and the validation proved that every value stayed within 0.01 of the original."

## 9. Impact

- Planners and the downstream system receive clean 2-decimal values in the format they use.
- False mismatches from tiny differences disappeared, so comparisons became stable.
- The output for this table became about 25% smaller, with no rows lost.

> 🧾 **On your CV:** "Implemented Precision Truncate in the Safety Stock merger after forecasting, standardizing long decimals to 2-decimal business values across daily SKU-level flows; built and validated the change through Spark pipelines on Google Cloud, delivering lower storage usage without data loss."

## 10. Follow-up questions and answers

### Q1. What is the Safety Stock merger?

It is a Spark step that runs after the forecasting step. It joins forecast quantities with safety stock values for each store, SKU and day, so replenishment planning gets one complete table.

### Q2. What problem did Precision Truncate solve?

The values had long decimals like 4.918273645123. The business only needs 2 decimals, and the long values made files bigger and comparisons noisy. Precision Truncate standardized them to 2-decimal business values.

### Q3. Why truncate instead of round?

It was the business rule agreed with the client: keep 2 decimals by cutting, never rounding up. Truncation never inflates a quantity, so a value is never shown higher than the model produced.

### Q4. What is the float trap?

A `double` stores numbers in binary, so many decimal fractions are not exact. 1.13 × 100 is 112.99999999999999, so `floor(x × 100) / 100` returns 1.12 instead of 1.13. The bug is silent: no error, just a wrong value.

### Q5. How did you make the truncation decimal-safe?

I cast the value to `decimal(24,12)` first, which gives the exact decimal 1.130000000000 instead of the binary 1.12999999999999989. Then I cut with `floor(x × 100) / 100` and cast the result to `DECIMAL(18,2)`. All with built-in functions, so it stays fast.

### Q6. Why store the result as DECIMAL(18,2)?

A decimal type stores exact values, so 4.91 stays exactly 4.91 in every system that reads it. It also guarantees 2 decimal places, and Parquet stores it compactly as whole numbers of cents.

### Q7. Isn't truncation data loss?

No. No rows were lost: the row counts before and after matched. Every value was kept to the 2-decimal precision the business uses, and every value stayed within 0.01 of the original. The removed digits were below anything a planner can order.

### Q8. How did you validate the change?

I ran the old and new code on the same day's input and compared the outputs in BigQuery. Four checks: the same row count, every value within 0.01 of the original, no new nulls, and the totals compared.

### Q9. Why did the output get about 25% smaller?

Long random-looking decimals compress badly in Parquet. Two-decimal values are stored as small whole numbers of cents with many repeats, which compress far better.

### Q10. Did the change slow the pipeline down?

No noticeable cost: it is a few built-in column expressions on about 2 to 3 million rows a day, with no Python UDF, and it runs inside the existing Spark step.

### Q11. Are there edge cases in your truncation code?

The main one is the size of the decimal. A cast rounds anything beyond its scale, so the scale must hold every digit of the data. The forecast values have up to 12 decimal places, so I use `decimal(24,12)`. With `decimal(20,6)`, a value like 4.999999999999 would first round to 5.000000 and then give 5.00, which breaks the never-round-up rule; with `decimal(24,12)` it correctly gives 4.99. Bigger is not always safer: with `decimal(38,12)`, the `× 100` step goes past Spark's 38-digit limit, Spark quietly cuts the scale back, and you get 5.00 again. The other edge case is negative numbers (see Traps to avoid).

### Q12. How does this help replenishment planning?

Planners see clean values in the precision they work with, and the downstream system receives stable numbers that compare cleanly from day to day. Since the values are never rounded up, the forecast and safety stock are never inflated by the formatting step.

## 11. Traps to avoid

- **Saying "rounded".** It is truncated: cut, never rounded up.
- **Claiming you built the forecasting.** The forecasting is owned by the forecasting side; your work is the merger after it.
- **Saying "no information changed at all".** Say "no rows lost, and every value kept to the agreed 2-decimal precision".
- **Forgetting negative numbers.** `floor` cuts toward minus infinity, so −1.235 would become −1.24. Quantities here are never negative, but say this if asked about the general case.
- **Overstating the 25%.** It is the output of this table, not the whole platform's storage.

## Quick recap

- The Safety Stock merger joins forecast and safety stock per store-SKU-day, after forecasting.
- The client's rule: keep 2 decimals by truncating, never rounding up.
- Naive truncation on doubles is wrong for some values: 1.13 becomes 1.12.
- Decimal-safe truncation casts to `decimal(24,12)` (room for every digit), floors at 2 decimals, and stores `DECIMAL(18,2)`.
- Validation in BigQuery: same rows, every value within 0.01, no new nulls, totals compared.
- The output for this table became about 25% smaller, with no rows lost.

## Check yourself

**1. Truncate and round 0.707106781186 to 2 decimals.**

<details>
<summary>Show answer</summary>

Truncated: 0.70. Rounded: 0.71.

</details>

**2. Why does `floor(1.13 * 100) / 100` give 1.12 for a double?**

<details>
<summary>Show answer</summary>

The double closest to 1.13 is slightly smaller than 1.13, so 1.13 × 100 is 112.99999999999999. The floor of that is 112, and 112 / 100 = 1.12.

</details>

**3. Write the decimal-safe truncation expression for `safety_stock_qty` in PySpark.**

<details>
<summary>Show answer</summary>

```python
(F.floor(F.col("safety_stock_qty").cast("decimal(24,12)") * 100) / 100).cast("decimal(18,2)")
```

</details>

**4. Name the four checks you ran in BigQuery to prove nothing was lost.**

<details>
<summary>Show answer</summary>

The same row count before and after, every value within 0.01 of the original, no new nulls, and the totals compared.

</details>

**5. An interviewer says: "Truncation throws away data." What do you answer?**

<details>
<summary>Show answer</summary>

No rows were lost, and every value was kept to the 2-decimal precision the business uses, which the client chose. The removed digits were below one hundredth of a unit, and the checks proved every value stayed within 0.01 of the original.

</details>

---
⬅️ Previous: [Project: BigQuery validation scripts](03_Project_BigQuery_Validation_Scripts.md) · 🏠 [Group home](README.md) · ➡️ Next: [Project: ActiveMQ message bridge](05_Project_ActiveMQ_Message_Bridge.md)
