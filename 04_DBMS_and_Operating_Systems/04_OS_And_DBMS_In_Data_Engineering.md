# OS and DBMS in Data Engineering

> **Group:** 04 · DBMS and Operating Systems · **Lesson 4 of 4** · **Study time:** about 15 minutes
>
> **You will learn:**
> - how processes, cores and memory explain the way Spark runs and fails
> - why many small files slow a pipeline down
> - how locks, transactions and idempotent loads keep data loads safe
> - the Linux commands a data engineer uses every day

## 1. The big picture, in plain words

Almost every slow or failed pipeline is explained by an OS or DBMS idea: a process ran out of memory, a table was locked, or a re-run loaded the same day twice. This short lesson connects the theory to your daily work.

## 2. Spark runs as processes and threads

A Spark application is a set of **processes**. The **driver** process plans the work, and **executor** processes do it. Each is a **JVM** (Java Virtual Machine), the program that runs Java and Scala code. Inside an executor, each CPU **core** runs one **task** at a time, in its own thread. So the number of cores across all executors is the number of tasks that can run in parallel.

> 💡 **Analogy:** A Spark cluster is a restaurant kitchen. The head chef (driver) splits the order into tasks; the cooks (executors) work in parallel; the manager (cluster manager) decides how many cooks you get.

Your Fairway Stores job runs on a Dataproc cluster of 1 master and 4 workers, and the executors run on the workers. The details are in [Why Spark and Spark architecture](../06_Apache_Spark_and_PySpark/01_Why_Spark_And_Spark_Architecture.md).

## 3. Memory, spill and out-of-memory errors

Each executor gets a fixed amount of memory. When a big sort, join or aggregation does not fit, Spark **spills** data to local disk and reads it back later. Like paging in an OS, this keeps the job alive but makes it much slower.

When even spilling cannot help, the process fails with an **out-of-memory (OOM)** error. Two common cases:

- **Driver OOM:** calling `collect()` or `toPandas()` on a big DataFrame pulls all the data into the single driver process.
- **Executor OOM:** one partition is far bigger than the others (data skew), or the executor memory is set too small.

Fixes and tuning are covered in [Performance tuning and troubleshooting](../06_Apache_Spark_and_PySpark/07_Performance_Tuning_And_Troubleshooting.md).

## 4. Why many small files hurt

Every file has a fixed cost: opening it, reading its metadata, and scheduling a task for it. 10,000 files of 100 KB are far slower to read than 10 files of 100 MB, because the job spends its time on overhead, like an OS doing too many context switches. So pipelines control the number of output files; see [Storage formats, partitioning, lake and warehouse](../05_Data_Engineering_Concepts/04_Storage_Formats_Partitioning_Lake_And_Warehouse.md).

## 5. Locks, transactions and idempotent loads

**Locks and transactions.** A long load can hold locks while reports use the same table, so load into a staging table first, switch it in with one quick step, and keep transactions short. If a load fails halfway, its transaction rolls back, so readers never see half a day of data.

**Idempotent loads.** A load is **idempotent** when running it twice gives the same result as running it once, which matters because pipelines get re-run. In a database you can delete the day's rows and insert the new ones inside one transaction. In a data lake you overwrite only that day's partition. Your Fairway Stores job writes with dynamic partition overwrite, so a re-run replaces only that business date. The idea is explained fully in [ETL, ELT and data transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md).

> 📌 **Remember:** A re-run must never double the data. Design every load to be idempotent: replace the day, do not just append to it.

## 6. Linux commands for a data engineer

Spark clusters, Dataproc machines and most servers run Linux. These commands come up every day:

| Command | What it does | Example |
|---|---|---|
| `ls` | List files in a folder | `ls -lh /data/raw` (sizes in KB, MB, GB) |
| `cd` | Change folder | `cd /opt/jobs` |
| `pwd` | Print the current folder | `pwd` |
| `cat` | Print a whole file | `cat config.ini` |
| `head` / `tail` | First / last lines of a file | `head -3 sample_data/sales.csv` |
| `tail -f` | Follow a log file live as lines are added | `tail -f job.log` |
| `grep` | Find lines that match a pattern | `grep ERROR job.log` |
| `wc -l` | Count lines | `wc -l sample_data/sales.csv` |
| `ps` | List running processes | `ps aux \| grep spark` |
| `top` | Live view of CPU and memory use per process | `top` |
| `kill` | Stop a process by its ID | `kill 12345` (`kill -9` forces it) |
| `df -h` | Free space on each disk | `df -h` |
| `du -sh` | Total size of a folder | `du -sh /data/raw` |
| `chmod` | Change file permissions | `chmod +x run_job.sh` (make it runnable) |
| `ssh` | Log in to a remote machine | `ssh user@cluster-master` |
| `scp` | Copy files between machines | `scp report.csv user@server:/tmp/` |
| `crontab` | Schedule commands to run at fixed times | `crontab -e` to edit the schedule |

A quick check of the raw sales file, using the practice data:

```bash
head -3 sample_data/sales.csv          # look at the header and first rows
wc -l sample_data/sales.csv            # count lines (header + data rows)
grep -c ",999," sample_data/sales.csv  # count rows for unknown store 999
grep ",,$" sample_data/sales.csv       # find rows that end with empty fields
```

**Output:**

```text
sale_id,sale_date,store_id,sku_id,qty,amount
1,2025-03-01,101,SKU001,10,600.00
2,2025-03-01,101,SKU002,5,200.00
13 sample_data/sales.csv
1
8,2025-03-03,101,SKU002,,
```

13 lines means 1 header and 12 data rows. In two seconds, you have found the orphan store and the row with missing values, before running any pipeline.

**Cron format.** A crontab line has five time fields, then the command: minute, hour, day of month, month, day of week. `0 2 * * * /opt/jobs/run_daily.sh` means "every day at 02:00". Google Cloud Scheduler, which triggers your daily pipeline at about 2 AM, uses the same cron format.

> 🎯 **Interview tip:** If asked "Which Linux commands do you use?", name them with a purpose: "`tail -f` and `grep` to read job logs, `df -h` and `du -sh` to check disk space, `ps` and `top` to see what is running, and `head` and `wc -l` to sanity-check a raw file."

## 7. Where this shows up on your CV

> 🧾 **On your CV:** "CS Fundamentals: Operating Systems, Database Management Systems (DBMS)" and "Built an automated PySpark batch pipeline ... processes it on Google Cloud Dataproc"

In your pipeline, executors are processes with limited memory, small files slow down reads, and re-runs must be idempotent. Using these words (process, memory, spill, lock, idempotent) when you explain a fix shows that you understand *why*, not only *what*.

## Quick recap

- Spark's driver and executors are JVM processes; each core runs one task at a time, so cores set the parallelism.
- When memory runs short, Spark spills to disk (slow, like paging); when that is not enough, it fails with OOM.
- `collect()` on big data causes driver OOM; skew and small executor memory cause executor OOM.
- Many small files waste time on per-file overhead.
- Short transactions and staging tables reduce lock problems; transactions hide partial loads.
- Idempotent loads replace a day's data instead of appending, so re-runs are safe.
- Know the core Linux commands and the five-field cron format.

## Check yourself

**1. Why can `collect()` on a large DataFrame crash a Spark job?**

<details>
<summary>Show answer</summary>

`collect()` brings all the rows into the single driver process. If the data is bigger than the driver's memory, the driver fails with an out-of-memory error.

</details>

**2. What does it mean for a daily load to be idempotent, and how do you achieve it?**

<details>
<summary>Show answer</summary>

Running it twice gives the same result as running it once. Achieve it by replacing that day's data: delete and insert in one transaction in a database, or overwrite only that date's partition in a data lake.

</details>

**3. Which command shows a log file's new lines as they are written?**

<details>
<summary>Show answer</summary>

`tail -f job.log`.

</details>

**4. What does the cron schedule `0 2 * * *` mean?**

<details>
<summary>Show answer</summary>

Minute 0 of hour 2, every day of every month, every day of the week: every day at 02:00.

</details>

---
⬅️ Previous: [Operating system essentials](03_Operating_System_Essentials.md) · 🏠 [Group home](README.md) · ➡️ Next: [DBMS and OS cheat sheet](05_Cheat_Sheet.md)
