---
title: "Lesson 2: Joins, Partitioning and Skew"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 9: Data Quality and Join Optimization</span> → Lesson 2: Joins, Partitioning and Skew

---

# Joins, Partitioning and Skew

*Joins are everywhere in big data pipelines (sales with products, logs with users), and they are also among the most expensive Spark operations.*

## Key Concepts

### 1. Join types in Spark
Running example: `sales(product_id, amount)` has rows (1, 100), (2, 200), (3, 300). `products(product_id, name)` has (1, laptop), (2, phone).

| Join | Returns | Result on the example |
|---|---|---|
| **Inner** | Only rows whose key is in **both** (Venn intersection) | Products 1 and 2 |
| **Left outer** | All left rows plus matches from the right; no match gives null | 1, 2, and 3 with name = null |
| **Right outer** | All right rows plus matches from the left | Products 1 and 2 with their amounts |
| **Full outer** | All rows from both sides, nulls where no match | With `products_extra` (ids 1, 2, 4): ids 1, 2, 3 (name null), 4 (amount null) |
| **Left semi** | Left rows whose key **exists** in the right, **left columns only** | Sales for products 1 and 2 |
| **Left anti** | Left rows whose key has **no match** in the right | Product 3 only |
| **Cross** | Cartesian product, every row with every row | Colours (red, green) × sizes (S, M, L) = **6** rows |

- Use cases: inner = keep valid references only; left = list all transactions even if a product was removed; right = list all known products even with no sales; full outer = reconcile two datasets; ★ **left anti = find bad records** (transactions with invalid product IDs, a data quality check); semi = filter by existence without pulling extra columns.
- Cross join is rare in production: scenario modelling or building a parameter grid. Its syntax is `df1.crossJoin(df2)`.

```python
sales.join(products, "product_id", "inner")
sales.join(products, "product_id", "left")
sales.join(products, "product_id", "left_anti")
```

---

### 2. Broadcast join
- ★ Spark **sends a copy of the small table to every executor**, so the big table is **not shuffled**. Analogy: instead of moving a huge crowd to one counter, set up a copy of the counter at every location.
- Example: 10 GB `sales` joined with 5 MB `products`: instead of shuffling 10 GB, Spark broadcasts 5 MB to all nodes.

```mermaid
flowchart LR
    subgraph N1["Executor 1"]
        S1["sales partition"] --- P1["copy of products"]
    end
    subgraph N2["Executor 2"]
        S2["sales partition"] --- P2["copy of products"]
    end
```

| | Automatic | Manual |
|---|---|---|
| How | Spark broadcasts any table smaller than the **threshold** (default **10 MB**, `spark.sql.autoBroadcastJoinThreshold`) | `from pyspark.sql.functions import broadcast`, then `big.join(broadcast(small), "key")` |
| When | Small dimension tables | You know a table will fit in memory even above the threshold |

- Best for **dimension tables, static reference data, lookup tables**.

---

### 3. Partitioning for scalable joins
- To join, rows with the same key must be on the **same executor**. If not, Spark **shuffles** data across the cluster: network plus disk I/O, can turn minutes into hours and cause out-of-memory errors.
- Fix: **co-locate matching keys** with fewer shuffles.

| | `repartition` | `coalesce` |
|---|---|---|
| Number of partitions | Can increase or decrease | Can only **decrease** |
| Shuffle | **Full shuffle** (unless already partitioned on that column) | **No full shuffle**: merges neighbouring partitions |
| Partition size | Balanced | May be uneven |
| Cost | Expensive | Cheap |
| Use for | Before big joins and aggregations; spread data evenly by a key column | Before writing: fewer, bigger files |
| Joins? | Yes | Mostly not suitable |

```python
# Without repartitioning, Spark shuffles both sides on its own
sales.join(users, "user_id")

# Align both sides on the key first
sales_p = sales.repartition("user_id")
users_p = users.repartition("user_id")
sales_p.join(users_p, "user_id")        # same user_id lands in the same partition

# Small-files fix before writing
df.coalesce(50).write.parquet(path)     # 500 tiny files become 50 bigger ones
```
- ★ Key takeaway: **repartition aligns data before joins; coalesce mainly reduces output files.**

---

### 4. Skew handling in joins
- **Data skew**: a few keys have far more rows than others, so one partition gets most of the work. Example: `user_id = 9999` is **80% of the rows**. In a regular join that one partition becomes huge, one executor does almost everything, memory pressure rises, and the job is slow or fails (**Spark must wait for the slowest task**).
- Common skew patterns: keys that are **null, "unknown", 0 or "other"**, and popular keys (one celebrity user producing millions of rows).

```mermaid
flowchart TB
    A["Skewed join?"] --> B{"One side small?"}
    B -->|Yes| C["Broadcast join"]
    B -->|No| D{"Spark 3 with AQE?"}
    D -->|Yes, mild skew| E["AQE skew join splits big partitions"]
    D -->|Severe or manual| F["Salting"]
```

#### Technique 1: Broadcast the small side
- If one table is small (roughly under 10-20 MB, fits in memory), broadcast it: no shuffle of the big table, so skew cannot pile up on one partition.

#### Technique 2: Salting
- When one key is too frequent, **add a random suffix to the skewed key only**, spreading it over several partitions, and **replicate the matching rows on the small side** for every salt value.

```python
N = 10
# Step 1: salt the big (skewed) side, only for the hot key
logs = logs.withColumn(
    "salted_user_id",
    F.when(F.col("user_id") == 9999,
           F.col("user_id") + F.floor(F.rand() * N))      # 9999 ... 10008
     .otherwise(F.col("user_id"))
)
# Step 2: duplicate the hot key's row on the small side across all salts
users = users.withColumn(
    "salted_user_id",
    F.when(F.col("user_id") == 9999,
           F.explode(F.array([F.lit(9999 + i) for i in range(N)])))
     .otherwise(F.col("user_id"))
)
# Step 3: join on the salted key
logs.join(users, "salted_user_id")
```
- Result: key 9999 is now **10 keys**, so its rows spread over **10 partitions**; the small side has 10 copies of the hot user, so every salted key still finds a match.
- Added note: `floor(rand() * 10)` gives 0 to 9, so the salted keys are 9999 to **10008** (the transcript wrote "1008"). Non-skewed keys stay unchanged.

#### Technique 3: Adaptive Query Execution (Spark 3.0+)
- With **AQE enabled** (`spark.sql.adaptive.enabled=true`), Spark detects skewed keys at run time and **splits a skewed partition into smaller tasks**: no manual salting.
- Added note: the live course says to give Spark a "skew hint" on the column. In open-source Spark the skew handling is automatic once AQE and its skew-join setting are on; the `SKEW` hint syntax is specific to some platforms (for example Databricks). Check your platform.

| Technique | Best when |
|---|---|
| Broadcast | One side is small |
| Salting | One very hot key, manual control needed |
| AQE skew join | Small to medium skew, Spark 3.0+ |

### Summary
- Joins are costly because of shuffles. Choose the join type for the question, **broadcast small tables, align big ones with `repartition`, `coalesce` before writing, and treat skew with broadcast, salting or AQE.**
