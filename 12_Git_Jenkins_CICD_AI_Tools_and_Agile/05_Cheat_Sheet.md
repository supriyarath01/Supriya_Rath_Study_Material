# Git, Jenkins, CI/CD, AI Tools and Agile: Cheat Sheet

> **Group:** 12 · Git, Jenkins, CI/CD, AI Tools and Agile · **Study time:** about 5 minutes · Use this for revision, not first-time learning.

## Git

Path of a change: working directory → `git add` → staging area → `git commit` → local repo → `git push` → remote (`git pull` / `git fetch` bring changes back).

| Command | Does |
|---|---|
| `git init` / `git clone <url>` | New repo / copy a remote repo |
| `git status` / `git diff` | What changed / line-by-line changes |
| `git add` / `git commit -m` | Stage / save a commit |
| `git log --oneline --graph` | Compact history |
| `git switch -c feature/x` | New branch and move to it |
| `git merge` / `git rebase` | Join histories (merge commit) / replay commits on top (rewrites IDs) |
| `git fetch` / `git pull` | Download only / download and merge |
| `git stash` / `git stash pop` | Park work / bring it back |
| `git restore <file>` | Discard unstaged changes |
| `git reset` | Move the branch back (local, unpushed work) |
| `git revert <commit>` | New commit that undoes an old one (safe when shared) |
| `git cherry-pick <commit>` | Copy one commit to this branch |
| `git tag v1.0.0` | Name a release |

- Branches: `main` always deployable; `feature/...`, `release/...`, `hotfix/...`.
- Pull request = CI checks + human review before merging.
- Conflict: edit the file, remove `<<<<<<<`, `=======`, `>>>>>>>`, then `git add` and `git commit`.
- Never rebase or force-push shared branches.
- `.gitignore`: `.venv/`, `__pycache__/`, `.env`, `*service-account*.json`, `*-key.json`. A leaked key must be disabled and replaced.
- Commit messages: short imperative subject, why in the body, ticket ID.

## CI/CD

| | Build + test | Deploy to prod |
|---|---|---|
| Continuous integration | Every change | Separate process |
| Continuous delivery | Every change | One click after approval |
| Continuous deployment | Every change | Automatic |

Stages for a PySpark job: checkout → lint (flake8) → unit tests (pytest, local Spark) → package → upload to `gs://retail-code/` → smoke test in dev → approval → deploy to prod (update the workflow template).

## Jenkins

- Controller (schedules, UI, config) and agents (run builds).
- Freestyle job (UI clicks) vs pipeline job (`Jenkinsfile` in Git: preferred).
- Plugins; credentials stored encrypted; triggers: webhook, poll SCM, cron, manual.

```groovy
pipeline {
    agent any
    environment { REGION = 'us-central1' }
    stages {
        stage('Unit tests') { steps { sh 'pytest -q tests/' } }
        stage('Deploy to prod') {
            when { branch 'main' }
            steps {
                input message: 'Deploy to production?'
                sh 'gcloud storage cp jobs/daily_sales_job.py gs://retail-code/jobs/'
            }
        }
    }
    post { failure { echo 'Build failed' } }
}
```

## Testing PySpark

- Keep transformations in small functions: DataFrame in, DataFrame out.
- pytest fixture with `scope="session"` and `SparkSession.builder.master("local[1]")`.
- Tiny hand-made data with one row per edge case: duplicate, null, unknown key.
- Rollback: redeploy the previous Git tag (or revert), then re-run affected dates (idempotent job).

## AI coding assistants

| Tool | One line |
|---|---|
| GitHub Copilot | Suggestions and chat inside the editor |
| Cursor | AI-first editor that can change many files |
| Claude | Anthropic's assistant; strong at reading and explaining long code |
| ChatGPT | OpenAI's chat assistant for drafts, errors and design talk |

- Good prompt: schema + sample rows + constraints + expected output.
- Risks: wrong but confident code (float trap: 1.13 → 1.12), invented functions, data leaks.
- Never paste client data, credentials or confidential code into unapproved tools.
- Verify: read every line, test edge cases, compare with known numbers, dry-run cost, check docs.

## Agile and Scrum

| | Items |
|---|---|
| Roles | Product Owner · Scrum Master · Developers |
| Artifacts | Product backlog · sprint backlog · increment |
| Events | Sprint planning · daily scrum · sprint review · retrospective (2-week sprints) |

- User story: "As a [user], I want [goal], so that [reason]" + specific, testable acceptance criteria.
- Definition of Done: reviewed, tests pass, ran in dev, validation passes, alerts and docs updated, accepted.
- Story points (1, 2, 3, 5, 8, 13), planning poker, velocity. Kanban: continuous flow + WIP limits.
- Jira flow: To Do → In Progress → Code Review → Testing → Done.

## Stakeholders

- Requirements: sources, frequency, volume, business rules, output, SLA, validation rules, owners.
- Troubleshoot: reproduce → check inputs → logs → isolate the step → fix → validate → communicate.
- Status update: what happened, cause, fix and status, next steps.

## Must remember

- `revert` for shared history, `reset` for local; `fetch` downloads, `pull` downloads and merges.
- The `input` step makes a pipeline continuous delivery, not continuous deployment.
- Your project: code in Git; Jenkins runs tests and copies the job code to `gs://retail-code/`.
- Your team: 2-week sprints, Jira, regular calls with planning, reporting and analytics stakeholders.
- Doubled sales story: a store resent its file → keep the latest record per sale_id.

---
⬅️ Previous: [Agile and working with stakeholders](04_Agile_And_Working_With_Stakeholders.md) · 🏠 [Group home](README.md) · ➡️ Next: [Git, Jenkins and Agile interview questions and answers](06_Interview_QA.md)
