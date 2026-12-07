---
title: "Lesson 2: OLTP vs OLAP"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 1: Foundations of Data Storage Paradigms</span> → Lesson 2: OLTP vs OLAP

---

# OLTP vs OLAP

## Key Concepts

### OLTP (Online Transaction Processing)
- Handles real-time insert/update/delete operations — CRUD
- Backed by ACID properties, so each transaction is reliable and consistent
- Examples: e-commerce apps, ride-sharing apps

### OLAP (Online Analytical Processing)
- Not built for real-time transactions — designed for analysing large volumes of data
- Used for business decision making
- Powerful: provides multi-dimensional views of data
- Examples: sales analytics (top-selling products by quarter), financial forecasting

### OLTP vs OLAP — Use Case Comparison

| Characteristic | OLTP | OLAP |
|---|---|---|
| Purpose | Day-to-day transactions | Historical data analysis |
| Data volume | Low to medium (real-time) | High volume (batch/historical) |
| Query types | Simple, fast (CRUD) | Complex (aggregations, joins) |
| DB type | Relational DB (MySQL, PostgreSQL) | DW / Columnar DB (Redshift, Snowflake) |

#### Practical points from the live class
- ★ **Every real application uses all three kinds of store**, not just one:

```mermaid
flowchart LR
    APP["Application<br/>(e.g. ride booking)"] --> OLTP["OLTP database<br/>orders, payments, bookings"]
    APP --> LAKE["Raw storage / data lake<br/>every click, log, GPS ping, as-is"]
    LAKE --> OLAP["OLAP / analytics<br/>queries on raw + history"]
    OLAP --> INS["Insights<br/>offers, pricing, planning"]
    INS --> APP
```

- **Why raw data is kept**: you can't decide on the fly which click or search matters (think of the Big Billion Days sale, where every click is stored to plan offers). Raw logs are not transactional; they feed analysis.
- ★ **Why keep OLTP and OLAP apart**: PostgreSQL *can* do both, but heavy analysis during peak ordering slows the orders down. Companies run analytics on a **separate server, a snapshot or a copy**, so analysis and transactions run in parallel without disturbing each other.
    - The separation is about **servers and load**, not about the tool; you can use the same software on two servers.
    - The analytical copy is refreshed on a schedule. **Incremental** sync (only what changed since the last pick-up) keeps this cheap, and the business accepts a delay (e.g. 10 to 30 minutes) for analysis.
- **Small vs large systems**: a small business can keep everything in one MySQL/Oracle database. Netflix and Amazon also started with a single database and split it up only when load outgrew it.
- **Practice stack used in the live class** (free alternatives to cloud services): PostgreSQL (OLTP) → MinIO (an S3-like object store, the lake) → DuckDB (analytical engine). See Week 3.
