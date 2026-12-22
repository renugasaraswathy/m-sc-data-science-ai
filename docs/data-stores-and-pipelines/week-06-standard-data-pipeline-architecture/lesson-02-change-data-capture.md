---
title: "Lesson 2: Change Data Capture (CDC)"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 6: Standard Data Pipeline Architecture</span> → Lesson 2: Change Data Capture (CDC)

---

# Change Data Capture (CDC)

## Key Concepts

### 1. What CDC is and why it matters
#### Definition
- **CDC = Change Data Capture**: identify, capture and deliver **only the changes** (inserts, updates, deletes) in a source system, instead of reloading the whole dataset.
- Analogy: an editor fixes 3 typos in a 500-page novel; you replace those pages, not reprint the book.
- Examples: price changes from 100 to 120 (capture that update only); a customer deletes an account (capture that delete); new sign-ups (capture inserts).

#### Why it matters
| Benefit | Meaning |
|---|---|
| Efficiency | Don't reload 100 million rows because 100 changed |
| Freshness | Daily load = 24 hours behind; CDC = seconds behind |
| Consistency | Operational DB and reporting system show the same state almost instantly |
| Scalability | Nightly full reloads become impossible as data grows; incremental CDC is the practical way |
| Advanced use cases | Fraud detection, recommendations, real-time alerts need timely change detection |

- Examples: a suspicious 10,000 withdrawal reaches the fraud system in real time; an item going out of stock updates the website immediately, preventing overselling.

---

### 2. The four CDC approaches
```mermaid
flowchart TB
    C["CDC approaches"] --> L["Log-based<br/>read the transaction log"]
    C --> T["Trigger-based<br/>triggers write to audit table"]
    C --> TS["Timestamp-based<br/>query last_updated_at"]
    C --> Q["Query-based<br/>compare full snapshots"]
```

#### Log-based CDC ★ the gold standard
- Every database keeps a transaction log for recovery: MySQL **binlog**, PostgreSQL **write-ahead log (WAL)**, Oracle **redo log**. Log-based CDC reads these logs to detect inserts, updates and deletes.
- **Pros**: no extra load on the main database (no extra queries), highly accurate (every event), low latency (near real time).
- Example: enable binary logging in MySQL; **Debezium** reads the binlog, converts changes to JSON or Avro events and streams them to **Kafka**; downstream consumers update the warehouse or a search index. A finance app streams transaction changes via Kafka to a fraud system.
- Analogy: reading someone's diary instead of asking them to recount their day.

#### Trigger-based CDC
- Database **triggers** on tables fire on every insert, update or delete and write the change to an **audit table**; an ETL job later reads it and applies changes downstream.
- **Pros**: works on almost any relational database; flexible (you choose what to capture). **Cons**: adds overhead (slows writes), hard to maintain at scale.
- Example: a trigger on `orders` inserts rows into `orders_changes`; an ETL job polls it every 5 minutes and applies the deltas to the warehouse.
- Analogy: a security guard noting everyone at the door; struggles with a concert crowd.

#### Timestamp-based CDC
- Relies on a column like `last_updated_at`; the job queries rows newer than the last checkpoint: `SELECT * FROM customers WHERE last_updated_at > :last_run`.
- **Pros**: easy, needs no logs or triggers. **Cons**: **cannot detect deletes easily**, you must build your own mechanism, depends on accurate timestamps (may miss updates if time is recorded wrongly).
- Example: a daily Spark job reads rows updated since the last run and appends them incrementally to the warehouse. Good for batch reporting, not true real time.
- Analogy: CCTV footage of only the last 24 hours: you see arrivals but may miss what disappeared.

#### Query-based CDC (snapshot comparison)
- Full table scans at intervals: compare today's snapshot with yesterday's (joins or checksums) to find differences.
- **Pros**: works when nothing else is available; simple idea. **Cons**: expensive for large tables, high latency.
- Example: a nightly job scans the full customer table, joins with the previous snapshot, loads the difference.
- Analogy: comparing two class photos to see who joined or left.

#### Comparison
| Approach | Best for | Pros | Cons |
|---|---|---|---|
| Log-based | Real time, low impact | Accurate, low latency, no load on DB | Needs log access and a tool |
| Trigger-based | Any relational DB | Flexible | Slows writes, hard at scale |
| Timestamp-based | Simple batch | Easy | Misses deletes, needs reliable timestamps |
| Query-based | Last resort | Always possible | Costly, high latency |

---

### 3. CDC architecture patterns
```mermaid
flowchart LR
    DB["Source database<br/>MySQL"] -->|"binlog"| D["Debezium<br/>(CDC engine)"] -->|"change events"| K["Kafka topic"]
    K --> W["Data warehouse"]
    K --> E["Elasticsearch<br/>search index"]
    K --> CA["Cache<br/>real-time apps"]
```

- **Events to a queue (Kafka)**: many consumers use the same change events (warehouse, search, cache; microservices consuming real-time updates).
- **Source to data lake**: store CDC events in raw form in the lake; data scientists run batch analytics on them.
- **Database replication**: near real-time copy to another DB, e.g. active replication for **disaster recovery**.

---

### 4. Popular CDC tools
| Tool | Notes |
|---|---|
| **Debezium** | Open source, log-based; integrates with Kafka; sources: MySQL, PostgreSQL, MongoDB, SQL Server, Oracle |
| **AWS Database Migration Service (DMS)** | Cloud service for migration and continuous replication; homogeneous and heterogeneous; MySQL, Oracle, SQL Server, PostgreSQL and more |
| **Oracle GoldenGate** | Enterprise-grade CDC and replication; high availability, complex replication, real-time integration |
| **StreamSets** | DataOps platform with visual pipeline building, error handling, CDC support |
| **Apache NiFi** | Data-flow automation with drag-and-drop UI and diverse sources; supports CDC |

- Added note: the transcript wrote "NiPy"; the tool is **Apache NiFi**.
- ★ Summary: CDC captures only changes, saves bandwidth, improves freshness, enables real-time analytics. Log-based = best for real time and low impact; trigger = easy but overhead; timestamp = simple but limited; query = inefficient last resort. Analogy: CDC is a heartbeat monitor on the source system.
