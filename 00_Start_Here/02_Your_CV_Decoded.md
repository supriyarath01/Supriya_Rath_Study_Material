# Your CV, Decoded

> **Group:** 00 · Start Here · **File 2 of 4** · **Study time:** about 15 minutes
>
> **You will learn:**
> - what every line of your CV means, in simple words
> - what an interviewer is likely to ask about each line
> - exactly which files in this material teach each line
> - which lines to prepare first

## 1. How an interviewer reads your CV

An interviewer treats every line of your CV as a question waiting to be asked. They pick a line, ask you to explain it, and then go deeper, step by step, until they find the edge of your knowledge.

The diagram below shows the usual pattern. Your goal is to be comfortable at least three levels deep on every line.

```mermaid
flowchart TD
    A["A line on your CV"] --> B["Level 1: Explain it simply"]
    B --> C["Level 2: How did you do it?"]
    C --> D["Level 3: Why that way, and not another way?"]
    D --> E["Level 4: What went wrong?<br/>What would you change?"]
```

> 🎯 **Interview tip:** If a word is on your CV, you must be able to define it in one sentence and give one example of using it. This page lists every such word and tells you where to learn it.

## 2. Your summary, decoded

> 🧾 **On your CV:** "Data Engineer with 2+ years of experience building data pipelines and analytics solutions for the retail domain. Specialized in developing batch and real-time ETL pipelines using PySpark, Kafka, and SQL on Google Cloud (Dataproc, GCS, BigQuery), with hands-on experience in AI-driven analytics."

| Phrase | In simple words | Learn it in |
|---|---|---|
| "2+ years of experience" | Your internship (2023) plus your current role (since Feb 2025) | [Tell me about yourself](../13_Your_Projects_Explained/01_Tell_Me_About_Yourself_And_CV_Walkthrough.md) |
| "data pipelines" | Automated steps that move data from source to users, cleaning it on the way | [What is data engineering?](../05_Data_Engineering_Concepts/01_What_Is_Data_Engineering.md) |
| "analytics solutions" | Tools and data that help people answer business questions | [Data analytics and Matplotlib](../10_AI_and_Data_Science/01_Data_Analytics_And_Matplotlib.md) |
| "retail domain" | The business of selling products through stores | [Retail domain basics](../01_Retail_Domain_Basics/README.md) |
| "batch and real-time" | Processing data on a schedule vs within seconds | [What is data engineering?](../05_Data_Engineering_Concepts/01_What_Is_Data_Engineering.md), [Streaming basics](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/01_Streaming_And_Messaging_Basics.md) |
| "ETL pipelines" | Extract, transform, load: read data, change it, write it | [ETL, ELT and transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md) |
| "PySpark" | Python for Apache Spark, which processes big data on many machines | [Apache Spark and PySpark](../06_Apache_Spark_and_PySpark/README.md) |
| "Kafka" | A system that carries streams of events between applications | [Apache Kafka fundamentals](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/02_Apache_Kafka_Fundamentals.md) |
| "SQL" | The language for asking questions of tables | [SQL and MySQL](../03_SQL_and_MySQL/README.md) |
| "Google Cloud (Dataproc, GCS, BigQuery)" | Google's cloud: Spark clusters, file storage, and a data warehouse | [Google Cloud](../07_Google_Cloud_GCS_Dataproc_BigQuery/README.md) |
| "AI-driven analytics" | Using AI so people can get answers from data without writing code | [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md) |

## 3. Your technical skills, decoded

| Skill on your CV | In simple words | Learn it in |
|---|---|---|
| **Python** | A general programming language, the main language of data work | [Python for data engineering](../02_Python_for_Data_Engineering/README.md) |
| **SQL** | The language for querying and changing tables | [SQL and MySQL](../03_SQL_and_MySQL/README.md) |
| **Java** | A compiled, object-oriented language that runs on the JVM | [Java](../11_Java/README.md) |
| **Google Cloud (GCP)** | Google's platform for renting computing and storage | [Cloud and GCP basics](../07_Google_Cloud_GCS_Dataproc_BigQuery/01_Cloud_And_GCP_Basics.md) |
| **Dataproc** | Google's managed service for running Spark clusters | [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md) |
| **Cloud Storage (GCS)** | Google's storage for files of any size | [Cloud Storage](../07_Google_Cloud_GCS_Dataproc_BigQuery/02_Cloud_Storage_GCS.md) |
| **BigQuery** | Google's serverless data warehouse for fast SQL on big tables | [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md) |
| **MySQL** | A popular open-source relational database | [MySQL essentials](../03_SQL_and_MySQL/08_MySQL_Essentials.md) |
| **Apache Spark (PySpark)** | An engine that processes huge data in parallel across many machines | [Why Spark](../06_Apache_Spark_and_PySpark/01_Why_Spark_And_Spark_Architecture.md) |
| **Apache Kafka** | A durable log that carries event streams between systems | [Kafka fundamentals](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/02_Apache_Kafka_Fundamentals.md) |
| **Databricks** | A cloud platform for Spark with Delta Lake tables | [Databricks and Delta Lake](../08_Databricks_and_Delta_Lake/README.md) |
| **Real-time Data Streaming** | Processing events within seconds of them happening | [Spark Structured Streaming with Kafka](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/03_Spark_Structured_Streaming_With_Kafka.md) |
| **Data Ingestion** | Bringing data from sources into your platform | [Data ingestion](../05_Data_Engineering_Concepts/02_Data_Ingestion.md) |
| **ETL Pipeline Building** | Building automated extract-transform-load pipelines | [ETL, ELT and transformation](../05_Data_Engineering_Concepts/03_ETL_ELT_And_Data_Transformation.md) |
| **Data Warehousing** | Organizing data for analysis and reporting | [Data warehousing and modeling](../05_Data_Engineering_Concepts/05_Data_Warehousing_And_Data_Modeling.md) |
| **Data Transformation** | Cleaning, joining and reshaping data | [DataFrame transformations](../06_Apache_Spark_and_PySpark/04_DataFrame_Transformations.md) |
| **Data Validation** | Checking that data is correct before anyone uses it | [Data validation and quality](../05_Data_Engineering_Concepts/06_Data_Validation_And_Data_Quality.md) |
| **AI Agents** | AI programs that choose and use tools to complete a task | [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md) |
| **Hugging Face** | A hub and Python libraries for ready-made AI models | [NLP, transformers and Hugging Face](../10_AI_and_Data_Science/03_NLP_Transformers_And_Hugging_Face.md) |
| **Intent Classification** | Working out what a user wants from their sentence | [Intent classification](../10_AI_and_Data_Science/04_Intent_Classification.md) |
| **Text-to-SQL** | Turning an English question into a SQL query | [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md) |
| **Regression Models** | Models that predict a number, such as tomorrow's sales | [Machine learning and regression](../10_AI_and_Data_Science/02_Machine_Learning_And_Regression_Models.md) |
| **Data Analytics** | Turning data into answers and insights | [Data analytics and Matplotlib](../10_AI_and_Data_Science/01_Data_Analytics_And_Matplotlib.md) |
| **Matplotlib** | The standard Python library for charts | [Data analytics and Matplotlib](../10_AI_and_Data_Science/01_Data_Analytics_And_Matplotlib.md) |
| **Operating Systems** | The software that manages a computer's CPU, memory and files | [Operating system essentials](../04_DBMS_and_Operating_Systems/03_Operating_System_Essentials.md) |
| **DBMS** | Software that stores and manages databases safely | [DBMS fundamentals](../04_DBMS_and_Operating_Systems/01_DBMS_Fundamentals_And_Keys.md) |
| **Git** | A tool that tracks every change to your code | [Git version control](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/01_Git_Version_Control.md) |
| **Jenkins, CI/CD** | Automation that tests and deploys code on every change | [CI/CD and Jenkins](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/02_CI_CD_And_Jenkins.md) |
| **Copilot, Cursor, Claude, ChatGPT** | AI assistants that help you write and understand code | [AI coding assistants](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/03_AI_Coding_Assistants.md) |
| **Agile Methodologies** | Working in short cycles with regular feedback | [Agile and stakeholders](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/04_Agile_And_Working_With_Stakeholders.md) |

## 4. Your work experience, decoded

### Intelligic Software Pvt. Ltd., Data Engineer (Feb 2025 – present)

**Bullet 1: the batch pipeline**

> 🧾 **On your CV:** "Built an automated PySpark batch pipeline for the client Fairway Stores that reads daily store sales and inventory data from Google Cloud Storage (GCS) buckets, processes it on Google Cloud Dataproc with cleansing, deduplication, and business-rule transformations, and writes curated, partitioned outputs back to GCS for downstream replenishment planning and reporting."

- **In simple words:** Every day, your PySpark job picks up the stores' sales and stock files, cleans them, removes duplicate rows, applies the client's rules, and saves tidy files organized by date for planners and reports.
- **Expect questions like:** "Walk me through your pipeline." · "How did you handle duplicates?" · "Why did you partition the output, and by what?" · "How was it scheduled?"
- **Learn it in:** [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md), [DataFrame transformations](../06_Apache_Spark_and_PySpark/04_DataFrame_Transformations.md), [Reading, writing and schemas](../06_Apache_Spark_and_PySpark/03_Reading_Writing_And_Schemas.md), [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md)

**Bullet 2: the validation scripts**

> 🧾 **On your CV:** "Created a dedicated SQL validation script for every PySpark ETL job and ran it in Google BigQuery to verify that each pipeline's output was in line with business requirements, catching mismatches before the data was used downstream."

- **In simple words:** For each job, you wrote SQL checks (row counts, duplicates, missing keys, business rules, totals) and ran them in BigQuery to prove the output was right before anyone used it.
- **Expect questions like:** "What did your validation checks cover?" · "What happened when a check failed?" · "Tell me about a mismatch you caught."
- **Learn it in:** [Project: BigQuery validation scripts](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md), [Data validation and quality](../05_Data_Engineering_Concepts/06_Data_Validation_And_Data_Quality.md), [BigQuery SQL, validation and connectors](../07_Google_Cloud_GCS_Dataproc_BigQuery/05_BigQuery_SQL_Validation_And_Connectors.md)

**Bullet 3: Precision Truncate**

> 🧾 **On your CV:** "Implemented Precision Truncate in the Safety Stock merger after forecasting, standardizing long decimals to 2-decimal business values across daily SKU-level flows; built and validated the change through Spark pipelines on Google Cloud, delivering lower storage usage without data loss."

- **In simple words:** After forecasting, numbers like 4.918273645123 were cut to 4.91 in the step that combines forecasts with safety stock. You did it safely in Spark, proved no rows were lost, and the files became smaller.
- **Expect questions like:** "Why truncate instead of round?" · "Isn't cutting decimals a kind of data loss?" · "How did you avoid floating-point errors?" · "Why did storage go down?"
- **Learn it in:** [Project: Precision Truncate](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md), [Forecasting, safety stock and replenishment](../01_Retail_Domain_Basics/02_Forecasting_Safety_Stock_And_Replenishment.md), [Window functions, UDFs and Spark SQL](../06_Apache_Spark_and_PySpark/05_Window_Functions_UDFs_And_Spark_SQL.md)

**Bullet 4: the message bridge**

> 🧾 **On your CV:** "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

- **In simple words:** You built a small service that lets the pipelines talk to ActiveMQ: it announces when a pipeline run finishes, and it listens for messages that tell a pipeline to start.
- **Expect questions like:** "What is ActiveMQ?" · "Queue or topic, and why?" · "What happens if a message is delivered twice, or fails?"
- **Learn it in:** [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md), [ActiveMQ and the message bridge pattern](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/04_ActiveMQ_And_The_Message_Bridge_Pattern.md), [Streaming and messaging basics](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/01_Streaming_And_Messaging_Basics.md)

**Bullet 5: optimization**

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting, improving the performance and reliability of daily data loads."

- **In simple words:** You made queries and Spark jobs faster and more stable, for example with broadcast joins, early filtering, fewer small files, and partitioned BigQuery tables.
- **Expect questions like:** "How did you optimize a slow Spark job?" · "What is a broadcast join?" · "How do you reduce BigQuery cost?"
- **Learn it in:** [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md), [Performance tuning and troubleshooting](../06_Apache_Spark_and_PySpark/07_Performance_Tuning_And_Troubleshooting.md), [Query performance and optimization](../03_SQL_and_MySQL/07_Query_Performance_And_Optimization.md), [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md)

**Bullet 6: working with stakeholders**

> 🧾 **On your CV:** "Collaborated with client stakeholders and the analytics team to gather requirements, troubleshoot data issues, and deliver accurate, timely data for business decisions."

- **In simple words:** You talked with the client and the analytics team to understand what they needed, fixed data problems with them, and made sure data arrived correct and on time.
- **Expect questions like:** "How do you gather requirements for a pipeline?" · "Tell me about a data issue you troubleshot." · "How do you handle a stakeholder who says the numbers are wrong?"
- **Learn it in:** [Agile and working with stakeholders](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/04_Agile_And_Working_With_Stakeholders.md), [Behavioral questions from your CV](../13_Your_Projects_Explained/08_Behavioral_Questions_From_Your_CV.md)

### Juvennilia Technology Pvt. Ltd., Data Engineer Intern (Feb 2023 – Oct 2023)

**Bullet 7: ai-analytics-agent**

> 🧾 **On your CV:** "Built ai-analytics-agent, an AI-assisted analytics tool in Python that uses a Hugging Face intent classifier to detect visualization requests, converts natural-language questions into SQL queries on Google BigQuery, and renders tabular or Matplotlib-based outputs, enabling faster self-serve analysis for business users without writing code."

- **In simple words:** A user types a question in plain English. Your tool works out whether they want a chart or a table, turns the question into SQL, runs it on BigQuery, and shows the answer as a table or a Matplotlib chart.
- **Expect questions like:** "How did the intent classifier work?" · "How did you make sure the generated SQL was safe and correct?" · "What is an AI agent?"
- **Learn it in:** [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md), [Intent classification](../10_AI_and_Data_Science/04_Intent_Classification.md), [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md)

**Bullet 8: data preparation for the agent**

> 🧾 **On your CV:** "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

- **In simple words:** You prepared clean tables for the agent with Python and SQL, and tested its answers against known correct results.
- **Expect questions like:** "How did you clean the data?" · "How did you test the agent's accuracy?"
- **Learn it in:** [Pandas and NumPy for data preparation](../02_Python_for_Data_Engineering/05_Pandas_And_NumPy_For_Data_Preparation.md), [Python with BigQuery and GCS](../02_Python_for_Data_Engineering/06_Python_With_BigQuery_And_GCS.md), [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md)

## 5. Your education, decoded

| CV line | What to be ready for | Learn it in |
|---|---|---|
| MCA (2023), CGPA 8.89; academic project: Online Food Ordering System in Java | "Explain your MCA project." · Java and OOP questions · DBMS and OS basics, which are core MCA subjects | [Project: Online Food Ordering System](../11_Java/04_Your_Project_Online_Food_Ordering_System.md), [DBMS and operating systems](../04_DBMS_and_Operating_Systems/README.md) |
| BSc Biotechnology (2021), CGPA 8.42 | "Why did you move from biotechnology to data?" | [Tell me about yourself](../13_Your_Projects_Explained/01_Tell_Me_About_Yourself_And_CV_Walkthrough.md) |

## 6. Where to focus first

If an interview is coming soon, prepare these ten lines first. They are the ones interviewers ask about most.

1. The Fairway Stores batch pipeline → [project file](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md)
2. PySpark basics and tuning → [Spark group](../06_Apache_Spark_and_PySpark/README.md)
3. SQL, especially joins and window functions → [SQL group](../03_SQL_and_MySQL/README.md)
4. BigQuery and the validation scripts → [project file](../13_Your_Projects_Explained/03_Project_BigQuery_Validation_Scripts.md)
5. Precision Truncate → [project file](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md)
6. Optimization → [project file](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md)
7. Tell me about yourself → [project file](../13_Your_Projects_Explained/01_Tell_Me_About_Yourself_And_CV_Walkthrough.md)
8. Kafka and real-time streaming → [streaming group](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/README.md)
9. The ActiveMQ message bridge → [project file](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md)
10. The ai-analytics-agent → [project file](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md)

> 📌 **Remember:** You do not need to know everything about every tool. You need to know everything about what *your CV says you did*, and the basics of every skill it lists.

## Quick recap

- Every line of your CV is a question an interviewer can ask, usually three or four levels deep.
- Each skill on your CV has a lesson that teaches it from zero.
- Each work bullet has a project file in group 13 with ready answers.
- Prepare the ten most-asked lines first if time is short.

## Check yourself

**1. Which files would you read to prepare for "Why did you truncate instead of round?"**

<details>
<summary>Show answer</summary>

The Precision Truncate project file in group 13, plus the retail lesson on forecasting and safety stock for the business reason.

</details>

**2. What are the four levels an interviewer usually goes through for one CV line?**

<details>
<summary>Show answer</summary>

Explain it simply; how did you do it; why that way; what went wrong or what would you change.

</details>

**3. Which CV bullet does the ActiveMQ lesson support?**

<details>
<summary>Show answer</summary>

"Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

</details>

---
⬅️ Previous: [How to use this material](01_How_To_Use_This_Material.md) · 🏠 [Group home](README.md) · ➡️ Next: [Your 7-day study plan](03_Seven_Day_Study_Plan.md)
