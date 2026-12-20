# Data Engineering Concepts: Interview Questions and Answers

> **Group:** 05 · Data Engineering Concepts · **Study time:** about 25 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What does a data engineer do?

**Answer:** A data engineer builds and runs the systems that collect raw data, clean and shape it, and deliver it reliably and on time to the people and systems that need it. The focus is on data being correct, complete and on time. For example, in retail, a data engineer makes sure clean daily sales for every store are ready before the planners start work.

### Q2. What is a data pipeline?

**Answer:** A data pipeline is a series of automated steps that moves data from where it is created to where it is used, and changes it on the way. A typical batch pipeline reads files, cleans them, applies business rules, writes the result and validates it. It runs on a schedule, and it must give the correct result every time it runs.

### Q3. What is the difference between batch and streaming processing?

**Answer:** Batch processing collects data over a period and processes it together at fixed times, for example every night at 2 AM. Streaming processes each event within seconds of it happening. Batch is simpler, cheaper and easier to re-run, so I use it when the business needs data daily or hourly. Streaming is for cases that truly need fresh data within seconds, like a live sales dashboard.

### Q4. What is ETL? How is ELT different?

**Answer:** ETL means extract, transform, load: you transform the data in a separate engine, such as Spark, and then load the clean result. ELT means extract, load, transform: you load raw data into a warehouse like BigQuery first and transform it there with SQL. ETL suits heavy cleaning and complex logic on large files; ELT suits SQL-strong teams with a powerful warehouse. Many teams mix both.

### Q5. What is the difference between a full load and an incremental load?

**Answer:** A full load copies the whole source every run; an incremental load copies only rows that are new or changed since the last run. Full loads are simple and fine for small master data, like a list of 300 stores. For big, growing data, such as millions of sales rows a day, incremental loads are much faster and cheaper.

### Q6. What is a high-water mark?

**Answer:** It is the bookmark an incremental load keeps of how far it got, usually the latest loaded date or timestamp, stored in a control table. The next run reads only rows newer than the mark. The key rule is to move the mark only after the load succeeds; otherwise a failed run can skip rows forever.

**If they dig deeper:** A date-based mark misses late-arriving corrections for older dates. Common fixes are a mark on an `updated_at` timestamp, or re-reading the last few days on every run.

### Q7. What is change data capture (CDC)?

**Answer:** CDC captures every insert, update and delete in a source database and passes each change on as an event. Log-based CDC reads the database's transaction log, such as the MySQL binlog, so it puts very little load on the source and it also sees deletes, which a query on `updated_at` cannot. Debezium and Google Cloud Datastream are common CDC tools.

### Q8. What are a data lake, a data warehouse and a lakehouse?

**Answer:** A data lake is cheap storage that keeps raw files of any kind, like a GCS bucket. A data warehouse stores clean, structured tables for fast SQL, like BigQuery. A lakehouse keeps the data as files in the lake but adds a table format such as Delta Lake, which brings transactions, schema enforcement and time travel. So a lakehouse gives warehouse-style reliability on lake storage.

### Q9. What is the difference between OLTP and OLAP?

**Answer:** OLTP systems run the business: many small, fast transactions, like inserting one sale into MySQL at the till. OLAP systems analyze the business: big queries that scan millions of rows, like total sales per region in BigQuery. OLTP databases are normalized and row-based; OLAP systems are denormalized and usually columnar.

### Q10. What are fact and dimension tables?

**Answer:** A fact table stores the measurements of a business process, such as sales amount and units sold, plus keys to the dimensions. A dimension table stores the descriptive context: which store, which product, which date. For example, a daily sales fact table points to store, product and date dimensions, and reports group by columns like region or category.

### Q11. What is a star schema? How is a snowflake schema different?

**Answer:** A star schema has one fact table in the middle joined directly to flat dimension tables, so it looks like a star. In a snowflake schema the dimensions are normalized into sub-tables, for example product pointing to a separate category table. Star schemas need fewer joins and are easier for analysts, so they are usually preferred for analytics.

### Q12. Why is Parquet preferred over CSV for analytics?

**Answer:** Parquet is a columnar, compressed, binary format with the schema stored inside the file. A query reads only the columns it needs, filters can skip whole blocks using min and max statistics, and similar values compress very well. CSV is plain text with no types, so every query must read and parse every full row.

## Level 2: Working knowledge

### Q13. What does "grain" mean in a fact table?

**Answer:** The grain is exactly what one row represents, for example one store, one SKU, one day. You decide the grain first, because it decides which keys and measures belong in the table. Mixing grains, like daily rows and monthly totals in one table, makes every sum double-count.

### Q14. What are additive, semi-additive and non-additive measures?

**Answer:** Additive measures, like sales amount, can be summed across every dimension. Semi-additive measures, like on-hand stock, can be summed across stores for one day but not across days: 25 packets on Monday and 25 on Tuesday is still 25, not 50. Non-additive measures, like unit price or a percentage, should never be summed; you store the parts and compute them at query time.

### Q15. What is a slowly changing dimension? Explain types 1, 2 and 3.

**Answer:** It is a dimension whose values change now and then, like a store moving to a new region. Type 1 overwrites the old value, so history is lost. Type 2 adds a new row with a new surrogate key and `valid_from`, `valid_to` and `is_current` columns, so old sales stay with the old region. Type 3 adds a column for the previous value, so it keeps only one step of history.

**If they dig deeper:** Type 0 means the value never changes, like a store's opening date. In a type 2 join, the fact row matches the dimension version whose date range contains the sale date.

### Q16. What is a surrogate key and why use one?

**Answer:** A surrogate key is an integer the warehouse creates, like `store_key`, with no business meaning, unlike the natural key `store_id` from the source. It allows several versions of the same store for SCD type 2, protects the warehouse if source IDs change or get reused, and makes joins fast.

### Q17. What is the medallion architecture?

**Answer:** It stores data in three layers of rising quality. Bronze holds raw data exactly as received, silver holds cleaned, deduplicated and validated rows, and gold holds business-ready, aggregated tables. If a rule changes, you can rebuild silver and gold from bronze without asking the source to resend anything.

### Q18. What is idempotency and why does it matter in pipelines?

**Answer:** A pipeline is idempotent if running it twice for the same input gives the same result as running it once. It matters because jobs are re-run after failures, late files and bug fixes. If a job appends, a re-run duplicates the day; if it overwrites only that day's partition, a re-run is safe.

### Q19. What is a backfill, and how do you run one safely?

**Answer:** A backfill re-processes past dates, for example after fixing a bug or adding a column. I run it as one independent run per date, passing the date as a parameter like `--run-date=2025-03-01`, with each run overwriting only its own date partition. That way any date can be re-run without touching the others.

### Q20. What is partitioning, and what is partition pruning?

**Answer:** Partitioning splits a dataset into folders by a column value, using Hive-style names like `sale_date=2025-03-01`. Partition pruning means a query that filters on that column reads only the matching folders and skips the rest. For daily retail data, partitioning by date means a one-day report reads one folder instead of the whole history.

### Q21. What is the small files problem? How do you fix it?

**Answer:** It happens when a dataset is stored as thousands of tiny files. Each file has a fixed cost to list, open and read its metadata, so the job spends more time on overhead than on real work. Common causes are over-partitioning and writing from many tasks. Fixes are to partition by date only, repartition by the partition column before writing, and run compaction to merge small files, aiming for roughly 128 MB to 1 GB per file.

### Q22. What are predicate pushdown and column pruning?

**Answer:** Column pruning means reading only the columns a query uses. Predicate pushdown means sending a filter, like `amount > 300`, down to the file reader, so Parquet can skip row groups whose min and max values cannot match. Both cut the data read from disk. In a Spark plan you see them as `ReadSchema` and `PushedFilters`.

### Q23. What are the dimensions of data quality?

**Answer:** Completeness, uniqueness, validity, accuracy, consistency and timeliness. In retail terms: every store's file arrived, each `sale_id` appears once, qty is positive, amount equals qty times unit price, every store in sales exists in the store list, and the data is ready before planners start work.

### Q24. What is the difference between schema-on-write and schema-on-read?

**Answer:** With schema-on-write, data must match the schema before it is stored, like inserting into MySQL or a BigQuery native table, so bad rows are rejected at load. With schema-on-read, data is stored as it arrived and the schema is applied when reading, like CSV files in GCS read by Spark. Schema-on-read is flexible; schema-on-write catches problems earlier.

## Level 3: Advanced and scenario questions

### Q25. Your daily job failed at 3 AM, halfway through writing its output. What do you do?

**Answer:** First I check the logs to find the cause, fix it, and then simply re-run the job for that business date. Because the job overwrites only that date's partition, the half-written output is replaced and nothing is duplicated. After the re-run, I run the validation checks and tell the downstream team when the data is ready.

### Q26. A store's file arrived twice and its sales doubled for a day. How would you detect it and prevent it?

**Answer:** Detection comes from validation: a duplicate-key check on `sale_id` and a reconciliation of totals against the source. Prevention happens in the pipeline: drop exact duplicates, and keep only the latest record per `sale_id` with a window function, so a resent file can never double the numbers.

### Q27. Yesterday's sales file has not arrived by the cut-off time. What should the pipeline do?

**Answer:** It should not run on partial data silently, because missing stores would look like zero sales and planners would send no stock. It should wait and retry until the cut-off, then alert the team. When the file arrives, we re-run that date; the run is idempotent, so that is safe.

### Q28. The business changes a rule, and you must reprocess the last 90 days. How?

**Answer:** I treat it as a backfill. The raw files are still in the landing zone, so I run the updated job once per date for the 90 dates, each overwriting only its own partition. I run them in small batches to control cost, validate each date, and compare old and new totals so the business can see the effect of the rule change.

### Q29. Your quarantine suddenly holds 30% of the day's rows. What do you check?

**Answer:** A jump that big usually means something changed upstream, not that 30% of sales are bad. I check whether the file layout or schema changed, for example a new column or a different date format, and whether new stores are missing from the master data. Meanwhile, the run should fail or be held, because publishing 70% of the sales would mislead planners.

### Q30. A sales table is queried mostly by date, and often by store. How would you partition it?

**Answer:** I would partition by date only, because almost every query filters on it and it gives a moderate number of partitions. Partitioning by store too would multiply the number of folders and create many small files. For store filters, I rely on predicate pushdown in Parquet, or on clustering by store in BigQuery.

### Q31. After you join sales to a product table, the total sales double. What happened?

**Answer:** The product table probably has duplicate keys, for example two rows for SKU001, so each sale row matched twice. This is called row explosion. I would check uniqueness with `GROUP BY sku_id HAVING COUNT(*) > 1`, fix the dimension so each key appears once (or pick the current version in a type 2 dimension), and add a uniqueness check to the pipeline.

## Questions about your CV

### Q32. Walk me through the data flow of your Fairway Stores pipeline.

**Answer:** Every night, the client's store systems drop daily sales and inventory CSV files into our GCS raw bucket, one folder per business date. Cloud Scheduler triggers a Dataproc workflow template at about 2 AM. It creates a cluster, and my PySpark job reads the day's files with an explicit schema, cleanses them, sends bad rows to quarantine, deduplicates, joins store and product master data, and aggregates to the daily store-SKU level. It writes partitioned Parquet to the curated bucket, the cluster is deleted, and then my BigQuery validation SQL checks the output before the replenishment and reporting teams use it.

### Q33. How did you make your pipeline safe to re-run?

**Answer:** Each run processes exactly one business date, and the output is partitioned by date. I write with dynamic partition overwrite, so a re-run replaces only that day's partition and leaves the others untouched. Together with keeping the latest record per `sale_id`, that makes re-runs and backfills idempotent: running a date twice gives the same result as running it once.

### Q34. What checks did your validation scripts run, and what happened when one failed?

**Answer:** For each PySpark job I wrote a SQL script that runs in BigQuery on the curated output. It checks that row counts reconcile (raw equals curated input plus quarantined plus duplicates removed), that there are no duplicate keys or null keys, business rules like qty above zero and amount equal to qty times unit price within 0.01, total amounts against the raw valid data, that every expected store has data, and that the date partition exists. A failed check stops the data from being used downstream until the team checks it. Once, validation showed one store's sales doubled for a day because its system had resent the file, and that led to our rule to keep the latest record per `sale_id`.

### Q35. Your CV says "curated, partitioned outputs". What does that mean exactly?

**Answer:** Curated means the data is cleaned, deduplicated, validated and shaped by business rules, so it is ready for planners and reports. Partitioned means the Parquet output is split into one folder per date, like `gs://retail-curated-data/daily_store_sku_sales/sale_date=2025-03-01/`. Queries for a day read only that folder, and a re-run can replace one day without touching the rest.

---
⬅️ Previous: [Cheat sheet](07_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Apache Spark and PySpark](../06_Apache_Spark_and_PySpark/README.md)
