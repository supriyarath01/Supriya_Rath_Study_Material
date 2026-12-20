# Data Engineering Concepts: Cheat Sheet

> **Group:** 05 · Data Engineering Concepts · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## Pipelines and the lifecycle

- **Data pipeline:** automated steps that move and change data: read → clean → transform → write → validate.
- **Lifecycle:** generate → ingest → store → transform → serve.
- **Batch** = fixed times (minutes to hours of delay). **Streaming** = seconds after the event. Hourly is still batch.

## Ingestion

| Term | One-line meaning |
|---|---|
| Sources | Files, databases, APIs, event streams |
| Push / pull | Source sends to you / your pipeline fetches |
| Full load | Copy everything every run (small master data) |
| Incremental load | Copy only new or changed rows (big transaction data) |
| High-water mark | Last successfully loaded date or timestamp; move it only after success |
| CDC | Change data capture: reads the database's change log; sees inserts, updates and deletes |
| Landing zone | Raw files exactly as received, one folder per source and date (`dt=YYYY-MM-DD`) |
| Arrival checks | File present, `_SUCCESS` marker, not empty, header right, row count matches |
| Schema-on-write / on-read | Check types before storing (MySQL, BigQuery native) / apply schema when reading (CSV in GCS) |

## ETL, ELT and transformation

| | ETL | ELT |
|---|---|---|
| Order | Transform, then load | Load raw, then transform |
| Where | Separate engine (Spark) | Inside the warehouse (SQL) |
| Your pipeline | Yes: PySpark on Dataproc | |

- **Transformation types:** cleansing, standardization, deduplication, validation + quarantine, enrichment, derived columns, aggregation, business rules.
- **Quarantine:** failing rows stored with a reason, never silently dropped. Path: `gs://retail-curated-data/quarantine/sales/dt=2025-03-01/`.
- **Medallion:** bronze (raw) → silver (clean, validated) → gold (business-ready).
- **Idempotent:** running twice = running once. Overwrite the run date's partition; never blindly append.
- **Backfill:** re-process past dates, one independent run per date (`--run-date=2025-03-01`).
- **Orchestration:** schedule + dependencies + retries + alerts (Cloud Scheduler + Dataproc workflow template; Cloud Composer is another option).

## Storage formats and partitioning

| Format | Layout | Schema inside | Use |
|---|---|---|---|
| CSV | Row, text | No | Exchange, raw files |
| JSON | Row, text | Field names per record | APIs, events |
| Avro | Row, binary | Yes | Streaming messages |
| Parquet | Columnar, binary | Yes | Analytics (default) |
| ORC | Columnar, binary | Yes | Analytics, Hive world |

- **Parquet strengths:** column pruning, predicate pushdown (min/max per row group), compression, embedded schema.
- **Codecs:** snappy = fast (Spark default); gzip = smaller, slower; a gzipped CSV is **not splittable**.
- **Hive-style partitioning:** `sale_date=2025-03-01/` folders → **partition pruning** reads only matching folders.
- **Choose partition columns:** commonly filtered, moderate number of values (date). Never `sale_id`.
- **Small files problem:** too many tiny files → listing and opening overhead. Fix: partition by date only, repartition before writing, compaction. Target about 128 MB to 1 GB per file.

| | Data lake | Data warehouse | Lakehouse |
|---|---|---|---|
| Holds | Any raw files | Structured tables | Files + table format |
| Example | GCS | BigQuery | Databricks + Delta Lake |

## Data modeling

| OLTP | OLAP |
|---|---|
| Runs the business; small transactions | Analyzes the business; big scans |
| Normalized, row storage (MySQL) | Denormalized, columnar (BigQuery) |

- **Fact table:** measures + keys (long). **Dimension table:** who, what, where, when (wide).
- **Grain:** what one fact row means. Yours: store × SKU × day. Decide it first; never mix grains.
- **Measures:** additive (amount), semi-additive (on-hand stock: never sum across days), non-additive (price, %).
- **Star schema:** fact joined directly to flat dimensions. **Snowflake:** dimensions split into sub-tables.
- **Surrogate key:** warehouse-made integer key (`store_key`); allows several versions of one store.

| SCD type | Action | History |
|---|---|---|
| 0 | Never change | Original only |
| 1 | Overwrite | None |
| 2 | New row + `valid_from`, `valid_to`, `is_current` | Full |
| 3 | `previous_region` column | One step back |

- **Kimball:** bottom-up star schemas per process. **Inmon:** top-down normalized warehouse, then marts.

## Data quality and validation

| Dimension | Check |
|---|---|
| Completeness | Nulls in required columns; every store has data |
| Uniqueness | `GROUP BY key HAVING COUNT(*) > 1` |
| Validity | Range (qty > 0), types, formats |
| Accuracy | amount = qty × unit_price within 0.01 |
| Consistency | `LEFT JOIN stores ... WHERE st.store_id IS NULL`; raw vs curated totals |
| Timeliness | `MAX(sale_date)` = expected date |

- **Row count reconciliation:** raw = clean + quarantined + duplicates removed.
- **Validate at:** ingestion → inside the pipeline → after the load.
- **On failure:** severity (fail or warn), quarantine, alert, do not publish, record results in a table.
- **Trap:** `NOT IN` with a NULL in the subquery returns no rows; use `NOT EXISTS` or `LEFT JOIN ... IS NULL`.

## Practice dataset numbers

| Step | Value |
|---|---|
| Raw rows | 12 |
| After removing the duplicate (sale 7) | 11 |
| Quarantined | 2 (sale 8: null qty and amount; sale 11: store 999) |
| Clean rows | 9 |
| Raw `SUM(amount)` (ignores the null) | 5,150.00 |
| Clean total | 4,490.00 |
| By store | 101: 1,520.00 · 102: 1,380.00 · 103: 1,590.00 |
| By category | Dairy 2,700.00 · Grocery 1,050.00 · Produce 540.00 · Bakery 200.00 |
| By region | West 2,900.00 · East 1,590.00 |

## Must remember

- Bad rows go to quarantine with a reason; count them.
- Move the high-water mark only after a successful load.
- Process one date per run and overwrite only that date: re-runs and backfills become safe.
- Parquet + snappy + partition by date is the default analytics layout.
- Decide the grain before the columns.
- Validation failures must block or alert; a failed day never reaches users silently.

---
⬅️ Previous: [Data validation and data quality](06_Data_Validation_And_Data_Quality.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](08_Interview_QA.md)
