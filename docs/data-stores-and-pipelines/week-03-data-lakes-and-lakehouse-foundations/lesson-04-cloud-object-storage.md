---
title: "Lesson 4: Cloud Object Storage"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 3: Data Lakes and Lakehouse Foundations</span> → Lesson 4: Cloud Object Storage

---

# Cloud Object Storage

## Key Concepts

### 1. What is Cloud Object Storage

- A cloud storage system for large volumes of unstructured data, stored as **objects**
- Examples: Amazon S3, Google Cloud Storage (GCS), Azure Data Lake Storage (ADLS)

```mermaid
flowchart LR
    O["Object"] --> D["Data<br/>the file itself: text, video, image, Parquet"]
    O --> M["Metadata<br/>size, creation date, content type"]
    O --> K["Unique identifier<br/>key or name used to retrieve it"]
```

| Property | Meaning |
|---|---|
| Scales without limit | Store petabytes; no running out of space like a 500 GB laptop |
| Cost-effective | Pay mostly for what you store |
| ★ Highly durable | S3 promises "11 nines" of durability, so files are extremely safe |
| Accessible anywhere | With the right permissions and network access |

---

### 2. Putting It Together: PostgreSQL → MinIO → Parquet → DuckDB (live class)

#### Workload to architecture
- One business system (ride booking) has three workload types. The **logical table stays the same**; the physical storage and compute strategy change.

| Workload | Pattern | Store |
|---|---|---|
| OLTP | Small reads, INSERT, UPDATE; strong consistency, low latency | PostgreSQL (row-oriented) |
| Data lake | Large objects, raw history; cheap scale, format flexibility | MinIO / S3 |
| OLAP | Large scans, JOIN, GROUP BY, aggregations, history | DuckDB or Redshift on Parquet (columnar) |

```mermaid
flowchart LR
    APP["Ride-booking app"] --> PG["PostgreSQL<br/>row-oriented OLTP"]
    PG -->|"batch / CDC / ELT"| OBJ["MinIO / S3<br/>object storage (raw + history)"]
    OBJ --> PQ["Parquet<br/>columnar files"]
    PQ --> DK["DuckDB<br/>local OLAP"]
    PQ --> RS["Redshift<br/>cloud warehouse"]
```

| Why | Reason |
|---|---|
| PostgreSQL | ACID, concurrency, low-latency transactions |
| MinIO / S3 | Durable object storage for raw and historical data |
| Parquet | Columnar format for fast scans and compression |
| DuckDB / Redshift | Analytical compute close to the access pattern |

- **MinIO** is an open-source, S3-compatible object store; **DuckDB** is an open-source analytical engine. They stand in for S3 and Redshift so everyone can practise without a cloud account. Redshift, the cloud version of the warehouse role, comes later in the course.

#### System comparison
| | PostgreSQL | MinIO / S3 | DuckDB + Parquet | Redshift |
|---|---|---|---|---|
| Role | OLTP | Object storage | Local / embedded OLAP | Cloud warehouse |
| Layout | Row-oriented | Objects / files | Columnar files | Columnar warehouse |
| Best query shape | Point / transactional | Object access | Scan / aggregate | Scan / aggregate |
| Writes | Frequent transactions | Object writes | Analytical / batch | Warehouse loads / ELT |
| Scale | App database | Very large objects | Local / analytical datasets | Enterprise / cloud analytics |
| Strength | ACID + concurrency | Storage scale + flexibility | Fast file-based SQL | Managed MPP analytics |

- ★ Architecture is a composition: transactional store + object storage + analytical compute coexist.

#### Demo steps
```mermaid
flowchart TD
    A["PostgreSQL: run OLTP transactions<br/>(riders, drivers, bookings)"] --> B["Export a CSV snapshot<br/>(ride_bookings.csv)"]
    B --> C["MinIO: upload to a bucket"]
    C --> D["DuckDB: connect to MinIO, query the file"]
    D --> E["CREATE TABLE ... AS SELECT<br/>then run OLAP queries"]
```

1. **Start MinIO**: run the downloaded server binary pointing at a data folder (e.g. `minio server data`); open the local URL in a browser; the default login is `minioadmin` / `minioadmin`.
2. **Create a bucket** (name must be lowercase) and upload the CSV with *Upload file / folder*.
3. **Start DuckDB** (an interactive shell) and let it read S3-style storage:

```sql
INSTALL httpfs;  LOAD httpfs;
SET s3_endpoint='localhost:9000';
SET s3_access_key_id='minioadmin';
SET s3_secret_access_key='minioadmin';
SET s3_url_style='path';
SET s3_use_ssl=false;

-- query the file in place
SELECT * FROM read_csv_auto('s3://<bucket>/ride_bookings.csv');

-- materialise it as a DuckDB table
CREATE TABLE ride_bookings AS
SELECT * FROM read_csv_auto('s3://<bucket>/ride_bookings.csv');
```

4. Run normal SQL on it, e.g. count completed rides, total and average fare, revenue by city. Result in the demo: 4 completed rides, average fare about 487. The transcript says total revenue "19.50", which doesn't fit 4 × 487; it is most likely about 1,950.
- The same approach works for billions of rows; query speed then depends on how well the query and the files are optimised.
- Added note: the lecturer first said a DuckDB table is "row-oriented". That's not right: DuckDB stores its own tables **column-wise**, which is why it suits analytics. Only the CSV file you read from is row-based text.
- Added note: the lecturer said DuckDB is a "local OLTP engine" once; the slides (and the rest of the session) call it **local OLAP**.
- Data was filtered to the needed columns when the snapshot was exported from PostgreSQL, so DuckDB only receives what the analysis needs; this small copy is the accepted redundancy for analytics.
- For assignments you can use either real S3 or MinIO.
- **Why Redshift when DuckDB already works?** DuckDB is a local tool. If the application grows to cloud scale, repeatedly pulling huge cloud data down to a local tool is a poor choice. Redshift runs inside the cloud, next to the data, so processing is faster and scales with the application.

#### Design challenge (from the slides)
- Scenario: a ride-sharing platform has high-volume booking traffic; customers expect immediate updates while analysts need multi-year revenue, driver and city trends. Constraints: low-latency transactional changes, durable history, large analytical scans, independent scaling of operational and analytical workloads.
- Draw and justify: **1** OLTP store, **2** historical object store, **3** analytical file format, **4** analytical engine, **5** data-movement path.
- A model answer is the diagram above: PostgreSQL → (batch/CDC/ELT) → MinIO or S3 → Parquet → DuckDB or Redshift.
