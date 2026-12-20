# Mock Interview 1: Python, SQL and DBMS

> **Group:** 14 · Final Revision and Mock Interviews · **Mock interview 1 of 3** · **Study time:** about 35 minutes
>
> **You will practice:**
> - answering Python, SQL, MySQL, DBMS and operating system questions out loud, the way a first technical round asks them
> - solving two live SQL tasks and one live Python task on the practice dataset
> - handling scenario questions about slow queries, re-runs and deadlocks

## How to run this mock interview

- Set a timer for 35 minutes. Ask a friend to read the questions to you, or read them yourself and answer out loud while recording on your phone.
- Answer each question **before** you open the model answer. Then compare, and mark the question "Good" or "Repeat" in your notes.
- For live tasks, write the code or SQL on paper or in your editor first, then check.

The live tasks use the practice tables `sales`, `stores` and `products` from [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md). Remember the reference numbers: 12 raw rows, 9 clean rows, clean total 4,490.00.

## Round 1: Warm-up

### Q1. Let's start with your Python. What do you use it for in your work?

**What the interviewer is checking:** whether you can connect a language to real work, not just list it.

<details>
<summary>Model answer</summary>

Python is my main language. At Intelligic, my Fairway Stores pipeline is written in PySpark, which is Python on Spark, and it processes the daily store sales and inventory files on Dataproc. I also built the ActiveMQ message bridge as a small Python service using the STOMP protocol. In my internship at Juvennilia, I built ai-analytics-agent in Python with Hugging Face, the BigQuery client library, Pandas and Matplotlib, and I wrote Python scripts and BigQuery SQL to extract, clean and prepare the data the agent used.

**Likely follow-up:** "Pandas or PySpark: how do you choose?" By data size. If the data fits comfortably in one machine's memory, Pandas is simpler. If it does not, or the job must scale, PySpark. Our daily sales, about 4 million rows a day, run in PySpark on Dataproc.

</details>

### Q2. What is the difference between a list, a tuple, a set and a dict? When would you pick a set?

**What the interviewer is checking:** core data structures and whether you think about lookup speed.

<details>
<summary>Model answer</summary>

A list is ordered and changeable and allows duplicates, so it suits rows in order. A tuple is ordered but cannot change, so it can be a dict key, for example `(store_id, sku_id)` as a composite key. A set holds unique values with no order, and a dict maps unique keys to values. I pick a set when I need unique values or fast "is this known?" checks. A set lookup uses a hash, so it stays fast at any size, while a list checks items one by one. For example, I load the known store IDs into a set and check every sales row against it.

**Likely follow-up:** "How do you create an empty set?" With `set()`. Writing `{}` creates an empty dict.

</details>

### Q3. What is the difference between WHERE and HAVING? And in what order does a SQL query run?

**What the interviewer is checking:** the logical order of execution, which explains many SQL errors.

<details>
<summary>Model answer</summary>

WHERE filters rows before grouping, so it cannot use aggregates. HAVING filters groups after GROUP BY, so it can, for example `HAVING SUM(amount) > 1500`. Logically, a query runs FROM, JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY and then LIMIT. That is why I cannot use a SELECT alias in WHERE, but I can use it in ORDER BY. I also filter as much as possible in WHERE, because fewer rows make the grouping faster.

**Likely follow-up:** "What is wrong with `WHERE SUM(amount) > 1000`?" WHERE runs before the groups exist, so the aggregate is not allowed there. The condition belongs in HAVING.

</details>

### Q4. What are a primary key, a foreign key and a candidate key?

**What the interviewer is checking:** DBMS basics with crisp definitions.

<details>
<summary>Model answer</summary>

A super key is any set of columns that uniquely identifies a row, and a candidate key is a minimal super key. The primary key is the candidate key we choose; it must be unique and can never be NULL. The other candidate keys are alternate keys. A foreign key is a column whose value must exist in another table's key. In our practice data, `products.sku_id` is the primary key, `product_name` is an alternate key, and `inventory.store_id` is a foreign key to `stores.store_id`.

**Likely follow-up:** "Natural or surrogate key?" A natural key has business meaning, like a SKU code. A surrogate key is a system ID, like an AUTO_INCREMENT number. It never changes and joins fast, so warehouses often use one and keep the natural key for lookups.

</details>

## Round 2: Core questions

### Q5. Why is `0.1 + 0.2` not equal to `0.3` in Python? Did this ever matter in your work?

**What the interviewer is checking:** whether you understand floating-point numbers and can link them to a real problem.

<details>
<summary>Model answer</summary>

Floats are stored in binary, and 0.1 has no exact binary form, so `0.1 + 0.2` gives `0.30000000000000004`. For money and business values I use `Decimal` built from strings in Python, or `DECIMAL` in SQL. It mattered in my Precision Truncate work in the Safety Stock merger. We had to keep 2 decimals by truncating, never rounding up. The obvious formula, floor of value times 100 divided by 100, turns 1.13 into 1.12, because 1.13 times 100 is 112.99999999999999 in binary. So in PySpark we cast to a decimal type first, then truncated, and stored the result as DECIMAL(18,2).

**Likely follow-up:** "How do you truncate in plain Python?" `Decimal("1.13").quantize(Decimal("0.01"), rounding=ROUND_DOWN)` gives 1.13. Build the Decimal from a string, because `Decimal(1.13)` copies the float's error.

</details>

### Q6. What are generators and decorators? Where would you use them in a pipeline?

**What the interviewer is checking:** Python beyond the basics, and practical judgment.

<details>
<summary>Model answer</summary>

A generator is a function that uses `yield` to hand out one value at a time. It keeps only the current value in memory, so it can read a file much bigger than RAM row by row; it can be used only once. A decorator is a function that wraps another function to add behavior without changing its code, like timing, logging or retries. In a pipeline, I would use a generator to stream a large file, and a retry decorator for flaky network calls. My message bridge, for example, retries failed calls with backoff, waiting a little longer each time.

**Likely follow-up:** "Would you retry a ValueError from bad data?" No. Bad data fails the same way every time, so retrying only delays the alert. I retry only temporary errors, like a connection failure.

</details>

### Q7. Explain the join types. How would you find sales from stores that do not exist in the store table?

**What the interviewer is checking:** joins, and the very common "records in A that are not in B" question.

<details>
<summary>Model answer</summary>

An INNER JOIN keeps only rows that match in both tables. A LEFT JOIN keeps every row of the left table, with NULLs where there is no match; a RIGHT JOIN is the mirror. A FULL OUTER JOIN keeps all rows from both sides, and MySQL does not have it, so I build it from a LEFT JOIN plus the unmatched rows of a RIGHT JOIN with UNION ALL. A CROSS JOIN gives every combination, and a self join joins a table to itself. To find orphan sales, I use an anti join: a LEFT JOIN to `stores` keeping rows where the store side IS NULL, or `NOT EXISTS`. On the practice data, both return sale 11 from store 999.

**Likely follow-up:** "Why not `NOT IN`?" If the subquery returns even one NULL, `NOT IN` returns no rows at all, with no error. `NOT EXISTS` is safe with NULLs.

</details>

### Q8. What is the difference between ROW_NUMBER, RANK and DENSE_RANK?

**What the interviewer is checking:** window functions, especially ties.

<details>
<summary>Model answer</summary>

They differ only on ties. For values 100, 100 and 90 in descending order, ROW_NUMBER gives 1, 2, 3; RANK gives 1, 1, 3, with a gap; DENSE_RANK gives 1, 1, 2, with no gap. I use ROW_NUMBER when I need exactly one row per group, for example to keep the latest record per sale_id, and I add a tie-breaker to its ORDER BY so the result is the same on every run. I use DENSE_RANK for "Nth highest value" questions, and RANK when tied rows should all be kept.

**Likely follow-up:** "Can you filter on ROW_NUMBER in WHERE?" No, window functions are computed in the SELECT step, after WHERE. I compute it in a CTE and filter outside, or use QUALIFY in BigQuery.

</details>

### Q9. What is normalization? Explain 1NF, 2NF and 3NF.

**What the interviewer is checking:** database design fundamentals from your MCA.

<details>
<summary>Model answer</summary>

Normalization organizes tables so each fact is stored only once, which removes insert, update and delete anomalies. 1NF means every cell holds one atomic value, with no lists. 2NF means no column depends on only part of a composite key; for example, `product_name` in an order-lines table depends only on `sku_id`, so it moves to a products table. 3NF means no non-key column depends on another non-key column; for example, store ID gives city and city gives region, so region moves to a cities table. In short: every column depends on the key, the whole key, and nothing but the key.

**Likely follow-up:** "When would you denormalize?" In reporting tables and warehouses, which a pipeline writes once and many people read. Copying region into a daily sales summary avoids a join. Transaction systems stay normalized.

</details>

### Q10. What does ACID mean? What isolation level does MySQL use by default?

**What the interviewer is checking:** transactions and concurrency.

<details>
<summary>Model answer</summary>

ACID is atomicity, consistency, isolation and durability. Moving 5 litres of milk from store 101 to store 102 is two updates. Atomicity means both happen or neither. Consistency means the rules still hold, so total stock stays the same. Isolation means no one sees the milk half moved. Durability means that after COMMIT the change survives a crash. MySQL InnoDB defaults to REPEATABLE READ. It prevents dirty reads and non-repeatable reads, and with MVCC snapshots and gap locks it also prevents most phantom reads.

**Likely follow-up:** "What is a lost update, and how do you avoid it?" Two transactions read the same value and both write, so one change is overwritten. I use an atomic update like `SET on_hand_qty = on_hand_qty - 2`, or lock the row with `SELECT ... FOR UPDATE`.

</details>

## Round 3: Deep dive and live tasks

### Q11. Live SQL task: the raw `sales` table has a duplicate row, a row with missing qty and amount, and a sale from an unknown store. Write one query that returns the clean number of rows and the clean total per store.

**What the interviewer is checking:** whether you can turn cleaning rules into a clear, readable query.

<details>
<summary>Model answer</summary>

I will write it as steps with CTEs: first remove exact duplicates, then keep rows with values and a known store, then total per store.

```sql
WITH dedup AS (
    SELECT DISTINCT sale_id, sale_date, store_id, sku_id, qty, amount
    FROM sales
),
clean AS (
    SELECT d.*
    FROM dedup AS d
    JOIN stores AS st
        ON st.store_id = d.store_id
    WHERE d.qty IS NOT NULL
      AND d.amount IS NOT NULL
)
SELECT store_id, COUNT(*) AS clean_rows, SUM(amount) AS total_amount
FROM clean
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | clean_rows | total_amount |
|---|---|---|
| 101 | 3 | 1520.00 |
| 102 | 3 | 1380.00 |
| 103 | 3 | 1590.00 |

`DISTINCT` removes the second copy of sale 7, the inner join to `stores` drops store 999, and the `WHERE` drops sale 8. The totals add up to 4,490.00, and 9 clean rows remain. In a real pipeline I would not just drop the bad rows; I would send them to a quarantine table with a reason.

**Likely follow-up:** "What if the two copies of a sale were not identical?" Then DISTINCT is not enough. I would keep the latest version per sale_id with `ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY loaded_at DESC)` and keep row 1.

</details>

### Q12. Live SQL task: using the same clean rows, return the best-selling SKU in each store by amount.

**What the interviewer is checking:** the classic "top N per group" pattern with window functions.

<details>
<summary>Model answer</summary>

I total per store and SKU first, then rank the SKUs inside each store, then keep rank 1.

```sql
WITH clean AS (
    SELECT DISTINCT s.sale_id, s.sale_date, s.store_id, s.sku_id, s.qty, s.amount
    FROM sales AS s
    JOIN stores AS st
        ON st.store_id = s.store_id
    WHERE s.qty IS NOT NULL
      AND s.amount IS NOT NULL
),
sku_totals AS (
    SELECT store_id, sku_id, SUM(amount) AS sku_amount
    FROM clean
    GROUP BY store_id, sku_id
),
ranked AS (
    SELECT
        store_id,
        sku_id,
        sku_amount,
        RANK() OVER (PARTITION BY store_id ORDER BY sku_amount DESC) AS rnk
    FROM sku_totals
)
SELECT store_id, sku_id, sku_amount
FROM ranked
WHERE rnk = 1
ORDER BY store_id;
```

**Output:**

| store_id | sku_id | sku_amount |
|---|---|---|
| 101 | SKU001 | 1320.00 |
| 102 | SKU001 | 1020.00 |
| 103 | SKU004 | 1050.00 |

I used RANK so that if two SKUs tie in a store, both are returned. If the business wants exactly one, I switch to ROW_NUMBER with a tie-breaker, like `sku_id`. The ranking runs in its own CTE because a window function cannot be filtered in WHERE. In BigQuery, I could write the last step with QUALIFY instead.

**Likely follow-up:** "How would you get the top 3?" Change the filter to `rnk <= 3`.

</details>

### Q13. Live Python task: without Pandas, write a function that reads `sales.csv` and returns the clean total per store, plus the rejected rows with a reason.

**What the interviewer is checking:** clean Python with files, sets and dicts, and whether you handle bad data honestly.

<details>
<summary>Model answer</summary>

I read the known store IDs into a set for fast lookups, skip exact duplicates with a `seen` set, keep the rejected rows with a reason, and total the rest in a `defaultdict`.

```python
import csv
from collections import defaultdict


def clean_totals_by_store(sales_path, stores_path):
    with open(stores_path, newline="", encoding="utf-8") as f:
        known_stores = {row["store_id"] for row in csv.DictReader(f)}

    totals = defaultdict(float)
    seen, rejected = set(), []
    with open(sales_path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            key = tuple(row.values())
            if key in seen:                              # rule 1: exact duplicate
                continue
            seen.add(key)
            if row["qty"] == "" or row["amount"] == "":  # rule 2: missing values
                rejected.append((row["sale_id"], "missing qty or amount"))
            elif row["store_id"] not in known_stores:    # rule 3: unknown store
                rejected.append((row["sale_id"], "unknown store"))
            else:
                totals[int(row["store_id"])] += float(row["amount"])
    return dict(totals), rejected


totals, rejected = clean_totals_by_store("sample_data/sales.csv", "sample_data/stores.csv")
print(totals)
print(rejected)
print(f"clean total: {sum(totals.values()):,.2f}")
```

**Output:**

```text
{101: 1520.0, 102: 1380.0, 103: 1590.0}
[('8', 'missing qty or amount'), ('11', 'unknown store')]
clean total: 4,490.00
```

`csv.DictReader` gives every value as a string, and an empty field is `''`, not `None`, so I check for `''` before converting. The rejected rows are returned with a reason instead of being silently skipped, so someone can fix the source.

**Likely follow-up:** "Would you sum money as floats in production?" No. For exact money values I would sum `Decimal` values built from the strings. Floats are fine for a quick check like this one.

</details>

### Q14. How does a database index work, and why might a query not use one?

**What the interviewer is checking:** indexes in theory and in practice.

<details>
<summary>Model answer</summary>

An index is a separate, sorted structure, usually a B-tree, that lets the database find rows without reading the whole table, like the index at the back of a book. Even millions of rows need only 3 or 4 page reads. A query may not use an index for three common reasons. First, the filter is not sargable: a function on the column, like `YEAR(sale_date) = 2025`, hides it from the index, so I write a date range instead. Second, a composite index on `(store_id, sale_date)` follows the leftmost-prefix rule, so a filter on `sale_date` alone usually cannot use it. Third, on a tiny table a full scan is simply cheaper. I check with EXPLAIN: `type = ALL` with `key = NULL` means a full table scan.

**Likely follow-up:** "Clustered vs non-clustered?" A clustered index stores the table rows themselves in index order, so there is one per table; in InnoDB it is the primary key. A secondary index is separate and stores the primary key to find the row.

</details>

### Q15. What is the difference between a process and a thread? What is Python's GIL, and when would you use multiprocessing?

**What the interviewer is checking:** operating system basics and how they apply to Python.

<details>
<summary>Model answer</summary>

A process is a running program with its own memory space. A thread is a path of execution inside a process, and threads share that process's memory, so they are lighter but need locks to protect shared data. Standard Python has the GIL, the Global Interpreter Lock: only one thread can run Python code at a time in a process. So threads help with waiting work, like network or disk calls, but not with heavy calculation. For CPU-heavy work I use the `multiprocessing` module, or Spark when the data is large. In Spark itself, the driver and the executors are separate JVM processes, and each core runs one task at a time.

**Likely follow-up:** "What is a race condition?" Two threads update shared data at the same time and the result depends on timing. `stock += 1` is really read, add and write, so an update can be lost. A lock around the critical section fixes it.

</details>

## Round 4: Scenario questions

### Q16. A report query that used to run in 2 seconds now takes 2 minutes. Walk me through how you would investigate.

**What the interviewer is checking:** a calm, step-by-step method instead of guessing.

<details>
<summary>Model answer</summary>

First I find out what changed: the data volume, the query text, or the indexes. Then I run EXPLAIN and look at `type`, `key` and `rows`. A full table scan with no index used points to a missing index or a non-sargable filter, like a function on a date column. I also check whether a join started multiplying rows because of duplicate keys. Outdated table statistics can lead the optimizer to a bad plan, and `ANALYZE TABLE` refreshes them. After the fix, I compare EXPLAIN and the timing before and after, because an optimization I cannot measure is only a guess. In BigQuery, the same idea means checking bytes processed, filtering on the partition column, and never using SELECT *.

**Likely follow-up:** "How do you page through a large result quickly?" Keyset pagination, `WHERE sale_id > last_id ORDER BY sale_id LIMIT 100`, instead of a large OFFSET that reads and throws away rows.

</details>

### Q17. Yesterday's daily load ran twice and some totals doubled. What happened, and how do you make re-runs safe?

**What the interviewer is checking:** idempotency and data-quality thinking.

<details>
<summary>Model answer</summary>

First I find the cause. Either the job appended the day again instead of replacing it, or the source sent the same data twice. Then I make the load idempotent, which means running it twice gives the same result as running it once. In a database, I delete that day's rows and insert the new ones inside one transaction. In a data lake, I overwrite only that date's partition. My Fairway Stores pipeline writes with dynamic partition overwrite, so a re-run replaces only that business date. The second cause really happened in my project. Our BigQuery validation showed one store's sales doubled for a day because the store system had resent its file. The data was not used downstream until we checked it, and it led to the rule "keep the latest record per sale_id".

**Likely follow-up:** "How would you detect it automatically?" A duplicate-key check, `GROUP BY sale_id HAVING COUNT(*) > 1`, and a row-count reconciliation: raw rows must equal duplicates removed plus rejected plus clean rows.

</details>

### Q18. Two jobs that update stock tables keep failing with "Deadlock found when trying to get lock". What do you do?

**What the interviewer is checking:** locks and deadlocks in a real setting.

<details>
<summary>Model answer</summary>

It is a database deadlock: each job holds a row lock the other needs, usually because they lock the same rows in opposite order. A deadlock needs four conditions at once: mutual exclusion, hold and wait, no preemption and circular wait. InnoDB detects it and rolls one transaction back with error 1213. To fix it, I make both jobs lock rows in the same order, for example sorted by store_id and sku_id, which breaks the circular wait. I also keep each transaction short and add a retry for the deadlock error. If possible, I schedule the two jobs so they do not overlap.

**Likely follow-up:** "What is the difference between deadlock and starvation?" In a deadlock, processes wait for each other forever. In starvation, the system keeps working but one process never gets its turn; aging, which slowly raises its priority, fixes that.

</details>

## Score yourself

| Area | Questions | Score (0, 1 or 2 per question) |
|---|---|---|
| Python | Q1, Q2, Q5, Q6, Q13 | ___ / 10 |
| SQL and MySQL | Q3, Q7, Q8, Q11, Q12, Q14, Q16 | ___ / 14 |
| DBMS and operating systems | Q4, Q9, Q10, Q15, Q17, Q18 | ___ / 12 |
| **Total** | Q1–Q18 | ___ / 36 |

0 = could not answer · 1 = partly right or unclear · 2 = clear, correct and with an example.
A total of 28 or more means you are ready for this round. Revise every "Repeat" question from the files below, then answer it out loud again.

## Quick recap

- Python weak? Revise [Python basics refresher](../02_Python_for_Data_Engineering/01_Python_Basics_Refresher.md), [Functions, OOP, generators and decorators](../02_Python_for_Data_Engineering/04_Functions_OOP_Generators_And_Decorators.md) and [Python coding practice](../02_Python_for_Data_Engineering/07_Coding_Practice.md).
- Joins and NOT IN weak? Revise [Joins](../03_SQL_and_MySQL/03_Joins.md) and [Subqueries, CTEs and set operations](../03_SQL_and_MySQL/04_Subqueries_CTEs_And_Set_Operations.md).
- Live SQL slow? Repeat problems 7 to 12 in [SQL practice problems](../03_SQL_and_MySQL/09_SQL_Practice_Problems.md) and revise [Window functions](../03_SQL_and_MySQL/05_Window_Functions.md).
- Indexes or slow-query scenarios weak? Revise [Query performance and optimization](../03_SQL_and_MySQL/07_Query_Performance_And_Optimization.md).
- DBMS or OS weak? Revise [Normalization, transactions and indexing](../04_DBMS_and_Operating_Systems/02_Normalization_Transactions_And_Indexing.md), [Operating system essentials](../04_DBMS_and_Operating_Systems/03_Operating_System_Essentials.md) and [OS and DBMS in data engineering](../04_DBMS_and_Operating_Systems/04_OS_And_DBMS_In_Data_Engineering.md).

---
⬅️ Previous: [Rapid-fire questions](01_Rapid_Fire_Questions.md) · 🏠 [Group home](README.md) · ➡️ Next: [Mock interview 2: Spark, Google Cloud and your projects](03_Mock_Interview_2_Spark_GCP_Projects.md)
