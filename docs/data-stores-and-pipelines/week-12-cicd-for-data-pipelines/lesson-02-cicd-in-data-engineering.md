---
title: "Lesson 2: CI/CD in Data Engineering"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 12: CI/CD for Data Pipelines</span> → Lesson 2: CI/CD in Data Engineering

---

# CI/CD in Data Engineering

*Bring software-engineering discipline to ETL and ELT: every change is tested, packaged, deployed and monitored automatically.*

## Key Concepts

### 1. What CI/CD is and why it matters
#### Definition
- **CI/CD** = **continuous integration** plus **continuous delivery or deployment**. Added note: the transcripts spell it "CACD" in places; it means CI/CD.
- **CI**: integrate changes often and **test them automatically**. **CD**: deliver those changes **quickly and reliably** to production.
- For data: no more manual deployment of ETL/ELT pipelines. Automate: test the pipeline code, build artefacts, deploy **dev to staging to production**, monitor, and **roll back** if something goes wrong. Analogy: an **assembly line**; every change passes quality checks before production.

#### Why it is critical for data
| Reason | Meaning |
|---|---|
| Frequent change | New sources, schema evolution, transformation updates |
| Team collaboration | Several engineers edit the same DAGs or ETL scripts |
| Error prevention | Automated tests catch problems before production |
| Faster releases | Daily, or many times a day, instead of monthly |
| Reproducibility | Redeploy the exact same pipeline version later |

- Without CI/CD each deployment is manual, risky and slow; with it, repeatable, reliable and fast.

```mermaid
flowchart LR
    subgraph CI["Continuous integration"]
        P["Plan"] --> C["Code"] --> B["Build"] --> T["Test"]
    end
    subgraph CD["Continuous delivery / deployment"]
        R["Release"] --> D["Deploy"] --> O["Operate"] --> M["Monitor"]
    end
    T --> R
```

---

### 2. Pipeline stages: build, test, deploy
#### Continuous integration (on every commit or pull request)
| Step | What happens |
|---|---|
| Code checkout | The CI server (GitHub Actions, Jenkins, GitLab) pulls the latest code |
| Static checks | Linters such as **Flake8** check code quality |
| Security scans | Look for hard-coded secrets and vulnerabilities |
| **Unit tests** | Test transformation logic on mock data: a Spark job computing monthly sales is run on sample input and compared with the expected output |
| **Data quality tests** | **Great Expectations** or **Deequ**: schema, nulls, unique keys, business rules |
| Build artefacts | Package Airflow DAGs or build a **Docker image** with the ETL code |

- Example: a DAG that cleans customer data: CI tests the cleaning functions, checks schema integrity and makes sure no bad data slips in.
- Added note: the transcript says CI runs "if someone approves and merges"; in practice it runs on every push and every opened pull request, and again when merging to main.

#### Continuous delivery
- Tested artefacts go **automatically to a staging environment**. **Integration tests** run on a small sample and check connections to S3, Kafka and databases. If staging works, the change is ready for production approval. Analogy: staging is the **dress rehearsal**; it catches environment-specific problems.

#### Continuous deployment
- Production deployment is **fully automated**. In data engineering an **approval step** is often kept to prevent costly data loss: for example new Airflow DAGs deploy after the merge, but are **activated only after a lead data engineer approves**. **Feature flags** can control which parts of a pipeline run in production.

#### The full flow
```mermaid
flowchart TB
    A["Developer commits"] --> B["CI: lint, unit tests,<br/>data quality tests, build Docker image"]
    B -->|pass| C["Deploy to staging:<br/>validation pipelines, schema checks"]
    C -->|pass| D{"Approval<br/>manual or auto"}
    D --> E["Production deployment"]
    E --> F["Monitoring + rollback ready"]
    B -->|fail| X["Stop: fix and push again"]
    C -->|fail| X
```

### Summary
CI/CD replaces manual, error-prone deployments with automated, reliable, repeatable workflows. Tools to implement it are in [CI/CD Tooling](lesson-03-cicd-tooling-github-actions-and-jenkins.md).

---

### Live class: why "it ran successfully" is not "production ready"
*Covered in the Week 13 live class (a theory session; exam-relevant: expect a direct question such as "what is CI/CD?").*

- Example: a fintech pipeline handles thousands or millions of transactions a day. It can **run without a technical error** and still be wrong: transactions missing, duplicates, a logic change that silently alters totals, or customer data exposed. For such systems, **production ready = quality + security + reliability + operational visibility together**, not just "the job finished".
- Three concerns: **controlled change** (a small code change must not alter calculations; schema changes must not break downstream jobs; automated checks lower release risk), **trustworthy data** (no missing IDs, invalid amounts or duplicates), **protected customer data** (personal identifiers and financial details).
- Why CI/CD: many developers work on the same pipeline in parallel (validation, transformation logic, reporting). A change that works on one laptop can fail in production, or accidentally break someone else's logic. Releases must be **controlled, not random**.

| | Continuous integration | Continuous delivery / deployment |
|---|---|---|
| What | Developers merge changes **often**; each change is **built and tested automatically** | Validated changes are **prepared for release**; delivery waits for an **approval**, deployment goes live automatically |
| Catches | Defects **before** release | Unsafe releases, by gating on validation and approval |

```mermaid
flowchart LR
    S["Source<br/>commit to a version-controlled repo<br/>(history: who, what, why)"] --> B["Build<br/>install dependencies, package"] --> T["Test<br/>e.g. 500 must not become 5000"] --> V["Validate<br/>schema and data checks"] --> D["Deploy<br/>after approval"] --> M["Monitor<br/>watch production"]
    V -. "fails: deployment blocked,<br/>back to the developer" .-> S
    M -. "problem found" .-> S
```
- ★ Example: a schema check finds a **missing required field**, so the workflow fails and **deployment is blocked**; the developer fixes it and the change goes through the pipeline again. **Monitoring continues after deployment**: it is not a final step but a loop.
- **Tools:** **GitHub Actions** works with GitHub repositories (workflow in a YAML file under `.github/workflows/`, GitHub-hosted or self-hosted runners; convenient for GitHub-centred projects). **Jenkins** is an independent automation server with its pipeline in a `Jenkinsfile`.
