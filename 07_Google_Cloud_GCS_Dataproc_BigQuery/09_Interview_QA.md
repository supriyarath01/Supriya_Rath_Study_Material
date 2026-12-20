# Google Cloud (GCS, Dataproc, BigQuery): Interview Questions and Answers

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Study time:** about 30 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is cloud computing, and why use it for data pipelines?

**Answer:** Cloud computing means renting computing power, storage and ready-made services over the internet and paying only for what you use. For data pipelines it is ideal, because the work is bursty: a nightly job may need a cluster for 30 minutes and nothing for the rest of the day. In the cloud you create that cluster when needed and delete it afterwards, and Google manages the hardware and upgrades.

### Q2. What is the difference between IaaS, PaaS, SaaS and serverless?

**Answer:** IaaS gives you virtual machines, like Compute Engine, and you manage everything on them. PaaS gives you a ready platform, like Dataproc with Spark already installed, and you manage your code and the cluster size. SaaS is finished software, like Gmail. Serverless hides machines entirely: in BigQuery you just run a query and pay per use.

### Q3. What is the difference between a region and a zone, and why does it matter?

**Answer:** A region is a geographic area, like `us-central1`, and a zone is an isolated location inside it, like `us-central1-a`, with its own power and network. It matters for speed, cost and reliability: I keep the Dataproc cluster, the buckets and the BigQuery datasets in the same region, so there is no slow, paid cross-region traffic.

### Q4. Explain the GCP resource hierarchy.

**Answer:** At the top is the organization, usually the company. Under it are optional folders, for departments or environments. Under those are projects, which hold billing, enabled APIs and access rules. Inside projects are the resources: buckets, clusters, datasets. Access policies set at a higher level are inherited by everything below.

### Q5. What is IAM, and what kinds of roles are there?

**Answer:** IAM controls who can do what on which resource: a principal gets a role, which is a set of permissions, on a resource. Basic roles, like Owner, Editor and Viewer, are very broad. Predefined roles, like `roles/storage.objectViewer`, are narrow and made for one service. Custom roles let you pick exact permissions. I follow least privilege: only the roles a principal really needs.

### Q6. What is a service account, and why do pipelines use one?

**Answer:** A service account is an identity for a program instead of a person, with an email like `name@project.iam.gserviceaccount.com`. Pipelines run as one so that they get exactly the roles they need, do not depend on any employee's account, and need no passwords in the code. The Dataproc cluster runs as the service account, and Spark uses its permissions for GCS and BigQuery.

### Q7. What is Google Cloud Storage?

**Answer:** GCS is Google's object storage. You store files as objects inside buckets and reach them with `gs://` paths. It is cheap, very durable and practically unlimited, so it is the natural data lake on GCP. In my pipeline, raw CSV files land in one bucket and the curated Parquet output goes to another.

### Q8. What are the GCS storage classes?

**Answer:** Standard, Nearline, Coldline and Archive. Colder classes are cheaper to store but cost more to read, and they have minimum storage durations: none for Standard, then 30, 90 and 365 days. I keep current data in Standard and use lifecycle rules to move older raw files to a colder class.

### Q9. Are there folders in GCS?

**Answer:** Not really. GCS has a flat namespace, and a "folder" like `sales/dt=2025-03-01/` is just a prefix of object names that tools display as a folder. That is why renaming a folder means copying and deleting every object under it, and why listing millions of small files is slow.

### Q10. What is Dataproc?

**Answer:** Dataproc is Google's managed service for Spark and Hadoop: it creates clusters of Compute Engine VMs with Spark, YARN and the GCS connector preinstalled, usually in a minute or two. You submit jobs, then delete the cluster when you are done. Google's documentation now calls it Managed Service for Apache Spark, but the commands are still `gcloud dataproc`.

### Q11. What is BigQuery?

**Answer:** BigQuery is Google's serverless, columnar data warehouse. You load or point to data and query it with SQL, and BigQuery runs the query on a large shared pool of compute without any servers to manage. Storage and compute are separate, so each scales on its own.

### Q12. What is a slot in BigQuery?

**Answer:** A slot is a unit of computing power, some CPU and memory, that BigQuery uses to run part of a query. The Dremel engine splits a query into many small tasks that run in parallel on slots. With on-demand pricing you share a large pool; with capacity pricing you reserve a number of slots.

### Q13. How is BigQuery priced?

**Answer:** Compute and storage are charged separately. For compute, on-demand pricing charges per byte scanned by each query, with the first 1 TiB per month free, while capacity pricing charges for reserved slots through the editions. Storage is charged per GB per month, and data not modified for 90 days becomes cheaper long-term storage. Batch loading is free.

### Q14. What is the difference between `gcloud`, `gsutil` and `bq`?

**Answer:** `gcloud` is the main command-line tool for almost all GCP services, including Dataproc, IAM and Cloud Storage through `gcloud storage`. `gsutil` is the older Cloud Storage tool that many scripts still use. `bq` is the BigQuery tool, for loading data, running queries and managing datasets.

## Level 2: Working knowledge

### Q15. What is a GCS lifecycle rule? Give an example.

**Answer:** A lifecycle rule automatically changes or deletes objects when a condition is met, usually their age. For example, move raw files to Coldline after 30 days and delete them after 365 days, and delete everything in the temp bucket after 7 days. You write the rules in a JSON file and apply them with `gcloud storage buckets update --lifecycle-file`.

### Q16. What is the difference between object versioning and a retention policy?

**Answer:** Versioning keeps the old copy of an object whenever it is overwritten or deleted, so you can recover from mistakes. A retention policy stops anyone from deleting or overwriting objects until they reach a minimum age, and it can be locked for legal reasons. Versioning is for recovery; retention is for compliance.

### Q17. What are uniform bucket-level access and signed URLs?

**Answer:** Uniform bucket-level access turns off per-object access lists, so access is controlled only by IAM on the bucket, which is simpler and safer. A signed URL is a link that gives anyone holding it time-limited access to one object, for example to share one report file with a partner for an hour.

### Q18. What are the node types in a Dataproc cluster?

**Answer:** The master node runs YARN's ResourceManager, the HDFS NameNode and, by default, the Spark driver. Primary workers run executors and store HDFS data. Optional secondary workers only run executors and store no data, so they can be cheap preemptible or Spot VMs that Google may reclaim; Google advises keeping them below half of all workers.

### Q19. What is a Dataproc image version, and why pin it?

**Answer:** The image version decides the software on the cluster, including the Spark, Python and Java versions; for example, image 2.2 ships Spark 3.5 and image 3.0 ships Spark 4. I pin it in production, so a new default image can never change Spark behavior under a running pipeline.

### Q20. What is the difference between ephemeral and long-running clusters?

**Answer:** An ephemeral cluster is created for one run and deleted after it, so you pay only while the job runs and every run starts from the same clean setup. A long-running cluster stays up and is shared, which suits interactive work and many small jobs, but you pay even when it is idle. Scheduled batch pipelines usually use ephemeral clusters.

### Q21. What is Dataproc Serverless, and when would you use it?

**Answer:** Dataproc Serverless for Spark runs a PySpark job as a batch without any cluster for you to create or size; Google provisions and scales the compute and bills for what the batch uses. I would use it for occasional or variable jobs where cluster management is not worth it. A cluster gives more control over machine types and settings.

### Q22. How do you submit a PySpark job to Dataproc?

**Answer:** With `gcloud dataproc jobs submit pyspark`, giving the main file in GCS, the cluster and the region. `--py-files` ships extra Python modules, `--properties` sets Spark configuration, and the script's own arguments, such as `--run-date=2025-03-01`, go after a lone `--`. The driver output is saved in the staging bucket and the logs go to Cloud Logging.

### Q23. What is a Dataproc workflow template?

**Answer:** It is a saved definition of a cluster plus a set of jobs with their order. When you instantiate it with a managed cluster, Dataproc creates the cluster, runs the jobs in dependency order, and deletes the cluster at the end, even if a job fails. It can also take parameters, such as a run date.

### Q24. How do you schedule a daily Dataproc job?

**Answer:** The simple way is Cloud Scheduler: a cron schedule like `0 2 * * *` that sends an authenticated HTTP request to the Dataproc API to instantiate the workflow template. For workflows with many steps across services, retries and backfills, Cloud Composer, which is managed Apache Airflow, is the alternative.

### Q25. What kinds of partitioning does BigQuery support?

**Answer:** Time-unit column partitioning on a `DATE`, `TIMESTAMP` or `DATETIME` column, ingestion-time partitioning using `_PARTITIONTIME` or `_PARTITIONDATE`, and integer-range partitioning with `RANGE_BUCKET`. A filter on the partition column lets BigQuery skip other partitions. With `require_partition_filter = TRUE`, queries without such a filter are rejected.

### Q26. What is clustering, and how is it different from partitioning?

**Answer:** Clustering sorts the data inside each partition by up to four columns, so filters on those columns skip blocks of data. Partitioning splits the table by one column, usually a date, and a dry run shows the exact bytes; with clustering the dry run shows only an upper bound. I partition by date and cluster by columns used often in filters, like store and SKU.

### Q27. What is the difference between external and native tables?

**Answer:** An external table is a definition over files that stay in GCS, so it always sees the latest files and costs no BigQuery storage, but queries are slower and features like DML and caching are missing. A native table stores data inside BigQuery and is the fastest, with partitioning, clustering and caching. I validate the curated Parquet through external tables and serve heavy reporting from native tables.

### Q28. Does adding `LIMIT 10` make a BigQuery query cheaper?

**Answer:** Not on a normal table. On-demand pricing charges for the bytes scanned, and `LIMIT` only cuts the rows returned after the scan. To save money I select only the needed columns, filter on the partition column, use clustered columns in filters, and use the free table preview to look at data.

### Q29. What are a dry run and the result cache?

**Answer:** A dry run validates a query and reports how many bytes it would process, without running it or costing anything; I use it to check cost, and in my internship project to check AI-generated SQL. The result cache returns the stored result of an identical query for about 24 hours, free, as long as the tables have not changed and the query has no non-deterministic functions.

### Q30. Name some GoogleSQL features that standard SQL often lacks.

**Answer:** `SAFE_CAST` returns NULL instead of failing on a bad value. `QUALIFY` filters on window function results, which makes "latest row per key" a one-liner. `SELECT * EXCEPT (...)` and `SELECT * REPLACE (...)` adjust a star select, and `ARRAY`, `STRUCT` and `UNNEST` handle nested data. Function names also differ from MySQL, like `FORMAT_DATE` instead of `DATE_FORMAT`.

## Level 3: Advanced and scenario questions

### Q31. A BigQuery report suddenly costs ten times more than last month. How do you investigate?

**Answer:** I query `INFORMATION_SCHEMA.JOBS_BY_PROJECT` for the last days, sorted by `total_bytes_billed`, to find the expensive queries and who ran them. Then I check the SQL: usually a missing partition filter, a function wrapped around the partition column, a new `SELECT *`, or a table that lost its partitioning. I fix the query, and add `require_partition_filter` and a `maximum_bytes_billed` limit so it cannot happen silently again.

### Q32. Your Dataproc job fails with "403 Permission denied" on a `gs://` path. What do you check?

**Answer:** The job uses the cluster's service account, so I check which account the cluster runs as and whether it has the needed role on that exact bucket, for example object viewer on the raw bucket or object admin on the curated bucket. I grant the narrow role on the bucket, not a broad project role. I also check the path itself, since a typo in the bucket name gives a similar error.

### Q33. The daily workflow failed at 3 AM. What do you do?

**Answer:** First I read the failure in Cloud Logging or the job's driver output, from the bottom up, to find the real error. I fix the cause, then re-run the workflow for that business date; the job processes one date and overwrites only that partition, so a re-run is safe. After it succeeds, the validation script runs, and I tell the downstream teams when the data is ready.

### Q34. How do you make sure the curated output is correct before anyone uses it?

**Answer:** I expose the curated Parquet as a BigQuery external table and run a validation script for that business date: the partition exists, row counts reconcile with the raw data, no duplicate or null keys, business rules hold, totals match the raw valid data within 0.01, and every expected store is present. The script records the results in a table and uses `ASSERT`, so any failure stops the script, and the data is held back until the team checks it.

### Q35. How do you prevent a query from scanning a whole multi-terabyte table by mistake?

**Answer:** I set `require_partition_filter = TRUE` on the table, so queries without a date filter are rejected. I set a `maximum_bytes_billed` limit on jobs, so an expensive query fails instead of running. And I check new queries with a dry run before scheduling them.

### Q36. How does Spark on Dataproc read from and write to BigQuery?

**Answer:** With the Spark-BigQuery connector, preinstalled on image 2.1 and later. Reading uses `spark.read.format("bigquery").option("table", ...)`, which streams only the needed columns and rows through the Storage Read API. Writing by default stages files in the GCS bucket given by `temporaryGcsBucket` and then runs one BigQuery load job; `writeMethod=direct` uses the Storage Write API instead.

### Q37. How do you keep the cost of a daily Spark pipeline on GCP low?

**Answer:** Use an ephemeral cluster per run, so nothing runs when idle; right-size the machine types using the Spark UI; add Spot secondary workers for cheap extra capacity; keep the cluster, buckets and BigQuery in one region; use lifecycle rules for old raw and temp files; and in BigQuery, use partitioned and clustered tables with no `SELECT *`.

### Q38. Some Spot secondary workers were reclaimed in the middle of your job. What happens?

**Answer:** The tasks running on them fail and Spark reruns them on other executors, so the job continues, just slower. No data is lost, because secondary workers store no HDFS data and the real data lives in GCS. If it happens often, I reduce the share of Spot workers or use non-preemptible ones for critical runs.

### Q39. Design a GCP pipeline that turns daily files from 300 stores into reports by 6 AM.

**Answer:** Stores drop their files into a GCS raw bucket, one `dt=` folder per day. Cloud Scheduler starts a Dataproc workflow template at night, which creates a cluster and runs a PySpark job: explicit schema, cleansing with quarantine, deduplication, broadcast joins with store and product data, aggregation to store-SKU-day, and partitioned Parquet with dynamic overwrite. A validation step then checks the output in BigQuery, and only validated data feeds the reports. Logging, alerts on failure, and one narrow service account complete it.

### Q40. When would you choose Dataflow or Databricks instead of Dataproc?

**Answer:** Dataflow, for new pipelines written in Apache Beam, especially ones that mix batch and streaming and need automatic scaling with no clusters. Databricks, for a lakehouse with Delta Lake, collaborative notebooks, or a platform that must run on several clouds. Dataproc is the natural choice when you already have Spark code and want full control on GCP at a low cost.

## Questions about your CV

### Q41. Walk me through the GCP architecture of your Fairway Stores pipeline.

**Answer:** Every night the client's store systems drop daily sales and inventory CSV files into our GCS raw bucket, one folder per business date. At about 2 AM, Cloud Scheduler triggers a Dataproc workflow template, which creates a cluster of 1 master and 4 workers and runs my PySpark job. The job cleanses, deduplicates and transforms the data and writes curated Parquet, partitioned by date, to the curated bucket. Then my BigQuery validation SQL checks the output through external tables, and the replenishment planning team and the reporting dashboards read it through BigQuery.

### Q42. How is the Dataproc cluster created and run in your project?

**Answer:** We do not keep a permanent cluster. A workflow template defines a managed cluster of 1 master and 4 workers plus the PySpark job, and Cloud Scheduler instantiates it every day at about 2 AM. The cluster is created, the job runs for about 30 minutes, and the cluster is deleted, so we pay only for the run, and every run starts from the same clean setup.

### Q43. How have you used BigQuery in your work?

**Answer:** At Intelligic, I run a dedicated validation script in BigQuery for every PySpark job, on the curated output exposed as external tables over the GCS Parquet, and the curated data is served to planning and reporting through BigQuery. In my optimization work I used partitioned and clustered reporting tables, no `SELECT *`, filters on the partition column, and pre-aggregated tables, so report queries scan much less data. During my internship, the ai-analytics-agent turned questions into BigQuery SQL and checked it with a dry run before running it.

### Q44. What did your validation scripts check, and what happened when a check failed?

**Answer:** Each script checks row-count reconciliation (raw equals curated input plus quarantined plus duplicates removed), no duplicate business keys, no nulls in key columns, business rules such as qty above zero and amount equal to qty times unit price within 0.01, the total amount between raw-valid and curated data, that every expected store has data, and that the date partition exists. A failed check stops the data from being used downstream until the team checks it. Once, it showed one store's sales doubled for a day because the store system had resent its file, and that led to our rule to keep the latest record per `sale_id`.

### Q45. How did your code changes reach production?

**Answer:** The code lives in Git. When a change is merged, Jenkins runs the tests and copies the job code to `gs://retail-code/`, and the workflow template points to that path, so the next scheduled run picks up the new version. Nobody copies files by hand, and every deployed version traces back to a commit.

---
⬅️ Previous: [Cheat sheet](08_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Databricks and Delta Lake](../08_Databricks_and_Delta_Lake/README.md)
