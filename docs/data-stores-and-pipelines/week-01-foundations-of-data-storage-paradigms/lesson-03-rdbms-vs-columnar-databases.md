---
title: "Lesson 3: RDBMS vs Columnar Databases"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 1: Foundations of Data Storage Paradigms</span> → Lesson 3: RDBMS vs Columnar Databases

---

# RDBMS vs Columnar Databases

## Key Concepts

### RDBMS

#### Key Features
- **Tables** — data is stored in tables with rows and columns
- **Relationships** — maintained across different data sets
- **SQL** — used for managing and querying the database

#### RDBMS Internal Data Storage
- Data is stored sequentially, row by row
- All column values are stored together within each row

### Columnar Database

#### What is a Columnar Database
- **Data storage method** — stores data by columns instead of rows
- **File structure** — each column is stored in a separate file or memory block
- **Optimisation** — optimised for read-heavy analytical workloads
- **Applications** — common in data warehousing and business intelligence

#### Row-based vs Column-based Storage

```mermaid
flowchart TB
    subgraph Row["Row-based Storage (RDBMS)"]
        R1["Row 1: id, name, age"]
        R2["Row 2: id, name, age"]
    end
    subgraph Col["Column-based Storage (Columnar DB)"]
        C1["Column: id"]
        C2["Column: name"]
        C3["Column: age"]
    end
```

- Because each column is stored separately, a query only needs to scan the columns it actually needs, instead of reading whole rows — much faster for analytical queries that aggregate a few columns across many rows

### RDBMS vs Columnar — Use Case Matrix

| Use Case | Preferred DB Type | Reason | Examples |
|---|---|---|---|
| Banking/Financial Transactions | RDBMS | Requires strong ACID compliance, fast inserts/updates, real-time consistency | PostgreSQL, Oracle, MySQL |
| E-commerce Order System | RDBMS | Handles many real-time transactions (orders, payments, users) | Amazon uses Aurora |
| Healthcare Records | RDBMS | Patient data requires ACID transactions and privacy regulations | MS SQL Server, Oracle |
| Sales Dashboard (Monthly/Quarterly) | Columnar DB | Summarises huge volumes of historical data; fast aggregations across time, regions, products | Redshift, BigQuery |
| Customer Segmentation & Analytics | Columnar DB | Segmenting 10M+ customers based on age, region, behaviour — reads on a few columns across many rows | Snowflake, ClickHouse |
| Ride-sharing Data (e.g. Uber trip analysis) | Columnar DB | Trip history used for pricing models, regional insights, heatmaps | Uber uses Hadoop, Hive |
| Streaming Analytics (viewership, ad clicks) | Columnar DB | Analytics on millions of views: how long users watched, what was skipped | Netflix (Presto, Redshift) |
| Log Analysis/Application Monitoring | Columnar DB | Ingests logs from servers, enables time-series queries for DevOps | Apache Druid, Amazon Redshift |
| Business Intelligence Reports | Columnar DB | BI tools like Tableau or Power BI run queries for trends, KPIs | BigQuery, Snowflake |

#### Practical points from the live class
- ★ **Same logical table, different physical layout.** The table you query is identical; only the storage layout and compute strategy change.

| | Row-oriented | Column-oriented |
|---|---|---|
| Mental model | "Give me this **record**" | "Give me this **attribute** across many records" |
| Shape of query | Few rows × many columns | Many rows × few columns |
| Fits | Point lookups, INSERT / UPDATE / DELETE, transactions | Scans, aggregations, analytical projections |
| Example | `SELECT * FROM bookings WHERE booking_id = 101` | `SELECT city, SUM(fare) FROM bookings GROUP BY city` |

- The revenue-by-city query needs only 2 of 7 columns. A row store still reads all 7 for every row (wasted I/O); a column store reads just `city` and `fare`.
- On disk, data is stored in **pages**, not literal rows or columns. A row store keeps a record's values together in a page, so one page read returns the whole record (fast point lookup). A column store keeps each column's values together, so a scan reads fewer pages.
- **OLTP access path**: application → SQL → index or page lookup → read/write row → `COMMIT` or `ROLLBACK`.
- Every query, including an UPDATE, starts with a **scan or lookup**, so both layouts are really about reducing I/O.
- Is OLTP always row-based? Mostly yes, but the line is about workload, not a rule: PostgreSQL, Oracle and MySQL can run simple aggregations too. At very large scale you move analytics to a column-oriented engine.
- Analytics usually touch only a few columns of a wide table; a query that needs *all* columns behaves like a transactional lookup.
- Design principle: ★ **efficient storage cannot be separated from the queries the system must execute.** Workload → access pattern → physical layout → architecture.
