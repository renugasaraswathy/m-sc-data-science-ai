---
title: "Lesson 1: ETL and ELT Concepts"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 8: ETL and ELT Pipelines</span> → Lesson 1: ETL and ELT Concepts

---

# ETL and ELT Concepts

*This week compares the two ways of moving data into analytics storage, shows their architectures, gives a decision framework, and ends with a hands-on PySpark ETL pipeline.*

## Key Concepts

### 1. ETL: Extract, Transform, Load

```mermaid
flowchart LR
    S["Sources<br/>databases, APIs, files, streams"] --> E["Extract"] --> T["Transform<br/>clean, join, mask, aggregate"] --> L["Load"] --> W["Warehouse or lake"]
```

#### What it is
- A data integration process that moves data from many sources into a central store (warehouse or lake), **cleaning it on the way in**.
- Analogy: cooking a meal. Take ingredients from the fridge (extract), chop and cook (transform), put the finished dish on a plate (load).

#### The three steps
| Step | What happens | Examples |
|---|---|---|
| **Extract** | Pull raw data from one or more sources | Databases (MySQL, PostgreSQL), APIs, files (CSV, JSON, Parquet), streams (Kafka, Kinesis) |
| **Transform** | Make data consistent and analysis-ready | Remove invalid or duplicate records, join datasets, convert types, **mask sensitive data** (credit card numbers), aggregate (total sales per month) |
| **Load** | Write the result to the target | Snowflake, BigQuery, Redshift, or a lake (S3, HDFS) |

#### Retail example
- Extract orders from PostgreSQL and payments from the Stripe API. Transform: drop invalid orders, group sales by region, mask customer IDs. Load into the warehouse, then report "top 10 products last month" or "revenue by region".

#### ETL tools
| Type | Tools |
|---|---|
| Open source | Apache NiFi, Airbyte, Singer, Talend |
| Cloud-native | AWS Glue, Azure Data Factory, GCP Dataflow |
| Commercial (paid) | Informatica, Fivetran |
| Custom code | PySpark pipelines + Apache Airflow or dbt |

- Added note: the transcript wrote "8-byte", "PyTran" and "Talent"; these are **Airbyte**, **Fivetran** and **Talend**. Fivetran and Airbyte are mostly used for the extract-and-load part of ELT.

---

### 2. ELT: Extract, Load, Transform

```mermaid
flowchart LR
    S["Sources"] --> E["Extract"] --> L["Load raw data"] --> W["Cloud warehouse or lake"] --> T["Transform inside<br/>(SQL, dbt)"] --> A["Analytics-ready tables"]
```

#### What it is
- Same three steps, **different order**: load the raw data first, transform it **after loading, inside the warehouse**, using its powerful engine.
- Analogy: moving into a new apartment. Bring all the boxes in first, unpack and organise them in the new space. ETL is the opposite: clean and sort everything before you move in.
- ★ Takes advantage of the **massive compute of cloud platforms**; transformation happens **on demand**.

#### Example and tools
- Raw logs are extracted and loaded straight into BigQuery or Snowflake. SQL scripts (or the warehouse's MPP engine) then turn the raw tables into analytics-ready datasets. Very useful for huge data because warehouses are built for heavy computation.
- Tools: **dbt** (data build tool), **Fivetran**, **Stitch**, **Airbyte**. Teams focus on **SQL transformations** instead of managing heavy ETL infrastructure.
- Added note: "MVP engines" in the transcript means **MPP** (massively parallel processing) engines.

#### ETL vs ELT in one table
| | ETL | ELT |
|---|---|---|
| Order | Extract, **Transform**, Load | Extract, **Load**, Transform |
| Where transformation runs | Before the warehouse (separate engine, e.g. Spark) | Inside the warehouse |
| What the warehouse stores | Clean, curated data | **Raw** data plus transformed tables |
| Analogy | Professional kitchen: dishes prepared before reaching the dining hall | Buffet: raw ingredients delivered, chefs cook on demand in a big kitchen |
| Typical tools | Informatica, Talend, SSIS | dbt, Fivetran, Airbyte |

---

### 3. When to use which
```mermaid
flowchart TB
    Q["Which approach?"] --> A{"Heavy transforms (NLP, AI),<br/>streaming, data must be masked<br/>before storage, or on-prem/legacy?"}
    A -- "Yes" --> ETL["ETL"]
    A -- "No" --> B{"Cloud warehouse, SQL-based<br/>transforms, keep raw data<br/>for audit?"}
    B -- "Yes" --> ELT["ELT"]
    B -- "Mixed" --> MIX["Use both"]
```

| Choose ETL when | Choose ELT when |
|---|---|
| Heavy transformations (NLP, AI), Python or Spark logic | You use a **cloud data warehouse** |
| Processing **streaming** data | You prefer **SQL-based** transformations |
| **Sensitive data must be masked** before storage | You want to **keep raw data** for auditing and reprocessing |
| On-premise or legacy systems | You use dbt, Fivetran or Airbyte |

| Scenario | Pick | Why |
|---|---|---|
| Daily job with complex logic | ETL | Needs Python or Spark code |
| Ingest CSV files into Snowflake | ELT | Load raw, clean with SQL later |
| Real-time IoT stream | ETL | Kafka plus streaming transformations before storing |
| Marketing dashboards with dbt | ELT | SQL models in the warehouse |
| Sensitive PII before load | ETL | Mask or encrypt before writing to the cloud |

- Many companies **mix both**: a bank uses ETL to mask customer data before loading; an e-commerce company uses ELT with BigQuery for billions of clickstream events.
- ★ The choice depends on **data size, infrastructure and business needs**. Both are essential tools for a data engineer.
- Added note: the video title reads "ELT vs ELT"; it means **ETL vs ELT**.
