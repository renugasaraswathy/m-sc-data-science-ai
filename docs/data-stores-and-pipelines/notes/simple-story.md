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
    E --> F["Pipelines: Bronze, Silver, Gold"]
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

**Worked example (same bookings table, two query shapes)**
- Point lookup: `SELECT * FROM bookings WHERE booking_id = 101` needs one whole record, so the row store wins.
- Aggregation: `SELECT city, SUM(fare) FROM bookings GROUP BY city` needs only 2 columns. On a 100-column table, a row store reads all 100 columns of every row; a column store reads 2, which is 2/100 = **2%** of the data.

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
- In practice partitions always happen, so the real choice is **CP** (correct data first: banking, ticket booking, payments) or **AP** (always answer: likes, search, recommendations). One application mixes both.

Go deeper: [ACID vs BASE Models](../week-01-foundations-of-data-storage-paradigms/lesson-04-acid-vs-base-models.md)

---

### 5. Modern warehouses: cloud, elastic and parallel

```mermaid
flowchart LR
    Q["Query"] --> L["Leader node"]
    L --> N1["Node 1"]
    L --> N2["Node 2"]
    L --> N3["Node 3"]
    N1 --> R["Combined answer"]
    N2 --> R
    N3 --> R
```

- Old warehouses (Teradata, Exadata) were costly, slow to scale, structured-only and batch-only, with compute and storage bundled together.
- **Modern warehouses** (Snowflake, Redshift, BigQuery) are cloud-native and elastic, keep **compute and storage separate**, handle semi-structured data, query the lake directly, and can even run ML in SQL.
- **MPP** (massively parallel processing): the data is split across nodes, each with its own CPU, memory and storage (**shared-nothing**). A leader node splits the query, the nodes work locally, and the leader combines the partial results.
- **Snowflake**: storage, compute (one virtual warehouse per team) and cloud services are separate layers, so teams don't slow each other. **Redshift**: AWS's MPP warehouse, provisioned or serverless, with **Spectrum** to query S3 in place.
- Integrating with a lake: external tables, caching, or **ELT** (load raw first, transform inside the warehouse).

**Formula**
- Rows per node = total rows / number of nodes (even split)

**Worked example (speed-up from MPP)**
1. A query scans 10 billion rows; one machine would take hours.
2. Split over 50 nodes: 10,000,000,000 / 50 = **200 million rows per node**, all scanned at once.
3. Each node returns a small partial result and the leader combines them, so the same query takes minutes.

**Worked example (partial results)**
```sql
SELECT region, SUM(sales) FROM orders WHERE year = 2025 GROUP BY region;
```
- Node 1 holds North and East, Node 2 holds South, Node 3 holds West. Each computes its own totals locally; the leader just collects them into the final table. Nothing large crosses the network because the data is already partitioned by region.

Go deeper: [What Makes a Warehouse Modern](../week-02-modern-data-warehousing/lesson-01-what-makes-a-warehouse-modern.md), [MPP Architecture](../week-02-modern-data-warehousing/lesson-02-mpp-architecture.md), [Snowflake](../week-02-modern-data-warehousing/lesson-03-snowflake.md), [Amazon Redshift](../week-02-modern-data-warehousing/lesson-04-amazon-redshift.md), [Financial Services Use Case](../week-02-modern-data-warehousing/lesson-05-financial-services-use-case.md)

---

### 6. Lakes and lakehouses, organised in layers

```mermaid
flowchart LR
    A["Bronze<br/>raw, as-is"] --> B["Silver<br/>cleaned"] --> C["Gold<br/>business-ready"]
```

- A **data lake** stores everything raw and cheaply, but has no ACID, shaky schemas, slow queries and awkward BI.
- A **lakehouse** (Delta Lake, Iceberg, Hudi) adds ACID, schema enforcement/evolution, indexing and caching on top of lake storage.
- **Medallion architecture** keeps the lake tidy: **Bronze** keeps raw data untouched (so you can always reprocess), **Silver** cleans and merges it, **Gold** aggregates it for dashboards and ML.

Go deeper: [Data Lake and Lakehouse](../week-03-data-lakes-and-lakehouse-foundations/lesson-01-data-lake-and-lakehouse.md), [Medallion Architecture](../week-03-data-lakes-and-lakehouse-foundations/lesson-02-medallion-architecture.md)

---

### 7. The file format matters

| Format | Layout | Best for |
|---|---|---|
| **CSV** | Row, no types | Small data, sharing |
| **Avro** | Row, binary, schema inside | Streaming and fast ingestion |
| **Parquet** | Columnar, compressed, schema | General analytics |
| **ORC** | Columnar, smallest | Heavy Hive / Hadoop analytics |

- On 1 million taxi rows, Parquet is about 4 times smaller than CSV and about 5 times faster to query.
- A Parquet file is split into **row groups**, each holding a chunk per column, with statistics in the file footer. A query skips row groups and columns it doesn't need.
- **Predicate pushdown** skips row groups using their min/max statistics; **projection pushdown** reads only the needed columns.
- Don't confuse **partitioning** (which data to scan), **indexing** (how to find records) and **columnar layout** (which attributes to read).

**Worked example (NYC taxi, 1 million rows)**

| | CSV | Avro | Parquet | ORC |
|---|---|---|---|---|
| Size | about 250 MB | about 120 MB | about 60 MB | about 55 MB |
| Query time | 3.2 s | 2.5 s | 0.6 s | 0.5 s |
| Write time | 0.8 s | 0.9 s | 1.4 s | 1.5 s |

1. Size ratio: 250 / 60 = **about 4.2 times smaller** (a 76% saving).
2. Speed ratio: 3.2 / 0.6 = **about 5.3 times faster** to query.
3. The trade-off: Parquet is slower to write (1.4 s vs 0.8 s), so it pays off for read-heavy analytics.

**Worked example (pushdown)**
```sql
SELECT driver, fare FROM bookings WHERE year = 2026 AND fare > 5000
```
1. **Partition pruning**: read only the `year=2026` folder.
2. **Predicate pushdown**: a row group whose footer says fare min 500 and max 1,500 cannot hold fare > 5,000, so it is skipped.
3. **Projection pushdown**: of all the columns, read only the `driver` and `fare` column chunks.

Go deeper: [File Formats](../week-03-data-lakes-and-lakehouse-foundations/lesson-03-file-formats-csv-avro-parquet-orc.md)

---

### 8. Object storage and Spark: where data lives, how it is processed

- **Cloud object storage** (S3, GCS, ADLS) holds data as objects (data + metadata + key), scales without limit, is cheap, and extremely durable.
- **Apache Spark** processes big data in parallel and mostly in memory: batch, streaming, ML, graphs and SQL in one engine, with fault tolerance through lineage. A **driver** plans, a **cluster manager** assigns resources, **executors** on worker nodes run the tasks.

Go deeper: [Cloud Object Storage](../week-03-data-lakes-and-lakehouse-foundations/lesson-04-cloud-object-storage.md), [Apache Spark](../week-03-data-lakes-and-lakehouse-foundations/lesson-05-apache-spark.md)

---

### 9. Putting it all together: the ride-booking stack

```mermaid
flowchart LR
    APP["App"] --> PG["PostgreSQL<br/>row store, OLTP"]
    PG -->|"CSV snapshot"| S3["MinIO / S3<br/>raw lake"]
    S3 --> PQ["Parquet<br/>columnar"]
    PQ --> AN["DuckDB / Redshift<br/>OLAP"]
```

- **Workload decides layout**: point lookups and transactions suit rows; scans and aggregations suit columns. The logical table stays the same; only the physical layout and compute change.
- One application uses **all three stores**: transactional database, raw lake, analytical engine. Keeping analytics off the transactional server stops heavy reports slowing live bookings.
- The clickstream case study runs the whole chain: raw events in S3 (Bronze) → Spark cleans them into Parquet (Silver) → aggregates answer business questions (Gold).

**Worked example (clickstream conversion rate, Gold layer)**
- Conversion rate = purchase events / add-to-cart events
- 47,605 purchases / 47,943 add-to-cart = 0.993, so about **99%**.

**Sample query (DuckDB reading the raw CSV in MinIO / S3)**
```sql
SELECT * FROM read_csv_auto('s3://<bucket>/ride_bookings.csv');
```

Go deeper: [Cloud Object Storage, live class topic](../week-03-data-lakes-and-lakehouse-foundations/lesson-04-cloud-object-storage.md), [Clickstream Analytics Use Case](../week-03-data-lakes-and-lakehouse-foundations/lesson-06-clickstream-analytics-use-case.md)

---

### 10. The enterprise data stack and distributed design

```mermaid
flowchart LR
    A["Ingest"] --> B["Store"] --> C["Process"] --> D["Analyse"]
    E["Orchestrate"] -.-> A
    E -.-> C
    F["Govern and secure"] -.-> B
    F -.-> D
```

- The **modern data stack** covers ingestion (batch or streaming), storage (lake, warehouse, lakehouse), processing (Spark, dbt, Flink), analytics and BI, **orchestration** (Airflow) and **governance** (catalogues, lineage, PII masking).
- Applications moved from **monoliths** (one block, one server, one database) to **microservices** (small independent services, each scalable and deployable alone). Data moved the same way: **distributed processing** splits data across many nodes and a master coordinates the workers.
- Where it runs: **on-premises** (full control, big up-front cost, slow scaling), **cloud-native** (elastic, managed, pay as you go), **hybrid** (sensitive data in-house, analytics in the cloud) or **multi-cloud** (avoid lock-in, best service each).
- **AWS, Azure and GCP** offer the same lifecycle under different names (Kinesis / Event Hubs / Pub/Sub, S3 / ADLS / GCS, Redshift / Synapse / BigQuery, QuickSight / Power BI / Looker). Glue, Databricks and Dataproc all run Spark.
- Case study: a logistics company on AWS, in five layers (apps, core systems, integration and events, data and analytics, security and cost).

**Worked example (why spread the data over nodes)**
1. One server holds 100 TB; a query for one region takes about 24 hours.
2. Spread the data over 10 nodes (10 TB each) and run the query on all of them in parallel: 24 h / 10 = 2.4 h, so about **2 h 24 min** (the lecture rounded this to about 2 h 40 min).
3. Indexing and caching can cut it further, to about an hour or less.
- Same idea at larger scale: 1 billion transactions over a 100-node cluster = 1,000,000,000 / 100 = **10 million records per node**.

Go deeper: [The Modern Data Stack](../week-04-data-infrastructure-and-spark-internals/lesson-01-modern-data-stack.md), [Distributed and Decoupled Architectures](../week-04-data-infrastructure-and-spark-internals/lesson-02-distributed-and-decoupled-architectures.md), [On-Premises, Cloud-Native and Hybrid](../week-04-data-infrastructure-and-spark-internals/lesson-03-on-prem-cloud-and-hybrid-infrastructure.md), [Cloud Data Ecosystems](../week-04-data-infrastructure-and-spark-internals/lesson-04-cloud-data-ecosystems-aws-azure-gcp.md), [Logistics Use Case on AWS](../week-04-data-infrastructure-and-spark-internals/lesson-05-logistics-use-case-on-aws.md)

---

### 11. Spark internals: lazy plans and DataFrames

```mermaid
flowchart LR
    T["Transformations<br/>lazy: filter, select, groupBy"] --> A["Action<br/>show, count, write"] --> R["Spark runs the whole plan"]
```

- Spark is a **processing engine, not storage**: it reads from S3, HDFS, databases or Kafka, works in memory (spilling to disk if needed), and writes results back out. **Cache** reused data so it isn't recomputed.
- **RDD** = low-level, immutable, fault-tolerant distributed data (rebuilt from its lineage). **DataFrame** = the same with named columns and a schema, optimised by Catalyst, and the normal choice for ETL and analytics.
- ★ **Transformations are lazy** (they only build the plan); an **action** triggers execution. DataFrames are **immutable**: every transformation returns a new one, so assign it to keep the change.
- Hands-on flow in the live class: create or read a DataFrame, inspect the schema, filter, add columns, group and aggregate, then write **Parquet**.

**Worked example (lazy plan on an RDD)**
```python
rdd  = spark.sparkContext.parallelize([1, 2, 3, 4, 5])
rdd2 = rdd.map(lambda x: x * 2)   # transformation: nothing runs yet
rdd2.collect()                    # action: runs now, gives [2, 4, 6, 8, 10]
```
- Even numbers, squared: `[1..6]` → filter `x % 2 == 0` → `[2, 4, 6]` → map `x * x` → `[4, 16, 36]`; `count` = **3**.
- Word count: `flatMap` (split lines into words) → `map` to `(word, 1)` → `reduceByKey(a + b)` gives pairs such as `(PySpark, 2)`.

Go deeper: [Data Storage in Spark](../week-04-data-infrastructure-and-spark-internals/lesson-06-data-storage-in-spark.md), [RDDs, DataFrames, Transformations and Actions](../week-04-data-infrastructure-and-spark-internals/lesson-07-rdds-dataframes-transformations-and-actions.md)

---

### 12. Distributed computing, Hadoop and Spark's engine room

```mermaid
flowchart LR
    A["One machine"] --> B["Many machines<br/>distributed computing"] --> C["Hadoop<br/>HDFS + MapReduce + YARN"] --> D["Spark<br/>in memory"]
```

- Data outgrew one machine (volume, velocity, variety), so we use **many cheap machines working as one** (distributed computing). The hard parts are storage, task assignment, failures and **network communication**; a load balancer helps use every node.
- **Hadoop** solved this with **HDFS** (storage, with a name node holding the metadata and 3 replicas of each block) and **MapReduce** (processing: send the **program to the data**). **YARN** later split resource management from job management because the job tracker became a bottleneck.
- MapReduce writes every intermediate result to disk. **Spark keeps them in memory** (10x to 100x faster). Spark ≈ MapReduce (an engine), **not** Hadoop (storage too).
- Inside Spark: your code becomes a **DAG** (plan) of lazy transformations; an action runs it. The **DAG scheduler** cuts it into **stages** at shuffles, the **task scheduler** sends tasks to **executors** (close to the data, retrying failures). **RDDs** are immutable partitions that can be rebuilt from their lineage.

**Worked example (why one machine is not enough)**
- A 10 TB dataset on a 1 TB machine must be processed in 10 / 1 = **about 10 rounds**, writing intermediate results to disk each time.
- A 1 GB file split over 4 machines = 1 GB / 4 = **250 MB per machine**, all working at once.
- Hadoop keeps **3 replicas** of each HDFS block, so losing one node loses no data. Spark is about **10x to 100x faster** than MapReduce because it keeps intermediate results in memory.

Go deeper: [Distributed Computing, Hadoop and Spark Internals](../week-05-modern-table-formats-and-distributed-computing/lesson-06-distributed-computing-hadoop-and-spark-internals.md)

---

### 13. Modern table formats: giving the lake database powers

```mermaid
flowchart TB
    Q["Spark, Flink, Trino"] --> T["Table format<br/>Iceberg / Delta Lake / Hudi"] --> F["Parquet files on S3"]
```

- A raw lake is a folder of files: no ACID, updates mean rewriting files, no history, slow planning. S3 is object storage, not a real file system. A **table format** adds a **metadata ledger** that makes the files behave like a database table, so the **lakehouse** needs no second copy in a warehouse.

| | Iceberg | Delta Lake | Hudi |
|---|---|---|---|
| Made by | Netflix | Databricks | Uber |
| Best known for | Engine independence, hidden partitioning, columns tracked by ID | `_delta_log` transaction log, batch + streaming in one table | Fast record-level upserts, incremental queries |
| Updates | Snapshots, copy-on-write or merge-on-read | MERGE, UPDATE, DELETE | Copy on Write (read-heavy) or Merge on Read (write-heavy) |

- All three give **ACID, schema evolution, time travel and data skipping** (via statistics). Delta adds **Change Data Feed, OPTIMIZE and Z-ORDER**; Iceberg adds **partition evolution**; Hudi adds a **timeline with rollback** and automatic table maintenance.
- In the demo, only the format name changes (`hudi` or `delta`); an upsert is `MERGE` in Delta and `write.operation = upsert` in Hudi, and unknown values in a new column become `NULL`.

**Worked example (the SQL you should recognise)**
```sql
-- Upsert: update the row if the key exists, else insert it
MERGE INTO target USING source ON target.id = source.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

-- Time travel: read an older version of the table
SELECT * FROM orders VERSION AS OF 3;

-- Compact and cluster files so queries skip more data
OPTIMIZE big_table ZORDER BY (user_id, country);
```
- Iceberg time travel: `SELECT * FROM sales TIMESTAMP AS OF '2025-08-20 10:00';`
- Hidden partitioning: just query `WHERE order_date = '2025-08-31'`; Iceberg finds the right partition, so you never have to know the folder layout.

Go deeper: [Why Modern Table Formats](../week-05-modern-table-formats-and-distributed-computing/lesson-01-why-modern-table-formats.md), [Apache Iceberg](../week-05-modern-table-formats-and-distributed-computing/lesson-02-apache-iceberg.md), [Delta Lake](../week-05-modern-table-formats-and-distributed-computing/lesson-03-delta-lake.md), [Apache Hudi](../week-05-modern-table-formats-and-distributed-computing/lesson-04-apache-hudi.md), [Demo on Hudi and Delta Lake](../week-05-modern-table-formats-and-distributed-computing/lesson-05-demo-hudi-and-delta-lake.md)

---

### 14. Moving data in: batch, micro-batch, real-time and change data capture

```mermaid
flowchart LR
    S["Sources<br/>databases, APIs, files, sensors"] --> I["Ingestion"] --> T["Data lake or warehouse"]
    I --- B["Batch: hours to days"]
    I --- M["Micro-batch: seconds to minutes"]
    I --- R["Real-time: milliseconds"]
```

- **Ingestion** = collecting data from sources into the store. No ingestion, nothing to analyse. The pattern you pick changes freshness, latency, cost and complexity.

| | Batch | Micro-batch | Real-time |
|---|---|---|---|
| Latency | Minutes to days | Seconds to minutes | Milliseconds to seconds |
| Data freshness | Stale until the batch ends | Near real time | Immediate |
| Complexity | Low | Moderate | High (checkpointing, state) |
| Typical tools | Airflow or cron, Glue, NiFi | Spark Structured Streaming | Kafka, Flink, Kinesis |
| Example | Nightly sales ETL | Dashboard every 5 s | Fraud alert |

- **Change data capture (CDC)** sends only the inserts, updates and deletes instead of reloading a table. Four ways: **log-based** (reads the transaction log, best: no load on the source, e.g. Debezium reading MySQL's binlog into Kafka), **trigger-based** (slows writes), **timestamp-based** (misses deletes), **query-based** (compare snapshots, expensive).

**Worked example**
- A batch job scheduled every 12 hours means data can be up to **12 hours stale**. Micro-batches every 5 seconds mean at most **5 seconds**.
- A table has 100,000,000 rows and 100 change. A full reload moves 100,000,000 rows; CDC moves 100, which is 100 / 100,000,000 = **0.0001%** of the rows.

Go deeper: [Data Ingestion Patterns](../week-06-standard-data-pipeline-architecture/lesson-01-data-ingestion-patterns.md), [Change Data Capture](../week-06-standard-data-pipeline-architecture/lesson-02-change-data-capture.md)

---

### 15. Lambda, Kappa and event-driven pipelines

```mermaid
flowchart TB
    subgraph L["Lambda"]
        E1["Events"] --> BL["Batch layer: correct, slow"] --> SV["Serving layer merges"]
        E1 --> SP["Speed layer: fast, approximate"] --> SV
    end
    subgraph K["Kappa"]
        E2["Events"] --> LOG["Durable log (Kafka)"] --> ST["One stream processor"] --> SV2["Serving"]
    end
```

- **Lambda** = two paths (batch for correct history, speed for fresh results) merged by a serving layer. Cost: **two code bases** that can drift apart. **Kappa** = one streaming path; history is **replayed** through it. Simpler, harder when you need big historical reprocessing.
- Pick Lambda when correctness and heavy backfills matter; Kappa when real-time and simple operations matter; many firms mix them.
- **Event-driven architecture**: **producers** emit events, a **broker** (Kafka, Pub/Sub, Kinesis) carries them, **consumers** react independently (loose coupling). A food-delivery app uses all of it: CDC for menu prices, batch for last month's average delivery time, real-time for the order tracker.

**Worked example (Twitter-style Lambda)**
- The speed layer counts hashtags in the **last 15 minutes**; the batch layer recounts all tweets **every hour**. For a query, the serving layer uses the speed result for the newest period and the batch result for everything older.

Go deeper: [Lambda and Kappa Architectures](../week-06-standard-data-pipeline-architecture/lesson-03-lambda-and-kappa-architectures.md), [Event-Driven Pipelines](../week-06-standard-data-pipeline-architecture/lesson-04-event-driven-pipelines.md), [Food Delivery Use Case](../week-06-standard-data-pipeline-architecture/lesson-05-food-delivery-use-case.md)

---

### 16. Batch ingestion with PySpark: files, databases and APIs

```mermaid
flowchart LR
    F["Files (CSV, JSON, Parquet)"] --> SP["Spark DataFrame"]
    D["Database via JDBC"] --> SP
    A["REST API (requests)"] --> SP
    SP --> V["Validate"] --> L["Lake (partitioned Parquet)"]
    V --> Q["Quarantine"]
```

- **Files:** `spark.read.csv/json/parquet`; write **Parquet partitioned** (for example by year) so a read touches only the needed folders. **JDBC:** `format("jdbc")` with `url`, `dbtable`, `user`, `password`, `driver`; `dbtable` can be a table or a subquery. **APIs:** `requests.get`, check status 200, **loop through pages** until no data comes back.
- **Validation rules:** null, type, range, uniqueness, regex, referential integrity. **Error handling:** fail fast, reject and log (quarantine), dead letter queue, retry, monitoring.
- In practice: read every source as strings, add a `source_system` column, **union by name**, cast, then split valid and invalid, with a `validation_error` column giving the reason.

**Worked example**
- Partitioned by year with 4 years of data: reading `year=2023` opens **1 of 4 folders = 25%** of the data.
- Reconciliation after JDBC: the table had 101 drivers and 1,002 bookings; the data frames counted **101 and 1,002**, so nothing was lost.
- An API returns 100 records per call: 10,000 records need 10,000 / 100 = **100 calls**.
- 30 CSV rows + 12 JSON rows = **42** combined; 30 valid + 12 invalid = 42.

Go deeper: [File-Based Ingestion](../week-07-batch-data-ingestion/lesson-01-file-based-ingestion.md), [JDBC-Based Ingestion](../week-07-batch-data-ingestion/lesson-02-jdbc-based-ingestion.md), [Calling REST APIs](../week-07-batch-data-ingestion/lesson-03-calling-rest-apis.md), [Data Validation and Error Handling](../week-07-batch-data-ingestion/lesson-04-data-validation-and-error-handling.md)

---

### 17. ETL vs ELT

| | ETL | ELT |
|---|---|---|
| Order | Extract, **Transform**, Load | Extract, **Load**, Transform |
| Transform runs | Before the warehouse (Spark, Informatica) | Inside the warehouse (SQL, dbt) |
| Warehouse holds | Clean data | Raw plus transformed data |
| Choose when | Heavy Python logic, streaming, PII must be masked first, on-premise | Cloud warehouse, SQL transformations, keep raw for audit |

- ETL has layers: extract, **staging**, transform, load, plus metadata/audit and **orchestration**. ELT leans on the warehouse's own power. A production PySpark ETL project keeps its code organised (config, jobs, utilities) and loads **incrementally** using a watermark instead of re-reading everything.

Go deeper: [ETL and ELT Concepts](../week-08-etl-and-elt-pipelines/lesson-01-etl-and-elt-concepts.md), [ETL and ELT Architecture](../week-08-etl-and-elt-pipelines/lesson-02-etl-and-elt-architecture.md), [Reading Files and Persisting API Data](../week-08-etl-and-elt-pipelines/lesson-03-reading-files-and-persisting-api-data.md), [Demo on Building an ETL Pipeline with PySpark](../week-08-etl-and-elt-pipelines/lesson-04-demo-building-an-etl-pipeline-with-pyspark.md), [Resilient Batch Ingestion in Quick Commerce](../week-08-etl-and-elt-pipelines/lesson-05-resilient-batch-ingestion-in-quick-commerce.md)

---

### 18. Data quality, joins and skew

- **Clean first:** impute missing values by domain rule (median beats mean when there are extremes), cast types, drop duplicates, remove outliers (the **IQR rule**: lower = Q1 - 1.5 x IQR, upper = Q3 + 1.5 x IQR).
- **Check quality** on accuracy, completeness, consistency, integrity, plus volume and freshness; **log and alert** on bad records and send them to **quarantine**.
- **Joins:** inner, left, right, full outer, cross, **left semi**, **left anti** (find bad records). Joins are costly because of **shuffles**: **broadcast** the small table, **repartition** both sides on the join key, and fix **skew** (one hot key) with broadcast, **salting** or Spark's adaptive query execution (AQE).

**Worked examples**
- **Median imputation:** department A salaries 40, 50, 60 and one null: median of (40, 50, 60) = **50**, so the null becomes 50.
- **IQR:** Q1 = 20, Q3 = 60, so IQR = 40. Lower bound = 20 - 1.5 x 40 = **-40**; upper bound = 60 + 1.5 x 40 = **120**. An amount of 400 is above 120, so it is an outlier.
- **Volume check:** 1,000,000 orders expected, 10,000 arrive: 10,000 / 1,000,000 = **1%**, a 99% drop, so something broke in ingestion.
- **Salting:** user 9999 holds 80% of the rows. With N = 10 the key becomes 10 keys (9999 to 10008), so its 80% is spread over **10 partitions, about 8% each** (80 / 10); the small side gets 10 copies of that user's row.
- **Cross join:** 2 colours x 3 sizes = **6** rows.

Go deeper: [Data Cleaning](../week-09-data-quality-and-join-optimization/lesson-01-data-cleaning.md), [Joins, Partitioning and Skew](../week-09-data-quality-and-join-optimization/lesson-02-joins-partitioning-and-skew.md), [Data Quality Checks and Metrics](../week-09-data-quality-and-join-optimization/lesson-03-data-quality-checks-and-metrics.md), [Logging, Alerting and Quarantine](../week-09-data-quality-and-join-optimization/lesson-04-logging-alerting-and-quarantine.md), [Retail Bank Use Case](../week-09-data-quality-and-join-optimization/lesson-05-retail-bank-use-case.md)

---

### 19. Kafka and streaming with Spark

```mermaid
flowchart LR
    PR["Producers"] --> T["Topic<br/>split into partitions"] --> CG["Consumer group"]
    T --> RP["Replicas on other brokers"]
    T --> SS["Spark Structured Streaming<br/>readStream"] --> OUT["Console, files, tables"]
```

- **Kafka** is a distributed log that sits between many producers and many consumers, replacing a web of point-to-point links. A **topic** is a named stream, split into **partitions** (ordered logs; each message has an **offset**). Scale by adding partitions; each partition has a **leader** and **replicas** on other brokers. Messages are stored as **bytes**, so producers **serialise** and consumers **deserialise**.
- **Partition choice:** by **key** (same key, same partition, so order is kept per key) or **round robin** (even spread). **`acks`:** 0 = fire and forget, 1 = leader confirms, all = leader and replicas confirm. **Delivery:** at most once, at least once (retries, possible duplicates), exactly once.
- A **consumer group** shares a topic: each partition is read by **one** consumer in the group.
- **Spark Structured Streaming** treats a stream as an unbounded table: `readStream` from Kafka, cast the binary `value` to a string, parse JSON with a schema, aggregate, and `writeStream` with an **output mode** (append, complete, update), a **trigger** and a **checkpoint** for recovery. **Watermarks** limit how long to wait for late events; windows can be tumbling, sliding or session.

**Worked examples**
- **Round robin:** 6 messages over 3 partitions go to partitions 1, 2, 3, 1, 2, 3, so each partition gets 6 / 3 = **2** messages.
- **Running total:** customer C101 sends 250, C102 sends 100, then C101 sends 150: C101 = 250 + 150 = **400**, C102 = **100**.
- **Word count (complete mode):** batch 1 "hello world" gives hello 1, world 1; batch 2 "hello spark" gives hello **2**, world 1, spark 1.
- **Lab topic:** `food-delivery-events` with 3 partitions and replication factor 1 (one broker), keyed by `order_id` so one order's events stay in order.

Go deeper: [Kafka Introduction and Fundamentals](../week-10-kafka-and-spark-streaming/lesson-01-kafka-introduction-and-fundamentals.md), [Kafka Architecture](../week-10-kafka-and-spark-streaming/lesson-02-kafka-architecture.md), [Kafka CLI, Producer and Consumer Demos](../week-10-kafka-and-spark-streaming/lesson-03-kafka-cli-producer-and-consumer-demos.md), [Spark Streaming and Structured Streaming](../week-10-kafka-and-spark-streaming/lesson-04-spark-streaming-and-structured-streaming.md), [Real-Time Stock Market Use Case](../week-10-kafka-and-spark-streaming/lesson-05-real-time-stock-market-use-case.md)

---

### 20. Orchestration with Airflow

```mermaid
flowchart LR
    SC["Scheduler"] --> EX["Executor"] --> TK["Tasks (operators)"]
    TK --> HK["Hooks to DB, S3, API"]
```

- A **DAG** is the workflow; each step is a **task**, made from an **operator** (Bash, Python, Email, SQL, SparkSubmit). **Sensors** wait for a condition (a file in S3). **Hooks** connect to outside systems. The **scheduler** decides when, the **executor** runs tasks (sequential for tests, local, Celery or Kubernetes for production), the **web UI** monitors. **XCom** passes small values; credentials live in **connections and variables**.
- Dependencies: `extract >> transform >> load`.
- Behind the UI: the **DAG file processor** parses files in the dags folder into the **metadata database**; the **scheduler** decides when, the **executor** decides order and creates **task instances**, **workers** run them and report to the **API server**, which updates the metadata. Multi-node setups run several copies of each for safety and speed.
- Live example: a five-task food-delivery DAG (`extract >> validate >> transform >> load >> report`) with `retries=2` and a 1-minute retry delay; `schedule=None` means it runs only when triggered.

**Worked example (the DAG's result)**
- 50 orders, 290 events, 47 delivered, revenue 20,380: delivered share = 47 / 50 = **94%**; average delivered order = 20,380 / 47 = **about 433.62**.

Go deeper: [Airflow Core Concepts](../week-11-workflow-orchestration-with-airflow/lesson-01-airflow-core-concepts.md)

---

### 21. CI/CD for data pipelines

```mermaid
flowchart LR
    C["Commit to Git"] --> B["Build"] --> T["Test"] --> V["Validate schema and data"] --> D["Deploy (after approval)"] --> M["Monitor"]
    V -. "fail: blocked" .-> C
```

- **Git** keeps a history of every change (who, what, why) and lets many developers work on **branches** and merge through **pull requests**; **GitHub** hosts the repository. **CI** builds and tests every change automatically; **CD** prepares the release (delivery waits for approval; deployment goes live automatically).
- For data, "ran successfully" is not "production ready": a pipeline can finish and still produce wrong totals. Production ready = quality + security + reliability + visibility. Tools: **GitHub Actions** (YAML under `.github/workflows/`) and **Jenkins** (a `Jenkinsfile`).

**Worked example**
- A test checks that a 500 transaction does not become 5,000. A schema check finds a missing required field, so the workflow fails and deployment is **blocked**.

Go deeper: [Git and GitHub Basics](../week-12-cicd-for-data-pipelines/lesson-01-git-and-github-basics.md), [CI/CD in Data Engineering](../week-12-cicd-for-data-pipelines/lesson-02-cicd-in-data-engineering.md), [CI/CD Tooling](../week-12-cicd-for-data-pipelines/lesson-03-cicd-tooling-github-actions-and-jenkins.md), [Practical Data Analysis Steps](../week-12-cicd-for-data-pipelines/lesson-04-practical-data-analysis-steps.md)

---

### 22. Governance, security and observability

```mermaid
flowchart LR
    G["Governance<br/>ownership, metadata, lineage"] --> S["Security<br/>protect sensitive fields, least privilege"] --> O["Observability<br/>logs, metrics, alerts"]
    Q["Quality + compliance<br/>GDPR, CCPA, HIPAA"] --> G
```

- **Governance:** an **owner** per data set, **metadata** (data about data), **lineage** (trace a wrong dashboard number back to its source) and access rules. **Six quality dimensions:** accuracy, completeness, consistency, timeliness, validity, uniqueness.
- **Compliance:** **GDPR** (EU/EEA personal data), **CCPA/CPRA** (California), **HIPAA** (US health data: *covered entities* such as hospitals and insurers; *business associates* are third parties working on their behalf).
- **Security:** find **sensitive data** (PII, PHI, financial), then protect it: **masking**, **anonymisation**, **tokenisation**, **encryption** (at rest and in transit), with access control (**IAM, RBAC, ABAC**, column-level) and **secrets** kept in a vault, not in code. Give each role (analyst, engineer, support) only what the task needs.
- **Monitoring** asks *are things working?* (metrics, known problems); **observability** asks *why?* (logs, traces, lineage, quality checks). Tools: Prometheus + Grafana, ELK, CloudWatch, alerts via PagerDuty or Slack.

**Worked examples**
- **Latency vs SLA:** a pipeline takes 5 s against a 3 s SLA: 5 - 3 = **2 s over**.
- **Throughput:** normally 50,000 messages per second, now 2,000: 2,000 / 50,000 = **4%** of normal, so there is a bottleneck.
- **Volume anomaly:** daily transactions drop from 10,000,000 to 10,000: 10,000 / 10,000,000 = **0.1%** of normal.
- **SLO vs SLI:** objective 99% of runs by 7 a.m.; measured 97%, so the objective is missed by **2 points**.

Go deeper: [Data Governance, Metadata and Lineage](../week-13-governance-security-and-observability/lesson-01-data-governance-metadata-and-lineage.md), [Data Quality Dimensions and Compliance](../week-13-governance-security-and-observability/lesson-02-data-quality-dimensions-and-compliance.md), [Securing Data in Pipelines](../week-13-governance-security-and-observability/lesson-03-securing-data-in-pipelines.md), [Monitoring and Observability](../week-13-governance-security-and-observability/lesson-04-monitoring-and-observability.md), [Fintech Use Case](../week-13-governance-security-and-observability/lesson-05-fintech-use-case-governance-security-monitoring.md)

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
| MPP | Many nodes working on parts of a query in parallel |
| Shared-nothing | Each node uses only its own CPU, memory and storage |
| Compute / storage separation | Scale processing and storage independently |
| ELT | Load raw data first, transform inside the warehouse |
| Medallion (Bronze / Silver / Gold) | Raw, cleaned, business-ready layers |
| Object storage | Files stored as objects with data, metadata and a key (S3) |
| Parquet | Columnar, compressed file format with schema |
| Row group | A horizontal slice of a Parquet file |
| Partitioning | Organising data so a query scans only a subset |
| Spark | Distributed, in-memory data-processing engine |
| MinIO / DuckDB | Free S3-like store / free analytical engine for practice |
| Predicate / projection pushdown | Skip row groups by filter / read only needed columns |
| Data stack | Ingest, store, process, analyse, orchestrate, govern |
| Orchestration | Scheduling and monitoring workflows (Airflow) |
| PII masking | Hiding personal data from users who shouldn't see it |
| Monolith / microservices | One tightly coupled app / many small independent services |
| Hybrid / multi-cloud | On-prem plus cloud / more than one cloud provider |
| RDD / DataFrame | Low-level distributed data / the same with columns and schema |
| Lazy evaluation | Spark builds a plan and runs it only when an action is called |
| Transformation / action | A lazy step / the call that triggers execution |
| Distributed computing | Many computers working together as one system |
| Commodity hardware | Ordinary, low-cost machines used to build a cluster |
| HDFS / name node | Hadoop's distributed storage / the node holding file metadata |
| MapReduce / YARN | Hadoop's disk-based processing engine / its resource manager |
| DAG | The plan of lazy steps Spark builds before running |
| Stage / shuffle | A set of tasks needing no data movement / the data exchange between stages |
| Executor | A process on a worker node that runs Spark tasks |
| Lineage | The recipe that lets Spark rebuild a lost RDD |
| Table format | Metadata layer that turns lake files into a database-like table |
| Snapshot / time travel | A saved version of a table / querying an older version |
| Upsert | Update if the key exists, else insert |
| CoW / MoR | Rewrite files on update / log updates and merge on read |
| Hidden partitioning | Query by value; the format finds the partition |
| Ingestion (batch / micro-batch / real-time) | Collecting data into the store at long, short or no delay |
| CDC | Change data capture: send only inserts, updates and deletes |
| Lambda / Kappa | Batch plus speed layers merged / one streaming path with replay |
| Event-driven | Producers emit events, a broker carries them, consumers react |
| JDBC | Java API that lets Spark read relational databases |
| Quarantine | Folder or table holding records that failed validation |
| ETL / ELT | Transform before loading / load raw first, transform in the warehouse |
| Broadcast join / skew / salting | Send a small table to all nodes / one hot key / spread it with random suffixes |
| Kafka / topic / partition / offset | Distributed log / named stream / ordered slice / position of a message |
| Consumer group | Consumers sharing a topic, one per partition |
| Structured Streaming | Spark streaming API that treats a stream as an unbounded table |
| Watermark / checkpoint | How long to wait for late events / saved progress for recovery |
| DAG / operator / sensor / hook (Airflow) | Workflow / what a task does / waits for a condition / connects to a system |
| CI/CD | Build, test and release changes automatically and safely |
| Data governance / lineage / metadata | Ownership and rules / where data came from / data about data |
| PII / PHI | Personally identifiable / protected health information |
| Masking / tokenisation / encryption | Fake values / vault-backed stand-ins / scrambling with keys |
| SLA / SLO / SLI | The promise / the target / the measurement |
