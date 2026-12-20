# Python Basics Refresher

> **Group:** 02 · Python for Data Engineering · **Lesson 1 of 6** · **Study time:** about 25 minutes
>
> **You will learn:**
> - what Python is, and when to use a script or a notebook
> - the core data types, and why `0.1 + 0.2` is not exactly `0.3`
> - how to write conditions, loops and functions with default and keyword arguments
> - the difference between mutable and immutable values, and what "truthy" means

## 1. The big picture, in plain words

**Python** is a programming language that is easy to read and write. Data engineers use it every day. PySpark jobs, Pandas scripts, cloud client libraries and small "glue" scripts are all written in Python.

Python is **interpreted**: a program called the **interpreter** reads your code and runs it line by line. There is no separate build step. Python is also **dynamically typed**: a variable has no fixed type. The type belongs to the value the variable holds at that moment.

> 💡 **Analogy:** The interpreter is like a cook following a recipe. The cook reads one step, does it, then reads the next step. If step 5 has a mistake, the cook only finds out on reaching step 5.

### Scripts and notebooks

| | Script (`.py` file) | Notebook (Jupyter, Databricks) |
|---|---|---|
| How it runs | Top to bottom: `python daily_report.py` | Cell by cell, in any order |
| Best for | Production jobs, scheduled runs, `spark-submit` | Exploring data, testing ideas, quick charts |
| Code review in Git | Easy | Harder |

Production PySpark jobs are scripts. Notebooks are great for a first look at a new dataset.

## 2. Variables and core types

A **variable** is a name that points to a value. Five core types cover most of your daily work.

```python
store_id = 101            # int: whole number
unit_price = 60.0         # float: number with a decimal point
product_name = "Milk 1L"  # str: text
in_stock = True           # bool: True or False
discount = None           # None: "no value yet"

for value in [store_id, unit_price, product_name, in_stock, discount]:
    print(value, type(value).__name__)

qty_text = "10"           # values read from a CSV file arrive as text
qty = int(qty_text)
print(qty + 5)
print(float("600.00"), str(store_id) + "-A")
```

**Output:**

```text
101 int
60.0 float
Milk 1L str
True bool
None NoneType
15
600.0 101-A
```

`int()`, `float()` and `str()` convert a value from one type to another. You will use them all the time, because every value read from a CSV file is text.

> ⚠️ **Common mistake:** Writing `"10" + 5`. Python raises a `TypeError`, because it never turns text into a number for you. Convert first with `int()` or `float()`.

## 3. The float trap and `Decimal`

A **float** stores a number in binary (base 2). Most decimal fractions, like 0.1, have no exact binary form. Python stores the nearest possible value instead. Usually you never notice. Sometimes you do:

```python
import math
from decimal import Decimal, ROUND_DOWN

print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(1.13 * 100)
print(math.floor(1.13 * 100) / 100)   # we wanted 1.13

two_places = Decimal("0.01")
print(Decimal("0.1") + Decimal("0.2"))
print(Decimal("1.13").quantize(two_places, rounding=ROUND_DOWN))
print(Decimal("4.918273645123").quantize(two_places, rounding=ROUND_DOWN))
print(Decimal(1.13))                  # built from a float: the error comes too
print(round(2.5), round(3.5))
```

**Output:**

```text
0.30000000000000004
False
112.99999999999999
1.12
0.3
1.13
4.91
1.12999999999999989341858963598497211933135986328125
2 4
```

Look at the fourth line. To keep 2 decimals by cutting the extra digits (**truncating**), we multiply by 100, drop the fraction, and divide by 100. But `1.13 * 100` is `112.99999999999999` in binary, so we get 1.12. This is the **float trap**.

The **`Decimal`** type from the standard `decimal` module stores decimal digits exactly. `quantize(Decimal("0.01"), rounding=ROUND_DOWN)` keeps 2 decimals by cutting. Always build a `Decimal` from a string. `Decimal(1.13)` copies the float's error, as the output shows.

> 📌 **Remember:** Use `float` where tiny errors do not matter. Use `Decimal` (or `DECIMAL` in SQL) for money and business values that must be exact. Also, `round()` sends a half to the even neighbor: `round(2.5)` is 2 and `round(3.5)` is 4. Spark's `F.round` is different: it rounds a half up, so 2.5 becomes 3 (Spark's `F.bround` behaves like Python).

This trap is the reason your Precision Truncate change used decimal-safe truncation. The Spark version is in [Window functions, UDFs and Spark SQL](../06_Apache_Spark_and_PySpark/05_Window_Functions_UDFs_And_Spark_SQL.md), and the project story is in [Project: Precision Truncate](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md).

## 4. Operators

An **operator** is a symbol that works on values, like `+` or `==`. These results come from running each example.

| Kind | Operators | Example | Result |
|---|---|---|---|
| Arithmetic | `+ - * / // % **` | `7 / 2`, `7 // 2`, `7 % 2`, `2 ** 3` | `3.5`, `3`, `1`, `8` |
| Comparison | `== != > < >= <=` | `10 > 5` | `True` |
| Logical | `and or not` | `10 > 5 and 3 > 4` | `False` |
| Membership | `in`, `not in` | `"SKU001" in ["SKU001", "SKU002"]` | `True` |
| Identity | `is`, `is not` | `qty is None` (when qty is `None`) | `True` |

`/` always gives a float. `//` is **floor division**: it drops the fraction. `%` gives the remainder. Use `==` to compare values, and use `is` only to check for `None`.

## 5. Strings and f-strings

A **string** (`str`) is text. Strings come with built-in **methods**, which are functions attached to a value. Cleaning text is a big part of data work.

```python
raw_name = "  downtown store  "
clean_name = raw_name.strip().title()
print(clean_name)
print(clean_name.upper(), clean_name.lower())
print("SKU001"[3:], "SKU001".startswith("SKU"))
print("2025-03-01".split("-"))
print(", ".join(["101", "102", "103"]))
print("Milk 1L".replace("1L", "1 litre"))

store_id, total = 103, 1590
print(f"Store {store_id} sold {total:,.2f} today")
```

**Output:**

```text
Downtown Store
DOWNTOWN STORE downtown store
001 True
['2025', '03', '01']
101, 102, 103
Milk 1 litre
Store 103 sold 1,590.00 today
```

`strip()` removes spaces at both ends. `[3:]` is a **slice**: characters from position 3 to the end (positions start at 0). An **f-string** starts with `f` and puts values inside `{}`. The format `{total:,.2f}` means "comma for thousands, 2 decimals".

## 6. Conditions and loops

```python
on_hand = {"SKU001": 25, "SKU002": 4, "SKU003": 0}

for sku_id, qty in on_hand.items():
    if qty == 0:
        status = "stock-out"
    elif qty < 5:
        status = "low"
    else:
        status = "ok"
    print(sku_id, qty, status)

rows = [10, 5, None, 8, -1, 12]
for qty in rows:
    if qty is None:
        continue          # skip a bad row, go to the next one
    if qty < 0:
        print("negative qty found, stopping")
        break             # leave the loop at once
    print("processing qty", qty)
```

**Output:**

```text
SKU001 25 ok
SKU002 4 low
SKU003 0 stock-out
processing qty 10
processing qty 5
processing qty 8
negative qty found, stopping
```

- `if / elif / else` picks exactly one branch.
- `continue` jumps to the next item. `break` leaves the loop completely, so 12 is never processed.
- `range(1, 4)` gives 1, 2 and 3 (the end is not included). `while condition:` repeats until the condition becomes false.

## 7. Functions

A **function** is a named block of code you can reuse. `def` creates it, and `return` sends a result back.

```python
def line_amount(qty, unit_price, discount=0.0):
    """Return the amount for one sales line."""
    return qty * unit_price * (1 - discount)

print(line_amount(10, 60.0))
print(line_amount(10, 60.0, discount=0.1))
print(line_amount(unit_price=40.0, qty=5))

def total(*amounts):
    return sum(amounts)

def describe(**fields):
    return ", ".join(f"{key}={value}" for key, value in fields.items())

print(total(600, 200, 720))
print(describe(store_id=101, city="Pune"))
```

**Output:**

```text
600.0
540.0
200.0
1520
store_id=101, city=Pune
```

- A **default argument** (`discount=0.0`) is used when the caller does not pass a value.
- A **keyword argument** (`unit_price=40.0`) is passed by name, so the order does not matter.
- `*args` (here `*amounts`) collects any number of values into a tuple. `**kwargs` (here `**fields`) collects named values into a dict.
- The text in triple quotes under `def` is a **docstring**: a short description of the function.

## 8. Mutable vs immutable, and truthiness

A **mutable** value can change in place: list, dict and set. An **immutable** value cannot: int, float, str, bool and tuple. A string method like `upper()` never changes the string; it returns a new one.

```python
skus = ["SKU001", "SKU002"]
same_list = skus
same_list.append("SKU003")
print(skus)                     # changed too: both names point to one list

def add_sku(sku, basket=[]):    # trap: one list is shared by every call
    basket.append(sku)
    return basket

print(add_sku("SKU001"))
print(add_sku("SKU002"))

def add_sku_safe(sku, basket=None):
    if basket is None:
        basket = []
    basket.append(sku)
    return basket

print(add_sku_safe("SKU001"))
print(add_sku_safe("SKU002"))
```

**Output:**

```text
['SKU001', 'SKU002', 'SKU003']
['SKU001']
['SKU001', 'SKU002']
['SKU001']
['SKU002']
```

Python creates a default value **once**, when `def` runs, not on every call. So the default list in `add_sku` keeps growing. Use `None` as the default and create the list inside the function.

**Truthiness** means how a value behaves inside an `if`. These values count as false: `0`, `0.0`, `""`, `[]`, `{}`, `set()` and `None`. Everything else counts as true, even the text `"0"`.

```python
qty = 0                          # a real value: the shelf is empty
if not qty:
    print("treated as missing (wrong)")
if qty is None:
    print("missing")
else:
    print("qty is", qty)
```

**Output:**

```text
treated as missing (wrong)
qty is 0
```

> ⚠️ **Common mistake:** Writing `if not qty:` to find missing values. It also catches `qty = 0`, which is a real value (an empty shelf, a stock-out). In data pipelines, test for missing values with `is None`.

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Languages: Python, SQL, Java" and "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent."

Python runs through your whole CV. Your Fairway Stores pipeline is PySpark, which is Python. Your ai-analytics-agent and your ActiveMQ message bridge are Python programs. Interviewers often start with these basics to check your foundation. Questions like "Why is `0.1 + 0.2` not `0.3`?" and "What is wrong with a mutable default argument?" are very common.

> 🎯 **Interview tip:** When you explain the float trap, connect it to your work: "Floats are binary, so 1.13 × 100 becomes 112.99999999999999. That is why we truncated safety stock values with decimal types, not floats."

## Quick recap

- Python is interpreted and dynamically typed; the type belongs to the value, not the variable.
- Scripts run production jobs; notebooks are for exploring.
- CSV values arrive as text, so convert them with `int()` or `float()` before doing math.
- Floats are binary approximations; use `Decimal` from a string for exact business values.
- `/` gives a float, `//` drops the fraction, `%` gives the remainder.
- Functions support default and keyword arguments, plus `*args` and `**kwargs`.
- Never use a mutable value (like `[]`) as a default argument; use `None`.
- Check missing values with `is None`, not `if not value`, because 0 is a real value.

## Check yourself

**1. What does "dynamically typed" mean?**

<details>
<summary>Show answer</summary>

A variable has no fixed type. The type belongs to the value it holds at that moment, so the same name can hold an int now and a string later.

</details>

**2. Why does `math.floor(1.13 * 100) / 100` give 1.12, and how do you fix it?**

<details>
<summary>Show answer</summary>

1.13 cannot be stored exactly in binary, so `1.13 * 100` is `112.99999999999999`, and `floor` cuts it to 112. Fix it with `Decimal("1.13").quantize(Decimal("0.01"), rounding=ROUND_DOWN)`, which gives 1.13.

</details>

**3. What does `add_sku("SKU002")` return if `add_sku("SKU001")` was called first, and `add_sku` has `basket=[]` as its default?**

<details>
<summary>Show answer</summary>

`['SKU001', 'SKU002']`. The default list is created once, when `def` runs, so every call shares it. Use `basket=None` and create a new list inside the function.

</details>

**4. A row has `qty = 0`. Why is `if not qty:` a bad way to check for a missing quantity?**

<details>
<summary>Show answer</summary>

0 counts as false, so the row is treated as missing even though 0 is a real value (an empty shelf). Use `if qty is None:` instead.

</details>

**5. What do `7 / 2`, `7 // 2` and `7 % 2` return?**

<details>
<summary>Show answer</summary>

`3.5`, `3` and `1`. `/` always gives a float, `//` drops the fraction, and `%` gives the remainder.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Data structures and comprehensions](02_Data_Structures_And_Comprehensions.md)
