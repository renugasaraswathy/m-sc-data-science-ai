---
title: "Lesson 1: The Modern Data Stack"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 4: Data Infrastructure and Spark Internals</span> → Lesson 1: The Modern Data Stack

---

# The Modern Data Stack

## Key Concepts

### What is a data stack
- The full toolkit an organisation uses to handle data from start to finish, covering the whole lifecycle: **ingestion → storage → processing → analytics → governance**

```mermaid
flowchart LR
    SRC["Sources<br/>OLTP, CRM, apps, IoT"] --> ING["Ingestion<br/>batch or streaming"]
    ING --> STO["Storage<br/>lake, warehouse, lakehouse"]
    STO --> PRO["Processing<br/>clean, transform, enrich"]
    PRO --> ANA["Analytics and BI"]
    ORC["Orchestration<br/>schedule and monitor workflows"] -.-> ING
    ORC -.-> PRO
    GOV["Governance and security"] -.-> STO
    GOV -.-> ANA
```

### The layers
| Layer | What happens | Tools |
|---|---|---|
| **Data sources** | Where data is born: web/mobile apps (clickstream), CRMs (Salesforce), IoT sensors, databases and SaaS apps (MySQL, Zendesk). Structured, semi-structured or unstructured. | |
| **Ingestion** | **Batch** (periodic, e.g. daily sales via ETL) or **streaming** (real time, e.g. stock prices, delivery GPS) | Streaming: Kafka, AWS Kinesis, Fivetran, Airbyte |
| **Storage** | Raw or processed data in a **lake** (S3, GCS, ADLS), **warehouse** (Snowflake, BigQuery, Redshift) or **lakehouse** (Databricks, Delta Lake, Iceberg, Hudi) | |
| **Processing** | Clean, transform, enrich: joins, aggregations, data-quality checks | Batch: Spark, dbt, Hive. Streaming: Flink, Kafka Streams, Spark Structured Streaming |
| **Analytics and BI** | Business users visualise data; self-service for non-technical users (even chatbots: "what are today's sales?") | Tableau, Power BI, Looker, Superset |
| **Orchestration** | Schedule, run in order, monitor and retry workflows (ingest → process → load) | Apache Airflow, Dagster, Prefect |
| **Governance and security** | Trustworthy, compliant, secure data: catalogue, lineage, access control, **PII masking** | Collibra, AWS Lake Formation |

#### PII masking example
- A table holds customer ID, phone number and Aadhaar number. Business user 2 must not see the sensitive columns at all (access control), while business user 1 may query the table but sees the sensitive values **masked**.

### Summary
- A modern stack ingests from anywhere, stores it, cleans it into a usable form, serves real-time and batch analytics, and keeps everything governed, secure and compliant. Without a structured approach, data becomes a mess quickly.
