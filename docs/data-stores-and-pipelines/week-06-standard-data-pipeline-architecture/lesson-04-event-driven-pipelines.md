---
title: "Lesson 4: Event-Driven Pipelines"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 6: Standard Data Pipeline Architecture</span> → Lesson 4: Event-Driven Pipelines

---

# Event-Driven Pipelines

## Key Concepts

### 1. Introduction to event-driven architecture (EDA)
#### What EDA is
- A design pattern where systems **react to events** instead of running on fixed schedules or only request-response calls. Traditional systems keep **polling** ("has anything changed yet?"); in EDA the system emits an event the moment something happens.
- Gives systems that are **real-time**, **decoupled** (services respond independently) and **scalable** (add consumers without changing the producer).
- Analogy: a doorbell. You don't check the door every minute; the bell rings, and you, the dog or the alarm can each react.

#### What is an event
- A **notification that something happened**: `user-registered`, `payment-successful`, `file-uploaded`, `motion-detected`.
- Events are lightweight signals of a state change; they may not hold all details but tell downstream systems something meaningful occurred (like a text alert: "package delivered").

#### Core components
```mermaid
flowchart LR
    P["Event producer<br/>emits events"] --> B["Event broker<br/>Kafka, Pub/Sub, Kinesis"] --> C1["Consumer 1"]
    B --> C2["Consumer 2"]
    B --> C3["Consumer 3"]
```

| Component | Role | Example |
|---|---|---|
| **Producer** | System that emits events | Checkout produces `order-placed` |
| **Broker** | Middleware that transports events | Kafka, Pub/Sub, Kinesis |
| **Consumer** | Subscribes and acts | Inventory service reduces stock; notification service sends email |

- ★ **Loose coupling**: the producer "fires and forgets"; it doesn't know who consumes. Multiple consumers act independently.
- Analogy: a party invite in a WhatsApp group; each member responds their own way and the sender coordinates with no one.

#### Example: e-commerce order
```mermaid
flowchart LR
    W["Web app<br/>emits order-placed"] --> K["Kafka topic: orders"]
    K --> I["Inventory service<br/>reduce on-hand stock"]
    K --> N["Notification service<br/>order confirmation email"]
    K --> A["Analytics pipeline<br/>log purchase for reports"]
```

---

### 2. Tools: Kafka, Google Pub/Sub and AWS Kinesis
#### Apache Kafka
- Open-source **distributed event streaming platform**, developed at LinkedIn, later open-sourced (Apache). Built for high throughput, low latency, horizontal scalability.
- Features: **persistent, durable log storage**; millions of events per second; pub/sub with **strong ordering guarantees** (within a partition); stream APIs such as **Kafka Streams**.
- Use cases: log aggregation, real-time analytics, event sourcing, website activity tracking, stream processing (Kafka Streams or Flink).
- Example: order-placed events consumed by inventory (adjust stock), billing (charge customer) and analytics dashboards.
- Analogy: an airport baggage carousel: planes (producers) drop luggage (events); passengers (consumers) pick their own.

#### Google Cloud Pub/Sub
- **Fully managed** publish/subscribe messaging for asynchronous, cloud-native systems: no servers to run, auto-scaling, exactly-once delivery in many cases, tight integration with Dataflow and BigQuery.
- Use cases: microservice communication, event ingestion for BigQuery or Dataflow, IoT ingestion, mobile notifications.
- Example: a ride-hailing app captures ride-requested events, triggers driver assignment through Cloud Functions, streams logs into BigQuery.

#### AWS Kinesis
- Amazon's real-time streaming service for high-throughput logs, clicks and IoT signals. Scales with **shards**; three modes: **Kinesis Data Streams**, **Kinesis Data Firehose**, **Kinesis Data Analytics**. Integrates with S3, Lambda, Redshift.
- Use cases: real-time log analysis, application performance monitoring, IoT sensor streams, clickstream analytics.
- Example: a video platform collects playback logs via Data Streams, alerts on streaming failures, and stores raw events in S3 through Firehose.

#### RabbitMQ
- Another widely used message broker, mentioned alongside these three.

| | Kafka | Google Pub/Sub | AWS Kinesis |
|---|---|---|---|
| Type | Open-source distributed streaming | Managed, cloud-native messaging | Managed streaming on AWS |
| Operations | You run the cluster | No servers | Managed, scale by shards |
| Standout | Durable log, ordering, huge throughput | Auto-scaling, Dataflow and BigQuery | Data Streams, Firehose, Analytics; S3, Lambda, Redshift |

- ★ Summary: EDA lets systems react asynchronously to events (real-time, decoupled, scalable); events are simple state-change notifications; architecture = producers, brokers, consumers.

---

### 3. Live class: batch, micro-batch and real-time in a food-delivery app, and Kafka building blocks
*Covered in the live class (Week 10), as the lead-in to the Kafka hands-on.*

#### Which pattern does a delivery app use? All three
| Pattern | Where it shows up | Why |
|---|---|---|
| **Real-time** | Live driver GPS, "order accepted by the restaurant", payment confirmation | The user is watching it happen |
| **Micro-batch** | **Surge pricing** for one area | Counts the orders and available riders over a short window (say 1-2 minutes), then decides; one order alone does not create a surge, and it is per area, not the whole city |
| **Batch** | **Payouts**: restaurant settlement at the end of the day, driver payment weekly | Collects a period of work, then pays once, after the platform's commission |

- ★ The mix depends on the application: real-time where a person waits, batch where a period total is enough.

#### Kafka building blocks
```mermaid
flowchart LR
    P["Producer<br/>order service, payment service"] --> B["Broker (Kafka cluster)"]
    B --> T["Topic: an event stream<br/>(order placed, picked up, delivered)"]
    T --> P1["Partition 1: leader"]
    T --> P2["Partition 2: leader"]
    P1 -. "replica on another node" .-> R1["Follower copy"]
    P1 --> C["Consumers<br/>customer app, payment gateway, restaurant"]
    P2 --> C
```

| Part | Meaning |
|---|---|
| **Producer** | A back-end service that creates events (the order service, the payment service) |
| **Broker** | A node of the Kafka **cluster** that receives, stores and serves events |
| **Topic** | A named stream of related events, e.g. the order life cycle |
| **Partition** | A slice of a topic so several nodes work **in parallel**; each has one **leader** (does the work) |
| **Replica / follower** | A copy of a partition on another node, so the data survives a node failure |
| **Consumer** | A service that reads events and reacts (customer app, payment gateway) |

- ★ **Why partitions:** a real-time app cannot afford delay. Splitting a topic lets independent work (driver GPS and customer GPS, which are then synced to show "arrives in N minutes") run in parallel, while dependent work (the driver cannot pick up before the food is ready) still waits for its predecessor.
- **Why replicas:** if the leader's node fails, the follower already has the data and carries on from where the leader stopped, so an order or payment event is not lost. Example: a payment that fails midway is picked up by the follower from the point of failure; without partitions, a ticketing site just buffers for a long time.
- Cluster management: older Kafka used **ZooKeeper**; newer versions use Kafka's own controller (KRaft). Added note: the live class said Kafka now has "its own manager"; that is KRaft.
- Added note: the live class said "every event is a topic" and also "a topic holds many events". The second is right: a **topic holds many events** of one kind (a stream); each individual message is an event.
- Open question raised in class, answered next session: **consumer groups**, and how duplicate payment requests are handled so an event is processed only once (idempotence and exactly-once delivery).
