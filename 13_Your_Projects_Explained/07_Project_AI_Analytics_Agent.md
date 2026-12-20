# Project: AI Analytics Agent

> **Group:** 13 · Your Projects Explained · **Lesson 7 of 8** · **Study time:** about 45 minutes
>
> **You will learn:**
> - how to explain ai-analytics-agent in 30 seconds and in 2 minutes
> - its architecture and components, from the question to the table or chart
> - a Python skeleton of the agent, the data preparation, and how you evaluated it
> - answers to the 15 follow-up questions interviewers ask most about this project

## 1. The project in one line

ai-analytics-agent: a Python tool that lets business users ask questions in plain English and get answers from BigQuery as a table or a Matplotlib chart, without writing SQL.

## 2. Your 30-second answer

> "As a Data Engineer Intern at Juvennilia Technology, I built ai-analytics-agent, an AI-assisted analytics tool in Python. A business user types a question in plain English. A Hugging Face intent classifier decides whether they want a chart, a table, or something out of scope. A Text-to-SQL model turns the question into BigQuery SQL, checks make sure the SQL is safe, and the agent runs it on BigQuery and shows a table or a Matplotlib chart. I also prepared the data it queried and validated its answers."

## 3. Your 2-minute answer

> "The goal was self-serve analytics: business users should get answers without writing SQL or waiting for an analyst.
>
> The flow has four steps. First, an intent classifier: a pre-trained DistilBERT model from Hugging Face that I fine-tuned on about 400 labeled example questions with three intents: visualization, table query and out of scope. It reached about 90% accuracy on a held-out test set. Second, Text-to-SQL: a pre-trained T5-based text-to-SQL model from Hugging Face, given the question plus the table and column names, with friendly descriptions of the columns. Third, checks before anything runs: SELECT-only, only known tables, a LIMIT, and a BigQuery dry run. Fourth, the agent runs the query on BigQuery and shows the result as a Pandas table or a Matplotlib chart.
>
> A big part of my work was the data. I wrote Python scripts and BigQuery SQL to extract, clean and prepare the tables the agent queried, with clear column names and simple views, because the model writes much better SQL on clean, simple tables.
>
> To validate it, I built a test set of about 50 questions with known correct answers, compared the agent's SQL results with the expected results, and checked the charts."

## 4. Business context

Business users had questions about their data every day, but they could not write SQL, so every question went through an analyst and took time. The agent let them ask directly: "plot daily sales for the West region" or "list the top 5 categories by sales". The answer comes back in seconds, as a chart or a table.

The concepts behind each step are taught in group 10: [Data analytics and Matplotlib](../10_AI_and_Data_Science/01_Data_Analytics_And_Matplotlib.md), [NLP, transformers and Hugging Face](../10_AI_and_Data_Science/03_NLP_Transformers_And_Hugging_Face.md), [Intent classification](../10_AI_and_Data_Science/04_Intent_Classification.md) and [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md).

> 💡 **Analogy:** An AI agent is like a smart assistant who decides which tool to use, uses it, checks the result, and answers.

## 5. Architecture

The diagram below shows the agent's components, from the question to the answer.

```mermaid
flowchart LR
    U["Business user<br/>question in English"] --> C{"Intent classifier<br/>fine-tuned DistilBERT"}
    C -->|"out_of_scope"| R["Polite refusal"]
    C -->|"chart or table"| G["Text-to-SQL<br/>T5-based model"]
    S["Schema with friendly<br/>column descriptions"] --> G
    G --> V["Checks: SELECT only,<br/>known tables, LIMIT, dry run"]
    V --> B[("BigQuery<br/>prepared views")]
    B --> T["Pandas table"]
    B --> M["Matplotlib chart"]
```

| Component | What it does | Built with |
|---|---|---|
| Intent classifier | Decides `visualization`, `table_query` or `out_of_scope` | Hugging Face `transformers`, DistilBERT fine-tuned on about 400 questions |
| Text-to-SQL | Turns the question and the schema into BigQuery SQL | A pre-trained T5-based text-to-SQL model from Hugging Face |
| Checks | Allow only safe, known, limited queries; dry run in BigQuery | Python, `google-cloud-bigquery` |
| Executor | Runs the query and returns a DataFrame | `google-cloud-bigquery`, Pandas |
| Renderer | Shows a table or draws a chart | Pandas, Matplotlib |
| Prepared data | Clean tables and simple views with clear column names | Python scripts, BigQuery SQL |

## 6. What you built, step by step

1. **Prepared the data:** Python scripts and BigQuery SQL to extract, clean and prepare the tables, with clear column names and simple views.
2. **Built the labeled dataset:** about 400 example questions, each labeled with one of the three intents, with a held-out test set.
3. **Fine-tuned the classifier:** a pre-trained DistilBERT from Hugging Face, reaching about 90% accuracy on the held-out test set.
4. **Connected Text-to-SQL:** a pre-trained T5-based model, given the question with the table and column names and friendly descriptions.
5. **Added the checks:** SELECT-only, known tables, a LIMIT, and a BigQuery dry run.
6. **Rendered the answer:** a Pandas table for data questions, a Matplotlib chart for visualization requests.
7. **Validated the agent:** about 50 questions with known correct answers; compared the SQL results with the expected results and checked the charts.

## 7. Code walkthrough

Here is a skeleton of the agent. It follows the steps above: classify, generate, validate, run, render. To keep the material consistent, it uses this material's practice names (`retail-project`, a sales view); in an interview, describe the tables your agent actually queried.

```python
import matplotlib.pyplot as plt
from google.cloud import bigquery
from transformers import AutoModelForSeq2SeqLM, AutoTokenizer, pipeline

from guardrails import basic_checks   # SELECT-only, allowed tables and LIMIT, as in lesson 10/05

INTENT_MODEL_DIR = "models/intent-distilbert"   # DistilBERT, fine-tuned on about 400 labeled questions
SQL_MODEL_DIR = "models/text-to-sql-t5"         # a pre-trained T5-based text-to-SQL model
ALLOWED_TABLES = {"retail-project.curated.v_daily_sales"}

intent_classifier = pipeline("text-classification", model=INTENT_MODEL_DIR)
sql_tokenizer = AutoTokenizer.from_pretrained(SQL_MODEL_DIR)
sql_model = AutoModelForSeq2SeqLM.from_pretrained(SQL_MODEL_DIR)
bq = bigquery.Client(project="retail-project")

# Table and column names with friendly descriptions, sent to the model with every question
SCHEMA_TEXT = ("table `retail-project.curated.v_daily_sales`: sale_date (business date), "
               "store_name (store), region (West or East), category (product category), "
               "units_sold (units sold), sales_amount (sales value)")


def classify_intent(question):
    """Return 'visualization', 'table_query' or 'out_of_scope'."""
    return intent_classifier(question)[0]["label"]


def generate_sql(question):
    """Turn the question plus the schema into BigQuery SQL with the T5-based model."""
    inputs = sql_tokenizer(f"question: {question} schema: {SCHEMA_TEXT}",
                           return_tensors="pt", truncation=True)
    output_ids = sql_model.generate(**inputs, max_new_tokens=256)
    return sql_tokenizer.decode(output_ids[0], skip_special_tokens=True)


def validate_sql(sql):
    """Rule checks first, then a BigQuery dry run, which fails on invalid SQL."""
    sql = basic_checks(sql, allowed_tables=ALLOWED_TABLES)
    bq.query(sql, job_config=bigquery.QueryJobConfig(dry_run=True, use_query_cache=False))
    return sql


def run_query(sql):
    return bq.query(sql).result(timeout=60).to_dataframe()


def render(intent, df):
    """A Pandas table for table_query; a Matplotlib chart for visualization."""
    if intent == "table_query":
        return df
    x, y = df.columns[0], df.columns[1]
    fig, ax = plt.subplots(figsize=(8, 4))
    if "date" in x:
        ax.plot(df[x].astype(str), df[y], marker="o")   # a trend over time: line chart
    else:
        ax.bar(df[x].astype(str), df[y])                # categories: bar chart
    ax.set_xlabel(x)
    ax.set_ylabel(y)
    fig.tight_layout()
    fig.savefig("answer.png", dpi=150)
    return "answer.png"


def answer(question):
    intent = classify_intent(question)
    if intent == "out_of_scope":
        return "Sorry, I can only answer questions about the sales data."
    sql = validate_sql(generate_sql(question))
    return render(intent, run_query(sql))
```

A run for one chart question could look like this:

**Example output (yours may look slightly different):**

```text
question: Plot daily sales for the West region
intent:   visualization
sql:      SELECT sale_date, SUM(sales_amount) AS sales FROM `retail-project.curated.v_daily_sales`
          WHERE region = 'West' GROUP BY sale_date ORDER BY sale_date LIMIT 1000
answer:   answer.png (a line chart with 3 points)
```

The exact input format for a T5 text-to-SQL model depends on how that model was trained, so follow its model card. A runnable version of this skeleton with fake models is in [Text-to-SQL and AI agents](../10_AI_and_Data_Science/05_Text_To_SQL_And_AI_Agents.md).

### Data preparation: a simple view with clear names

The model writes much better SQL on simple, clearly named tables. A view hides joins and cryptic names behind friendly ones (BigQuery):

```sql
CREATE OR REPLACE VIEW `retail-project.curated.v_daily_sales` AS
SELECT
    s.sale_date,
    st.store_name,
    st.region,
    p.category,
    SUM(s.total_qty) AS units_sold,
    SUM(s.total_amount) AS sales_amount
FROM `retail-project.curated.daily_store_sku_sales` s
JOIN `retail-project.curated.stores` st
    ON s.store_id = st.store_id
JOIN `retail-project.curated.products` p
    ON s.sku_id = p.sku_id
GROUP BY s.sale_date, st.store_name, st.region, p.category;
```

Now the model never needs to write a join or guess what `total_amount` means: the view says `sales_amount`.

### Evaluation: execution accuracy

To validate generated SQL, compare results, not SQL text. Two different queries can both be right. This helper compares two result tables, ignoring column names and row order:

```python
import pandas as pd


def results_match(got, expected):
    """Execution accuracy for one question: same rows, ignoring column names and row order."""
    def normalize(df):
        return sorted(tuple(str(value) for value in row) for row in df.itertuples(index=False))
    return normalize(got) == normalize(expected)


expected = pd.DataFrame({"store_name": ["Riverside", "Downtown"], "total": [1590.0, 1520.0]})
same_but_reordered = pd.DataFrame({"name": ["Downtown", "Riverside"], "sales": [1520.0, 1590.0]})
counted_a_duplicate = pd.DataFrame({"store_name": ["Riverside", "Downtown"], "total": [2130.0, 1520.0]})

print(results_match(same_but_reordered, expected))
print(results_match(counted_a_duplicate, expected))
```

**Output:**

```text
True
False
```

The first result has different column names and row order, but the same answer, so it counts as correct. The second counted a duplicate sale (2,130.00 instead of 1,590.00), so it fails. Running this for every question of a test set with known answers, about 50 in your project, shows how often the agent gets the right answer.

## 8. Challenges and how you solved them

- **The model had to understand the data.** Cryptic names and complex joins confuse a Text-to-SQL model. Clear column names, simple views and friendly column descriptions in the input solved most of it.
- **Generated SQL could be unsafe or expensive.** Every query passes the checks: SELECT-only, known tables, a LIMIT, and a BigQuery dry run before it runs.
- **Charts and tables are easy to confuse.** Many questions say "show". The classifier was fine-tuned on about 400 labeled questions, including such tricky wording and an `out_of_scope` intent.
- **Proving it worked.** A test set of about 50 questions with known answers, compared by results, plus a check of the charts.

## 9. Impact

- Business users got faster self-serve analysis, without writing code.
- The intent classifier reached about 90% accuracy on a held-out test set.
- Every generated query was checked before running, and the agent was validated against known answers.

> 🧾 **On your CV:** "Built ai-analytics-agent, an AI-assisted analytics tool in Python that uses a Hugging Face intent classifier to detect visualization requests, converts natural-language questions into SQL queries on Google BigQuery, and renders tabular or Matplotlib-based outputs, enabling faster self-serve analysis for business users without writing code." And: "Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

## 10. Follow-up questions and answers

### Q1. What problem did the agent solve?

Business users had data questions but could not write SQL, so every question waited for an analyst. The agent let them ask in plain English and get a table or a chart directly from BigQuery, which made self-serve analysis much faster.

### Q2. Walk me through the architecture.

A question goes first to an intent classifier, which decides chart, table or out of scope. For chart and table questions, a T5-based Text-to-SQL model writes BigQuery SQL from the question and the schema. The SQL passes the checks and a dry run, runs on BigQuery, and the result is shown as a Pandas table or a Matplotlib chart.

### Q3. Why classify the intent before generating SQL?

Because the intent decides what to do with the result, and whether to generate SQL at all. An out-of-scope question should get a polite refusal, not a random query. And the same data can be shown as a table or a chart, so the agent must know which one the user wants.

### Q4. Why DistilBERT, and how did you fine-tune it?

Intent classification is an understanding task, so an encoder fits, and DistilBERT is a smaller, faster version of BERT that keeps most of its accuracy. I took the pre-trained model from Hugging Face, added a classification head for the three intents, and fine-tuned it on about 400 labeled example questions.

### Q5. How accurate was the classifier, and how did you measure it?

About 90% accuracy on a held-out test set, meaning questions the model never saw during training. I also looked at the mistakes per intent, because confusing a chart request with a table request is what users notice.

### Q6. Which Text-to-SQL model did you use, and how did it know the schema?

A pre-trained T5-based text-to-SQL model from Hugging Face. With every question, I gave it the table and column names with friendly descriptions, so it knew what each column meant. Clean, simply named views made its job much easier.

### Q7. How did you stop unsafe or expensive SQL?

Every query passed checks before running: SELECT-only statements, only known tables, a LIMIT on the rows returned, and a BigQuery dry run, which validates the query and estimates the bytes it would scan without running it.

### Q8. How did you validate the agent's answers?

I built a test set of about 50 questions with known correct answers. For each, I compared the results of the agent's SQL with the expected results, rather than comparing SQL text, and I checked the charts it drew.

### Q9. What data preparation did you do?

I wrote Python scripts and BigQuery SQL to extract, clean and prepare the tables the agent queried. I gave columns clear names and built simple views, so the model could write simple queries without complex joins.

### Q10. How did the agent choose between a table and a chart, and which chart?

The intent classifier decided between a table and a chart. For a chart, the shape of the result decided the type: a date column meant a trend, so a line chart; categories such as stores meant a bar chart.

### Q11. What happens with an out-of-scope question?

The classifier labels it `out_of_scope`, and the agent answers politely that it can only answer questions about the data. No SQL is generated, so no query runs.

### Q12. What were the main challenges?

Helping the model understand the data, which clear names, simple views and column descriptions solved. Keeping generated SQL safe, which the checks solved. And telling charts from tables when users write "show", which the fine-tuned classifier solved.

### Q13. What would you improve today?

I would add a confidence threshold, so unclear questions get a short follow-up question instead of a guess. I would add an error-repair loop that feeds a failed dry run back to the model, a cost limit with maximum bytes billed, and logging of user feedback to grow the test set. I would also compare the T5 model with a modern LLM using tool calling.

### Q14. Why is it called an AI agent?

It does more than translate: it decides what to do with each request, uses tools in order (a classifier, a SQL generator, BigQuery, and a chart renderer), checks the SQL before acting, and returns an answer. It is a router-style agent: the intent picks a fixed, testable path.

### Q15. What did you learn from this project?

That data quality and data design decide AI quality. The models mattered, but the biggest gains came from clean, clearly named data and from strict checks and testing against known answers. That lesson shaped how I work as a data engineer today.

## 11. Traps to avoid

- **Saying you fine-tuned the T5 model.** You used a pre-trained T5-based model; you fine-tuned the DistilBERT classifier.
- **Calling it a chatbot built on ChatGPT.** It used DistilBERT and a T5-based model from Hugging Face.
- **Inventing an accuracy for the SQL.** The facts are: about 90% for the classifier on a held-out test set, and a test set of about 50 questions for the agent's answers.
- **Saying the agent queried raw tables.** It queried prepared tables and simple views.
- **Confusing the two models.** The classifier decides the intent; the Text-to-SQL model writes the query.

## Quick recap

- ai-analytics-agent let business users ask questions in English and get BigQuery answers as tables or charts.
- Flow: intent classifier → Text-to-SQL → checks → BigQuery → Pandas table or Matplotlib chart.
- The classifier: DistilBERT fine-tuned on about 400 labeled questions, three intents, about 90% accuracy on a held-out test set.
- Text-to-SQL: a pre-trained T5-based model, given the schema with friendly column descriptions.
- Checks: SELECT-only, known tables, LIMIT, BigQuery dry run.
- Data preparation: clean tables, clear column names, simple views.
- Validation: about 50 questions with known answers, compared by results, plus a check of the charts.

## Check yourself

**1. Name the four main steps of the agent, in order.**

<details>
<summary>Show answer</summary>

Classify the intent, generate SQL from the question and schema, check the SQL (rules and dry run), then run it on BigQuery and render a table or a chart.

</details>

**2. Which model did you fine-tune, and which one did you use as pre-trained?**

<details>
<summary>Show answer</summary>

You fine-tuned DistilBERT for intent classification, on about 400 labeled questions. You used a pre-trained T5-based text-to-SQL model, given the question and the schema.

</details>

**3. Why compare query results instead of SQL text when evaluating?**

<details>
<summary>Show answer</summary>

Different SQL can produce the same correct answer, for example with other aliases or column order. Comparing results (execution accuracy) marks a correct query as correct even when it is written differently.

</details>

**4. How did data preparation improve the agent's SQL?**

<details>
<summary>Show answer</summary>

Clear column names and simple views meant the model did not need complex joins or guesses about cryptic names, so it generated simpler and more accurate SQL.

</details>

**5. What would you add to the agent today, and why?**

<details>
<summary>Show answer</summary>

For example, a confidence threshold with a follow-up question for unclear requests, an error-repair loop for failed dry runs, and a maximum-bytes-billed limit, to make answers more reliable and costs safer.

</details>

---
⬅️ Previous: [Project: SQL and PySpark optimization](06_Project_SQL_And_PySpark_Optimization.md) · 🏠 [Group home](README.md) · ➡️ Next: [Behavioral questions from your CV](08_Behavioral_Questions_From_Your_CV.md)
