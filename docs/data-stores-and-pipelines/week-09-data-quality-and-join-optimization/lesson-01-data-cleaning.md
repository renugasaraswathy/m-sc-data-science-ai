---
title: "Lesson 1: Data Cleaning"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 9: Data Quality and Join Optimization</span> → Lesson 1: Data Cleaning

---

# Data Cleaning

*Module overview: turn raw data into clean, reliable, scalable datasets. This week covers cleaning, efficient joins (broadcast, partitioning, skew), data quality checks and monitoring, and quality frameworks such as Great Expectations and Deequ.*

## Key Concepts

### 1. Why clean data
- Raw data is like **crude oil**: valuable only after refining. Cleaning is the refining step that keeps analytics and ML on high-quality fuel.
- ★ **Garbage in, garbage out.** Dirty data gives wrong dashboards, faulty ML models and bad decisions. IBM's often-quoted estimate: poor data quality costs the US economy about **$3.1 trillion a year**.
- Real examples: a missing GPS coordinate breaks ride matching; a duplicate payment inflates revenue; a bad sensor timestamp ruins time predictions.
- **Data cleaning** = detecting and correcting errors *before* data reaches analytics or ML: fix missing values, formats and inconsistencies, remove outliers, correct type mismatches, remove duplicates. Treat it as the **first checkpoint of every pipeline** (like quality inspection before shipping).

| Industry | Typical problem | Cleaning focus |
|---|---|---|
| E-commerce | Inconsistent customer data from many sources | Schema enforcement, missing values |
| Healthcare | Sensor data with missing or corrupt readings | Outlier detection, imputation |
| Finance | Huge transaction logs with duplicates | De-duplication, type normalisation |
| Logistics | GPS and timestamps in mixed formats | Timestamp parsing, validation, outlier removal |
| Ad tech | Clickstream with incomplete user IDs | Imputation, surrogate keys |

```mermaid
flowchart LR
    R["Raw data"] --> M["Missing values"] --> T["Types and formats"] --> D["Duplicates"] --> O["Outliers"] --> C["Clean data"]
```

---

### 2. Handling missing and null values
- Sources: streaming sensors drop values on network failure; batch ETL jobs insert incomplete rows. Example: a missing patient age fed into a diagnostic model could mean wrong treatment advice.

| Strategy | Meaning | Example |
|---|---|---|
| **Drop** the record | Only when the missing share is negligible | Remove 3 bad rows in 10 million |
| **Default substitution** | Fill a fixed placeholder | Missing country becomes `"Unknown"` |
| **Statistical imputation** | Fill with mean, median or mode | Median age |
| **Model-based imputation** | Predict the value with ML | Predict income from other fields |
| **Domain rules** | Business logic | Missing salary = median salary of the same department |

- Analogy: a puzzle with a missing piece: discard it, swap in a standard piece, or rebuild it from the surrounding picture.
- **PySpark example: impute salary with the department median** (approximate median over a window per department):

```python
from pyspark.sql import Window, functions as F

w = Window.partitionBy("department")
dept_median = F.expr("percentile_approx(salary, 0.5)").over(w)

df = df.withColumn(
    "salary",
    F.when(F.col("salary").isNull(), dept_median).otherwise(F.col("salary"))
)
```
- Worked example: department A salaries 40, 50, 60 and one null. The median of 40, 50, 60 is **50**, so the null becomes 50. (Median beats mean when a huge salary would drag the average up.)

---

### 3. Data type casting and schema enforcement
- Data arrives from APIs, flat files and databases in messy shapes: a price as a **string** instead of a number; dates as `2024-03-01` *and* `03-01-2024`; booleans as `yes`/`no` instead of `true`/`false`.
- ★ **Why it matters:** if `amount` is a string, sorting compares text, so `"1000" < "500"` (because `"1"` sorts before `"5"`): wrong results.
- Best practice:
    - Define an **explicit schema** in Spark instead of letting it infer one.
    - **Cast at ingestion** (for example `amount` to double).
    - Validate formats such as phone numbers and emails with **regex**.
- Analogy: airport luggage scan, only compliant data gets in.

```python
df = df.withColumn("amount", F.col("amount").cast("double"))
```

#### Duplicate removal in distributed data
- Duplicates come from **retries** in ingestion (a payment retried twice could record two charges).
- Remove them by **primary key or hash key**:

```python
df = df.dropDuplicates(["transaction_id"])
```
- Analogy: a cinema ticket checker: one ticket, one entry; one event, one record.

---

### 4. Outlier detection and removal
- **Outliers** are extreme values that do not fit the pattern: an age of 250, or a purchase logged as 999,999 because of an extra zero.
- They **skew averages and aggregates, mislead ML models, and can cause expensive joins and slow queries**. Analogy: one student scoring 1000 out of 100 breaks the whole grading curve.
- Method shown: set a **lower bound and upper bound**, keep only rows inside.

```python
clean = df.filter((F.col("amount") >= lower) & (F.col("amount") < upper))
```
- Added note: the bounds can be fixed business limits (age 0 to 120) or statistical. The common statistical rule is the **IQR rule**: lower = Q1 − 1.5 × IQR, upper = Q3 + 1.5 × IQR (used again in the [bank use case](lesson-05-retail-bank-use-case.md)). Worked example: Q1 = 20, Q3 = 60, IQR = 40, so the bounds are 20 − 60 = −40 and 60 + 60 = 120; an amount of 400 is removed.

### Summary
- Cleaning is mandatory: handle missing values with domain-specific imputation, remove outliers with scalable methods, enforce schema and casting at ingestion, de-duplicate. ★ **Data cleaning = quality assurance for pipelines.**
