---
title: "Lesson 3: Reading Files and Persisting API Data"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 8: ETL and ELT Pipelines</span> → Lesson 3: Reading Files and Persisting API Data

---

# Reading Files and Persisting API Data

*These are the extract and load building blocks used by the ETL pipelines in this week. They revisit the Week 7 ingestion lessons with a focus on writing the result into the lake.*

## Key Concepts

### 1. Reading files with PySpark

```mermaid
flowchart LR
    F["Files: CSV, JSON, Parquet<br/>(HDFS, S3, local)"] --> R["spark.read.*"] --> D["DataFrame"]
```

| Format | Code | Notes |
|---|---|---|
| **CSV** | `spark.read.csv(path, header=True, inferSchema=True)` | `header=True`: first row is column names; `inferSchema=True` lets Spark guess types. Common for **quick exploration** |
| **JSON** | `spark.read.json(path)` | Built in; reads **nested** JSON and infers structure. For very large or deeply nested JSON, **give an explicit schema** for performance |
| **Parquet** | `spark.read.parquet(path)` | Columnar and schema-aware: Spark reads the metadata and knows the schema, so queries are **much faster** than CSV or JSON |

- The same calls work for HDFS and S3 paths; only the path prefix changes.
- Added note: schema inference costs an extra pass over the data and can guess wrong. See the [Week 7 file ingestion lesson](../week-07-batch-data-ingestion/lesson-01-file-based-ingestion.md) for partitioning and read optimisation.

---

### 2. Persisting API data

#### Why persist
- ★ **Fetching data is only half the battle.** After calling an API you must store the result for analysis, otherwise it is lost. Persisting makes API data part of the **big data ecosystem** (the data lake).

```mermaid
flowchart LR
    A["SpaceX launches API<br/>requests.get"] --> J["JSON response"] --> DF["Spark DataFrame"] --> P["Write Parquet<br/>to S3"]
```

#### Example (SpaceX launch data)
```python
import requests
resp = requests.get("https://api.spacexdata.com/v4/launches")   # GET request
data = resp.json()
df = spark.createDataFrame(data)          # transcript used parallelize first
df.write.mode("overwrite").parquet("s3a://bucket/spacex/launches")
```
- The transcript "parallelizes" the JSON so Spark can read it into a DataFrame, then writes **Parquet** to S3 for efficient queries.
- Added note: the transcript's "Spot" and "APA" are **Spark** and **API**. A common sketch is `spark.sparkContext.parallelize(...)` then `spark.read.json(rdd)`; for a list of dictionaries, `createDataFrame` is simpler. Check the exact lab code for the one used.

#### Real-world uses
- Daily financial market data from stock APIs; weather or traffic for dashboards; SaaS platforms (Salesforce, Shopify) into enterprise lakes; IoT or sensor data from edge systems via REST.

#### Summary
- API integration matters when databases are **not directly accessible** or data arrives in **small chunks**. `requests` makes fetching easy; **handle pagination** to get the whole dataset; then persist to S3, GCS or a warehouse. See [Calling REST APIs](../week-07-batch-data-ingestion/lesson-03-calling-rest-apis.md).
