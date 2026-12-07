---
title: "Lesson 5: Apache Spark"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 3: Data Lakes and Lakehouse Foundations</span> → Lesson 5: Apache Spark

---

# Apache Spark

## Key Concepts

### What is Spark
- An open-source **distributed computing framework** for big-data processing; like a kitchen with many chefs working in parallel
- Languages: Scala, Python (PySpark), Java, R (and SQL)
- ★ One framework, many jobs:

```mermaid
flowchart TB
    S["Apache Spark"] --> A["Batch processing<br/>e.g. yesterday's 200 GB of sales"]
    S --> B["Spark Streaming<br/>e.g. fraud at the moment of a transaction"]
    S --> C["Spark MLlib<br/>e.g. recommendation engine"]
    S --> D["Spark GraphX<br/>e.g. networks of connected devices"]
    S --> E["Spark SQL<br/>query structured data"]
```

### Features and advantages
| Feature | Explanation |
|---|---|
| Speed | Keeps as much data as possible **in memory**, avoiding repeated disk reads and writes (a 4-hour pipeline cut to 15 minutes by moving from MapReduce to Spark) |
| Ease of use | APIs for Python, Scala, SQL and built-in libraries, no stitching of many tools |
| Unified engine | Batch, streaming and ML in one environment |
| Scalability | Laptop for testing; hundreds or thousands of cloud nodes in production; runs on YARN, Mesos, Kubernetes or standalone |
| Data-source flexibility | S3, ADLS, Kafka, Cassandra, PostgreSQL, Parquet and more via connectors |
| ★ Fault tolerance | **RDD lineage**: if a step fails, Spark recomputes only the lost step onward instead of everything; replication protects data |
| Advanced analytics | MLlib, GraphX and the Catalyst SQL optimiser in one platform |

### How Spark works
```mermaid
flowchart TD
    P["Driver program<br/>head chef: plans the work"] --> CM["Cluster manager<br/>YARN / Kubernetes / Mesos / standalone<br/>assigns resources"]
    CM --> W1["Worker node<br/>executors run tasks, keep data in memory"]
    CM --> W2["Worker node"]
    CM --> W3["Worker node"]
    W1 --> P
    W2 --> P
    W3 --> P
```

| Term | Meaning (kitchen analogy) |
|---|---|
| Driver | Head chef: decides what to cook and who does it |
| Cluster manager | Kitchen manager: assigns resources |
| Executor | Cook on a worker node: runs tasks, holds data in memory |
| Job | The full meal |
| Stage / task | Steps of the meal; tasks run in parallel across workers |

- Why it matters for a data engineer: fast, flexible (batch, streaming, ML, SQL), scalable from a laptop to a thousand nodes, resilient to failures

#### Practical points from the live class
- ★ **Why move from DuckDB to Spark?** DuckDB is efficient for analysis on one machine. When data grows and lives on many nodes in a **distributed environment**, a single-machine tool is no longer suitable; Spark works across the cluster, pulling data from different nodes and analysing it in parallel.
- **Right tool for each job** (instead of one overloaded tool):

```mermaid
flowchart LR
    A["PostgreSQL<br/>OLTP transactions"] --> B["DuckDB<br/>local analytics on files"] --> C["Apache Spark<br/>distributed processing"]
```

- The monolithic-to-distributed step: once an application scales, data is stored in many places and on many servers, so analytics must be distributed as well.
- Hands-on PySpark (DataFrames, filter, group by, writing Parquet) is in Week 4, Lesson 7.
