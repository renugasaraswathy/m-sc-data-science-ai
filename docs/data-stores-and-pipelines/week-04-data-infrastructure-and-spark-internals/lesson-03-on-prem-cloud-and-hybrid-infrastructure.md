---
title: "Lesson 3: On-Premises, Cloud-Native and Hybrid Infrastructure"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 4: Data Infrastructure and Spark Internals</span> → Lesson 3: On-Premises, Cloud-Native and Hybrid Infrastructure

---

# On-Premises, Cloud-Native and Hybrid Infrastructure

## Key Concepts

### 1. On-Premises
- All servers, storage, networking and security sit in **your own facilities**

| Component | Example |
|---|---|
| Compute | A 20-node Spark cluster; PostgreSQL, MySQL, Oracle in your data centre |
| Storage | HDFS (e.g. a 1 PB cluster), SAN, NAS |
| Networking | Switches, routers, firewalls, 10/100 Gbps LAN |
| Security | Firewalls, VPN, LDAP / Active Directory |
| Backup | Secondary data centre, tape |

- Examples: RBI hosts critical transaction systems on-prem for compliance; defence labs keep research data on servers with no internet access

| Advantages | Disadvantages |
|---|---|
| Full control over infrastructure | **High capital expenditure** (buy all hardware up front) |
| Strong security, no external dependency | Ongoing maintenance team for upgrades and troubleshooting |
| Customisation: pick hardware per workload | Slow scaling: weeks or months (e.g. insurer adding servers for year-end reporting) |

---

### 2. Cloud-Native
- Built entirely on a **public cloud** with managed services (AWS, Azure, GCP)
- Principles: **elasticity** (scale up or down in seconds), **managed services** (provider patches and upgrades), **pay as you go**
- Examples: Zomato scales analytics clusters up for lunch/dinner and down after midnight on AWS; Ola uses GCP for real-time trip analysis; an edtech startup scales Azure Synapse during exam weeks
- Benefits: rapid scaling, lower operational burden, global access, easy plug-in of AI/ML/BI tools

```mermaid
flowchart LR
    I["Ingest<br/>Kinesis, Pub/Sub, Kafka"] --> S["Store<br/>S3, GCS, ADLS"]
    S --> P["Process<br/>Glue, Dataproc, Databricks (Spark)"]
    P --> W["Warehouse<br/>Redshift, BigQuery, Snowflake"]
    W --> V["Visualise<br/>Power BI, Looker, Tableau"]
```
- Example: a trading platform streams into Kinesis, stores in S3, processes with Glue, loads Redshift, shows latency metrics in Power BI

---

### 3. Cloud Types
| Type | Meaning | Key points | Example |
|---|---|---|---|
| **Public** | Third-party resources over the internet | Multi-tenant (guardrails keep your data private), pay-as-you-go, scales quickly | AWS, Azure, GCP |
| **Private** | Dedicated to one organisation, on-prem or hosted by a third party | Single-tenant, more control over security and compliance, costlier | RBI's banking private cloud |
| **Hybrid** | On-prem plus public cloud | Keep sensitive or regulated data in-house, run big analytics in the cloud | A private bank keeps KYC data on-prem and runs marketing models on AWS EMR |
| **Multi-cloud** | More than one public cloud | Avoid vendor lock-in, better disaster recovery, best service from each | S3 for storage, GCP for ML (cheaper GPUs), Azure for Microsoft integration |

- ★ Modern infrastructure is not one size fits all: pick the mix that balances scale, security and flexibility.
