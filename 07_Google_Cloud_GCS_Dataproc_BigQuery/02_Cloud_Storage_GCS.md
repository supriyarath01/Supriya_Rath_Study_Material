# Cloud Storage (GCS)

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Lesson 2 of 6** · **Study time:** about 35 minutes
>
> **You will learn:**
> - what object storage is, and how buckets, objects and "folders" work in GCS
> - storage classes, location types, lifecycle rules, versioning and retention
> - how access works: IAM, uniform bucket-level access and signed URLs
> - the everyday `gcloud storage` commands (with `gsutil` equivalents) and the bucket layout of your pipeline
> - how Spark reads `gs://` paths, and what GCS costs

## 1. The big picture, in plain words

**Google Cloud Storage (GCS)** is Google's service for storing files of any kind and any size. Your pipeline uses it twice: the store systems drop their daily CSV files into it, and your PySpark job writes the curated Parquet output back into it. In other words, GCS is your **data lake** (cheap storage that keeps data in its original files).

> 💡 **Analogy:** A GCS bucket is Google Drive for machines: a huge online cupboard for files. Programs put files in and take them out over the internet, and the cupboard never runs out of space.

## 2. Object, file and block storage

There are three kinds of storage in the cloud. Interviewers sometimes ask the difference.

| Kind | What you get | GCP example | Good for |
|---|---|---|---|
| **Block storage** | A raw virtual disk attached to one machine | Persistent Disk | The operating system and local scratch space of a VM |
| **File storage** | A shared file system with real folders | Filestore | Apps that need a normal shared drive |
| **Object storage** | Whole files (objects) with metadata, reached over the network by name | Cloud Storage | Data lakes, backups, logs, any large volume of files |

Object storage is cheap, extremely durable and practically unlimited, and any number of machines can read it at once. The trade-off: you cannot edit part of an object in place. To change an object, you upload a new version of the whole object.

## 3. Buckets, objects and "folders"

- A **bucket** is the top-level container, for example `gs://retail-raw-data`. It belongs to one project and has a location and a default storage class.
- An **object** is one stored file plus its metadata (size, type, creation time). Its **name** can contain slashes: `sales/dt=2025-03-01/sales_2025-03-01.csv`.
- A `gs://` **URI** points to a bucket or an object: `gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv`.

**Bucket names are globally unique** across all of Google Cloud, not just your project. They use lowercase letters, numbers, dashes, underscores and dots, start and end with a letter or number, and are usually 3 to 63 characters long. If someone else already owns `retail-raw-data`, you must pick another name.

GCS has a **flat namespace**: there are no real folders. `sales/dt=2025-03-01/` is just the beginning of some object names, called a **prefix**. Tools such as the console show prefixes as folders to make browsing easier. Listing "a folder" really means "list all objects whose names start with this prefix". (Google also offers buckets with a hierarchical namespace that have real folders, but the flat kind is the common default.)

> ⚠️ **Common mistake:** Thinking that "renaming a folder" in GCS is one quick operation. Because folders are only prefixes, a rename copies and deletes every object under the prefix. On millions of files, that takes a long time and costs money.

## 4. Storage classes and locations

Every object has a **storage class**. Colder classes cost less to store but more to read, and have a **minimum storage duration**: if you delete the object earlier, you still pay for the minimum.

| Class | Minimum storage duration | Typical access | Example in retail |
|---|---|---|---|
| **Standard** | None | Often (daily) | Today's raw files, curated output |
| **Nearline** | 30 days | About once a month | Last month's raw files |
| **Coldline** | 90 days | About once a quarter | Raw files kept for audits |
| **Archive** | 365 days | Less than once a year | Long-term legal copies |

All four classes return data in milliseconds; the colder ones simply charge more per read.

A bucket's **location type** is fixed when you create it:

- **Region:** one region, such as `us-central1`. Cheapest, and best when the compute runs in the same region.
- **Dual-region:** two specific regions, for higher availability.
- **Multi-region:** a large area such as `US` or `EU`, for data used from many places.

> 📌 **Remember:** Standard, Nearline, Coldline, Archive, with minimum storage durations of none, 30, 90 and 365 days. Colder = cheaper to store, dearer to read.

## 5. Lifecycle rules, versioning and retention

A **lifecycle rule** changes or deletes objects automatically when a condition is met, such as their age. For example: move raw files to Coldline after 30 days, and delete them after 365 days. You write the rules in a JSON file:

```json
{
  "lifecycle": {
    "rule": [
      {
        "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
        "condition": {"age": 30, "matchesStorageClass": ["STANDARD"]}
      },
      {
        "action": {"type": "Delete"},
        "condition": {"age": 365}
      }
    ]
  }
}
```

and apply them to the bucket (syntax only):

```bash
gcloud storage buckets update gs://retail-raw-data --lifecycle-file=lifecycle.json
```

**Object versioning** keeps the old copy (a **noncurrent version**) whenever an object is overwritten or deleted, so you can recover from mistakes. Turn it on with `gcloud storage buckets update gs://retail-curated-data --versioning`. Old versions cost storage too, so pair versioning with a lifecycle rule that deletes them after some time.

A **retention policy** blocks deleting or overwriting objects until they reach a minimum age, for example 30 days. It can be locked for legal needs, after which nobody can shorten it.

## 6. Access: IAM, uniform bucket-level access and signed URLs

Access to GCS is controlled with **IAM** roles, granted on a project or on a single bucket (see [Cloud and GCP basics](01_Cloud_And_GCP_Basics.md)). Common predefined roles:

| Role | Allows |
|---|---|
| `roles/storage.objectViewer` | Read and list objects |
| `roles/storage.objectCreator` | Create objects (not read or delete) |
| `roles/storage.objectAdmin` | Full control of objects |
| `roles/storage.admin` | Full control of buckets and objects |

**Uniform bucket-level access** turns off the older per-object access lists, so access is controlled only by IAM on the bucket. It is simpler and safer, and it is the recommended setting. **Public access prevention** makes sure a bucket can never be made public by mistake.

A **signed URL** is a link that grants time-limited access to one object, for example 1 hour, to someone without a Google account. It is useful for sharing one report file with an outside partner.

For your pipeline: the store systems' identity can only create objects in the raw bucket, and the pipeline's service account can read raw data and write curated data, nothing more.

## 7. Everyday commands: `gcloud storage` and `gsutil`

`gcloud storage` is the current command set; `gsutil` is the older tool that you will still see in many scripts. They do the same jobs.

| Task | `gcloud storage` | `gsutil` |
|---|---|---|
| Create a bucket | `gcloud storage buckets create gs://retail-raw-data --location=us-central1 --uniform-bucket-level-access` | `gsutil mb -l us-central1 -b on gs://retail-raw-data` |
| List | `gcloud storage ls gs://retail-raw-data/sales/` | `gsutil ls gs://retail-raw-data/sales/` |
| Copy a file | `gcloud storage cp sales.csv gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv` | `gsutil cp sales.csv gs://...` |
| Copy a folder | `gcloud storage cp --recursive sample_data gs://retail-raw-data/` | `gsutil -m cp -r sample_data gs://retail-raw-data/` |
| Sync a folder | `gcloud storage rsync --recursive local_dir gs://retail-code/jobs` | `gsutil -m rsync -r local_dir gs://retail-code/jobs` |
| Delete | `gcloud storage rm --recursive gs://retail-temp/old/` | `gsutil -m rm -r gs://retail-temp/old/` |
| Size | `gcloud storage du --summarize --readable-sizes gs://retail-raw-data` | `gsutil du -sh gs://retail-raw-data` |
| Show a file | `gcloud storage cat gs://.../sales_2025-03-01.csv` | `gsutil cat gs://...` |

`gcloud storage` copies files in parallel by default; with `gsutil` you add `-m` for parallel transfers. Listing one day's raw folder looks like this:

```bash
gcloud storage ls gs://retail-raw-data/sales/dt=2025-03-01/
```

**Example output (yours may look slightly different):**

```text
gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv
```

And checking how much a bucket holds, here a test bucket holding only the five practice CSV files:

```bash
gcloud storage du --summarize --readable-sizes gs://retail-raw-data
```

**Example output (yours may look slightly different):**

```text
1.26KiB      gs://retail-raw-data
```

## 8. The bucket layout of your pipeline

Your pipeline uses four buckets, each with one job. Splitting them keeps permissions, lifecycle rules and costs simple. The diagram shows who writes and reads each bucket.

```mermaid
flowchart LR
    S["Store systems"] -->|"daily CSV files"| R["retail-raw-data<br/>sales and inventory"]
    J["Jenkins"] -->|"job code"| C["retail-code<br/>PySpark job files"]
    R --> D["Dataproc<br/>PySpark job"]
    C --> D
    D -->|"clean Parquet"| CU["retail-curated-data<br/>daily store-SKU sales"]
    D -->|"bad rows"| Q["retail-curated-data<br/>quarantine"]
    D -->|"temporary files"| T["retail-temp"]
    CU --> B["BigQuery<br/>external tables"]
```

The full layout, one folder (prefix) per business date:

```text
gs://retail-raw-data/
├── sales/dt=2025-03-01/sales_2025-03-01.csv
└── inventory/dt=2025-03-01/inventory_2025-03-01.csv

gs://retail-curated-data/
├── daily_store_sku_sales/sale_date=2025-03-01/part-00000-<id>.snappy.parquet
└── quarantine/sales/dt=2025-03-01/

gs://retail-code/
└── jobs/daily_sales_job.py

gs://retail-temp/          (temporary files, deleted by a lifecycle rule)
```

Typical lifecycle choices for this layout: raw files move to a colder class after 30 days; temporary files are deleted after a few days; curated data stays in Standard, because reports read it every day.

## 9. How Spark on Dataproc reads `gs://` paths

Dataproc clusters come with the **Cloud Storage connector** preinstalled. It lets Spark treat `gs://` paths like any other file system path, so your code simply says:

```python
sales_df = spark.read.csv("gs://retail-raw-data/sales/dt=2025-03-01/", header=True, schema=sales_schema)
```

The connector uses the cluster's service account for permissions, so there are no keys in the code. Two things to keep in mind: listing millions of small objects is slow, because each "folder" listing is a query over object names, and a "rename" is really a copy plus a delete. Both are reasons to write fewer, larger files. Reading and writing are covered in [Reading, writing and schemas](../06_Apache_Spark_and_PySpark/03_Reading_Writing_And_Schemas.md).

## 10. What GCS costs

| Cost | What it depends on |
|---|---|
| **Storage** | GB stored per month, by storage class and location |
| **Operations** | Number of requests: writes and listings cost more than reads |
| **Retrieval and early deletion** | Reading Nearline, Coldline or Archive data; deleting before the minimum duration |
| **Network egress** | Data leaving the region or going to the internet |

Practical tips: keep the buckets in the same region as the Dataproc cluster (no egress charge between them), avoid millions of tiny files (operation charges and slow listings), use lifecycle rules for old raw data, and delete temporary files automatically.

## 11. Where this shows up on your CV

> 🧾 **On your CV:** Your pipeline "reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets … and writes curated, partitioned outputs back to GCS".

Every night the client's store systems drop the daily sales and inventory CSV files into `gs://retail-raw-data/`, one folder per business date. Your PySpark job on Dataproc reads that day's folder through the Cloud Storage connector, writes curated Parquet partitioned by date to `gs://retail-curated-data/`, and puts rejected rows in the quarantine prefix. The job code itself lives in `gs://retail-code/`, copied there by Jenkins. BigQuery then reads the curated files as external tables.

## Quick recap

- GCS is object storage: whole files in buckets, reached by `gs://` URIs; it is the data lake of your pipeline.
- Bucket names are globally unique; "folders" are only name prefixes in a flat namespace.
- Storage classes Standard, Nearline, Coldline and Archive have minimum durations of none, 30, 90 and 365 days.
- Location types are region, dual-region and multi-region; keep data in the same region as the compute.
- Lifecycle rules move or delete objects by age; versioning keeps old copies; retention policies block early deletion.
- Use IAM with uniform bucket-level access; signed URLs give time-limited access to one object.
- `gcloud storage ls/cp/rsync/rm/du` are the everyday commands; `gsutil` is the older equivalent.
- Costs come from storage, operations, retrieval and network egress.

## Check yourself

**1. What is the difference between object storage and block storage?**

<details>
<summary>Show answer</summary>

Block storage is a raw virtual disk attached to one machine, like Persistent Disk. Object storage keeps whole files with metadata in buckets, reached over the network by name, like GCS; many machines can read it at once, but objects cannot be edited in place.

</details>

**2. Does GCS have real folders? What is `sales/dt=2025-03-01/`?**

<details>
<summary>Show answer</summary>

No. GCS has a flat namespace. `sales/dt=2025-03-01/` is a prefix: the start of some object names. The console shows prefixes as folders only for convenience.

</details>

**3. Raw files are read daily for a week, then almost never. Write the lifecycle idea and name the class.**

<details>
<summary>Show answer</summary>

Keep new files in Standard, then add a lifecycle rule with condition `age: 30` (or a little later) and action `SetStorageClass` to Coldline, and optionally a `Delete` rule after 365 days. Coldline is cheap to store and fits data read about once a quarter; its minimum storage duration is 90 days.

</details>

**4. Write the command that copies a local file into the raw bucket for 2025-03-01, following the naming convention.**

<details>
<summary>Show answer</summary>

```bash
gcloud storage cp sales_2025-03-01.csv gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv
```

</details>

**5. Your Dataproc cluster is in `us-central1`, but the raw bucket is a multi-region bucket in `EU`. What problems can this cause?**

<details>
<summary>Show answer</summary>

Every read crosses continents, so the job is slower, and the data leaving the EU location costs network egress. Keep the bucket and the cluster in the same region.

</details>

---
⬅️ Previous: [Cloud and GCP basics](01_Cloud_And_GCP_Basics.md) · 🏠 [Group home](README.md) · ➡️ Next: [Dataproc](03_Dataproc.md)
