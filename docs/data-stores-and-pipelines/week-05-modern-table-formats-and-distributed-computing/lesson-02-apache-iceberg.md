---
title: "Lesson 2: Apache Iceberg"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 5: Modern Table Formats and Distributed Computing</span> → Lesson 2: Apache Iceberg

---

# Apache Iceberg

## Key Concepts

### What is Iceberg
- Open table format that turns a messy lake into **labelled shelves, an inventory list and a history of every change**.
- Features: **ACID transactions**, **schema and partition evolution**, **time travel**, **multi-engine compatibility** (Spark, Flink, Presto/Trino, Hive and more).
- Origin: designed by **Netflix**; built from day one to be **engine-agnostic** (Delta Lake grew out of the Spark ecosystem, Hudi focused on streaming).

### Table format: the metadata tree
```mermaid
flowchart TB
    T["Table"] --> M["metadata.json<br/>table of contents: schema, partitioning, snapshots"]
    M --> S1["Snapshot 001<br/>data up to Monday"]
    M --> S2["Snapshot 002<br/>data up to Tuesday"]
    S2 --> ML["Manifest list<br/>pointers to manifests"]
    ML --> MF1["Manifest file<br/>tracks data files + stats"]
    ML --> MF2["Manifest file"]
    MF1 --> D1["Data file<br/>Parquet / ORC / Avro"]
    MF2 --> D2["Data file"]
```

| Layer | Role (analogy) |
|---|---|
| `metadata.json` | Main index of the project folder: current schema, partition rules, which snapshots exist |
| Snapshot | A **version** of the table at a point in time (Google Docs version history) |
| Manifest list | Shopping list of manifests for one snapshot |
| Manifest file | Tracks the actual data files and their metadata (sub-index pointing to chapters) |
| Data files | The real rows that queries read |

- A write (add, delete, update) **never overwrites old data**: it creates a **new snapshot**. This layered structure lets Iceberg find the right data quickly even in petabytes.

### ACID and optimistic concurrency
- **Atomicity**: a snapshot is committed completely or not at all. **Consistency**: schema and partition rules hold after a transaction. **Isolation**: each writer works as if alone until commit. **Durability**: a committed snapshot stays in the metadata until explicitly removed.
- ★ **Optimistic concurrency control**: no table locks (no "do not disturb" sign). Writers work at the same time and **conflicts are checked only at commit**.

```mermaid
flowchart LR
    A["Writer prepares changes<br/>new snapshot"] --> B{"Someone else committed<br/>a snapshot meanwhile?"}
    B -- "No" --> C["Commit succeeds"]
    B -- "Yes" --> D["Retry, or fail gracefully<br/>no corruption"]
```

### Schema evolution
- The table can change structure **without breaking queries or rewriting old data**.
- ★ **Columns are tracked by a unique ID, not by name** (like roll numbers in a class: the ID stays when the name or seat changes). Hive identifies columns by name only.

| Change | Hive (by name) | Iceberg (by ID) |
|---|---|---|
| Rename `cust_id` to `customer_id` | Old queries break | Still work |
| Reorder `id, name, age` to `id, age, name` | May pick the wrong column | Safe: queries map to IDs, not position |
| Add `email` in 2025 | Reload/rewrite | 2024 queries still work (ignore the new column); 2025 queries can use it |

### Hidden partitioning and partition evolution
- **Traditional**: you create folders by hand (`year=2021/month=8`) and **must know the layout**; forget to filter on year and month and the query scans everything. The strategy is fixed: changing it means rewriting all old data.
- **Hidden partitioning**: data may be stored by year, month and day, but you just query `WHERE order_date = '2025-08-31'`; Iceberg maps the filter to the right partitions.
- **Partition evolution**: switch from year/month to region or bucket later **without rewriting old data**. Old and new layouts both work (upgrading the library index without moving a book).

### Time travel
- Query the table **as it looked in the past**. Used for **debugging** (compare with yesterday), **audit and compliance** (prove what data looked like on a date) and **recovering accidental deletes or updates**.

```sql
SELECT * FROM sales VERSION AS OF 982131232;            -- by snapshot ID
SELECT * FROM sales TIMESTAMP AS OF '2025-08-20 10:00'; -- by timestamp
```

### Data skipping and pruning
- Iceberg stores **column statistics** in metadata: **min, max, null counts**. The engine checks them and **skips whole files** that cannot match the filter, without opening them.

### Multi-engine compatibility and performance
- Well-defined specification and APIs let Spark, Flink, Presto, Hive, Python and REST APIs **safely use the same table**.
- Performance: metadata guides the engine straight to the right files, scales to **billions of files**, and supports **incremental reads** (read the new chapter, not the whole novel).

### Summary
Traditional lakes struggle with consistency, schema changes and efficient queries. Iceberg gives **ACID for reliability, schema evolution without breaking pipelines, hidden partitioning for faster queries and time travel for history**; it has become an industry standard for large analytical datasets.

#### Practical points from the live class
- ★ **Safe schema evolution**: dropping, renaming or reordering columns never needs a rewrite of data files, because columns are tracked by **unique IDs, not string names**.
- **Row-level updates and deletes** use **position and equality deletes** and support both **Copy-on-Write and Merge-on-Read**, so Iceberg suits both batch updates and real-time ingestion.
- Works identically across Spark, Trino, Flink, Presto, Hive and **Snowflake**.
