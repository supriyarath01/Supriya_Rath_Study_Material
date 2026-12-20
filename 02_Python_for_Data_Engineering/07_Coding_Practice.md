# Python Coding Practice

> **Group:** 02 · Python for Data Engineering · **Practice** · **Study time:** about 25 minutes
>
> **How to use this file:** Try each problem on your own first, in an editor, and run it. Open the hint only if you are stuck. Then compare your code and output with the solution. Problems go from easy to medium.

These are typical problems from Python coding rounds for data engineers. Problems 12 and 14 read the practice dataset, so run them where `sample_data` is next to your script.

### Problem 1 (easy). Reverse the words in a sentence

**Task:** Write `reverse_words(text)` that returns the words in reverse order.

**Data:** `"daily sales job finished"`

<details>
<summary>Hint</summary>

Split into a list of words, reverse the list with a slice, then join with spaces.

</details>

<details>
<summary>Solution</summary>

```python
def reverse_words(text):
    return " ".join(text.split()[::-1])

print(reverse_words("daily sales job finished"))
```

**Output:**

```text
finished job sales daily
```

**Why it works:** `split()` makes a list of words, `[::-1]` is a slice that walks the list backwards, and `" ".join()` glues the words back together.

</details>

### Problem 2 (easy). Count words

**Task:** Count how often each word appears, most frequent first.

**Data:** `"milk bread milk eggs milk bread"`

<details>
<summary>Hint</summary>

`collections.Counter` counts items in a list for you.

</details>

<details>
<summary>Solution</summary>

```python
from collections import Counter

text = "milk bread milk eggs milk bread"
print(Counter(text.split()).most_common())
```

**Output:**

```text
[('milk', 3), ('bread', 2), ('eggs', 1)]
```

**Why it works:** `Counter` builds a dict of word → count in one pass, and `most_common()` sorts it by count.

</details>

### Problem 3 (easy). Count ERROR lines in a log

**Task:** Count the lines with the level `ERROR` and print the first one.

**Data:**

```python
log_text = """2025-03-04 02:00:05 INFO read 12 raw rows
2025-03-04 02:00:09 WARNING 2 rows sent to quarantine
2025-03-04 02:01:12 ERROR could not reach the broker
2025-03-04 02:01:20 INFO retry 1
2025-03-04 02:01:31 ERROR could not reach the broker"""
```

<details>
<summary>Hint</summary>

Use `splitlines()` and keep the lines that contain `" ERROR "` with spaces around it.

</details>

<details>
<summary>Solution</summary>

```python
log_text = """2025-03-04 02:00:05 INFO read 12 raw rows
2025-03-04 02:00:09 WARNING 2 rows sent to quarantine
2025-03-04 02:01:12 ERROR could not reach the broker
2025-03-04 02:01:20 INFO retry 1
2025-03-04 02:01:31 ERROR could not reach the broker"""

error_lines = [line for line in log_text.splitlines() if " ERROR " in line]
print(len(error_lines))
print(error_lines[0])
```

**Output:**

```text
2
2025-03-04 02:01:12 ERROR could not reach the broker
```

**Why it works:** The spaces around `ERROR` stop false matches, such as a message that contains the word "ERRORS". For a real log file, loop over the open file line by line instead of reading it all.

</details>

### Problem 4 (easy). Find duplicate IDs

**Task:** Return the sale IDs that appear more than once, sorted.

**Data:** `[1, 2, 3, 7, 7, 8, 9, 3]`

<details>
<summary>Hint</summary>

Count each ID, then keep the IDs with a count above 1.

</details>

<details>
<summary>Solution</summary>

```python
from collections import Counter

sale_ids = [1, 2, 3, 7, 7, 8, 9, 3]
duplicates = sorted(i for i, n in Counter(sale_ids).items() if n > 1)
print(duplicates)
```

**Output:**

```text
[3, 7]
```

**Why it works:** One pass counts every ID, so this stays fast for millions of IDs. A nested loop that compares every pair would be far slower.

</details>

### Problem 5 (easy). Remove duplicates but keep the order

**Task:** Remove repeated store IDs, keeping the first time each one appears.

**Data:** `[103, 101, 103, 999, 101, 102]`

<details>
<summary>Hint</summary>

`set()` loses the order. Use a set only to remember what you have already seen.

</details>

<details>
<summary>Solution</summary>

```python
def dedupe_keep_order(items):
    seen = set()
    result = []
    for item in items:
        if item not in seen:
            seen.add(item)
            result.append(item)
    return result

store_ids = [103, 101, 103, 999, 101, 102]
print(dedupe_keep_order(store_ids))
print(list(dict.fromkeys(store_ids)))      # a one-line alternative
```

**Output:**

```text
[103, 101, 999, 102]
[103, 101, 999, 102]
```

**Why it works:** The set gives fast "seen before?" checks, and the list keeps the order. `dict.fromkeys()` works too, because dict keys are unique and keep insertion order.

</details>

### Problem 6 (easy). Second largest value

**Task:** Return the second largest distinct value, or `None` if there is none.

**Data:** `[600, 200, 720, 480, 720]` and `[5, 5]`

<details>
<summary>Hint</summary>

Duplicates of the maximum must not count. Remove them first.

</details>

<details>
<summary>Solution</summary>

```python
def second_largest(values):
    unique = set(values)
    if len(unique) < 2:
        return None
    unique.remove(max(unique))
    return max(unique)

print(second_largest([600, 200, 720, 480, 720]))
print(second_largest([5, 5]))
```

**Output:**

```text
600
None
```

**Why it works:** The set removes the repeated 720, so removing the maximum leaves 600 as the new maximum. `sorted(set(values))[-2]` also works but sorts everything.

</details>

### Problem 7 (easy). Anagram check

**Task:** Return `True` if two words use exactly the same letters, ignoring case and spaces.

**Data:** `"Listen"` and `"Silent"`; `"milk"` and `"mild"`

<details>
<summary>Hint</summary>

Two words are anagrams when their letter counts are equal.

</details>

<details>
<summary>Solution</summary>

```python
from collections import Counter

def is_anagram(a, b):
    def normalize(s):
        return Counter(s.replace(" ", "").lower())
    return normalize(a) == normalize(b)

print(is_anagram("Listen", "Silent"), is_anagram("milk", "mild"))
```

**Output:**

```text
True False
```

**Why it works:** Two `Counter` objects are equal when every letter has the same count. `sorted(a) == sorted(b)` is another common answer.

</details>

### Problem 8 (medium). Merge two dicts and sum the values

**Task:** Combine two days of quantity per SKU into one dict. Add the values when a SKU appears in both.

**Data:** `day1 = {"SKU001": 18, "SKU002": 5, "SKU004": 2}` and `day2 = {"SKU001": 12, "SKU003": 4, "SKU005": 3}`

<details>
<summary>Hint</summary>

Start from a copy of the first dict and use `get(key, 0)` for keys that may be missing.

</details>

<details>
<summary>Solution</summary>

```python
day1 = {"SKU001": 18, "SKU002": 5, "SKU004": 2}
day2 = {"SKU001": 12, "SKU003": 4, "SKU005": 3}

merged = dict(day1)                          # copy, so day1 stays unchanged
for sku_id, qty in day2.items():
    merged[sku_id] = merged.get(sku_id, 0) + qty
print(merged)
```

**Output:**

```text
{'SKU001': 30, 'SKU002': 5, 'SKU004': 2, 'SKU003': 4, 'SKU005': 3}
```

**Why it works:** `get(sku_id, 0)` returns 0 for a new SKU, so one line handles both cases. `Counter(day1) + Counter(day2)` also works, but it drops keys whose total is 0 or less.

</details>

### Problem 9 (medium). Top-N SKUs by quantity

**Task:** From clean sales lines `(sku_id, qty)`, return the 2 SKUs with the highest total quantity.

**Data:** the 9 clean sales lines of the practice dataset:

```python
clean_lines = [("SKU001", 10), ("SKU002", 5), ("SKU001", 8), ("SKU004", 2), ("SKU001", 12),
               ("SKU003", 4), ("SKU005", 3), ("SKU001", 9), ("SKU004", 1)]
```

<details>
<summary>Hint</summary>

Total the quantity per SKU first, then ask for the most common.

</details>

<details>
<summary>Solution</summary>

```python
from collections import Counter

clean_lines = [("SKU001", 10), ("SKU002", 5), ("SKU001", 8), ("SKU004", 2), ("SKU001", 12),
               ("SKU003", 4), ("SKU005", 3), ("SKU001", 9), ("SKU004", 1)]

qty_by_sku = Counter()
for sku_id, qty in clean_lines:
    qty_by_sku[sku_id] += qty
print(qty_by_sku.most_common(2))
```

**Output:**

```text
[('SKU001', 39), ('SKU002', 5)]
```

**Why it works:** A `Counter` can add any number, not just 1. The quantities add up to 54, the clean total quantity of the dataset.

</details>

### Problem 10 (medium). Split a list into batches

**Task:** Split a list into batches of a given size. The last batch may be smaller.

**Data:** `[1, 2, 3, 4, 5, 6, 7]`, batch size 3

<details>
<summary>Hint</summary>

`range(0, len(items), size)` gives the start position of each batch.

</details>

<details>
<summary>Solution</summary>

```python
def batches(items, size):
    for start in range(0, len(items), size):
        yield items[start:start + size]

print(list(batches([1, 2, 3, 4, 5, 6, 7], 3)))
```

**Output:**

```text
[[1, 2, 3], [4, 5, 6], [7]]
```

**Why it works:** Slicing past the end of a list is safe, so the last batch is just shorter. Using `yield` makes this a generator, handy for sending rows to an API or database in chunks.

</details>

### Problem 11 (medium). Parse `key=value` config lines

**Task:** Turn config text into a dict. Skip blank lines and comments that start with `#`.

**Data:**

```python
config_text = """
# daily sales job settings
env = prod
raw_bucket = gs://retail-raw-data
max_retries = 3
"""
```

<details>
<summary>Hint</summary>

Split each line at the first `=` only, and `strip()` both sides.

</details>

<details>
<summary>Solution</summary>

```python
config_text = """
# daily sales job settings
env = prod
raw_bucket = gs://retail-raw-data
max_retries = 3
"""

def parse_config(text):
    config = {}
    for line in text.splitlines():
        line = line.strip()
        if not line or line.startswith("#"):
            continue                          # skip blank lines and comments
        key, value = line.split("=", 1)       # split at the first "=" only
        config[key.strip()] = value.strip()
    return config

print(parse_config(config_text))
```

**Output:**

```text
{'env': 'prod', 'raw_bucket': 'gs://retail-raw-data', 'max_retries': '3'}
```

**Why it works:** `split("=", 1)` keeps any later `=` inside the value. Notice that `'3'` is still a string; convert it with `int()` where you use it.

</details>

### Problem 12 (medium). Group SKUs by store

**Task:** Read `sales.csv` and print, for each store, the sorted list of different SKUs it sold.

**Data:** `sample_data/sales.csv`

<details>
<summary>Hint</summary>

Use a `defaultdict(set)`: the set removes repeated SKUs automatically.

</details>

<details>
<summary>Solution</summary>

```python
import csv
from collections import defaultdict

skus_by_store = defaultdict(set)
with open("sample_data/sales.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        skus_by_store[row["store_id"]].add(row["sku_id"])

for store_id in sorted(skus_by_store):
    print(store_id, sorted(skus_by_store[store_id]))
```

**Output:**

```text
101 ['SKU001', 'SKU002']
102 ['SKU001', 'SKU003']
103 ['SKU004', 'SKU005']
999 ['SKU001']
```

**Why it works:** Each new store key starts as an empty set. Store 999 appears because this is raw data; a validation step would quarantine it.

</details>

### Problem 13 (medium). Flatten a nested list

**Task:** Turn a list that contains lists (at any depth) into one flat list.

**Data:** `[[101, 102], [103, [104, 105]], 106]`

<details>
<summary>Hint</summary>

If an item is a list, flatten it with the same function (recursion).

</details>

<details>
<summary>Solution</summary>

```python
def flatten(items):
    result = []
    for item in items:
        if isinstance(item, list):
            result.extend(flatten(item))      # the function calls itself
        else:
            result.append(item)
    return result

print(flatten([[101, 102], [103, [104, 105]], 106]))
```

**Output:**

```text
[101, 102, 103, 104, 105, 106]
```

**Why it works:** **Recursion** means a function calls itself on a smaller piece of the problem. Each inner list is flattened the same way until only plain values are left.

</details>

### Problem 14 (medium). Validate records and return the bad ones

**Task:** Check every row of `sales.csv`. Return `(sale_id, reason)` for rows with a missing qty or amount, an unknown store, or an amount that is not `qty × unit_price`.

**Data:** `sample_data/sales.csv`, `stores.csv` and `products.csv`

<details>
<summary>Hint</summary>

Load the store IDs into a set and the prices into a dict first. Compare money with a small tolerance (0.01), not with `==`.

</details>

<details>
<summary>Solution</summary>

```python
import csv

def read_csv(path):
    with open(path, newline="", encoding="utf-8") as f:
        return list(csv.DictReader(f))

def find_bad_rows(sales, stores, products):
    known_stores = {s["store_id"] for s in stores}
    prices = {p["sku_id"]: float(p["unit_price"]) for p in products}
    bad = []
    for row in sales:
        if row["qty"] == "" or row["amount"] == "":
            bad.append((row["sale_id"], "missing qty or amount"))
        elif row["store_id"] not in known_stores:
            bad.append((row["sale_id"], "unknown store"))
        elif abs(int(row["qty"]) * prices[row["sku_id"]] - float(row["amount"])) > 0.01:
            bad.append((row["sale_id"], "amount is not qty x unit_price"))
    return bad

print(find_bad_rows(read_csv("sample_data/sales.csv"),
                    read_csv("sample_data/stores.csv"),
                    read_csv("sample_data/products.csv")))
```

**Output:**

```text
[('8', 'missing qty or amount'), ('11', 'unknown store')]
```

**Why it works:** The checks run in order, so each bad row gets one clear reason. The amount rule passes for every other row. The tolerance avoids false alarms from the float trap. This is the same idea as the business-rule checks in your BigQuery validation scripts.

</details>

---
⬅️ Previous: [Python with BigQuery and GCS](06_Python_With_BigQuery_And_GCS.md) · 🏠 [Group home](README.md) · ➡️ Next: [Python cheat sheet](08_Cheat_Sheet.md)
