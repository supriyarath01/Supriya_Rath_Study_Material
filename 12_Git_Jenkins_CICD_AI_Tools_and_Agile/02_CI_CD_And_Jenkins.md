# CI/CD and Jenkins

> **Group:** 12 · Git, Jenkins, CI/CD, AI Tools and Agile · **Lesson 2 of 4** · **Study time:** about 30 minutes
>
> **You will learn:**
> - the difference between continuous integration, continuous delivery and continuous deployment
> - why data pipelines need CI/CD, and the stages of a pipeline for a PySpark job
> - Jenkins basics: controller, agents, jobs, plugins, credentials and triggers
> - how to read and write a declarative `Jenkinsfile`
> - how to unit test a PySpark cleaning function with pytest, and how to roll back

## 1. The big picture, in plain words

Without automation, releasing code is a manual checklist: run the tests, copy the files, update the job, hope nothing was missed. **CI/CD** automates that checklist, so every change is tested and deployed the same way, every time.

- **Continuous Integration (CI):** developers merge small changes often, and every change is automatically built and tested.
- **Continuous Delivery:** every change that passes the tests is automatically prepared for release; going to production needs one manual approval.
- **Continuous Deployment:** every change that passes goes to production automatically, with no manual step.

> 💡 **Analogy:** CI/CD is an automatic quality check and delivery belt: every change is tested and shipped the same way.

| | Continuous integration | Continuous delivery | Continuous deployment |
|---|---|---|---|
| Build and test every change | Yes | Yes | Yes |
| Deploy to test environments automatically | Sometimes | Yes | Yes |
| Deploy to production | Manual, separate process | One-click, after approval | Automatic |

## 2. Why CI/CD matters for data pipelines

A bug in a pipeline does not just crash a screen; it can silently write wrong numbers that planners use to order stock. CI/CD protects the data:

- **Tests catch logic errors early**, for example a cleaning rule that stops rejecting unknown stores.
- **The same steps every time**: no forgotten file, no "it worked on my laptop".
- **A record of what was deployed and when**, linked to the Git commit.
- **Easy rollback**: the previous version is one pipeline run away.

## 3. The stages for a PySpark project

The diagram shows a typical CI/CD pipeline for a PySpark job like your daily sales job.

```mermaid
flowchart LR
    A["Push or<br/>pull request"] --> B["Checkout"]
    B --> C["Lint<br/>flake8"]
    C --> D["Unit tests<br/>pytest, local Spark"]
    D --> E["Package"]
    E --> F["Upload to<br/>gs://retail-code/"]
    F --> G["Smoke test<br/>in dev"]
    G --> H["Approval"]
    H --> I["Deploy to prod<br/>update workflow template"]
```

| Stage | What happens |
|---|---|
| Checkout | Jenkins gets the exact commit from Git |
| Lint | **flake8** checks style and simple bugs, like unused imports or undefined names |
| Unit tests | **pytest** runs small tests of each function on a local SparkSession with tiny data |
| Package | Helper modules are zipped, so the cluster can use them (`--py-files`) |
| Upload | The job file and package are copied to the code bucket in Cloud Storage |
| Smoke test in dev | The job runs once in the dev environment on a small sample date, to prove it starts and finishes |
| Approval | A person approves the release to production |
| Deploy to prod | Copy the code to the production path and update the Dataproc workflow template |

## 4. Jenkins basics

**Jenkins** is an open-source automation server that runs CI/CD pipelines.

- **Controller:** the main Jenkins server. It stores the configuration, schedules builds and shows the web UI.
- **Agents:** the machines that actually run the build steps. Heavy work happens on agents, not on the controller.
- **Job types:** a **freestyle job** is configured by clicking in the UI. A **pipeline job** is defined in code, in a file called **`Jenkinsfile`** that lives in the Git repository. Pipelines are preferred, because the build process is versioned and reviewed like any other code.
- **Plugins** add features: Git, Pipeline, Credentials, JUnit test reports and many more.
- **Credentials:** passwords, tokens and keys are stored encrypted in Jenkins and given to a build only when it needs them, never written in the Jenkinsfile.
- **Triggers** start a build: a **webhook** from GitHub on every push or pull request (the best option), **poll SCM** (Jenkins checks Git on a schedule), a **cron** schedule, or a manual click.

## 5. A declarative Jenkinsfile for the daily sales job

A **declarative pipeline** describes the build in a fixed structure: `pipeline`, `agent` (where to run), `environment` (variables), `stages` with `steps`, and `post` (what to do after). Here is one for a PySpark job like yours. Deploy stages run only for the `main` branch, so pull requests are only linted and tested.

```groovy
pipeline {
    agent any                                     // run on any available agent

    environment {
        REGION   = 'us-central1'
        TEMPLATE = 'daily-sales-workflow'
    }

    stages {
        stage('Checkout')   { steps { checkout scm } }
        stage('Lint')       { steps { sh 'pip install -r requirements-dev.txt && flake8 jobs/ retail_etl/ tests/' } }
        stage('Unit tests') { steps { sh 'pytest -q tests/ --junitxml=test-results.xml' } }
        stage('Package')    { steps { sh 'zip -r retail_etl.zip retail_etl/' } }

        stage('Deploy to dev') {
            when { branch 'main' }
            steps {
                sh 'gcloud storage cp jobs/daily_sales_job.py retail_etl.zip gs://retail-code/dev/jobs/'
                sh './scripts/smoke_test_dev.sh 2025-03-01'   // run once on a small sample date
            }
        }
        stage('Approve release') {
            when { branch 'main' }
            steps { input message: 'Deploy daily-sales-job to production?', ok: 'Deploy' }
        }
        stage('Deploy to prod') {
            when { branch 'main' }
            steps {
                sh 'gcloud storage cp jobs/daily_sales_job.py retail_etl.zip gs://retail-code/jobs/'
                sh 'gcloud dataproc workflow-templates import $TEMPLATE --source=workflow/daily_sales_workflow.yaml --region=$REGION --quiet'
            }
        }
    }

    post {
        always  { junit testResults: 'test-results.xml', allowEmptyResults: true }   // show test reports
        failure { echo 'Build failed: check the stage logs before merging.' }
    }
}
```

- `checkout scm` gets the commit that triggered the build.
- `sh` runs a shell command; if the command fails, the stage fails and the pipeline stops, so broken code never reaches production.
- `input` pauses the pipeline until a person clicks "Deploy". This is what makes it continuous *delivery*.
- `post` runs after the stages: `always` publishes the test report; `failure` runs only when something broke. Teams often send a chat or email alert here.
- The Jenkins agent runs as a deployer service account with only the permissions it needs, so no key file appears in the code. The workflow template and how Cloud Scheduler triggers it are explained in [Dataproc](../07_Google_Cloud_GCS_Dataproc_BigQuery/03_Dataproc.md).

> ⚠️ **Common mistake:** Writing passwords or keys in the Jenkinsfile. The Jenkinsfile is in Git, so the secret is now in the history forever. Store secrets in Jenkins credentials or a secret manager, and inject them at runtime.

## 6. Unit testing a PySpark function with pytest

**pytest** is the standard Python test tool. A **unit test** checks one small function with tiny, hand-made data, so it runs in seconds on any machine. To make code testable, keep each transformation in a function that takes DataFrames and returns a DataFrame:

```python
# cleaning.py
from pyspark.sql import DataFrame
from pyspark.sql import functions as F


def clean_sales(sales_df: DataFrame, stores_df: DataFrame) -> DataFrame:
    """Apply the three standard cleaning rules to raw sales rows."""
    deduped_df = sales_df.dropDuplicates()                       # rule 1: exact duplicates
    complete_df = deduped_df.filter(
        F.col("qty").isNotNull() & F.col("amount").isNotNull()   # rule 2: no missing values
    )
    return complete_df.join(                                     # rule 3: known stores only
        stores_df.select("store_id"), on="store_id", how="left_semi"
    )
```

```python
# tests/test_cleaning.py
import pytest
from pyspark.sql import SparkSession

from cleaning import clean_sales


@pytest.fixture(scope="session")
def spark():
    spark = (SparkSession.builder.master("local[1]")
             .appName("retail-practice").getOrCreate())
    yield spark                      # every test in the run shares this session
    spark.stop()


def test_clean_sales_applies_the_three_rules(spark):
    sales_df = spark.createDataFrame(
        [(1, 101, 10, 600.0),        # good row
         (7, 103, 3, 540.0),         # good row ...
         (7, 103, 3, 540.0),         # ... sent twice
         (8, 101, None, None),       # missing qty and amount
         (11, 999, 2, 120.0)],       # unknown store
        "sale_id INT, store_id INT, qty INT, amount DOUBLE")
    stores_df = spark.createDataFrame([(101,), (102,), (103,)], "store_id INT")

    result_df = clean_sales(sales_df, stores_df)

    assert sorted(row.sale_id for row in result_df.collect()) == [1, 7]
```

Run it from the project folder with `pytest -q tests/`.

**Example output (yours may look slightly different):**

```text
.                                                                        [100%]
1 passed in 16.38s
```

- A **fixture** is a reusable piece of test setup. `scope="session"` starts Spark once for all tests, because starting Spark takes several seconds.
- `master("local[1]")` runs Spark inside the test process with one thread: no cluster needed.
- The test data contains one example of each problem row, and the `assert` checks that exactly sales 1 and 7 survive. If someone breaks a cleaning rule, this test fails in CI before the change can be merged.
- `left_semi` keeps sales rows that have a matching store, without adding any store columns; see [DataFrame transformations](../06_Apache_Spark_and_PySpark/04_DataFrame_Transformations.md).

> 🎯 **Interview tip:** If asked "How do you test PySpark code?", say: "I keep transformations in small functions, and test each with pytest on a local SparkSession and a few hand-made rows that cover the edge cases: duplicates, nulls, unknown keys. Jenkins runs these tests on every change."

## 7. Environments and rollback

Most teams have at least two or three **environments**, each with its own data and permissions:

| Environment | Purpose |
|---|---|
| **dev** | Developers try changes; small or sample data |
| **QA / test** | Testers and validation checks on realistic data |
| **prod** | The real daily runs that planners depend on |

Code moves through them in order, and only a tested, approved build reaches prod.

**Rollback** means going back to the last good version when a release causes problems. With CI/CD this is simple: re-run the pipeline on the previous Git tag (or `git revert` the bad commit), which copies the old job code back to the production path. Because the daily job is idempotent and takes the business date as an argument, any dates processed by the bad version can then be re-run to correct the data.

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Tools & Methodologies: Git, Jenkins, CI/CD, Copilot, Cursor, Claude, ChatGPT, Agile Methodologies"

In your Fairway Stores project, the code lives in Git, and Jenkins CI/CD runs the tests and copies the job code to `gs://retail-code/`, from where the Dataproc workflow template runs it every day. When you explain this, walk through the stages in order: checkout, lint, tests, package, upload, deploy. The full project story is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## Quick recap

- CI builds and tests every change; continuous delivery makes every passing change releasable with one approval; continuous deployment releases automatically.
- For data pipelines, CI/CD stops wrong logic before it writes wrong numbers.
- Typical stages: checkout → lint → unit tests → package → upload to `gs://retail-code/` → smoke test in dev → approval → deploy to prod.
- Jenkins: a controller schedules, agents run builds; pipeline jobs live in a `Jenkinsfile` in Git; credentials are stored encrypted; webhooks trigger builds.
- Declarative pipeline structure: `pipeline`, `agent`, `environment`, `stages`/`steps`, `post`.
- Test PySpark functions with pytest, a local SparkSession and tiny edge-case data.
- Roll back by redeploying the previous tag, then re-run affected dates.

## Check yourself

**1. What is the difference between continuous delivery and continuous deployment?**

<details>
<summary>Show answer</summary>

In continuous delivery, every passing change is ready to release, but going to production needs a manual approval. In continuous deployment, every passing change goes to production automatically.

</details>

**2. What is the difference between a Jenkins freestyle job and a pipeline job?**

<details>
<summary>Show answer</summary>

A freestyle job is configured by clicking in the Jenkins UI. A pipeline job is defined as code in a `Jenkinsfile` stored in Git, so the build process is versioned, reviewed and repeatable.

</details>

**3. In the Jenkinsfile, what does the `input` step do, and why is it there?**

<details>
<summary>Show answer</summary>

It pauses the pipeline until a person approves. It sits before the production deployment, so a human signs off on every release to prod.

</details>

**4. Why does the test fixture use `scope="session"`?**

<details>
<summary>Show answer</summary>

Starting a SparkSession takes several seconds. With session scope, Spark starts once and all tests share it, so the test suite stays fast.

</details>

**5. A release breaks the daily job at night. How do you roll back?**

<details>
<summary>Show answer</summary>

Re-run the CI/CD pipeline on the previous good Git tag (or revert the bad commit), which copies the old job code back to production. Then re-run the affected business dates; the job is idempotent, so re-runs replace only those dates.

</details>

---
⬅️ Previous: [Git version control](01_Git_Version_Control.md) · 🏠 [Group home](README.md) · ➡️ Next: [AI coding assistants](03_AI_Coding_Assistants.md)
