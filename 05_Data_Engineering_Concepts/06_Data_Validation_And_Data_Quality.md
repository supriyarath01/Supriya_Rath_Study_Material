# Data Validation and Data Quality

> **Group:** 05 · Data Engineering Concepts · **Lesson 6 of 6** · **Study time:** about 35 minutes
>
> **You will learn:**
> - why validation matters, and the six dimensions of data quality
> - how to write the common validation checks in SQL, on the practice dataset
> - where in a pipeline to validate, and what to do when a check fails
> - how tolerance and a validation results table make checks practical

## 1. The big picture, in plain words

**Data quality** describes how fit the data is for its purpose: is it complete, correct and on time? **Data validation** is the set of automatic checks that test the data before anyone uses it.

Why does it matter so much? Because people act on the numbers. Suppose a store's sales file arrives twice and nobody notices. That store's sales look doubled, so the replenishment planners send it double the stock. Shelves overflow, and fresh food goes to waste. Now suppose a store's file is missing. Its sales look like zero, so no stock is sent, and customers find empty shelves. Bad data costs real money in both directions.

> 💡 **Analogy:** Think of the quality inspector at the end of a factory line. Before a batch of packets is shipped, she counts them, checks the labels and weighs a few. If something is wrong, the batch stays in the factory. Validation is that inspector for data.

## 2. The six dimensions of data quality

Data quality is usually described with six **dimensions** (aspects you can measure). Learn them with a retail example each.

| Dimension | Question it asks | Retail example | Typical check |
|---|---|---|---|
| **Completeness** | Is all the expected data there? | Every store's file arrived; no sale is missing its qty | Null counts; every expected store has data |
| **Uniqueness** | Is each thing recorded once? | Each `sale_id` appears once | Count keys that appear more than once |
| **Validity** | Do values follow the rules for format and range? | qty is a positive whole number; dates are real dates | Range and type checks |
| **Accuracy** | Do values match reality? | amount = qty × unit price | Business-rule checks; compare with the source |
| **Consistency** | Does the same data agree everywhere? | Every `store_id` in sales exists in the store list; raw and curated totals agree | Referential checks; reconciliation |
| **Timeliness** | Is the data ready when it is needed? | Yesterday's sales are ready before planners start work | Freshness check on the latest date |

> 🎯 **Interview tip:** If asked "What data quality checks do you run?", do not list random checks. Group them by dimension: "I check completeness, uniqueness, validity, accuracy, consistency and timeliness," then give one example of each from retail.

## 3. The common checks, in SQL

Let's run the common checks on the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)). Every query here is standard SQL. Each check returns a number you can compare with an expected value.

### Schema check

A **schema check** confirms that the table has the expected columns and data types. Most databases describe their own tables in a set of system views called `information_schema`.

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name = 'sales'
ORDER BY ordinal_position;
```

**Output** (type names differ slightly between databases):

| column_name | data_type |
|---|---|
| sale_id | INTEGER |
| sale_date | DATE |
| store_id | INTEGER |
| sku_id | VARCHAR |
| qty | INTEGER |
| amount | DECIMAL(10,2) |

### Row-level checks, in one results table

The next five checks look at individual rows:

- **Duplicate check** (uniqueness): keys that appear more than once.
- **Null check** (completeness): required columns that are empty.
- **Referential check** (consistency): a `store_id` that does not exist in the store master list. The name comes from **referential integrity**: every reference must point to a real row.
- **Range check** (validity): qty must be greater than 0.
- **Business-rule check** (accuracy): amount must equal qty × unit price.

A neat trick is to run them all in one query and get a small **results table**:

```sql
WITH results AS (
    SELECT 1 AS check_id, 'duplicate sale_id' AS check_name, COUNT(*) AS failed_rows
    FROM (SELECT sale_id FROM sales GROUP BY sale_id HAVING COUNT(*) > 1) AS d
    UNION ALL
    SELECT 2, 'null qty or amount', COUNT(*)
    FROM sales
    WHERE qty IS NULL OR amount IS NULL
    UNION ALL
    SELECT 3, 'unknown store', COUNT(*)
    FROM sales AS s
    LEFT JOIN stores AS st ON s.store_id = st.store_id
    WHERE st.store_id IS NULL
    UNION ALL
    SELECT 4, 'qty not positive', COUNT(*)
    FROM sales
    WHERE qty <= 0
    UNION ALL
    SELECT 5, 'amount not qty x price', COUNT(*)
    FROM sales AS s
    JOIN products AS p ON s.sku_id = p.sku_id
    WHERE ABS(s.amount - s.qty * p.unit_price) > 0.01
)
SELECT check_name, failed_rows,
       CASE WHEN failed_rows = 0 THEN 'PASS' ELSE 'FAIL' END AS status
FROM results
ORDER BY check_id;
```

**Output:**

| check_name | failed_rows | status |
|---|---|---|
| duplicate sale_id | 1 | FAIL |
| null qty or amount | 1 | FAIL |
| unknown store | 1 | FAIL |
| qty not positive | 0 | PASS |
| amount not qty x price | 0 | PASS |

The raw data fails three checks: sale 7 appears twice, sale 8 has no qty or amount, and sale 11 comes from store 999. These are exactly the three problems the cleaning step removes. Run the same checks on the 9 clean rows, and all five pass.

Notice the `ABS(...) > 0.01` in check 5. That is a **tolerance**: a small difference you accept as normal. Money values can differ by a tiny fraction after rounding, so "within 0.01" is a fair rule, while exact equality would raise false alarms.

> ⚠️ **Common mistake:** Using `NOT IN (SELECT store_id FROM stores)` for the referential check. If the subquery ever returns a NULL, `NOT IN` returns no rows at all, and the check silently passes. Use `LEFT JOIN ... IS NULL` or `NOT EXISTS`. See [Subqueries, CTEs and set operations](../03_SQL_and_MySQL/04_Subqueries_CTEs_And_Set_Operations.md).

### Row count reconciliation

**Reconciliation** means proving that numbers on both sides of a step agree, so no row was lost or invented. First, let's tag each deduplicated row with a reason if it fails a rule (the same table as in [ETL, ELT and data transformation](03_ETL_ELT_And_Data_Transformation.md)):

```sql
CREATE TEMPORARY TABLE checked_sales AS
SELECT
    d.*,
    CASE
        WHEN d.qty IS NULL OR d.amount IS NULL THEN 'missing qty or amount'
        WHEN st.store_id IS NULL THEN 'unknown store'
    END AS reject_reason
FROM (SELECT DISTINCT * FROM sales) AS d
LEFT JOIN stores AS st
    ON d.store_id = st.store_id;

SELECT
    (SELECT COUNT(*) FROM sales) AS raw_rows,
    SUM(CASE WHEN reject_reason IS NULL THEN 1 ELSE 0 END) AS clean_rows,
    SUM(CASE WHEN reject_reason IS NOT NULL THEN 1 ELSE 0 END) AS quarantined_rows,
    (SELECT COUNT(*) FROM sales) - COUNT(*) AS duplicates_removed
FROM checked_sales;
```

**Output:**

| raw_rows | clean_rows | quarantined_rows | duplicates_removed |
|---|---|---|---|
| 12 | 9 | 2 | 1 |

The equation to check is: raw rows = clean rows + quarantined rows + duplicates removed. Here, 12 = 9 + 2 + 1. If the two sides ever differ, rows were lost somewhere.

### Aggregate reconciliation

**Aggregate reconciliation** compares totals instead of counts. The curated output is aggregated to one row per store, SKU and day, so its total must equal the total of the clean input rows.

```sql
WITH daily AS (
    SELECT sale_date, store_id, sku_id, SUM(amount) AS total_amount
    FROM checked_sales
    WHERE reject_reason IS NULL
    GROUP BY sale_date, store_id, sku_id
)
SELECT
    (SELECT SUM(amount) FROM checked_sales WHERE reject_reason IS NULL) AS clean_total,
    SUM(total_amount) AS curated_total,
    COUNT(*) AS curated_rows
FROM daily;
```

**Output:**

| clean_total | curated_total | curated_rows |
|---|---|---|
| 4490.00 | 4490.00 | 9 |

### Completeness per store, and freshness

A **completeness check per store** asks: does every expected store have clean data for the date?

```sql
SELECT st.store_id, COUNT(c.sale_id) AS clean_rows
FROM stores AS st
LEFT JOIN checked_sales AS c
    ON c.store_id = st.store_id
    AND c.sale_date = DATE '2025-03-03'
    AND c.reject_reason IS NULL
GROUP BY st.store_id
ORDER BY st.store_id;
```

**Output:**

| store_id | clean_rows |
|---|---|
| 101 | 0 |
| 102 | 1 |
| 103 | 1 |

Store 101 sent a row for 2025-03-03, but it was quarantined (sale 8), so the store has no valid sales that day. A planner looking only at totals would never notice. This check makes it visible.

A **freshness check** asks whether the newest data is as recent as it should be. Here the expected business date is 2025-03-03:

```sql
SELECT
    MAX(sale_date) AS latest_date,
    CASE WHEN MAX(sale_date) = DATE '2025-03-03' THEN 'PASS' ELSE 'FAIL' END AS status
FROM sales;
```

**Output:**

| latest_date | status |
|---|---|
| 2025-03-03 | PASS |

## 4. Where to validate

Validation is not one step at the end. Good pipelines check data at three points, as the diagram shows.

```mermaid
flowchart LR
    A["Raw files<br/>in GCS"] --> B{"Ingestion checks<br/>file, schema, counts"}
    B -->|"pass"| C["Spark job<br/>row rules"]
    C -->|"bad rows"| Q["Quarantine"]
    C --> D["Curated output"]
    D --> E{"Post-load SQL checks<br/>counts, totals, keys"}
    E -->|"pass"| F["Reports and<br/>replenishment"]
    E -->|"fail"| G["Block and alert"]
    B -->|"fail"| G
```

1. **At ingestion:** is the file there, complete, with the right header and row count? (See [Data ingestion](02_Data_Ingestion.md).)
2. **Inside the pipeline:** row-level rules (nulls, unknown stores, negative quantities) send bad rows to quarantine.
3. **After the load:** SQL checks on the output: row count and total reconciliation, no duplicate keys, every store present, the date partition exists.

## 5. What to do when a check fails

Not every failure is equally serious. Give every check a **severity**:

- **Fail (blocking):** stop and keep the data away from users. Examples: the totals do not reconcile, duplicate keys exist, the date partition is missing.
- **Warn (non-blocking):** let the data through, but log and alert. Example: one store has no valid sales for the day.

Then act:

- **Quarantine** the bad rows with a reason, so they can be fixed and reloaded.
- **Alert** the team with the check name, the date and the failed count.
- **Do not publish** a failed day. Downstream teams should use the data only after the checks pass.
- **Record every result** in a **validation results table**, such as `run_date, job_name, check_name, expected_value, actual_value, passed, checked_at`. Over time, this table shows trends, for example a store that often sends bad rows.

Tolerances can also be set for counts. For example, a team may agree that up to a small share of quarantined rows is normal, but anything above it fails the run. The rule must be agreed with the business, not invented by the engineer alone.

> 📌 **Remember:** Exact checks for counts and keys; small tolerances for money and decimals; clear severities; and never let a failed day reach users silently.

BigQuery-specific tools for this, such as `ASSERT` and scripting, are in [BigQuery SQL, validation and connectors](../07_Google_Cloud_GCS_Dataproc_BigQuery/05_BigQuery_SQL_Validation_And_Connectors.md).

## 6. Where this shows up on your CV

> 🧾 **On your CV:** "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery to verify that each pipeline's output was in line with business requirements, catching mismatches before the data was used downstream."

Your validation scripts use the checks from this lesson: row-count reconciliation (raw = curated input + quarantined + duplicates removed), no duplicate business keys, no nulls in key columns, business rules (qty > 0, amount = qty × unit price within 0.01), total amount reconciliation, every expected store has data, and the date partition exists. A failed check stops the data from being used downstream until the team checks it.

Your best story: validation once showed one store's sales doubled for a day. The store system had resent its file. That led to the rule "keep the latest record per `sale_id`". The full script and the story are in [Project: BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md).

## Quick recap

- Validation protects business decisions: a doubled or missing file leads to wrong replenishment orders.
- The six quality dimensions are completeness, uniqueness, validity, accuracy, consistency and timeliness.
- Common checks: schema, duplicates, nulls, referential, range, business rules, reconciliation, completeness per store, freshness.
- Reconcile counts (12 raw = 9 clean + 2 quarantined + 1 duplicate) and totals (4,490.00 on both sides).
- Use exact checks for counts and keys, and a small tolerance (such as 0.01) for money.
- Validate at ingestion, inside the pipeline and after the load.
- Give every check a severity, quarantine bad rows, alert, and record results in a table.

## Check yourself

**1. Name the six data quality dimensions, with one retail example each.**

<details>
<summary>Show answer</summary>

Completeness (every store's file arrived), uniqueness (each `sale_id` once), validity (qty is positive), accuracy (amount = qty × unit price), consistency (every `store_id` in sales exists in the store list), timeliness (yesterday's sales are ready before planners start).

</details>

**2. Raw has 12 rows, curated input has 9, and the quarantine has 2. Does it reconcile?**

<details>
<summary>Show answer</summary>

Only if exactly 1 duplicate was removed: 12 = 9 + 2 + 1. If the job reports 0 duplicates removed, one row is missing and must be investigated.

</details>

**3. Why does the business-rule check use `ABS(amount - qty * unit_price) > 0.01` instead of `amount <> qty * unit_price`?**

<details>
<summary>Show answer</summary>

Money values can differ by a tiny amount after rounding. The 0.01 tolerance accepts those harmless differences and flags only real mismatches, so the check does not raise false alarms.

</details>

**4. Write a SQL query that finds sales rows whose store is not in the store list.**

<details>
<summary>Show answer</summary>

```sql
SELECT s.sale_id, s.store_id
FROM sales AS s
LEFT JOIN stores AS st
    ON s.store_id = st.store_id
WHERE st.store_id IS NULL;
```

On the practice data it returns sale 11 from store 999.

</details>

**5. The totals reconcile, but store 101 has no clean rows for 2025-03-03. Should the pipeline fail?**

<details>
<summary>Show answer</summary>

It depends on the agreed severity. Usually this is a warning: publish the data, but alert the team, because a store with no valid sales may mean a missing or broken file. If the business says every store must have data every day, make it a blocking failure.

</details>

---
⬅️ Previous: [Data warehousing and data modeling](05_Data_Warehousing_And_Data_Modeling.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](07_Cheat_Sheet.md)
