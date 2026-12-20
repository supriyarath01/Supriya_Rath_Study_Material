# The Practice Dataset

> **Group:** 00 · Start Here · **File 4 of 4** · **Study time:** about 10 minutes
>
> **You will learn:**
> - what is inside the five small tables used by every example in this material
> - which rows are "problem rows" on purpose, and why
> - the reference numbers you can use to check your own answers
> - how to load the data in Python, Pandas, SQL and PySpark

## 1. Why one small dataset everywhere

Every Python, SQL and PySpark example in this material uses the same tiny retail chain: 3 stores, 5 products, and 3 days of sales. It is a miniature version of the data in your Fairway Stores project: daily sales, inventory, and forecast values.

Using one dataset has two benefits. First, you learn the data once and then focus only on the new concept in each lesson. Second, the data is small enough to check every answer by hand.

> 💡 **Analogy:** You learn to drive in an empty parking lot before you drive on the highway. This dataset is your parking lot. The highway is your real project, with millions of rows.

The files are in the [sample_data](sample_data) folder next to this page.

## 2. The five tables

The diagram below shows how the tables connect. A store has many sales; a product appears in many sales; inventory and forecast rows belong to one store and one product.

```mermaid
erDiagram
    STORES ||--o{ SALES : "records"
    PRODUCTS ||--o{ SALES : "appears in"
    STORES ||--o{ INVENTORY : "holds"
    PRODUCTS ||--o{ INVENTORY : "counted in"
    STORES ||--o{ FORECAST : "planned for"
    PRODUCTS ||--o{ FORECAST : "planned in"
    STORES {
        int store_id PK
        string store_name
        string city
        string region
    }
    PRODUCTS {
        string sku_id PK
        string product_name
        string category
        decimal unit_price
    }
    SALES {
        int sale_id
        date sale_date
        int store_id FK
        string sku_id FK
        int qty
        decimal amount
    }
    INVENTORY {
        date snapshot_date
        int store_id FK
        string sku_id FK
        int on_hand_qty
    }
    FORECAST {
        date forecast_date
        int store_id FK
        string sku_id FK
        double forecast_qty
        double safety_stock_qty
    }
```

### stores.csv: the store master list

| store_id | store_name | city | region |
|---|---|---|---|
| 101 | Downtown | Pune | West |
| 102 | Lakeside | Mumbai | West |
| 103 | Riverside | Bhubaneswar | East |

### products.csv: the product master list

A **SKU** (stock keeping unit) is the code for one sellable item. You will learn more in [How a retail business runs](../01_Retail_Domain_Basics/01_How_A_Retail_Business_Runs.md).

| sku_id | product_name | category | unit_price |
|---|---|---|---|
| SKU001 | Milk 1L | Dairy | 60.00 |
| SKU002 | Bread | Bakery | 40.00 |
| SKU003 | Eggs 12pc | Dairy | 90.00 |
| SKU004 | Rice 5kg | Grocery | 350.00 |
| SKU005 | Apples 1kg | Produce | 180.00 |

### sales.csv: one row per sales line (12 rows)

In every valid row, `amount = qty × unit_price`.

| sale_id | sale_date | store_id | sku_id | qty | amount | note |
|---|---|---|---|---|---|---|
| 1 | 2025-03-01 | 101 | SKU001 | 10 | 600.00 | |
| 2 | 2025-03-01 | 101 | SKU002 | 5 | 200.00 | |
| 3 | 2025-03-01 | 102 | SKU001 | 8 | 480.00 | |
| 4 | 2025-03-01 | 103 | SKU004 | 2 | 700.00 | |
| 5 | 2025-03-02 | 101 | SKU001 | 12 | 720.00 | |
| 6 | 2025-03-02 | 102 | SKU003 | 4 | 360.00 | |
| 7 | 2025-03-02 | 103 | SKU005 | 3 | 540.00 | |
| 7 | 2025-03-02 | 103 | SKU005 | 3 | 540.00 | duplicate |
| 8 | 2025-03-03 | 101 | SKU002 | | | missing values |
| 9 | 2025-03-03 | 102 | SKU001 | 9 | 540.00 | |
| 10 | 2025-03-03 | 103 | SKU004 | 1 | 350.00 | |
| 11 | 2025-03-03 | 999 | SKU001 | 2 | 120.00 | unknown store |

### inventory.csv: stock on hand at the end of 2025-03-03

| snapshot_date | store_id | sku_id | on_hand_qty |
|---|---|---|---|
| 2025-03-03 | 101 | SKU001 | 25 |
| 2025-03-03 | 101 | SKU002 | 4 |
| 2025-03-03 | 102 | SKU001 | 30 |
| 2025-03-03 | 102 | SKU003 | 0 |
| 2025-03-03 | 103 | SKU004 | 12 |
| 2025-03-03 | 103 | SKU005 | 6 |

### forecast.csv: forecast and safety stock for 2025-03-04

These values come out of a forecasting model, so they have long decimals. This is exactly the problem your "Precision Truncate" work solved.

| forecast_date | store_id | sku_id | forecast_qty | safety_stock_qty |
|---|---|---|---|---|
| 2025-03-04 | 101 | SKU001 | 11.276543219876 | 4.918273645123 |
| 2025-03-04 | 101 | SKU002 | 4.999999999999 | 2.123456789012 |
| 2025-03-04 | 102 | SKU001 | 8.660254037844 | 3.141592653589 |
| 2025-03-04 | 102 | SKU003 | 4.333333333333 | 1.732050807568 |
| 2025-03-04 | 103 | SKU004 | 1.666666666667 | 0.707106781186 |
| 2025-03-04 | 103 | SKU005 | 3.005000000001 | 1.13 |

## 3. The problem rows (they are there on purpose)

Real data is never perfect, so this data is not perfect either. Each problem row teaches a skill you will use in interviews.

| Problem | Where | What it teaches |
|---|---|---|
| The same row appears twice | sale_id 7 | Deduplication |
| qty and amount are empty | sale_id 8 | Handling missing values (nulls) |
| store_id 999 is not in the store list | sale_id 11 | Validation and anti joins |
| Stock is 0 | inventory, store 102, SKU003 | Finding stock-outs |
| Long decimals | forecast.csv | Rounding vs truncating |
| 1.13 turns into 1.12 with careless math | forecast.csv, store 103, SKU005 | The floating-point trap |

> ⚠️ **Common mistake:** Deleting problem rows and moving on. In a real pipeline, bad rows go to a **quarantine** (a separate place for rejected rows) with a reason, so someone can fix the source.

## 4. Cleaning rules and reference numbers

Unless a lesson says otherwise, every lesson cleans `sales.csv` with these three rules:

1. Remove exact duplicate rows.
2. Reject rows where `qty` or `amount` is missing.
3. Reject rows whose `store_id` is not in `stores.csv`.

Use these numbers to check your answers:

| Measure | Value |
|---|---|
| Raw rows | 12 |
| Rows after removing the duplicate | 11 |
| Rejected rows | 2 (sale_id 8: missing values; sale_id 11: unknown store) |
| **Clean rows** | **9** |
| Raw total amount (SQL `SUM` skips the empty value) | 5,150.00 |
| **Clean total amount** | **4,490.00** |
| Clean total quantity | 54 |
| Sales by store | 101 → 1,520.00 · 102 → 1,380.00 · 103 → 1,590.00 (highest) |
| Sales by date | 2025-03-01 → 1,980.00 · 2025-03-02 → 1,620.00 · 2025-03-03 → 890.00 |
| Sales by category | Dairy 2,700.00 · Grocery 1,050.00 · Produce 540.00 · Bakery 200.00 |
| Sales by region | West 2,900.00 · East 1,590.00 |
| Top product per store | 101 → SKU001 · 102 → SKU001 · 103 → SKU004 |

> 📌 **Remember:** 12 raw rows → 9 clean rows → 4,490.00. If your answer to a cleaning exercise does not match, check the three rules again.

## 5. How to run the examples

**One-time setup.** Install Python 3.10 or later. Then install the libraries used in this material:

```bash
pip install pandas pyspark matplotlib scikit-learn duckdb
```

PySpark also needs **Java 17 or later** installed on your laptop.

**Where to run.** Every example reads files like `sample_data/sales.csv`. So either open your terminal inside the `00_Start_Here` folder, or copy the `sample_data` folder next to your own script.

**Python and Pandas:**

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv")
print(sales_df.shape)
print(sales_df.head(3))
```

**Output:**

```text
(12, 6)
   sale_id   sale_date  store_id  sku_id   qty  amount
0        1  2025-03-01       101  SKU001  10.0   600.0
1        2  2025-03-01       101  SKU002   5.0   200.0
2        3  2025-03-01       102  SKU001   8.0   480.0
```

Notice that `qty` shows `10.0`, not `10`. Pandas turns a whole-number column into decimals when the column has a missing value (sale_id 8). You will see why in [Pandas and NumPy for data preparation](../02_Python_for_Data_Engineering/05_Pandas_And_NumPy_For_Data_Preparation.md).

**PySpark:**

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("retail-practice").getOrCreate()

sales_df = spark.read.csv("sample_data/sales.csv", header=True, inferSchema=True)
print(sales_df.count())
sales_df.show(3)
```

**Output:**

```text
12
+-------+----------+--------+------+---+------+
|sale_id| sale_date|store_id|sku_id|qty|amount|
+-------+----------+--------+------+---+------+
|      1|2025-03-01|     101|SKU001| 10| 600.0|
|      2|2025-03-01|     101|SKU002|  5| 200.0|
|      3|2025-03-01|     102|SKU001|  8| 480.0|
+-------+----------+--------+------+---+------+
only showing top 3 rows
```

**SQL without installing a database.** To practice plain SQL on the CSV files quickly, you can use DuckDB, a small SQL engine that runs inside Python. It is only a practice tool here. Group 03 teaches MySQL, and group 07 shows how to load the same files into BigQuery.

```python
import duckdb

result = duckdb.sql("""
    SELECT COUNT(*) AS raw_rows, SUM(amount) AS raw_total
    FROM 'sample_data/sales.csv'
""")
print(result.fetchall())
```

**Output:**

```text
[(12, 5150.0)]
```

## Quick recap

- All examples use one small retail dataset: 3 stores, 5 products, 3 days of sales, inventory, and forecast.
- Some rows are bad on purpose: a duplicate, missing values, an unknown store, a stock-out, and long decimals.
- The standard cleaning rules turn 12 raw rows into 9 clean rows with a total of 4,490.00.
- Run examples from the `00_Start_Here` folder, or copy `sample_data` next to your script.

## Check yourself

**1. How many clean sales rows are there, and what is their total amount?**

<details>
<summary>Show answer</summary>

9 clean rows, with a total amount of 4,490.00.

</details>

**2. Why is sale_id 11 rejected?**

<details>
<summary>Show answer</summary>

Its store_id is 999, and store 999 does not exist in the store master list. A sale from an unknown store cannot be trusted or reported correctly, so it goes to quarantine.

</details>

**3. Which store has the highest clean sales, and how much?**

<details>
<summary>Show answer</summary>

Store 103 (Riverside, Bhubaneswar), with 1,590.00.

</details>

**4. Why does the raw total (5,150.00) differ from the clean total (4,490.00)?**

<details>
<summary>Show answer</summary>

The raw total counts the duplicate row of sale_id 7 a second time (540.00) and includes the sale from unknown store 999 (120.00). 4,490.00 + 540.00 + 120.00 = 5,150.00. The row with missing values adds nothing, because SUM skips empty values.

</details>

---
⬅️ Previous: [Your 7-day study plan](03_Seven_Day_Study_Plan.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Retail Domain Basics](../01_Retail_Domain_Basics/README.md)
