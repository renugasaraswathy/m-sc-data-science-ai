---
title: "Lesson 1: DevOps, CI/CD Pipelines and GitHub Actions (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 12: DevOps and CI/CD</span> → Lesson 1: DevOps, CI/CD Pipelines and GitHub Actions (Live Session)

---

# DevOps, CI/CD Pipelines and GitHub Actions (Live Session)

*Source: the Week 12 live class (about 35 minutes of theory, then a live GitHub Actions demo) and its slides. No recorded-lecture notes were available.*

## Key Concepts

### 1. Why DevOps and CI/CD

- **Traditional delivery:** every change was copied by hand to the server. It worked on the developer's laptop but not on the server (different configuration), and each deployment took hours or days.
- ★ **Biggest problem in the old way = communication between teams.** Example from class: Deepti deploys her change, then Rakshit deploys his build (without her change), then Abhishek deploys his. Each deployment **overwrites** the earlier ones, so changes are lost. Everyone had to tell everyone, and merge the others' code first.
- **CI/CD** removes this: changes are merged and tested continuously, and the same automated steps deploy them.
- *Added note:* the lecturer once expanded CI/CD as "continuous improvement". The correct meaning is **Continuous Integration** and **Continuous Delivery** (or **Deployment**).

| | CI (Continuous Integration) | CD (Continuous Delivery / Deployment) |
|---|---|---|
| What | Merge small changes often, and **build and test** every one automatically | Automatically **release** the tested build to environments |
| Delivery vs deployment | | Delivery = ready to release, a person approves. Deployment = released automatically |

#### What DevOps is
- ★ DevOps is **a culture and a set of practices**, not a tool and not a job title. It brings **development and operations together** to build, test, deploy and run software ("you build it, you run it").
- Collaboration (shared tools), **automation** (build, test, deploy, provision), blameless learning from failures.
- Analogy: chefs, staff and machines in one kitchen, working together for quality.
- **Why it matters in the cloud:** speed, reliability (small changes, tests every time, faster recovery), easy scaling, cost efficiency, security built into the pipeline, and safe experimentation with easy rollback.

#### Manual vs automated deployment

| | Manual | Automated (CI/CD) |
|---|---|---|
| Build and test | Compiled by hand, tests often skipped | Triggered by a push, tests run **every time** |
| Release | Files copied to the server by hand | The **exact same steps** every time |
| Traceability | Hard to tell what changed and when | Every change tracked in Git |
| Speed | Hours or days | Minutes |

- Old banking software: **quarterly** releases. Indian Railways-style maintenance windows (site shut for a while). Netflix and similar companies deploy **many times a day**.

---

### 2. Version Control: Git and GitHub

- ★ **Git is not GitHub.** **Git** is the distributed version-control tool (tracks what changed, who, when). **GitHub** is a hosting and collaboration platform built around Git (repositories, pull requests, Actions).
- Git is the **single source of truth**, and a push can trigger a pipeline.

| Command | Meaning |
|---|---|
| `git clone <url>` | Full local copy of a remote repository |
| `git branch` / `git switch -c <name>` | Work independently without touching `main` |
| `git add` | Put changes in the staging area |
| `git commit -m "msg"` | Save a snapshot (what, who, why) |
| `git push` | Send commits to the remote |
| `git pull` | Bring the latest remote changes into your copy |

**Terms:** **repository** (code, history, docs, workflows), **branch** (private work; `main` = stable production code), **commit**, **pull request (PR)** (review, discuss, test before merging into `main`).

```mermaid
flowchart LR
    A["Clone repo"] --> B["Create own branch"]
    B --> C["Change code and commit"]
    C --> D["Push to GitHub"]
    D --> E["Open pull request"]
    E --> F["Automated tests run"]
    F --> G["Teammate reviews and approves"]
    G --> H["Merge into main"]
    H --> I["Pipeline triggers<br/>(or a manual button)"]
```

- Never work directly on `main` in a team. Many teams block direct pushes to it.
- *Added note:* the live demo pushed straight to `main` to keep it short. Real teams use the branch and pull-request flow above.

---

### 3. The CI/CD Pipeline and Tools

A pipeline is an **automated path from a developer's machine to a running application**.

```mermaid
flowchart LR
    A["Code change"] --> B["Build<br/>compile, install dependencies,<br/>create Docker image"]
    B --> C["Test<br/>unit, integration, end-to-end,<br/>security scans"]
    C --> D["Deploy<br/>Dev → Staging → Prod"]
    D --> E["Monitor"]
```

- **Build** stops the pipeline if it fails. **Test** adds unit, integration and end-to-end tests, security scans and code-quality checks. **Deploy** goes Dev → Staging → Prod with the same steps every time.
- You choose **when** each stage runs. Example: merge to `main` deploys to Dev automatically, QA triggers Staging by a button, and Production is released weekly or on demand.
- ★ **Fail fast** (airport security): if one check fails, the pipeline stops, so only clean code reaches production.

| Tool | Key points |
|---|---|
| **GitHub Actions** | Built into GitHub, **YAML** workflows in `.github/workflows/`, triggers on push, PR or schedule, no extra setup |
| **GitLab CI** | Built into GitLab, pipeline in `.gitlab-ci.yml`, built-in runners, enterprise features, one unified platform |
| **Jenkins** | Oldest and most flexible, thousands of plugins, pipeline as a `Jenkinsfile`, **self-hosted** (full control but more setup and upkeep) |

- If you know GitHub Actions, Jenkins is easier to pick up.

#### Pipeline triggers
| Trigger | Use |
|---|---|
| Code push / PR | Most common: runs unit tests automatically |
| Schedule | Nightly jobs, security scans, maintenance |
| Event | File uploaded, external webhook |
| Manual | Controlled releases needing approval, an urgent P0 fix or vulnerability |

#### Automated tests
| Type | What it checks |
|---|---|
| Unit | Small pieces of logic, fast, on every push |
| Integration | Components working together (API + database) |
| End-to-end | Real user flows (login, upload, navigate) |
| Security scans | Exposed keys, vulnerabilities, bad patterns |

- *Added note (from class experience):* a big test suite can slow every push. Teams run only the tests related to the changed folder on pull requests and the full suite before release.

---

### 4. Deployment Strategies

| Strategy | How | Good | Watch out | Use for |
|---|---|---|---|---|
| **Blue-green** | Two identical environments. Traffic switches from blue to green once verified | Instant rollback, **zero downtime** | **Double infrastructure cost** | Critical systems |
| **Rolling update** | Update **one instance (or pod) at a time**: remove it, update, verify, bring it back, repeat | Cost-efficient, native to Kubernetes | Users may see a **mix of old and new** versions | Container platforms, everyday releases |
| **Canary** | Release to a **small share (5–10 %)** first, monitor, then increase to 100 % | Lowest risk, real-world validation | Needs good **monitoring** | Web apps, microservices, ML models |

```mermaid
flowchart LR
    A["Canary: 5 % of users"] --> B{"Healthy?"}
    B -->|Yes| C["20 %"] --> D["50 %"] --> E["100 %"]
    B -->|No| F["Roll back"]
```

**Worked example (canary)** *(numbers added)*: 1 million users and an unproven feature. Release to **5 %** = 50,000 users, then **20 %** = 200,000, then 100 %. If errors rise at 5 %, only 50,000 people were affected and you roll back.

- ★ **Interview question:** "You have 1 million customers and are unsure about a feature. How do you release it?" Answer: a **canary release**, optionally to a chosen group (for example beta or premium users), watching metrics from [Week 11](../week-11-monitoring-and-cost-optimization/lesson-01-monitoring-and-cost-optimization-live-session.md), with rollback ready.
- *Added note:* the lecturer's "deploy to one of two ports" example means one **pod/instance** behind a load balancer ([Week 5](../week-05-compute-and-virtualization/lesson-01-ec2-scaling-and-load-balancing-live-session.md) and [Week 7](../week-07-containers-and-kubernetes/lesson-01-docker-containers-ecr-and-kubernetes-live-session.md)), not literally two ports.

---

### 5. Live Demo: GitHub Actions Runs Tests on Every Push

**Goal:** push code to GitHub, and a pipeline automatically installs Python, installs dependencies and runs unit tests. Then add a bug, watch it fail, fix it, watch it pass.

```mermaid
flowchart LR
    A["Write code"] --> B["git commit"]
    B --> C["git push to main"]
    C --> D["GitHub Actions starts"]
    D --> E["Set up Python,<br/>install dependencies"]
    E --> F["Run pytest"]
    F --> G{"Pass?"}
    G -->|Yes| H["Green tick"]
    G -->|No| I["Red cross: fix and push again"]
```

**Project layout**
```
pipeline-demo-cicd/
├── calculator.py
├── test_calculator.py
├── requirements.txt
└── .github/workflows/main.yml
```

**Steps**
1. **GitHub → New repository** (any name, public is fine, create it).
2. **Check Git:** `git --version`. Set your identity once: `git config --global user.name "…"` and `git config --global user.email "…"`. Verify with `git config --global --list`. Install Git if the command isn't found.
3. Create the project folder and the files below.
4. **Initialise and push:**
   ```bash
   git init
   git add .
   git commit -m "Initial CI/CD pipeline"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
5. GitHub → **Actions** tab: the run starts by itself (the push included the workflow file).
6. **Break it:** change the test's expected value, or change `a + b` to `a - b`. Commit, push, and the run **fails**. Fix, commit, push, and it **passes**.

```python
# calculator.py
def add(a, b):
    return a + b
```
```python
# test_calculator.py
from calculator import add

def test_add():
    assert add(2, 3) == 5
```
```text
# requirements.txt
pytest
```
```yaml
# .github/workflows/main.yml
name: Python CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run unit tests
        run: pytest
```

*Added note:* the lecturer shared the files through a link, so this code is **reconstructed from what he described** (add function, an assert, pytest, Python 3.12, `ubuntu-latest`). Compare with the shared version.

**What each part of the workflow does**
| Part | Meaning |
|---|---|
| `name` | Label shown in the Actions tab |
| `on: push: branches: main` | **Trigger:** run only when code is pushed to `main` |
| `jobs` / `runs-on: ubuntu-latest` | GitHub starts a **fresh Ubuntu virtual machine (runner)** for each run |
| `actions/checkout` | Downloads your repository onto the runner (without it the runner has no project files) |
| `actions/setup-python` | Installs the Python version you ask for |
| `pip install -r requirements.txt` | Installs dependencies (here only **pytest**) |
| `pytest` | Finds test files and runs each test function. A failing test fails the run |

- `requirements.txt` lists a Python project's third-party packages (the Node.js equivalent is `package.json`).
- **pytest** automatically finds files named `test_*.py` and functions named `test_*`. *Added note:* the demo said "testcalculator.py". For pytest to discover it, the file must be named **`test_calculator.py`** (or `calculator_test.py`).
- The workflow file must live in **`.github/workflows/`**, or GitHub will not run it. The folder starts with a dot but isn't "hidden" in any special way for GitHub.
- The first push ran the pipeline because the **workflow file was part of that push**.
- Each step in the run log (set up job, checkout, set up Python, install, run tests, post-run cleanup) can be opened to see its output.

**Troubleshooting checklist from class**
- Git not found → install it and check `git --version`.
- Login problem on push → check your access token or SSH key. *Added note:* GitHub no longer accepts account passwords for `git push`. Never paste a token into a repo, a screenshot or the chat.
- Remote or branch errors → `git remote -v`, and `git branch` to confirm you are on `main`.
- Workflow doesn't run → file not inside `.github/workflows/`, or a **YAML indentation error** (for example `main` must sit indented under `branches`).
- *Added note:* the demo also pushed a macOS `.DS_Store` file. Add a `.gitignore` for junk files. Also keep **secrets** out of a public repo and use GitHub **Secrets** for keys.

**Homework ideas:** add a **build** job, use your own stack (React, Node.js), add a **Docker build** step ([Week 7](../week-07-containers-and-kubernetes/lesson-01-docker-containers-ecr-and-kubernetes-live-session.md)), or add a deploy step.

---

### 6. Live Takeaway

- Automation improves **reliability and speed**: pipelines remove manual errors and make releases repeatable.
- Branches and pull requests allow safe, parallel work. Canary and blue-green releases allow confident, low-downtime releases.
- Security belongs **inside** the pipeline (scans, secrets), not bolted on later.
- **Next week (Week 13): Infrastructure automation.** Infrastructure as Code, **Terraform** (provision cloud resources from code), **Ansible** (configure servers), and how IaC and CI/CD work together.
