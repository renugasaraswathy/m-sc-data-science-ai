---
title: "Lesson 4: Demo on Building an ETL Pipeline with PySpark"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 8: ETL and ELT Pipelines</span> → Lesson 4: Demo on Building an ETL Pipeline with PySpark

---

# Demo on Building an ETL Pipeline with PySpark

## Key Concepts

### 1. Use case overview: an e-commerce ETL pipeline

- Three data domains, each with **its own dedicated PySpark pipeline**:

| Dataset | Content | Pipeline |
|---|---|---|
| Products | Catalogue and pricing | `products_pipeline.py` |
| Customers | Profiles and preferences | `customers_pipeline.py` |
| Orders | Transactions and order history | `orders_pipeline.py` |

- Each pipeline does **extract, transform (clean), validate (data quality), load**, and writes to the target zone (gold layer), called a **catalogue table** here (just a name for the final table).
- On top, a separate **consumption pipeline** reads the three tables, applies business logic and computes **KPIs**, then loads them to S3, Snowflake, Redshift or BigQuery.

```mermaid
flowchart TB
    P["products_pipeline"] --> PT["Products table"]
    C["customers_pipeline"] --> CT["Customers table"]
    O["orders_pipeline"] --> OT["Orders table"]
    PT --> K["consumption pipeline<br/>enrich + KPIs"]
    CT --> K
    OT --> K
    K --> G["KPI tables in gold layer"]
```
- ★ **Production rule:** one pipeline per table, plus one consumption pipeline on top.

---

### 2. Production project layout

- Earlier demos put ingestion, logging, Spark session and data-quality checks in **one script**. Production code is split:

```
ecom_etls/
  requirements.txt     dependencies to install
  configs/             config.yaml: Spark, paths, DQ rules
  libs/                reusable code: spark_session.py, log.py, dq.py, utils.py
  pipelines/           customers, orders, products, consumption
  scripts/             run helpers
```
- It can be refined further (separate extract, transform and load modules in their own folders). "This is not the final layout."

| Part | Contents |
|---|---|
| **Config (`config.yaml`)** | Spark settings (e.g. **shuffle partitions = 8**, Delta and S3 libraries), input and output **paths** (raw products, customers, orders; bronze, gold, KPI folders; S3 buckets), **DQ rules** (required product fields: id, name, category, price; minimum price 0.0; email regex), plus a separate consumption config |
| **`dq.py`** | Config-driven checks: `enforce_not_null`, positive value, regex, allowed values, dedup, max |
| **Logging and Spark session** | A logger factory and a `get_spark()` that builds the session **from config** |
| **`utils.py`** | `get_last_timestamp` and `set_last_timestamp`, plus reusable write helpers (write to bronze, write to Delta) |

- ★ Why config-driven: change a rule or path in YAML, not in the code, and reuse the same functions everywhere.

---

### 3. Incremental loading with a watermark

- A pipeline runs **every day**: day 0 loads everything; later days must take **only new and changed records**.
- Example: on 6 Sep you read 1,000 customer records and store the **last timestamp** of that run. On 7 Sep 50 new or updated records arrive. The pipeline reads the stored timestamp and keeps only rows with `updated_at > last_timestamp`, so just **50** are read, not 1,050.
- The last timestamp (the **watermark**) is stored in a **separate Delta table**, per dataset: `get_last_timestamp` before extraction, `set_last_timestamp` after a successful load.

```mermaid
flowchart LR
    W["Delta table:<br/>last timestamp"] --> G["get_last_timestamp"] --> F["Filter: updated_at > last"] --> N{"Any new rows?"}
    N -- "No" --> X["Log and exit"]
    N -- "Yes" --> T["Transform + DQ"] --> M["MERGE into Delta table"] --> S["set_last_timestamp"] --> W
```

---

### 4. The customers pipeline step by step

1. **Spark session** from `libs.spark_session.get_spark` and a logger from `libs.log.get_logger`.
2. **Extract:** read raw customer JSON from the S3 path in config; write the raw data to the **bronze layer** for lineage and historical traceability; add an `updated_at` column (time consumed); filter by the watermark. If nothing new, log and stop (if/else).
3. **Transform:** capitalise first and last name, lower-case the email; enrich with `full_name` (first + last).
4. **Data quality:** `enforce_not_null` on required fields, dedup check, and so on.
5. **Load:** **upsert with Delta `MERGE`**: a matching customer ID is **updated**, an ID not in the target is **inserted**.
6. **Update the watermark** (e.g. set to that day's run time).

- Orders and products follow the same shape. The orders pipeline standardises column types and formats, **selects only relevant fields**, applies `enforce_not_null`, `enforce_positive`, `enforce_max`, and adds **referential integrity** checks (every order points to a real customer and product), then merges to Delta. Products are written **partitioned by category**.

---

### 5. The consumption pipeline and KPIs

- Reads the freshly ingested customers, products and orders, keeps only the **affected** data, enriches it, and computes KPIs, saved to gold:

| KPI | Meaning |
|---|---|
| Daily revenue by category | Sales amount per category per day |
| Daily average order value | Revenue divided by orders per day |
| Customer lifetime value (affected customers) | Total value per customer; **repeat customers** = more than one order |
| Top 20 products, last 7 days | Ranked by sales amount |
| Category growth week on week | WoW percentage change |
| Country revenue share | Revenue and its percentage per country, to find strong and weak markets |
| New vs returning customers by day | Customers placing their first vs later orders |

---

### 6. Running and monitoring

- Run each pipeline with **`spark-submit`**, naming the dependency packages and the program; executor memory, driver memory and number of executors can be set (not needed on a single node).
- Demo order: products, customers (reported **"no new changed customers"**, i.e. no incremental records), orders, then consumption.
- The **Spark UI** shows jobs, stages and tasks running in parallel, executors, memory (about 434 MB assigned, ~696 KB used in the demo), shuffle read and write, lineage, row counts and **data skew** in the SQL/DataFrame tab.
- A job splits into stages, a stage into parallel tasks (about 50 tasks completed in the consumption run).

- Added note: the transcript says "RDS pipeline" for what is the **orders** pipeline, "branch layer" for **bronze layer**, "upsert medge" for **upsert MERGE**, "new assets returning" for **new vs returning** customers, and a watermark "7th September 1818", which reads as **18:18** on 7 September. "Goal layer" means **gold layer**.
