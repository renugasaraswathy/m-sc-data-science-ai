---
title: "Lesson 7: RDDs, DataFrames, Transformations and Actions"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 4: Data Infrastructure and Spark Internals</span> → Lesson 7: RDDs, DataFrames, Transformations and Actions

---

# RDDs, DataFrames, Transformations and Actions

## Key Concepts

### 1. RDD and DataFrame

#### RDD (Resilient Distributed Dataset)
- Lowest-level Spark abstraction: data **distributed across nodes**
- **Immutable** (can't be changed once created); **fault tolerant** through **lineage** (RDD 4 was made from RDD 3, made from RDD 2; if RDD 3 is lost, recompute it from RDD 2, not from the start); **lazily evaluated**
- Think of RDDs as raw ingredients: flexible but you do a lot yourself

```python
rdd  = spark.sparkContext.parallelize([1, 2, 3, 4, 5])   # distribute a local list
rdd2 = rdd.map(lambda x: x * 2)                          # transformation
rdd2.collect()                                           # action → [2, 4, 6, 8, 10]
```

#### DataFrame
- A distributed collection organised into **named columns**, like a SQL table, built on RDDs but with **schema**
- Optimised by Spark's **Catalyst** query optimiser; works with SQL; easier and more readable. Like a ready-to-cook meal kit.

```python
df = spark.read.csv("file.csv", header=True, inferSchema=True)
df.select("name", "age").filter(df.age > 30).show()
```

| | RDD | DataFrame |
|---|---|---|
| Structure | Raw data, no schema | Columns with schema |
| Optimisation | Manual | Catalyst optimiser |
| Use when | Very low-level control, custom complex logic | Most ETL and analytics (the usual choice) |

---

### 2. Transformations and Actions

```mermaid
flowchart LR
    T1["Transformation 1"] --> T2["Transformation 2"] --> T3["Transformation 3"] --> A["ACTION<br/>triggers the whole plan"]
    A --> R["Result to driver<br/>or written to storage"]
```

- ★ **Transformations are lazy**: they only build a plan (the recipe) and return a new RDD / DataFrame. **Nothing runs until an action** is called (**lazy evaluation**). Then Spark executes all earlier steps and the action.
- **Actions** trigger execution and return results to the driver or write to storage (actually cooking and serving).

| Transformations (lazy) | What it does |
|---|---|
| `map` | Apply a function to every element |
| `filter` | Keep elements matching a condition (like SQL WHERE) |
| `flatMap` | Apply a function and flatten the results into one list |
| `groupByKey` | Group values by key (no aggregation) |
| `reduceByKey` | Group and aggregate values by key |
| `join` | Join two RDDs or DataFrames |
| `select` | Choose columns |
| `withColumn` | Add or change a column |

| Actions (run the plan) | What it does |
|---|---|
| `collect` | Return all data to the driver (careful with large data) |
| `count` | Number of elements |
| `take(n)`, `first` | First n / first element |
| `show` | Display DataFrame rows (20 by default) |
| `saveAsTextFile`, `write` | Save to storage (e.g. `df.write.parquet(path)`) |

- Added note: the demo called `parallelize` and `createDataFrame` "actions". They only create the RDD / DataFrame; the real actions in the demo are `collect`, `count` and `show`.

---

### 3. Demo: RDD and DataFrame operations

- Start with a **SparkSession / SparkContext** (the entry point; local mode in the demo)

**Even numbers, doubled**
```mermaid
flowchart LR
    A["[1..6]<br/>parallelize"] --> B["filter x % 2 == 0<br/>[2, 4, 6]"] --> C["map: square x<br/>[4, 16, 36]"] --> D["collect / count"]
```
- Added note: the narration says "x multiplied by 2" for the second step, but the printed result (4, 16, 36) is the **square** of each even number (x * x). `count` on that RDD returns 3.

**Word count with RDDs**
```mermaid
flowchart LR
    A["lines"] --> B["flatMap: split by space<br/>one RDD of words"] --> C["map: (word, 1)"] --> D["reduceByKey: a + b<br/>(PySpark, 2), (is, 2) ..."]
```
- `map` returns one output per input (an array of arrays for `split`); `flatMap` **flattens** into a single list of words.

**DataFrame operations**: `createDataFrame(data, schema)`, `printSchema()`, `select`, `filter(col("age") > 28)`, `withColumn("upper_name", upper("name"))`, `groupBy("dept").agg(avg("revenue"))`, `orderBy(desc(...))`, `dropDuplicates()`, `join(other, "department", "inner")` (also left, right, full).

**Word count with a DataFrame**: `toDF`, then `select(explode(split(...)))` turns an array into rows, then `groupBy("word").count()`.

---

### 4. PySpark hands-on (live class)

#### Setup
- Practice on **Lumen Labs** (Big Data Lab): a browser virtual desktop with PySpark, Kafka, Jupyter and VS Code ready (login with your BITS email; about 21 lab hours were allotted). Files persist between sessions. Start the PySpark shell, `spark.version` shows the version, `quit()` closes the session.
- To get `bookings.csv` into the lab: email it to yourself and download, or paste the (small) text into a new file in VS Code / nano and save on the desktop.
- Why Spark now? DuckDB is great on one machine; once data grows and spans a **cluster of nodes**, a **distributed** engine (Spark) is the fit. Tools serve different purposes: PostgreSQL for OLTP, DuckDB for local analytics, Spark for distributed processing.

#### The walkthrough
| Step | Code idea | Notes |
|---|---|---|
| Create a DataFrame from a list | `spark.createDataFrame(data, ["id","name","fare"])`, `df.show()` | |
| Inspect | `df.printSchema()`, `df.columns`, `df.describe().show()` | `columns` is a property (no parentheses); `printSchema()` is a method. `describe` gives count, mean, stddev, min, max for numbers. |
| Project | `df.select("rider_name")` | like SQL SELECT |
| Filter | `df.filter(col("fare") > 300)` | like WHERE; import `col` from `pyspark.sql.functions` |
| New column | `df.withColumn("platform_commission", col("fare") * 0.10)` | |
| Rename | `df.withColumnRenamed("old", "new")` | capital R |
| Read CSV | `spark.read.csv(path, header=True, inferSchema=True)` | `header=True` uses the first row as column names; `inferSchema=True` guesses types (e.g. booking_id long, name string) instead of reading everything as string |
| Aggregate | `bookings.agg(sum("fare").alias("total_fare"))` | `alias` renames the result column |
| Filter into a new DataFrame | `completed = bookings.filter(col("status") == "completed")` | |
| Group by | `completed.groupBy("driver_id").agg(sum("fare").alias("revenue"))` | revenue per driver |
| Sort | `.orderBy(desc("revenue"))` | `desc` gives high to low |
| Write Parquet | `bookings.write.parquet("/home/cloud/Desktop/bookings.parquet")` | PostgreSQL can't write Parquet (so CSV was used earlier); Spark can |

- ★ **DataFrames are immutable**: `df.withColumn(...)` or `df.withColumnRenamed(...)` do **not** change `df`; they return a new DataFrame. To keep the change, assign it: `df = df.withColumn(...)`. This is why the commission column vanished after the next `show()`.
- `col("fare")` is needed when you build a column expression (`col("fare") * 0.10`, comparisons). Aggregate functions such as `sum("fare")` accept a column name string directly.
- The Parquet output is not human-readable but DuckDB can query it directly.
- Next live session: Spark internals and architecture, and how data is stored inside Spark.
