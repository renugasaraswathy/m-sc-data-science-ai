---
title: "Lesson 5: Financial Services Use Case"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 2: Modern Data Warehousing</span> → Lesson 5: Financial Services Use Case

---

# Financial Services Use Case

## Key Concepts

### Problem context
- Financial firms handle data from several sources at different speeds: **real-time** trading feeds, **batch** daily clearing-house updates, and **archived** historical data
- Pressures: rising trade volumes in volatile markets, **regulatory reporting within seconds or minutes**, and risk calculations over billions of data points
- So they need a scalable, low-latency analytics platform → Amazon Redshift

### Business use cases
| Use case | What it does |
|---|---|
| Trade reporting | Near-real-time dashboards so compliance meets regulatory deadlines |
| Risk management | Exposure by sector, region and instrument type, to stay within limits |
| Trade quality and optimisation | Spreads, execution speed and order-book depth, to improve execution and cut cost |

### Solution architecture
```mermaid
flowchart LR
    S1["Streaming trades<br/>from exchanges"] -->|"Kinesis streaming ingestion"| R["Amazon Redshift<br/>(central warehouse)"]
    S2["Daily batch market files"] -->|"COPY from S3 or AWS Glue ETL"| R
    S3["Historical archive in S3"] -->|"Redshift Spectrum<br/>(query in place, no load)"| R
    R --> C1["Compliance: trade reports"]
    R --> C2["Risk analytics: exposure"]
    R --> C3["Portfolio managers: execution quality"]
```

- ★ The key is **speed**: queries over billions of rows finish in seconds
- One ingestion path per data speed: streaming, batch, and query-in-place for history
- Example analytic: weighted average trade speed grouped by sector
