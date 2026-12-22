---
title: "Lesson 5: Retail Bank Use Case"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 9: Data Quality and Join Optimization</span> → Lesson 5: Retail Bank Use Case

---

# Retail Bank Use Case

*An end-to-end daily pipeline that ties the week together: cleaning, optimised joins, skew handling, partitioning, data quality and quarantine, all on the Medallion layers.*

## Key Concepts

### The problem and the data
- A retail bank needs a **daily pipeline** that ingests five datasets, cleans and standardises them, joins them efficiently, enforces data quality, quarantines bad records, and builds a **gold fact table** for analytics and risk scoring.

| Dataset | Size | Role |
|---|---|---|
| Customers | Small | Dimension |
| Accounts | Small to medium | Dimension |
| **Transactions** | **Large**, daily incremental | **Fact** |
| KYC (know your customer) | Tiny | Dimension: document ID and a sanction or review flag |
| Branch reference | Small | Reference |

```mermaid
flowchart LR
    S["Config: Spark session,<br/>AQE on, 200 shuffle partitions"] --> B["Bronze: read 5 CSVs<br/>with defined schemas"]
    B --> SV["Silver: cast, standardise, nulls,<br/>outliers, normalise"]
    SV --> J["Joins: broadcast small tables,<br/>salt or AQE for skew,<br/>partition by date"]
    J --> DQ["Data quality rules"]
    DQ -->|good| G["Gold: fact table<br/>KPIs, risk scoring"]
    DQ -->|bad| Q["Quarantine"]
```

### Step 1: Configuration
- Create the Spark session, **enable Adaptive Query Execution** (handles small to medium skew automatically) and set **shuffle partitions** (200, which is also the default).
- Added note: balance the partition count. Too many means overhead from tiny tasks; too few means huge tasks.

### Step 2: Bronze, ingestion
- Define a **schema for each source** (for example customers: customer ID, first and last name, email, phone, KYC status, created date) and read the CSVs with `spark.read.schema(schema).csv(...)`: **no schema inference**.

### Step 3: Silver, cleaning and transformation
| Task | What the pipeline does |
|---|---|
| Type casting | Balances to `decimal(18,2)`; amounts to numbers |
| Boolean normalisation | Messy values (`true`, `TRUE`, `1`) become one true/false |
| Missing values | Keep only rows where transaction ID, account ID and transaction timestamp are **not null**; `fillna("unknown")` for merchant category and channel |
| Outliers | **IQR rule** removes extreme anomalies so metrics stay stable |
| Normalisation | **Z-score** for ML features or anomaly detection: z = (x − mean) / standard deviation |
| Text standardisation | Emails to lower case; phone numbers kept only if digits |

- Worked z-score: mean 100, standard deviation 20, value 140: z = (140 − 100) / 20 = **2.0**.
- Added note: the transcript says "G score"; it means **Z-score**.

### Step 4: Joins and optimisation
- **Small tables** (KYC, branches, accounts) are **broadcast**: automatic when tiny, or `broadcast(df)` manually.
- **Skew**: apply **salting** manually, or let **AQE** handle small to medium skew.
- **Partition the output by date**: gives **partition pruning**, so a query for one date reads only that date's folder.
- Joins used: transactions **inner join** accounts, then a **broadcast join** with small dimensions. Lesson: see [Joins, Partitioning and Skew](lesson-02-joins-partitioning-and-skew.md).

### Step 5: Data quality, custom rules
- Example rules: **amount not negative** (greater than zero); transaction type in **debit, credit, fee, interest**; currency in **USD, EUR, GBP, INR**; account status is **active or frozen**.
- Each row either passes or fails; split into **good** and **bad** DataFrames. **Good goes to gold, bad goes to quarantine.**
- **Monitoring metrics**: validated count, good count, bad count, and the **DQ pass rate** = good / validated. Example: 9,800 good out of 10,000 validated = **98%**, 200 quarantined.
- Added note: the transcript wrote "UUR" for **EUR**.

### Step 6: Great Expectations instead of custom code
- The same rules as short declarative expectations: `amount` between **0 and 1,000,000**; email matching a **regex**. GE gives rich validation output too. Install the package in the environment first. See [Data Quality Checks and Metrics](lesson-03-data-quality-checks-and-metrics.md).

### Output
- After loading, derive KPIs on the target table. The sample gold output is **per customer per date**: transaction count, debit total, credit total, average and maximum amount, online transaction count, home region, and KYC status.
- ★ The same pattern (consume many sources, clean, validate, enrich, load a target table) is how banks and most industries run daily pipelines.
