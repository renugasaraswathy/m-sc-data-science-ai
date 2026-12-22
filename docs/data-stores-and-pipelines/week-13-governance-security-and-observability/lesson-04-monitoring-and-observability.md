---
title: "Lesson 4: Monitoring and Observability"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 13: Governance, Security and Observability</span> → Lesson 4: Monitoring and Observability

---

# Monitoring and Observability

*Pipelines are mission-critical: they feed BI dashboards, ML models and compliance reports. If they fail, the impact is immediate (a recommendation engine's pipeline stops and the customer experience drops). So we check not just that it runs, but **how** it runs and **why** it might fail.*

## Key Concepts

### 1. Monitoring vs observability
| | Monitoring | Observability |
|---|---|---|
| Asks | **Are things working as expected?** | **Why are things behaving this way?** |
| Uses | Metrics: CPU, job success or failure, latency | Logs, traces, lineage and data quality checks |
| Catches | Problems we **defined in advance** (reactive) | Known **and unknown** issues |
| Example | "The ETL job failed at 2 a.m." | "It failed because the upstream schema changed: the `user_id` column went missing and caused a null-constraint error" |

- ★ Monitoring tells us **if** the pipeline is healthy; observability tells us **why**. Together they make it resilient.

#### Key metrics
| Metric | Meaning | Example |
|---|---|---|
| **Latency** | Time for data to pass through the stages | Kafka to Spark to S3 to Snowflake takes 5 s against a 3 s SLA: 5 - 3 = **2 s over** |
| **Throughput** | Data processed per unit time | Usually 50,000 Kafka messages per second, today 2,000: only **4%** of normal (2,000 / 50,000), a bottleneck |
| **Error rate** | Percentage of records or jobs that fail | A schema mismatch drops **10%** of incoming records |
| **SLA / SLO / SLI** | See below | |

| Term | Meaning | Example |
|---|---|---|
| **SLA** (agreement) | The **promise** to downstream users | Daily sales pipeline ready by 7 a.m. |
| **SLO** (objective) | The **target** | 99% of runs finish by 7 a.m. |
| **SLI** (indicator) | The **actual measurement** | Currently 97% of runs on time |

- In practice **Prometheus** collects the metrics and **Grafana** shows them in real time, so you see whether you are meeting targets.

---

### 2. Logging and data quality monitoring
- Metrics say something is wrong; **logs tell the story of what happened**.

#### Logging best practices
| Practice | Detail |
|---|---|
| **Structured logs** | JSON or YAML: easy to search and parse |
| **Log context** | Job ID, data set, partition, timestamp |
| **Consistent levels** | **INFO** (loaded 1,000 records), **WARN** (column `zip_code` missing), **ERROR** (connection to Redshift failed) |
| **Centralised logging** | ELK stack, AWS CloudWatch or GCP Logging bring all pipelines together; without it, debugging a multi-pipeline failure is nearly impossible |

#### Data-level issues (not only system failures)
| Issue | Example |
|---|---|
| **Schema drift** | Columns added or removed (a payment provider adds `currency_code`) can crash a Spark job |
| **Volume anomaly** | Daily transactions fall from 10,000,000 to 10,000: only **0.1%** of normal |
| **Value constraints** | Invalid values, nulls, duplicates (age below 0) |

- Tools that detect and alert on these: **Great Expectations**, **dbt tests**, and a data quality tool the transcript calls "Apache DQ".
- Added note: "Apache DQ" is not a standard tool name in the transcript's context (a likely candidate is Apache Griffin, or Deequ); treat Great Expectations and dbt tests as the examples to remember. The transcript's "born" log level is **WARN**.

---

### 3. Frameworks, visualisation and alerting
| Need | Tools |
|---|---|
| **Observability frameworks** | OpenLineage, Great Expectations, Bigeye, Databand |
| **Collect metrics** | Prometheus |
| **Dashboards** | Grafana (the classic stack is **Prometheus + Grafana**) |
| **Alert delivery** | PagerDuty, Slack, email |
| **Other options** | Datadog (ML-based anomaly detection); CloudWatch or GCP monitoring (cloud-native) |

- A Grafana dashboard for **Kafka health** shows: brokers online (for example 2), CPU, JVM memory, broker network throughput, messages in per topic, bytes in and out per topic.
- ★ **Avoid alert fatigue:** alert on what matters (a daily batch more than **1 hour late** is an SLA miss), not on every retry attempt.

#### Root cause analysis (RCA)
```mermaid
flowchart LR
    A["1. Check alerts<br/>which metric breached"] --> B["2. Inspect logs<br/>warnings, stack traces"] --> C["3. Check lineage<br/>which upstream job"] --> D["4. Check schema<br/>any drift?"] --> E["5. Check infrastructure<br/>cluster, storage, network"] --> F["Fix and reprocess"]
```
- Example: latency alert above 30 minutes; logs show a **null primary key**; lineage points to **upstream ingestion**; root cause is a **missing column in the raw feed**; fix the schema mapping and **reprocess the backlog**.

#### Scenario: e-commerce pipeline (SLA: dashboard ready by 7 a.m.)
```mermaid
flowchart LR
    O["Orders"] --> K["Kafka"] --> SP["Spark"] --> SN["Snowflake"] --> D["Dashboard by 7 a.m."]
```
- At **2 a.m.** a new payment-method column appears (schema drift) and the Kafka consumer stops with a **deserialisation error**. **Prometheus** shows throughput **dropping to zero**, **Grafana** shows a latency spike, **Great Expectations** reports missing order IDs, and **RCA** finds the ingestion schema was not updated. Fix: add **schema evolution** in the ingestion layer. Alerts arrive automatically, so no one has to watch by hand.

### Summary
Track latency, throughput, error rate and SLAs; use structured, centralised logs; monitor both system health and data quality; visualise with Grafana; investigate with lineage tools; do RCA to prevent repeat failures.
- Added note: the transcript says "Pramodhya" for Prometheus and "linear tools" for lineage tools.
