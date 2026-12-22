---
title: "Lesson 5: Fintech Use Case: Governance, Security and Monitoring"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 13: Governance, Security and Observability</span> → Lesson 5: Fintech Use Case: Governance, Security and Monitoring

---

# Fintech Use Case: Governance, Security and Monitoring

*A large Indian fintech processes millions of UPI payments, card swipes and investment transactions every second, with highly sensitive data (PAN, Aadhaar, KYC documents, bank details). Mission: **govern it, secure it from the moment it enters, and monitor it 24x7.***

## Key Concepts

### The pipeline
```mermaid
flowchart LR
    I["Ingestion<br/>APIs or Kafka<br/>TLS 1.3, mutual authentication"] --> P["Processing<br/>Spark ETL"] --> L["Encrypted data lake"] --> W["Data warehouse"] --> B["Dashboards and ML models"]
```

### Governance
- A metadata engine built on **AWS Glue** scans the payload as soon as a customer uploads a KYC document or pays, and **tags** fields: Aadhaar, PAN and bank account = **high-sensitivity PII**; email and mobile = **medium PII**. The tags drive the policies.
- Policies: **no raw PII in non-production**; **retention**: raw PII deleted after **30 days**, masked versions kept **3 years**; **full lineage** to know which report or ML model used which data set.

### Security (enforces the rules)
| Layer | Control |
|---|---|
| Ingestion | Every API call and Kafka connection uses **TLS 1.3 with mutual authentication** |
| Before storing | **Card numbers become tokens** in a secure vault; **Aadhaar numbers hashed with SHA-256**; email and phone **masked** in all non-production data sets |
| Access | **IAM + RBAC + ABAC**: only the right jobs and people touch high-sensitivity data, and only inside encrypted zones |

- Added note: SHA-256 is one-way, but a plain hash of a short number (like a 12-digit ID) can be guessed by trying every value. In practice add a **secret salt or key** (keyed hash) or use tokenisation.

### Monitoring
| Tool | Job |
|---|---|
| **Prometheus and AWS CloudWatch** | Collect system metrics |
| **Great Expectations** | Check data quality and **masking compliance** |
| **Grafana** | Live dashboards: Kafka to Spark and Spark to lake latency, throughput at peak, **masking compliance (must stay at 100%)** |
| **ELK stack** | Receives every log |
| **PagerDuty / Slack** | Alert when masking drops below 100%, untagged PII shows in staging, or access patterns look suspicious |

### The incident
```mermaid
flowchart TB
    A["Partner silently adds customer_dob to the payload"] --> B["Ingestion accepts it; governance had not tagged DOB as PII"]
    B --> C["Masking rules skip DOB"]
    C --> D["Within 10 minutes monitoring sees masking compliance at 98%"]
    D --> E["PagerDuty wakes the on-call engineer"]
    E --> F["DOB tagged as high PII in the data catalogue"]
    F --> G["Masking applied automatically, data reprocessed"]
    G --> H["No raw DOB reaches a production dashboard"]
```
- Compliance dropped from 100% to 98%, so **2%** of records had an unmasked field.
- ★ **Governance defines what is sensitive, security locks it down, monitoring makes sure nothing slips.** Without any one of them, one gap can become a breach.
- Added note: the transcript says "PIA" for PII and "data hub catalogue" for the data catalogue (for example DataHub).

---

### Live class: governance, security and lineage in one story
*Covered in the Week 13 live class (theory).*

- **Data governance** is not just documentation: it sets **ownership** (who is accountable for a data set's definitions, access and quality), **metadata** (data about data: names, column descriptions, types, a kind of schema), **lineage** and **access rules**.
- Why definitions matter: if "transaction status" (initiated, successful, failed, refunded or settled) has no clear meaning, teams read it differently.
- ★ **Lineage** answers "where did this come from, and what happened to it before the report?": source, transformations, dependent reports. If a dashboard shows wrong numbers, you trace **backwards** to the source tables and the transformation that caused it; without lineage, troubleshooting is much harder.

```mermaid
flowchart LR
    SRC["Source databases"] --> TR["Transformations<br/>Python or Spark"] --> WH["Warehouse"] --> DB["Dashboard"]
    DB -. "wrong number: trace back" .-> TR
    TR -. "then back to the source" .-> SRC
```
- **Security: least privilege and sensitivity levels.** Not all fields are equally sensitive (a phone number or account number is more sensitive than a broad category). An **analyst** studying transaction trends needs amounts, dates and categories, not phone or account numbers; a **data engineer** may need permission to maintain the pipeline but not unrestricted access to personal data; **support staff** see only what the case needs. First **identify the sensitive fields**, then protect them (see [Securing Data in Pipelines](lesson-03-securing-data-in-pipelines.md)).
- **Exam guide from the session:** weeks 11 to 13 (orchestration, CI/CD, governance, security) are about **8 to 10 marks out of 40**, as direct theory questions (for example "what is CI/CD?": list the stages and what happens in each). Weeks 1 to 3 give direct questions (OLAP vs OLTP, lakehouse architecture); the middle weeks give scenario questions ("which tool fits, and why?"); a coding question, if any, is the hard one: fill in the missing lines of PySpark or Kafka code. Sample papers and summary notes are on the platform; use them as reference only.
- An earlier session gave a rough split of marks: the first four weeks about **10 marks** (easy or medium); the programming-heavy middle (Hudi, PySpark, Kafka) about **10 marks**; the remainder (lakehouse, ETL/ELT, the last weeks) about **20 marks**. Treat this as the lecturer's rough estimate, not a fixed scheme.
