# Git, Jenkins, CI/CD, AI Tools and Agile: Interview Questions and Answers

> **Group:** 12 · Git, Jenkins, CI/CD, AI Tools and Agile · **Study time:** about 15 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is Git, and how is it different from GitHub?

**Answer:** Git is a version control tool that records every change to the code on my machine, with full history and branches. GitHub is a website that hosts Git repositories and adds collaboration features like pull requests, code review and access control. Git works offline; GitHub is the shared place the team pushes to.

### Q2. What is the staging area in Git?

**Answer:** It is the area between my working files and the repository, where I place the changes for the next commit with `git add`. It lets me commit only part of my changes, so each commit holds one logical change.

### Q3. What is the difference between `git fetch` and `git pull`?

**Answer:** `git fetch` downloads new commits from the remote but does not touch my files or current branch. `git pull` does a fetch and then merges those commits into my branch. I use fetch when I want to look before I merge.

### Q4. Why do teams use feature branches?

**Answer:** So that `main` always stays working and deployable. Each change is built on its own branch, reviewed in a pull request, tested by CI, and only then merged. Several people can work in parallel without breaking each other's work.

### Q5. What is a pull request?

**Answer:** A request to merge my branch into another branch, usually `main`. Teammates review the changes and comment line by line, and automated checks run the tests. It is merged only after the checks pass and a reviewer approves.

### Q6. What is the difference between continuous integration, continuous delivery and continuous deployment?

**Answer:** Continuous integration means every change is merged often and automatically built and tested. Continuous delivery adds that every passing change is ready to release, with a manual approval before production. Continuous deployment removes that approval: every passing change goes to production automatically.

### Q7. What is Jenkins?

**Answer:** Jenkins is an open-source automation server for CI/CD. A controller stores the configuration and schedules builds, and agents run the actual steps. Pipelines are written as code in a Jenkinsfile kept in Git, and plugins add features like Git integration, credentials and test reports.

### Q8. What is Agile, and how is it different from Waterfall?

**Answer:** Agile delivers software in small increments with frequent feedback and adjusts the plan as it learns. Waterfall plans everything up front and delivers once at the end. Agile finds problems early and handles changing requirements, which is common in data work.

### Q9. What are the roles and events in Scrum?

**Answer:** The roles are the Product Owner, who orders the backlog by value, the Scrum Master, who helps the team and removes blockers, and the Developers, who build the work. The events are sprint planning, the daily scrum, the sprint review and the retrospective, all inside a sprint of commonly two weeks.

## Level 2: Working knowledge

### Q10. What is the difference between merge and rebase?

**Answer:** Merge joins two branches with a merge commit and keeps the true history. Rebase replays my commits on top of another branch, giving a straight history but new commit IDs. I rebase only my own unshared branch, for example before opening a pull request, and never a branch others use.

### Q11. What is the difference between `git reset` and `git revert`?

**Answer:** `git reset` moves the branch back to an earlier commit and rewrites history, so I use it only for local, unpushed work. `git revert` creates a new commit that undoes an old one and keeps history intact, so it is the safe way to undo something already pushed to a shared branch.

### Q12. How do you resolve a merge conflict?

**Answer:** Git marks the conflicting lines with `<<<<<<<`, `=======` and `>>>>>>>`. I decide the correct content, talking to the other author if needed, edit the file and remove the markers, then `git add` the file and `git commit` to finish the merge. Finally I run the tests again.

### Q13. What do `git stash` and `git cherry-pick` do?

**Answer:** `git stash` saves my unfinished changes aside and cleans the working directory, for example to switch branches for an urgent fix; `git stash pop` brings them back. `git cherry-pick` copies one specific commit from another branch onto the current branch, for example a hotfix that must also go to a release branch.

### Q14. What is a declarative Jenkinsfile?

**Answer:** It is a pipeline defined as code in a fixed structure: `pipeline`, `agent` for where to run, `environment` for variables, `stages` with `steps`, and `post` for actions after the run, like publishing test reports or alerting on failure. Because it is in Git, the build process is versioned and reviewed like the code.

### Q15. What triggers a Jenkins build?

**Answer:** The best trigger is a webhook from GitHub on every push or pull request. Jenkins can also poll the repository on a schedule, run on a cron schedule, or be started manually. In the Jenkinsfile, `when { branch 'main' }` can limit deploy stages to the main branch.

### Q16. How do you handle secrets in a CI/CD pipeline?

**Answer:** Never in the code or the Jenkinsfile, because they would stay in Git history. I store them in Jenkins credentials or a secret manager and inject them only at runtime. For Google Cloud, the best option is a service account attached to the agent with only the roles it needs, so no key file exists at all.

### Q17. What are a user story, acceptance criteria and the Definition of Done?

**Answer:** A user story states a need as "As a user, I want a goal, so that a reason". Acceptance criteria are the testable conditions that this one story must meet, like "data ready by 6 AM for every store". The Definition of Done is the team's checklist for every story, such as code reviewed, tests passing and documentation updated.

### Q18. What are story points?

**Answer:** Story points estimate the relative effort and uncertainty of a story, not hours, usually on a scale like 1, 2, 3, 5, 8, 13. In planning poker everyone reveals their estimate at the same time, and big differences start a discussion. Over time the team's velocity, points per sprint, helps planning.

## Level 3: Advanced and scenario questions

### Q19. How do you test PySpark code in a CI pipeline?

**Answer:** I keep each transformation in a function that takes and returns DataFrames. With pytest, a session-scoped fixture starts a local SparkSession once, and each test builds tiny data with the edge cases: a duplicate, a null, an unknown key. It asserts the exact result. Jenkins runs these tests on every change, so a broken rule fails before merging.

### Q20. A deployment last night broke the daily job. What do you do?

**Answer:** First I stop the damage: I roll back by redeploying the previous good version, from the last Git tag or by reverting the bad commit through the pipeline. Then I re-run the affected business dates; the job is idempotent, so re-runs replace only those dates. After the validation checks pass, I inform the stakeholders, and I add a test that would have caught the problem.

### Q21. You notice a service-account key was committed to Git. What do you do?

**Answer:** I treat it as leaked: I disable the key and create a new one at once, because deleting the file does not remove it from history. I tell the team lead, add the file pattern to `.gitignore`, and move the pipeline to an attached service account or a secret store so no key file is needed.

### Q22. How do you use AI coding assistants responsibly?

**Answer:** I use them for first drafts, error explanations, tests and documentation, with prompts that give the schema, sample rows and expected output. I review every line, run tests on edge cases, and compare results with known numbers. I never paste client data, credentials or confidential code into tools the company has not approved.

### Q23. A stakeholder says yesterday's numbers look wrong. How do you troubleshoot?

**Answer:** I follow a fixed path: reproduce the exact number, check that the inputs arrived complete and only once, read the job logs and validation results, then compare counts and totals after each step to isolate where the numbers change. After the fix, I re-run the date, validate, and send a short update with the impact, cause, fix and next steps.

### Q24. Requirements keep changing in the middle of a sprint. How do you handle it?

**Answer:** I bring the change to the Product Owner rather than silently absorbing it. If it is urgent, the team agrees what to drop from the sprint; otherwise it goes into the backlog for the next sprint planning. I write the change down as clear acceptance criteria, so everyone agrees on what "done" means.

## Questions about your CV

### Q25. Describe the CI/CD setup in your Fairway Stores project.

**Answer:** Our pipeline code lives in Git, and Jenkins CI/CD runs the tests and copies the job code to `gs://retail-code/`. The Dataproc workflow template runs the job from there, and Cloud Scheduler triggers it every day at about 2 AM. So a change reaches the daily run only after it has passed the tests, in the same controlled way every time.

### Q26. How do you work with stakeholders in your current role?

**Answer:** I have regular calls with the client's stakeholders in planning and reporting, and with the analytics team. We work in 2-week Agile sprints and track work in Jira. I turn their requirements into acceptance criteria and validation rules, so we can prove the data meets them, and I troubleshoot data issues they raise.

### Q27. Tell me about a data issue you troubleshot.

**Answer:** Our BigQuery validation once showed that one store's sales had doubled for a day. When I checked the inputs, I found that the store system had resent its file, so the same sales arrived twice. Because the validation caught it, the data was not used downstream until we checked it. It led to a new rule in the pipeline: keep the latest record per sale_id.

### Q28. Do you use AI tools in your work?

**Answer:** Yes. I use tools like GitHub Copilot, Cursor, Claude and ChatGPT to draft PySpark and SQL code, explain errors, and write tests and documentation faster. I treat the output as a first draft: I read every line, run the tests, and compare results with known numbers. I never share client data or credentials with tools the company has not approved.

---
⬅️ Previous: [Git, Jenkins and Agile cheat sheet](05_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Your Projects Explained](../13_Your_Projects_Explained/README.md)
