# End-to-End Pipeline on GCP

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Lesson 6 of 6** · **Study time:** about 25 minutes
>
> **You will learn:**
> - how GCS, Dataproc and BigQuery connect in a daily batch pipeline
> - what happens, step by step, during one scheduled run
> - how to set up access with one service account per pipeline
> - how code is deployed, and how the pipeline is monitored and kept cheap and reliable

## 1. The big picture, in plain words

The last five lessons covered the pieces one by one. Now let's put them together into one daily batch pipeline, the kind you built for Fairway Stores. The pattern is common on Google Cloud:

1. Source systems drop raw files into a **GCS raw bucket**, one folder per business date.
2. A **PySpark job on Dataproc** reads them, cleans and transforms them, and writes **partitioned Parquet** to a **GCS curated bucket**, with bad rows in a quarantine prefix.
3. **BigQuery** exposes the curated files as tables, and **validation SQL** checks them.
4. Only validated data reaches **reports and replenishment planning**.

> 💡 **Analogy:** The whole pipeline is a factory line. Raw material comes in at one end (raw bucket), gets cleaned and shaped (Dataproc), is inspected (BigQuery validation), and leaves as a packed product (curated, validated tables for planners).

## 2. The architecture

The diagram shows the data flow and the daily trigger.

```mermaid
flowchart LR
    A["Store systems"] -->|"daily CSV files"| B["GCS raw<br/>retail-raw-data"]
    S["Cloud Scheduler<br/>2 AM daily"] -->|"starts"| C["Dataproc<br/>PySpark job"]
    B --> C
    C -->|"partitioned Parquet"| D["GCS curated<br/>retail-curated-data"]
    C -->|"bad rows"| Q["Quarantine<br/>prefix"]
    D --> E["BigQuery<br/>external tables"]
    E --> F{"Validation SQL<br/>passed?"}
    F -->|"yes"| G["Reports and<br/>replenishment"]
    F -->|"no"| H["Hold data<br/>and alert"]
```

| Layer | Service | What it holds or does |
|---|---|---|
| Landing (bronze) | GCS `gs://retail-raw-data/` | Raw sales and inventory files, untouched, one `dt=` folder per day |
| Processing | Dataproc, PySpark | Read, cleanse, quarantine, deduplicate, join, aggregate, write |
| Curated (gold) | GCS `gs://retail-curated-data/` | Parquet partitioned by `sale_date`; quarantine prefix |
| Serving and checks | BigQuery | External tables over curated files; validation SQL; reporting tables |
| Orchestration | Cloud Scheduler, Dataproc workflow template | Daily trigger; create cluster, run steps, delete cluster |
| Code | GCS `gs://retail-code/` | The job file, copied there by the CI/CD pipeline |
| Operations | Cloud Logging, Cloud Monitoring | Logs, metrics and alerts |

The bronze and gold names come from the medallion architecture in [ETL, ELT and data transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md).

## 3. One daily run, step by step

The sequence diagram shows one scheduled run. In this common design, the validation runs as a second step of the same workflow template, after the Spark step succeeds.

```mermaid
sequenceDiagram
    participant CS as Cloud Scheduler
    participant WT as Workflow template
    participant DP as Dataproc cluster
    participant GCS as Cloud Storage
    participant BQ as BigQuery
    CS->>WT: Instantiate at 2 AM
    WT->>DP: Create retail-etl-cluster
    WT->>DP: Run step daily-sales
    DP->>GCS: Read raw files for the run date
    DP->>GCS: Write curated Parquet and quarantine rows
    WT->>DP: Run step validate after daily-sales
    DP->>BQ: Run the validation script
    BQ-->>DP: All checks passed
    WT->>DP: Delete the cluster
    Note over BQ: Reports and planners read the validated data
```

1. **Trigger:** at 2 AM, Cloud Scheduler calls the Dataproc API to instantiate the workflow template.
2. **Create:** the template creates a fresh cluster from a pinned image version.
3. **Process:** the PySpark step reads the run date's raw folders with an explicit schema, quarantines bad rows, deduplicates, joins master data, aggregates to store × SKU × day, and writes Parquet with dynamic partition overwrite, so only that date is replaced.
4. **Validate:** the next step runs the BigQuery validation script; a failed `ASSERT` fails the step, and the data is held back (see [BigQuery SQL, validation and connectors](05_BigQuery_SQL_Validation_And_Connectors.md)).
5. **Clean up:** the template deletes the cluster, whether the steps succeeded or failed.
6. **Serve:** reports and planning read the validated data through BigQuery.

> 📌 **Remember:** Scheduler → workflow template → create cluster → Spark step → validation step → delete cluster. Data lives in GCS and BigQuery, never on the cluster, so deleting it loses nothing.

## 4. Access: one service account per pipeline

Every pipeline should run as its own **service account**, an identity for programs (see [Cloud and GCP basics](01_Cloud_And_GCP_Basics.md)), with only the roles it needs. For a daily sales pipeline running as `daily-sales-sa`:

| Needs to | Role | Granted on |
|---|---|---|
| Run as a Dataproc cluster's VMs | `roles/dataproc.worker` | The project |
| Read raw files and the job code | `roles/storage.objectViewer` | `retail-raw-data`, `retail-code` |
| Write and replace curated files and temp files | `roles/storage.objectAdmin` | `retail-curated-data`, `retail-temp` |
| Run BigQuery queries | `roles/bigquery.jobUser` | The project |
| Read curated and raw tables | `roles/bigquery.dataViewer` | Datasets `curated`, `raw` |
| Write check results | `roles/bigquery.dataEditor` | Dataset `validation` |

The identity that Cloud Scheduler uses also needs permission to instantiate the workflow template. Nothing here can delete raw files, touch other pipelines' buckets, or change IAM. That is **least privilege**: if the job or its code is ever misused, the damage stays small.

## 5. Deployment: from Git to `gs://retail-code/`

The job's code lives in **Git**. When a change is merged, a **Jenkins** CI/CD pipeline runs the unit tests, then copies the job file to `gs://retail-code/jobs/daily_sales_job.py`. The workflow template always points to that path, so the next scheduled run uses the new code. Nobody copies files by hand, and every deployed version can be traced back to a commit. The Jenkins pipeline itself is covered in [CI/CD and Jenkins](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/02_CI_CD_And_Jenkins.md).

## 6. Monitoring and alerting

A pipeline that runs at 2 AM must tell the team when something goes wrong, before the planners notice.

- **Cloud Logging** collects the driver output, Spark and YARN logs, and your job's own log lines (for example, counts of raw, quarantined and clean rows). Logs survive after the cluster is deleted.
- **Cloud Monitoring** turns metrics and logs into **alerting policies**: for example, alert when a Dataproc job or workflow fails, or when an error-level log line appears for the pipeline. Alerts go to channels such as email or a team chat.
- **Data checks** raise their own alarms: a failed validation script, a missing date partition, or a run that has not finished by the agreed time.

> 🎯 **Interview tip:** When asked "How do you know your pipeline failed?", give three layers: "The workflow or job fails and Cloud Monitoring alerts us; the validation script fails with an ASSERT and holds the data back; and we watch the logged row counts, so a sudden drop is noticed even when nothing crashes."

## 7. Cost and reliability tips

| Goal | Practice |
|---|---|
| **Low cost** | Ephemeral cluster per run; buckets, cluster and datasets in one region; lifecycle rules for old raw files and temp files; partitioned, clustered reporting tables; no `SELECT *` |
| **Safe re-runs** | One business date per run; dynamic partition overwrite; keep the latest record per key, so a re-run or backfill never duplicates data |
| **No silent errors** | Explicit schemas; quarantine with reasons; validation gate before serving |
| **Repeatable runs** | Pinned image version; code deployed only by CI/CD; the same template every day |
| **Fast recovery** | Clear logs with row counts; alerts on failure; re-run the failed date with its `--run-date` |

> ⚠️ **Common mistake:** Letting downstream reports read the curated folder while the job is still writing it. Readers may see half a day. Serve data only after the job and the validation have both finished, for example by having reports read a table that is refreshed after validation passes.

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Built an automated PySpark batch pipeline for the client Fairway Stores that reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets, processes it on Google Cloud Dataproc … and writes curated, partitioned outputs back to GCS for downstream replenishment planning and reporting." and "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery…"

This lesson is the architecture behind those two lines. Your own version, with its sizes, run time and the stories behind it, is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- The daily pattern is GCS raw → Dataproc PySpark → GCS curated Parquet → BigQuery validation → reports and replenishment.
- Cloud Scheduler instantiates a workflow template that creates a cluster, runs the Spark step and the validation step, and deletes the cluster.
- Each run processes one business date and overwrites only that date, so re-runs are safe.
- One service account per pipeline, with narrow roles on exactly the buckets and datasets it uses.
- Jenkins deploys tested code from Git to `gs://retail-code/`; the template always points there.
- Cloud Logging and Cloud Monitoring alert on failures; validation holds back bad data.
- Ephemeral clusters, one region, lifecycle rules and partitioned tables keep costs low.

## Check yourself

**1. List the steps of one daily run, from the trigger to the reports.**

<details>
<summary>Show answer</summary>

Cloud Scheduler instantiates the workflow template; the template creates the cluster; the PySpark step reads the raw files, cleans and aggregates them, and writes curated Parquet and quarantine rows; the validation step runs the BigQuery checks; the cluster is deleted; reports and planning read the validated data.

</details>

**2. Why does the pipeline's service account get `storage.objectAdmin` on the curated bucket but only `storage.objectViewer` on the raw bucket?**

<details>
<summary>Show answer</summary>

The job must create and replace files in the curated bucket (dynamic partition overwrite deletes the old files of a date), but it should only read raw files. Read-only access protects the original raw data from accidental changes.

</details>

**3. The validation step fails at 2:40 AM. What happens to the data and to the cluster?**

<details>
<summary>Show answer</summary>

The data is held back: downstream teams do not use that day until the team checks the failure. The workflow template still deletes the cluster, and an alert tells the team which check failed.

</details>

**4. How does a code change reach the 2 AM run?**

<details>
<summary>Show answer</summary>

The change is merged in Git, Jenkins runs the tests and copies the job file to `gs://retail-code/jobs/daily_sales_job.py`, and the workflow template, which points to that path, uses the new code at the next run.

</details>

**5. Name three ways this design keeps costs low.**

<details>
<summary>Show answer</summary>

Any three of: an ephemeral cluster that exists only during the run; storage, compute and BigQuery in the same region (no egress); lifecycle rules for old raw and temp files; partitioned and clustered reporting tables that scan less data.

</details>

---
⬅️ Previous: [BigQuery SQL, validation and connectors](05_BigQuery_SQL_Validation_And_Connectors.md) · 🏠 [Group home](README.md) · ➡️ Next: [Hands-on practice](07_Hands_On_Practice.md)
