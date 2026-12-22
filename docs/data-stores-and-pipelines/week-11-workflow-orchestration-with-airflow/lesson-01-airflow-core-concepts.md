---
title: "Lesson 1: Airflow Core Concepts"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 11: Workflow Orchestration with Airflow</span> → Lesson 1: Airflow Core Concepts

---

# Airflow Core Concepts

*Apache Airflow schedules and monitors pipelines. This lesson covers its building blocks; later lessons build DAGs and run workflows.*

```mermaid
flowchart LR
    S["Scheduler<br/>decides when"] --> E["Executor<br/>runs the task"]
    E --> T["Task<br/>an operator with settings"]
    T --> H["Hook<br/>connects to DB, S3, API"]
    U["Web UI<br/>monitor, trigger, logs"] -.-> S
```

## Key Concepts

### DAG (Directed Acyclic Graph)
- A **collection of tasks with defined dependencies**: the **blueprint** of a workflow. *Directed*: flows one way. *Acyclic*: no loops, no going back.
- Example: extract, transform, load, then notify. The DAG has an ID (`etl_pipeline`) and a **schedule** (`daily`) and says the order of the tasks.

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

with DAG(dag_id="etl_pipeline", schedule="@daily", start_date=datetime(2025, 1, 1)) as dag:
    extract   = PythonOperator(task_id="extract_data",   python_callable=extract_fn)
    transform = PythonOperator(task_id="transform_data", python_callable=transform_fn)
    load      = PythonOperator(task_id="load_data",      python_callable=load_fn)

    extract >> transform >> load
```
- Each `python_callable` can itself run a Python program that holds the real extract, transform or load rules.
- Added note: the older argument name is `schedule_interval`; newer Airflow versions use `schedule`. The code above is a sketch based on the lesson's description.

### Task and operator
| Concept | Meaning |
|---|---|
| **Task** | The **smallest unit of execution**: one step (run a Python function, run a SQL query, submit a Spark job, send an email). In the lesson's example DAG, extract, transform, formatting steps, load and notify are all tasks |
| **Operator** | A **template that defines what a task does**; a task is an operator with its settings filled in |

| Built-in operator | Use it to |
|---|---|
| **BashOperator** | Run a shell command or script (for example `curl` or `wget` to fetch a web page, or the command that starts a Python script) |
| **PythonOperator** | Run a Python function |
| **EmailOperator** | Send an email (job done, job failed) |
| **SQL operator** | Run queries on Postgres, MySQL, BigQuery, Snowflake, using a configured connection |
| **SparkSubmitOperator** | Submit a Spark job |

- You can also write **custom operators** with your own business logic.

### Sensor
- A **special operator that waits until a condition is true** before the workflow goes on. Think "wait until ready".
- Examples: wait for a **file to arrive in S3** before running the daily ETL; wait for a **Hive partition** to exist; wait for an **API to return success**.

### Hook
- A **connector to an external system** (database, cloud service, API): Postgres hook, S3 hook, BigQuery hook. Operators often use hooks under the hood.

### Executor
- The part of Airflow that **actually runs tasks**. The choice decides how far your setup scales.

| Executor | How it runs tasks | Typical use |
|---|---|---|
| **Sequential** | One by one | Testing |
| **Local** | In parallel on the **same machine** | Small setups, not distributed |
| **Celery** | Spread across **workers** | Production scaling |
| **Kubernetes** | Each task in its **own pod** | Production on a Kubernetes platform |

- Added note: the sequential executor is mainly for first trials; for local testing many people use the local executor.

### Scheduler and web UI
- **Scheduler**: continuously watches the DAGs and **starts tasks at the right time** (a DAG set to run daily at midnight starts at midnight).
- **Web UI**: the control centre. See running, failed and successful tasks; **trigger or pause** DAGs; read **logs**; view the **dependency graph**. (The next lesson demo explores the UI.)

### XCom (cross-communication)
- Lets tasks **share small pieces of data**: task A finds today's file name and pushes it to XCom; task B pulls it and processes that file.
- ★ **Small data only.** For big data sets use a database, cloud storage or a message queue.

### Connections and variables
| | Stores | Example |
|---|---|---|
| **Connection** | Credentials for an external system | Database user and password, API key |
| **Variable** | Configuration values | File paths, thresholds |

- ★ Best practice: **never hard-code credentials in a DAG**; keep them in connections and variables.

### Task dependencies
- Written in Python with `>>` (downstream) and `<<` (upstream), or with `set_downstream()` and `set_upstream()`.

```python
extract >> transform >> load        # extract first, then transform, then load
load << transform << extract        # the same thing, written upstream
```

```mermaid
flowchart LR
    A["extract"] --> B["transform"] --> C["load"] --> D["notify"]
```

### Summary
Airflow turns a pipeline into a **DAG of tasks**; **operators** define what each task does, **sensors** wait, **hooks** connect, the **scheduler** decides when, the **executor** decides where and how, and the **web UI** lets you watch it. Use **XCom** only for small values and keep secrets in **connections and variables**.

### Where it fits
- In [Error handling](../week-07-batch-data-ingestion/lesson-04-data-validation-and-error-handling.md), Airflow already appeared as a tool with built-in **retries and failure alerts**. In batch ingestion it is the scheduler that runs the nightly job (see [Batch ingestion](../week-06-standard-data-pipeline-architecture/lesson-01-data-ingestion-patterns.md)).

---

### Live class: Airflow components and a food-delivery DAG
*Covered in the live class (Week 12). The same food-delivery events used with Kafka are now processed by an Airflow pipeline, in the Lumen lab (Airflow 2.9.3 inside a virtual environment).*

#### Start Airflow and open the UI
- Start Airflow (it runs in the **virtual environment**, so the `airflow` command is not found outside it). It listens on **port 8080**; open `localhost:8080` in the browser.
- Log in as **`admin`**; the **password is printed in the Airflow terminal** and differs per user.
- Check the version with `airflow version`: the code must match it, because **Airflow 2 and Airflow 3 use different packages and imports**. Here it was **2.9.3**.
- Added note: the class used the names *API server* and *DAG file processor* (Airflow 3 wording). In Airflow 2.9 the web part is called the **webserver**; the roles below are the same.

#### Components and how a task flows through them
```mermaid
flowchart TB
    D["DAG .py files in the dags folder"] --> P["DAG file processor<br/>parses new or changed files"]
    P --> M["Metadata database<br/>records DAGs, runs and states"]
    M --> S["Scheduler<br/>decides when a DAG runs"]
    S --> X["Executor<br/>decides which task goes first and next"]
    X --> TI["Task instance<br/>one per task run"]
    TI --> W["Worker<br/>actually executes it"]
    W --> A["API server / webserver<br/>receives status and serves the UI"]
    A --> M
```

| Component | Job |
|---|---|
| **DAG file processor** | Checks the DAG folder every few minutes; parses new or changed `.py` files and updates the metadata |
| **Metadata database** | Stores every event: DAGs, runs, task states |
| **Scheduler** | Decides **when** a DAG should run (on its schedule, or never automatically if none is set) |
| **Executor** | Part of the scheduler; decides **how** and in what order tasks run. It does **not** run them |
| **Task instance** | One run of one task, created by the executor |
| **Worker** | Executes the task instance |
| **API server** | Serves the UI and receives status updates |

- ★ When a worker finishes, it **reports to the API server**, which updates the metadata. It does not report back to the scheduler or executor.
- **Single node:** everything runs on one machine. **Multi-node:** run several copies for safety and speed: several API servers (if one fails another keeps serving), several DAG file processors (when files change quickly), possibly several schedulers, and **many workers** so independent tasks run in parallel.

#### Folder layout
- DAG files go in `/home/cloud/airflow/dags`. The pipeline writes into four output folders created first: `raw`, `clean`, `gold`, `reports` (the medallion idea again). Create them with `mkdir -p`, and write the DAG with `nano` inside the virtual environment.

#### The DAG: five Python tasks
```mermaid
flowchart LR
    A["extract_orders<br/>copy source to raw/ as is"] --> B["validate_orders<br/>clean/ and rejected"] --> C["transform_orders<br/>latest status per order"] --> D["load_gold<br/>analytics in gold/"] --> E["generate_report<br/>text report in reports/"]
```

| Task | What it does |
|---|---|
| **extract_orders** | Copies the source JSONL file (one order event per line) into `raw/orders.jsonl` **unchanged**, for preservation; counts the lines; raises `FileNotFoundError` if the source is missing; `os.makedirs(..., exist_ok=True)` avoids an error if the folder exists |
| **validate_orders** | Reads from raw. A record is **rejected** if a required field is missing, the event ID is a **duplicate** (tracked in a `seen` set), or the **amount is negative**. Valid records go to `clean/orders.jsonl`, rejected ones to `clean/rejected.jsonl`; counts of both are printed |
| **transform_orders** | Reads only the clean file; keeps the **latest event per order** and writes order-level analytics (order ID, status, last updated, customer, restaurant, delivery partner, area, amount) to `gold/` as CSV |
| **load_gold** | Loads the gold analytics for analysis |
| **generate_report** | Builds a daily summary report (text) in `reports/` |

#### DAG settings
| Setting | Meaning in the demo |
|---|---|
| `owner` | The team that owns the DAG (food data engineering) |
| `depends_on_past=False` | A run does not wait for the previous run to succeed |
| `retries=2`, `retry_delay` 1 minute | If a task fails (say, a network problem), Airflow retries up to 2 times, one minute apart, before marking it failed |
| `dag_id` | The name shown in the UI |
| `start_date`, `description`, `tags` | Metadata; tags are for filtering |
| `schedule=None` | **No automatic schedule**: runs only when triggered by hand. Use a cron or preset (`@daily`) to run on time |
| `catchup=False` | Do **not** create runs for past intervals that were missed |

- Added note: the live class said `schedule=None` "starts immediately". It means **no schedule**; the DAG starts only when you trigger it.
- Each function becomes a `PythonOperator(task_id=..., python_callable=...)`. Dependencies: `extract >> validate >> transform >> load >> report`. A task with **no dependency runs in parallel** with the others; write independent tasks on separate lines.

#### Running and reading the results
- Find the DAG in the UI, **trigger** it, or **pause** it. **Graph view** shows the chain; **green = success, red = failed**. It ran twice in the class.
- **Try the retry:** change the source path so the file is missing, save, and watch Airflow retry twice (1 minute apart) before failing.
- Output check (terminal): `raw/orders.jsonl` holds the extracted events; `clean/orders.jsonl` the valid ones; `rejected.jsonl` was **empty** (every order had an ID and a positive amount); gold has the latest status per order; the summary file shows:

| Business metric | Value |
|---|---|
| Total orders | 50 |
| Total events | 290 |
| Delivered orders | 47 |
| Revenue | 20,380 |

- Derived from those numbers: delivered share = 47 / 50 = **94%**; average delivered order = 20,380 / 47 = **about 433.62**.

#### Other notes from the class
- Use an SQL operator (instead of a Python operator) to run queries on PostgreSQL; there is also a Bash operator for shell scripts.
- Everything must be done inside the virtual environment because Airflow is installed there.
- Sample question papers and summary notes were posted in the course announcements; use them as **reference**, not as the only preparation.
