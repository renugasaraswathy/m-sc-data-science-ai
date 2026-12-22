---
title: "Lesson 2: JDBC-Based Ingestion"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 7: Batch Data Ingestion</span> → Lesson 2: JDBC-Based Ingestion

---

# JDBC-Based Ingestion

```mermaid
flowchart LR
    DB["Relational database<br/>PostgreSQL, MySQL, Oracle, SQL Server"] -->|"JDBC driver"| SP["Spark DataFrame"] --> T["Transform: joins, aggregations"] --> L["Data lake<br/>CSV, Parquet"]
```

## Key Concepts

### 1. JDBC and why we use it
#### What is JDBC
- **JDBC (Java Database Connectivity)** is the standard Java API for connecting to relational databases. Spark runs on the JVM, so JDBC is the natural **bridge** between PySpark and a database.
- ★ Used for **batch** ingestion (pull a table in bulk), not streaming. Works with MySQL, PostgreSQL, Oracle, SQL Server and more.
- Analogy: a universal charging adapter; Spark plugs into any database without worrying about vendor differences.

#### Why use it
- **Direct connection**: no manual export of dumps into files.
- **Flexible**: pull a full table or only a subset with a SQL query.
- **Same DataFrame API** as file-based ingestion afterwards.
- **Automation**: fewer errors than manual CSV/JSON exports.
- Example: an e-commerce app on MySQL; Spark reads the orders and customers tables directly for analytics.

---

### 2. Syntax and options
```python
df = (spark.read.format("jdbc")
      .option("url", "jdbc:mysql://localhost:3306/sales")
      .option("dbtable", "schema.orders")
      .option("user", "db_user")
      .option("password", "db_password")
      .option("driver", "com.mysql.cj.jdbc.Driver")
      .load())
```

| Option | Meaning |
|---|---|
| `url` | Connection string: database type, **host, port, database name** |
| `dbtable` | A `schema.table` name **or a SQL subquery in parentheses** (e.g. `(SELECT ... ) t`) to fetch only part of a table |
| `user`, `password` | Credentials for authentication |
| `driver` | Database-specific driver class (PostgreSQL: `org.postgresql.Driver`, MySQL: `com.mysql.cj.jdbc.Driver`) |
| `.load()` | Runs the read and returns a DataFrame |

- ★ The **driver JAR must be on Spark's classpath** and must match the database (Oracle needs the Oracle driver).
- Added note: the transcript says "arg.postgreSQL.driver"; the correct PostgreSQL class is `org.postgresql.Driver`.

---

### 3. Demo: PostgreSQL ride-booking data into the lake
- Database `writebookingdb` has two tables: **drivers** (driver_id, name, phone; **101** rows) and **bookings** (booking_id, rider_id, driver_id, pickup time, drop-off time, status, fare; **1,002** rows).
- Added note: the narration says "100002" once and "1002" later. The count output in the demo shows **1,002**, so that is the figure used here.

```python
jdbc_url = "jdbc:postgresql://<host>:<port>/writebookingdb"
props = {"user": "...", "password": "...", "driver": "org.postgresql.Driver"}

drivers_df  = spark.read.jdbc(jdbc_url, "drivers",  properties=props)
bookings_df = spark.read.jdbc(jdbc_url, "bookings", properties=props)
drivers_df.show(5)
```
- Reading by table name pulls the **full dump**. To get only some rows or columns, pass a SQL query instead of the table name.

#### Reconciliation
```python
drivers_df.count()    # 101  -> matches the source table
bookings_df.count()   # 1002 -> matches the source table
```
- ★ **Reconcile counts** after ingesting: source row count must equal the DataFrame count, so nothing was lost.

#### Join and write back
```python
joined = bookings_df.join(drivers_df, "driver_id")
(joined.write.mode("overwrite").option("header", "true").csv(out_path))
```

| Write mode | Behaviour |
|---|---|
| `overwrite` | Replaces whatever already exists at the location |
| `append` | Adds new files next to the existing ones |

- ★ **Security**: the demo hard-codes the username and password only for teaching. In production, use **encrypted secrets** (a secrets manager), never plain text in code.
