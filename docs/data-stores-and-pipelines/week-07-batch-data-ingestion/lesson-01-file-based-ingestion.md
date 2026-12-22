---
title: "Lesson 1: File-Based Ingestion"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 7: Batch Data Ingestion</span> → Lesson 1: File-Based Ingestion

---

# File-Based Ingestion

*Week 7 module: bring large volumes of data into pipelines in scheduled batches. It covers files, databases (JDBC), REST APIs, then validation and error handling.*

```mermaid
flowchart LR
    S["Files<br/>local, HDFS, S3, GCS, SFTP"] --> R["Spark reads<br/>into a DataFrame"] --> W["Write to data lake<br/>Parquet, partitioned"] --> Q["Read back<br/>only the partition needed"]
```

## Key Concepts

### 1. Common file formats
#### What is file-based ingestion
- Loading data from **files** into a processing system (Spark, Hive) or a data lake. Files may sit on a local disk or in distributed storage (HDFS, Amazon S3, Google Cloud Storage).
- ★ One of the most common patterns: almost every pipeline reads logs, database exports or raw API feeds stored as files.
- Each format trades off **compression** (storage size), **schema support** (does the file carry data types?) and **query performance** (how fast Spark or Hive can scan it).

#### The formats compared
| Format | Layout | Compression | Schema | Best for | Analogy |
|---|---|---|---|---|---|
| **CSV** | Row, text | Usually none | None (types must be inferred) | Small to medium raw dumps, easy sharing | Handwritten grocery list |
| **JSON** | Row, text, nested | Large files | Semi-structured (nesting allowed) | Web data, logs, IoT events | Lego structure: flexible but bulky |
| **Parquet** | **Columnar** | Compressed | Schema aware | Analytics on a few columns (Spark, Hive) | Excel sheet: filter columns without reading everything |
| **ORC** | **Columnar** | Often better than Parquet in Hadoop | Schema aware | Hive-heavy enterprises | Spreadsheet tuned for one tool (Hive) |
| **Avro** | **Row-based** | Compact | Strong **schema evolution** | Streaming with Kafka + schema registry | Row log that stays compatible as columns change |

- ★ **Columnar** (Parquet, ORC) = great for analytics that touch few columns. **Row-based** (CSV, JSON, Avro) = better for writing whole records.
- Added note: the transcript says "packet"; it means **Parquet**.

---

### 2. Optimizing file reads
#### Best practices
- Use **columnar formats** (Parquet or ORC) whenever possible.
- **Avoid reading whole directories** when you only need a subset.
- ★ **Partition** the data when writing, so reads can skip what they don't need.

#### Partitioning and partition pruning
```text
logs/
  date=2025-08-28/
    country=IN/part-0000.parquet
    country=US/part-0001.parquet
  date=2025-08-29/
    ...
```

```python
# Point Spark at the exact partition: only that folder is scanned
df = (spark.read
      .option("basePath", "logs")
      .parquet("logs/date=2025-08-28"))
```

- Spark reads **only** `date=2025-08-28` instead of scanning everything. Scanning terabytes you don't need is slow and costly.
- ★ **Partition when you write, so you can prune when you read.** Analogy: a library arranged by date and category; go straight to the right shelf.

---

### 3. Demo: stock data from SFTP into the data lake
- **Use case**: another system drops a daily `stockdata.csv` (about 1 million rows of synthetic stock data: date, symbol, open, close, high, low, volume, year) on an **SFTP** location. Load it into the lake by **batch ingestion**.

```mermaid
flowchart LR
    A["SFTP<br/>stockdata.csv, JSON, Parquet"] --> B["spark.read"] --> C["DataFrame"] --> D["write Parquet<br/>partitionBy year, mode overwrite"] --> E["S3 output folder<br/>year=2020 ... 2023"]
```

#### Read each format
```python
spark = SparkSession.builder.appName("stock-ingest").getOrCreate()

csv_df  = spark.read.option("header", "true").csv(csv_path)   # header row = column names
json_df = spark.read.json(json_path)
pq_df   = spark.read.parquet(parquet_path)
csv_df.show()
```

#### Write to the lake, partitioned by year
```python
(csv_df.write
    .mode("overwrite")          # replace anything already there
    .partitionBy("year")        # one folder per year
    .parquet(output_path))
```
- Result: four folders (**2020, 2021, 2022, 2023**), each holding only that year's rows.
- ★ Same pattern for any source format: use the matching `spark.read.<format>` and write the same way.

#### Read one partition back
```python
df_2023 = spark.read.parquet(output_path + "/year=2023")
df_2023.rdd.getNumPartitions()   # 8
```
- Spark touches only the 2023 folder and skips the other three. The 2023 data loads into **8 in-memory partitions** (Spark's own splits, not the year folders).

### Summary
- Formats: CSV, JSON, Parquet, ORC, Avro, each with trade-offs. PySpark has a simple reader for each. **Columnar formats plus partitioning** cut query time and cost.
