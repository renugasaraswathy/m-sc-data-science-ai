---
title: "Lesson 1: Why Modern Table Formats"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 5: Modern Table Formats and Distributed Computing</span> → Lesson 1: Why Modern Table Formats

---

# Why Modern Table Formats

## Key Concepts

### Module overview
- This module covers how **modern table formats** (**Iceberg, Delta Lake, Hudi**) fix the common problems of data lakes: **updates, consistency and time travel**.
- By the end you should see how they make big-data storage and processing more reliable and efficient.

### The problem with a traditional data lake
- A traditional lake is basically **a giant folder of files** (CSV, JSON, Parquet, ORC): everything is there, but finding or fixing one item is a nightmare (a messy room with clothes, books and tools dumped in one corner).

| Problem | What it means | Analogy |
|---|---|---|
| No ACID transactions | Concurrent writes can corrupt data or lose changes | Two people editing the same doc at once |
| Hard to update or delete | Must **rewrite whole files** | Writing an essay in ink: one mistake, rewrite the page |
| Consistency issues | Partial writes, files that don't match the expected schema | Lego blocks from different sets |
| No versioning / time travel | Can't roll back or query history | Overwriting the same notebook every day |
| Slow query planning | No fine-grained metadata, so the engine opens many files | Flipping through hundreds of pages to find one paragraph |

### What a modern table format is
- File formats like Parquet store data efficiently **inside a file**. A table format **manages the whole collection of files as one table**: a librarian for the library, a traffic manager (lights, signs, lanes) for the data lake.
- **Iceberg, Hudi and Delta Lake** are data-management layers **on top of lake storage** (S3, ADLS, GCS, HDFS).

```mermaid
flowchart TB
    Q["Query engines<br/>Spark, Flink, Trino, Hive"] --> T["Modern table format<br/>Iceberg / Delta Lake / Hudi<br/>metadata, transactions, snapshots, schema"]
    T --> F["Data files<br/>Parquet / ORC / Avro"]
    F --> S["Lake storage<br/>S3 / ADLS / GCS / HDFS"]
```

- What they add:
    - Organise raw files into **logical tables**
    - Track **metadata** (partitions, schemas)
    - **ACID transactions**, **snapshots**, schema changes, like a normal database
    - Work with **batch and streaming** at once (a recorded lecture and a live class together)
- ★ Result: the lake behaves like a structured database **without losing the low cost and flexibility** of cloud storage.

#### Practical points from the live class
- Spark solved the **processing** problem. The next challenge is **storage management**: transactions, updates, deletes and versioning.

```mermaid
flowchart LR
    S["Spark<br/>distributed compute"] --> P["Parquet<br/>columnar files"] --> O["Amazon S3<br/>object storage"]
```

- ★ Writing straight from Spark to raw Parquet on S3 causes serious **consistency and performance** problems, because **S3 is not a real file system** (it is object storage).
- **Fix:** wrap the Parquet files in an open table format (Iceberg or Delta Lake). It adds a lightweight **metadata ledger** on top of S3 that tracks which Parquet files belong to which transaction.
- **Lakehouse, the core problem it solves:** companies used to run two platforms and copy data between them with fragile ETL, causing duplication, stale reports and high cost.

| | Data lake | Data warehouse |
|---|---|---|
| Strength | Cheap storage of massive raw data | Fast SQL analytics, reliable |
| Weakness | No reliability, no ACID, slow for business users | Expensive, proprietary, poor for unstructured data and ML |

- The **lakehouse removes the second copy step**: one platform with lake storage and warehouse reliability.
