---
title: "Lesson 4: Logging, Alerting and Quarantine"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 9: Data Quality and Join Optimization</span> → Lesson 4: Logging, Alerting and Quarantine

---

# Logging, Alerting and Quarantine

## Key Concepts

### Log bad records, do not drop them silently
- ★ Best practice: **valid data goes to the curated zone; invalid data goes to a quarantine zone**, kept for later review, reprocessing and alert reporting. Silent dropping hides problems.

```mermaid
flowchart TB
    S["Staging data"] --> V["Validate"]
    V -->|valid| C["Curated zone"]
    V -->|invalid| Q["Quarantine zone"]
    Q --> R["Invalid % = invalid / total"]
    R -->|"above threshold, e.g. 1%"| A["Alert: Slack / PagerDuty / CloudWatch / email"]
```

- **Threshold alerts**: set the invalid percentage you can accept. If it goes above (say **1%**), alert engineers with a message such as "data quality alert, orders pipeline: N invalid records in today's load".
- Worked example: a load of 20,000 rows has 300 invalid, so invalid % = 300 / 20,000 = **1.5%**, above the 1% threshold, so an alert fires. With 150 invalid it would be 0.75% and no alert.

### Monitoring and integration
| Layer | Tools |
|---|---|
| Orchestration (run validation as a task **before** loading curated data) | Airflow, Prefect, Databricks jobs |
| Metrics and dashboards (row counts, invalid %, SLA delays) | Prometheus plus Grafana |
| Alerting to engineers | Slack, PagerDuty, CloudWatch, email |

- Example: in an IoT pipeline, Grafana alerts engineers if daily sensor readings suddenly fall below the expected level.
- Added note: the transcript wrote "Promoteus" for **Prometheus**.

### Example with Great Expectations
- Declare **expectations** per column, run validation, then route by result:
    - `order_id` is **not null** and **unique**
    - `order_amount` is **between 1 and 100,000** (one lakh)
- If validation succeeds, write the valid data to **Parquet**. If not, keep the bad records, **send the alert**, and still process the good ones as needed.

```python
# Sketch of the flow described in the lesson (API details vary by version)
result = validator.validate()
if result.success:
    df.write.mode("append").parquet(curated_path)
else:
    bad.write.mode("append").parquet(quarantine_path)
    send_alert("DQ alert, orders pipeline: invalid records found")
```

### Summary
- Bad data means bad decisions, so build quality checks **into** the pipeline.
- Metrics: schema, nulls, duplicates, ranges, referential integrity, business rules; advanced: timeliness, volume, anomalies. Tools such as Great Expectations and Deequ make checks scalable.
- Invalid data goes to **quarantine**, engineers get **alerts**; Airflow, Prometheus, Grafana and cloud services keep the data trustworthy.

#### Related
- Earlier error-handling options (fail fast, reject and log, dead letter queue): [Data Validation and Error Handling](../week-07-batch-data-ingestion/lesson-04-data-validation-and-error-handling.md).
