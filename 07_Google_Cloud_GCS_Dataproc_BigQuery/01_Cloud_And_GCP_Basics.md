# Cloud and GCP Basics

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Lesson 1 of 6** · **Study time:** about 30 minutes
>
> **You will learn:**
> - what cloud computing is, and the difference between IaaS, PaaS, SaaS and serverless
> - how Google Cloud is organized: regions and zones, and organization, folders, projects and resources
> - how billing, labels and IAM work, and why pipelines run as service accounts
> - the tools you use (Console, Cloud Shell, `gcloud`, `gsutil`, `bq`) and the map of GCP data services

## 1. The big picture, in plain words

A company can run its data platform in two ways. It can **buy** servers, put them in its own building, and pay people to maintain them. Or it can **rent** computers, storage and ready-made services from a provider over the internet, and pay only for what it uses. The second way is **cloud computing**.

**Google Cloud Platform (GCP)**, or simply Google Cloud, is Google's cloud. Your CV names three of its services: **Cloud Storage (GCS)** to keep files, **Dataproc** to run Spark, and **BigQuery** to store and query data with SQL. This lesson gives you the background that every GCP interview question builds on.

> 💡 **Analogy:** Owning servers is like buying a house: a big payment up front, and every repair is your job. The cloud is like renting a flat: you pay monthly, the owner fixes the plumbing, and you can move to a bigger flat next month if you need more space.

Why companies move to the cloud:

- **No up-front cost:** pay per hour, per GB or per query.
- **Elastic:** get 100 machines for 30 minutes, then give them back.
- **Managed services:** Google runs the hardware, security patches and upgrades.
- **Global:** data centers in many countries.

## 2. IaaS, PaaS, SaaS and serverless

Cloud services differ in how much the provider manages for you.

| Model | You manage | Provider manages | GCP example |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | Operating system, software, data | Hardware, network, data center | Compute Engine (virtual machines) |
| **PaaS** (Platform as a Service) | Your code and data | Also the operating system and software | Dataproc (ready Spark clusters), Cloud SQL |
| **SaaS** (Software as a Service) | Only how you use it | Everything | Google Workspace (Gmail, Docs) |

**Serverless** goes one step further than PaaS: you never see or size any machines. You send work, Google runs it on whatever capacity it needs, and you pay per use. BigQuery is serverless: you run a query and pay for the data it reads. Dataproc Serverless for Spark is the serverless way to run Spark (see [Dataproc](03_Dataproc.md)).

> 💡 **Analogy:** IaaS is renting an empty kitchen: you bring the cooks and the recipes. PaaS is renting a ready-made kitchen with cooks by the hour, which is what Dataproc gives you. Serverless is ordering food delivery: you pay per dish and never see the kitchen. SaaS is eating at a restaurant.

## 3. Regions and zones

Google's data centers are grouped by location:

- A **region** is a geographic area, such as `us-central1` (Iowa, USA) or `asia-south1` (Mumbai).
- A **zone** is an isolated location inside a region, with its own power and network, such as `us-central1-a` or `us-central1-b`.
- A **multi-region** is a large area made of several regions, such as `US` or `EU`. GCS and BigQuery can store data in a multi-region.

Why it matters:

- **Speed:** keep the data and the compute in the same region; reading across regions is slower.
- **Cost:** moving data out of a region (**network egress**) costs money.
- **Reliability:** spreading resources over zones survives the failure of one zone.
- **Rules:** some data must stay in a certain country.

In this material, the Dataproc cluster runs in region `us-central1`, close to its buckets.

> ⚠️ **Common mistake:** Putting the Spark cluster in one region and the buckets or BigQuery datasets in another. Every job then pays for cross-region traffic and runs slower. Keep compute and data together.

## 4. How Google Cloud is organized: the resource hierarchy

Everything in GCP sits in a tree called the **resource hierarchy**:

```mermaid
flowchart TD
    O["Organization<br/>the company"] --> F1["Folder<br/>Data platform"]
    O --> F2["Folder<br/>Finance"]
    F1 --> P1["Project<br/>retail-project"]
    F1 --> P2["Project<br/>retail-dev"]
    P1 --> R1["Bucket<br/>retail-raw-data"]
    P1 --> R2["Dataproc cluster<br/>retail-etl-cluster"]
    P1 --> R3["BigQuery dataset<br/>curated"]
```

- **Organization:** the top node, usually the company's domain.
- **Folders:** optional groups, for example one per department or environment.
- **Project:** the main container. Every resource belongs to exactly one project. A project has its own billing, its own enabled APIs and its own access rules. It has a human-readable name and a **project ID** that is unique worldwide and can never change, such as `retail-project`.
- **Resources:** the actual things you create: buckets, clusters, datasets, service accounts.

Access rules and policies set on a higher level are **inherited** by everything below it. If someone can view everything in a folder, they can view every project inside it.

Many teams use separate projects per environment, for example one for development and one for production, so a mistake in development can never touch production data.

## 5. Billing and labels

A **billing account** pays for one or more projects. Billing is usage-based: Dataproc and its VMs per second of running time, GCS per GB stored per month plus operations, BigQuery per data scanned or per reserved capacity. **Budgets and alerts** email you when spending passes a threshold you set.

**Labels** are key-value tags you attach to resources, such as `team=data-eng`, `pipeline=daily-sales` or `env=prod`. Billing reports can then be grouped by label, so you can answer "how much does the daily sales pipeline cost?".

## 6. IAM: who can do what

**Identity and Access Management (IAM)** decides **who** can do **what** on **which resource**.

- **Who** is a **principal**: a Google account (a person), a Google group, or a **service account** (an identity for a program).
- **What** is a **role**: a named set of **permissions**, such as `storage.objects.get` (read an object).
- **Which resource**: a role is granted on an organization, folder, project or single resource, and it is inherited downward.

There are three kinds of roles:

| Kind | Examples | Use it? |
|---|---|---|
| **Basic** | Owner, Editor, Viewer | Rarely: far too broad for production |
| **Predefined** | `roles/storage.objectViewer`, `roles/bigquery.dataEditor`, `roles/dataproc.worker` | Usually: made by Google for one service and task |
| **Custom** | A role you build from chosen permissions | When no predefined role is narrow enough |

The guiding rule is **least privilege**: give each principal only the permissions it needs, on only the resources it needs. A pipeline that reads raw files needs read access to the raw bucket, not admin access to every bucket.

> 💡 **Analogy:** IAM works like access cards in an office building. Each card (principal) opens only the doors (resources) that its role allows. A visitor's card opens the lobby; it does not open the server room.

### Service accounts for pipelines

A **service account** is an identity for a program, not a person. Its email looks like `daily-sales-sa@retail-project.iam.gserviceaccount.com`. Pipelines should always run as a service account:

- The Dataproc cluster's VMs run as a service account, and Spark uses its permissions to read and write GCS and BigQuery.
- Each pipeline gets its own service account with only the roles it needs, for example reading raw data, writing curated data, and running BigQuery jobs.
- No passwords or key files sit in the code. The code finds the credentials of the machine it runs on automatically. This is called **Application Default Credentials** (see [Python with BigQuery and GCS](../02_Python_for_Data_Engineering/06_Python_With_BigQuery_And_GCS.md)).

Creating a service account and granting it a role looks like this (syntax only):

```bash
gcloud iam service-accounts create daily-sales-sa --display-name="Daily sales pipeline"

gcloud projects add-iam-policy-binding retail-project \
    --member="serviceAccount:daily-sales-sa@retail-project.iam.gserviceaccount.com" \
    --role="roles/bigquery.jobUser"
```

> ⚠️ **Common mistake:** Downloading a service account key file and committing it to Git. Anyone who finds the file can act as your pipeline. Attach the service account to the cluster or VM instead, and never store keys in code.

## 7. The tools: Console, Cloud Shell, `gcloud`, `gsutil` and `bq`

| Tool | What it is | Typical use |
|---|---|---|
| **Google Cloud console** | The web interface | Look around, check jobs, view logs, quick fixes |
| **Cloud Shell** | A free terminal in the browser, with the CLIs preinstalled | Run commands without installing anything |
| **`gcloud`** | The main command-line tool for almost every service | Create clusters, submit jobs, manage IAM, copy files (`gcloud storage`) |
| **`gsutil`** | The older command-line tool for Cloud Storage | Still common in scripts; `gcloud storage` is the newer replacement |
| **`bq`** | The command-line tool for BigQuery | Load data, run queries, manage datasets |

First steps on a new machine (the output shows the active settings):

```bash
gcloud auth login
gcloud config set project retail-project
gcloud config list
```

**Example output (yours may look slightly different):**

```text
[core]
account = you@example.com
disable_usage_reporting = True
project = retail-project

Your active configuration is: [default]
```

For Python programs, Google's client libraries do the same jobs from code; they are covered in [Python with BigQuery and GCS](../02_Python_for_Data_Engineering/06_Python_With_BigQuery_And_GCS.md).

## 8. The map of GCP data services

These are the data services you should be able to name and place. The three on your CV are in bold.

| Service | What it does | In one line |
|---|---|---|
| **Cloud Storage (GCS)** | Object storage for any files | The data lake: raw and curated files |
| **Dataproc** | Managed Spark and Hadoop clusters | Runs your PySpark jobs |
| **BigQuery** | Serverless data warehouse with SQL | Stores, validates and serves data |
| Pub/Sub | Messaging for events | Takes in streaming events at scale |
| Dataflow | Serverless Apache Beam pipelines | Batch and streaming processing without clusters |
| Cloud Composer | Managed Apache Airflow | Orchestrates complex multi-step workflows |
| Cloud Scheduler | A managed cron service | Starts jobs at fixed times |
| Cloud Logging and Cloud Monitoring | Logs, metrics, dashboards and alerts | Watch pipelines and alert on failures |

The diagram shows how these services usually fit together.

```mermaid
flowchart LR
    PS["Pub/Sub<br/>event messages"] --> DF["Dataflow<br/>stream processing"]
    SRC["Store systems<br/>daily files"] --> GCS["Cloud Storage<br/>raw and curated files"]
    SCH["Cloud Scheduler<br/>daily trigger"] --> DP["Dataproc<br/>PySpark jobs"]
    GCS --> DP
    DP --> GCS
    GCS --> BQ["BigQuery<br/>validation and reports"]
    DF --> BQ
    LOG["Cloud Logging<br/>and Monitoring"]
```

Your batch pipeline uses the middle path: files land in GCS, Dataproc processes them, curated files go back to GCS, and BigQuery reads them. The top path (Pub/Sub and Dataflow) is Google's managed option for streaming; your streaming work uses Kafka and Spark instead (see [Apache Kafka fundamentals](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/02_Apache_Kafka_Fundamentals.md)).

> 🎯 **Interview tip:** If asked "Which GCP services have you used?", name them with their role in one breath: "GCS as the data lake for raw and curated files, Dataproc to run my PySpark jobs, and BigQuery to validate the output and serve it to reporting. Cloud Scheduler triggers the daily run."

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Google Cloud (GCP), Dataproc, Cloud Storage (GCS), BigQuery" in your skills, and "batch and real-time ETL pipelines using PySpark, Kafka, and SQL on Google Cloud (Dataproc, GCS, BigQuery)" in your summary.

In your Fairway Stores project, everything lives in a GCP project (called `retail-project` in this material). The raw and curated data sit in GCS buckets, a Dataproc workflow template creates a short-lived cluster for each daily run, and BigQuery reads the curated output for validation and reporting. The pipeline runs as a service account with only the roles it needs. The next lessons cover each service in depth, and [End-to-end pipeline on GCP](06_End_To_End_Pipeline_On_GCP.md) puts them together.

## Quick recap

- Cloud computing means renting compute, storage and services over the internet and paying for what you use.
- IaaS gives you machines, PaaS gives you a ready platform (Dataproc), SaaS gives you finished software, and serverless hides machines entirely (BigQuery).
- A region is a geographic area; a zone is an isolated location inside it; keep compute and data in the same region.
- The hierarchy is organization → folders → projects → resources; policies are inherited downward.
- Labels tag resources for cost reports; budgets alert you on spending.
- IAM grants roles (basic, predefined, custom) to principals on resources; follow least privilege.
- Pipelines run as service accounts with narrow roles, never with key files in code.
- `gcloud` manages most services, `gsutil` and `gcloud storage` handle GCS, and `bq` handles BigQuery.

## Check yourself

**1. Is Dataproc IaaS, PaaS or serverless? And BigQuery?**

<details>
<summary>Show answer</summary>

Dataproc is PaaS: Google gives you a ready Spark cluster, but you still choose its size and pay while it runs. BigQuery is serverless: you never see or size machines, you just run queries and pay per use.

</details>

**2. What is the difference between a region and a zone?**

<details>
<summary>Show answer</summary>

A region is a geographic area such as `us-central1`. A zone is an isolated location inside a region, such as `us-central1-a`, with its own power and network. Spreading resources across zones protects against one zone failing.

</details>

**3. Why should a pipeline run as a service account instead of a person's account?**

<details>
<summary>Show answer</summary>

A service account is an identity made for programs. It can be given only the roles the pipeline needs, it does not depend on any one person, and the code needs no password or key file because the credentials come from the machine it runs on.

</details>

**4. Your pipeline only reads raw files and writes curated files. A teammate suggests giving its service account the Editor role on the project. What do you say?**

<details>
<summary>Show answer</summary>

Editor is a broad basic role; it breaks the least-privilege rule. Grant narrow predefined roles instead: read access on the raw bucket, write access on the curated bucket, and only the BigQuery and Dataproc roles the job actually uses.

</details>

**5. Name the GCP service for each job: object storage, managed Spark, serverless SQL warehouse, scheduled triggers, managed Airflow.**

<details>
<summary>Show answer</summary>

Cloud Storage (GCS), Dataproc, BigQuery, Cloud Scheduler, Cloud Composer.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cloud Storage (GCS)](02_Cloud_Storage_GCS.md)
