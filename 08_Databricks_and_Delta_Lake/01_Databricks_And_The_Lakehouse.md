# Databricks and the Lakehouse

> **Group:** 08 · Databricks and Delta Lake · **Lesson 1 of 4** · **Study time:** about 35 minutes
>
> **You will learn:**
> - what Databricks is, and what a lakehouse is
> - how a Databricks workspace is organized, and which kinds of compute it offers
> - how to work in a Databricks notebook (magic commands, `display()`, `dbutils`)
> - how Unity Catalog organizes data as `catalog.schema.table`, and where to practice for free

## 1. The big picture, in plain words

**Databricks** is a cloud platform for data engineering, analytics and AI, built around Apache Spark. It was founded in 2013 by the people who created Spark. It runs on all three big clouds: AWS, Microsoft Azure and Google Cloud.

You already know PySpark. On Databricks you write the same PySpark and Spark SQL code. The difference is everything around the code. Databricks starts and stops the clusters for you. It stores tables in a reliable format called Delta Lake. It controls who can see which data. It schedules your jobs. It gives your team shared notebooks to work in.

> 💡 **Analogy:** Dataproc is like renting a ready-made kitchen with cooks by the hour, then returning it. Databricks is a full restaurant service built by the people who designed the stove: the kitchen, the recipe books (notebooks), the labeled pantry (Unity Catalog) and the daily timetable (jobs) all come in one place.

Your CV lists Databricks under "Big Data & Data Engineering". Your production pipeline runs on Dataproc, and you are learning Databricks now. This group teaches you enough to discuss it with confidence and to practice it hands-on.

## 2. The lakehouse

Recall two storage ideas from [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md). A **data lake** keeps all kinds of files cheaply in cloud storage, but it has few rules. A **data warehouse** gives clean tables, SQL and strong rules, but it costs more and holds mostly structured data.

A **lakehouse** puts warehouse features on top of lake storage. The data stays as open files in cheap cloud storage. A table layer on top adds what a warehouse gives: transactions, schemas, updates, history and access control. On Databricks, two pieces make this work:

- **Delta Lake** turns folders of Parquet files into reliable tables (next lesson).
- **Unity Catalog** keeps the list of all tables and decides who may use them (section 7).

> 💡 **Analogy:** A data warehouse is a well-organized library. A data lake is a big storeroom that holds everything as it arrived. A lakehouse is the big storeroom with a library's catalog and borrowing rules added: cheap like a storeroom, organized like a library.

## 3. How Databricks is built: control plane and compute plane

Databricks splits its work into two parts.

- The **control plane** is the part Databricks runs for you: the web app, notebooks, the job scheduler, cluster management and Unity Catalog's metadata.
- The **compute plane** is where your data is actually processed. With **classic compute**, the cluster machines run in your own cloud account. With **serverless compute**, they run in Databricks' account, and Databricks manages them fully.

Your data itself stays in cloud storage, such as a GCS bucket. The diagram below shows the split.

```mermaid
flowchart LR
    U["You in the browser"] --> CP["Control plane<br/>web app, notebooks,<br/>jobs, Unity Catalog"]
    CP -->|"starts and manages"| C["Compute plane<br/>Spark clusters"]
    C -->|"reads and writes"| S[("Cloud storage<br/>Delta tables and files")]
```

> 📌 **Remember:** Control plane = the "office" that manages things. Compute plane = the "factory floor" where data is processed. Your data lives in cloud storage.

## 4. A tour of the workspace

A **workspace** is your team's Databricks environment, opened in a browser. The left sidebar has these main areas.

| Sidebar item | What you do there |
|---|---|
| **Workspace** | Folders with notebooks, files and Git folders |
| **Catalog** | Browse catalogs, schemas, tables and volumes; see permissions and lineage |
| **Jobs & Pipelines** (older name: **Workflows**) | Schedule and monitor jobs and pipelines |
| **Compute** | Create, start, stop and configure clusters |
| **SQL Warehouses** | Compute made for SQL queries and dashboards |
| **SQL Editor** | Write and run SQL, save queries |

## 5. Compute: the machines that run your code

**Compute** is the set of machines that runs your code. A Databricks **cluster** is a group of machines with one driver and several workers, exactly like the Spark clusters you know.

| Compute type | Used for | Life cycle | Cost |
|---|---|---|---|
| **All-purpose compute** | Interactive work in notebooks; can be shared | You start and stop it | Higher rate |
| **Job compute** | Scheduled jobs | Created when a job run starts, deleted when it ends | Lower rate |
| **Serverless compute** | Notebooks, jobs, SQL and pipelines | Databricks manages it; starts in seconds | Pay for what you use |
| **SQL warehouse** | SQL queries and dashboards | Starts on demand, stops when idle | Per usage |

A few settings you will meet when you create a cluster:

- **Databricks Runtime** is the software image of a cluster: Apache Spark plus Delta Lake, performance improvements and common libraries. Each version has a number, and **LTS** (long-term support) versions are supported longest.
- **Autoscaling** lets the cluster add workers when the job is busy and remove them when it is quiet. You set a minimum and a maximum.
- **Auto-termination** stops an all-purpose cluster after a set number of idle minutes, so nobody pays for a forgotten cluster.
- **Photon** is Databricks' fast query engine written in C++. It runs the same SQL and DataFrame code, often much faster.

> 🎯 **Interview tip:** Job compute for production, all-purpose compute for development. If an interviewer asks how to cut Databricks cost, say: run scheduled jobs on job compute, turn on autoscaling and auto-termination, and stop idle clusters.

This is the same idea you know from Dataproc. Your pipeline creates a cluster for each run and deletes it after, which is what job compute does on Databricks.

## 6. Working in a notebook

A Databricks **notebook** is a web page made of cells. Each cell holds code or text, and you run cells one at a time or all together. In a notebook, the variable `spark` (the SparkSession) already exists, so you do not need `SparkSession.builder`.

### Magic commands

A notebook has a default language, usually Python. A **magic command** at the top of a cell changes what that cell does.

| Magic command | What the cell does |
|---|---|
| `%python` | Runs Python |
| `%sql` | Runs SQL |
| `%md` | Shows formatted text (Markdown) |
| `%run ./config` | Runs another notebook here, for example shared settings |
| `%sh` | Runs a shell command on the driver |
| `%pip install <package>` | Installs a Python library for this notebook |

Here are two cells: one in Python, one in SQL. `display()` shows a DataFrame as an interactive table that you can also turn into a chart.

```python
sales_df = spark.read.csv("/Volumes/retail/bronze/raw_files/sales.csv", header=True, inferSchema=True)
display(sales_df)
```

```sql
%sql
SELECT
    store_id,
    SUM(amount) AS total_amount
FROM retail.silver.sales
GROUP BY store_id
ORDER BY store_id;
```

### dbutils: files, widgets and secrets

`dbutils` is a set of helper tools available in every notebook.

```python
# Files: list what is inside a volume
display(dbutils.fs.ls("/Volumes/retail/bronze/raw_files/"))

# Widgets: a parameter box at the top of the notebook; a job can pass a value into it
dbutils.widgets.text("run_date", "2025-03-01")
run_date = dbutils.widgets.get("run_date")
print(f"Processing business date {run_date}")

# Secrets: read a password stored safely, never typed into code
mq_password = dbutils.secrets.get(scope="retail-secrets", key="mq-password")
print(mq_password)
```

**Example output (yours may look slightly different):**

```text
Processing business date 2025-03-01
[REDACTED]
```

The file listing appears as a table with the path, name and size of each file. Notice the secret: Databricks hides secret values in notebook output, so a password never leaks into a screenshot or a log.

> ⚠️ **Common mistake:** Writing passwords or keys directly in a notebook. Notebooks are shared and saved in Git. Always store credentials as secrets and read them with `dbutils.secrets.get()`.

## 7. Unity Catalog: one catalog for all your data

**Unity Catalog** is Databricks' system for organizing data and controlling access to it. It keeps the names, locations and permissions of all tables, views, volumes and other data objects in one place.

Unity Catalog organizes everything in levels. The **metastore** is the top container, usually one per cloud region. Inside it are **catalogs**, inside catalogs are **schemas** (also called databases), and inside schemas are tables, views and volumes. So every table has a three-part name: **catalog.schema.table**, for example `retail.silver.sales`. The diagram below shows the levels for this material's names.

```mermaid
flowchart TD
    M["Metastore"] --> C["Catalog: retail"]
    C --> B["Schema: bronze"]
    C --> S["Schema: silver"]
    C --> G["Schema: gold"]
    B --> V["Volume: raw_files"]
    S --> T["Table: sales"]
    G --> D["Table: daily_store_sku_sales"]
```

Creating these objects takes a few lines of SQL. `GRANT` gives a group permission to read a table.

```sql
CREATE CATALOG IF NOT EXISTS retail;
CREATE SCHEMA IF NOT EXISTS retail.bronze;
CREATE SCHEMA IF NOT EXISTS retail.silver;
CREATE SCHEMA IF NOT EXISTS retail.gold;
CREATE VOLUME IF NOT EXISTS retail.bronze.raw_files;

GRANT SELECT ON TABLE retail.gold.daily_store_sku_sales TO `analysts`;
```

### Managed tables, external tables and volumes

| Object | Where the files live | What `DROP` does |
|---|---|---|
| **Managed table** | In storage that Unity Catalog manages | Removes the table and, after a short time, its data files |
| **External table** | In a cloud storage path you choose, such as a GCS bucket | Removes only the table definition; the files stay |
| **Volume** | A governed folder for non-table files (CSV, JSON, images) | Managed volume: files are removed; external volume: files stay |

You reach files in a volume with a path like `/Volumes/retail/bronze/raw_files/sales.csv`. Unity Catalog also records **lineage** (which table was built from which) and keeps audit logs of who accessed what.

> 📌 **Remember:** The three-level name is catalog.schema.table. Managed tables let Unity Catalog own the files. External tables keep your files where they are.

### DBFS: the older way

Older tutorials use **DBFS** (the Databricks File System), with paths like `dbfs:/FileStore/sales.csv`. It is a file system layer built into every workspace. Databricks now treats DBFS root storage and mounts as legacy and recommends Unity Catalog volumes instead. Recognize DBFS when you see it, but use volumes in new work.

## 8. Practicing for free: Databricks Free Edition

**Databricks Free Edition** is a free workspace for learning. It replaced the older Community Edition. It runs on serverless compute only, so you never configure clusters, and it has usage limits that are fine for practice.

To get started:

1. Sign up for Databricks Free Edition with your email.
2. Open **Catalog**, create a schema and a volume, and upload the files from `sample_data/`.
3. Create a notebook, attach it to serverless compute, and read `sales.csv` from the volume.

If your workspace does not let you create a new catalog, create the schemas inside the catalog that already exists (for example `workspace`) and use that name instead of `retail`. You will do full practice tasks in [Databricks vs Dataproc, and practice](04_Databricks_vs_Dataproc_And_Practice.md).

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Databricks" is listed under Big Data & Data Engineering, next to Apache Spark (PySpark).

Interviewers will connect the two. Databricks runs Apache Spark, so your PySpark skills (DataFrames, joins, window functions, tuning) work on Databricks without change. What Databricks adds is the platform: notebooks, managed compute, Delta tables, Unity Catalog and jobs. Your production pipeline runs on Dataproc. Be honest about that, and show that you understand both platforms. Lesson 4 gives you a model answer.

## Quick recap

- Databricks is a cloud data and AI platform built around Apache Spark, by Spark's creators, on AWS, Azure and Google Cloud.
- A lakehouse adds warehouse features (transactions, schemas, governance) on top of cheap lake storage.
- The control plane manages things; the compute plane processes data; your data stays in cloud storage.
- Use all-purpose compute for development and job compute (or serverless) for scheduled jobs.
- Databricks Runtime, autoscaling, auto-termination and Photon are the key cluster settings.
- Notebooks mix languages with magic commands; `dbutils` handles files, widgets and secrets.
- Unity Catalog names every table as catalog.schema.table and controls who can use it.
- Practice for free in Databricks Free Edition, using volumes for files.

## Check yourself

**1. What is a lakehouse, in one or two sentences?**

<details>
<summary>Show answer</summary>

A lakehouse keeps data as open files in cheap cloud storage, like a data lake, and adds warehouse features on top: tables, transactions, schemas, history and access control. On Databricks, Delta Lake and Unity Catalog provide those features.

</details>

**2. Your team runs a daily job on an all-purpose cluster that stays on all day. What would you change, and why?**

<details>
<summary>Show answer</summary>

Run the job on job compute (or serverless compute). Job compute is created for the run and deleted after it, and it has a lower rate. For interactive clusters, turn on auto-termination so idle clusters stop.

</details>

**3. What is the full name of the silver sales table in this material, and what do its three parts mean?**

<details>
<summary>Show answer</summary>

`retail.silver.sales`: catalog `retail`, schema `silver`, table `sales`.

</details>

**4. You drop an external table. What happens to its data files?**

<details>
<summary>Show answer</summary>

Nothing. Dropping an external table removes only the table definition from Unity Catalog. The files stay in their cloud storage path. Dropping a managed table removes its data files too.

</details>

**5. Why does `print(dbutils.secrets.get(...))` show `[REDACTED]`?**

<details>
<summary>Show answer</summary>

Databricks hides secret values in notebook output, so passwords never appear on screen or in saved results. The code can still use the real value.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Delta Lake](02_Delta_Lake.md)
