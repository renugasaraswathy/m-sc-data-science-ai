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
