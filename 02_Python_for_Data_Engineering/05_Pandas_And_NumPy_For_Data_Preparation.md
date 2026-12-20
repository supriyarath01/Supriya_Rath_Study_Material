# Pandas and NumPy for Data Preparation

> **Group:** 02 · Python for Data Engineering · **Lesson 5 of 6** · **Study time:** about 30 minutes
>
> **You will learn:**
> - what NumPy arrays are and why vectorized code is fast
> - how to load, inspect, select and filter data with a Pandas DataFrame
> - how to handle missing values, duplicates and wrong types
> - how to group, merge, sort and write data
> - how to clean `sales.csv` from 12 raw rows to 9 clean rows (total 4,490.00), and when to use PySpark instead

## 1. The big picture, in plain words

**Pandas** is the most popular Python library for working with tables of data. **NumPy** is the library underneath it that does fast math on arrays of numbers. Together they let you load a file, clean it, reshape it and save it, in a few lines of code.

Data engineers use Pandas for small and medium data: files that fit in one computer's memory, quick checks, data preparation scripts, and test data. For very big data, they use PySpark, which has a very similar style.

> 💡 **Analogy:** A Pandas DataFrame is like an Excel sheet that you control with code. Every step you take is written down, so you can run the same cleaning again tomorrow on a new file, exactly the same way.

## 2. NumPy in brief: arrays and vectorization

A **NumPy array** is a grid of values of one type, stored compactly in memory. **Vectorization** means one operation runs on the whole array at once, in fast compiled code, instead of a slow Python loop over each item.

```python
import numpy as np

amounts = np.array([600.0, 200.0, 480.0, 700.0])
print(amounts * 1.05)                  # one operation on every element
print(amounts.sum(), amounts.mean(), amounts.max())
print(amounts[amounts > 450])          # keep values that pass a test
```

**Output:**

```text
[630. 210. 504. 735.]
1980.0 495.0 700.0
[600. 480. 700.]
```

`amounts > 450` creates a **boolean mask**: an array of True/False values, one per element. Putting it inside `[]` keeps only the True positions. Pandas filtering works the same way.

## 3. Series and DataFrame: load and first look

A **Series** is one column of values with an **index** (row labels). A **DataFrame** is a table: many Series that share the same index. `pd.read_csv` loads a CSV file into a DataFrame.

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv")
print(sales_df.shape)
print(sales_df.dtypes)
print(sales_df.tail(4))
```

**Output:**

```text
(12, 6)
sale_id        int64
sale_date        str
store_id       int64
sku_id           str
qty          float64
amount       float64
dtype: object
    sale_id   sale_date  store_id  sku_id  qty  amount
8         8  2025-03-03       101  SKU002  NaN     NaN
9         9  2025-03-03       102  SKU001  9.0   540.0
10       10  2025-03-03       103  SKU004  1.0   350.0
11       11  2025-03-03       999  SKU001  2.0   120.0
```

`shape` is (rows, columns). `dtypes` shows each column's type. In pandas 2.x, text columns show `object` instead of `str`.

Look at `qty`. It holds whole numbers, yet its type is `float64` and the values print as `9.0`. Why? **NaN** ("not a number") is how Pandas marks a missing number, and NaN is a float. One empty qty (sale_id 8) forces the whole column to float. After you remove or fill the missing values, convert it back with `astype("int64")`. The nullable type `astype("Int64")` (capital I) keeps whole numbers and shows missing values as `<NA>`.

Other first-look tools:

| Method | What it shows |
|---|---|
| `head(n)` / `tail(n)` | The first / last n rows |
| `info()` | Columns, types and non-null counts (spot missing values fast) |
| `describe()` | Count, mean, min, max and quartiles of numeric columns |
| `columns` | The column names |

## 4. Selecting and filtering

- `sales_df["amount"]` selects one column (a Series).
- `sales_df[["sale_id", "amount"]]` selects several columns (a DataFrame). Note the double brackets.
- **`loc[rows, columns]`** selects by labels or by a boolean mask.

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv")

store_103 = sales_df.loc[sales_df["store_id"] == 103, ["sale_id", "sku_id", "amount"]]
print(store_103)

big_west = sales_df[(sales_df["amount"] >= 500) & (sales_df["store_id"].isin([101, 102]))]
print(big_west[["sale_id", "store_id", "amount"]])
```

**Output:**

```text
    sale_id  sku_id  amount
3         4  SKU004   700.0
6         7  SKU005   540.0
7         7  SKU005   540.0
10       10  SKU004   350.0
   sale_id  store_id  amount
0        1       101   600.0
4        5       101   720.0
9        9       102   540.0
```

Notice sale_id 7 twice in store 103. That is the duplicate row. You will remove it in section 7.

> ⚠️ **Common mistake:** Combining conditions with `and`/`or`, or without brackets. Pandas needs `&` (and), `|` (or) and `~` (not), and each condition in its own brackets: `(a >= 500) & (b == 101)`.

## 5. Cleaning tools: missing values, duplicates and types

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv")

print(sales_df.isna().sum().to_dict())          # missing values per column
print(sales_df.duplicated().sum())              # exact duplicate rows
print(sales_df[sales_df.duplicated(keep=False)][["sale_id", "amount"]])

no_dupes = sales_df.drop_duplicates()
no_nulls = no_dupes.dropna(subset=["qty", "amount"])
print(len(sales_df), len(no_dupes), len(no_nulls))
print(sales_df["qty"].fillna(0).tolist())
```

**Output:**

```text
{'sale_id': 0, 'sale_date': 0, 'store_id': 0, 'sku_id': 0, 'qty': 1, 'amount': 1}
1
   sale_id  amount
6        7   540.0
7        7   540.0
12 11 10
[10.0, 5.0, 8.0, 2.0, 12.0, 4.0, 3.0, 3.0, 0.0, 9.0, 1.0, 2.0]
```

| Task | Code |
|---|---|
| Count missing values | `df.isna().sum()` |
| Drop rows with missing values in some columns | `df.dropna(subset=["qty", "amount"])` |
| Fill missing values | `df["qty"].fillna(0)` |
| Flag duplicates | `df.duplicated()` (`keep=False` marks every copy) |
| Remove duplicates | `df.drop_duplicates()` or `df.drop_duplicates(subset=["sale_id"])` |

> ⚠️ **Common mistake:** Filling a missing qty with 0 by habit. In sales data, a missing qty is unknown, not zero, and a filled 0 silently changes the totals. In a pipeline, put such rows in quarantine instead.

### Types and new columns

`astype()` changes a column's type, and `pd.to_datetime()` turns text into real dates. You create a new column by assigning to it.

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv").dropna(subset=["qty"])
sales_df["qty"] = sales_df["qty"].astype("int64")
sales_df["sale_date"] = pd.to_datetime(sales_df["sale_date"])
sales_df["unit_price"] = sales_df["amount"] / sales_df["qty"]
sales_df["day_name"] = sales_df["sale_date"].dt.day_name()
print(sales_df[["sale_id", "qty", "unit_price", "day_name"]].head(3))
print(sales_df["qty"].dtype)
```

**Output:**

```text
   sale_id  qty  unit_price  day_name
0        1   10        60.0  Saturday
1        2    5        40.0  Saturday
2        3    8        60.0  Saturday
int64
```

The `.dt` accessor gives date parts, such as the day name. Column math like `amount / qty` is vectorized, just like NumPy.

## 6. Grouping, merging and sorting

**`groupby().agg()`** splits rows into groups and calculates one result per group, like SQL `GROUP BY`. **`merge()`** joins two DataFrames on a key, like SQL `JOIN`. `how` can be `"inner"`, `"left"`, `"right"` or `"outer"`. **`sort_values()`** orders the rows.

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv")
stores_df = pd.read_csv("sample_data/stores.csv")

joined = sales_df.merge(stores_df, on="store_id", how="left", indicator=True)
print(joined.loc[joined["_merge"] == "left_only", ["sale_id", "store_id", "store_name"]])

by_store = (
    sales_df.groupby("store_id")
    .agg(total_amount=("amount", "sum"), sales_lines=("sale_id", "count"))
    .reset_index()
    .sort_values("total_amount", ascending=False)
)
print(by_store)
```

**Output:**

```text
    sale_id  store_id store_name
11       11       999        NaN
   store_id  total_amount  sales_lines
2       103        2130.0            4
0       101        1520.0            4
1       102        1380.0            3
3       999         120.0            1
```

`indicator=True` adds a `_merge` column that says where each row was found. `left_only` rows have no matching store: here, the orphan store 999.

These totals come from the **raw** data. Store 103 shows 2,130.00 because the duplicate row is counted twice, and store 999 should not be there at all. This is exactly why you clean before you aggregate.

## 7. Worked example: clean `sales.csv` step by step

Let's apply the three standard cleaning rules from [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md): remove exact duplicates, reject rows with a missing qty or amount, and reject rows from unknown stores. Rejected rows go to a **quarantine** (a separate place for rejected rows), so nothing is silently lost.

```python
import pandas as pd

sales_df = pd.read_csv("sample_data/sales.csv")
stores_df = pd.read_csv("sample_data/stores.csv")
products_df = pd.read_csv("sample_data/products.csv")
print("raw rows:", len(sales_df))

# Rule 1: remove exact duplicate rows
dedup_df = sales_df.drop_duplicates()
print("after removing duplicates:", len(dedup_df))

# Rule 2: rows with a missing qty or amount go to quarantine
missing = dedup_df["qty"].isna() | dedup_df["amount"].isna()
# Rule 3: rows from an unknown store go to quarantine
unknown_store = ~dedup_df["store_id"].isin(stores_df["store_id"])
quarantine_df = dedup_df[missing | unknown_store]
clean_sales_df = dedup_df[~(missing | unknown_store)].copy()
print("quarantined sale_ids:", quarantine_df["sale_id"].tolist())
print("clean rows:", len(clean_sales_df))

# Fix types now that the missing values are gone
clean_sales_df["qty"] = clean_sales_df["qty"].astype("int64")
clean_sales_df["sale_date"] = pd.to_datetime(clean_sales_df["sale_date"])

# Enrich with master data, then aggregate
enriched_df = clean_sales_df.merge(stores_df, on="store_id").merge(products_df, on="sku_id")
print(f"clean total: {enriched_df['amount'].sum():,.2f}  qty: {enriched_df['qty'].sum()}")
print(enriched_df.groupby("store_id")["amount"].sum())
print(enriched_df.groupby("category")["amount"].sum().sort_values(ascending=False))
```

**Output:**

```text
raw rows: 12
after removing duplicates: 11
quarantined sale_ids: [8, 11]
clean rows: 9
clean total: 4,490.00  qty: 54
store_id
101    1520.0
102    1380.0
103    1590.0
Name: amount, dtype: float64
category
Dairy      2700.0
Grocery    1050.0
Produce     540.0
Bakery      200.0
Name: amount, dtype: float64
```

12 raw rows became 9 clean rows with a total of 4,490.00, matching the reference numbers. `.copy()` makes `clean_sales_df` an independent table, so later changes to it never touch `dedup_df`. The same steps (deduplicate, validate, quarantine, enrich, aggregate) are the heart of your Fairway Stores pipeline, done there in PySpark.

> 📌 **Remember:** `drop_duplicates()` removes only rows that are identical in every column. To keep one row per key when the copies differ, use `drop_duplicates(subset=["sale_id"], keep="last")` after sorting by load time.

## 8. Writing the result

```python
clean_sales_df.to_csv("clean_sales.csv", index=False)          # a CSV file
clean_sales_df.to_parquet("clean_sales.parquet", index=False)  # needs the pyarrow package
```

`index=False` stops Pandas from writing the row numbers as an extra column. **Parquet** is a compressed, column-based file format that keeps the column types. It is the standard for analytics, and you will learn why in [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md).

## 9. Pandas or PySpark?

| | Pandas | PySpark |
|---|---|---|
| Runs on | One machine, in memory | A cluster of machines |
| Good size | Up to a few GB | GBs to TBs |
| Execution | Runs each line at once | Lazy: plans first, runs on an action |
| Typical use | Data prep scripts, checks, small files, tests | Daily production pipelines on big data |
| On your CV | ai-analytics-agent data prep and table output | Fairway Stores pipeline on Dataproc |

Your Fairway Stores pipeline handles about 4 million sales rows a day, which is why it runs on PySpark. The ideas are the same, so Pandas skills carry straight over. Spark itself is explained in [Why Spark and Spark architecture](../06_Apache_Spark_and_PySpark/01_Why_Spark_And_Spark_Architecture.md).

> 🎯 **Interview tip:** If asked "Pandas or PySpark?", answer with size: "Pandas when the data fits comfortably in one machine's memory; PySpark when it does not, or when the job must scale. For our daily store sales, PySpark on Dataproc."

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

The "clean and prepare" part is this lesson: finding missing values, removing duplicates, fixing types, renaming columns to clear names, and checking totals. Your ai-analytics-agent also showed query results as a table, which was a Pandas DataFrame. The project story is in [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md).

## Quick recap

- NumPy arrays support vectorized math: one operation on all values at once.
- A DataFrame is a table of Series; `read_csv` loads it; `shape`, `dtypes`, `head`, `info` and `describe` give a first look.
- One missing value turns a whole-number column into `float64`, because NaN is a float.
- Filter with boolean masks, using `&`, `|`, `~` and brackets; select with `loc`.
- `isna`, `dropna`, `fillna`, `duplicated` and `drop_duplicates` handle missing values and duplicates.
- `groupby().agg()` aggregates, `merge()` joins (`indicator=True` finds orphans), `sort_values()` orders.
- Cleaning `sales.csv` gives 9 clean rows and 4,490.00; quarantine rejected rows instead of dropping them silently.
- Pandas is for data that fits on one machine; PySpark is for big data on a cluster.

## Check yourself

**1. Why does the `qty` column of `sales.csv` load as `float64` in Pandas?**

<details>
<summary>Show answer</summary>

sale_id 8 has an empty qty, which Pandas stores as NaN. NaN is a float, so the whole column becomes `float64`. After handling the missing value, convert with `astype("int64")`, or use the nullable `Int64` type.

</details>

**2. What is wrong with `sales_df[sales_df["amount"] > 500 and sales_df["store_id"] == 101]`?**

<details>
<summary>Show answer</summary>

Pandas needs `&` instead of `and`, and each condition in brackets: `sales_df[(sales_df["amount"] > 500) & (sales_df["store_id"] == 101)]`.

</details>

**3. How do you find sales rows whose store is not in the store master list?**

<details>
<summary>Show answer</summary>

Either `sales_df[~sales_df["store_id"].isin(stores_df["store_id"])]`, or a left merge with `indicator=True` and keep rows where `_merge == "left_only"`. Both find store 999.

</details>

**4. The raw total for store 103 is 2,130.00, but the clean total is 1,590.00. Why?**

<details>
<summary>Show answer</summary>

The raw data has sale_id 7 (540.00) twice. 2,130.00 − 540.00 = 1,590.00. Removing exact duplicates before aggregating gives the correct number.

</details>

**5. When would you choose PySpark over Pandas?**

<details>
<summary>Show answer</summary>

When the data is too big for one machine's memory or the job must scale, like millions of daily sales rows. Pandas is best for small and medium data, quick checks and data preparation scripts.

</details>

---
⬅️ Previous: [Functions, OOP, generators and decorators](04_Functions_OOP_Generators_And_Decorators.md) · 🏠 [Group home](README.md) · ➡️ Next: [Python with BigQuery and GCS](06_Python_With_BigQuery_And_GCS.md)
