# Project: BigQuery Validation Scripts

> **Group:** 13 · Your Projects Explained · **Lesson 3 of 8** · **Study time:** about 30 minutes
>
> **You will learn:**
> - how to explain your validation scripts in 30 seconds and in 2 minutes
> - every check in the daily sales validation script, and why each one exists
> - a complete BigQuery validation script with a results table and ASSERT
> - the story of the mismatch the validation caught, and 10 follow-up answers

## 1. The project in one line

A dedicated BigQuery SQL validation script for every PySpark ETL job, which checks each day's output against the business rules and stops bad data before anyone downstream uses it.

## 2. Your 30-second answer

> "For every PySpark ETL job, I wrote a dedicated SQL validation script that runs in BigQuery right after the job. It reads the job's output through external tables over the Parquet files in Cloud Storage and checks row counts against the raw input, duplicates, nulls in key columns, business rules like quantity greater than zero, total amounts, and whether every store has data for the day. If any check fails, the script stops with an error, and the data is not used downstream until we check it."

## 3. Your 2-minute answer

> "Our pipelines feed replenishment planning, so a wrong number can mean wrong stock orders. A job can finish without errors and still produce wrong data, so I created a dedicated validation script for every PySpark ETL job, such as `validate_daily_sales.sql` for the daily sales job.
>
> The script runs in BigQuery after the job. BigQuery reads the curated output as external tables over the Parquet files in Cloud Storage. The script compares the raw input, the quarantined rows and the curated output. Raw rows must equal the rows that reached the output, plus the quarantined rows, plus the duplicates removed. There must be no duplicate business keys and no nulls in key columns. The business rules must hold: quantity greater than zero, and amount equal to quantity times unit price within 0.01. The total amount must match between the valid raw data and the output, every expected store must have data, and the date partition must exist.
>
> Every result goes into a results table, and an ASSERT at the end fails the script if any check failed. A failed check stops the data from being used downstream until the team checks it. It once caught one store's sales doubled for a day, because the store system had resent its file. That led to our rule of keeping the latest record per sale_id."

## 4. Business context

Planners order stock for every store from this data every morning. If one store's sales are doubled, the system orders far too much for it; if a store is missing, it orders nothing. Most data problems do not crash a job; the job finishes "successfully" with wrong numbers. So the checks must look at the data itself. Keeping them in a separate SQL script makes them independent of the Spark code, runs them where the consumers read the data, and lets stakeholders read the rules.

General data quality ideas are in [Data validation and data quality](../05_Data_Engineering_Concepts/06_Data_Validation_And_Data_Quality.md); BigQuery scripting and ASSERT are in [BigQuery SQL, validation and connectors](../07_Google_Cloud_GCS_Dataproc_BigQuery/05_BigQuery_SQL_Validation_And_Connectors.md).

## 5. Architecture

The diagram below shows where the validation sits in the daily run.

```mermaid
flowchart LR
    J["daily-sales-job<br/>PySpark on Dataproc"] -->|"writes"| G[("GCS: curated Parquet<br/>and quarantine")]
    R[("GCS: raw CSV")] -->|"external table"| B["BigQuery"]
    G -->|"external tables"| B
    B --> V["validate_daily_sales.sql"]
    V -->|"every run"| T["validation.check_results"]
    V -->|"all checks pass"| P["Data released to<br/>planning and reports"]
    V -->|"a check fails"| X["ASSERT stops the run<br/>team investigates"]
```

An **external table** is a BigQuery table definition that reads files directly from Cloud Storage, without loading them. Three external tables point at the raw CSV, the quarantine files and the curated Parquet. All are partitioned by date, so a check on one day reads only that day's files.

## 6. What you built, step by step

1. **One script per job**, kept in Git next to the job, such as `validate_daily_sales.sql`.
2. **A run date** at the top of the script, so every check looks at one business date.
3. **Nine checks**, each with an expected value and an actual value:

| Check | Expected | Actual | Why it matters |
|---|---|---|---|
| `row_count_reconciliation` | raw rows | output lines + quarantined + duplicates removed | Every row is accounted for |
| `no_duplicate_sale_ids` | distinct valid sale IDs | sale lines behind the output (`line_count`) | Each sale counted once |
| `no_duplicate_business_keys` | 0 | store-SKU pairs with more than one row | One row per store, SKU and day |
| `no_null_keys` | 0 | rows with a null store, SKU or date | Keys must be complete |
| `qty_positive` | 0 | rows with quantity 0 or less | Business rule |
| `amount_matches_price` | 0 | rows where amount ≠ qty × unit price (beyond 0.01) | Business rule |
| `total_amount_reconciliation` | valid raw total, each sale once | curated total | Money adds up |
| `all_stores_present` | stores in the master | stores in the output | No store missing |
| `partition_exists` | 1 | 1 if the date has data | The output is really there |

4. **A results table**, `retail-project.validation.check_results` (partitioned by run date), which keeps every check of every run for audit.
5. **An ASSERT** at the end, which fails the script if any check failed.

## 7. Code walkthrough

Here is the complete script (BigQuery):

```sql
-- validate_daily_sales.sql: runs in BigQuery after daily-sales-job
DECLARE run_date DATE DEFAULT DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY);  -- the business date to check
DECLARE failed_checks INT64;

-- 1. Run every check for this business date
CREATE TEMP TABLE check_results AS
WITH
raw AS (
    SELECT * FROM `retail-project.raw.sales_external` WHERE dt = run_date
),
quarantine AS (
    SELECT * FROM `retail-project.curated.sales_quarantine_external` WHERE dt = run_date
),
curated AS (
    SELECT * FROM `retail-project.curated.daily_store_sku_sales` WHERE sale_date = run_date
),
valid_raw AS (     -- raw rows that passed the quality rules
    SELECT r.*
    FROM raw r
    WHERE NOT EXISTS (SELECT 1 FROM quarantine q WHERE q.sale_id = r.sale_id)
),
one_per_sale AS (  -- each sale counted once, even if a file was resent
    SELECT sale_id, ANY_VALUE(amount) AS amount
    FROM valid_raw
    GROUP BY sale_id
),
checks AS (
    SELECT 'row_count_reconciliation' AS check_name,
           (SELECT COUNT(*) FROM raw) AS expected_value,
           (SELECT IFNULL(SUM(line_count), 0) FROM curated)
             + (SELECT COUNT(*) FROM quarantine)
             + (SELECT COUNT(*) FROM valid_raw) - (SELECT COUNT(*) FROM one_per_sale) AS actual_value,
           0 AS tolerance
    UNION ALL
    SELECT 'no_duplicate_sale_ids', (SELECT COUNT(*) FROM one_per_sale),
           (SELECT IFNULL(SUM(line_count), 0) FROM curated), 0
    UNION ALL
    SELECT 'no_duplicate_business_keys', 0,
           (SELECT COUNT(*) FROM (SELECT store_id, sku_id FROM curated
                                  GROUP BY store_id, sku_id HAVING COUNT(*) > 1)), 0
    UNION ALL
    SELECT 'no_null_keys', 0,
           (SELECT COUNT(*) FROM curated
            WHERE store_id IS NULL OR sku_id IS NULL OR sale_date IS NULL), 0
    UNION ALL
    SELECT 'qty_positive', 0, (SELECT COUNT(*) FROM curated WHERE total_qty <= 0), 0
    UNION ALL
    SELECT 'amount_matches_price', 0,
           (SELECT COUNT(*) FROM curated c
            JOIN `retail-project.curated.products` p ON c.sku_id = p.sku_id
            WHERE ABS(c.total_amount - c.total_qty * p.unit_price) > 0.01), 0
    UNION ALL
    SELECT 'total_amount_reconciliation', (SELECT IFNULL(SUM(amount), 0) FROM one_per_sale),
           (SELECT IFNULL(SUM(total_amount), 0) FROM curated), NUMERIC '0.01'
    UNION ALL
    SELECT 'all_stores_present', (SELECT COUNT(*) FROM `retail-project.curated.stores`),
           (SELECT COUNT(DISTINCT store_id) FROM curated), 0
    UNION ALL
    SELECT 'partition_exists', 1, (SELECT IF(COUNT(*) > 0, 1, 0) FROM curated), 0
)
SELECT check_name, expected_value, actual_value,
       ABS(expected_value - actual_value) <= tolerance AS passed
FROM checks;

-- 2. Keep every run's results for audit
INSERT INTO `retail-project.validation.check_results`
    (run_date, job_name, check_name, expected_value, actual_value, passed, checked_at)
SELECT run_date, 'daily-sales-job', check_name, expected_value, actual_value, passed, CURRENT_TIMESTAMP()
FROM check_results;

-- 3. Stop with an error if anything failed, so nobody uses the data
SET failed_checks = (SELECT COUNTIF(NOT passed) FROM check_results);
ASSERT failed_checks = 0 AS 'daily-sales-job validation failed: see validation.check_results';
```

Three details worth explaining in an interview:

- **`NOT EXISTS`, not `NOT IN`.** If the quarantine held a NULL `sale_id`, `NOT IN` would return no rows at all ([the NOT IN trap](../03_SQL_and_MySQL/04_Subqueries_CTEs_And_Set_Operations.md)).
- **`one_per_sale`** counts each sale once. If a file is resent, raw data has two copies, but the expected values still count each sale once.
- **`line_count`**, written by the job, is the number of sale lines behind each output row. It lets SQL compare the aggregated output with raw sale IDs.

### Running the checks on the practice data

The same checks were run on the practice data, with small stand-in tables for raw, quarantine and curated. For 2025-03-02, every check passes: 4 raw rows (one is the duplicate of sale 7) = 3 output lines + 0 quarantined + 1 duplicate removed. For 2025-03-03, the result is more interesting:

**Example output (the same checks on the practice data for 2025-03-03; BigQuery may format the numbers slightly differently):**

| check_name | expected_value | actual_value | passed |
|---|---|---|---|
| row_count_reconciliation | 4.00 | 4.00 | True |
| no_duplicate_sale_ids | 2.00 | 2.00 | True |
| no_duplicate_business_keys | 0.00 | 0.00 | True |
| no_null_keys | 0.00 | 0.00 | True |
| qty_positive | 0.00 | 0.00 | True |
| amount_matches_price | 0.00 | 0.00 | True |
| total_amount_reconciliation | 890.00 | 890.00 | True |
| all_stores_present | 3.00 | 2.00 | False |
| partition_exists | 1.00 | 1.00 | True |

Store 101 has no output for 2025-03-03: its only sales line (sale 8) had a missing quantity and was quarantined. So the ASSERT stops the script:

**Example output (yours may look slightly different):**

```text
Error: daily-sales-job validation failed: see validation.check_results
```

The job "succeeded", but the data is incomplete, and nobody uses it until someone checks with the store. That is exactly the point.

## 8. Challenges and how you solved them

- **Aggregated output vs raw lines:** adding `line_count` to the output made row reconciliation possible.
- **Resent files:** comparing against each sale counted once turns a resent file into a failed check instead of hiding it in both totals.
- **Cost:** every check filters on the date partition, so BigQuery reads only one day's files.

### The story: one store's sales doubled for a day

> "One morning, the validation for the daily sales job failed: one store's sales for one day came out doubled, although the job itself had finished without errors. I compared the raw files with the curated output and found that the store's system had resent its file, so the same sales arrived twice. Our deduplication removed only exact duplicate rows, so the resent copies got through. Because the check failed, the data was not used downstream. I added the rule to keep the latest record per sale_id, re-ran that day, and the checks passed. Since then, a resent file cannot double a store's sales."

## 9. Impact

- Mismatches are caught before the data is used downstream, not after a planner notices strange orders.
- Every check of every run is stored, so the team can show exactly what was verified on any date.
- The business rules are written in SQL that stakeholders can read and agree on.

> 🧾 **On your CV:** "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery to verify that each pipeline's output was in line with business requirements, catching mismatches before the data was used downstream."

## 10. Follow-up questions and answers

### Q1. Why a separate validation script for every job?

Each job has its own output and business rules, so each needs its own checks. Keeping them outside the Spark code makes them independent: a bug in the job is not repeated in its check.

### Q2. Why run the validation in BigQuery and not inside the Spark job?

BigQuery is where the consumers read the data, so the checks test what they will actually see. SQL is also readable by analysts and stakeholders. Spark still logs its own counts, and BigQuery confirms them independently.

### Q3. What are external tables, and why use them here?

An external table lets BigQuery query files in Cloud Storage without loading them. The raw CSV, the quarantine files and the curated Parquet are all exposed this way, partitioned by date, so the checks read exactly the files the job wrote, for one date only.

### Q4. Walk me through the checks.

Row counts first: raw rows equal output lines plus quarantined plus duplicates removed. Then each sale counted once, no duplicate keys, no null keys, quantity above zero, and amount equal to quantity times unit price within 0.01. Finally, totals must match, every store must have data, and the partition must exist.

### Q5. What happens when a check fails?

The results are stored and the ASSERT fails the script, so the data is not used downstream until the team checks it. We compare raw, quarantine and curated data for that date, fix the cause, re-run the date, and the checks must pass again.

### Q6. Tell me about a mismatch your validation caught.

Validation showed one store's sales doubled for a day. The store system had resent its file, and our deduplication only removed exact duplicates. Because the check failed, nothing wrong reached the planners. I added "keep the latest record per sale_id", re-ran the day, and the checks passed.

### Q7. Why a tolerance of 0.01 for amounts?

Amounts are kept at 2 decimals, so a difference below one cent is calculation noise, not an error. Counts use a tolerance of 0, because a count is never "almost" right.

### Q8. How do you handle a store with no data for a day?

The `all_stores_present` check flags it. Then we find out why: the file did not arrive, all its rows were quarantined, or the store was closed. We confirm with the business before releasing the data.

### Q9. How do you keep the validation cheap?

Every query filters on the date partition, so BigQuery reads only that day's files. The checks use the aggregated output where possible, and there is no `SELECT *` over all history.

### Q10. How do you add a new check?

It starts with a stakeholder requirement. I turn it into an acceptance criterion, then into a SQL check with an expected value, an actual value and a tolerance. I test it on past dates, where it must pass on good days and fail on a known bad one, then add it through Git and the normal review.

## 11. Traps to avoid

- **Saying the job "validates itself".** The checks run separately in BigQuery; that independence is the point.
- **Only counting rows.** Counts can match while values are wrong; that is why there are total and business-rule checks.
- **Using `NOT IN` with a subquery that can contain NULL.** Use `NOT EXISTS`.
- **Inventing details for the doubled-sales story.** The facts are: one store, one day, sales doubled, a resent file, and the rule it produced.

## Quick recap

- Every PySpark ETL job has its own BigQuery validation script, such as `validate_daily_sales.sql`.
- It reads raw, quarantine and curated data through date-partitioned external tables.
- Checks: row-count reconciliation, each sale once, no duplicate or null keys, business rules, totals, all stores present, partition exists.
- Results go to `validation.check_results`; an ASSERT fails the script if any check failed.
- A failed check stops the data from being used downstream until the team checks it.
- The validation caught one store's sales doubled by a resent file, which led to keeping the latest record per `sale_id`.

## Check yourself

**1. Why is "the job finished successfully" not proof that the data is right?**

<details>
<summary>Show answer</summary>

Most data problems, such as a resent file or a missing store, do not crash the job. It finishes normally with wrong numbers. Only checks on the data itself catch them.

</details>

**2. For 2025-03-02 in the practice data, show the row-count reconciliation.**

<details>
<summary>Show answer</summary>

Raw rows = 4 (sales 5, 6, and two copies of 7). Output lines = 3, quarantined = 0, duplicates removed = 1. So 4 = 3 + 0 + 1, and the check passes.

</details>

**3. Which checks catch a resent file that doubles a store's sales, and why?**

<details>
<summary>Show answer</summary>

`no_duplicate_sale_ids`, `total_amount_reconciliation` and `row_count_reconciliation`. All three compare the output against each sale counted once, so duplicated sales make the actual values too high.

</details>

**4. What does the ASSERT at the end of the script do?**

<details>
<summary>Show answer</summary>

It checks that the number of failed checks is 0. If not, it raises an error with a message, so the script fails and the data is not used downstream until the team checks it.

</details>

---
⬅️ Previous: [Project: Fairway Stores batch pipeline](02_Project_Fairway_Stores_Batch_Pipeline.md) · 🏠 [Group home](README.md) · ➡️ Next: [Project: Precision Truncate in the Safety Stock merger](04_Project_Precision_Truncate_Safety_Stock.md)
