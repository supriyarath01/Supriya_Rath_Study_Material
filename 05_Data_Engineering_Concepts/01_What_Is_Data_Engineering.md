# What Is Data Engineering?

> **Group:** 05 · Data Engineering Concepts · **Lesson 1 of 6** · **Study time:** about 25 minutes
>
> **You will learn:**
> - what a data engineer does, and how the role differs from a data analyst and a data scientist
> - what a data pipeline is, and the five stages of the data lifecycle
> - the difference between batch and streaming
> - how your Fairway Stores project fits this picture

## 1. The big picture, in plain words

Every company creates data all day. A shop records each sale at the counter. A warehouse counts its stock. A website logs every click. This raw data is useful, but it is messy. It sits in many different systems. Some rows are missing values. Some rows arrive twice. Nobody can make good decisions from it as it is.

**Data engineering** is the work of collecting raw data, cleaning it, shaping it, and delivering it to the people and systems that need it, reliably and on time. A **data engineer** is the person who builds and runs these systems.

The key words are *reliably* and *on time*. A report that is wrong, or a report that arrives after the morning meeting, is not useful. So a data engineer cares about three things: the data is **correct**, the data is **complete**, and the data is **on time**.

> 💡 **Analogy:** Think of a juice factory. Fruit arrives from many farms (the data sources). Machines wash it, cut it, squeeze it and pack it (the pipeline). Shops sell the packed juice (reports and dashboards). A data engineer designs, builds and runs this factory line, and makes sure no rotten fruit ends up in the bottles.

## 2. Three data roles: engineer, analyst and scientist

Three roles work with data. Interviewers often ask how they differ, so learn this table well.

| Role | Main question | Typical work | Example in a retail chain |
|---|---|---|---|
| **Data engineer** | "Is the right data available, clean and on time?" | Builds pipelines, stores data, validates it | Delivers clean daily sales for every store by 6 AM |
| **Data analyst** | "What happened, and why?" | Writes queries, builds reports and dashboards | Shows which store sold the most milk last week |
| **Data scientist** | "What will happen next?" | Builds models and forecasts | Predicts how much milk each store will sell tomorrow |

The three roles depend on each other. The analyst and the scientist can only work if the engineer delivers good data first.

> 🎯 **Interview tip:** If asked "How is a data engineer different from a data scientist?", answer in one line first: "A data engineer makes reliable data available; a data scientist uses that data to build models and predictions." Then give the retail example.

## 3. What is a data pipeline?

A **data pipeline** is a series of automated steps that moves data from where it is created to where it is used, and changes it along the way.

**Automated** means the steps run by themselves, usually on a **schedule** (a fixed time, such as every day at 2 AM). Nobody presses a button.

Most pipelines follow the same basic steps:

1. **Read** the data from its source (for example, a CSV file).
2. **Clean** it (remove duplicates, fix types, handle missing values).
3. **Transform** it (join with other data, apply business rules, add totals).
4. **Write** the result to a place where others can use it.
5. **Validate** the result (check that the numbers make sense).

You will often hear the word **ETL**, which stands for **Extract, Transform, Load**. It is another name for this kind of pipeline. You will learn ETL properly in [ETL, ELT and data transformation](03_ETL_ELT_And_Data_Transformation.md).

The diagram below shows a pipeline like the one in your Fairway Stores project, from the stores on the left to the people who use the data on the right.

```mermaid
flowchart LR
    A["Store systems<br/>sales and stock"] -->|"daily files"| B["Raw zone<br/>GCS bucket"]
    B -->|"read"| C["Clean and transform<br/>PySpark on Dataproc"]
    C -->|"write"| D["Curated zone<br/>partitioned files in GCS"]
    D -->|"query"| E["BigQuery<br/>validation and reports"]
    E --> F["Replenishment planning<br/>and reporting"]
```

> 📌 **Remember:** A pipeline is not one program that runs once. It is a set of steps that runs again and again, and it must give the correct result every time.

## 4. The data lifecycle in five stages

Data goes through five stages on its way from a shop counter to a planner's screen. This is called the **data lifecycle**.

| Stage | What happens | In your Fairway Stores project |
|---|---|---|
| **1. Generate** | A source system creates the data | Store checkout systems record each sale; stock systems record inventory |
| **2. Ingest** | The data is collected into the data platform | Daily sales and inventory files land in a Google Cloud Storage (GCS) bucket |
| **3. Store** | The data is kept safely and cheaply | Raw files stay in the GCS raw bucket, one folder per day |
| **4. Transform** | The data is cleaned, joined and reshaped | PySpark on Dataproc cleans, deduplicates and applies business rules |
| **5. Serve** | The data is delivered in a ready-to-use form | Curated, partitioned files in GCS, read through BigQuery for planning and reports |

Some work happens across all five stages. A data engineer also checks that data is correct (**validation**), that only the right people can see it (**security**), and that every step finished on time (**monitoring**).

> 💡 **Analogy:** Vegetables bought from the market are your raw data. Washing and cutting them is cleaning. Cooking them into a dish is transforming. Serving the plate is serving. You would never serve vegetables straight from the market bag, and you should never serve raw data straight to a report.

## 5. Batch and streaming: two ways to move data

There are two main ways to move data through a pipeline.

**Batch processing** collects data over a period of time and processes it all together, at a fixed time. For example, a job runs every night at 2 AM and processes all of yesterday's sales.

**Streaming** (also called **real-time processing**) processes each piece of data a few seconds after it is created. For example, each sale updates a live dashboard almost at once.

> 💡 **Analogy:** Batch is the postman who delivers all the day's letters once, in the morning. Streaming is a WhatsApp message that arrives the moment it is sent.

| | Batch | Streaming |
|---|---|---|
| When data is processed | At fixed times (every hour, every day) | Continuously, as events arrive |
| Delay before data is ready | Minutes to hours | Seconds |
| Retail example | Daily sales and stock for replenishment planning | Live sales dashboard, instant low-stock alerts |
| Tools on your CV | PySpark on Dataproc | Apache Kafka with Spark Structured Streaming |

Batch is simpler, cheaper, and easier to fix and re-run. Streaming is used when the business truly needs fresh data within seconds. Many companies use both. You will study streaming in depth in [Streaming and messaging basics](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/01_Streaming_And_Messaging_Basics.md).

> ⚠️ **Common mistake:** Saying "real-time" when you mean "updated every hour". Hourly is still batch. Use "real-time" or "streaming" only for data processed within seconds of being created.

## 6. A tiny pipeline you can run

Let's build a very small pipeline in plain Python. It uses the practice dataset (see [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md)). It reads the sales file, removes duplicates, puts bad rows aside, and totals the clean sales.

```python
import csv

# Read the store master list, so we can spot unknown stores later
with open("sample_data/stores.csv", newline="") as f:
    known_stores = {row["store_id"] for row in csv.DictReader(f)}

# Step 1: ingest - read every raw sales row
with open("sample_data/sales.csv", newline="") as f:
    raw_rows = list(csv.DictReader(f))
print("raw rows:", len(raw_rows))

# Step 2: clean - remove exact duplicates (the same line sent twice)
unique_rows, seen = [], set()
for row in raw_rows:
    key = tuple(row.values())
    if key not in seen:
        seen.add(key)
        unique_rows.append(row)
print("after removing duplicates:", len(unique_rows))

# Step 3: validate - keep good rows, put bad rows aside with a reason
clean_rows, rejected = [], []
for row in unique_rows:
    if row["qty"] == "" or row["amount"] == "":
        rejected.append((row["sale_id"], "missing qty or amount"))
    elif row["store_id"] not in known_stores:
        rejected.append((row["sale_id"], "unknown store"))
    else:
        clean_rows.append(row)
print("rejected:", rejected)
print("clean rows:", len(clean_rows))

# Step 4: transform and serve - total the clean sales
total = sum(float(row["amount"]) for row in clean_rows)
print(f"clean total amount: {total:.2f}")
```

**Output:**

```text
raw rows: 12
after removing duplicates: 11
rejected: [('8', 'missing qty or amount'), ('11', 'unknown store')]
clean rows: 9
clean total amount: 4490.00
```

Look at what happened. 12 raw rows became 9 clean rows. One row was a duplicate. One row had no quantity. One row came from store 999, which does not exist. Notice that we did not silently throw the bad rows away. We kept them with a reason, so someone can check them later. In real pipelines, this "put aside" area is called a **quarantine**.

Your real pipeline does the same four steps. The difference is size: millions of rows instead of 12. That is why it uses PySpark on a cluster instead of plain Python. You will write the PySpark version in [DataFrame transformations](../06_Apache_Spark_and_PySpark/04_DataFrame_Transformations.md).

## 7. Where this shows up on your CV

> 🧾 **On your CV:** "Built an automated PySpark batch pipeline for the client Fairway Stores that reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets, processes it on Google Cloud Dataproc with cleansing, deduplication, and business-rule transformations, and writes curated, partitioned outputs back to GCS for downstream replenishment planning and reporting."

Every part of this line maps to an idea from this lesson:

- **"automated"**: the pipeline runs every day on a schedule, with no manual steps.
- **"batch"**: it processes one full day of data at a time.
- **"reads daily store sales and inventory data from GCS"**: the ingest stage.
- **"cleansing, deduplication, and business-rule transformations"**: the transform stage.
- **"writes curated, partitioned outputs back to GCS"**: the serve stage.
- **"for downstream replenishment planning and reporting"**: the people and systems who use the data.

Your summary also says you build "batch and real-time ETL pipelines". This lesson covered batch. Group 09 covers the real-time side. The full story of this project, with interview answers, is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- Data engineering means collecting, cleaning, shaping and delivering data reliably and on time.
- A data engineer makes good data available; an analyst explains the past; a scientist predicts the future.
- A data pipeline is a set of automated steps: read, clean, transform, write, validate.
- The data lifecycle has five stages: generate, ingest, store, transform, serve.
- Batch processes data at fixed times; streaming processes it within seconds.
- Bad rows go to a quarantine with a reason; they are never silently lost.
- Your Fairway Stores pipeline is an automated, daily batch pipeline on Google Cloud.

## Check yourself

**1. In one sentence, what does a data engineer do?**

<details>
<summary>Show answer</summary>

A data engineer builds and runs the systems that collect raw data, clean and shape it, and deliver it reliably and on time to the people and systems that use it.

</details>

**2. Name the five stages of the data lifecycle, in order.**

<details>
<summary>Show answer</summary>

Generate, ingest, store, transform, serve.

</details>

**3. Planners need yesterday's sales for every store by 6 AM each day. Should this be a batch or a streaming pipeline? Why?**

<details>
<summary>Show answer</summary>

Batch. The data is needed once a day at a fixed time, not within seconds. A nightly batch job is simpler, cheaper, and easier to re-run if something goes wrong.

</details>

**4. In the tiny pipeline, why do we keep the rejected rows in a list with a reason, instead of just skipping them?**

<details>
<summary>Show answer</summary>

So that someone can check them later and fix the source problem. If bad rows are silently dropped, the totals look smaller and nobody knows why. Keeping them in a quarantine makes the pipeline honest and easy to audit.

</details>

**5. Which lifecycle stage does "writes curated, partitioned outputs back to GCS" describe?**

<details>
<summary>Show answer</summary>

The serve stage. The cleaned and transformed data is delivered in a ready-to-use form for planning and reporting.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Data ingestion](02_Data_Ingestion.md)
