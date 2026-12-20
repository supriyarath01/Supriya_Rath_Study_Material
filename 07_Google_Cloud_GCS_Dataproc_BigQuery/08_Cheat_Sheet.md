# Google Cloud (GCS, Dataproc, BigQuery): Cheat Sheet

> **Group:** 07 · Google Cloud (GCS, Dataproc, BigQuery) · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## GCP basics

- **Models:** IaaS (Compute Engine) · PaaS (Dataproc) · SaaS (Workspace) · serverless (BigQuery: no machines to size).
- **Location:** region (`us-central1`) → zones (`us-central1-a`); multi-region (`US`, `EU`). Keep compute and data in one region.
- **Hierarchy:** organization → folders → projects → resources; policies inherit downward. Project ID is global and permanent.
- **IAM:** principal + role + resource. Roles: basic (Owner/Editor/Viewer, too broad), predefined (`roles/storage.objectViewer`), custom. **Least privilege.**
- **Service account** per pipeline (`daily-sales-sa@retail-project.iam.gserviceaccount.com`); no key files in code.
- **Tools:** console, Cloud Shell, `gcloud`, `gsutil` (older GCS tool), `bq`. Labels for cost reports; budgets for alerts.

## Cloud Storage (GCS)

| Class | Minimum duration | Access |
|---|---|---|
| Standard | none | Frequent |
| Nearline | 30 days | ~monthly |
| Coldline | 90 days | ~quarterly |
| Archive | 365 days | ~yearly |

- Object storage; bucket names global; flat namespace ("folders" = prefixes); objects replaced, not edited.
- Location types: region, dual-region, multi-region.
- Lifecycle rules (`SetStorageClass`, `Delete` by `age`), versioning, retention policy, uniform bucket-level access, signed URLs.

| Task | `gcloud storage` | `gsutil` |
|---|---|---|
| Make bucket | `buckets create gs://b --location=us-central1` | `mb -l us-central1 gs://b` |
| List / copy | `ls`, `cp`, `cp --recursive` | `ls`, `cp`, `-m cp -r` |
| Sync / delete | `rsync --recursive`, `rm --recursive` | `-m rsync -r`, `-m rm -r` |
| Size | `du --summarize --readable-sizes` | `du -sh` |
| Lifecycle | `buckets update gs://b --lifecycle-file=f.json` | `lifecycle set f.json gs://b` (its JSON has no outer `lifecycle` key) |

- Layout: `gs://retail-raw-data/sales/dt=2025-03-01/sales_2025-03-01.csv` → `gs://retail-curated-data/daily_store_sku_sales/sale_date=2025-03-01/part-00000-<id>.snappy.parquet`; quarantine `gs://retail-curated-data/quarantine/sales/dt=2025-03-01/`; code `gs://retail-code/jobs/daily_sales_job.py`; temp `gs://retail-temp/`.
- Cost: storage + operations + retrieval/early deletion + egress.

## Dataproc

- Managed Spark/Hadoop on Compute Engine VMs (docs now say **Managed Service for Apache Spark**; commands still `gcloud dataproc`).
- Nodes: master (YARN, NameNode, driver) · primary workers (executors + HDFS) · secondary workers (preemptible by default, or Spot; no HDFS; keep under half).
- Image version decides Spark: 2.2 → Spark 3.5; 3.0 → Spark 4. Pin it.
- Extras: `--optional-components=JUPYTER`, `--initialization-actions=gs://...`, `--enable-component-gateway` (Spark History Server), `--max-idle=30m`, autoscaling policies (long-running clusters).
- **Ephemeral** cluster per run vs long-running; **Serverless**: `gcloud dataproc batches submit pyspark`.

```bash
gcloud dataproc jobs submit pyspark gs://retail-code/jobs/daily_sales_job.py \
    --cluster=retail-etl-cluster --region=us-central1 \
    --py-files=gs://retail-code/jobs/helpers.zip \
    --properties=spark.sql.sources.partitionOverwriteMode=dynamic \
    -- --run-date=2025-03-01            # after "--": arguments for your script

gcloud dataproc workflow-templates create daily-sales-workflow --region=us-central1
gcloud dataproc workflow-templates set-managed-cluster daily-sales-workflow --region=us-central1 --cluster-name=retail-etl-cluster --num-workers=4
gcloud dataproc workflow-templates add-job pyspark gs://retail-code/jobs/daily_sales_job.py --workflow-template=daily-sales-workflow --region=us-central1 --step-id=daily-sales
gcloud dataproc workflow-templates instantiate daily-sales-workflow --region=us-central1
```

- Workflow template + managed cluster = create → run steps → delete (even on failure).
- Cloud Scheduler: cron `0 2 * * *`, HTTP POST to `.../workflowTemplates/daily-sales-workflow:instantiate`, OAuth service account. Cloud Composer (Airflow) for complex DAGs.
- Logs: driver output in the staging bucket, Cloud Logging; Spark UI through Component Gateway.

## BigQuery

- Serverless columnar warehouse; storage (Colossus, Capacitor) separate from compute (Dremel, **slots**).
- Names: `` `project.dataset.table` ``; tables: native, external, view, materialized view.
- Load: `bq load` (batch loads free), external tables, CTAS, streaming (Storage Write API).
- Pricing: on-demand = bytes scanned (1 TiB/month free, 10 MB minimum per table) · capacity = slots (editions). Long-term storage after 90 days unmodified ≈ half price.
- **Partition** by date column / ingestion time (`_PARTITIONDATE`) / integer range (`RANGE_BUCKET`); `require_partition_filter = TRUE`. **Cluster** by up to 4 columns.
- Best practices: no `SELECT *`; `LIMIT` does not cut bytes; filter on the partition column (no functions on it); preview is free; dry run; `maximum_bytes_billed`; result cache 24 h.

```sql
SAFE_CAST('five' AS INT64)                                   -- NULL, not an error
SELECT * EXCEPT (region) ... ; SELECT * REPLACE (UPPER(region) AS region) ...
... QUALIFY ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY sale_date DESC) = 1
FROM t, UNNEST(skus) AS sku_id                               -- array to rows
FORMAT_DATE('%A', d), DATE_TRUNC(d, MONTH), DATE_SUB(d, INTERVAL 1 DAY), DATE_DIFF(d1, d2, DAY)
TRUNC(NUMERIC '1.13', 2) = 1.13 · TRUNC(1.13 * 100) / 100 = 1.12 (FLOAT64 trap)
```

- Types: `INT64`, `FLOAT64`, `NUMERIC` (9 decimals), `BIGNUMERIC`, `STRING`, `BOOL`, `DATE`, `DATETIME`, `TIMESTAMP`, `ARRAY`, `STRUCT`.

## Validation and connectors

```sql
CREATE OR REPLACE EXTERNAL TABLE `retail-project.curated.daily_store_sku_sales`
WITH PARTITION COLUMNS (sale_date DATE)
OPTIONS (format = 'PARQUET',
         uris = ['gs://retail-curated-data/daily_store_sku_sales/*'],
         hive_partition_uri_prefix = 'gs://retail-curated-data/daily_store_sku_sales',
         require_hive_partition_filter = TRUE);

DECLARE run_date DATE DEFAULT DATE '2025-03-03';            -- DECLAREs first
ASSERT (SELECT COUNT(*) FROM ... WHERE sale_date = run_date) > 0 AS 'No curated rows';
IF ... THEN RAISE USING MESSAGE = '...'; END IF;
```

- Checks into a temp table → `INSERT` into `validation.check_results` → `ASSERT` all passed.
- `INFORMATION_SCHEMA`: `TABLES`, `PARTITIONS` (`partition_id` = `YYYYMMDD`, `total_rows`), `` `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT `` (bytes billed).
- Parameters: `bq query --parameter=run_date:DATE:2025-03-03 '... WHERE sale_date = @run_date'`. Scheduled queries get `@run_date`.
- Spark-BigQuery connector (preinstalled on image 2.1+): `spark.read.format("bigquery").option("table", ...)`; write with `temporaryGcsBucket` (indirect) or `writeMethod=direct`.
- External = data stays in GCS, always fresh, slower; native = fastest, partitioning, clustering, DML, cache.

## End-to-end and must remember

- Scheduler → workflow template → create cluster → Spark step → validation step → delete cluster → reports.
- One date per run + dynamic partition overwrite = safe re-runs and backfills.
- One service account per pipeline: `dataproc.worker`, read raw and code, write curated and temp, `bigquery.jobUser`, read datasets, write `validation`.
- Jenkins copies tested code to `gs://retail-code/`; Cloud Logging and Monitoring alert on failures.
- Interview line: "GCS is the lake, Dataproc runs my PySpark, BigQuery validates and serves; Cloud Scheduler starts it at 2 AM."

---
⬅️ Previous: [Hands-on practice](07_Hands_On_Practice.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](09_Interview_QA.md)
