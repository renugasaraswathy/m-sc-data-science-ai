---
title: "Lesson 4: Amazon Redshift"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 2: Modern Data Warehousing</span> → Lesson 4: Amazon Redshift

---

# Amazon Redshift

## Key Concepts

### Overview
- AWS's **fully managed, petabyte-scale** data warehouse for analytics (dashboards, reporting, data science)
- Uses **MPP** (leader node + compute nodes, shared-nothing) to split queries across nodes
- Tightly integrated with AWS: batch loading, real-time ingestion, and **Redshift Spectrum** to query S3 data without loading it
- Examples: Amazon India (clicks, inventory, daily transactions on top of an S3 lake), Paytm (fraud models), Ola

### Two deployment options
| | Provisioned cluster | Serverless |
|---|---|---|
| You choose | Cluster size, number of nodes, node type | Nothing: AWS provisions and scales compute |
| Billing | For the cluster | Per second of compute used |
| Best for | Steady, predictable, high-volume workloads (24x7) | Unpredictable workloads, or no infrastructure management |
| Architecture | Leader + compute nodes | Same underlying leader / compute design |

- In both cases, Redshift loads data from S3 and connects to BI tools (QuickSight, Tableau, Power BI)

### Serverless concepts
| Term | Meaning |
|---|---|
| **Namespace** | A collection of database objects and users (schemas, tables, users, data shares) |
| **Workgroup** | A collection of compute resources |

- A default namespace and workgroup are created automatically. An **IAM role** is needed so Redshift can read S3 (full access in the demo; read-only is enough if you only read).

### Demo flow
```mermaid
flowchart TD
    A["Create Redshift Serverless<br/>(trial credit about $300, default settings, db 'dev')"] --> B["Attach IAM role for S3 access"]
    B --> C["Open the query editor"]
    C --> D["Load AWS sample 'ticket' database<br/>(BookMyShow-like: users, event, sales, ...)"]
    D --> E["Run sample queries<br/>sales per event, quantity per buyer, sales per date"]
    C --> F["Create own tables: users, event, sales"]
    F --> G["COPY from S3 files (pipe-delimited .txt)"]
    G --> H["Analytics: top 10 buyers by quantity,<br/>99.9th percentile of gross sales"]
```

- Loaded in seconds even on the free tier: about **49,989 user rows in 4.1 s** and **3,767 events in 2.9 s**
- Results can be charted and exported as CSV or JSON
- ★ Loading S3 data into the warehouse **duplicates** it: fine for small data. For large data, use **Redshift Spectrum** to analyse it in S3 instead (a lakehouse-style design).
- Value shown: events, sales and users came from three systems; the warehouse brought them to one place so one SQL query could join them

### Summary
- Fully managed, MPP-based, deeply integrated with AWS; best fit if you are already on AWS
