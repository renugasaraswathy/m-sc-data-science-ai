---
title: "Lesson 1: What Makes a Warehouse Modern"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 2: Modern Data Warehousing</span> → Lesson 1: What Makes a Warehouse Modern

---

# What Makes a Warehouse Modern

## Key Concepts

### 1. Data Warehouses and Why Traditional Ones Aged

#### What is a data warehouse
- A central store that collects data from different systems, organises it and makes it easy to analyse
- Example: an e-commerce company keeps orders (sales system), delivery details (shipment system) and complaints (customer service) in separate systems. A CEO asking "which products sell best in winter?" or "what is our average delivery time?" would otherwise have to dig through each one; the warehouse brings them together for accurate, consistent answers

```mermaid
flowchart LR
    A["Sales system"] --> W["Data warehouse"]
    B["Shipment system"] --> W
    C["Customer service system"] --> W
    W --> D["Analysts and decision makers"]
```

#### Limits of traditional warehouses
| Limit | What it meant |
|---|---|
| High upfront and running cost | Expensive hardware, licences and a data centre (Teradata or Oracle Exadata could cost crores before the first query) |
| Limited scalability | Scaling meant buying and installing servers; a Diwali sale surge slowed reports |
| Compute and storage tied together | Need more processing → must buy more storage too, even if unused |
| Structured data only | JSON logs, Parquet or Avro had to be flattened first |
| Batch-oriented | Overnight ETL jobs, so data was always slightly stale and not suited to real-time dashboards |

- Examples of traditional warehouses: Teradata, Oracle Exadata, IBM Netezza, SAP Business Warehouse

---

### 2. What Makes a Warehouse Modern

- A modern warehouse is built for data that is huge, fast-changing, in many formats, and needed almost instantly
- Examples: **Snowflake, Amazon Redshift, Google BigQuery** (all cloud-native)

| | Traditional | Modern |
|---|---|---|
| Analogy | Owning your delivery trucks: buy trucks, hire drivers (DBAs), one cargo type, can't add trucks fast, busy trucks mean waiting (limited concurrency) | Using FedEx: any package type, scale from 10 to 10,000 deliveries, pick up straight from a partner warehouse, pay for what you use |
| Hardware | Own it | Cloud, elastic |
| Data types | Structured | Structured + semi-structured |
| Latency | Batch | Near real time |
| Cost | Up front | Pay as you use |

#### Key features
| Feature | Meaning | Example |
|---|---|---|
| Cloud native, elastic scaling | Scales resources automatically with demand | Snowflake adds compute clusters at peak query load |
| ★ Separation of compute and storage | Scale each independently: keep petabytes cheaply in storage, start compute only to run analytics | Data in S3, compute spun up on demand |
| Structured + semi-structured | Handles JSON, Avro, Parquet without heavy transformation | BigQuery queries nested JSON directly |
| Data-lake integration | Query raw files in S3, Azure Data Lake or GCS without importing | Redshift Spectrum reads Parquet in S3 |
| ★ MPP | Queries run in parallel across many nodes (see Lesson 2) | Redshift leader node + workers |
| High performance | Columnar storage, compression and query pruning | Pull a few columns out of hundreds fast |
| Concurrency and workload isolation | Many users run heavy queries without slowing each other | Snowflake gives data science, data engineering and BI teams separate virtual warehouses |
| Security and compliance | Encryption, access control, audit logs; GDPR, HIPAA, ISO | |
| Built-in ML | Build and run ML models in SQL, no data export | BigQuery ML, Redshift ML |
| Automation / serverless | Scaling, patching and tuning are automatic | BigQuery is fully serverless |

---

### 3. Integrating with Data Lakes

| | Data lake | Data warehouse |
|---|---|---|
| Holds | Raw data of any type, very cheaply | Cleaned, structured, optimised data |

- Old way: copy all lake data into the warehouse before analysing. New way: **query the lake directly**, avoid duplicates, and combine history with new raw data instantly. Combining lake flexibility with warehouse performance is the **lakehouse** idea.

#### Three ways to integrate
```mermaid
flowchart TB
    L["Data lake (S3 files)"]
    L --> A["1. External tables / federated queries<br/>warehouse tables point at lake files<br/>(Redshift Spectrum)"]
    L --> B["2. Caching / materialisation<br/>frequently used lake data is cached<br/>in the warehouse for speed"]
    L --> C["3. ELT<br/>load raw data first,<br/>transform inside the warehouse"]
```

- **ELT** (extract, load, transform): land raw data (e.g. JSON) in a raw S3 bucket, load it, then transform it later in the warehouse. It differs from ETL, where the transform happens *before* loading.
- **Benefits**: lower cost (raw data stays in cheap storage), flexibility (all data types), faster time to insight (query new data at once), unified analytics (curated history + fresh data in one place)
- Example: a ride-sharing company keeps GPS and IoT logs in S3 and trip summaries in Snowflake; an analyst queries both together without moving data

### Summary
- Traditional: powerful but expensive, slow to scale, limited in data types. Modern: cloud native, elastic, handles all types, integrates with lakes, and runs ML in place.
