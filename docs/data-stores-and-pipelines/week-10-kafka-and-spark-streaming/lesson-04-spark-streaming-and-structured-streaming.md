---
title: "Lesson 4: Spark Streaming and Structured Streaming"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 10: Kafka and Spark Streaming</span> → Lesson 4: Spark Streaming and Structured Streaming

---

# Spark Streaming and Structured Streaming

## Key Concepts

### 1. Spark Streaming (the older DStream model)
#### What it is
- Spark Streaming is Spark's real-time extension that processes **live streams in the same way as batch data**. Analogy: instead of waiting for all ingredients, the chef cooks while they arrive one small tray at a time.

#### Micro-batching and DStreams
- **Micro-batch model**: live data is split into small time intervals (1 s, 5 s); **each batch becomes a Spark job**. Example: 2-second batches mean a job every 2 seconds on that slice.
- A **DStream** is a continuous stream, internally **a sequence of RDDs, one RDD per batch** (like frames of a video).

```mermaid
flowchart LR
    S["Live data"] --> B1["Batch 1<br/>RDD"]
    S --> B2["Batch 2<br/>RDD"]
    S --> B3["Batch 3<br/>RDD"]
    B1 --> J["Spark job<br/>per batch"]
    B2 --> J
    B3 --> J
```

#### Word count with DStreams
```python
ssc = StreamingContext(sc, 5)                       # 5-second batch interval
lines = ssc.socketTextStream("localhost", 9999)     # TCP socket text stream
words = lines.flatMap(lambda l: l.split(" "))       # one line -> many words
pairs = words.map(lambda w: (w, 1))                 # (word, 1)
counts = pairs.reduceByKey(lambda a, b: a + b)      # sum per word, per batch
counts.pprint()
ssc.start(); ssc.awaitTermination()
```
- Worked example for the input `hello spark hello`:

| Step | Result |
|---|---|
| `flatMap` | `hello`, `spark`, `hello` (3 words) |
| `map` | `(hello,1)`, `(spark,1)`, `(hello,1)` |
| `reduceByKey` | `(hello,2)`, `(spark,1)` (1 + 1 for `hello`) |

#### Limitations
| Limitation | Meaning |
|---|---|
| Micro-batch latency | Always some delay; not for ultra-low latency like fraud detection (a bus that leaves every 5 minutes) |
| Receiver complexity | Old Kafka and Flume receivers risk data loss unless **write-ahead logs** are configured |
| DStream API | Built on RDDs: no schema, no SQL, hard serialisation and joins |
| Exactly-once is hard | Some sinks create duplicates; only the direct Kafka stream gave stronger guarantees |
| Checkpoint dependency | Needs checkpoints for state; lose the directory and you restart from scratch (a game with no auto-save) |
| Operations | Hard to tune batch interval vs processing time; if processing is slower than the interval, work piles up (conveyor belt faster than the workers) |

---

### 2. Structured Streaming
#### What it is
- A **next-generation streaming engine built on Spark SQL** (Spark 2.x onward). It **replaces DStreams** and uses **DataFrames and Datasets** instead of RDDs. It offers **exactly-once** guarantees with near real-time latency. Analogy: Spark Streaming is a flip phone, Structured Streaming the smartphone.

#### Key ideas
| Idea | Meaning |
|---|---|
| **Batch and streaming unified** | Same SQL or DataFrame code for both: `SELECT COUNT(*) FROM orders` works on a static CSV (batch) or a Kafka topic (stream) |
| **Stream as an unbounded table** | Each new event is a **new row** in a table that keeps growing (each IoT reading is a row in a sensor table) |
| **Sources** | Kafka, files (HDFS, S3, local), sockets |
| **Sinks** | Console, file system, another Kafka topic, a database |

```mermaid
flowchart LR
    SRC["Source: Kafka, files, socket"] --> DF["Streaming DataFrame<br/>growing table"] --> TR["Transform: select, filter,<br/>group, window, join"] --> SNK["Sink: console, files,<br/>Kafka, database"]
```

#### Output modes
| Mode | Writes |
|---|---|
| **append** | Only **new rows** |
| **complete** | The **entire result** every time |
| **update** | Only the **rows that changed** |

#### Triggers (when to process)
| Trigger | Behaviour | Example |
|---|---|---|
| `processingTime = "10 seconds"` | A micro-batch every interval | Dashboard: every 30 s |
| `once` | Run once over what is available, then stop (like batch) | One-off catch-up |
| `continuous = "1 second"` | Near real time, under a second | Fraud detection |

#### Watermarks and windows
- **Watermark**: events can arrive late (network delay). A watermark tells Spark **how long to wait for late data** (for example 10 minutes) and to **drop very late events**.
- **Windowed aggregation** groups events by time:

| Window | Shape | Analogy |
|---|---|---|
| **Tumbling** | Fixed, **non-overlapping** intervals | School periods 9-10, 10-11 |
| **Sliding** | **Overlapping** intervals | Overlapping shifts |
| **Session** | Based on **activity sessions** | One Netflix watch session per user |

- Example: count website clicks per 10-minute window.

#### Stream joins
- **Stream with static data**: enrich orders with a customer table (customer names).
- **Stream with stream** (with watermarks): order stream joined with payment stream to find mismatched orders.

#### Fault tolerance
- **Checkpointing** saves **offsets and state** to storage such as HDFS or S3; **write-ahead logs** record events before processing. With exactly-once sinks (Kafka, Delta Lake) a crash resumes where it stopped (a game with auto-save).

### 3. Worked examples
#### Real-time word count (running totals)
```python
lines = spark.readStream.format("socket").option("host", "localhost").option("port", 9999).load()
words = lines.select(F.explode(F.split("value", " ")).alias("word"))
counts = words.groupBy("word").count()
counts.writeStream.outputMode("complete").format("console").start().awaitTermination()
```
- Each line is a row; `split` + `explode` turns it into one row per word; `groupBy().count()` keeps a **running count across batches**.

| Batch | Input | Output table (complete mode) |
|---|---|---|
| 1 | `hello world` | hello 1, world 1 |
| 2 | `hello spark` | hello **2**, world 1, spark 1 |

- Output mode `complete` prints the full table every update; `append` or `update` would show only new or changed rows.
- Added note: the transcript says "explore" for `explode` and "votes" for the words column; and `awaitTermination` appears as "avoid termination".

#### Kafka transactions: total spent per customer
```mermaid
flowchart LR
    K["Kafka topic transaction<br/>key, value binary"] --> C["CAST value to string"] --> J["from_json with schema:<br/>customer_id, amount, timestamp"] --> G["groupBy customer_id, sum amount"] --> O["Running totals"]
```
- Messages arrive as **binary key and value** (plus topic, offset, timestamp): cast `value` to string, parse JSON with a **predefined schema**, then group by customer and sum.
- Worked totals: C101 sends 250, C102 sends 100, then C101 sends 150, so the running result is **C101 = 250 + 150 = 400** and **C102 = 100**.
- Added note: the transcript says "C10" once; it means C102.

### Comparison
| | Spark Streaming (DStreams) | Structured Streaming |
|---|---|---|
| Abstraction | RDDs | DataFrames and Datasets (SQL) |
| Model | Micro-batches | Micro-batch, or continuous trigger |
| Schema and SQL | None | Yes |
| Late data, windows | Manual | Watermarks, window functions |
| Exactly-once | Difficult | Supported with checkpointing and suitable sinks |
| Batch and stream code | Different | **Same** |

★ Takeaway: Structured Streaming unifies batch and streaming, is easier to build with, and powers fraud detection, dashboards, IoT monitoring and financial analytics.
