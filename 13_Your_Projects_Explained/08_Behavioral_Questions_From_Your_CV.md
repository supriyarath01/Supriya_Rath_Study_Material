# Behavioral Questions From Your CV

> **Group:** 13 · Your Projects Explained · **Lesson 8 of 8** · **Study time:** about 30 minutes
>
> **You will learn:**
> - the STAR method for answering "Tell me about a time when..." questions
> - eight ready STAR stories, built only from your CV and your real project facts
> - which story to use for the ten most common behavioral questions

## 1. The STAR method

**Behavioral questions** ask about your past behavior, because it predicts how you will work: "Tell me about a time when you solved a difficult problem." The best way to answer is the **STAR method**:

- **Situation:** where and when; the background in one or two sentences.
- **Task:** what needed to be done, and what your responsibility was.
- **Action:** what *you* did, step by step. This is the longest part.
- **Result:** how it ended, and what you learned.

```mermaid
flowchart LR
    S["Situation<br/>the background"] --> T["Task<br/>what was needed"]
    T --> A["Action<br/>what you did"]
    A --> R["Result<br/>outcome and lesson"]
```

> 💡 **Analogy:** A STAR answer is like a short news report: what was happening, what needed doing, what you did, and how it ended.

Four rules make STAR answers strong:

1. Say "I" for your own actions. Say "we" only for real team work.
2. Spend about half of the answer on the Action.
3. End with a result and a lesson, not with the action.
4. Keep it to one or two minutes. The interviewer will ask for more if they want it.

> 🎯 **Interview tip:** Every story below uses only facts from your CV and your project files. Learn the stories, but tell them in your own words, and if you have a different real example that fits better, use your real one.

## 2. Story 1: Gathering requirements with client stakeholders

- **Situation:** My pipelines at Intelligic feed Fairway Stores' replenishment planning and reporting. What "correct data" means is decided by the client's stakeholders, not by us.
- **Task:** Turn the needs of the planning and reporting stakeholders into something the team could build and check.
- **Action:** In regular calls with the planning and reporting stakeholders and the analytics team, I asked how they use the data, when they need it, and which business rules it must follow. I wrote their needs down as acceptance criteria for our two-week sprints in Jira. Then I turned each business rule into a validation check, such as "quantity must be greater than zero" and "every expected store must have data for the date".
- **Result:** We built what was agreed, and the same rules are checked automatically after every run. Requirements became tests, not just notes.

## 3. Story 2: Troubleshooting a data issue

- **Situation:** One morning, the validation for the daily sales job failed: one store's sales for one day came out doubled, although the job had finished without errors.
- **Task:** Find the cause and fix it before the planners used the data.
- **Action:** I compared the raw files with the curated output for that store and date, and found the store's system had resent its file, so the same sales arrived twice. Our deduplication removed only exact duplicate rows, so the resent copies got through. I added the rule to keep the latest record per sale_id, re-ran that day (the job is idempotent, so a re-run only replaces that day), and checked that the validation passed.
- **Result:** The planners received correct data, and a resent file can no longer double a store's sales.

## 4. Story 3: Building validation that catches mismatches

- **Situation:** A PySpark job can finish "successfully" and still produce wrong data, for example with a missing store or duplicated sales. Our data drives stock orders, so silent errors are costly.
- **Task:** Make sure every pipeline's output matches the business requirements before anyone uses it.
- **Action:** I created a dedicated SQL validation script for every PySpark ETL job and ran it in BigQuery after the job. Each script reconciles row counts with the raw input and checks for duplicates, nulls in key columns, business rules, total amounts, store coverage and the date partition. Results go to a results table, and an ASSERT stops the data from being used downstream until the team checks it.
- **Result:** Mismatches are caught before the data is used downstream; the doubled-sales case in Story 2 is one example.

## 5. Story 4: Delivering the Precision Truncate change safely

- **Situation:** In the Safety Stock merger, which runs after forecasting, the forecast and safety stock values had long decimals, like 4.918273645123. Planners need only 2 decimals, and the long values made files bigger and comparisons noisy.
- **Task:** Standardize the values to 2 decimals by truncation, the rule agreed with the client, without breaking anything downstream.
- **Action:** I found that the obvious code falls into a floating-point trap: 1.13 becomes 1.12. So I implemented decimal-safe truncation in Spark: cast to a decimal type first, then cut, and store as DECIMAL(18,2). I ran the old and the new code on the same input and compared them in BigQuery: the same row count, every value within 0.01, no new nulls, and the totals compared.
- **Result:** The output for this table became about 25% smaller, with no rows lost, and planners got clean 2-decimal values.

## 6. Story 5: Learning a new tool fast

- **Situation:** Databricks is on my CV and widely used, while my production Spark work runs on Dataproc.
- **Task:** Become productive on Databricks quickly, building on what I already know.
- **Action:** I started from what stays the same: Databricks runs the same Apache Spark. I mapped each part of my GCP pipeline to its Databricks equivalent, and practiced hands-on in Databricks Free Edition: Delta tables in bronze, silver and gold, MERGE for late corrections, time travel, OPTIMIZE, Auto Loader and jobs.
- **Result:** I can explain both platforms and move a Spark pipeline design between them. The approach (anchor on what you know, map the differences, practice hands-on) is how I learn any new tool.

> ⚠️ **Common mistake:** Claiming more than you did. Tell this story with only the Databricks features you have really practiced; interviewers often ask one detailed follow-up question.

## 7. Story 6: Meeting the daily-load deadline

- **Situation:** The daily load took about 50 minutes and sometimes failed, which meant re-runs and data arriving late for planners who work early in the morning.
- **Task:** Make the load faster and more reliable.
- **Action:** I used the Spark UI to find the slowest stages and the biggest shuffles. I broadcast the small store and product tables, read only the needed dates and columns, replaced Python UDFs with built-in functions, cached a DataFrame used twice, tuned the shuffle partitions, and repartitioned before writing. In BigQuery, I moved reports to partitioned, clustered and pre-aggregated tables.
- **Result:** The daily load went from about 50 to about 30 minutes, with fewer failed runs and re-runs, and report queries scan much less data.

## 8. Story 7: A small mistake and what you learned

- **Situation:** In the daily sales job, my first deduplication removed only exact duplicate rows. I assumed a duplicate would always be an identical row.
- **Task:** Each sale had to be counted exactly once.
- **Action:** When the validation flagged one store's sales doubled for a day, I traced it to a resent file and owned the flaw in my design. I changed the rule to keep the latest record per sale_id, re-ran the day, and confirmed the checks passed.
- **Result:** No wrong data reached the planners, because the validation caught it first. My lesson: define duplicates by the business key, not by the whole row, and always ask "what if the source sends this twice?" when designing a pipeline.

> 📌 **Remember:** A good "mistake" story is small, owned honestly, fixed quickly, and ends with a lesson you still use.

## 9. Story 8: Working with the analytics team

- **Situation:** The analytics team and the reporting dashboards read our curated data through BigQuery, so their work depends on ours.
- **Task:** Give them data that is accurate, on time and easy to use.
- **Action:** I joined regular calls with the analytics team and the client's stakeholders to understand what they needed. We delivered curated data at one clear grain, store, SKU and day, partitioned by date, so their queries stay simple and cheap. When numbers looked wrong, as in the doubled-sales case, I explained the cause and the fix and re-ran the day.
- **Result:** The analytics team and the dashboards get accurate, timely data for business decisions, and they know how to reach us when something looks off.

## 10. Which story for which question

| Common behavioral question | Story to use |
|---|---|
| Tell me about a difficult problem you solved. | Story 2 (troubleshooting) |
| Tell me about a mistake you made. | Story 7 (the deduplication flaw) |
| How do you gather and handle requirements? | Story 1 (stakeholders) |
| Tell me about a time you improved a process. | Story 6 (daily-load deadline) |
| How do you make sure your data is correct? | Story 3 (validation) |
| Tell me about a change you delivered carefully. | Story 4 (Precision Truncate) |
| Tell me about a time you learned something quickly. | Story 5 (Databricks) |
| Tell me about working under time pressure. | Story 6 (daily-load deadline) |
| Tell me about working with another team. | Story 8 (analytics team) or Story 1 |
| What achievement are you most proud of? | Story 4 or Story 3: choose the one you tell best |

## Quick recap

- Use STAR: Situation, Task, Action, Result; spend half the time on the Action.
- Say "I" for your actions, and end every story with a result and a lesson.
- Your eight stories cover stakeholders, troubleshooting, validation, careful delivery, learning, performance, a mistake, and teamwork.
- The doubled-sales case supports three stories: troubleshooting, validation and the mistake.
- Use only facts you can defend in a follow-up question.

## Check yourself

**1. What do the four letters of STAR stand for, and which part should be the longest?**

<details>
<summary>Show answer</summary>

Situation, Task, Action, Result. The Action should be the longest part, about half of the answer.

</details>

**2. Tell Story 2 out loud in under two minutes. What is its lesson?**

<details>
<summary>Show answer</summary>

Validation caught one store's sales doubled by a resent file; you traced it, added "keep the latest record per sale_id", re-ran the day, and the checks passed. Lesson: define duplicates by the business key, and keep independent validation.

</details>

**3. An interviewer asks, "Tell me about a time you learned something new quickly." Which story, and what must you be careful about?**

<details>
<summary>Show answer</summary>

Story 5 (Databricks). Mention only the features you have really practiced, because the interviewer may ask a detailed follow-up.

</details>

**4. Why is Story 7 a good answer to "Tell me about a mistake"?**

<details>
<summary>Show answer</summary>

It is a real, small design flaw, you owned it, fixed it quickly, no wrong data reached users, and it ends with a lesson you still apply: define duplicates by the business key.

</details>

---
⬅️ Previous: [Project: AI analytics agent](07_Project_AI_Analytics_Agent.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Final Revision and Mock Interviews](../14_Final_Revision_and_Mock_Interviews/README.md)
