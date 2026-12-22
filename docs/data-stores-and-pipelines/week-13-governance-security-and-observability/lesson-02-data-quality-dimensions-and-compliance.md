---
title: "Lesson 2: Data Quality Dimensions and Compliance"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 13: Governance, Security and Observability</span> → Lesson 2: Data Quality Dimensions and Compliance

---

# Data Quality Dimensions and Compliance

## Key Concepts

### 1. Data quality dimensions
- ★ Pipelines are only as valuable as the quality of the data they deliver, so they must enforce **automatic quality checks**. Six dimensions:

| Dimension | Question | Example check |
|---|---|---|
| **Accuracy** | Is the data correct? | Age must never be below 0 |
| **Completeness** | Are records missing? | `order_id` never null in sales data |
| **Consistency** | Do values match across systems? | `USD` everywhere, not `USD` here and `US Dollars` there (clean to one form) |
| **Timeliness** | Is it delivered within the SLA? | Streaming data arrives in under 5 seconds |
| **Validity** | Does it follow the schema or rules? | Email matches a regex (`name@domain.com`) |
| **Uniqueness** | No duplicates | `transaction_id` is unique |

- Tools that enforce these inside the pipeline: **Great Expectations** and **dbt tests**.
- Added note: the transcript says "timelines"; the dimension is **timeliness**.

```mermaid
flowchart LR
    D["Incoming data"] --> C{"Six checks:<br/>accuracy, completeness, consistency,<br/>timeliness, validity, uniqueness"}
    C -->|pass| OK["Trusted data"]
    C -->|fail| Q["Reject, quarantine, alert"]
```

---

### 2. Compliance: GDPR, CCPA, HIPAA
#### Why it matters
- Compliance = making sure what flows through the pipeline is handled **legally, ethically and securely**. Analogy: water passes a **treatment plant** before it reaches a tap.
- ★ Regulations protect personal and sensitive data:

| Regulation | Region / sector | Note from the lesson |
|---|---|---|
| **GDPR** | Europe | Fines up to **4% of annual revenue** |
| **CCPA** | California | **"Do not sell my data"** opt-out |
| **HIPAA** | Healthcare (US) | **Audit trail** of who accessed patient data |

- Added note: GDPR's top fine is **up to 4% of worldwide annual turnover or EUR 20 million, whichever is higher**.
- A breach also destroys customer trust. ★ Compliance must be **designed in from day one**, not added later.

#### Engineering challenges
| Challenge | Meaning | Example |
|---|---|---|
| **Data minimisation** | Collect only what you need | Analytics needs email and purchases, not phone or GPS. Like packing light: less to lose |
| **Consent management** | Respect user choices | A user opts out of marketing emails, so their data must never reach the marketing database |
| **Right to be forgotten** | Delete a person's data **everywhere** on request | Backups, caches and even ML training data |
| **Auditability** | Prove who accessed what and when | A security camera for data sets |
| **Cross-border transfer** | Moving data between regions has strict legal rules | Europe to the US |

#### Techniques to enforce compliance
| Technique | Detail |
|---|---|
| **Encryption** | At rest (S3 or HDFS with KMS-managed keys); in transit (TLS for Kafka and database connections). Analogy: a safe plus a secure truck |
| **Access control** | Role-based: an analyst sees aggregated sales, not raw customer data |
| **Masking and tokenisation** | Fake but realistic values in non-production (a card number becomes `TOK_ABC123`) |
| **Audit logging** | Every job logs who accessed what and why |
| **Lineage integration** | Trace sensitive data from origin to every place it travelled (a detective following a stolen painting) |

#### Real scenarios
```mermaid
flowchart TB
    R["Customer asks for deletion (GDPR)"] --> I["Ingestion: remove from raw Kafka / S3 files"]
    I --> P["Processing: delete intermediate Spark outputs"]
    P --> W["Warehouse: purge Snowflake / BigQuery / Redshift and vacuum storage"]
    W --> D["Downstream: clear caches and BI dashboards, retrain ML models without that user"]
```
- **Data minimisation (GDPR, HIPAA):** a hospital ETL **drops the patient SSN** and **masks the name** (and encrypts the ID) before loading the analytics warehouse; reports still work but patient privacy is safe.
- **CCPA "do not sell":** a **consent flag** column excludes opted-out customers from export jobs to third parties.
- **HIPAA audit trail:** each query on patient records logs the **user ID, query time, data set touched and purpose**, so audits pass without scrambling for evidence.

### Summary
Six quality dimensions keep data trustworthy; GDPR, CCPA and HIPAA require protecting sensitive data, honouring consent and supporting deletion. Key challenges: minimisation, consent flags, full deletion, audit logs and cross-border transfers.

---

### Live class: HIPAA terms and quality in transactions
*Covered in the Week 13 live class.*

- **Quality dimensions to check on transactions:** accuracy (the stored amount matches the real transaction), completeness (mandatory fields such as transaction ID and time are present), consistency (the same value in every system, for example the deposit machine and the customer's account), validity, uniqueness and timeliness.
- Example: a customer deposits cash at an ATM and gets no receipt. The bank traces it with the **transaction ID, time and location**; those mandatory fields must have been captured for the case to be resolved. Note that the receipt itself does not need the account number.
- **GDPR** protects personal data in the EU and EEA; **CCPA/CPRA** are California's consumer privacy laws; **HIPAA** is a US federal law (1996) protecting health information. Their common effect: companies must follow guidelines when handling customer data so users can trust them.
- **HIPAA terms (question from the class):**

| Term | Meaning | Example |
|---|---|---|
| **Covered entity** | The organisations that directly hold and use patient data | Hospitals and doctors, health insurers and health plans, healthcare clearinghouses |
| **Business associate** | A **third party** that handles that data **on behalf of** a covered entity and must follow the same rules | A claims-processing or billing company, a cloud or IT vendor, the intermediary between a patient and an insurer |

- Added note: the live class explanation of "business associate" was unclear (it first named hospitals and insurers, then third parties). The standard HIPAA meaning is the table above: the hospital or insurer is the **covered entity**; the outside party working with its data is the **business associate**.
