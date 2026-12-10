---
title: "Lesson 4: Apache Hudi"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 5: Modern Table Formats and Distributed Computing</span> → Lesson 4: Apache Hudi

---

# Apache Hudi

## Key Concepts

### What is Hudi
- **Hudi = Hadoop Upserts, Deletes and Incrementals.** Open-source table format for **real-time data processing**; **Uber** was one of the first to use it, managing petabytes of data in near real time.
- Adds database-like features to the lake. Strongest at **real-time ingestion, updates, deletes and incremental queries**. Makes lakes fresher, faster and analytics-ready.

### Core features
#### Upserts and deletes
- Insert, update and delete at the **record level** (edit a student's email; delete a student who leaves). Essential for **change data capture (CDC)** and **slowly changing dimensions**.

```sql
MERGE INTO target t USING source s ON t.user_id = s.user_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

#### Two table types: Copy on Write vs Merge on Read
```mermaid
flowchart LR
    subgraph COW["Copy on Write (COW)"]
        U1["Update"] --> R1["Rewrite the whole data file"]
    end
    subgraph MOR["Merge on Read (MOR)"]
        U2["Update"] --> L["Write a small log file"]
        L --> M["Merge log + base file at query time"]
    end
```

| | Copy on Write | Merge on Read |
|---|---|---|
| Update | Old file **rewritten** with the new version | Written to small **log files** |
| Writes | Slower | Fast |
| Reads | Fast (latest data in one clean place) | Slightly slower (merge base + logs) |
| Best for | **Read-heavy** workloads | **Write-heavy** workloads |
| Analogy | Rewrite the whole page neatly | Stick a correction note on the page |

#### Incremental queries
- Ask **"what changed since last time?"** instead of scanning the table (unread emails only). Hudi stores a `_hoodie_commit_time` column per record. Efficient for ETL pipelines, data sync and real-time analytics.

#### Transactional writes
- Each write is **atomic and consistent**, no partial failures (a bank transfer: both steps or nothing). Handles job failures and concurrent writes.

#### Versioning, timeline and rollback
- Every insert, update or delete creates a **commit**, logged on a **timeline** (a checkpoint in the table's history). Use it for **time travel**, **auditing** (who changed what, when) and **debugging** (compare before and after a faulty job).
- **Rollback**: remove a bad commit and restore the earlier state (undo, or reloading a video-game save point). Helps debugging, reproducibility and disaster recovery.

#### Metadata indexing and data skipping
- Stores file-level **column stats (min, max, null counts), bloom filters** (quick "might this value be in the file?" check) and file locations.
- Skipping example: query `age > 50` and a file's max age is 40, so Hudi ignores that file.

#### Streaming + batch, multi-engine
- Live POS transactions and a nightly report upload can go into the **same table**, written and read at the same time. Integrates with **Spark, Flink, Presto, Hive** and a data streamer.

### Summary
Traditional lakes are batch-oriented and struggle with frequent updates or real-time data. Hudi brings **streaming ingestion, upserts, incremental processing** and efficient storage management.

#### Practical points from the live class
- Hudi turns cloud storage (S3, ADLS) into a **real-time transactional lakehouse**, optimised for fast stream-style processing.
- **Automated table maintenance**: background services handle **file sizing, clustering, indexing and compaction** out of the box.
- ★ **Ingestion engines**: **CoW** recreates Parquet files on update (read-heavy); **MoR** logs updates to separate **row-based Avro files** and merges them later (fast, write-heavy).
- Full concurrency control and **automatic rollback** keep data consistent across multiple readers and writers.

### Table formats compared (live class summary)
| | Iceberg | Delta Lake | Hudi |
|---|---|---|---|
| Created by | Netflix | Databricks | Uber |
| Defining strength | Engine independence, hidden partitioning, safe schema evolution | Transaction log (`_delta_log`), time travel, unified batch + streaming | Incremental upserts, stream-native, automated maintenance |
| Origin focus | Engine-agnostic from day one | Spark ecosystem | Streaming / real time |
