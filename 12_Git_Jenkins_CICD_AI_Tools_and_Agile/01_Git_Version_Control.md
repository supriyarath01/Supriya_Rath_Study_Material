# Git Version Control

> **Group:** 12 · Git, Jenkins, CI/CD, AI Tools and Agile · **Lesson 1 of 4** · **Study time:** about 30 minutes
>
> **You will learn:**
> - why version control matters, and the difference between Git and GitHub
> - the path of a change: working directory → staging area → commit → remote
> - the core Git commands, with real example outputs
> - how teams use branches, pull requests and code review, and merge vs rebase
> - how to resolve a merge conflict, undo changes safely, and keep secrets out of Git

## 1. The big picture, in plain words

**Version control** records every change to your code: who changed what, when and why. You can go back to any earlier version, work on several features at once, and combine everyone's work safely. **Git** is the version control system almost every team uses.

For a data engineer, Git holds the pipeline code, SQL scripts, tests and configuration. Every change to the daily job goes through Git before it reaches production.

> 💡 **Analogy:** A **commit** is a save point in a video game: you can always go back to it. A **branch** is a separate copy of the game where you try a risky idea without touching your main progress.

### Git vs GitHub

| | Git | GitHub |
|---|---|---|
| What it is | A version control tool that runs on your computer | A website that hosts Git repositories online |
| Works offline? | Yes | No |
| Adds | History, branches, merges | Pull requests, code review, issues, access control, automation |
| Alternatives | (none needed: Git is the standard) | GitLab, Bitbucket |

A **repository** (repo) is a project folder that Git tracks, including its full history.

## 2. The path of a change

A change moves through four places. The diagram shows the commands that move it.

```mermaid
flowchart LR
    A["Working directory<br/>files you edit"] -->|"git add"| B["Staging area<br/>changes chosen for the next commit"]
    B -->|"git commit"| C["Local repository<br/>saved history"]
    C -->|"git push"| D["Remote repository<br/>on GitHub"]
    D -->|"git pull or fetch"| C
```

- The **working directory** is the files on your disk.
- The **staging area** (or **index**) holds the changes you have chosen for the next commit. This lets you commit only part of your work.
- The **local repository** stores commits on your machine.
- The **remote** (usually named `origin`) is the shared copy, for example on GitHub.

## 3. Core commands

| Command | What it does |
|---|---|
| `git init` | Start tracking a folder as a new repository |
| `git clone <url>` | Copy a remote repository to your machine |
| `git status` | Show changed, staged and untracked files |
| `git add <file>` | Stage a change |
| `git commit -m "message"` | Save the staged changes as a commit |
| `git log --oneline` | Show history, one line per commit |
| `git diff` | Show unstaged changes line by line |
| `git branch` / `git switch -c <name>` | List branches / create a branch and move to it |
| `git merge <branch>` | Combine another branch into the current one |
| `git fetch` | Download new commits from the remote, without changing your files |
| `git pull` | Fetch and then merge into your current branch |
| `git push` | Upload your commits to the remote |

Here is a short real session: start a repository for the daily sales job, commit, branch and change a setting.

```bash
git init -b main daily-sales-job
cd daily-sales-job
# create config.py and daily_sales_job.py, then:
git status --short
git add config.py daily_sales_job.py
git commit -m "Add daily sales job skeleton"
git switch -c feature/tune-shuffle
# change SHUFFLE_PARTITIONS from 200 to 64 in config.py, then:
git diff
```

**Example output (yours may look slightly different):**

```text
?? config.py
?? daily_sales_job.py
[main (root-commit) e510aac] Add daily sales job skeleton
 2 files changed, 3 insertions(+)
 create mode 100644 config.py
 create mode 100644 daily_sales_job.py
Switched to a new branch 'feature/tune-shuffle'
diff --git a/config.py b/config.py
index b8de733..9e655a0 100644
--- a/config.py
+++ b/config.py
@@ -1,2 +1,2 @@
-SHUFFLE_PARTITIONS = 200
+SHUFFLE_PARTITIONS = 64
 OUTPUT_DECIMALS = 2
```

`??` means untracked. In the diff, `-` lines were removed and `+` lines were added. Each commit gets a unique ID (a **hash**) like `e510aac`; yours will differ.

## 4. Branches

A **branch** is a movable pointer to a line of commits. Teams keep `main` always working and do every change on a short-lived branch. The diagram shows a common branching model.

```mermaid
flowchart LR
    A["main<br/>always deployable"] -->|"branch off"| B["feature/precision-truncate"]
    B -->|"pull request, review, merge"| A
    A -->|"branch off"| C["release/1.2<br/>final fixes"]
    A -->|"urgent fix"| D["hotfix/null-check"]
    D -->|"merge back"| A
```

- **Feature branches** (`feature/...`) hold new work until it is reviewed.
- **Release branches** (`release/...`) let a team stabilize a version while new work continues on `main`.
- **Hotfix branches** (`hotfix/...`) fix a production problem quickly and are merged back at once.

## 5. Pull requests and code review

A **pull request** (PR) asks to merge your branch into `main`. Teammates review the changes on GitHub, comment on lines, and approve or request changes. Automated checks (the CI pipeline from the next lesson) run tests on the branch. The PR is merged only when the checks pass and a reviewer approves.

> 📌 **Remember:** Code review catches bugs, spreads knowledge across the team, and keeps a written record of *why* a change was made. For data code, reviewers also check the business rule, the data volume impact and the tests.

## 6. Merge vs rebase

Both bring the changes of one branch into another, in different ways.

| | `git merge` | `git rebase` |
|---|---|---|
| How | Adds a merge commit that joins the two histories | Replays your commits on top of the other branch |
| History | True history, with branches visible | A straight, clean line |
| Safe on shared branches? | Yes | No: it rewrites commit IDs, so never rebase commits others already use |
| Typical use | Merging a reviewed PR into `main` | Updating your own feature branch before opening a PR |

> ⚠️ **Common mistake:** Rebasing or force-pushing a branch other people work on. Their copies no longer match, and work can be lost. Rebase only your own, unshared commits.

## 7. Resolving a merge conflict

A **merge conflict** happens when two branches change the same lines differently. Git cannot choose, so it stops and asks you. Here `main` set the shuffle partitions to 100 while the feature branch set 64:

```bash
git switch main
git merge feature/tune-shuffle
cat config.py
```

**Example output (yours may look slightly different):**

```text
Auto-merging config.py
CONFLICT (content): Merge conflict in config.py
Automatic merge failed; fix conflicts and then commit the result.
<<<<<<< HEAD
SHUFFLE_PARTITIONS = 100
=======
SHUFFLE_PARTITIONS = 64
>>>>>>> feature/tune-shuffle
OUTPUT_DECIMALS = 2
```

The part between `<<<<<<< HEAD` and `=======` is your current branch; the part between `=======` and `>>>>>>>` is the incoming branch. To resolve it:

1. Decide the correct result. Talk to the other author if you are not sure.
2. Edit the file to keep the right line and delete all three marker lines.
3. `git add config.py` to mark it resolved.
4. `git commit` to finish the merge, and run the tests again.

## 8. Undoing and other useful commands

| Command | Use it to |
|---|---|
| `git restore <file>` | Throw away unstaged changes to a file |
| `git restore --staged <file>` | Unstage a file but keep the changes |
| `git stash` / `git stash pop` | Put unfinished work aside, then bring it back |
| `git revert <commit>` | Create a new commit that undoes an old one (safe on shared branches) |
| `git reset <commit>` | Move your branch back to an earlier commit (rewrites local history) |
| `git cherry-pick <commit>` | Copy one commit from another branch onto the current one |
| `git tag v1.0.0` | Name a commit, usually a release |

**reset vs revert** is a favorite interview question:

| | `git reset` | `git revert` |
|---|---|---|
| What it does | Moves the branch pointer back; later commits leave the branch | Adds a new commit with the opposite changes |
| History | Rewritten | Kept; the undo is visible |
| Modes | `--soft` (keep changes staged), `--mixed` (keep changes unstaged, the default), `--hard` (discard changes) | One mode |
| Use on | Your own, unpushed commits | Commits already pushed and shared |

```bash
git revert --no-edit HEAD     # undo the last commit with a new commit
git log --oneline -3
```

**Example output (yours may look slightly different):**

```text
[main 4df66d4] Revert "Add null check flag"
 1 file changed, 1 deletion(-)
 delete mode 100644 checks.py
4df66d4 Revert "Add null check flag"
012d641 Add null check flag
043eacf Merge feature/tune-shuffle: keep 64 partitions
```

## 9. .gitignore: keep secrets and junk out

A **`.gitignore`** file lists files Git must never track:

```text
# Python
__pycache__/
*.pyc
.venv/

# Secrets: never commit these
.env
*service-account*.json
*-key.json

# Local data and outputs
*.parquet
spark-warehouse/
```

> ⚠️ **Common mistake:** Committing a service-account key file. Deleting it in a later commit is not enough, because it stays in the history. If a key is ever committed, treat it as leaked: disable it at once and create a new one. Better still, use attached service accounts so no key file exists, as explained in [Python with BigQuery and GCS](../02_Python_for_Data_Engineering/06_Python_With_BigQuery_And_GCS.md).

## 10. Good commit messages

A good message explains *what* changed and *why*, so the history is useful months later:

- A short subject line (about 50 characters), in the imperative mood: "Add null check for qty", not "added stuff".
- A blank line, then a body that explains why, when it is not obvious.
- The ticket ID when your team uses one, for example `RET-142: Truncate safety stock to 2 decimals`.
- One logical change per commit.

> 🎯 **Interview tip:** If asked about your Git workflow, describe it in order: "I create a feature branch from main, commit small changes with clear messages, push, and open a pull request. CI runs the tests, a teammate reviews, and we merge into main. I never commit secrets; keys are in .gitignore."

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Tools & Methodologies: Git, Jenkins, CI/CD, Copilot, Cursor, Claude, ChatGPT, Agile Methodologies"

In your Fairway Stores project, the pipeline code lives in Git, and Jenkins builds from it, runs the tests, and copies the job code to `gs://retail-code/`. Every change to the daily job, such as the Precision Truncate change, follows this route: branch, review, merge, deploy. How Jenkins takes over after the merge is the subject of [CI/CD and Jenkins](02_CI_CD_And_Jenkins.md).

## Quick recap

- Git tracks every change; GitHub hosts repositories and adds pull requests and reviews.
- Changes move: working directory → `git add` → staging area → `git commit` → local repo → `git push` → remote.
- Work on feature branches; keep `main` deployable; use release and hotfix branches when needed.
- Pull requests combine automated tests with human review before merging.
- Merge keeps true history; rebase rewrites it, so rebase only unshared commits.
- Resolve conflicts by editing the file, removing the markers, `git add`, then `git commit`.
- `revert` safely undoes shared commits; `reset` rewrites local history.
- Never commit secrets: use `.gitignore`, and rotate any key that leaks.

## Check yourself

**1. What is the staging area, and why does Git have it?**

<details>
<summary>Show answer</summary>

It holds the changes you have chosen for the next commit. It lets you commit only some of your changes, so each commit contains one logical change.

</details>

**2. What is the difference between `git fetch` and `git pull`?**

<details>
<summary>Show answer</summary>

`git fetch` downloads new commits from the remote but does not change your files or branch. `git pull` fetches and then merges those commits into your current branch.

</details>

**3. A bad commit is already pushed to `main`. Do you use `reset` or `revert`? Why?**

<details>
<summary>Show answer</summary>

`revert`. It adds a new commit that undoes the bad one and keeps the shared history intact. `reset` would rewrite history that others have already pulled.

</details>

**4. You see `<<<<<<< HEAD` in a file after a merge. What do you do?**

<details>
<summary>Show answer</summary>

It is a merge conflict. Choose the correct content between the markers, delete the marker lines, `git add` the file, and `git commit` to finish the merge. Then run the tests.

</details>

**5. Someone committed a service-account key. Is deleting the file in the next commit enough?**

<details>
<summary>Show answer</summary>

No. The key stays in the Git history. Treat it as leaked: disable it and create a new one, add the file pattern to `.gitignore`, and prefer attached service accounts so no key file is needed.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [CI/CD and Jenkins](02_CI_CD_And_Jenkins.md)
