---
title: "Lesson 3: Data Quality Checks and Metrics"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 9: Data Quality and Join Optimization</span> → Lesson 3: Data Quality Checks and Metrics

---

# Data Quality Checks and Metrics

*Define metrics, write validation rules in code, and alert on bad records so downstream analytics and ML stay trustworthy.*

## Key Concepts

### 1. Why quality checks, and where they sit
- Analogy: a **water supply system**. If the source is dirty, good pipes and taps do not help. One bad batch pollutes every dashboard and model downstream. Example: a bank catching invalid transactions *before* they feed a fraud model.

```mermaid
flowchart LR
    A["Raw ingestion<br/>landing / staging zone"] --> B["Validation checks"]
    B -->|pass| C["Curated zone"]
    B -->|fail| Q["Quarantine zone"]
    C --> D["Analytics and ML"]
```
- ★ **Put checks at staging** (S3, ADLS or GCS), so bad data never reaches the curated zone.

---

### 2. Core quality metrics
| Check | What it ensures | Example |
|---|---|---|
| **Schema validation** | Columns and types are what you expect | `user_id` must be an integer; a string is rejected (read with an explicit schema and strict mode) |
| **Null checks** | Critical fields are populated | `transaction_id` is never null |
| **Duplicate checks** | Primary keys are unique | Group by `transaction_id`, any count > 1 is rejected |
| **Range validation** | Numbers within bounds | Age must be between 0 and 120 |
| **Referential integrity** | Foreign keys exist in the dimension table | Every `customer_id` in transactions exists in customers |

- Analogy: a factory inspection line testing for cracks, weight limits and missing parts.

#### Advanced checks
| Check | Idea | Example |
|---|---|---|
| **Business rules** | Domain logic | Closing price is at least open price minus a threshold; ride end time is after start time |
| **Volume** | Row count or file size within the expected range vs yesterday | Expecting 1,000,000 orders but only 10,000 arrive is **1%** of expected, a 99% drop: ingestion problem. A 90% drop signals missing data |
| **Timeliness** | Data arrives within the **SLA** | Must land before 8 am every day |
| **Value distribution** | Shifts in mean, median, percentiles | Average transaction amount falls 90% in a day: suspicious |
| **Anomaly detection** | Statistical spikes or dips in row counts or key metrics | Sudden jump in a metric |

---

### 3. Writing validation rules
- ★ In production, rules are **parameterised in a YAML or JSON config** so the same checks can be reused across pipelines (you do not hard-code them per dataset).
- Example, order data: `order_id` not null (completeness), `customer_id` not null, `order_amount > 0` (a **business rule**), `order_date` not null.

```python
valid = orders.filter(
    F.col("order_id").isNotNull() & F.col("customer_id").isNotNull()
    & (F.col("order_amount") > 0) & F.col("order_date").isNotNull()
)
invalid = orders.subtract(valid)          # everything that failed a rule
unique_ids = orders.select("order_id").distinct().count()   # uniqueness check
```
- **Invalid = total minus valid.** Duplicates: compare the distinct count of the key with the total count.
- Analogy: a pilot's pre-flight checklist. If one item fails, the plane does not take off.

```mermaid
flowchart LR
    C["Rules in YAML / JSON config"] --> V["Apply rules to the DataFrame"]
    V --> G["Valid rows"]
    V --> B["Invalid rows = total minus valid"]
```

#### Tools for quality checks
| Tool | Type | Note |
|---|---|---|
| **Great Expectations** | Open source | Declare expectations (such as "column values not null"), auto-generate validation reports; works inside Airflow DAGs |
| **AWS Deequ** | Open source, built on Spark | Profiling and constraint checks at scale |
| **Bigeye** | Commercial | Pipeline monitoring and anomaly detection |
| **Collibra** | Commercial | Governance plus quality monitoring |

- Example: a fintech runs Great Expectations in Airflow to validate transactions **before** loading into Snowflake.
- Added note: the transcript wrote "Deque" for **Deequ**, "Colibra" for **Collibra**, and its tool list ("Spark, Airflow and Databricks") is garbled; Great Expectations is the framework meant.
- Added note: the transcript says "SLE" for **SLA** (service level agreement).
