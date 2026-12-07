---
title: "Lesson 3: Snowflake"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 2: Modern Data Warehousing</span> → Lesson 3: Snowflake

---

# Snowflake

## Key Concepts

### Overview
- **Cloud-native, fully managed** data warehouse: no servers or hardware to manage, scale up or down instantly, pay for what you use
- Runs on **AWS, Azure and Google Cloud**: pick the provider you prefer
- Examples: Flipkart scales compute during Big Billion Days then scales back down; Zomato unifies restaurant, customer and delivery data for route optimisation and recommendations; Swiggy also uses it

### Architecture: multi-cluster shared data
```mermaid
flowchart TB
    CS["Cloud services layer<br/>the brain: parsing, optimisation, metadata,<br/>authentication, access control"]
    CS --> C1["Compute: virtual warehouse<br/>for dashboards / BI"]
    CS --> C2["Compute: virtual warehouse<br/>for data science"]
    CS --> C3["Compute: virtual warehouse<br/>for data engineering"]
    C1 --> S["Database storage layer<br/>compressed columnar files<br/>(structured + semi-structured)"]
    C2 --> S
    C3 --> S
```

| Layer | What it does |
|---|---|
| Database storage | All data in compressed **columnar** files; Snowflake handles optimisation, partitioning and indexing automatically |
| Compute (virtual warehouses) | Independent clusters that run queries; one per team so they don't slow each other |
| Cloud services | Query parsing, optimisation, metadata, authentication, access control |

- ★ Separation means **workloads are isolated**: a heavy ML training job won't delay the CEO's dashboard refresh

### Where it sits in the data landscape
```mermaid
flowchart LR
    S1["OLTP databases<br/>MySQL, Postgres, Oracle"] --> SF["Snowflake"]
    S2["SaaS apps<br/>Salesforce, SAP, Shopify"] --> SF
    S3["Streams<br/>Kafka clicks, IoT"] --> SF
    S4["Files in S3 / ADLS / GCS<br/>CSV, JSON, Parquet"] --> SF
    SF --> O1["BI: Power BI, Tableau, Looker"]
    SF --> O2["Data science: Python, R"]
    SF --> O3["Apps, data sharing"]
```

- Snowflake doesn't pull data itself: loading is done by ETL/ELT tools (Fivetran, dbt), or Snowflake queries lake files directly through **external tables** without moving them

### Demo: load and query data
- Free trial: 30 days with about $400 of credit; choose a cloud (AWS), a region, and SQL as the language
- Object hierarchy: ★ **database → schema → table**

```mermaid
flowchart LR
    A["Set role and warehouse<br/>(USE ROLE / USE WAREHOUSE)"] --> B["USE DATABASE"]
    B --> C["CREATE SCHEMA, USE SCHEMA"]
    C --> D["CREATE TABLE menu<br/>(empty at first)"]
    D --> E["CREATE STAGE<br/>connect to the S3 bucket"]
    E --> F["COPY INTO menu<br/>from the stage"]
    F --> G["Query: SELECT, filters,<br/>flatten JSON column"]
```

- Sample data: a food-truck menu ("Tasty Bites"); 100 rows loaded; the health-metrics column is **semi-structured JSON** and was flattened to list ingredients (e.g. for Mango Sticky Rice)
- Built-in charts, query history, and a billing section under Admin
- Two options: **load** the data into Snowflake's internal storage, or **link** the S3 bucket and query it in place to avoid duplicating data

### Summary
- Fully managed, storage / compute / services separated, connects to all major sources, supports many workloads at once
