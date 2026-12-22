---
title: "Lesson 5: Demo on Hudi and Delta Lake"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 5: Modern Table Formats and Distributed Computing</span> → Lesson 5: Demo on Hudi and Delta Lake

---

# Demo on Hudi and Delta Lake

## Key Concepts

### Setup
- Create a **Spark session with format-specific configuration** (serialiser, catalog, SQL extensions for Hudi; jars and SQL extensions for Delta). Some environments support Hudi by default; others need the configs passed explicitly, depending on how the environment was set up.
- Only the **format name** changes when reading or writing: `.format("hudi")` or `.format("delta")`.

---

### 1. Hudi demo (ride-hailing data)

#### The data
- A CSV of rides: ride ID, driver ID, user ID, location, vehicle type, payment type (card, cash, UPI), ride status, timestamp, fare amount, distance (km), rating. Cleaning step: rename the timestamp column (avoid a reserved word), convert it to a proper format, cast `fare_amount` to double.

#### Write: Hudi options
```mermaid
flowchart LR
    A["Read CSV"] --> B["Clean and cast"] --> C["Set Hudi options"] --> D["df.write.format('hudi')<br/>mode overwrite, S3 path"] --> E["Hudi table<br/>partitioned Parquet + metadata"]
```

| Option | Meaning in the demo |
|---|---|
| Table name | `ride_events_cow` (a table, not just a file name) |
| **Record key** | Unique primary key for deduplication: `ride_id` |
| **Partition path field** | Partition column: `ride_date` (one partition per date) |
| **Pre-combine field** | Column used to pick the **latest record** on upsert: the event timestamp |
| Table type | `COPY_ON_WRITE` |
| Write operation | `insert` first time; `upsert` later |
| Shuffle parallelism | 2 for insert and upsert (demo size) |

- The output folder has date partitions with Parquet files plus Hudi **partition metadata**. Reading back: `spark.read.format("hudi").load(path)` gives a normal DataFrame with extra metadata columns: `_hoodie_commit_time`, commit sequence number, record key, partition path, file name.

#### Upsert
- Update one ride: payment cash to **UPI** (a UPI offer lowered the fare), status started to ended, fare **338 to 245.75**, distance **20.28 to 9.3 km**, rating 4.8. Same options, plus **write operation = upsert**, same path.
- After reading again, only that record changed. ★ In a traditional lake you would rewrite the whole file; Hudi updates one record **like an RDBMS**.

#### Schema evolution
- Add two columns, `promo_code` and `ride_feedback`, to one existing record, plus one new record. Same options plus the **schema auto-evolution option** set to true (the demo used `schema.allow.auto.evolution`).
- `printSchema()` shows the new columns; existing records without values get **NULL**; the existing record and the new record carry the new values.
- Added note: the exact property name for auto schema evolution depends on the Hudi version; check the Hudi docs for the version you use.

---

### 2. Delta Lake demo (products table)

```mermaid
flowchart LR
    A["3-row DataFrame"] --> B["write.format('delta')"] --> C["MERGE: update product 2,<br/>insert product 4"] --> D["Write with mergeSchema<br/>adds discount column"] --> E["history / VERSION AS OF / TIMESTAMP AS OF"]
```

- **Write and read**: `df.write.format("delta").save(path)`, `spark.read.format("delta").load(path)`.
- **Upsert with MERGE**: source = updated DataFrame, target = existing Delta table. Match on `product_id`: **when matched, update** name/price/category (product 2 becomes `product_B_new`); **when not matched, insert** (new product 4).
- **Schema evolution**: add a `discount` column (product 3 gets 5, new product 5 added) and write with the **merge schema option = true**. Other rows get **NULL** in the new column.
- **Time travel**: `DeltaTable.history()` lists commits (default last 30). `versionAsOf 0` shows the original data; `versionAsOf 1` shows the update and the new product 4; `timestampAsOf` queries by time.

### Hudi vs Delta in the demo
| | Hudi | Delta Lake |
|---|---|---|
| Format name | `hudi` | `delta` |
| Needs up front | Record key, partition field, pre-combine field, table type | Just the path |
| Upsert | `write.operation = upsert` | `MERGE INTO` (when matched / not matched) |
| Schema evolution | Auto-evolution option on write | `mergeSchema = true` on write |
| Extra columns | `_hoodie_*` metadata columns | History kept in the transaction log |

---

### 3. Hands-on live class: Hudi with PySpark on a Medallion lakehouse (ride bookings)
*Covered in two live sessions (Weeks 7 and 8) as one continuous exercise. It is the same Hudi workflow as the demo above, built end to end on the Medallion layers. The same exercise is the basis of the assignment: an end-to-end pipeline on a given scenario, submitted as a zip.*

```mermaid
flowchart LR
    B["Bronze<br/>raw CSVs, kept as is"] --> S1["Silver: read, clean,<br/>cast types, validate"]
    S1 --> S2["Silver: Hudi table<br/>insert, upsert, time travel, incremental"]
    S2 --> G["Gold<br/>business answers, 3 outputs"]
```

#### Setup and project structure
- Activate the **virtual environment** (Python, Java and PySpark live inside it), then start PySpark with Hudi attached: `--master local[*]` (one machine, **all cores**, no cluster), the **Hudi Spark bundle** as a package (downloaded on the fly), the **Kryo serialiser** (efficient for the traffic between driver and executors), the **Hudi SQL extension** and the **Hudi catalog**.
- Added note: the exact class names for the SQL extension and catalog depend on the Hudi and Spark versions. Use the ones in the shared lab sheet.
- Folder layout (one `lakehouse` folder): `bronze/`, `silver/hoodie/`, `gold/` (with `booking_summary`, `daily_revenue`, `driver_performance`) and `scripts/`. Raw files `bookings_initial.csv` and `bookings_changes.csv` are copied (`cp`) into **bronze**; `tree` shows the structure.
- ★ **Medallion recap:** bronze = raw data **as is**, kept as a backup; silver = processed, analytics-ready (Spark transformations happen here); gold = business-ready data. The Hudi operations are done in silver here, but this is **not a rule**: they can also be done in gold.
- ★ **Hudi is not storage.** The lake (MinIO, S3) stores files. A plain CSV or Parquet file in a lake cannot be updated, deleted or read incrementally without rewriting it. Hudi (or Iceberg) is the **data management layer on top** that makes insert, update, delete and incremental work, driven from Spark.
- Companies often keep **changes in a separate file** and apply them in one go, instead of editing the original file: hence two files, *initial* and *changes*.

#### Read and split the data
- `spark.read` with `header=true` (otherwise the header row becomes data) and `inferSchema=false`: every column is read as a **string**, on purpose, so types are fixed in the silver layer. Results: `initial_raw` has **500** rows; `printSchema()` shows all strings.
- `changes_raw` holds both **updates** (booking IDs that already exist) and **new records**. Split it with joins on the booking ID:
    - **Inner join** with the initial IDs gives the **updates**.
    - **Left anti join** (changes whose ID is *not* in the initial IDs) gives the **inserts**.

| Join | Keeps | Gives |
|---|---|---|
| Inner | Changes whose booking ID matches an existing one | Updates |
| Left anti | Changes whose booking ID has no match | New inserts |

- The live class printed **75 changes: 50 updates and 20 inserts**. Added note: 50 + 20 is 70, not 75, so one of the numbers was misspoken or five rows are unaccounted for. Re-run the counts on your own data to confirm.

#### Clean step: `prepare_bookings`
- One reusable function (saved as `scripts/prepare_data.py`, run in the session with `exec`) applied to **both** data frames, so the logic is written once.

| Column | Cleaning |
|---|---|
| `booking_id`, `rider_id`, `driver_id` | cast to **long** |
| `pickup_time`, `drop_off_time`, `updated_at` | cast to **timestamp** |
| `drop_off_time` | **trim**; if empty (ride still in progress) replace with **null**, never leave a blank |
| `fare` | cast to **double** |
| `status` | `lower()` for a uniform case (completed, in progress, cancelled) |

- `withColumn(name, expr)` **adds** the column if it does not exist and **replaces** it if it does. A `cast` to the type the column already has changes nothing; a cast to a different type changes it. A timestamp column can hold null.
- `print_schema` after cleaning confirms the new types.
- ★ **Validate after transforming** (a step every pipeline should have, written to fit your data): total count still **500**; **no null `booking_id`** (it is the Hudi record key); **no null `fare`** (needed for revenue and averages); **no duplicate `booking_id`** (distinct count equals total count). All checks passed here.

#### Write the first version: Hudi options and insert
| Option | Value / meaning |
|---|---|
| Table name | `ride_bookings` |
| **Record key** | `booking_id`: unique identity; all insert, update, delete work through it |
| **Pre-combine field** | `updated_at`: if two updates hit the **same record key** at almost the same time (10:00 and 10:01), the **latest timestamp wins** |
| Table type | `COPY_ON_WRITE` |
| Write operation | `insert` for the first load, later `upsert` |

```python
(initials.write.format("hudi")
    .options(**hudi_options)      # the options above
    .mode("overwrite")            # first load only
    .save(hudi_path))
hudi_df = spark.read.format("hudi").load(hudi_path)   # 500 rows
```
- `overwrite` is a business decision, not a default: it removes what was there. Here it is fine for the first load.
- ★ Added note on table type: the live class chose Copy on Write while calling the workload "write-heavy". **Copy on Write fits read-heavy workloads; Merge on Read fits write-heavy ones** (see [Apache Hudi](lesson-04-apache-hudi.md)). Copy on Write was used here to keep the demo simple.
- `printSchema()` on a Hudi read shows the extra metadata: **commit time**, **commit sequence number**, **record key**, **partition path**, **file name**. The commit time is how Hudi decides which record is latest. SQL also works on the Hudi data frame.

#### Upsert (live class, next session)
- ★ **Upsert = update if the key exists, insert if it is new.** Why it matters, with the ride app: while a rider pays for ride A (an **update** of A's fare), the driver accepts a new booking B (an **insert**). Both happen together on the same table, so one upsert operation handles both.
- Added note: the live class once said "update and delete together". Upsert is **update plus insert**; deletes use a separate delete operation.

```mermaid
flowchart TB
    A["Reload: new session, so recreate hudi_path<br/>and read the table: 500 rows"] --> B["Save first_commit (oldest commit time)<br/>and latest_commit_before_upsert (newest)"]
    B --> C["Check: booking 10 exists, booking 501 does not"]
    C --> D["Build changes = update of booking 10 (fare 350, new updated_at)<br/>union new booking 501 (status confirmed)"]
    D --> E["Hudi options with operation = upsert<br/>write, mode append, same path"]
    E --> F["Verify: 501 rows, booking 10 fare 350, booking 501 present"]
```

- **Save the commit times before you change anything.** Order by `_hoodie_commit_time` ascending for the first commit and descending for the latest, and keep them in variables. Without them you cannot time travel or read incrementally later.
- Use `mode("append")` for the upsert. Added note: `overwrite` here would wipe the existing 500 records; the upsert needs `append` so Hudi merges into the table.
- Verification: the count goes from **500 to 501** (the insert); booking 10's fare changes from **499.67 to 350** (the update). Added note: the transcript once says "$4.99"; the earlier lookup showed 499.67.

#### Time travel and incremental queries
| | Time travel | Incremental |
|---|---|---|
| Question | What did the table look like **at that time**? | What **changed since** that time? |
| Read option | `as.of.instant` = a saved commit time | query type `incremental`, begin instant = a saved commit time |
| Demo result | `first_commit`: **500 rows**, booking 10 fare **499.67** (current table: 501 rows, fare 350) | From `latest_commit_before_upsert`: **2 rows** (1 update, 1 insert) |

- Time travel example: a manager asks what the data was on a given date; you load the table `as of` that instant.
- ★ Incremental use: instead of scanning everything or remembering what happened since, read **only the records changed after a point in time**. Example: a customer calls support three times about an undelivered order; the manager pulls only the changes on that customer's records since delivery to see who updated what. If both changes had been updates, you would see updates 2, inserts 0.
- Added note: the read option names (`as.of.instant`, `hoodie.datasource.query.type`, `hoodie.datasource.read.begin.instanttime`) are version-dependent, so check the Hudi docs for your version.

#### Gold layer
- The silver pipeline keeps running (new orders, updates, inserts). When a manager wants answers on the data **up to now**, run the analytical queries on a **snapshot** from the gold layer rather than disturbing silver.
- Read the latest Hudi silver table into `silver_df`, then answer business questions with Spark SQL and store each answer as its own file:
    - Bookings and **revenue by status** (completed, cancelled, in progress, booked)
    - **Daily revenue**
    - **Driver performance**
- Outputs go to `gold/booking_summary`, `gold/daily_revenue`, `gold/driver_performance`.

#### Live class notes
- Hands-on matters: listening gives about 10-20%. Variables and options are lost when a session closes, so recreate the path, options and data frames each time. The options differ between the insert and upsert runs (`insert` vs `upsert`).
- Exam: unlikely to be heavy programming; a "find the missing line" style question is possible. Knowing the recorded videos and live sessions is enough.
- Next sessions: add **Apache Airflow** (scheduling) and **Spark Streaming** to this same running example.
