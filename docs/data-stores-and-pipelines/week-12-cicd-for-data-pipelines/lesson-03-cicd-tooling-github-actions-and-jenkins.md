---
title: "Lesson 3: CI/CD Tooling, GitHub Actions and Jenkins"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 12: CI/CD for Data Pipelines</span> → Lesson 3: CI/CD Tooling, GitHub Actions and Jenkins

---

# CI/CD Tooling, GitHub Actions and Jenkins

## Key Concepts

### 1. The tooling landscape
- ★ CI/CD is an **ecosystem**, not one product: you combine several categories so pipelines are tested, deployed and monitored. Restaurant analogy:

| Category | Restaurant role | Examples | In data pipelines |
|---|---|---|---|
| **CI/CD engines** | Chef (cooks, runs jobs) | GitHub Actions, Jenkins, GitLab CI | Trigger builds, data tests, deployments |
| **Orchestration integrations** | Waiter (serves in order) | Airflow, Prefect, Dagster, dbt | Make ETL jobs part of the automated flow |
| **Testing tools** | Food inspector | **PyTest** (code), **Great Expectations / Deequ / SodaSQL** (data) | A fast pipeline with wrong data is worse than none |
| **Artefact and infra tools** | Store manager | Docker, Kubernetes, Helm, Terraform | Package Spark jobs in containers; spin up Redshift clusters |
| **Monitoring tools** | Customer feedback | Prometheus, Grafana, Datadog, ELK | Alert you at 2 am before business teams find missing reports |

- Added note: the transcript writes "Help" for **Helm**, "Deque" for **Deequ**, "Perfect" for **Prefect**, "DAX" for **DAGs** and "Elastic Logstash Kibana" for the **ELK** stack (Elasticsearch, Logstash, Kibana).

#### Engines
| Engine | Notes |
|---|---|
| **GitHub Actions** | Native to GitHub, YAML workflows |
| **GitLab CI/CD** | Strong integration with GitLab repos and container registry |
| **Jenkins** | Older, very flexible, hybrid and on-prem; still common in industry |
| Cloud native | AWS CodePipeline, Azure DevOps, GCP Cloud Build |

#### Orchestration, testing, packaging, monitoring
- **Orchestrators**: Airflow DAGs are Python code deployed through CI/CD (CI/CD can copy new DAG files into the Airflow DAGs folder inside a Docker or Kubernetes container, so every new version is live with no manual step); Prefect is simpler and Python-based; Dagster has CI/CD hooks and software-defined assets; **dbt** runs SQL transformations, tested and deployed through GitHub or GitLab.
- **Great Expectations in CI** (examples): every row has a `user_id` (test fails if missing); every `transaction_id` is unique (a bank must not have two transactions with the same ID). Stops bad data silently entering production.
- **Docker** packages code and dependencies; **Kubernetes** runs and scales containers; **Helm** manages Kubernetes deployments.

```bash
docker build -t etl-pipeline:v1 .      # image with ETL code / Airflow DAGs
docker push <registry>/etl-pipeline:v1 # share across environments
```
- Dev, staging and prod run the **same image**, which ends "works on my machine".
- **Monitoring and rollback**: Airflow, Prefect or Dagster UIs; Prometheus + Grafana (job status, data volume, CPU); the ELK stack (log search); **git tags** to roll back to the last stable DAG release (check out the previous stable tag, then push it to main to redeploy). Analogy: a backup recipe book.
- Added note: the exact rollback commands were shown on a slide and are not in the transcript; a typical form is `git checkout <stable-tag>` and then pushing that state to the deploy branch.

#### End-to-end stack
```mermaid
flowchart LR
    S["Source control<br/>GitHub / GitLab"] --> R["CI/CD runner<br/>GitHub Actions / Jenkins"] --> T["Tests<br/>PyTest + Great Expectations"] --> A["Artefact<br/>Docker + Kubernetes"] --> O["Orchestrator<br/>Airflow / Prefect"] --> M["Monitoring<br/>Grafana + Airflow UI"]
```
- Example: a developer pushes new ETL code; GitHub Actions runs the tests; if they pass, Docker builds an image, the Airflow DAGs are updated, Great Expectations validates the data and Grafana shows the results. Nobody moves files or triggers runs by hand.

---

### 2. GitHub Actions
- A CI/CD platform **built into GitHub**. Workflows are **YAML files in `.github/workflows/`**. Added note: the transcript says "workloads folder"; the folder is `workflows`. It can run unit, integration and data quality tests, build Docker images, deploy DAGs to Airflow, jobs to Databricks or **dbt** models, and automate releases, rollbacks and notifications. Think of an **event-driven automation engine**: a push, pull request or release triggers it.

| Concept | Meaning |
|---|---|
| **Workflow** | The whole pipeline: one YAML file (for example `ci.yaml`) |
| **Job** | A group of tasks (one job to test, another to build an image) |
| **Step** | One action inside a job (`pip install`, `pytest`) |
| **Runner** | The machine that runs the job (Ubuntu by default, or your own) |
| **Trigger** | The event that starts it: push, pull request, schedule, manual |

```yaml
name: CI for PySpark pipeline
on: [push, pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4          # check out the code
      - uses: actions/setup-python@v5
        with: { python-version: "3.9" }
      - run: pip install pyspark pytest great-expectations -r requirements.txt
      - run: pytest                         # unit tests
      - run: python validate_data.py        # data quality tests (Great Expectations)
```
- If any test fails, the CI fails and the broken change cannot reach production. Analogy: a robot chef checking each recipe before it joins the menu.

**Deploying Airflow DAGs from GitHub Actions** (trigger: push to `main`):
```mermaid
flowchart LR
    P["Push to main"] --> C["Checkout"] --> B["Build Docker image<br/>tagged with the git SHA"] --> U["Push image to registry"] --> K["Deploy to Kubernetes<br/>airflow-deployment.yaml"]
```
- New DAGs are packaged and deployed to Airflow on Kubernetes with no manual copying. Added note: the YAML above is a sketch from the narration; action versions and exact file names depend on your setup.

---

### 3. Jenkins
- An **open-source automation server** for CI/CD: build, test and deploy. Highly extensible (**1,800+ plugins** for Docker, Kubernetes, Airflow, Spark), **self-hosted** (on-prem or cloud VMs). Used for data workflows too, not only application code.

| Concept | Meaning |
|---|---|
| **Job** | One automated task, such as running tests |
| **Pipeline** | A sequence of jobs defined as code |
| **Jenkinsfile** | The pipeline definition, written in a **Groovy DSL**, stored **in the repo** (pipeline as code) |
| **Agent / node** | The machine where the job runs |
| **Plugin** | Extension for Git, Docker, Kubernetes, Spark, Airflow |
| **Trigger** | Commit, schedule or API call |

```groovy
pipeline {
  agent any                               // any available agent
  environment { /* secrets loaded from Jenkins credentials */ }
  stages {
    stage('Checkout')  { steps { git branch: 'main', url: '<github-url>' } }
    stage('Install')   { steps { sh 'pip install -r requirements.txt' } }
    stage('Unit tests'){ steps { sh 'pytest' } }
    stage('Build image'){ steps { sh 'docker build ... && docker push ...' } } // version = Jenkins build number
    stage('Deploy to Airflow') { steps { sh './update_dags.sh' } }              // custom script
  }
}
```
- Summary: pull code, install dependencies, run tests, build and push a versioned Docker image, deploy DAGs to Airflow.

---

### 4. When to use what
| | **Jenkins** | **GitHub Actions** |
|---|---|---|
| Best when | You need **maximum flexibility**, **your own infrastructure**, hybrid or on-prem setups, plugins for Docker, Kubernetes, Airflow | Your team **already uses GitHub**; you want **quick setup, no servers**; a large **marketplace** of ready-made actions; cloud-native, auto-scaling |
| Trade-off | **More maintenance and setup effort** | **Advanced workloads may need workarounds** |

- Summary: engines run jobs, orchestrators connect workloads, testing guards code and data quality, infra tools give consistency, monitoring gives reliability. Together they make a pipeline robust and production-ready.
