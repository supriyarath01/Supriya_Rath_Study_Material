# Python for Data Engineering: Cheat Sheet

> **Group:** 02 · Python for Data Engineering · **Study time:** about 5 minutes · Use this for revision, not first-time learning.

## Core types and traps

| Type | Example | Mutable? | Trap to remember |
|---|---|---|---|
| `int` | `101` | No | `7 / 2` is `3.5`; `7 // 2` is `3` |
| `float` | `60.0` | No | `0.1 + 0.2` is `0.30000000000000004` |
| `str` | `"SKU001"` | No | CSV values are always strings; `"10" + 5` is an error |
| `bool` | `True` | No | `0`, `""`, `[]`, `{}`, `None` are all falsy |
| `None` | `None` | No | Check with `is None`, never `if not qty` (0 is real) |
| `list` | `[1, 2]` | Yes | Never use `[]` as a default argument |
| `tuple` | `(101, "SKU001")` | No | Can be a dict key (composite key) |
| `set` | `{101, 102}` | Yes | `{}` is an empty dict; use `set()` |
| `dict` | `{"sku": 1}` | Yes | `d[k]` raises `KeyError`; `d.get(k, default)` does not |

```python
from decimal import Decimal, ROUND_DOWN
Decimal("1.13").quantize(Decimal("0.01"), rounding=ROUND_DOWN)   # 1.13, exact
math.floor(1.13 * 100) / 100                                      # 1.12, the float trap
round(2.5)                                                        # 2 (half to even)
```

## Strings

```python
"  downtown  ".strip().title()     # 'Downtown'
"2025-03-01".split("-")            # ['2025', '03', '01']
", ".join(["101", "102"])          # '101, 102'
"SKU001"[3:]                       # '001'
f"{1590:,.2f}"                     # '1,590.00'
```

## Containers, comprehensions and built-ins

```python
[a for a in amounts if a >= 500]               # list comprehension
{sku: p for sku, p in prices.items() if p < 100}  # dict comprehension
{store for store, sku in rows}                 # set comprehension
sorted(products, key=lambda p: p[2], reverse=True)
for i, item in enumerate(items, start=1): ...
dict(zip(store_ids, cities))
stores_in_sales - known_stores                 # set difference: orphans
```

```python
from collections import Counter, defaultdict
Counter(skus).most_common(2)        # top 2 with counts
totals = defaultdict(float)         # missing key starts at 0.0
totals[row["store_id"]] += row["amount"]
```

| Lookup | Speed |
|---|---|
| `x in list` | Scans every item: slow for big lists |
| `x in set` / `key in dict` | Hash lookup: fast at any size |

Copies: `b = a` copies nothing · `copy.copy(a)` shallow (inner objects shared) · `copy.deepcopy(a)` copies all levels.

## Functions

```python
def line_amount(qty, unit_price, discount=0.0): ...   # default argument
line_amount(unit_price=40.0, qty=5)                    # keyword arguments
def total(*amounts): ...                               # extra values -> tuple
def describe(**fields): ...                            # extra named values -> dict
```

## Files, JSON, paths

```python
with open("sample_data/sales.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))        # list of dicts of strings
json.dumps(d)                             # dict -> JSON text (json.loads reverses it)
json.dump(d, f)                           # dict -> JSON file (json.load reverses it)
Path("sample_data") / "sales.csv"         # pathlib join
Path("sample_data").glob("*.csv")         # find files
```

Modes: `"r"` read · `"w"` replace · `"a"` append.

## Errors and logging

```python
class DataValidationError(Exception): ...
try:
    qty = parse_qty(raw)
except DataValidationError as err:   # only this kind of error
    ...
else:                                # no error happened
    ...
finally:                             # always runs: cleanup
    ...

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")
logger = logging.getLogger("daily_sales_job")
logger.info("read 12 raw rows")
```

Levels: DEBUG < INFO < WARNING < ERROR < CRITICAL. Never write `except Exception: pass`.

## Project plumbing

| Need | Tool |
|---|---|
| Run code only when the file is run directly | `if __name__ == "__main__":` |
| Separate packages per project | `python -m venv .venv` |
| Same library versions everywhere | `requirements.txt` with pinned versions |
| Settings per environment | `os.environ.get("PIPELINE_ENV", "dev")` |
| Business date for re-runs | `argparse`: `--run-date 2025-03-01` → `args.run_date` |

## OOP, generators, decorators

```python
class Product:
    def __init__(self, sku_id, unit_price):   # constructor; self = the object
        self.sku_id = sku_id
        self.unit_price = unit_price
class NotNullCheck(Check):                    # inheritance
    def __init__(self, column):
        super().__init__("not_null", column)  # call the parent

def read_rows(path):                          # generator: one row at a time
    with open(path) as f:
        for line in f:
            yield line

@retry(times=3, wait_seconds=1)               # decorator wraps a function
def send_status(): ...
```

`__str__` is for people · `__repr__` is for developers · `@dataclass` writes `__init__`, `__repr__`, `__eq__`.

## Pandas essentials

| Task | Code |
|---|---|
| Load | `pd.read_csv("sample_data/sales.csv")` |
| First look | `shape`, `dtypes`, `head()`, `info()`, `describe()` |
| Filter | `df[(df["amount"] >= 500) & (df["store_id"].isin([101, 102]))]` |
| Select | `df.loc[mask, ["sale_id", "amount"]]` |
| Missing values | `isna().sum()`, `dropna(subset=[...])`, `fillna(0)` |
| Duplicates | `duplicated()`, `drop_duplicates(subset=[...], keep="last")` |
| Types | `astype("int64")`, `pd.to_datetime(...)` |
| Group | `df.groupby("store_id").agg(total=("amount", "sum"))` |
| Join | `df.merge(stores_df, on="store_id", how="left", indicator=True)` |
| Sort | `sort_values("total", ascending=False)` |
| Write | `to_csv(path, index=False)`, `to_parquet(path)` |

One missing value makes an integer column `float64`, because NaN is a float.

## BigQuery and GCS from Python

```python
client = bigquery.Client(project="retail-project")
job_config = bigquery.QueryJobConfig(
    query_parameters=[bigquery.ScalarQueryParameter("run_date", "DATE", "2025-03-01")])
df = client.query(sql, job_config=job_config).to_dataframe()
bigquery.QueryJobConfig(dry_run=True, use_query_cache=False)   # estimate bytes, free

storage.Client().list_blobs("retail-raw-data", prefix="sales/dt=2025-03-01/")
bucket.blob(name).upload_from_filename(local_path)     # upload
bucket.blob(name).download_to_filename(local_path)     # download
```

Auth: Application Default Credentials → env variable, your gcloud login, or the attached service account. Never commit key files.

## Must remember

- Clean data with three rules: drop exact duplicates, quarantine missing qty or amount, quarantine unknown stores: 12 raw rows → 9 clean rows → 4,490.00.
- Use `Decimal` (or `DECIMAL`) for exact business values; floats are binary approximations.
- Sets and dicts for lookups; lists for ordered rows.
- Generators save memory and can be used only once.
- Retry only temporary errors, with backoff; let data errors fail fast.
- Pandas for data that fits on one machine; PySpark for big data on a cluster.

---
⬅️ Previous: [Python coding practice](07_Coding_Practice.md) · 🏠 [Group home](README.md) · ➡️ Next: [Python interview questions and answers](09_Interview_QA.md)
