---
title: "Lesson 2: Kafka Architecture"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 10: Kafka and Spark Streaming</span> → Lesson 2: Kafka Architecture

---

# Kafka Architecture

## Key Concepts

### The big picture
```mermaid
flowchart LR
    P["Producers"] --> B1
    P --> B2
    P --> B3
    subgraph KC["Kafka cluster"]
        B1["Broker 101<br/>topics, partitions"]
        B2["Broker 102"]
        B3["Broker 103"]
    end
    B1 --> C["Consumers<br/>and consumer groups"]
    B2 --> C
    B3 --> C
```
- A **cluster** has many **brokers**; each broker holds **topics**, each topic is split into **partitions**. Producers write to a topic (and Kafka picks the partition); consumers read from the partitions.
- Several producers can write to the **same topic** (producer A to partitions 1 and 2, producer B to another), and several consumers read in parallel. That gives parallelism on both the write and read side.

### Core components
| Component | What it is | Analogy |
|---|---|---|
| **Producer** | Application that publishes events (messages) and decides the topic | A person mailing letters, choosing the mailbox |
| **Broker** | A Kafka **server** that stores and serves data. One broker can hold thousands of partitions; a cluster has three to hundreds of brokers | A post office: stores and distributes, does not write the letters |
| **Topic** | A **logical channel** where data is published (`orders`, `payments`) | A TV channel: many broadcast, many watch |
| **Partition** | An **ordered log** of messages; each message has a unique **offset** (like a line number). **Scale by adding partitions** | Lanes on a highway: more lanes, faster traffic |
| **Consumer** | Application that reads from topics (fraud system reads `payments`) | A magazine subscriber |
| **Consumer group** | Consumers sharing a topic; each partition goes to one consumer in the group | Three cashiers sharing six checkout counters |

#### How the producer finds where to write
- It connects to a **bootstrap broker**, which tells it which brokers hold the topic and how many partitions it has. The producer then writes to each partition and every message gets the next **offset**: messages "hi", "hello", "how are you" in one partition get offsets 0, 1, 2.

#### Real example: truck GPS
- Topic `trucks_gps` split into 10 partitions. Each truck sends its ID, latitude and longitude every 20 seconds. One consumer shows positions on a dashboard; another sends alerts for events of interest.

### Replication and fault tolerance
- Each partition is **replicated across brokers**: one **leader replica** (handles reads and writes) and **follower replicas** (copy the data as backup). **If the leader fails, a follower becomes the new leader.**
- Example: 3 brokers, **replication factor 2**. A write to partition 0 of topic A on broker 101 is also written to broker 102, which holds the partition 0 copy. If broker 101 fails, broker 102 serves the data. Analogy: photocopies of an important document in different offices.
- Replication factor 3 means one original plus two copies (a common default in production).

```mermaid
flowchart LR
    W["Write to partition 0"] --> L["Leader on broker 101"]
    L --> F["Follower on broker 102"]
    L -. "leader fails" .-> F
    F -. "becomes leader" .-> R["Reads and writes continue"]
```

### Consumer groups in action
- 6 partitions, 3 consumers: consumer 1 gets partitions 1 and 2, consumer 2 gets 3 and 4, consumer 3 gets 5 and 6. If consumer 2 fails, Kafka reassigns its partitions to consumers 1 and 3.
- In a group the number of **useful** consumers is capped by the number of partitions (one partition is never shared inside a group).

### ZooKeeper and KRaft
- Old Kafka relied on **ZooKeeper** to manage metadata, elect leaders and track cluster state. New versions use **KRaft** (Kafka Raft), which **removes ZooKeeper**: simpler and more scalable (analogy: a built-in manager instead of an external one).
- Added note: the transcript spells it "kraft" and "KafkaRapt"; the correct name is KRaft.

### Kafka data flow
```mermaid
flowchart TB
    PR["Producers 1 to 4"] --> T["Topic 1"]
    T --> P0["Partition 0"]
    T --> P1["Partition 1"]
    T --> P2["Partition 2"]
    P0 --> BR["Spread across brokers 1, 2, 3<br/>each partition: leader + follower"]
    P1 --> BR
    P2 --> BR
    BR --> CO["Consumers read their partitions,<br/>offsets track progress"]
```
- Offsets track progress: a partition has messages at offsets 0 to 5, consumer 1 has read up to offset 4, so after a retry it **resumes at offset 5**.

### Delivery guarantees
| Level | Meaning | Trade-off |
|---|---|---|
| **At most once** | Send once, **no retry**; may be lost | Fastest, least reliable |
| **At least once** | **Retry until acknowledged**; no loss but **duplicates possible** | Reliable, may repeat |
| **Exactly once** | No loss and **no duplicates** | The hardest; more overhead; critical for correctness |

- ★ Exactly once is achieved with **idempotent producers plus transactional writes** (analogy: a bank transfer moves money exactly once even if a step is retried).
- Added note: the transcript explains exactly-once by "also writing to the replica partition". Replication gives **durability** (data survives a broker failure); exactly-once comes from idempotence and transactions. Acks settings decide how many replicas confirm before a write counts.

### Real-world e-commerce pipeline
```mermaid
flowchart LR
    W["Web and mobile app"] -->|"order created,<br/>payment initiated"| O["orders and payments topics"]
    WH["Warehouse"] -->|"item packed"| O
    D["Delivery app"] -->|"shipment updated"| S["shipment topic"]
    O --> I["Inventory service:<br/>reduce stock"]
    O --> F["Fraud service:<br/>check payments"]
    O --> A["Analytics service:<br/>live dashboards"]
    S --> A
```
- Each **event type has its own topic**, each topic has partitions across brokers (for example 6 partitions, replication factor 3), and several services consume the same events differently.
- The inventory service handles millions of order events by running a **consumer group of 6** consumers: one partition each. Analogy: chefs splitting starters and main courses.

### Summary
- Producers publish to topics; topics are split into partitions spread across brokers; each partition has a leader and followers; consumer groups read partitions in parallel; offsets track progress; delivery semantics are at-most-once, at-least-once or exactly-once.
