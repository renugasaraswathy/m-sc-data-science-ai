---
title: "Lesson 1: Data Governance, Metadata and Lineage"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 13: Governance, Security and Observability</span> → Lesson 1: Data Governance, Metadata and Lineage

---

# Data Governance, Metadata and Lineage

*The module's aim: pipelines that are not only functional but also **compliant, secure and transparent**. Order of the week: governance, then security, then monitoring and observability, then a fintech use case.*

```mermaid
flowchart LR
    G["Governance<br/>defines what is sensitive and the rules"] --> S["Security<br/>enforces the rules"] --> M["Monitoring and observability<br/>checks nothing slips"]
```

## Key Concepts

### 1. What is data governance
#### Definition
- ★ **Data governance** = a **framework of policies, standards, roles and processes for managing data**. Analogy: the **traffic rules** of the data world (lights and lane markings make roads safer and predictable), so everyone in a company follows the same rules.

#### What it means inside a pipeline
| Element | Meaning | Example |
|---|---|---|
| **Data ownership** | Every data set has an **accountable owner** | Who owns `customer_data`: finance or marketing? |
| **Naming standards** | One naming convention for data sets and columns | `cust_id`, not `cust_id` in one team and `customer_id` in another |
| **Policy enforcement** | Rules such as **retention** built into ETL jobs | Keep logs only 90 days for compliance |

#### Why pipelines need it
| Without governance | With governance |
|---|---|
| **Data silos**: every team stores data differently | **Traceability**: see how data flows (lineage) |
| **Inconsistent schemas**: confusion over names | **Consistency**: same schema definitions everywhere |
| **Regulatory fines** if PII is mishandled | **Trustworthy** data for BI, dashboards and ML |

- Example: a marketing pipeline collects phone numbers. No governance: stored in **plain text** (risky, non-compliant). With governance: **encrypted and masked before storage**.
- Added note: the transcript's naming example (`CUST_ID` vs `CUSTUMER_ID`) shows a typo in the spelling of "customer"; the point is one agreed convention.

---

### 2. Metadata
- ★ **Metadata = data about data.** Three types:

| Type | Stores | Example |
|---|---|---|
| **Technical** | Schema, column names, data types | `transaction_id`, `amount`, `timestamp` on a Kafka topic |
| **Business** | What a field **means** | Does *revenue* mean sales revenue, profit or bookings? Departments may define it differently |
| **Operational** | Pipeline run times, job logs, error counts | Last run took 12 minutes, 3 errors |

- Use: a Spark pipeline reads the topic's metadata and **fails early** if `transaction_id` is missing, instead of producing bad reports.

---

### 3. Data lineage
- ★ **Lineage = the audit trail of data**: its journey from **source, through transformations, to destination**.

| Why lineage matters | Question it answers |
|---|---|
| **Debugging** | Why is revenue wrong on the dashboard? Trace where the error entered |
| **Compliance** | A regulator asks: where is customer PII stored? |
| **Impact analysis** | If we drop this column, which downstream jobs break? |

```mermaid
flowchart LR
    K["Kafka"] --> SP["Spark ETL"] --> DL["Data lake"] --> DBT["dbt transformations"] --> SN["Snowflake"] --> PB["Power BI"]
```
- If the customer email is wrong in BI, lineage traces **back to Kafka** to find the original source.
- Second example: raw in S3, Spark ETL, Snowflake, Tableau or Looker. Nulls in `customer_id` on the dashboard: was it **missing at ingestion, introduced in ETL, or dropped in transformation**? Lineage turns debugging time **from days into minutes**.
- Tools: **Apache Atlas, DataHub, OpenLineage**.
- Added note: the transcript names "Data Hub" and also a generic "Data Lineage" tool; the well-known open-source lineage tools are Apache Atlas, DataHub and OpenLineage.

### Summary
Governance = rules, owners and standards; metadata describes the data; lineage shows where it came from and where it went. Without them, troubleshooting and audits are slow and risky.
