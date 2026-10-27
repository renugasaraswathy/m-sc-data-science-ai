---
title: "The Simple Story"
---

[Data Stores & Pipelines](../index.md) → Notes → The Simple Story

---

# The Simple Story

## Key Concepts

### The whole course in one line
Where do we keep data, and how do we pick the right home for it? Every new kind of store was invented because the previous one couldn't cope with a new need.

```mermaid
flowchart LR
    A["Flat files"] --> B["RDBMS"]
    B --> C["Data warehouse"]
    C --> D["Data lake"]
    D --> E["Lakehouse"]
```

- The running example: **a shop that keeps growing** and keeps outgrowing its record-keeping.

---

### 1. Each store solves the last one's problem

| Store | Problem it solved | What it can't do |
|---|---|---|
| **Flat files (CSV)** | Just write rows down | No structure, no query language, no integrity |
| **RDBMS** (MySQL, PostgreSQL, Oracle) | Tables, **SQL**, **ACID**, foreign keys | Not built for heavy analysis of history |
| **Data warehouse** (Snowflake, Redshift, BigQuery) | Consolidates historic data from many departments for analysis and **BI** (Power BI, Tableau) | Great for structured data, poor for text, images, video, audio |
| **Data lake** | Stores everything as-is (structured, semi-structured, unstructured), cheaply | No ACID, no versioning, no consistency, so it decays into a **data swamp** |
| **Lakehouse** | Adds ACID, time travel, indexing/caching and schema evolution *on top of* a lake | — |

- **Warehouse vs lake**: a well-organised library vs a huge hard drive. A warehouse organises data **before** storing it (schema first); a lake stores first and applies the **schema on read**.
- A **lakehouse** = the lake's cheap, flexible storage + the warehouse's reliability and speed.

Go deeper: [The Evolution of Data Storage](../week-01-foundations-of-data-storage-paradigms/lesson-01-the-evolution-of-data-storage.md)

---

### 2. Two kinds of work: doing and analysing

| | OLTP | OLAP |
|---|---|---|
| Job | Day-to-day transactions (CRUD) | Analysing history for decisions |
| Query | Simple and fast | Complex: aggregations, joins |
| Data | Low to medium, real time | Large, batch |
| Lives in | Relational DB | Warehouse / columnar DB |
| Example | Placing an order | Top-selling products by quarter |

Go deeper: [OLTP vs OLAP](../week-01-foundations-of-data-storage-paradigms/lesson-02-oltp-vs-olap.md)

---

### 3. Row stores vs column stores
```mermaid
flowchart TB
    subgraph Row["Row store (RDBMS)"]
        R1["Row 1: id, name, age"]
        R2["Row 2: id, name, age"]
    end
    subgraph Col["Column store"]
        C1["Column: id"]
        C2["Column: name"]
        C3["Column: age"]
    end
```

- **RDBMS** stores whole rows together: ideal for transactions (read or write one record at a time).
- **Columnar** stores each column separately: a query that sums one column across millions of rows reads only that column. Ideal for analytics and BI.
- Rule of thumb: banking, orders and healthcare records → RDBMS. Dashboards, segmentation, logs and streaming analytics → columnar.

Go deeper: [RDBMS vs Columnar Databases](../week-01-foundations-of-data-storage-paradigms/lesson-03-rdbms-vs-columnar-databases.md)

---

### 4. Trust vs speed: ACID, BASE and distributed systems

```mermaid
flowchart LR
    A["ACID<br/>strict and safe"] --- B["BASE<br/>fast and scalable"]
```

- **ACID** (reliable transactions): **A**tomicity (all or nothing), **C**onsistency (valid states only), **I**solation (concurrent transactions don't interfere), **D**urability (once committed, it stays).
- **BASE**: **B**asically **A**vailable (always answers, maybe stale), **S**oft state (state may change over time), **E**ventual consistency (becomes consistent later). Chosen for scalability and speed.
- **Distributed systems** spread data over many machines: no single point of failure, scale by adding machines, fault tolerance, replication.
- **CAP theorem**: Consistency, Availability, Partition tolerance. A distributed system can't maximise all three at once. This is why BASE exists.

Go deeper: [ACID vs BASE Models](../week-01-foundations-of-data-storage-paradigms/lesson-04-acid-vs-base-models.md)

---

### Glossary
| Word | Plain meaning |
|---|---|
| RDBMS | Database of related tables, queried with SQL |
| OLTP / OLAP | Running transactions / analysing history |
| Data warehouse | Organised store of historic structured data |
| BI | Dashboards and reports on top of a warehouse |
| Data lake | Store-everything-as-is repository |
| Data swamp | A lake that became unreliable and unusable |
| Lakehouse | Lake storage with warehouse-style reliability |
| Schema-on-read | Apply structure only when you read the data |
| Columnar database | Stores each column separately, for fast analytics |
| ACID | Strict transaction guarantees |
| BASE | Relaxed guarantees for speed and scale |
| CAP | The trade-off for distributed systems |
