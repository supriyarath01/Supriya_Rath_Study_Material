# Text-to-SQL and AI Agents

> **Group:** 10 · AI and Data Science · **Lesson 5 of 5** · **Study time:** about 40 minutes
>
> **You will learn:**
> - what Text-to-SQL is, why it is hard, and how schema-aware prompts help
> - the guardrails that keep generated SQL safe and cheap, and how to evaluate a Text-to-SQL system
> - what an AI agent is: a model plus tools, memory and a loop, with routing and tool calling
> - how ai-analytics-agent works as a simple agent, with a runnable Python skeleton

## 1. The big picture, in plain words

Many business users have questions about data but cannot write SQL. **Text-to-SQL** is the task of turning a question in plain English into a SQL query that answers it. "Which store sold the most last week?" becomes a `SELECT ... GROUP BY ... ORDER BY ...` query.

> 💡 **Analogy:** Text-to-SQL is like a translator who turns an English question into SQL.

An **AI agent** goes one step further. It does not only translate; it decides what to do, uses tools (such as a database), checks the result, and answers. Your ai-analytics-agent combined both: it classified the question, generated SQL, ran it on BigQuery, and showed a table or a chart.

## 2. Why Text-to-SQL is hard

- **Ambiguity:** "top stores" by sales or by units? "Last week" from Monday or the last 7 days?
- **Schema knowledge:** the model must know the real table and column names, and which tables to join.
- **Invented names:** models sometimes write columns that do not exist, such as `revenue` instead of `total_amount`.
- **Dialect details:** BigQuery needs backticks around `project.dataset.table` names and has its own date functions.
- **Safety:** a careless query could try to change data, or scan a huge table and cost money.

## 3. Schema-aware prompts

A **prompt** is the text given to a model. A **schema-aware prompt** includes the tables and columns the model may use, each with a short, friendly description, plus a few worked examples. The examples are called **few-shot examples**. Here is one prompt. It uses this material's practice table, so you can check the SQL yourself. Your internship agent queried the tables prepared during your internship, so describe those in an interview.

```text
You write BigQuery SQL. Use only this table:

Table `retail-project.curated.daily_store_sku_sales` (one row per store, SKU and day)
  sale_date     DATE     business date of the sales
  store_id      INT64    store number, such as 101
  region        STRING   West or East
  sku_id        STRING   product code, such as SKU001
  category      STRING   Dairy, Bakery, Grocery or Produce
  total_qty     INT64    units sold
  total_amount  NUMERIC  sales amount

Example
Question: total sales per region on 2025-03-01
SQL: SELECT region, SUM(total_amount) AS total_sales
     FROM `retail-project.curated.daily_store_sku_sales`
     WHERE sale_date = '2025-03-01'
     GROUP BY region

Question: which store sold the most Dairy on 2025-03-02?
SQL:
```

The descriptions turn cryptic column names into plain meaning, and the example shows the style and dialect to follow. This is why data preparation matters so much: clear column names and simple views make the model's job far easier.

## 4. Generating the SQL

The model then writes the SQL. Two kinds of model can do it:

- A **sequence-to-sequence model** such as T5, fine-tuned for Text-to-SQL. It takes the question and the schema as input text and outputs SQL text. Your project used a pre-trained T5-based Text-to-SQL model from Hugging Face.
- A **large language model (LLM)**, given the schema-aware prompt above.

Either way, the output is only a suggestion. It must pass the guardrails before it touches the data.

## 5. Guardrails: keeping generated SQL safe

**Guardrails** are checks that every generated query must pass before it runs.

| Guardrail | What it prevents |
|---|---|
| **SELECT-only** | Queries that change or delete data |
| **One statement only** | A harmful second statement hidden after a semicolon |
| **Allow-listed tables** | Queries on tables the agent should not see |
| **Add a LIMIT** | Results with millions of rows |
| **BigQuery dry run** | Syntax errors and unknown columns, plus an estimate of bytes scanned, before anything runs |
| **Maximum bytes billed** | A query that would cost too much: BigQuery refuses to run it |
| **Timeout** | A query that runs too long |
| **Read-only account** | Even a query that slips through cannot change data |

Here is a guardrail function in plain Python:

```python
import re

ALLOWED_TABLES = {"clean_sales", "stores", "products"}
BLOCKED = re.compile(r"\b(insert|update|delete|merge|drop|create|alter|truncate|grant)\b", re.IGNORECASE)


def validate_sql(sql, max_rows=1000):
    """Return a safe version of the SQL, or raise ValueError with the reason."""
    sql = sql.strip().rstrip(";")
    if ";" in sql:
        raise ValueError("only one statement is allowed")
    if not re.match(r"(?is)\s*(select|with)\b", sql):
        raise ValueError("only SELECT queries are allowed")
    if BLOCKED.search(sql):
        raise ValueError("data-changing keywords are not allowed")
    tables = {t.lower() for t in re.findall(r"(?i)\b(?:from|join)\s+([a-z_][a-z0-9_]*)", sql)}
    cte_names = {n.lower() for n in re.findall(r"(?i)\b([a-z_][a-z0-9_]*)\s+as\s*\(", sql)}
    unknown = tables - ALLOWED_TABLES - cte_names
    if unknown:
        raise ValueError(f"unknown tables: {sorted(unknown)}")
    if not re.search(r"(?i)\blimit\s+\d+\s*$", sql):
        sql = f"{sql} LIMIT {max_rows}"   # never return millions of rows
    return sql


tests = [
    "SELECT store_id, SUM(amount) AS total FROM clean_sales GROUP BY store_id",
    "DELETE FROM clean_sales",
    "SELECT * FROM customers",
    "SELECT 1; DROP TABLE stores",
    "WITH t AS (SELECT * FROM clean_sales) SELECT COUNT(*) FROM t LIMIT 10",
]
for sql in tests:
    try:
        print("OK     ", validate_sql(sql))
    except ValueError as err:
        print("BLOCKED", err)
```

**Output:**

```text
OK      SELECT store_id, SUM(amount) AS total FROM clean_sales GROUP BY store_id LIMIT 1000
BLOCKED only SELECT queries are allowed
BLOCKED unknown tables: ['customers']
BLOCKED only one statement is allowed
OK      WITH t AS (SELECT * FROM clean_sales) SELECT COUNT(*) FROM t LIMIT 10
```

Regular expressions keep this example short. A production version should use a real SQL parser library, which understands quotes, comments and BigQuery's backtick names. The other guardrails come from BigQuery itself:

```python
from google.cloud import bigquery

client = bigquery.Client(project="retail-project")

def dry_run(sql):
    """Check the SQL and estimate its cost without running it."""
    config = bigquery.QueryJobConfig(dry_run=True, use_query_cache=False)
    job = client.query(sql, job_config=config)   # raises an error if the SQL is invalid
    return job.total_bytes_processed

sql = """SELECT store_id, SUM(total_amount) AS total_sales
FROM `retail-project.curated.daily_store_sku_sales`
WHERE sale_date = '2025-03-01'
GROUP BY store_id"""
print(f"This query will process {dry_run(sql)} bytes.")

# Run for real, with a cost limit (1 GB) and a time limit (60 seconds)
config = bigquery.QueryJobConfig(maximum_bytes_billed=1_000_000_000)
result_df = client.query(sql, job_config=config).result(timeout=60).to_dataframe()
```

**Example output (yours may look slightly different):**

```text
This query will process 1048576 bytes.
```

> ⚠️ **Common mistake:** Trusting generated SQL because it "looks right". Models write confident SQL with invented columns or missing filters. Every query must pass the guardrails, and the results must be tested against known answers.

## 6. The error-repair loop

Sometimes the first SQL fails the dry run, for example because of a wrong column name. Instead of giving up, the system can send the error message back to the model and ask for a corrected query, a few times at most. The diagram below shows this loop.

```mermaid
flowchart LR
    A["Question and schema"] --> B["Generate SQL"]
    B --> C{"Guardrails and<br/>dry run pass?"}
    C -->|"yes"| D["Run the query"]
    C -->|"no, attempts left"| E["Add the error<br/>to the prompt"]
    E --> B
    C -->|"no attempts left"| F["Ask the user<br/>to rephrase"]
```

Limit the attempts (for example, 3), so a hopeless question does not loop forever.

## 7. Evaluating Text-to-SQL

You need a **test set**: questions with known correct answers. Two ways to score it:

- **Exact match** compares the generated SQL text with the expected SQL. It is strict, because two different queries can both be right.
- **Execution accuracy** runs both queries and compares the results. If the rows match, the answer is correct. This is the fairer measure.

Your project used a test set of about 50 questions with known correct answers: you compared the agent's SQL results with the expected results, and checked the charts.

## 8. AI agents

An **AI agent** is a system where a model decides which actions to take to reach a goal. It has four parts:

- **Model:** the "brain" that reads the request and decides what to do next.
- **Tools:** functions the agent can call, such as "run SQL", "draw a chart" or "search documents".
- **Memory:** what it remembers: the conversation so far and earlier results.
- **Loop:** plan → act → observe, repeated until the task is done.

> 💡 **Analogy:** An AI agent is like a smart assistant who decides which tool to use, uses it, checks the result, and answers.

**Tool calling** is how a model uses tools. The application describes each tool to the model (its name, purpose and parameters). The model replies with a structured request, such as "call `run_sql` with this query". The application runs the tool and returns the result, and the model decides the next step or writes the final answer.

**Routing** is a simpler, more predictable pattern. A router looks at the request, here with an intent classifier, and sends it down a fixed path. Many production agents are routers, because their behavior is easy to test.

**Guardrails and human-in-the-loop:** an agent gets read-only access, allow-listed tools and cost limits, and every step is logged. For risky actions, such as changing data or sending a report to a client, a person approves before the agent acts.

> 📌 **Remember:** Agent = model + tools + memory + loop. A router agent sends each request down a fixed path chosen by its intent.

## 9. ai-analytics-agent as a simple agent

Your agent was a router agent with four tools in a fixed order: an intent classifier, a SQL generator, a BigQuery executor and a renderer. The diagram below shows its parts.

```mermaid
flowchart LR
    Q["Question in English"] --> C{"Intent classifier<br/>DistilBERT"}
    C -->|"out_of_scope"| R["Polite refusal"]
    C -->|"chart or table"| G["Text-to-SQL<br/>T5-based model"]
    G --> V["Checks<br/>SELECT only, tables,<br/>LIMIT, dry run"]
    V --> B[("BigQuery")]
    B --> T["Table<br/>Pandas DataFrame"]
    B --> M["Chart<br/>Matplotlib"]
```

The sequence diagram below follows one chart request.

```mermaid
sequenceDiagram
    participant U as Business user
    participant A as Agent
    participant C as Intent classifier
    participant S as Text-to-SQL model
    participant B as BigQuery
    U->>A: Plot daily sales for store 101
    A->>C: classify the question
    C-->>A: visualization
    A->>S: question plus table schema
    S-->>A: SQL query
    A->>A: run the guardrail checks
    A->>B: dry run, then run the query
    B-->>A: result rows
    A-->>U: Matplotlib line chart
```

## 10. A runnable skeleton with fake tools

This skeleton shows the router logic. Fake tools stand in for the real models, and an in-memory SQLite database with the practice data stands in for BigQuery. It reuses `validate_sql` from section 5, so put both in one file.

```python
import sqlite3

import pandas as pd

# A local stand-in for BigQuery: the practice data in an in-memory SQLite database
con = sqlite3.connect(":memory:")
for name in ["sales", "stores", "products"]:
    pd.read_csv(f"sample_data/{name}.csv").to_sql(name, con, index=False)
con.execute("""
    CREATE VIEW clean_sales AS
    SELECT DISTINCT s.* FROM sales s
    JOIN stores st ON s.store_id = st.store_id
    WHERE s.qty IS NOT NULL AND s.amount IS NOT NULL""")


def classify_intent(question):
    """Fake classifier: keyword rules stand in for the fine-tuned model."""
    q = question.lower()
    if any(word in q for word in ["plot", "chart", "graph"]):
        return "visualization"
    if any(word in q for word in ["sales", "units", "stock"]):
        return "table_query"
    return "out_of_scope"


def generate_sql(question):
    """Fake text-to-SQL model: one template per kind of question."""
    if "store" in question.lower():
        return ("SELECT st.store_name, SUM(s.amount) AS total_sales FROM clean_sales s "
                "JOIN stores st ON s.store_id = st.store_id "
                "GROUP BY st.store_name ORDER BY total_sales DESC")
    return "SELECT sale_date, SUM(amount) AS total_sales FROM clean_sales GROUP BY sale_date"
```

```python
def run_query(sql):
    return pd.read_sql_query(sql, con)


def render(intent, df):
    if intent == "visualization":   # the real agent draws it with Matplotlib
        return f"[line chart with {len(df)} points saved to chart.png]"
    return df.to_string(index=False)


def answer(question):
    intent = classify_intent(question)                  # 1. route by intent
    if intent == "out_of_scope":
        return "Sorry, I can only answer questions about sales data."
    sql = validate_sql(generate_sql(question))          # 2. generate SQL, 3. check it
    df = run_query(sql)                                  # 4. run it
    return render(intent, df)                            # 5. show the result


for q in ["Show total sales by store", "Plot daily sales", "Tell me a joke"]:
    print(f"Q: {q}\n{answer(q)}\n")
```

**Output:**

```text
Q: Show total sales by store
store_name  total_sales
 Riverside       1590.0
  Downtown       1520.0
  Lakeside       1380.0

Q: Plot daily sales
[line chart with 3 points saved to chart.png]

Q: Tell me a joke
Sorry, I can only answer questions about sales data.
```

Notice that the agent queries the view `clean_sales`, not the raw table. That is why the totals match the clean reference numbers (1,590.00, 1,520.00 and 1,380.00). Preparing clean, simple views was part of your work on the real agent. In the real version, each fake function is replaced by its real tool, and the code structure stays the same.

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "AI Agents, Text-to-SQL" in your skills, and "converts natural-language questions into SQL queries on Google BigQuery … Wrote Python scripts and BigQuery SQL queries to extract, clean, and prepare the datasets used by the agent, and validated its generated queries and outputs for accuracy."

Every part of these lines maps to this lesson. "Converts natural-language questions into SQL" is Text-to-SQL with a schema-aware input. "Prepare the datasets" is the clean views with clear column names. "Validated its generated queries and outputs" is the guardrails plus the test set of about 50 questions with known answers. The full project story, with likely follow-up questions, is in [Project: AI analytics agent](../13_Your_Projects_Explained/07_Project_AI_Analytics_Agent.md).

## Quick recap

- Text-to-SQL turns an English question into SQL; ambiguity, schema knowledge and safety make it hard.
- Schema-aware prompts give the model tables, column descriptions and few-shot examples.
- Guardrails: SELECT-only, one statement, allow-listed tables, LIMIT, dry run, maximum bytes billed, timeouts, read-only access.
- An error-repair loop feeds the error back to the model, with a limit on attempts.
- Execution accuracy compares query results; it is fairer than exact text match.
- An agent is a model with tools, memory and a plan-act-observe loop; tool calling connects the model to tools.
- ai-analytics-agent was a router agent: classifier → SQL generator → checks → BigQuery → table or chart.

## Check yourself

**1. Why does a schema-aware prompt include column descriptions, not only column names?**

<details>
<summary>Show answer</summary>

Names can be cryptic or ambiguous. Short descriptions, such as "total_amount: sales amount", tell the model what each column means, so it picks the right columns and writes fewer invented names.

</details>

**2. The model generates `DELETE FROM clean_sales`. Which guardrails stop it?**

<details>
<summary>Show answer</summary>

The SELECT-only check (and the blocked-keywords check) reject it before it runs. As a last line of defense, the agent's read-only account could not delete data anyway.

</details>

**3. Why is execution accuracy a fairer measure than exact match?**

<details>
<summary>Show answer</summary>

Different SQL texts can give the same correct result, for example with different aliases or join orders. Execution accuracy compares the results, so a correct query is not marked wrong just because it is written differently.

</details>

**4. What are the four parts of an AI agent?**

<details>
<summary>Show answer</summary>

A model that decides, tools it can call, memory of the conversation and results, and a loop of plan, act and observe.

</details>

**5. What does a BigQuery dry run give you before a query runs?**

<details>
<summary>Show answer</summary>

It checks that the SQL is valid (syntax, tables and columns) and estimates how many bytes the query would scan, without running it or costing money.

</details>

---
⬅️ Previous: [Intent classification](04_Intent_Classification.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](06_Cheat_Sheet.md)
