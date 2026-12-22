---
title: "Lesson 3: Securing Data in Pipelines"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 13: Governance, Security and Observability</span> → Lesson 3: Securing Data in Pipelines

---

# Securing Data in Pipelines

*Security must be designed in at every stage: **ingestion, storage, transformation and consumption**.*

## Key Concepts

### 1. Understanding sensitive data
- ★ Three main categories:

| Category | Meaning | Examples |
|---|---|---|
| **PII** (personally identifiable information) | Identifies a person directly | Name, address, social security number, phone, **Aadhaar**, **PAN**, email (`customer_email` in a marketing pipeline) |
| **PHI** (protected health information) | Medical data | Patient records, prescriptions, diagnosis codes (`patient_diagnosis` in a hospital pipeline) |
| **Financial data** | Money-related | Credit card numbers, bank accounts, transaction history |

- ★ **Identify and classify sensitive columns early, ideally at ingestion**, then apply the right protection before the data moves on. (Not all fields are equally sensitive: tag them, for example **high** for Aadhaar, PAN and bank account, **medium** for email and mobile.)

---

### 2. Protecting data: masking, anonymisation, tokenisation, encryption
| Technique | What it does | Reversible? | Example |
|---|---|---|---|
| **Masking** | Replaces real values with fake but realistic ones | Not meant to be | `John Smith` becomes `XXXX Smith`; email becomes `masked@example.com`. Used in **non-production** so developers never see real data |
| **Anonymisation** | Removes any link between the data and a person | No | Drop `customer_id` but keep sales totals for reporting |
| **Tokenisation** | Replaces a value with a **token**; the mapping lives in a **secure vault** | Only via the vault | Card number stored as `TOK_ABC123` |
| **Encryption** | Scrambles data with keys | With the key | At rest and in transit |

```python
from pyspark.sql import functions as F
df = df.withColumn("email", F.lit("masked@example.com"))        # simple masking
```

| Encryption | How |
|---|---|
| **At rest** | S3 server-side encryption, Snowflake encryption, HDFS transparent encryption |
| **In transit** | TLS for Kafka, JDBC over SSL, HTTPS for APIs |
| **Keys** | **Rotate** regularly with AWS KMS or GCP KMS; use **customer-managed keys** for tighter compliance |

- Added note: the transcript says "at Trashed" and "tighter complaints"; these mean "at rest" and "tighter compliance". The transcript also lists three techniques but names four terms: masking, anonymisation, tokenisation, plus encryption.

---

### 3. Access control and secrets management
Encryption is not enough: you must control **who can see** the data.

| Model | Idea | Example |
|---|---|---|
| **IAM** (identity and access management) | Who can access which resource | An AWS IAM role lets a pipeline job read one S3 bucket |
| **RBAC** (role-based) | Permissions by **job role** | An analyst has read-only access to the warehouse |
| **ABAC** (attribute-based) | Permissions by **attributes** such as region or purpose | Allow only if region is EU **and** purpose is analytics |
| **Fine-grained access** | Hide specific **columns or rows** | See `order_amount`, not `customer_name` |

#### Secrets management
- ★ **Never hard-code** passwords or API keys in code. Use **HashiCorp Vault** (central storage), **AWS Secrets Manager** (automatic rotation) or **Kubernetes secrets** (inside pods).
- Pipelines fetch secrets **at runtime**; nothing sensitive in code or version control.

```python
import os
aws_key    = os.environ["AWS_ACCESS_KEY_ID"]        # read at runtime, not typed into the code
aws_secret = os.environ["AWS_SECRET_ACCESS_KEY"]
```

---

### 4. Security end to end
```mermaid
flowchart LR
    I["Ingestion<br/>TLS, validate inputs, block bad payloads, mask early"] --> S["Storage<br/>encrypt at rest, bucket policies and IAM, tag PII / PHI"]
    S --> T["Transformation<br/>schema validation, drop unneeded sensitive columns, audit logs"]
    T --> C["Consumption<br/>fine-grained access in BI, masked or anonymised views, tokens for external sharing"]
```

| Layer | Controls |
|---|---|
| **Ingestion** | TLS for Kafka and APIs; validate inputs; block malformed payloads; mask or clean sensitive fields before saving |
| **Storage** | Encrypt at rest (S3, HDFS, Snowflake); access policies (bucket policies, IAM); classification tags (PII, PHI) |
| **Transformation** | Schema validation; drop sensitive columns you do not need; keep audit logs of transformations |
| **Consumption** | Fine-grained access in BI tools; masked or anonymised views for analysts; tokenisation for external sharing |

#### Example: a financial pipeline
```mermaid
flowchart LR
    PG["Payment gateway"] -->|"TLS + Avro schema validation"| K["Kafka"] --> SP["Spark: mask card numbers"] --> S3["Encrypted S3 bucket tagged PII"] --> SF["Snowflake with RBAC:<br/>analysts see aggregates only"] --> PB["Power BI: anonymised trends, never raw PII"]
```

### Summary
Identify sensitive data early, protect it (mask, anonymise, tokenise, encrypt), control access (IAM, RBAC, ABAC, fine-grained), keep secrets in a secrets manager, and enforce all of it at every stage.
- Added note: the transcript writes "PAI" for PII and "ATMs" for IAM policies.
