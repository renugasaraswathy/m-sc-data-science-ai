---
title: "Lesson 3: Lambda and Kappa Architectures"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 6: Standard Data Pipeline Architecture</span> → Lesson 3: Lambda and Kappa Architectures

---

# Lambda and Kappa Architectures

*Two classic designs for big data processing: Lambda (batch + streaming, dual path) and Kappa (stream only).*

## Key Concepts

### 1. Lambda architecture (dual path)
#### Idea
- Combines **batch and streaming** pipelines to get both **scalability and low latency**.
- **Batch path**: correct, comprehensive answers over large historical data. **Speed path**: quick answers on the most recent data. A **serving layer** merges both so a user or API sees one coherent answer.
- ★ Batch gives **correctness and completeness**; speed gives **freshness**.
- Analogy: newsroom. Investigative team = batch layer; breaking-news reporter = speed layer; website section showing both = serving layer.

```mermaid
flowchart LR
    S["Events and logs<br/>clicks, sensors, app logs, transactions"] --> B["Batch layer<br/>Spark, Hive, Presto"]
    S --> SP["Speed layer<br/>Kafka Streams, Flink, Storm"]
    B --> BV["Batch view store<br/>e.g. BigQuery"]
    SP --> RV["Real-time view store<br/>key-value database"]
    BV --> SV["Serving layer<br/>merges both views"]
    RV --> SV
    SV --> O["APIs, BI tools, dashboards"]
```

#### Layers
- **Batch layer**: ingests large volumes of raw events; heavy transformations, joins, deduplication, **full recomputation**; runs on a schedule (hourly or daily); produces authoritative **batch views**.
- **Speed layer**: consumes events as they arrive; approximate or incremental results over short windows (seconds to minutes); optimised for low latency, not for recomputing everything.
- **View stores**: pre-computed results keyed for queries (e.g. counts per hashtag, latest user session state).
- **Serving layer**: for a query, uses the speed result for the most recent time range and the batch result for everything older.
- Added note: the transcript said the serving layer "measures" results; it **merges** them.

#### Example: Twitter analytics
- Speed layer: Kafka + Flink count hashtags over the last 15 minutes (approximate, quick).
- Batch layer: Spark re-processes all tweets hourly for precise counts, fixing late arrivals and duplicates.
- Dashboard shows the live trending list plus accurate history; instant trends are reconciled after the hourly batch.

#### Advantages
- **Low latency plus accuracy**: fresh insights with an authoritative historical record.
- **Scalability and fault tolerance**: batch frameworks scale to petabytes; the speed layer scales horizontally.
- **Reprocessing**: fix a bug or add a metric by re-running batch over raw history (the speed layer alone cannot fix old counts).

#### Disadvantages
- **Operational complexity**: two code paths to build, test, deploy and monitor; risk of divergence.
- **Higher cost and data duplication**: duplicate storage and compute; governance is harder.
- **Consistency and debugging**: the two systems can drift (window semantics, late-data handling); finding which layer was wrong is slow. Newsroom analogy: editors are needed so the live tracker and in-depth article don't contradict.

---

### 2. Kappa architecture (stream only)
#### Idea
- **Removes the batch layer**: all processing is streaming; **historical data is replayed as a stream** through the same pipeline (e.g. republishing old events).
- Philosophy: if the stream processor can do the work, why maintain two pipelines? One streaming pipeline, one codebase.

```mermaid
flowchart LR
    E["Events"] --> L["Durable log<br/>Kafka or Kinesis"] --> P["Stream processor<br/>Flink or Spark Structured Streaming"] --> SV["Serving layer<br/>database, key-value store, dashboards"]
    L -.replay old events.-> P
```

#### Components
- **Stream ingestion layer**: accepts and stores all incoming streams (Kafka, Kinesis).
- **Stream processing layer**: transformations, enrichments, windowed aggregations, stateful computations.
- **Serving layer**: results in a database, key-value store or dashboard.

#### Example: Netflix monitoring
- Every service emits logs and metrics into Kafka; Flink jobs compute error rates, latency percentiles and health indicators in real time; dashboards show them and alerts fire the moment a threshold is breached. Monitoring cares about the **present state**, and recent logs can be replayed for investigation.

---

### 3. When to use what
| | Lambda | Kappa |
|---|---|---|
| Pipelines | Two: batch + speed | One streaming pipeline |
| Strength | Authoritative correct results plus low latency | Simple to operate, single codebase |
| Weakness | Higher operational cost and complexity | Harder or costlier for large historical reprocessing |
| Choose when | Heavy historical reprocessing, complex batch analytics, frequent large recomputation, audit-ready batch view, real-time alerts mixed with complex analytics (retention curves, long-window joins) | Mostly real time, history can be replayed cheaply, stream framework supports the analytics needed |
| Examples | Twitter analytics, complex e-commerce analytics, full clickstream reconstruction with corrected hourly or daily metrics | Netflix service-health monitoring, fraud detection, IoT telemetry, high-volume clickstream |

- **Hybrid**: many organisations start with Kappa for monitoring and real-time features, then use Lambda-style patterns where heavy batch analytics is needed. Modern tools blur the line.
- ★ Final tip: frequent, heavy **correctness and backfills** → Lambda. **Near real-time responsiveness and simple operations** → Kappa.
