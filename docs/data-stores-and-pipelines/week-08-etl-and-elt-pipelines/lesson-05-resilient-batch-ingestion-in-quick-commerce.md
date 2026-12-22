---
title: "Lesson 5: Resilient Batch Ingestion in Quick Commerce"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 8: ETL and ELT Pipelines</span> → Lesson 5: Resilient Batch Ingestion in Quick Commerce

---

# Resilient Batch Ingestion in Quick Commerce

*Use case: apps like Blinkit, Zepto and Instamart promise 10 to 15 minute delivery.*

## Key Concepts

### Why batch ingestion matters here
- The system needs **fresh, accurate, consistent** data across stock, orders and delivery conditions. If the chain breaks: stock is wrong (you order milk that is out of stock), the **ETA prediction** is off (the 10-minute promise breaks), and wrong data in analytics leads to bad decisions.

### Heterogeneous data sources
| Type | Source | Format or tool |
|---|---|---|
| Files | Supplier stock | **CSV** (still common in legacy flows) |
| Files | Customer app logs: clicks, searches, abandoned carts | **JSON** |
| Files | Warehouse IoT | **Parquet** (huge volume, compressed, columnar) |
| Database | Orders | MySQL (JDBC) |
| Database | Payments and refunds | PostgreSQL (JDBC) |
| API | Weather (rain and storms delay deliveries) | REST, Python `requests` |
| API | Traffic (raises ETAs) | REST, Python `requests` |

- ★ Industry pipelines must handle **heterogeneous sources reliably**.

### Pipeline architecture
```mermaid
flowchart TB
    F["Files: CSV, JSON, Parquet on S3"] --> I["Ingestion layer<br/>PySpark"]
    D["JDBC: MySQL, PostgreSQL"] --> I
    A["APIs: weather, traffic"] --> I
    I --> V{"Validation layer"}
    V -- "valid" --> C["Cleanse and transform"] --> CU["Curated layer<br/>Parquet, partitioned by date"]
    V -- "invalid" --> DL["Dead letter zone<br/>folder in S3"]
```

- **Why PySpark, not plain Python?** Hundreds of GB per day: Spark **distributes** the work across a cluster and reads many formats with **one API**.
- **Validation (never trust raw data blindly):** order ID must look like `order_...` and not be null; **supplier files must have an expiry date**; app events must carry a **user ID**.
- **Dead letter queue (DLQ) pattern:** invalid rows are **not deleted**; they are moved to a separate folder (the "dead letter zone") in S3 with a flag, for later review and debugging. A quarantine for bad data that keeps the **main pipeline healthy**.
- **Curated layer:** valid data as **Parquet, often partitioned by date**: the **single source of truth** for analytics and ML. Partitioning speeds queries in BigQuery, Snowflake and Spark SQL.

### Code walkthrough
```python
# Files
supplier = spark.read.csv("s3a://raw/supplier/", header=True)
events   = spark.read.json("s3a://raw/app_events/")
iot      = spark.read.parquet("s3a://raw/iot/")

# Databases (JDBC): swap driver for each DB
orders = (spark.read.format("jdbc")
          .option("url", mysql_url).option("dbtable", "orders")
          .option("user", user).option("password", pwd)
          .option("driver", "com.mysql.cj.jdbc.Driver").load())
payments = ...  # same, with the PostgreSQL driver

# APIs
weather_df = spark.createDataFrame(rows_from_weather_api)   # location, temperature, condition
traffic_df = spark.createDataFrame(rows_from_traffic_api)   # city, traffic index

# Validate and split
valid_orders   = orders.filter(F.col("order_id").isNotNull())
invalid_orders = orders.filter(F.col("order_id").isNull())
invalid_orders.write.mode("append").parquet("s3a://deadletter/orders/")   # review later
valid_orders.write.mode("overwrite").partitionBy("order_date").parquet("s3a://curated/orders/")
```
- Likewise, supplier rows are kept only if they have a valid expiry date; the rest go to the dead letter zone.
- The code is an illustrative sketch of what the video describes, with names filled in.

### Layers in this lesson
| Layer (as named in the video) | Content | Medallion equivalent |
|---|---|---|
| Ingestion / raw | Data as ingested | Bronze |
| Validation | Checked data | Silver |
| Curated | Validated, partitioned Parquet | Gold |

- Added note: the video called the **validation layer "bronze"** and the curated layer "gold". In the standard medallion model the **raw/ingested** data is bronze, **validated and cleansed** data is silver, and the curated, business-ready data is gold, as in [Medallion Architecture](../week-03-data-lakes-and-lakehouse-foundations/lesson-02-medallion-architecture.md).
- Added note: the transcript's "RDS data frame" is the **orders** DataFrame read from MySQL (which may be hosted on RDS); "POC" and "pop up" are **Parquet**; "Jepto" is **Zepto**.
