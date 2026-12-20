# Data Structures and Comprehensions

> **Group:** 02 · Python for Data Engineering · **Lesson 2 of 6** · **Study time:** about 30 minutes
>
> **You will learn:**
> - how to create and use lists, tuples, sets and dicts, and when to pick each one
> - why looking up a value in a set or dict is much faster than in a list
> - how to write list, dict and set comprehensions
> - how `sorted`, `enumerate`, `zip`, `Counter` and `defaultdict` save you time
> - the difference between a shallow copy and a deep copy

## 1. The big picture, in plain words

A **data structure** is a container that holds many values together. Python has four built-in containers: **list**, **tuple**, **set** and **dict**. Almost every data task uses them: a list of rows, a set of known store IDs, a dict of totals per store.

Choosing the right container makes code shorter, clearer and much faster.

> 💡 **Analogy:** A list is a queue of people: order matters, and the same person can stand twice. A tuple is a printed bill: fixed once printed. A set is a guest list: each name appears once. A dict is a phone book: you look up a name (the key) and get a number (the value).

## 2. Lists: ordered and changeable

A **list** keeps items in order and lets you change them. Positions (the **index**) start at 0, and `-1` means the last item.

```python
skus = ["SKU001", "SKU002", "SKU003"]
print(skus[0], skus[-1], skus[0:2])   # first, last, a slice

skus.append("SKU004")                 # add at the end
skus.insert(0, "SKU000")              # add at position 0
skus.remove("SKU000")                 # remove by value
last = skus.pop()                     # remove and return the last item
print(skus, last, len(skus))

qtys = [10, 5, 8, 2]
qtys.sort(reverse=True)               # sorts the list in place
print(qtys, sorted(["b", "a"]))       # sorted() returns a new list
```

**Output:**

```text
SKU001 SKU003 ['SKU001', 'SKU002']
['SKU001', 'SKU002', 'SKU003'] SKU004 3
[10, 8, 5, 2] ['a', 'b']
```

`list.sort()` changes the list itself and returns nothing. `sorted()` leaves the original alone and returns a new list.

## 3. Tuples: ordered and fixed

A **tuple** is like a list that cannot change. Use it for values that belong together, like a store and a SKU. Because a tuple is immutable, it can be a dict key. This is how you build a **composite key** (a key made of more than one value).

```python
key = (101, "SKU001")                 # store_id and sku_id together
store_id, sku_id = key                # unpacking
print(store_id, sku_id)

on_hand = {(101, "SKU001"): 25, (102, "SKU003"): 0}
print(on_hand[(102, "SKU003")])
```

**Output:**

```text
101 SKU001
0
```

**Unpacking** means giving each item of a tuple its own name in one line.

## 4. Sets: unique values, fast membership

A **set** holds each value only once and has no order. Sets are perfect for "is this value known?" checks and for comparing two groups.

```python
known_stores = {101, 102, 103}
stores_in_sales = {101, 102, 103, 999, 101}   # 101 written twice
print(len(stores_in_sales))                   # duplicates disappear
print(stores_in_sales - known_stores)         # difference: orphan stores
print(sorted(stores_in_sales & known_stores)) # intersection, sorted for printing
print(999 in known_stores)
```

**Output:**

```text
4
{999}
[101, 102, 103]
False
```

One line found the orphan store 999: a store that appears in sales but not in the store master list. `|` gives the union (all values from both sets).

## 5. Dicts: look up a value by its key

A **dict** (dictionary) stores **key → value** pairs. Keys are unique. Since Python 3.7, a dict keeps keys in the order you added them.

```python
product = {"sku_id": "SKU001", "name": "Milk 1L", "unit_price": 60.00}
print(product["name"])
print(product.get("category", "unknown"))   # no error if the key is missing

product["category"] = "Dairy"               # add or update a key
product.update({"unit_price": 62.00})
for key, value in product.items():
    print(key, "->", value)
print(list(product.keys()))
```

**Output:**

```text
Milk 1L
unknown
sku_id -> SKU001
name -> Milk 1L
unit_price -> 62.0
category -> Dairy
['sku_id', 'name', 'unit_price', 'category']
```

`product["category"]` raises a `KeyError` when the key is missing. `get()` returns a default value instead. A row from `csv.DictReader` is a dict, so you will use dicts constantly.

## 6. When to use which

| Container | Ordered? | Changeable? | Duplicates? | Use it for |
|---|---|---|---|---|
| `list` `[ ]` | Yes | Yes | Yes | Rows in order, a batch of records |
| `tuple` `( )` | Yes | No | Yes | Fixed groups, composite dict keys |
| `set` `{ }` | No | Yes | No | Unique values, fast "is it known?" checks |
| `dict` `{k: v}` | Yes (insertion order) | Yes | Keys: no | Lookups by key, totals per key |

> ⚠️ **Common mistake:** Writing `{}` to create an empty set. `{}` is an empty dict. Use `set()` for an empty set.

## 7. Lookup speed, in plain words

To answer `999 in some_list`, Python checks the items one by one until it finds a match or reaches the end. With 4 million rows, that is up to 4 million checks for every lookup.

A set or dict works differently. Python turns the value into a number called a **hash** and uses it to jump straight to the right slot. One lookup takes about the same time whether the set holds 10 values or 10 million.

> 💡 **Analogy:** Searching a list is like reading a register page by page to find one name. Searching a set is like a wall of numbered lockers: you work out the locker number from the name and open that locker directly.

So, when you check each row against a list of known IDs, turn that list into a set first.

## 8. Comprehensions

A **comprehension** builds a new list, dict or set from another collection in one readable line. The pattern is `[expression for item in collection if condition]`.

```python
amounts = [600.0, 200.0, 480.0, 700.0]
with_tax = [a * 1.05 for a in amounts]
big = [a for a in amounts if a >= 500]
print(with_tax)
print(big)

prices = {"SKU001": 60.0, "SKU002": 40.0, "SKU004": 350.0}
cheap = {sku: p for sku, p in prices.items() if p < 100}
print(cheap)

rows = [(101, "SKU001"), (101, "SKU002"), (102, "SKU001")]
print({store for store, sku in rows})
```

**Output:**

```text
[630.0, 210.0, 504.0, 735.0]
[600.0, 700.0]
{'SKU001': 60.0, 'SKU002': 40.0}
{101, 102}
```

Square brackets make a list, `{key: value ...}` makes a dict, and `{value ...}` makes a set. Keep comprehensions short. If one needs two `if`s and nested loops, a normal `for` loop is easier to read.

## 9. Handy built-ins: `sorted`, `enumerate` and `zip`

```python
products = [("SKU004", "Rice 5kg", 350.0), ("SKU002", "Bread", 40.0), ("SKU001", "Milk 1L", 60.0)]

by_price = sorted(products, key=lambda p: p[2])                  # cheapest first
print([p[0] for p in by_price])
print(sorted(products, key=lambda p: p[2], reverse=True)[0][1])  # most expensive

for position, (sku_id, name, price) in enumerate(products, start=1):
    print(position, sku_id, name)

store_ids = [101, 102, 103]
cities = ["Pune", "Mumbai", "Bhubaneswar"]
print(dict(zip(store_ids, cities)))
```

**Output:**

```text
['SKU002', 'SKU001', 'SKU004']
Rice 5kg
1 SKU004 Rice 5kg
2 SKU002 Bread
3 SKU001 Milk 1L
{101: 'Pune', 102: 'Mumbai', 103: 'Bhubaneswar'}
```

- `sorted(..., key=...)` sorts by whatever the key function returns. A **lambda** is a tiny one-line function; `lambda p: p[2]` returns the price.
- `enumerate()` gives a counter together with each item.
- `zip()` pairs items from two lists, position by position.

## 10. `Counter` and `defaultdict`

The `collections` module has two containers that save a lot of code.

```python
from collections import Counter, defaultdict

sold_skus = ["SKU001", "SKU002", "SKU001", "SKU004", "SKU001", "SKU003", "SKU005", "SKU001", "SKU004"]
counts = Counter(sold_skus)
print(counts)
print(counts.most_common(2))

skus_by_store = defaultdict(list)          # a missing key starts as []
for store_id, sku_id in [(101, "SKU001"), (101, "SKU002"), (103, "SKU004")]:
    skus_by_store[store_id].append(sku_id)
print(dict(skus_by_store))
```

**Output:**

```text
Counter({'SKU001': 4, 'SKU004': 2, 'SKU002': 1, 'SKU003': 1, 'SKU005': 1})
[('SKU001', 4), ('SKU004', 2)]
{101: ['SKU001', 'SKU002'], 103: ['SKU004']}
```

A **`Counter`** counts how often each value appears. A **`defaultdict`** creates a starting value for a missing key, so you never need "if key not in dict" checks.

## 11. Shallow copy vs deep copy

`b = a` does not copy anything. Both names point to the same object. To get a real copy, you have two choices.

```python
import copy

batch = [["SKU001", 10], ["SKU002", 5]]
shallow = copy.copy(batch)        # new outer list, same inner lists
deep = copy.deepcopy(batch)       # copies everything, all the way down

batch[0][1] = 99
print(shallow)
print(deep)
```

**Output:**

```text
[['SKU001', 99], ['SKU002', 5]]
[['SKU001', 10], ['SKU002', 5]]
```

A **shallow copy** creates a new outer list, but the inner lists are still shared, so the change to `batch` shows up in `shallow`. A **deep copy** copies every level, so `deep` is safe. `list(a)` and `a[:]` are also shallow copies.

## 12. Worked example: total sales per store

Let's put it together. Below are the 9 clean sales rows of the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)) as a list of dicts. We want the total amount per store.

```python
from collections import defaultdict

clean_sales = [
    {"sale_id": 1, "store_id": 101, "sku_id": "SKU001", "amount": 600.00},
    {"sale_id": 2, "store_id": 101, "sku_id": "SKU002", "amount": 200.00},
    {"sale_id": 3, "store_id": 102, "sku_id": "SKU001", "amount": 480.00},
    {"sale_id": 4, "store_id": 103, "sku_id": "SKU004", "amount": 700.00},
    {"sale_id": 5, "store_id": 101, "sku_id": "SKU001", "amount": 720.00},
    {"sale_id": 6, "store_id": 102, "sku_id": "SKU003", "amount": 360.00},
    {"sale_id": 7, "store_id": 103, "sku_id": "SKU005", "amount": 540.00},
    {"sale_id": 9, "store_id": 102, "sku_id": "SKU001", "amount": 540.00},
    {"sale_id": 10, "store_id": 103, "sku_id": "SKU004", "amount": 350.00},
]

totals = defaultdict(float)
for row in clean_sales:
    totals[row["store_id"]] += row["amount"]

for store_id, total in sorted(totals.items()):
    print(store_id, f"{total:,.2f}")
print("top store:", max(totals, key=totals.get))
print(f"grand total: {sum(totals.values()):,.2f}")
```

**Output:**

```text
101 1,520.00
102 1,380.00
103 1,590.00
top store: 103
grand total: 4,490.00
```

This is a "group by and sum" in plain Python. `max(totals, key=totals.get)` returns the key with the largest value. SQL does the same with `GROUP BY`, and Pandas with `groupby()`, as you will see in [Pandas and NumPy for data preparation](05_Pandas_And_NumPy_For_Data_Preparation.md).

> 🎯 **Interview tip:** Coding rounds love "group and total" problems. Say your plan first: "I will loop once over the rows and keep a running total per key in a defaultdict." Interviewers value the clear plan as much as the code.

## 13. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

Data preparation scripts are built from these containers. A set of known IDs finds bad keys. A dict of totals compares two outputs. A `Counter` finds duplicate keys. When you validated the agent's outputs, comparing expected and actual results is exactly this kind of work.

## Quick recap

- A list is ordered and changeable; a tuple is ordered and fixed; a set holds unique values; a dict maps keys to values.
- Tuples can be dict keys, which makes them good composite keys like `(store_id, sku_id)`.
- Set and dict lookups use a hash, so they stay fast as the data grows; list lookups scan every item.
- Comprehensions build lists, dicts and sets in one readable line.
- `sorted(key=...)`, `enumerate()` and `zip()` remove a lot of manual loop code.
- `Counter` counts values; `defaultdict` gives missing keys a starting value.
- `b = a` copies nothing; a shallow copy shares inner objects; a deep copy copies everything.

## Check yourself

**1. You must check 4 million sale rows against 300 known store IDs. Should the IDs be in a list or a set? Why?**

<details>
<summary>Show answer</summary>

A set. A set lookup jumps straight to the value using its hash, while a list lookup scans items one by one. With millions of checks, the set is far faster.

</details>

**2. Why can a tuple be a dict key, but a list cannot?**

<details>
<summary>Show answer</summary>

Dict keys must be immutable so their hash never changes. A tuple cannot change, so it is allowed. A list can change, so Python refuses it as a key.

</details>

**3. Write a comprehension that keeps only the amounts of 500 or more from `amounts = [600.0, 200.0, 480.0, 700.0]`.**

<details>
<summary>Show answer</summary>

```python
big = [a for a in amounts if a >= 500]   # [600.0, 700.0]
```

</details>

**4. What is the difference between `list.sort()` and `sorted(list)`?**

<details>
<summary>Show answer</summary>

`list.sort()` sorts the list in place and returns `None`. `sorted()` returns a new sorted list and leaves the original unchanged.

</details>

**5. After `shallow = copy.copy(batch)`, you change `batch[0][1]`. Does `shallow` change? Why?**

<details>
<summary>Show answer</summary>

Yes. A shallow copy creates a new outer list, but the inner lists are shared. Use `copy.deepcopy()` when the data has nested lists or dicts.

</details>

---
⬅️ Previous: [Python basics refresher](01_Python_Basics_Refresher.md) · 🏠 [Group home](README.md) · ➡️ Next: [Files, errors, logging and modules](03_Files_Errors_Logging_And_Modules.md)
