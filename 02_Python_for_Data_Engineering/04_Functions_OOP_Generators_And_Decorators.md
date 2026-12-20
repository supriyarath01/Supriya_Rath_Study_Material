# Functions, OOP, Generators and Decorators

> **Group:** 02 · Python for Data Engineering · **Lesson 4 of 6** · **Study time:** about 25 minutes
>
> **You will learn:**
> - how functions can be stored and passed like values, and how to use `lambda`, `map` and `filter`
> - how to write classes with `__init__`, methods, inheritance and `super()`, and when a dataclass helps
> - how generators with `yield` process big files without loading them into memory
> - how decorators add timing and retries around a function, and what a context manager does

## 1. The big picture, in plain words

Lesson 1 showed how to write a function. This lesson shows four ideas that make Python code reusable and efficient: functions as values, classes, generators and decorators. You will meet all four in real pipeline code, and interviewers ask about each of them.

## 2. Functions are values

In Python, a function is an object, just like a number or a list. You can store it in a variable, put it in a list, or pass it to another function.

```python
def add_tax(amount):
    return round(amount * 1.05, 2)

rule = add_tax                            # a function is a value, like a number
print(rule(600.0))

def apply_to_all(values, func):           # a function that takes a function
    return [func(v) for v in values]

amounts = [600.0, 200.0, 480.0]
print(apply_to_all(amounts, add_tax))
print(list(map(add_tax, amounts)))
print(list(filter(lambda a: a > 300, amounts)))
```

**Output:**

```text
630.0
[630.0, 210.0, 504.0]
[630.0, 210.0, 504.0]
[600.0, 480.0]
```

- A **lambda** is a small function without a name, written in one line: `lambda a: a > 300`.
- **`map(func, items)`** applies a function to every item.
- **`filter(func, items)`** keeps the items where the function returns true.

Both `map` and `filter` return lazy objects, so we wrap them in `list()` to see the values. Many Python developers prefer comprehensions, which do the same job and read more clearly.

## 3. Classes and objects

A **class** is a blueprint that bundles data and behavior together. An **object** (or **instance**) is one thing built from that blueprint.

> 💡 **Analogy:** A class is a cookie cutter; objects are the cookies. One `Product` class can stamp out Milk, Bread and Rice, each with its own values.

```python
class Product:
    def __init__(self, sku_id, name, unit_price):
        self.sku_id = sku_id          # attributes: data the object holds
        self.name = name
        self.unit_price = unit_price

    def line_amount(self, qty):       # a method: behavior of the object
        return qty * self.unit_price

    def __str__(self):                # friendly text for people
        return f"{self.name} ({self.sku_id})"

    def __repr__(self):               # exact text for developers
        return f"Product({self.sku_id!r}, {self.name!r}, {self.unit_price})"

milk = Product("SKU001", "Milk 1L", 60.0)
print(milk.line_amount(10))
print(str(milk))
print([milk])                         # a list shows the repr of its items
```

**Output:**

```text
600.0
Milk 1L (SKU001)
[Product('SKU001', 'Milk 1L', 60.0)]
```

- **`__init__`** is the **constructor**: it runs when you create an object and sets its starting values.
- **`self`** is the object itself. Python passes it automatically as the first argument of every method.
- A **method** is a function defined inside a class.
- **`__str__`** gives readable text for `print()`. **`__repr__`** gives an exact, unambiguous text for debugging. Lists and the console use `__repr__`.

### Inheritance and `super()`

**Inheritance** lets a child class reuse and extend a parent class. Here is a small set of data quality checks. The parent `Check` holds the shared logic; each child only decides what "valid" means.

```python
class Check:
    """A data quality check on one column of a list of rows."""

    def __init__(self, name, column):
        self.name = name
        self.column = column

    def failed_ids(self, rows):
        return [r["sale_id"] for r in rows if not self.is_valid(r[self.column])]

    def is_valid(self, value):
        raise NotImplementedError     # each child class decides

    def __str__(self):
        return f"{self.name} on {self.column}"


class NotNullCheck(Check):
    def __init__(self, column):
        super().__init__("not_null", column)    # reuse the parent's setup

    def is_valid(self, value):
        return value is not None


class PositiveCheck(Check):
    def __init__(self, column):
        super().__init__("positive", column)

    def is_valid(self, value):
        return value is None or value > 0       # nulls are another check's job


rows = [{"sale_id": 1, "qty": 10}, {"sale_id": 8, "qty": None}, {"sale_id": 12, "qty": -3}]
for check in [NotNullCheck("qty"), PositiveCheck("qty")]:
    print(f"{check}: failed sale_ids {check.failed_ids(rows)}")
```

**Output:**

```text
not_null on qty: failed sale_ids [8]
positive on qty: failed sale_ids [12]
```

`super().__init__(...)` calls the parent's constructor, so the child does not repeat that code. The loop treats both checks the same way, yet each behaves differently. That idea is called **polymorphism**. Adding a new rule later means adding one small class. Row 12 is a made-up bad row for this example. The four pillars of object-oriented programming are taught in depth, with Java, in [OOP in Java](../11_Java/02_OOP_In_Java.md).

### Dataclasses

A **dataclass** writes `__init__`, `__repr__` and `__eq__` for you. Use it for classes that mainly hold data, like one sales record.

```python
from dataclasses import dataclass

@dataclass
class Sale:
    sale_id: int
    store_id: int
    sku_id: str
    qty: int
    amount: float

first = Sale(7, 103, "SKU005", 3, 540.0)
second = Sale(7, 103, "SKU005", 3, 540.0)    # the same row, sent twice
print(first)
print(first == second)                       # compares the field values
```

**Output:**

```text
Sale(sale_id=7, store_id=103, sku_id='SKU005', qty=3, amount=540.0)
True
```

## 4. Iterators and generators

An **iterable** is anything you can loop over: a list, a dict, a file. An **iterator** is the object that hands out items one at a time; `next()` asks it for the next item.

A **generator** is a function that uses **`yield`** instead of `return`. Each `yield` hands out one value and pauses the function until the next value is requested. Values are produced only when needed, so a generator can process a 2 GB file while holding just one row in memory.

```python
import csv

def read_rows(path):
    """Yield one row at a time instead of loading the whole file."""
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            yield row

rows = read_rows("sample_data/sales.csv")
print(type(rows).__name__)
first = next(rows)                       # get just the first row
print(first["sale_id"], first["amount"])
missing = [r["sale_id"] for r in rows if r["qty"] == ""]
print("rows with missing qty:", missing)
print("rows left:", len(list(rows)))     # a generator can be used only once
```

**Output:**

```text
generator
1 600.00
rows with missing qty: ['8']
rows left: 0
```

A **generator expression** looks like a list comprehension with round brackets: `sum(float(r["amount"]) for r in rows if r["amount"])`. It also produces values one by one, without building a list.

> 💡 **Analogy:** A list is a full tray of 1,000 cups of tea, made before anyone asks. A generator is a tea stall that makes one cup each time a customer orders. The stall needs very little space.

> ⚠️ **Common mistake:** Looping over the same generator twice. The second loop gets nothing, as `rows left: 0` shows. Create a new generator, or store the values in a list if you truly need them twice.

## 5. Decorators

A **decorator** is a function that wraps another function to add behavior before or after it, without changing its code. You apply it with `@decorator_name` above the `def`.

### A timing decorator

```python
import functools
import time

def timed(func):
    @functools.wraps(func)                 # keep the original function's name
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.perf_counter() - start:.2f} s")
        return result
    return wrapper

@timed
def load_sales():
    time.sleep(0.2)                        # pretend to read a big file
    return 12

print(load_sales())
```

**Example output (yours may look slightly different):**

```text
load_sales took 0.20 s
12
```

`@timed` is the same as writing `load_sales = timed(load_sales)`. The `wrapper` takes `*args, **kwargs`, so it works for any function.

### A retry decorator for flaky calls

Network calls fail sometimes: a broker restarts, a cloud API times out. A **retry** tries again a few times, waiting a little longer each time. Waiting longer after each failure is called **backoff**.

```python
import functools
import time

def retry(times=3, wait_seconds=1):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except ConnectionError as err:
                    print(f"attempt {attempt} failed: {err}")
                    if attempt == times:
                        raise                        # give up: let the error surface
                    time.sleep(wait_seconds * attempt)  # wait longer each time
        return wrapper
    return decorator

calls = {"count": 0}

@retry(times=3, wait_seconds=0)
def send_status():
    calls["count"] += 1
    if calls["count"] < 3:
        raise ConnectionError("broker not reachable")  # a flaky network call
    return "sent"

print(send_status())
```

**Output:**

```text
attempt 1 failed: broker not reachable
attempt 2 failed: broker not reachable
sent
```

The decorator takes its own arguments (`times`, `wait_seconds`), so it has one more layer of functions. We set `wait_seconds=0` only to make the example fast. Retry only errors that may pass by themselves, like `ConnectionError`. A wrong value in the data will fail every time, so retrying it only wastes time.

> 🎯 **Interview tip:** If asked "What is a decorator?", say: "A function that wraps another function to add behavior, like timing, logging or retries, without changing the original code." Then mention the retry example.

## 6. Context managers, briefly

A **context manager** is an object that sets something up and always cleans it up, used with `with`. You already used one: `with open(...)` closes the file. Behind the scenes, `with` calls the object's `__enter__` method at the start and `__exit__` at the end. The `contextlib` module lets you write one as a generator.

```python
from contextlib import contextmanager

@contextmanager
def step(name):
    print(f"start {name}")
    try:
        yield                          # the code inside "with" runs here
    finally:
        print(f"end {name}")           # runs even if the step fails

with step("cleaning"):
    print("removing duplicates")
```

**Output:**

```text
start cleaning
removing duplicates
end cleaning
```

Database connections, locks and temporary files all use this pattern.

## 7. Where this shows up on your CV

> 🧾 **On your CV:** "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

Your message bridge retries with backoff when a call fails, which is exactly what the retry decorator does. Generators are how a Python script reads large files row by row. Classes keep code organized, for example one class per validation rule. Interviewers also ask about decorators and generators to see if you know Python beyond the basics.

## Quick recap

- Functions are values: you can store them, pass them, and return them.
- `lambda` makes a tiny unnamed function; `map` and `filter` apply functions to items.
- A class bundles data (attributes) and behavior (methods); `__init__` sets up a new object and `self` is the object.
- Inheritance reuses a parent class; `super()` calls the parent's methods.
- `__str__` is for people, `__repr__` is for developers; a dataclass writes them for you.
- Generators `yield` one value at a time, so they use very little memory, and they can be used only once.
- A decorator wraps a function to add behavior such as timing or retries with backoff.
- Context managers (`with`) guarantee cleanup.

## Check yourself

**1. What is `self` in a Python method?**

<details>
<summary>Show answer</summary>

The object the method was called on. Python passes it automatically as the first argument, so `milk.line_amount(10)` runs `line_amount(milk, 10)`.

</details>

**2. What is the difference between `return` and `yield`?**

<details>
<summary>Show answer</summary>

`return` ends the function and sends back one result. `yield` sends back one value, pauses the function, and continues from the same place when the next value is requested. A function with `yield` is a generator.

</details>

**3. Why are generators useful for a 2 GB file?**

<details>
<summary>Show answer</summary>

A generator reads and hands out one row at a time, so only one row is in memory. A list would load all rows at once and could run out of memory.

</details>

**4. Write a one-line expression that keeps amounts above 300 from `amounts = [600.0, 200.0, 480.0]` using `filter` and a `lambda`.**

<details>
<summary>Show answer</summary>

```python
list(filter(lambda a: a > 300, amounts))   # [600.0, 480.0]
```

</details>

**5. Your retry decorator retries every error 3 times. Why is that a bad idea for a `ValueError` caused by bad data?**

<details>
<summary>Show answer</summary>

Bad data fails the same way every time, so retrying only wastes time and delays the real alert. Retry only temporary errors, like a connection failure, and let data errors fail fast.

</details>

---
⬅️ Previous: [Files, errors, logging and modules](03_Files_Errors_Logging_And_Modules.md) · 🏠 [Group home](README.md) · ➡️ Next: [Pandas and NumPy for data preparation](05_Pandas_And_NumPy_For_Data_Preparation.md)
