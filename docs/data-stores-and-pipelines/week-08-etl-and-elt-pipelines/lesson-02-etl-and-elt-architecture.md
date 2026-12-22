---
title: "Lesson 2: ETL and ELT Architecture"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 8: ETL and ELT Pipelines</span> → Lesson 2: ETL and ELT Architecture

---

# ETL and ELT Architecture

## Key Concepts

### 1. ETL architecture: a multi-layered kitchen

```mermaid
flowchart LR
    SRC["Sources"] --> EX["Extract layer"] --> ST["Staging area<br/>temporary pantry"] --> TR["Transformation layer<br/>chef's workstation"] --> LD["Load layer"] --> TG["Warehouse, lake or NoSQL"]
    MD["Metadata, audit, logging"] -.-> EX
    MD -.-> TR
    MD -.-> LD
    OR["Orchestration"] -.-> EX
    OR -.-> TR
    OR -.-> LD
```

#### Extract layer
- Connects to structured and unstructured sources: databases (PostgreSQL, Oracle, MongoDB), APIs (REST, GraphQL: Shopify, Stripe), files (CSV, Parquet, on-prem or cloud), streams (Kafka, Kinesis), SaaS apps (Salesforce, Zendesk).
- Example: product data from PostgreSQL, payments from Stripe's API, support tickets from Zendesk. In PySpark, the database part uses **JDBC** with URL, table, user, password and driver (see [JDBC-Based Ingestion](../week-07-batch-data-ingestion/lesson-02-jdbc-based-ingestion.md)).

#### Staging layer
- A **temporary holding zone** for raw or semi-structured data (a prep table before cooking).
- ★ Why it matters: if a transformation fails you still have the raw data to **debug**, and you can **retry without going back to the source**.
- Tools: S3, Google Cloud Storage, Azure Blob, on-prem HDFS. Formats: CSV, Avro, ORC, Parquet.

#### Transformation layer (the heart of ETL)
- Apply business rules: remove nulls or invalid values, convert strings to dates, deduplicate, join (users with orders), aggregate (sales by month or region).
- Example: keep only rows with a valid email and a positive amount, then join to customers for total sales per customer.
- Tools: PySpark, dbt, Apache Beam, plain SQL; **Great Expectations** for data quality checks.

#### Load layer
- Targets: warehouses (Snowflake, BigQuery, Redshift), lakes (S3, Delta Lake, Iceberg), NoSQL stores (Elasticsearch, MongoDB, useful for search and APIs). In PySpark, a DataFrame is written to Snowflake by giving its URL, table and credentials.

#### Metadata, audit and logging layer
- Metadata says what data exists and where it came from; logging shows job status, errors and record counts; auditing gives compliance and traceability (**data lineage**). Tools: Apache Atlas, Airflow logs, custom logging scripts.

#### Orchestration layer
- Controls **execution order and schedule**: extract before transform, transform before load. Tools: **Apache Airflow**, Dagster, Prefect, AWS Step Functions.
- An Airflow **DAG** declares the schedule (hour, minute, day) and the tasks in order. Illustrative sketch:

```python
with DAG("etl_daily", schedule_interval="0 2 * * *", start_date=...) as dag:
    extract   = PythonOperator(task_id="extract",   python_callable=extract_fn)
    transform = PythonOperator(task_id="transform", python_callable=transform_fn)
    load      = PythonOperator(task_id="load",      python_callable=load_fn)
    extract >> transform >> load
```

| Layer | Kitchen analogy |
|---|---|
| Extract | Bring in raw ingredients |
| Staging | Temporary pantry or prep table |
| Transform | Chef's workstation |
| Load | Plating the dish for customers |
| Metadata and logging | Cooking journal |
| Orchestration | Kitchen manager keeping order and time |

---

### 2. ELT architecture with a cloud data warehouse

```mermaid
flowchart LR
    SRC["Sources<br/>databases, APIs, SaaS, files, streams"] --> ING["Ingestion layer<br/>Fivetran, Airbyte, NiFi"] --> DW["Cloud warehouse<br/>raw + transformed data"]
    DW --> TR["Transformation inside<br/>SQL, dbt, stored procedures"] --> DW
    DW --> BI["Semantic / BI layer<br/>Looker, Tableau, Power BI, ML"]
```

- Built for cloud-native systems (**Snowflake, BigQuery, Redshift, Databricks**). Instead of cleaning before loading, **push all raw data into the warehouse first, then transform inside it**.
- Suits large-scale analytics, **changing schemas**, rapid development and experimentation.

| Component | Role |
|---|---|
| Data sources | Same as ETL |
| Ingestion layer | **Extract and load raw data** directly into the warehouse; tools handle schema syncing, retries ("rate-rise" in the transcript, taken to mean retries) and historical tracking |
| Cloud data warehouse | Stores **both raw and transformed** data |
| Transformation layer | Model, clean and aggregate **inside** the warehouse with SQL, dbt or stored procedures |
| Semantic / BI layer | Looker, Tableau, Power BI, or ML pipelines consume the ready data |

#### Why ELT is popular
- Scales easily with the cloud; keeps raw data for **reprocessing and audit**; simpler for SQL-first teams.
- ★ **ELT shifts the heavy lifting from the pipeline to the powerful cloud warehouse.**

| | ETL architecture | ELT architecture |
|---|---|---|
| Layers | Extract, staging, transform, load, plus metadata, logging, orchestration | Ingest (EL), warehouse, in-warehouse transform, BI |
| Where the compute is | Separate transformation engine | The warehouse itself |
| Staging | Separate area | The raw zone in the warehouse |
| Best fit | Complex logic, legacy, masking before load | Cloud-native, SQL-first |

- Added note: "RBI tools" in the transcript means **BI tools**.
