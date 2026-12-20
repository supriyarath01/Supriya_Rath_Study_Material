# Files, Errors, Logging and Modules

> **Group:** 02 · Python for Data Engineering · **Lesson 3 of 6** · **Study time:** about 25 minutes
>
> **You will learn:**
> - how to read and write text, CSV and JSON files safely, and how to work with paths
> - how to handle errors with `try`/`except`, and how to raise your own `DataValidationError`
> - why pipelines use `logging` instead of `print`
> - how modules, packages, virtual environments and `requirements.txt` organize a project
> - how a job reads its settings from environment variables and arguments like `--run-date`

## 1. The big picture, in plain words

A real pipeline script does more than calculate. It reads files, survives bad data, writes a clear record of what it did, and takes settings from outside, such as the business date to process. This lesson covers that "plumbing". Every Python job you write needs it.

> 💡 **Analogy:** Think of a delivery van. The calculation is the driving. The plumbing is everything else that makes the trip reliable: the address on the parcel (arguments), the logbook (logging), the spare tire (error handling), and a checklist before leaving (validation).

## 2. Reading and writing text files

`open()` opens a file. The **mode** says what you want to do: `"r"` read (the default), `"w"` write (replaces the whole file), `"a"` append (adds to the end).

```python
with open("sample_data/stores.csv", encoding="utf-8") as f:
    header = f.readline().strip()
    first_store = f.readline().strip()
print(header)
print(first_store)

with open("run_note.txt", "w", encoding="utf-8") as f:   # "w" replaces the file
    f.write("daily run started\n")
with open("run_note.txt", "a", encoding="utf-8") as f:   # "a" adds to the end
    f.write("daily run finished\n")
with open("run_note.txt", encoding="utf-8") as f:
    print(f.read(), end="")
```

**Output:**

```text
store_id,store_name,city,region
101,Downtown,Pune,West
daily run started
daily run finished
```

The **`with` statement** closes the file automatically when the block ends, even if an error happens inside it. Always open files this way. Always pass `encoding="utf-8"` too, so your script behaves the same on Windows and Linux.

## 3. CSV and JSON files

### CSV with `csv.DictReader` and `csv.DictWriter`

**`csv.DictReader`** reads each line of a CSV file as a dict, using the header row as keys.

```python
import csv

with open("sample_data/sales.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

print(len(rows))
print(rows[0])
print(repr(rows[8]["qty"]))      # sale_id 8 has an empty qty

store_totals = [
    {"store_id": 101, "total_amount": "1520.00"},
    {"store_id": 102, "total_amount": "1380.00"},
]
with open("store_totals.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["store_id", "total_amount"])
    writer.writeheader()
    writer.writerows(store_totals)

with open("store_totals.csv", encoding="utf-8") as f:
    print(f.read(), end="")
```

**Output:**

```text
12
{'sale_id': '1', 'sale_date': '2025-03-01', 'store_id': '101', 'sku_id': 'SKU001', 'qty': '10', 'amount': '600.00'}
''
store_id,total_amount
101,1520.00
102,1380.00
```

Notice two things. Every value is a string, even `'10'`. And the missing qty of sale_id 8 is an empty string `''`, not `None`. Your cleaning code must handle both. `newline=""` lets the `csv` module manage line endings itself, which avoids blank lines on Windows.

### JSON with the `json` module

**JSON** is a text format for structured data: `{"key": "value"}`. APIs, config files and messages use it. `json.dumps` turns a dict into JSON text, and `json.loads` does the reverse. `json.dump` and `json.load` do the same with files.

```python
import json

status = {
    "job_name": "daily-sales-job",
    "business_date": "2025-03-01",
    "status": "SUCCESS",
    "row_count": 9,
}
text = json.dumps(status)              # dict -> JSON text
print(text)
message = json.loads(text)             # JSON text -> dict
print(message["status"], type(message["row_count"]).__name__)

with open("status.json", "w", encoding="utf-8") as f:
    json.dump(status, f, indent=2)     # write JSON to a file
with open("status.json", encoding="utf-8") as f:
    print(json.load(f)["job_name"])    # read it back
```

**Output:**

```text
{"job_name": "daily-sales-job", "business_date": "2025-03-01", "status": "SUCCESS", "row_count": 9}
SUCCESS int
daily-sales-job
```

This is the shape of the job status message your ActiveMQ message bridge sends when a pipeline run ends. The real message also carries the output path and a run id. You will see the full design in [ActiveMQ and the message bridge pattern](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/04_ActiveMQ_And_The_Message_Bridge_Pattern.md).

### Paths with `pathlib`

**`pathlib`** treats file paths as objects instead of plain strings. The `/` operator joins parts correctly on every operating system.

```python
from pathlib import Path

data_dir = Path("sample_data")
sales_file = data_dir / "sales.csv"          # "/" joins path parts
print(sales_file.as_posix(), sales_file.exists())
print(sales_file.name, sales_file.stem, sales_file.suffix)
print(sorted(p.name for p in data_dir.glob("*.csv")))
```

**Output:**

```text
sample_data/sales.csv True
sales.csv sales .csv
['forecast.csv', 'inventory.csv', 'products.csv', 'sales.csv', 'stores.csv']
```

`glob("*.csv")` finds every file that matches a pattern. This is how a script finds all of the day's files in a folder.

## 4. Handling errors with exceptions

An **exception** is an error that stops the program unless you handle it. A pipeline that crashes on one bad row is fragile. A pipeline that hides every error is dangerous. You want the middle path: handle the errors you expect, and let the unexpected ones fail loudly.

```python
class DataValidationError(Exception):
    """Raised when a value breaks a business rule."""

def parse_qty(value):
    if value == "":
        raise DataValidationError("qty is missing")
    qty = int(value)                      # raises ValueError for "abc"
    if qty <= 0:
        raise DataValidationError(f"qty must be positive, got {qty}")
    return qty

checked = 0
for raw in ["10", "", "abc", "-2"]:
    try:
        qty = parse_qty(raw)
    except DataValidationError as err:
        print(f"{raw!r}: rejected ({err})")
    except ValueError:
        print(f"{raw!r}: rejected (not a number)")
    else:
        print(f"{raw!r}: ok, qty = {qty}")
    finally:
        checked += 1                      # runs every time, error or not
print("values checked:", checked)
```

**Output:**

```text
'10': ok, qty = 10
'': rejected (qty is missing)
'abc': rejected (not a number)
'-2': rejected (qty must be positive, got -2)
values checked: 4
```

| Part | When it runs |
|---|---|
| `try` | Always: the code that might fail |
| `except SomeError` | Only if that kind of error happened |
| `else` | Only if no error happened |
| `finally` | Always, at the end; use it for cleanup like closing a connection |

`raise` creates an error on purpose. A **custom exception** like `DataValidationError` is a class that inherits from `Exception`. It makes the reason clear and lets the caller catch only that kind of problem.

> ⚠️ **Common mistake:** Writing `except Exception: pass`. It swallows every error, including real bugs, and the job "succeeds" with wrong data. Catch specific errors, and log or re-raise what you cannot handle.

## 5. Logging instead of `print`

The **`logging`** module writes messages with a **level** that says how serious each message is.

| Level | Use it for |
|---|---|
| `DEBUG` | Fine detail while developing |
| `INFO` | Normal progress: "read 12 raw rows" |
| `WARNING` | Something odd, but the job continues: "2 rows quarantined" |
| `ERROR` | A step failed |
| `CRITICAL` | The whole job cannot continue |

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
logger = logging.getLogger("daily_sales_job")

logger.debug("row-level detail, hidden at INFO level")
logger.info("read 12 raw rows")
logger.warning("2 rows sent to quarantine")
logger.error("could not write the output file")
```

**Example output (yours may look slightly different):**

```text
2025-03-04 02:00:05,118 INFO daily_sales_job: read 12 raw rows
2025-03-04 02:00:05,118 WARNING daily_sales_job: 2 rows sent to quarantine
2025-03-04 02:00:05,118 ERROR daily_sales_job: could not write the output file
```

Why not `print`? Log lines carry a time, a level and the job name. You can hide DEBUG lines in production without touching the code. Logs can go to a file or to a central tool, such as Cloud Logging on Google Cloud, where you can search and alert on them. A `print` line has none of this.

> 📌 **Remember:** `level=logging.INFO` shows INFO and everything more serious. That is why the DEBUG line did not appear.

## 6. Modules, packages and imports

A **module** is one `.py` file. A **package** is a folder of modules with an `__init__.py` file inside. `import` loads code from a module so you can reuse it. A small pipeline project often looks like this:

```text
daily_sales/
├── daily_sales_job.py      # entry point: reads arguments, runs the steps
├── cleaning.py             # functions that clean rows
├── validation.py           # functions that check rows
├── requirements.txt        # the libraries this project needs
└── tests/
    └── test_cleaning.py    # tests for cleaning.py
```

Three common ways to import:

```python
import csv                                # use as csv.DictReader
from collections import Counter          # use as Counter
import pandas as pd                       # a short alias
```

### `if __name__ == "__main__":`

Python sets the variable `__name__` to `"__main__"` when you run a file directly. When another file imports it, `__name__` is the module's name instead. So code under this `if` runs only when the file is run as a script, not when it is imported:

```python
def main():
    print("running the daily sales job")

if __name__ == "__main__":
    main()
```

This lets tests import `cleaning.py` without starting the whole job.

## 7. Virtual environments and `requirements.txt`

**pip** is Python's package installer. A **virtual environment** is a private folder of packages for one project, so two projects can use different versions of the same library without fighting.

```bash
python -m venv .venv                 # create the environment once
source .venv/bin/activate            # Linux/Mac; on Windows: .venv\Scripts\activate
pip install -r requirements.txt      # install the project's libraries
pip freeze > requirements.txt        # save the exact versions you use
```

A **`requirements.txt`** file lists the libraries and versions, one per line:

```text
pandas==2.2.3
google-cloud-bigquery==3.25.0
google-cloud-storage==2.18.0
```

Pinning exact versions means your laptop, the test server and production all run the same code.

## 8. Settings from environment variables and arguments

### Environment variables

An **environment variable** is a named setting that lives outside the code, in the shell or the job's configuration. The same code can then run in dev and prod with different settings, and secrets never sit in the code.

```python
import os

env = os.environ.get("PIPELINE_ENV", "dev")              # default if not set
raw_bucket = os.environ.get("RAW_BUCKET", "gs://retail-raw-data")
print(env, raw_bucket)
```

**Output:**

```text
dev gs://retail-raw-data
```

### Job arguments with `argparse`

A daily job must know which business date to process. **`argparse`** reads arguments from the command line, checks them, and prints help.

```python
import argparse

def parse_args(argv=None):
    parser = argparse.ArgumentParser(description="Daily sales job")
    parser.add_argument("--run-date", required=True, help="business date, YYYY-MM-DD")
    parser.add_argument("--input-path", default="gs://retail-raw-data/sales")
    return parser.parse_args(argv)

args = parse_args(["--run-date", "2025-03-01"])   # a real job calls parse_args()
print(args.run_date, args.input_path)
```

**Output:**

```text
2025-03-01 gs://retail-raw-data/sales
```

`--run-date` becomes `args.run_date`: the dash turns into an underscore. You run the job like this: `python daily_sales_job.py --run-date 2025-03-01`. With Spark it is `spark-submit daily_sales_job.py --run-date 2025-03-01`. On Dataproc, job arguments go after `--` in the submit command, as shown in [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md).

> 🎯 **Interview tip:** If asked "How do you re-run yesterday's load?", say: "The job takes the business date as an argument, like `--run-date 2025-03-01`, so I can re-run any day without changing code."

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

Your message bridge is a small Python service. It builds JSON status messages, reads JSON trigger messages, handles errors with retries, and writes structured logs, all with the tools from this lesson. Your Fairway Stores job takes the business date as an argument, which makes re-runs easy. The full project story is in [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md).

## Quick recap

- Open files with `with open(...)` so they always close; pass `encoding="utf-8"`.
- `csv.DictReader` gives each row as a dict of strings; empty fields are `''`.
- `json.dumps`/`json.loads` convert between dicts and JSON text; `dump`/`load` work with files.
- `pathlib.Path` joins paths with `/` and finds files with `glob`.
- `try/except/else/finally` handles expected errors; `raise` a custom `DataValidationError` for rule breaks.
- Use `logging` with levels instead of `print` in pipelines.
- Virtual environments and a pinned `requirements.txt` make runs repeatable.
- Read settings from environment variables and the business date from `--run-date`.

## Check yourself

**1. What is the difference between file modes `"w"` and `"a"`?**

<details>
<summary>Show answer</summary>

`"w"` creates the file or replaces everything in it. `"a"` keeps the existing content and adds new text at the end.

</details>

**2. `csv.DictReader` gives you `row["qty"]`. What type is it, and what is it for sale_id 8?**

<details>
<summary>Show answer</summary>

It is always a string. For sale_id 8 it is an empty string `''`, because the field is empty in the file. Convert with `int()` only after checking for `''`.

</details>

**3. When does the `else` block of a `try` statement run? When does `finally` run?**

<details>
<summary>Show answer</summary>

`else` runs only if the `try` block raised no error. `finally` always runs, error or not, so it is the place for cleanup.

</details>

**4. Give two reasons to use `logging` instead of `print` in a pipeline.**

<details>
<summary>Show answer</summary>

Log lines carry a timestamp, a level and a logger name. You can change how much detail appears (for example, hide DEBUG) and send logs to a file or a central tool like Cloud Logging without changing the code.

</details>

**5. Why does a daily job take `--run-date` as an argument instead of always using today's date?**

<details>
<summary>Show answer</summary>

So you can re-run or backfill any past day with the same code. If the job always used today's date, fixing a failed run from last week would need a code change.

</details>

---
⬅️ Previous: [Data structures and comprehensions](02_Data_Structures_And_Comprehensions.md) · 🏠 [Group home](README.md) · ➡️ Next: [Functions, OOP, generators and decorators](04_Functions_OOP_Generators_And_Decorators.md)
