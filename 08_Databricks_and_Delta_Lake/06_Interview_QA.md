# Databricks and Delta Lake: Interview Questions and Answers

> **Group:** 08 · Databricks and Delta Lake · **Study time:** about 25 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is Databricks?

**Answer:** Databricks is a cloud platform for data engineering, analytics and AI, built around Apache Spark by the people who created Spark. It runs on AWS, Azure and Google Cloud. You write PySpark and SQL in notebooks, and Databricks manages the clusters, the Delta tables, access control and job scheduling.

### Q2. What is a lakehouse?

**Answer:** A lakehouse keeps data as open files in cheap cloud storage, like a data lake, and adds warehouse features on top: tables, ACID transactions, schemas, history and access control. So you get the low cost of a lake with the reliability of a warehouse. On Databricks, Delta Lake and Unity Catalog provide those features.

### Q3. What is Delta Lake?

**Answer:** Delta Lake is an open-source storage layer that turns a folder of Parquet files into a reliable table. It adds a transaction log, which gives ACID transactions, UPDATE, DELETE and MERGE, schema enforcement and time travel. On Databricks, every new table is a Delta table by default.

### Q4. What is the `_delta_log`?

**Answer:** It is the transaction log of a Delta table: a folder of JSON files, one per commit. Each commit records which data files were added or removed, the schema and some statistics. Readers read the log first to know which files form the current version. Every 10 commits, Delta writes a checkpoint file so readers do not have to read every JSON file.

### Q5. What is the difference between all-purpose compute and job compute?

**Answer:** All-purpose compute is for interactive work in notebooks. You start and stop it, and several people can share it. Job compute is created when a scheduled job starts and deleted when it ends, and it costs less. Production jobs should run on job compute or serverless compute.

**If they dig deeper:** Serverless compute is managed fully by Databricks and starts in seconds, so there is no cluster to size or to forget to stop. You pay only while it runs.

### Q6. What is Unity Catalog?

**Answer:** Unity Catalog is Databricks' governance layer. It keeps every table, view and volume under a three-level name, catalog.schema.table, and controls who can access them with GRANT and REVOKE. It also records lineage and audit logs, across all workspaces attached to the same metastore.

### Q7. What is the difference between a managed table and an external table?

**Answer:** For a managed table, Unity Catalog owns the data files and their storage location, so dropping the table also removes its data. For an external table, the files live in a cloud path you choose, such as a GCS bucket, and dropping the table removes only its definition. Use external tables when other tools also need those files.

### Q8. What is a volume?

**Answer:** A volume is a governed folder in Unity Catalog for files that are not tables, such as raw CSV files, JSON or images. You access files with a path like `/Volumes/retail/bronze/raw_files/sales.csv`. Volumes replace the older DBFS paths for new work.

### Q9. What are magic commands in a Databricks notebook?

**Answer:** They are commands at the top of a cell that change what the cell does. `%sql` runs SQL, `%python` runs Python, `%md` shows formatted text, `%run` runs another notebook, `%sh` runs a shell command and `%pip` installs a library. They let you mix languages in one notebook.

### Q10. What is `dbutils` used for?

**Answer:** `dbutils` is a set of notebook helpers. `dbutils.fs` lists, copies and removes files. `dbutils.widgets` creates parameters, which jobs can fill in, such as a run date. `dbutils.secrets` reads passwords and keys from a secret scope, and Databricks hides their values in output.

### Q11. What is Photon?

**Answer:** Photon is Databricks' query engine written in C++. It runs the same Spark SQL and DataFrame code, but processes data in a faster, vectorized way. It helps most with SQL-heavy work such as joins and aggregations, and it is on by default on SQL warehouses.

### Q12. What is the Databricks Runtime?

**Answer:** It is the software image that runs on a Databricks cluster: Apache Spark plus Delta Lake, performance improvements and common libraries. Each version has a number, and LTS versions get long-term support. Choosing the runtime is like choosing the Dataproc image version, because it decides the Spark version.

## Level 2: Working knowledge

### Q13. How does Delta Lake give ACID transactions?

**Answer:** A change becomes visible only when its commit file is written to the log, so a write is all or nothing. If a job dies before the commit, readers never see its files. Readers always read one version, a snapshot, so writers do not disturb them. And schema checks on every write keep the data consistent.

**If they dig deeper:** On Databricks the default isolation level is WriteSerializable: writes behave as if they happened one after another, while reads always see a consistent snapshot.

### Q14. What is time travel, and how do you use it?

**Answer:** Time travel lets you query a Delta table as it was at an earlier version or time. You write `VERSION AS OF 3` or `TIMESTAMP AS OF '2025-03-04 08:00:00'` after the table name, and `DESCRIBE HISTORY` lists the versions. I use it for audits, for comparing before and after a fix, and with `RESTORE` to undo a bad load.

### Q15. Explain MERGE INTO with an example.

**Answer:** MERGE updates rows that match and inserts rows that do not, in one transaction. For example, late sales corrections arrive: I merge them into the silver table on `sale_id`. Sale 9 matches, so its quantity is updated. Sale 8 is new, so it is inserted. Running the same MERGE again gives the same table, so it is idempotent.

**If they dig deeper:** `MERGE INTO retail.silver.sales t USING corrections c ON t.sale_id = c.sale_id WHEN MATCHED THEN UPDATE SET * WHEN NOT MATCHED THEN INSERT *;`

### Q16. What is the difference between schema enforcement and schema evolution?

**Answer:** Schema enforcement means Delta rejects a write whose columns do not match the table, so bad data never lands. Schema evolution means you allow the table to change, for example with `mergeSchema` set to true, so a new column is added. I keep enforcement on by default and allow evolution only where new columns are expected, like bronze.

### Q17. What do OPTIMIZE and Z-ORDER do?

**Answer:** OPTIMIZE compacts many small files into fewer large ones, which fixes the small files problem. Z-ORDER sorts the data inside those files by chosen columns, such as `store_id`. Because Delta stores min and max values per file, queries that filter on those columns can skip most files.

**If they dig deeper:** By default, Delta collects these statistics on the first 32 columns of the table, so put the columns you filter on early in the schema, or set the table property that controls it.

### Q18. What does VACUUM do, and what is the default retention?

**Answer:** VACUUM deletes data files that are no longer part of the table and are older than the retention period. The default retention is 7 days, or 168 hours. After VACUUM, you cannot time travel to versions that needed the deleted files. I always run `DRY RUN` first to see what will be deleted.

### Q19. What is Auto Loader, and how is it different from `spark.read`?

**Answer:** Auto Loader is a streaming source, `cloudFiles`, that finds and loads only new files from cloud storage. It records finished files in a checkpoint, so nothing is loaded twice or missed. It can also infer and evolve the schema. Plain `spark.read` reads whatever path you give it each time, so you must track new files yourself.

**If they dig deeper:** Auto Loader finds new files in two ways. Directory listing is the default and needs no setup. File notification mode uses the cloud's event services, which scales better for folders with millions of files.

### Q20. What does `trigger(availableNow=True)` do?

**Answer:** It makes a streaming query process all data that is available now, then stop. With Auto Loader, a job scheduled once a day loads every file that arrived since the last run, and then shuts down. So you get incremental batch loading with streaming's checkpoint guarantees.

### Q21. What can you configure in a Databricks job?

**Answer:** A job has tasks, such as notebooks, Python files, SQL or pipelines, and dependencies between them. You set a schedule with a Quartz cron expression, parameters such as the run date, retries, timeouts, failure notifications, and the compute each task uses. Jobs can also be defined as code with Asset Bundles.

### Q22. What are Lakeflow Declarative Pipelines, and what are expectations?

**Answer:** Lakeflow Declarative Pipelines, formerly Delta Live Tables, let you declare what each table should contain, and Databricks handles order, compute, retries and incremental updates. Expectations are data quality rules on a table, such as `qty > 0`. A failing row can be recorded only, dropped, or made to stop the update.

### Q23. How is a Delta table better than a plain Parquet folder?

**Answer:** Both store data as Parquet. But Delta adds a log, which gives all-or-nothing writes, UPDATE, DELETE and MERGE, schema enforcement, time travel, safe concurrent writes and compaction with OPTIMIZE. With plain Parquet, a failed job can leave half-written files, and changing one row means rewriting files yourself.

### Q24. What are liquid clustering and Change Data Feed?

**Answer:** Liquid clustering is the newer way to organize a Delta table: you declare `CLUSTER BY` columns, Databricks keeps data grouped as it grows, and you can change the columns later. It replaces partitioning and Z-ORDER for new tables. Change Data Feed records row-level changes per version, so downstream jobs can read only what changed.

## Level 3: Advanced and scenario questions

### Q25. Two jobs write to the same Delta table at the same time. What happens?

**Answer:** Delta uses optimistic concurrency, so neither job locks the table. Both prepare their files and try to commit the next version. If the changes do not conflict, such as two appends, both succeed one after the other. If they touch the same data, the second commit fails with a concurrent modification error, and the job must retry.

**If they dig deeper:** To avoid conflicts, make writers touch different data. For example, put the date in the MERGE condition (`ON t.sale_id = c.sale_id AND t.sale_date = '2025-03-03'`), so a job for one day never reads the files of another day.

### Q26. Someone ran a wrong UPDATE on a gold table this morning. How do you recover?

**Answer:** First I run `DESCRIBE HISTORY` to find the UPDATE and the version just before it. I check that version with a time travel query, comparing counts and totals. Then I run `RESTORE TABLE ... TO VERSION AS OF` that version, which brings the old data back as a new version. Finally I tell the users and find out why the UPDATE ran.

### Q27. A Delta table has thousands of small files, and queries are slow. What do you do?

**Answer:** I run OPTIMIZE to compact the files, with Z-ORDER on the columns queries filter on most, such as date and store. For the future, I make the writers produce fewer files, for example by repartitioning before writing, or I switch the table to liquid clustering. Then I check that the old files are removed by VACUUM after the retention period.

### Q28. A time travel query to last month fails with a "file not found" error. Why?

**Answer:** VACUUM has deleted the data files of that old version. The log still mentions the version, but the files are gone, so the read fails. If the business needs longer history, the retention settings must be longer, or important snapshots should be copied to a separate table.

### Q29. A source starts sending a new column. How do you handle it?

**Answer:** In bronze I accept it: Auto Loader in `addNewColumns` mode adds the column after one restart, or I append with `mergeSchema`. In silver I decide on purpose: I agree with the business what the column means, add it to the silver schema and code, and test it. That way a surprise column never silently changes the curated tables.

### Q30. How do you make a daily Databricks job idempotent?

**Answer:** A re-run for the same date must give the same result. For gold, I rebuild only that date with `replaceWhere`, in one transaction. For silver, I use MERGE on the business key, so repeated rows update instead of duplicating. And Auto Loader's checkpoint makes sure the same file is never loaded twice.

**If they dig deeper:** `df.write.format("delta").mode("overwrite").option("replaceWhere", "sale_date = '2025-03-01'").saveAsTable("retail.gold.daily_store_sku_sales")` replaces exactly one day in one transaction.

### Q31. How do you keep passwords and keys safe in Databricks?

**Answer:** I never write them in notebooks, because notebooks are shared and saved in Git. I store them in a secret scope and read them with `dbutils.secrets.get()`, and Databricks shows `[REDACTED]` if anyone prints them. Access to data itself is controlled with Unity Catalog grants, not shared passwords.

## Questions about your CV

### Q32. Your CV lists Databricks. Where have you used it?

**Answer:** My production Spark work is on Google Cloud: I build PySpark pipelines on Dataproc for Fairway Stores. Databricks runs the same Apache Spark, so my PySpark code and tuning carry over directly. I have also worked hands-on with Databricks: Delta tables in bronze, silver and gold, MERGE for late corrections, time travel, OPTIMIZE, Auto Loader and jobs.

### Q33. How would you move your Fairway Stores pipeline from Dataproc to Databricks?

**Answer:** The PySpark logic stays the same. The raw GCS bucket becomes a Unity Catalog external location, and Auto Loader loads new files into a bronze Delta table. The cleaning and deduplication write to silver with MERGE, and the daily aggregate goes to a gold table rebuilt per date with `replaceWhere`. The Dataproc workflow template and Cloud Scheduler become one Databricks job with a schedule, and the validation SQL becomes a task in that job.

### Q34. Your curated output is partitioned Parquet. Would Delta be better?

**Answer:** For my current needs, partitioned Parquet with dynamic partition overwrite works well, because a re-run replaces only that day. Delta would add useful things: one transaction per write, MERGE for late corrections without rewriting the whole day, time travel to see what planners saw, and OPTIMIZE for small files. So yes, if the team moved to a lakehouse, I would choose Delta.

### Q35. Compare Databricks, Dataproc and BigQuery using your project as the example.

**Answer:** In my project, Dataproc runs the heavy PySpark transformation on a cluster that exists only for each run, and BigQuery runs the validation SQL and serves the reports. That pairing is common: Spark for transformation, a SQL warehouse for analysis. Databricks could do both parts in one platform, with Delta tables, jobs and Databricks SQL, and it works on any cloud. BigQuery is best for SQL without managing servers, and Dataproc is best for low-cost Spark on Google Cloud.

---
⬅️ Previous: [Cheat sheet](05_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Real-Time Streaming: Kafka and ActiveMQ](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/README.md)
