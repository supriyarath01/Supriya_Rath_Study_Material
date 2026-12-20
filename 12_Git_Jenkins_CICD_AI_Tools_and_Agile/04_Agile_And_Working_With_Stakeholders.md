# Agile and Working with Stakeholders

> **Group:** 12 · Git, Jenkins, CI/CD, AI Tools and Agile · **Lesson 4 of 4** · **Study time:** about 25 minutes
>
> **You will learn:**
> - Agile vs Waterfall, and how Scrum works: roles, artifacts and events in a 2-week sprint
> - how to write user stories, acceptance criteria and a Definition of Done for a pipeline
> - story points, Jira boards and Kanban, in brief
> - a checklist for gathering pipeline requirements from stakeholders
> - a step-by-step way to troubleshoot a data issue, and how to write a clear status update

## 1. The big picture, in plain words

**Agile** is a way of working where a team delivers software in small pieces, gets feedback often, and adjusts its plan as it learns. The opposite, older approach is **Waterfall**: plan everything up front, build it all, then deliver once at the end.

> 💡 **Analogy:** Waterfall is printing a full route before a long drive and following it even when a road is closed. Agile is using a GPS that recalculates every few minutes as conditions change.

| | Waterfall | Agile |
|---|---|---|
| Planning | All up front | A little at a time, every sprint |
| Delivery | Once, at the end | Small working pieces, every few weeks |
| Changing requirements | Expensive and resisted | Expected and welcomed |
| Customer feedback | Late | Continuous |
| Risk | Problems found late | Problems found early |
| Fits | Fixed, well-understood projects | Changing needs, like most data work |

## 2. Scrum: roles, artifacts and events

**Scrum** is the most common Agile framework. Work happens in **sprints**: fixed time boxes, commonly 2 weeks, that each end with a usable increment.

| Roles | Job |
|---|---|
| **Product Owner** | Decides what is most valuable; owns and orders the backlog |
| **Scrum Master** | Helps the team follow Scrum and removes blockers |
| **Developers** | The people who build the work: data engineers, testers and others |

| Artifacts | What it is |
|---|---|
| **Product backlog** | The ordered list of everything the product might need |
| **Sprint backlog** | The items chosen for this sprint, plus the plan to deliver them |
| **Increment** | The finished, usable work at the end of the sprint |

The diagram shows the Scrum events in one sprint.

```mermaid
flowchart LR
    A["Product backlog"] --> B["Sprint planning<br/>choose the work"]
    B --> C["Sprint backlog"]
    C --> D["2-week sprint<br/>daily scrum each day"]
    D --> E["Sprint review<br/>show the work"]
    E --> F["Retrospective<br/>improve the process"]
    F --> B
```

- **Sprint planning:** the team picks backlog items it can finish in the sprint.
- **Daily scrum** (stand-up, about 15 minutes): what I did yesterday, what I will do today, what is blocking me.
- **Sprint review:** show the finished work to stakeholders and collect feedback.
- **Sprint retrospective:** discuss how the team worked and agree on improvements.

## 3. User stories and acceptance criteria

A **user story** describes a need from the user's point of view: "As a [type of user], I want [goal], so that [reason]."

> **Story:** As a replenishment planner, I want daily store-SKU sales ready by 6 AM, so that I can plan stock for every store before the stores open.

**Acceptance criteria** are the testable conditions that must be true for the story to be accepted:

1. The curated table has one row per store, SKU and business date.
2. Every expected store has data for the date, or the gap is reported.
3. Rows with missing values or unknown stores go to quarantine with a reason; none are silently dropped.
4. The curated total amount matches the total of the valid raw rows within 0.01.
5. The data is ready by 6 AM every day.

Good criteria are specific and checkable. Notice that most of them turn directly into **validation rules** in a SQL validation script.

### Story points and planning poker (brief)

**Story points** measure a story's relative effort and uncertainty, not hours. A common scale is the Fibonacci-like series 1, 2, 3, 5, 8, 13. In **planning poker**, each team member shows a card with their estimate at the same time, so nobody is swayed by others; big differences start a short discussion. Over a few sprints, the team learns its **velocity**: how many points it usually finishes per sprint.

## 4. Jira boards, Definition of Done, and Kanban

**Jira** is a tool for tracking work items (stories, tasks, bugs) and showing them on a board. The diagram shows a typical board flow.

```mermaid
flowchart LR
    A["To Do"] --> B["In Progress"]
    B --> C["Code Review"]
    C --> D["Testing"]
    D --> E["Done"]
```

The **Definition of Done (DoD)** is the team's shared checklist for calling any item done. For a pipeline story it might be:

- [ ] Code is merged to `main` after a pull request review
- [ ] Unit tests pass in CI, including edge cases (duplicates, nulls, unknown keys)
- [ ] The job ran successfully in dev on sample dates
- [ ] The validation SQL passes on the output
- [ ] Logging and alerts are in place for failures
- [ ] Documentation and the run book are updated
- [ ] The product owner accepted the story against its acceptance criteria

> 📌 **Remember:** Acceptance criteria are specific to one story. The Definition of Done applies to every story.

**Kanban** (brief) is another Agile method. There are no sprints: work flows continuously across the board, and the team limits how many items can be "in progress" at once (a **WIP limit**). It suits support and operations work, such as handling data issues as they arrive.

## 5. Gathering requirements for a pipeline

Before building a pipeline, ask the stakeholders these questions. Missing even one leads to rework later.

| Area | Questions to ask |
|---|---|
| **Sources** | Which systems send the data? Files, database, API or stream? Who owns each source? |
| **Frequency** | How often does data arrive? When exactly? What if it is late? |
| **Volume** | How many rows and how much data per day? Expected growth? |
| **Business rules** | How is each output column defined? What counts as invalid? How are duplicates and corrections handled? |
| **Output** | Which tables or files, at which grain, in which format, and where? |
| **SLA** | By when must the data be ready? What happens if it is late? |
| **Validation rules** | Which checks prove the output is correct? What tolerance is acceptable? |
| **Owners and contacts** | Who approves changes? Who gets alerts? Who fixes source problems? |

Write the answers down, turn them into user stories with acceptance criteria, and confirm them with the stakeholders before building.

> 🎯 **Interview tip:** If asked "How do you gather requirements?", name the checklist areas, then add: "I write the answers as acceptance criteria and turn them into validation rules, so we can prove the pipeline meets them."

## 6. Troubleshooting a data issue, step by step

When a stakeholder says "the numbers look wrong", a calm, fixed method finds the cause fastest. The diagram shows the steps.

```mermaid
flowchart LR
    A["Reproduce<br/>the issue"] --> B["Check<br/>the inputs"]
    B --> C["Read<br/>the logs"]
    C --> D["Isolate<br/>the step"]
    D --> E["Fix"]
    E --> F["Validate"]
    F --> G["Communicate"]
```

1. **Reproduce:** get the exact report, store, date and number that looks wrong, and see it yourself.
2. **Check the inputs:** did the raw files arrive, complete and once? Compare row counts with the source.
3. **Read the logs:** job status, warnings, quarantine counts, any retries or re-runs.
4. **Isolate the step:** compare row counts and totals after each step (read, clean, dedupe, join, aggregate) to find where the numbers change.
5. **Fix:** correct the code, the rule, or the data, and add a test or a validation rule so it cannot happen silently again.
6. **Validate:** re-run the affected dates and run the validation checks.
7. **Communicate:** tell the stakeholders what happened, what was fixed, and what changed to prevent it.

Your validation work gives a real example. Validation once showed one store's sales doubled for a day. The cause was at the input step: the store system had resent its file. The fix was a new rule in the pipeline: keep the latest record per sale_id. The SQL pattern is in [Window functions](../03_SQL_and_MySQL/05_Window_Functions.md).

## 7. Writing a clear status or incident update

A good update is short, factual and tells readers what they need to do. Use this shape:

- **What happened:** the impact, in business words.
- **Cause:** one or two sentences.
- **Fix and current status:** what was done, and whether data is now correct.
- **Next steps:** prevention, and any action needed from the reader.

An example, written for the practice dataset:

```text
Subject: Sales for 2025-03-02 corrected (store 103)

What happened: Store 103's sales for 2025-03-02 were overstated by 540.00,
because one sales row arrived twice in the daily file.
Cause: the duplicate row was not removed before aggregation.
Fix: we removed the duplicate and re-ran 2025-03-02. Store 103's total is now
1,590.00 for the three days, and all validation checks pass.
Next steps: a duplicate-key check now runs every day. No action is needed from you.
```

> ⚠️ **Common mistake:** Sending a long technical story with no impact or next step. Stakeholders first need to know: is my data right now, and do I need to do anything?

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Collaborated with client stakeholders and the analytics team to gather requirements, troubleshoot data issues, and deliver accurate, timely data for business decisions."

In your project, you have regular calls with the client's stakeholders in planning and reporting, and with the analytics team. The team works in 2-week Agile sprints and tracks work in Jira. You turn requirements into acceptance criteria and validation rules, and you troubleshoot data issues, like the day one store's sales doubled because its file was resent. Behavioral stories built on this line are in [Behavioral questions from your CV](../13_Your_Projects_Explained/08_Behavioral_Questions_From_Your_CV.md).

## Quick recap

- Agile delivers small increments with frequent feedback; Waterfall plans everything up front and delivers once.
- Scrum: Product Owner, Scrum Master, Developers; product backlog, sprint backlog, increment; planning, daily scrum, review, retrospective; sprints of commonly 2 weeks.
- User stories: "As a… I want… so that…", with specific, testable acceptance criteria.
- Story points estimate relative effort; planning poker avoids anchoring; velocity is points per sprint.
- Definition of Done applies to every story; Kanban flows continuously with WIP limits.
- Requirements checklist: sources, frequency, volume, business rules, output, SLA, validation rules, owners.
- Troubleshoot: reproduce → inputs → logs → isolate → fix → validate → communicate.
- Status updates: what happened, cause, fix and status, next steps.

## Check yourself

**1. Name the three Scrum roles and the four Scrum events.**

<details>
<summary>Show answer</summary>

Roles: Product Owner, Scrum Master, Developers. Events: sprint planning, daily scrum, sprint review, sprint retrospective (all inside the sprint).

</details>

**2. What is the difference between acceptance criteria and the Definition of Done?**

<details>
<summary>Show answer</summary>

Acceptance criteria are the specific conditions one story must meet. The Definition of Done is the team's general checklist that every story must meet, such as review, tests and documentation.

</details>

**3. Write a user story for a planner who needs daily sales by 6 AM.**

<details>
<summary>Show answer</summary>

"As a replenishment planner, I want daily store-SKU sales ready by 6 AM, so that I can plan stock for every store before the stores open."

</details>

**4. A planner says one store's total looks doubled for yesterday. What are your first three steps?**

<details>
<summary>Show answer</summary>

Reproduce it (find the exact store, date and number), check the inputs (did the store's file arrive twice or with repeated rows?), and read the job logs and validation results for that run.

</details>

**5. What four parts should a status update have?**

<details>
<summary>Show answer</summary>

What happened (impact), the cause, the fix and current status, and the next steps.

</details>

---
⬅️ Previous: [AI coding assistants](03_AI_Coding_Assistants.md) · 🏠 [Group home](README.md) · ➡️ Next: [Git, Jenkins and Agile cheat sheet](05_Cheat_Sheet.md)
