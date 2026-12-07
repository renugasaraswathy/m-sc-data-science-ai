---
title: "Lesson 6: Data Storage in Spark"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 4: Data Infrastructure and Spark Internals</span> → Lesson 6: Data Storage in Spark

---

# Data Storage in Spark

## Key Concepts

### Does Spark store data permanently?
- **No.** Spark is a **processing engine, not a storage system**. Like a chef: it doesn't grow or keep food, it takes ingredients, cooks and serves.
- **Storage-agnostic**: reads and writes S3, HDFS, ADLS, databases, local files
- **In-memory** processing (RAM) is why it beats Hadoop MapReduce; intermediate results can be **cached** to avoid recomputation; supports structured and unstructured data (CSV, JSON, Parquet, ORC, images)

```mermaid
flowchart LR
    IN["Input storage<br/>(grocery store)"] --> INT["Internal storage<br/>RAM + temporary disk<br/>(kitchen counter and fridge)"] --> OUT["Output storage<br/>(serving plate)"]
```

### Inputs and outputs
| | Examples |
|---|---|
| **Input** | HDFS, S3, ADLS, GCS; local files; MySQL, PostgreSQL, SQL Server; Kafka, Flume, Kinesis; Delta Lake, Iceberg, Hudi |
| **Output** | HDFS, S3, ADLS, GCS; databases via JDBC; warehouses (Hive, Redshift, Snowflake, BigQuery); Kafka; Delta, Iceberg, Hudi; files in Parquet, ORC, JSON, CSV, Avro, text |

```python
df.write.parquet("s3://bucket/path/")            # Parquet
df.write.format("delta").save("<table location>")  # Delta table
```

### Internal storage and caching
- Once loaded, data lives in memory as **RDDs, DataFrames or Datasets**; if memory runs out, Spark **spills to disk**
- Choose how intermediate data is kept with a **storage level**:

| Storage level | Meaning |
|---|---|
| MEMORY_ONLY | Keep in RAM only (fastest) |
| MEMORY_AND_DISK | As much as fits in RAM, spill the rest to disk |
| DISK_ONLY | Disk only |
| MEMORY_ONLY_SER | Serialised (compressed) in memory |
| OFF_HEAP | External off-heap memory (advanced) |

- `cache()` and `persist()` keep frequently reused data so it isn't recomputed
- Added note: the video said `cache()` uses memory and disk by default while `persist()` uses disk only. In Spark, `DataFrame.cache()` is `persist(MEMORY_AND_DISK)`, and `persist()` with no argument also defaults to memory-and-disk for DataFrames (RDDs default to memory only). Pass a storage level to choose explicitly.
