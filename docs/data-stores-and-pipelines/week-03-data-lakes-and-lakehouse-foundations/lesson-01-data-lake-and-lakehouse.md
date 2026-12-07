---
title: "Lesson 1: Data Lake and Lakehouse"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 3: Data Lakes and Lakehouse Foundations</span> → Lesson 1: Data Lake and Lakehouse

---

# Data Lake and Lakehouse

## Key Concepts

### 1. Data Lake

- A centralised store that holds **all data in its raw format** (structured, semi-structured, unstructured) until you need it
- Examples: Amazon S3, Azure Data Lake Storage, Google Cloud Storage
- ★ Store now, decide the structure later (a big pantry before you pick a recipe)

| Type | Amazon-style example |
|---|---|
| Structured | Orders, product catalogue, transaction history from operational databases |
| Semi-structured | JSON clickstream logs |
| Unstructured | Product images, customer reviews, support call recordings |

```mermaid
flowchart LR
    B["Batch ingestion<br/>(daily, every few hours)"] --> RAW["Raw landing zone<br/>stored as-is"]
    ST["Real-time streaming"] --> RAW
    RAW -->|"transform"| REF["Processed / refined data<br/>(still in the lake)"]
    REF --> C1["BI and reports"]
    REF --> C2["Data warehouse"]
    REF --> C3["Real-time alerts"]
    REF --> C4["Search / query"]
```

#### Challenges of a data lake
| Challenge | Example |
|---|---|
| ★ No ACID transactions | Two applications writing to the same file can lose or mix entries |
| Schema inconsistency | A Hive or Redshift table built on clickstream data breaks when new fields (view time, time on page) or changed field names/types arrive (schema evolution) |
| Hard to use for BI | Power BI and Tableau expect neat tables, not raw files |
| Slow queries | No indexing or caching, so finding data is slow |

- A lake is great for storage, but needs extra systems to be analytics-ready

---

### 2. Lakehouse

- Lake flexibility + warehouse reliability and performance on one platform
- Adds: **ACID transactions** (e.g. update a record in place), **schema enforcement and evolution**, **indexing and caching**, **unified batch + streaming**, and **direct BI connectivity** (Power BI queries without moving data)
- Technologies: **Delta Lake (Databricks), Apache Iceberg, Apache Hudi**

```mermaid
flowchart LR
    subgraph DW["Data warehouse"]
        W1["Sources"] --> W2["Clean, transform, structure<br/>BEFORE loading"] --> W3["Warehouse"]
    end
    subgraph DL["Data lake"]
        L1["All raw data, no schema"] --> L2["Storage layer"]
    end
    subgraph LH["Lakehouse"]
        H1["All raw data"] --> H2["Storage (lake)"] --> H3["Lakehouse layer<br/>ACID, schema, indexing"] --> H4["BI + ML directly"]
    end
```

- Example (Netflix): clickstream logs, watch events and subscription transactions sit cheaply in an S3 raw zone; Delta Lake on top organises, indexes and enforces schema; data scientists predict what you watch next while the business builds dashboards without a separate warehouse

| | Data warehouse | Data lake | Lakehouse |
|---|---|---|---|
| Data | Structured, cleaned first | Everything, raw | Everything |
| Strength | Great for BI, rigid | Flexible, cheap | Flexibility + reliability + speed |
| Weakness | Poor for raw/unstructured | Hard to manage and query | — |
