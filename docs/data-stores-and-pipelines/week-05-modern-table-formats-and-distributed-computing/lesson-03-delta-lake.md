---
title: "Lesson 3: Delta Lake"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 5: Modern Table Formats and Distributed Computing</span> → Lesson 3: Delta Lake

---

# Delta Lake

## Key Concepts

### What is Delta Lake
- Open-source storage layer **created by Databricks**, on top of the data lake. Lets you treat Parquet files in S3 or ADLS as **proper database tables**, for streaming and batch alike.
- Fixes data duplication, missing records and unreliability while keeping cloud-storage scalability.
- Parquet data files + a **JSON transaction log** in a hidden `_delta_log/` folder at the table root. ★ The **transaction log** (a history of every change) is the heart of Delta.

```mermaid
flowchart TB
    T["Delta table folder"] --> L["_delta_log/<br/>JSON transaction log: every change"]
    T --> P["Parquet data files"]
```

### Core features
| Feature | What it does | Example / analogy |
|---|---|---|
| **ACID transactions** | Many users read and write safely at once, using the transaction log | Flight control tower: two jobs inserting into `sales` both succeed without overwriting each other |
| **Schema enforcement** | Blocks bad or mismatched data **before it gets in** | Inserting `'twenty five'` into an integer `age` column raises an error |
| **Schema evolution** | Add columns safely; versions tracked in the log | Add `email` to `users`: old rows get `NULL` in it, no rebuild |
| **Time travel** | Query old versions; good for debugging and reproducing ML models | `VERSION AS OF 3` or `TIMESTAMP AS OF ...` |
| **Upsert (MERGE)** | Update if the key exists, insert if not | Contact list: update John's number or add it |
| **Delete and update** | Direct `DELETE` / `UPDATE` like an RDBMS | A raw lake would need whole files rewritten |
| **Batch + streaming in one table** | One table is both the landing place for streaming data and a reliable source to read | Streaming write while another job reads |
| **Change Data Feed (CDF)** | Shows only what changed between two versions | Edit history in Google Docs |
| **OPTIMIZE** | **File compaction**: merges many small files into fewer large ones | One organised notebook instead of hundreds of tiny notes |
| **Z-ORDER** | **Clusters** rows by chosen columns so queries skip irrelevant data | Books on one shelf, clothes in one drawer |

```sql
MERGE INTO target USING source ON target.id = source.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

SELECT * FROM orders VERSION AS OF 3;
SELECT * FROM table_changes('orders', 6, 7);   -- CDF: rows inserted/updated/deleted in versions 6 to 7
OPTIMIZE big_table ZORDER BY (user_id, country);
```

### Batch vs streaming
| | Batch | Streaming |
|---|---|---|
| Processing | Large amount at once | Small amounts continuously |
| Example | Nightly sales report | Each card swipe appears instantly |

- Before Delta, companies kept two systems; Delta uses **one table for both**: `df.writeStream` into a Delta path while another query reads it. Uses: IoT sensor readings, clickstream (live behaviour plus weekly reports), application logs (alerts plus later trend analysis).

### Why CDF, OPTIMIZE and Z-ORDER matter
- **CDF**: without it every ETL run re-reads the whole table to find changes. With it you process **only what changed**: incremental ETL, and syncing to a warehouse or downstream app without resending everything.
- **OPTIMIZE + Z-ORDER**: streaming pipelines create thousands or millions of small files. Compaction makes files efficient for Spark; Z-ORDER helps queries that often filter by user ID or country, over billions of rows.

### Summary
Delta Lake adds **ACID, schema enforcement and evolution, and time travel** to a lake, combining lake scalability with warehouse reliability.

#### Practical points from the live class
- Defining advantages: **time travel (versioning)** and **unified batch and streaming** (Spark Structured Streaming).
- Delta Lake (from Databricks) adds a **transaction layer on top of cloud object storage** (S3, GCS, Azure). Data stays in standard **Parquet**; the metadata and transaction log are **JSON files**. The log tells Spark what to update, so an update does not need a full scan.
- **Time travel use:** versions of the data are kept (hour 1, hour 2, hour 3). If something fails at hour 3, restart from the **version 2 checkpoint** instead of going back to version 1.
