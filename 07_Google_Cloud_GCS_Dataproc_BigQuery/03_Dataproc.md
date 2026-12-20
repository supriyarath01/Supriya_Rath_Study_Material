# Dataproc

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Lesson 3 of 6** · **Study time:** about 45 minutes
>
> **You will learn:**
> - what Dataproc is, and the parts of a Dataproc cluster
> - image versions, optional components, initialization actions and autoscaling
> - ephemeral vs long-running clusters, and Dataproc Serverless
> - how to create a cluster, submit a PySpark job, and find its output, logs and Spark UI
> - how workflow templates and Cloud Scheduler run a daily job, and how to keep costs low

## 1. The big picture, in plain words

**Dataproc** is Google Cloud's managed service for running Apache Spark and Hadoop. You ask for a cluster of a certain size, and within a couple of minutes Google gives you virtual machines with Spark, YARN and the Cloud Storage connector already installed and configured. You submit your PySpark job, and when you are done, you delete the cluster and stop paying.

Without Dataproc, you would have to install and tune Spark and Hadoop on each machine yourself, and keep them patched. Dataproc does that work, so you can focus on the job.

> 💡 **Analogy:** Dataproc is like renting a ready-made kitchen with cooks by the hour, then returning it. You choose how big the kitchen is and how many cooks you need; you do not build the kitchen.

> 📌 **Remember:** Google's documentation now calls Dataproc **Managed Service for Apache Spark**, a name that also covers the serverless option. The commands are still `gcloud dataproc ...`, the API is still the Dataproc API, and most people still say "Dataproc". Use the name on your CV, and know the new one if an interviewer mentions it.

## 2. The parts of a Dataproc cluster

A Dataproc cluster is a set of **Compute Engine** virtual machines (VMs) with three roles. The diagram shows them.

```mermaid
flowchart TD
    M["Master node<br/>YARN ResourceManager,<br/>HDFS NameNode, Spark driver"]
    subgraph PW["Primary workers"]
        W1["Worker 1<br/>executors and HDFS data"]
        W2["Worker 2<br/>executors and HDFS data"]
    end
    subgraph SW["Secondary workers, optional"]
        S1["Spot or preemptible VM<br/>executors only"]
    end
    M --> W1
    M --> W2
    M --> S1
```

| Role | What it does | Notes |
|---|---|---|
| **Master node** | Runs the cluster managers (YARN ResourceManager, HDFS NameNode); by default your Spark driver runs here | Usually 1; 3 for a **high-availability** cluster |
| **Primary workers** | Run executors and store HDFS data | Normal VMs; a standard cluster has at least 2 |
| **Secondary workers** | Run executors only; store no HDFS data | Optional. By default **preemptible** VMs; you can choose **Spot** or non-preemptible |

**Preemptible** and **Spot VMs** are much cheaper, but Google can take them back at any moment. That is why secondary workers hold no HDFS data, and why Google advises keeping them below half of all workers. Spark simply reruns the tasks of a lost worker. A **single-node cluster** (one VM that is both master and worker) is handy for testing.

**Machine types** set the size of each VM, for example `n2-standard-8` (8 vCPUs and 32 GB of memory) or `n2-highmem-8` (8 vCPUs and more memory). Each VM also gets a boot disk, and you can add **local SSDs** to speed up shuffles and spills.

> ⚠️ **Common mistake:** Saying "Dataproc reads data from HDFS". In modern GCP pipelines, the data lives in GCS, not in the cluster's HDFS. That is what makes it safe to delete the cluster after each run: nothing important is stored on it.

## 3. Image versions, components and initialization actions

The **image version** decides the software on every node, including the Spark version. For example, image **2.2** ships Spark 3.5 with Python 3.11, and image **3.0** ships Spark 4 with Python 3.12. You choose it with `--image-version=2.2-debian12`. Pin the image version in production, so the Spark version never changes by surprise.

**Optional components** add extra software at creation time, such as `JUPYTER` for notebooks: `--optional-components=JUPYTER`.

**Initialization actions** are your own scripts that run on every node while the cluster is created, for example to install a Python library: `--initialization-actions=gs://retail-code/init/install_libs.sh`. They slow down cluster creation a little, so keep them short. For many libraries, a custom image is faster.

**Component Gateway** (`--enable-component-gateway`) gives you secure links to the cluster's web interfaces, including the Spark History Server and the YARN ResourceManager, from the cluster's **Web Interfaces** tab in the console.

## 4. Autoscaling policies

An **autoscaling policy** lets Dataproc add or remove workers based on YARN's pending work. You write it in YAML (syntax only):

```yaml
workerConfig:
  minInstances: 2
  maxInstances: 10
secondaryWorkerConfig:
  maxInstances: 20
basicAlgorithm:
  cooldownPeriod: 2m
  yarnConfig:
    scaleUpFactor: 1.0
    scaleDownFactor: 1.0
    gracefulDecommissionTimeout: 1h
```

You import it with `gcloud dataproc autoscaling-policies import retail-policy --source=policy.yaml --region=us-central1`, and attach it with `--autoscaling-policy=retail-policy` when you create a cluster. **Graceful decommission** lets a worker finish its running work before it is removed. Autoscaling helps most on long-running clusters with changing load; a short job-scoped cluster is usually sized correctly from the start instead.

## 5. Ephemeral vs long-running clusters, and Dataproc Serverless

| | Ephemeral (job-scoped) cluster | Long-running cluster |
|---|---|---|
| Lifetime | Created for one run, deleted after it | Always on, shared by many jobs |
| Cost | Pay only while the job runs | Pay all the time, even when idle |
| Environment | Fresh and identical every run | Can drift; shared libraries and settings |
| Startup | Adds a minute or two per run | No wait |
| Good for | Scheduled batch pipelines | Interactive work, notebooks, many small jobs |

Your daily pipeline uses ephemeral clusters: a workflow template creates the cluster, runs the job, and deletes the cluster. A long-running cluster can still protect you from idle costs with **scheduled deletion**: `--max-idle=30m` deletes it after 30 idle minutes.

**Dataproc Serverless for Spark** goes further: you submit a **batch** and never create a cluster at all. Google sizes and scales the compute and bills for what the batch uses (syntax only):

```bash
gcloud dataproc batches submit pyspark gs://retail-code/jobs/daily_sales_job.py \
    --region=us-central1 \
    --version=2.2 \
    -- --run-date=2025-03-01
```

Serverless is simplest for jobs that run now and then; clusters give more control over machine types and settings. (Google later renamed the serverless option "Google Cloud Serverless for Apache Spark", and now groups it under Managed Service for Apache Spark.)

## 6. Creating a cluster and submitting a PySpark job

Here is a cluster creation command. The machine types are examples; choose them from your data size and the Spark UI (syntax only):

```bash
gcloud dataproc clusters create retail-etl-cluster \
    --region=us-central1 \
    --image-version=2.2-debian12 \
    --master-machine-type=n2-standard-4 \
    --num-workers=4 \
    --worker-machine-type=n2-standard-8 \
    --enable-component-gateway \
    --max-idle=30m \
    --service-account=daily-sales-sa@retail-project.iam.gserviceaccount.com
```

Then you submit the job. Arguments **for your script** go after a lone `--`; everything before it is for `gcloud`:

```bash
gcloud dataproc jobs submit pyspark gs://retail-code/jobs/daily_sales_job.py \
    --cluster=retail-etl-cluster \
    --region=us-central1 \
    --py-files=gs://retail-code/jobs/helpers.zip \
    --properties=spark.sql.shuffle.partitions=200,spark.sql.sources.partitionOverwriteMode=dynamic \
    -- --run-date=2025-03-01
```

- **`--py-files`** ships extra Python modules (a `.zip` or `.py` files) to the driver and the executors.
- **`--properties`** sets Spark settings for this job, like `--conf` in `spark-submit`.
- **`-- --run-date=2025-03-01`** passes `--run-date` to your script, which reads it with `argparse` (see [Files, errors, logging and modules](../02_Python_for_Data_Engineering/03_Files_Errors_Logging_And_Modules.md)).

**Example output (trimmed; yours will differ):**

```text
Job [8f3c2a1b9d] submitted.
Waiting for job output...
... your driver output and Spark log lines ...
Job [8f3c2a1b9d] finished successfully.
done: true
driverOutputResourceUri: gs://<staging-bucket>/google-cloud-dataproc-metainfo/.../driveroutput
```

## 7. Driver output, logs and the Spark UI

- **Driver output:** Dataproc saves everything the driver prints in the cluster's staging bucket (the `driverOutputResourceUri` above). You can read it on the job's page in the console, or stream it again with `gcloud dataproc jobs wait 8f3c2a1b9d --region=us-central1`.
- **Cloud Logging:** job, driver and YARN container logs also go to Cloud Logging, where you can search them by cluster, job ID and time, and keep them after the cluster is deleted.
- **Spark UI:** with Component Gateway on, open the **Spark History Server** from the cluster's Web Interfaces tab to see jobs, stages and tasks (see [Performance tuning and troubleshooting](../06_Apache_Spark_and_PySpark/07_Performance_Tuning_And_Troubleshooting.md)). An ephemeral cluster takes its History Server with it when it is deleted; teams that need history afterwards write Spark event logs to GCS and read them from a small, long-lived **Persistent History Server** cluster.

> 🎯 **Interview tip:** If asked "How do you debug a failed Dataproc job?", say: "I open the job in the console or Cloud Logging and read the driver output from the bottom up for the real error. For performance problems I use the Spark UI through Component Gateway, comparing the slowest stage's median and maximum task times."

## 8. Workflow templates

A **workflow template** is a saved, reusable definition of a workflow: which cluster to use, and which jobs to run in which order. When you **instantiate** (run) a template with a **managed cluster**, Dataproc creates the cluster, runs the jobs in dependency order, and deletes the cluster at the end, even if a job fails. The diagram shows one run.

```mermaid
flowchart LR
    A["Instantiate<br/>daily-sales-workflow"] --> B["Create managed cluster<br/>retail-etl-cluster"]
    B --> C["Run job steps<br/>in dependency order"]
    C --> D["Delete the cluster"]
    D --> E["Workflow done<br/>success or failure"]
```

You can build a template with `gcloud` commands (syntax only):

```bash
gcloud dataproc workflow-templates create daily-sales-workflow --region=us-central1

gcloud dataproc workflow-templates set-managed-cluster daily-sales-workflow \
    --region=us-central1 \
    --cluster-name=retail-etl-cluster \
    --image-version=2.2-debian12 \
    --num-workers=4

gcloud dataproc workflow-templates add-job pyspark gs://retail-code/jobs/daily_sales_job.py \
    --workflow-template=daily-sales-workflow \
    --region=us-central1 \
    --step-id=daily-sales

gcloud dataproc workflow-templates instantiate daily-sales-workflow --region=us-central1
```

Each job in a template has a **step ID**; a second job can wait for the first with `--start-after=daily-sales`. A template can also declare **parameters**, such as a run date, which you pass at run time with `--parameters=RUN_DATE=2025-03-01`. Parameters are defined in the template's YAML file, which you load with `gcloud dataproc workflow-templates import`.

## 9. Scheduling: Cloud Scheduler (and Cloud Composer)

**Cloud Scheduler** is Google's managed cron service. To run the template every day at 2 AM, a Scheduler job calls the Dataproc API's `instantiate` endpoint with an OAuth token of a service account that may instantiate the template (syntax only):

```bash
gcloud scheduler jobs create http daily-sales-trigger \
    --location=us-central1 \
    --schedule="0 2 * * *" \
    --time-zone="Asia/Kolkata" \
    --uri="https://dataproc.googleapis.com/v1/projects/retail-project/regions/us-central1/workflowTemplates/daily-sales-workflow:instantiate?alt=json" \
    --http-method=POST \
    --message-body="{}" \
    --oauth-service-account-email=daily-sales-sa@retail-project.iam.gserviceaccount.com
```

The **cron expression** `0 2 * * *` means minute 0, hour 2, every day. A common pattern is that the job processes "yesterday" when no `--run-date` is given, so the scheduled run needs no arguments, while re-runs and backfills pass a date explicitly.

**Cloud Composer** (managed Apache Airflow) is the alternative when a workflow has many steps across services, with dependencies, retries, backfills and date parameters handled by the orchestrator. For one daily Spark job plus validation, Cloud Scheduler with a workflow template is simpler and cheaper.

## 10. Cost tips

- **Ephemeral clusters:** pay only while the job runs; add `--max-idle` to any cluster that might be forgotten.
- **Right-size:** pick machine types from the Spark UI (spill, memory use, idle cores), not by guessing.
- **Secondary workers on Spot VMs** for cheap extra compute, kept below half of all workers.
- **Same region** for the cluster, the buckets and BigQuery, so no network egress charges.
- **Billing basics:** Compute Engine VMs and disks plus a small Dataproc fee per vCPU-hour, billed per second.
- **Serverless** for occasional jobs, so no cluster sits idle.

## 11. Common Dataproc problems

| Problem | Typical cause | Fix |
|---|---|---|
| `403 Permission denied` on a `gs://` path or a BigQuery table | The cluster's service account lacks a role | Grant the narrow role it needs, such as read on the raw bucket |
| Cluster creation fails with a quota error | The project has too few vCPUs or IP addresses left in the region | Request more quota, use smaller machines, or delete idle clusters |
| Cluster creation fails or hangs | An initialization action failed | Read the init action's log in the staging bucket; keep init scripts simple |
| Tasks fail and re-run, then the job slows down | Spot or preemptible secondary workers were taken back | Keep secondary workers below half of all workers, or use non-preemptible ones for critical jobs |
| The job runs but is slow | Skew, spill, small files, or a lost broadcast | Read the Spark UI; see the tuning lesson |

## 12. Dataproc vs Dataflow vs Databricks

| | Dataproc | Dataflow | Databricks |
|---|---|---|---|
| What runs | Spark and Hadoop on clusters you size | Apache Beam pipelines, serverless | Spark on Databricks Runtime, with Delta Lake |
| Best at | Existing Spark code, full control, ephemeral jobs | Unified batch and streaming with automatic scaling | Lakehouse, notebooks and collaboration, Delta Lake |
| Management effort | Choose cluster size and image | Very low: no clusters | Managed workspace; you choose compute or serverless |
| Where | Google Cloud only | Google Cloud only | AWS, Azure and Google Cloud |

A fuller comparison, including BigQuery, is in [Databricks vs Dataproc, and practice](../08_Databricks_and_Delta_Lake/04_Databricks_vs_Dataproc_And_Practice.md).

## 13. Where this shows up on your CV

> 🧾 **On your CV:** Your pipeline "processes it on Google Cloud Dataproc with cleansing, deduplication, and business-rule transformations".

In your Fairway Stores project, Cloud Scheduler triggers a Dataproc workflow template every day at about 2 AM. The template creates a cluster of 1 master and 4 workers, runs your PySpark job from `gs://retail-code/jobs/daily_sales_job.py`, and deletes the cluster afterwards; one run takes about 30 minutes. Because the data lives in GCS, nothing is lost when the cluster goes away, and each run starts from a clean, identical environment. The full story is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- Dataproc is managed Spark and Hadoop on Compute Engine VMs; Google's docs now call it Managed Service for Apache Spark, but the commands are still `gcloud dataproc`.
- A cluster has a master node, primary workers (executors and HDFS) and optional secondary workers (cheap preemptible or Spot VMs, executors only).
- The image version decides the Spark version (2.2 → Spark 3.5, 3.0 → Spark 4); pin it in production.
- Optional components, initialization actions and Component Gateway customize a cluster; autoscaling policies suit long-running clusters.
- Ephemeral clusters are created per run and deleted after it; Dataproc Serverless runs batches with no cluster at all.
- `gcloud dataproc jobs submit pyspark` takes `--py-files`, `--properties`, and script arguments after `--`.
- A workflow template with a managed cluster creates the cluster, runs the jobs and deletes the cluster; Cloud Scheduler triggers it on a cron schedule.

## Check yourself

**1. What is the difference between primary and secondary workers?**

<details>
<summary>Show answer</summary>

Primary workers run executors and store HDFS data. Secondary workers only run executors and store no HDFS data, which is why they can be cheap preemptible or Spot VMs that Google may take back at any time.

</details>

**2. Why is it safe to delete the cluster after every run of your pipeline?**

<details>
<summary>Show answer</summary>

All input and output data lives in GCS, and logs go to Cloud Logging, so nothing important is stored on the cluster. Each run gets a fresh cluster from the workflow template, and you pay only while the job runs.

</details>

**3. In `gcloud dataproc jobs submit pyspark job.py --cluster=c --region=r -- --run-date=2025-03-01`, what does the lone `--` do?**

<details>
<summary>Show answer</summary>

It separates `gcloud`'s own flags from the arguments for your script. Everything after it, here `--run-date=2025-03-01`, is passed to the PySpark script.

</details>

**4. What happens when you instantiate a workflow template that has a managed cluster?**

<details>
<summary>Show answer</summary>

Dataproc creates the cluster, runs the template's jobs in dependency order, and deletes the cluster when the jobs finish, whether they succeed or fail.

</details>

**5. How do you make your job run every day at 2 AM, and what is the alternative for complex workflows?**

<details>
<summary>Show answer</summary>

Create a Cloud Scheduler job with the cron expression `0 2 * * *` that calls the Dataproc API to instantiate the workflow template, authenticated as a service account. For many steps across services, with retries and backfills, Cloud Composer (managed Airflow) is the alternative.

</details>

---
⬅️ Previous: [Cloud Storage (GCS)](02_Cloud_Storage_GCS.md) · 🏠 [Group home](README.md) · ➡️ Next: [BigQuery fundamentals](04_BigQuery_Fundamentals.md)
