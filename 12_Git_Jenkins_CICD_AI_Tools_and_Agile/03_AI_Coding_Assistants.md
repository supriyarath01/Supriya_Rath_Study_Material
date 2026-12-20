# AI Coding Assistants

> **Group:** 12 · Git, Jenkins, CI/CD, AI Tools and Agile · **Lesson 3 of 4** · **Study time:** about 15 minutes
>
> **You will learn:**
> - what GitHub Copilot, Cursor, Claude and ChatGPT are
> - how a data engineer uses them, and how to write a good prompt
> - the risks: wrong code, made-up functions, and data privacy
> - how to verify AI-generated code, and how to answer "Do you use AI tools?"

## 1. The big picture, in plain words

An **AI coding assistant** is a tool built on a large language model that suggests, writes and explains code from plain-English requests. Used well, it saves time on routine work. Used carelessly, it produces confident code that is subtly wrong. Interviewers now ask about these tools often, and they want to hear that you use them **with judgment**.

> 💡 **Analogy:** An AI assistant is like a fast, eager junior colleague. It drafts quickly and knows a lot, but it sometimes makes things up, so you review everything it hands you before it goes anywhere near production.

## 2. The four tools on your CV

| Tool | What it is |
|---|---|
| **GitHub Copilot** | An assistant inside the code editor (such as VS Code) that suggests code as you type and answers questions in a chat panel |
| **Cursor** | A code editor built around AI, which can read your whole project and make changes across several files |
| **Claude** | Anthropic's AI assistant, used in chat or inside tools, strong at reading long code and explaining it |
| **ChatGPT** | OpenAI's chat assistant, used to draft code, explain errors and talk through designs |

## 3. How a data engineer uses them

- **Drafting code:** a first version of a PySpark transformation, a SQL query, or a test.
- **Explaining errors:** paste a stack trace (with private details removed) and ask what it means.
- **Writing tests and documentation:** edge-case test data, docstrings, README sections.
- **Regex and small utilities:** patterns to parse file names like `sales_2025-03-01.csv`.
- **Refactoring:** splitting a long function into small, testable functions.
- **Learning:** "explain what `spark.sql.shuffle.partitions` does" while you read the official docs.

## 4. Writing a good prompt

The assistant only knows what you tell it. A good prompt gives the **schema**, **sample rows**, **constraints** and the **expected output**:

```text
I have a PySpark DataFrame sales_df with columns:
sale_id INT, sale_date DATE, store_id INT, sku_id STRING, qty INT, amount DECIMAL(10,2).
Sample rows:
7, 2025-03-02, 103, SKU005, 3, 540.00
7, 2025-03-02, 103, SKU005, 3, 540.00
8, 2025-03-03, 101, SKU002, NULL, NULL
Task: remove exact duplicates, then put rows with a NULL qty or amount into a
separate quarantine DataFrame. Use only built-in functions (no Python UDFs).
Expected: sale 7 appears once in the clean output; sale 8 is in quarantine.
Return the code with short comments.
```

Compare that with "write code to clean sales data", which forces the tool to guess the columns and the rules.

> 📌 **Remember:** Context, constraints, example, expected result. The more precise the prompt, the less you have to fix.

## 5. The risks

- **Wrong but confident code.** The code runs but does the wrong thing. For example, an assistant may suggest truncating to 2 decimals with `F.floor(F.col("safety_stock_qty") * 100) / 100`. It looks right, but the float trap turns 1.13 into 1.12. Only a test with a value like 1.13 catches it.
- **Made-up functions or options.** The tool may invent a function name or a config setting that does not exist, or use an old API version.
- **Security and data privacy.** Anything you paste may leave the company. **Never paste client data, credentials, keys, or confidential code into a tool the company has not approved.** Use only approved tools, and use made-up sample rows like the ones above.
- **Licensing and ownership.** Follow your company's rules about using generated code.
- **Skills fade.** If you accept code you do not understand, you cannot debug it at 3 AM.

> ⚠️ **Common mistake:** Pasting a real production file or a stack trace that contains a client name, a bucket path with client data, or a password. Remove or replace every sensitive detail first, or do not paste it at all.

## 6. Always verify

Treat AI output like a pull request from a new teammate:

1. **Read and understand every line.** If you cannot explain it, do not use it.
2. **Run the tests**, and add a test for the edge cases the tool may have missed: nulls, duplicates, empty input, values like 1.13.
3. **Compare results** with a known answer, for example the reference numbers of a sample dataset or yesterday's validated output.
4. **Check performance and cost:** look at the Spark plan, or do a BigQuery dry run to see the bytes a generated query would scan.
5. **Check the official documentation** for any function or setting you do not recognize.

## 7. Answering "Do you use AI tools?"

> 🧾 **On your CV:** "Tools & Methodologies: Git, Jenkins, CI/CD, Copilot, Cursor, Claude, ChatGPT, Agile Methodologies"

A model answer, in your own words:

> "Yes. I use tools like GitHub Copilot, Cursor, Claude and ChatGPT to draft PySpark and SQL code, explain error messages, and write tests and documentation faster. I treat the output as a first draft: I read every line, run the tests, and compare the results with known numbers before anything is merged. I never paste client data, credentials or confidential code into tools the company has not approved; I use made-up sample rows instead. For example, generated truncation code can hit the float trap, where 1.13 becomes 1.12, so I always test edge cases like that."

> 🎯 **Interview tip:** Interviewers are checking two things: that you are productive with modern tools, and that you stay responsible for the code. Show both: name a concrete use, then name how you verify.

## Quick recap

- AI coding assistants (GitHub Copilot, Cursor, Claude, ChatGPT) draft, explain and refactor code from plain-English requests.
- Data engineers use them for PySpark and SQL drafts, error explanations, tests, docs, regex and refactoring.
- Good prompts give schema, sample rows, constraints and the expected output.
- Risks: wrong but confident code, invented functions, data leaks, licensing, and fading skills.
- Never paste client data, credentials or confidential code into unapproved tools.
- Verify everything: read it, test it, compare results, check cost, check the docs.

## Check yourself

**1. What four things make a prompt for code good?**

<details>
<summary>Show answer</summary>

The schema (columns and types), a few sample rows, the constraints (rules, things to avoid such as UDFs), and the expected output.

</details>

**2. An assistant suggests `F.floor(F.col("x") * 100) / 100` to keep 2 decimals. What could go wrong, and how would you catch it?**

<details>
<summary>Show answer</summary>

The float trap: in binary, 1.13 × 100 is 112.99999999999999, so 1.13 becomes 1.12. A unit test with the value 1.13 catches it. The fix is to cast to a decimal type before truncating.

</details>

**3. What must you never paste into an AI tool?**

<details>
<summary>Show answer</summary>

Client data, credentials or keys, and confidential code, unless the company has approved the tool for that use. Use made-up sample data instead.

</details>

**4. Give three ways to verify AI-generated SQL.**

<details>
<summary>Show answer</summary>

Read and understand every line; run it on a sample with known answers and compare the results; and check the cost, for example with a BigQuery dry run to see the bytes it would scan.

</details>

---
⬅️ Previous: [CI/CD and Jenkins](02_CI_CD_And_Jenkins.md) · 🏠 [Group home](README.md) · ➡️ Next: [Agile and working with stakeholders](04_Agile_And_Working_With_Stakeholders.md)
