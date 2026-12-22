---
title: "Lesson 1: Kafka Introduction and Fundamentals"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 10: Kafka and Spark Streaming</span> → Lesson 1: Kafka Introduction and Fundamentals

---

# Kafka Introduction and Fundamentals

*Week 10 is about **streaming ingestion**: data is produced continuously (apps, sensors, websites, financial systems), so businesses process it as it arrives. The module goes Kafka (concepts, architecture, producers and consumers) → Spark Streaming and Structured Streaming → a real-time stock market use case.*

```mermaid
flowchart LR
    K["Kafka<br/>architecture and concepts"] --> PC["Producers and consumers"] --> S["Spark Streaming and<br/>Structured Streaming"] --> U["Stock market<br/>use case"]
```

## Key Concepts

### 1. What Kafka is and why we use it
#### What is Kafka
- **Apache Kafka is a distributed event streaming platform.** You can **publish** (write) events, **subscribe** to (read) events, **store** them reliably and **process** them in real time.
- Built at **LinkedIn** to solve their event-streaming problems; now an Apache project.
- Analogy: Kafka is the **nervous system** of an organisation, carrying signals instantly between systems.

#### The problem: a spider web of integrations
- One source and one target is easy (for example Spark reading from PostgreSQL in batch). Real companies have many sources (accounts, billing, CRM, website, mobile app, IoT) and many targets, each with its own rules.
- Connecting every source directly to every target needs custom code for each link, and the complexity grows very fast: **fragile, hard-to-maintain pipelines**.

```mermaid
flowchart LR
    subgraph Before["Direct integrations: a mesh"]
        A1["Source 1"] --- T1["Target 1"]
        A1 --- T2["Target 2"]
        A2["Source 2"] --- T1
        A2 --- T2
    end
    subgraph After["With Kafka: hub and spoke"]
        B1["Source 1"] --> H["Kafka"]
        B2["Source 2"] --> H
        H --> C1["Target 1"]
        H --> C2["Target 2"]
    end
```

- ★ Kafka is the **central data integration layer**. Producers (sources) publish to it; consumers (targets) subscribe from it. Two gains:
    - **Decoupling**: sources do not know who consumes; consumers do not care who produces.
    - **Scalability and flexibility**: add new producers or consumers without rewriting existing integrations.

---

### 2. Kafka fundamentals: producers and consumers
#### Producer
- A **producer** is any application or process that **writes data into Kafka topics**. It picks the topic; Kafka stores the message in one of the topic's **partitions**. Examples: the Uber app sends a *ride started* event to a `rides` topic; a banking app sends *transaction completed* to `payments`.
- Analogy: a newspaper publisher (messages = newspapers, partitions = city zones, consumers = readers).

| Producer job | Detail |
|---|---|
| Connect to the cluster | Uses **`bootstrap.servers`**: the address of one or more brokers is enough to discover the whole cluster |
| **Serialise** data | Kafka only handles **bytes**, so JSON, Avro or Protobuf is converted to bytes first (like digitising handwritten notes before emailing) |
| Choose the partition | By **key** or **round robin** (below) |
| Choose the delivery guarantee | The `acks` setting (below) |

#### Partition strategy
| Strategy | How it works | Use |
|---|---|---|
| **By key** | All messages with the **same key** go to the **same partition**, so order is kept per key (all `Bangalore` messages together; `Chennai`, `Delhi` elsewhere) | Per-key ordering |
| **Round robin** | Messages are spread evenly: with 3 partitions, messages 1-6 go to partitions 1, 2, 3, 1, 2, 3 | Even load |

#### Acknowledgement modes (`acks`)
| `acks` | Meaning | Trade-off |
|---|---|---|
| `0` | **Fire and forget**: does not check the write | Fastest, risky |
| `1` | The **leader** confirms the write | Safe and fast; data can be lost if the leader fails before replicating |
| `all` | The leader **and all replicas** confirm | Safest, most used for important data |

- Payment system → `acks=all`. Logging system → `acks=1` may be enough.
- Added note: the transcript prints "acks" as "x" (`x = 0`, `x = 1`, `x = all`).

#### Important producer settings
| Setting | Purpose |
|---|---|
| `bootstrap.servers` | Broker addresses |
| `key.serializer`, `value.serializer` | Convert keys and values to bytes |
| `retries` | How many times to retry on failure |
| `batch.size` | How much to batch before sending |
| `linger.ms` | How long to wait before sending a batch |

- Added note: the transcript says "retrace" and "linked.ms"; the real names are `retries` and `linger.ms`.

#### Producer in PySpark (writing a DataFrame to Kafka)
```python
spark = SparkSession.builder.appName("Kafka producer example").getOrCreate()
df = spark.createDataFrame([("o1", "placed"), ("o2", "shipped")], ["order_id", "status"])

out = df.select(
    F.col("order_id").alias("key"),                    # same order -> same partition
    F.to_json(F.struct("*")).alias("value"))           # whole row as JSON

(out.write.format("kafka")
    .option("kafka.bootstrap.servers", "localhost:9092")
    .option("topic", "orders")
    .save())
```
- Kafka needs a **key and value pair**. Each order becomes an event in the `orders` topic; any consumer can subscribe.
- With several brokers, give one or more as bootstrap brokers; the client discovers the rest.

#### Consumer
- A **consumer** reads messages from topics. It **subscribes** to one or more topics, **polls** for new data (★ **pull, not push**: it keeps asking the broker "any new messages?"), reads in order **within a partition**, and tracks progress with **offsets**.
- **Offset** = the position of the last message read in a partition (last processed 20, next is 21). Analogy: a bookmark in a magazine, or the episode you last watched on Netflix.
- Offsets can be stored in Kafka itself, an external database, or a file system. After a restart the consumer resumes from its saved offset.

#### Consumer groups
- A **consumer group** is several consumers sharing the work of one topic. ★ **Each partition is read by only one consumer in the group**, which gives parallelism and load balancing.
- Example: `orders` has **6 partitions** and the group has **3 consumers** → **2 partitions each**. If one consumer dies, Kafka **rebalances** and reassigns its partitions to the others.

```mermaid
flowchart LR
    P1["Partition 1"] --> C1["Consumer 1"]
    P2["Partition 2"] --> C1
    P3["Partition 3"] --> C2["Consumer 2"]
    P4["Partition 4"] --> C2
    P5["Partition 5"] --> C3["Consumer 3"]
    P6["Partition 6"] --> C3
```

#### Consumer workflow
```mermaid
flowchart TB
    A["Subscribe to topic orders"] --> B["Broker assigns partitions"] --> C["Fetch records from assigned partitions"] --> D["Process: update stock, run fraud check"] --> E["Commit offset"]
```
- Example: an **inventory service** is assigned partitions 1 and 2, reads order events, decreases stock and commits its offset.

#### Consumer in PySpark (reading a Kafka topic as a stream)
```python
raw = (spark.readStream.format("kafka")
       .option("kafka.bootstrap.servers", "localhost:9092")
       .option("subscribe", "orders")
       .load())

msgs = raw.selectExpr("CAST(value AS STRING) AS value")      # bytes -> readable text

query = (msgs.writeStream.outputMode("append").format("console").start())
query.awaitTermination()                                      # keep running
```
- Each row has the Kafka metadata (`key`, `value`, `topic`, `partition`, `offset`, `timestamp`) plus the payload in `value`, stored as **binary**, so cast it to string. In real use, write to a database, storage or dashboard instead of the console.
- Added note: the transcript's "right stream" is `writeStream` and "avoid termination" is `awaitTermination`.

### Summary
- Kafka is a real-time event streaming platform: producers publish events to topics, brokers store them, consumers read them. It offers fault tolerance, tracks progress with offsets, and supports at-most-once, at-least-once and exactly-once delivery (see [Kafka Architecture](lesson-02-kafka-architecture.md)).
