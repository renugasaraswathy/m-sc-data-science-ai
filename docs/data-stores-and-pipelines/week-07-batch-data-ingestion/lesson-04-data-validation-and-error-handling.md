---
title: "Lesson 4: Data Validation and Error Handling"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 7: Batch Data Ingestion</span> → Lesson 4: Data Validation and Error Handling

---

# Data Validation and Error Handling

★ **Bad data = bad decisions.** Without validation, dashboards go wrong, ML models fail and business calls are made on faulty numbers.

## Key Concepts

### 1. Common validation rules
#### Four quality dimensions
| Dimension | Question | Example |
|---|---|---|
| **Accuracy** | Is the data correct? | Does the transaction amount make sense? |
| **Completeness** | Are required fields filled? | Missing customer IDs break joins |
| **Consistency** | Does it follow the expected format and type? | A date field always holds a valid date |
| **Integrity** | Do relationships hold? | Every order maps to a valid customer |

#### Six common rules
```python
from pyspark.sql import functions as F

# 1. Null check: required fields populated
df.filter(F.col("email").isNull())

# 2. Data type validation: enforce the schema
df = df.withColumn("amount", F.col("amount").cast("double"))

# 3. Value range: reject impossible values
df.filter((F.col("age") < 0) | (F.col("age") > 120))     # age 999 is invalid

# 4. Uniqueness: find duplicate keys
df.groupBy("transaction_id").count().filter("count > 1")

# 5. Regex / pattern: emails, phones, dates
df.filter(~F.col("email").rlike(r"^[^@\s]+@[^@\s]+\.[A-Za-z]{2,}$"))

# 6. Referential integrity: every foreign key exists in the parent table
orders.join(customers, "customer_id", "left_anti")        # orders with no valid customer
```

| Rule | Prevents |
|---|---|
| Null check | Broken joins, missing data |
| Type validation | Transformation failures |
| Range check | Corrupted or absurd values |
| Uniqueness | Duplicates (two rows with one transaction ID = double billing) |
| Regex | Invalid emails, phone numbers (e.g. not 10 digits), dates |
| Referential integrity | Orphan records |

- Analogy: **airport security**: passport = schema, baggage scan = values, ID check = uniqueness. Only valid data boards the flight downstream.

---

### 2. Error-handling techniques
```mermaid
flowchart TD
    A["Bad record found"] --> B{"Is bad data acceptable?"}
    B -->|"No: critical, e.g. financial reports"| C["Fail fast: stop the job"]
    B -->|"Yes, but keep it for review"| D["Reject and log, or send to a dead letter queue"]
    E["Temporary problem: timeout, rate limit"] --> F["Retry"]
    G["Any failure"] --> H["Monitor and alert"]
```

| Technique | What it does | Example |
|---|---|---|
| **Fail fast** | Stops the job at the first invalid record | `spark.read.option("mode", "FAILFAST").csv("data.csv")`; use for financial reporting |
| **Reject with logging** | Moves bad records to an error bucket, processes the rest | Record 90 of 100 is bad: 99 load, 1 is logged for review |
| **Dead letter queue (DLQ)** | Routes failed items to a separate queue or file | Kafka topic `dlq_orders`; used in Kafka, Spark, Airflow |
| **try / except** | Catches API or DB connection errors so jobs don't fail silently | Handle an exception and raise or log it |
| **Retry** | Re-attempts calls that failed for temporary reasons | Network timeout, rate limit, stock API under load |
| **Monitoring and alerts** | Notifies you of failures | See below |

```python
valid   = df.withColumn("amount", F.col("amount").cast("double")).filter(F.col("amount").isNotNull())
invalid = df.withColumn("amount", F.col("amount").cast("double")).filter(F.col("amount").isNull())
invalid.write.mode("append").parquet(error_bucket)     # preserved for investigation
```

#### Monitoring tools
| Tool | Role |
|---|---|
| **Great Expectations** | Open-source validation framework; alerts on failed checks |
| **Airflow** | Built-in task failure alerts and retries |
| **Datadog / Prometheus** | Metrics monitoring |
| **CloudWatch (AWS) / Stackdriver (GCP)** | Cloud logging and monitoring |

- Added note: Google's Stackdriver is now part of **Google Cloud Operations** (Cloud Monitoring and Cloud Logging).
- Analogy: driving safely: **seatbelt = fail fast**, **airbag = logging bad data**, warning lights = monitoring.

### Summary
- Validate for accuracy, completeness, consistency, integrity using null, type, range, uniqueness, regex and referential checks. Handle errors with fail fast, reject-and-log, DLQs, retries and monitoring so pipelines stay robust and bad data never reaches analytics or ML.

---

### Live class: multi-source ingest, validate and quarantine (products)
*Covered in the live class (Week 9). It combines [file-based](lesson-01-file-based-ingestion.md) and [JDBC](lesson-02-jdbc-based-ingestion.md) ingestion with the validation and reject-and-log ideas above. The session was not finished (see the end); the quarantine step continues next session.*

#### Why several sources in one pipeline
- Real pipelines pull from different places: a **product catalogue** as CSV, **API data** as JSON, **inventory** from a database. Combine them into one data set first, then pass that to silver for processing and gold for analytics.

```mermaid
flowchart LR
    C["products.csv<br/>30 rows"] --> U["Union by name<br/>+ source_system column"]
    J["products.json<br/>12 rows"] --> U
    P["PostgreSQL products<br/>via JDBC"] -.-> U
    U --> T["Cast types<br/>price_value, stock_value"]
    T --> V{"Valid?"}
    V -->|yes| OK["processed/"]
    V -->|no| Q["quarantine/"]
```

- Folder layout at the start: `data/` with `products.csv`, `products.json` and a SQL script (5 rows to insert into PostgreSQL), plus two empty folders: `processed/` and `quarantine/`. PySpark was started with `--master local[*]` and the **PostgreSQL JDBC package**.

#### Read everything as strings first
- Imports: `pyspark.sql.functions as F`, `StructType`, `StructField`, `StringType`, plus `logging`, `json` and `urllib.request` (for a possible REST step).
- Define a **raw schema**: five columns (`product_id`, `product_name`, `category`, `price`, `stock`), **all `StringType`**. Reason: some values were deliberately set to `NA`; reading everything as text means bad values do not break the read, and they are cast and checked afterwards.

```python
csv_df  = spark.read.schema(raw_schema).option("mode", "PERMISSIVE").option("header", True).csv(csv_path)
json_df = spark.read.schema(raw_schema).option("mode", "PERMISSIVE").json(json_path)
```
- `.schema(...)` is used instead of `inferSchema` because the schema is supplied. `PERMISSIVE` keeps rows with problems instead of failing. Counts: **30** CSV rows, **12** JSON rows.
- Add a `source_system` column to each (`"csv"` / `"json"`) with `withColumn`, which builds a **new data frame** and leaves the original files untouched. Then `unionByName` gives **42 rows**; `groupBy("source_system").count()` shows 30 and 12.

#### Cast, then validate
- Create **new** columns instead of overwriting: `price_value = price.cast("double")`, `stock_value = stock.cast("int")`. `NA` becomes **null**; negative numbers such as -5 and -2 stay as numbers, so they need a **range check**.
- Validity rule used: a record is **invalid** if `price_value` is null or `<= 0`; everything else is valid. Also add a **duplicate count** column to spot repeated records.
- ★ **Only validate the categories you are told to.** In the assignment the categories are given, so keep them in a list and apply the rules to those only.
- Split into two data frames, `valid_products` and `invalid_products`, then write valid records to `processed/` and invalid ones to `quarantine/` (the reject-and-log technique above, with a folder as the "error bucket").

#### What went wrong in the session (useful debugging notes)
- The first attempt failed because the filter was written against a data frame that did not have the needed columns (`category`, the validation-error column, the `price_value` column). ★ Apply the rule to the **typed** data frame that actually contains `price_value`, and keep one consistent data frame name through the chain.
- A tip from a learner: write the whole filter expression as a **SQL string** (`"price_value > 0"`) or use `F.col("price_value") > 0`; mixing the two styles causes errors.
- `select` returns a new data frame; if you do not assign it to a variable, nothing is saved.
- **JDBC part not finished:** a `products` table with the same five columns was created and filled in the `e-commerce` database, but the Spark JDBC read failed with an **authentication / permission error** after the password was changed. It is left for the next session.
- The cause was found in the next session (see below): PostgreSQL's authentication method, not the Spark code.

#### Finished in the next live session (Week 10)
**1. Valid and invalid records, with the reason**
- The first filter only checked `price`. The fixed rule checks **every column** on the typed data frame:

| Column | Valid when |
|---|---|
| `product_id`, `product_name` | not null and not blank after trimming |
| `category` | in the **allowed categories** list |
| `price_value` | greater than 0 |
| `duplicate_count` | equal to 1 |

- ★ **Add a `validation_error` column** (a `when(...).when(...).otherwise("valid")` chain, one message per rule, e.g. "product_id missing"). Then `invalid = df.filter(validation_error != "valid")`; no need to repeat every rule in reverse. In production, many people work on one pipeline, and a reviewer can read the reason at once, and can move a wrongly quarantined record back to processed.

**2. Quarantine and processed as Parquet**
```python
invalid.write.mode("overwrite").parquet(quarantine_path)     # quarantine/products
clean.write.mode("overwrite").parquet(processed_path)        # processed/products
quarantine_df = spark.read.parquet(quarantine_path)          # read it back
```
- Result: of **42** records, **30 valid** (schema: strings for ids, name, category and source; `price` double; `stock` int) and **12 invalid**, matching 30 + 12 = 42. This is the pattern the assignment needs: **invalid records to quarantine, clean records to processed**.

```mermaid
flowchart LR
    S["CSV + JSON + DB + REST API"] --> U["Combine and cast"] --> R["Apply rules<br/>validation_error column"]
    R -->|"valid: 30"| P["processed/products (Parquet)"]
    R -->|"invalid: 12"| Q["quarantine/products (Parquet)"]
```

**3. The JDBC error, fixed**
- Connection pieces: `jdbc:postgresql://localhost:5432/ecommerce` (database type, host, port, database); `format("jdbc")` with options `url`, `dbtable` (`products`), `user`, `password` and `driver` (`org.postgresql.Driver`), then `.load()`. The 5 rows inserted earlier came back.
- ★ **Cause of the earlier failure:** PostgreSQL's host-based authentication file (`pg_hba.conf`, in the PostgreSQL data folder) used a method that does **not accept passwords** (`ident`; many installs use `peer` for local sockets). Fix: change the method to a password-based one (**`md5`**; newer installs use `scram-sha-256`), save and restart or reload PostgreSQL. If you hit the same error in your own environment, check this file first.
- Added note: the live class called it the "indent" method; the correct name is `ident`.
- Four sources now seen in one pipeline: **CSV**, **JSON**, **database via JDBC**, **REST API**.

**4. REST API as a source (currency conversion)**
- Use the `requests` library to call an exchange-rate API for the latest **USD to INR** rate and convert the USD prices, instead of hard-coding a rate that changes. This is the API-ingestion pattern from [Calling REST APIs](lesson-03-calling-rest-apis.md).

**Assignment guidance**
- You do **not** have to use the lab: any environment works if the deliverables run and show output. Submit the **code (zip), screenshots, documentation** and a **README** for anything the evaluators should know.
- JDBC is not needed for the assignment; **quarantining invalid records and writing clean records to processed is**.

#### Coming next and exam notes
- Next session: **Kafka** (producer, broker, topics, partitions, consumer), then streaming, continuing the same example. See [Event-Driven Pipelines](../week-06-standard-data-pipeline-architecture/lesson-04-event-driven-pipelines.md).
- The assignment carries **20%** of the grade and uses only what was taught in the labs and live sessions: **start early**, so doubts can be asked while sessions are running.
- Exam: coding questions are unlikely; if there is one, it is at the difficult level and asks you to **find the missing line or function** in incomplete code.
