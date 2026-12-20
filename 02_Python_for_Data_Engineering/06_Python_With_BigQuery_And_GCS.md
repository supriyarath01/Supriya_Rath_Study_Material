# Python with BigQuery and GCS

> **Group:** 02 · Python for Data Engineering · **Lesson 6 of 6** · **Study time:** about 15 minutes
>
> **You will learn:**
> - how a Python script finds its Google Cloud credentials, and why key files never go into Git
> - how to run a BigQuery query from Python, pass parameters safely, and get a Pandas DataFrame
> - how a dry run estimates the cost of a query before you run it
> - how to list, upload and download files in a Cloud Storage bucket

## 1. The big picture, in plain words

Google Cloud offers **client libraries**: Python packages that talk to Google Cloud services for you. Two of them matter for your CV: `google-cloud-bigquery` for BigQuery and `google-cloud-storage` for Google Cloud Storage (GCS).

Data engineers use them in small scripts around the main pipeline: preparing data, running validation queries, or checking that today's file has arrived. What BigQuery and GCS are is explained in [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md) and [Cloud Storage (GCS)](../07_Google_Cloud_GCS_Dataproc_BigQuery/02_Cloud_Storage_GCS.md). Here we focus on the Python code.

> 💡 **Analogy:** A client library is like a TV remote. You press simple buttons in Python, and the library sends the right signals (web requests) to the cloud service.

```bash
pip install "google-cloud-bigquery[pandas]" google-cloud-storage
```

The `[pandas]` part also installs the packages that `to_dataframe()` needs.

## 2. Authentication: who is calling?

Every call to Google Cloud must prove who is calling. The client libraries use **Application Default Credentials (ADC)**: they look for credentials in a fixed order, so the same code works on your laptop and in production.

1. The `GOOGLE_APPLICATION_CREDENTIALS` environment variable, if set, pointing to a key file.
2. Your own login, saved once with `gcloud auth application-default login` (for development on your laptop).
3. The **service account** attached to the machine. A service account is an identity for a program, not a person. On Dataproc, your job runs as the cluster's service account, so it needs no key file at all.

> ⚠️ **Common mistake:** Committing a service-account key file (a `.json` file) to Git. Anyone who sees it can act as that account. Add key files to `.gitignore`, and prefer attached service accounts so no key file exists. Roles and service accounts are explained in [Cloud and GCP basics](../07_Google_Cloud_GCS_Dataproc_BigQuery/01_Cloud_And_GCP_Basics.md).

## 3. Running a BigQuery query from Python

This script totals one day of curated sales per store. The table name follows the project naming used in this material.

```python
from google.cloud import bigquery

client = bigquery.Client(project="retail-project")

sql = """
    SELECT store_id, SUM(total_amount) AS total_amount
    FROM `retail-project.curated.daily_store_sku_sales`
    WHERE sale_date = @run_date
    GROUP BY store_id
    ORDER BY store_id
"""
job_config = bigquery.QueryJobConfig(
    query_parameters=[bigquery.ScalarQueryParameter("run_date", "DATE", "2025-03-01")]
)
query_job = client.query(sql, job_config=job_config)   # starts the query job
for row in query_job.result():                         # waits, then reads rows
    print(row.store_id, f"{row.total_amount:.2f}")

df = query_job.to_dataframe()                          # the same result as a DataFrame
print(df.shape)
```

**Example output (yours may look slightly different):**

```text
101 800.00
102 480.00
103 700.00
(3, 2)
```

- `client.query()` sends the SQL and starts a **query job**. `result()` waits until the job finishes and returns the rows.
- Each row lets you read a column by name: `row.store_id`.
- `to_dataframe()` returns the result as a Pandas DataFrame, ready for checks or charts.
- `@run_date` is a **query parameter**: a placeholder that BigQuery fills in safely with the value you pass.

> 📌 **Remember:** Never build SQL by gluing strings together with outside input, like `"... WHERE sale_date = '" + user_text + "'"`. A crafted input could change the query (SQL injection). Pass values as query parameters instead.

## 4. A dry run: check the cost before you run

BigQuery charges on-demand queries by the bytes they read. A **dry run** checks the SQL and estimates the bytes, but runs nothing and costs nothing.

```python
from google.cloud import bigquery

client = bigquery.Client(project="retail-project")
job_config = bigquery.QueryJobConfig(dry_run=True, use_query_cache=False)
query_job = client.query(
    "SELECT store_id, total_amount "
    "FROM `retail-project.curated.daily_store_sku_sales` "
    "WHERE sale_date = '2025-03-01'",
    job_config=job_config,
)
print(f"This query will process {query_job.total_bytes_processed:,} bytes.")
```

**Example output (yours may look slightly different):**

```text
This query will process 52,428,800 bytes.
```

A dry run also fails fast on a syntax error or an unknown table, so it is a cheap safety check. You can also set `maximum_bytes_billed` in `QueryJobConfig`; BigQuery then refuses any query that would bill more than that limit.

## 5. Working with files in GCS

In GCS, a file is called an **object**, and the Python library calls it a **blob**. Objects live in a **bucket**. "Folders" are just name prefixes, such as `sales/dt=2025-03-01/`.

```python
from google.cloud import storage

client = storage.Client(project="retail-project")
bucket = client.bucket("retail-raw-data")

# Upload a local file to the day's folder
blob = bucket.blob("sales/dt=2025-03-01/sales_2025-03-01.csv")
blob.upload_from_filename("sample_data/sales.csv")

# List the files under one prefix
for item in client.list_blobs("retail-raw-data", prefix="sales/dt=2025-03-01/"):
    print(item.name)

# Download a file and check that it exists
blob.download_to_filename("sales_copy.csv")
print(blob.exists())
```

**Example output (yours may look slightly different):**

```text
sales/dt=2025-03-01/sales_2025-03-01.csv
True
```

Listing by prefix is how a script checks that the expected file for a business date has arrived before a job starts. You will learn about such checks in [Data ingestion](../05_Data_Engineering_Concepts/02_Data_Ingestion.md).

> 🎯 **Interview tip:** If asked how your Python code authenticates to BigQuery, say: "Through Application Default Credentials. Locally I use my own gcloud login; in production the job runs as a service account with only the roles it needs, so there is no key file in the code."

## 6. Where this shows up on your CV

> 🧾 **On your CV:** "Built ai-analytics-agent, an AI-assisted analytics tool in Python that ... converts natural-language questions into SQL queries on Google BigQuery, and renders tabular or Matplotlib-based outputs."

The agent ran its generated SQL on BigQuery with `google-cloud-bigquery`. A BigQuery dry run was one of its safety checks before running a query, and a result table was a Pandas DataFrame from `to_dataframe()`. The full design is in [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md) and [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md).

## Quick recap

- `google-cloud-bigquery` and `google-cloud-storage` are the Python client libraries for BigQuery and GCS.
- Application Default Credentials find credentials automatically: environment variable, your gcloud login, or the attached service account.
- Never commit key files; prefer service accounts attached to the machine.
- `client.query()` starts a job, `result()` waits for the rows, `to_dataframe()` gives a DataFrame.
- Pass outside values as query parameters (`@run_date`), never by gluing strings.
- A dry run estimates bytes processed for free; `maximum_bytes_billed` caps the cost.
- In GCS, files are blobs in buckets, and folders are prefixes; list by prefix to check that files arrived.

## Check yourself

**1. Your PySpark job runs on Dataproc. How does it authenticate to BigQuery without a key file?**

<details>
<summary>Show answer</summary>

Through Application Default Credentials: the job runs as the service account attached to the cluster's machines, and the client library picks up those credentials automatically.

</details>

**2. Why use `@run_date` instead of putting the date into the SQL string with an f-string?**

<details>
<summary>Show answer</summary>

Query parameters are filled in safely by BigQuery, so outside input can never change the query (no SQL injection). The SQL text also stays the same for every date, which is cleaner.

</details>

**3. What does a dry run tell you, and what does it cost?**

<details>
<summary>Show answer</summary>

It checks that the SQL is valid and estimates how many bytes the query would process. It runs nothing and costs nothing.

</details>

**4. GCS has no real folders. How do you list "the files in the folder" `sales/dt=2025-03-01/`?**

<details>
<summary>Show answer</summary>

List the objects whose names start with that prefix: `client.list_blobs("retail-raw-data", prefix="sales/dt=2025-03-01/")`.

</details>

---
⬅️ Previous: [Pandas and NumPy for data preparation](05_Pandas_And_NumPy_For_Data_Preparation.md) · 🏠 [Group home](README.md) · ➡️ Next: [Python coding practice](07_Coding_Practice.md)
