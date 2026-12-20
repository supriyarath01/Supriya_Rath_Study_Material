# 10 · AI and Data Science

> **Study time for this group:** about 3 hours 45 minutes · **Day:** 6 of the 7-day plan · **Files:** 7

## Why this matters for your interview

Your CV has a full line of AI skills, and your internship project, ai-analytics-agent, used most of them together: a Hugging Face intent classifier, Text-to-SQL on BigQuery, and Matplotlib charts. Interviewers will test both the concepts and your project. This group teaches analytics and charts, machine learning and regression, NLP and transformers, intent classification, and Text-to-SQL with AI agents, with runnable examples on the practice data.

## What your CV says

> - "Data Science & AI: AI Agents, Hugging Face, Intent Classification, Text-to-SQL, Regression Models, Data Analytics, Matplotlib"
> - "with hands-on experience in AI-driven analytics"
> - "Built ai-analytics-agent, an AI-assisted analytics tool in Python that uses a Hugging Face intent classifier to detect visualization requests, converts natural-language questions into SQL queries on Google BigQuery, and renders tabular or Matplotlib-based outputs"
> - "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

## Concept map

The diagram shows how the lessons build on each other and come together in your agent.

```mermaid
flowchart LR
    A["Analytics and<br/>Matplotlib"] --> F["ai-analytics-agent"]
    B["ML and regression"] --> D["Intent classification"]
    C["NLP, transformers,<br/>Hugging Face"] --> D
    C --> E["Text-to-SQL<br/>and agents"]
    D --> F
    E --> F
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Data analytics and Matplotlib](01_Data_Analytics_And_Matplotlib.md) | Four analytics types, EDA, choosing charts, bar and line charts | 35 min |
| 2 | [Machine learning and regression models](02_Machine_Learning_And_Regression_Models.md) | ML basics, linear regression, MAE/RMSE/R², scikit-learn, forecasting | 45 min |
| 3 | [NLP, transformers and Hugging Face](03_NLP_Transformers_And_Hugging_Face.md) | Tokens, embeddings, attention, fine-tuning, model families, `pipeline()` | 35 min |
| 4 | [Intent classification](04_Intent_Classification.md) | Intents, labeled data, precision, recall, confusion matrix, thresholds | 30 min |
| 5 | [Text-to-SQL and AI agents](05_Text_To_SQL_And_AI_Agents.md) | Schema-aware prompts, guardrails, evaluation, agents, a runnable router | 40 min |
| 6 | [Cheat sheet](06_Cheat_Sheet.md) | Formulas, terms and code on one page | 10 min |
| 7 | [Interview questions and answers](07_Interview_QA.md) | 40 questions with model answers | 30 min |

## How to study this group

- Read the lessons in order; lessons 3 to 5 build directly on each other.
- Run the code blocks yourself, especially the classifier in lesson 4 and the router in lesson 5.
- Work out the MAE, RMSE and precision examples by hand before checking the code output.
- Study [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md) right after this group, as the 7-day plan suggests.
- Say the six "Questions about your CV" out loud until they feel natural.

---
⬅️ Previous group: [Real-Time Streaming: Kafka and ActiveMQ](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [Java](../11_Java/README.md)
