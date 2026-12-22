---
title: "Lesson 1: Data Ingestion Patterns"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 6: Standard Data Pipeline Architecture</span> → Lesson 1: Data Ingestion Patterns

---

# Data Ingestion Patterns

```mermaid
flowchart LR
    S["Sources<br/>databases, APIs, IoT, logs"] --> I["Ingestion<br/>batch, micro-batch or real-time"] --> T["Target<br/>data lake or warehouse"] --> A["Process and analyse"]
```

## Key Concepts

### 1. What is data ingestion
#### Definition
- **Data ingestion** = collecting and importing data from many sources into one system where it can be stored, processed and analysed. It is always the **first step** of a pipeline: without it there is nothing to analyse.
- Analogy: water sources (databases, APIs, IoT devices) piped into a water tank (data lake or warehouse).
- Example: an e-commerce company ingests orders from a transactional database, website activity from server logs, and currency rates from an external API, all into one place.

#### Why the pattern matters
- Not every application needs the same strategy: some need real-time insight, others can wait for nightly updates.
- The pattern you pick affects **efficiency, reliability, scalability, data freshness, latency and cost**.
- Meal analogy: three big meals a day = **batch**; a snack every few hours = **micro-batch**; sipping water continuously = **real-time streaming**.

---

### 2. Batch ingestion
#### What it is
- Collects and moves a **large volume of data at scheduled intervals** (hourly, daily, weekly, monthly). The source accumulates data, then all of it is processed together.
- Best when real time is not needed. Example: payroll, where a monthly job is enough.
- Analogy: doing laundry once a week.

```mermaid
flowchart LR
    A["Data keeps arriving<br/>in source database"] --> B["Scheduled time<br/>e.g. midnight"] --> C["Extract the period's data"] --> D["Load into warehouse<br/>or data lake"]
    E["Scheduler: Airflow or cron"] -.triggers.-> B
```

#### Key traits
- **Higher latency** (you wait for the batch window), **higher throughput**, **fixed schedule**, simpler and cheaper when real time is not needed.
- Scheduling is automated with **Apache Airflow** or basic **cron jobs**.
- Use cases: nightly ETL for sales data, backups and archives, periodic sync between operational databases and warehouses, reports from historical data.
- Example: a retailer's transactions are stored in a database all day; at midnight a batch job loads the day's sales into the warehouse; analysts use them next morning (receipts in a box, entered into the budget at night).

---

### 3. Micro-batch and real-time ingestion
#### Micro-batch
- The **middle ground**: data is ingested in very small batches, every few seconds or minutes. Balances low latency with throughput and fault tolerance.
- Good for **near real-time** insight when a tiny delay is fine (stock app refreshing prices every few seconds; website logs micro-batched every 10 seconds to monitor site health).
- Flow: events arrive in a source such as Kafka, every short interval (say 5 s) the system collects new events, processes them and writes to the warehouse or lake. Often built with **Spark Structured Streaming**.

#### Real-time (streaming) ingestion
- **Continuous, event-by-event** processing with minimal latency (milliseconds). Each event is handled the moment it arrives.
- Needed for mission-critical use: bank **fraud detection**, IoT sensor streams, ride-sharing live driver and rider locations.
- Analogy: live cricket commentary, not tomorrow's highlights.
- Sources (IoT sensors, click logs, mobile apps) → events processed immediately → pushed to real-time databases, stream processors or message queues. Tools: **Kafka, Flink, AWS Kinesis, Google Pub/Sub**.

#### Hybrid use
- Many systems use both. A ride-sharing app micro-batches driver GPS every few seconds for map updates, but handles fraud or safety incidents in real time (map refresh every 5 s vs pressing the SOS button).

---

### 4. Comparing the three strategies
| | Batch | Micro-batch | Real-time |
|---|---|---|---|
| **Latency** | High: minutes, hours, days | Medium: seconds to minutes | Very low: milliseconds to seconds |
| **Data volume** | Large chunks | Small chunks, frequent | Continuous event flow |
| **Complexity** | Low, simple to build and maintain | Moderate | High |
| **Fault tolerance** | Easy: job retries | Easier than streaming thanks to batch semantics | Complex: needs checkpointing and state management |
| **Use cases** | Reporting, archival, nightly ETL | Near real-time analytics, monitoring | Fraud detection, live dashboards, alerts |
| **Resource use** | Heavy during batch runs | Balanced, spread over time | Continuous (runs 24x7) |
| **Data freshness** | Low: stale until batch completes (a 12-hour schedule = up to 12 hours stale) | Moderate: seconds of gap | High: immediate |
| **Processing guarantee** | Usually at-least-once | Exactly-once or at-least-once | Often exactly-once with proper setup |
| **Tools** | Apache Sqoop, AWS Glue, Apache NiFi | Spark Structured Streaming, Flink (micro-batch mode) | Kafka (messaging), Flink or AWS Kinesis (processing) |

- ★ Real pipelines often use **all three**: batch for historical data, micro-batch for near real-time analytics, real-time for critical alerts.
- ★ Pick by use case: **report vs dashboard vs live**.
- Added note: the transcript's "Apache Scoop" is **Apache Sqoop** (bulk transfer between RDBMS and Hadoop), and "Blink" is **Apache Flink**.
