---
title: "Lesson 2: Distributed and Decoupled Architectures"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 4: Data Infrastructure and Spark Internals</span> → Lesson 2: Distributed and Decoupled Architectures

---

# Distributed and Decoupled Architectures

## Key Concepts

### 1. Monolith to Microservices

#### Monolithic architecture
- The whole application is one unified block: front end, login, data access, user management, invoicing, all tightly coupled, deployed as **one package on one server** and sharing **one database**

| Problem | Why |
|---|---|
| Scaling is painful | Can't scale just payments; you scale the whole app |
| Slow releases | Any change means redeploying and retesting everything |
| High risk | One small bug can crash everything |
| Single tech stack | Payments can't use Python if the rest is Java |

- Example: Indian fintechs often start as monoliths for speed, then buckle at UPI transaction peaks because they can't scale one bottleneck
- Analogy: one school building for all classes. A noisy sports class disturbs everyone, expanding the sports area means rebuilding the whole building, and one power cut closes the school.

#### Microservices
- Break the app into **small independent services**, each doing one business function, talking via **APIs, gRPC or message queues (Kafka)**. Each service can have **its own database** (payments on fast NoSQL, product catalogue on relational).

```mermaid
flowchart LR
    CART["Cart service"] --> ORDER["Order service"]
    ORDER --> PAY["Payment service"]
    ORDER --> INV["Inventory service<br/>updates stock"]
    ORDER --> NOT["Notification service<br/>sends confirmation"]
```

| | Monolith | Microservices |
|---|---|---|
| Deployment | One server, one package | Each service on its own server or container |
| Scaling | Everything together | Only the service that needs power |
| Releases | Retest all | Touch and test one service |
| Technology | One stack | Best tool per service |
| Failure | One crash can stop all | Other services keep running |
| Analogy | One school building | University campus with a building per department |

---

### 2. Distributed Data Processing

- Split a large dataset into chunks and process them **in parallel across many machines**. One server is limited by CPU, memory and storage; a distributed system scales **horizontally** by adding machines.
- Example: 1 billion transactions might take hours or days on one machine; on a 100-node cluster each node handles 10 million records at once, finishing in minutes. Flipkart uses Spark this way for Diwali-sale logs.

#### Worked example: ABC Insurance and 100 TB of ISRO data
```mermaid
flowchart TD
    A["100 TB of 50 years of weather and accident data<br/>on ONE server"] --> B["Query: only Karnataka / Bangalore<br/>takes about 24 hours"]
    A --> C["Spread over 10 nodes, 10 TB each<br/>same query on all nodes in parallel<br/>about 2 hours 40 min"]
    C --> D["Add indexing and caching<br/>maybe 1 hour or minutes"]
    C --> E["Frameworks (Hadoop, Spark) automate this:<br/>a master sends the query to every node<br/>and gathers the results"]
```

| Role | Job |
|---|---|
| **Master node** | Takes the job, splits it into tasks, assigns them, monitors progress, collects and returns results |
| **Worker / data nodes** | Execute their part of the query on the data partition they hold |
| **Distributed storage** | HDFS, S3, GCS or Azure Data Lake Storage |

#### Tools
| Use | Tools |
|---|---|
| Batch | **Apache Spark** (Hadoop MapReduce is outdated) |
| Streaming | Apache Flink, Kafka Streams, Spark Structured Streaming |
| Serverless | Google BigQuery, AWS Athena |
