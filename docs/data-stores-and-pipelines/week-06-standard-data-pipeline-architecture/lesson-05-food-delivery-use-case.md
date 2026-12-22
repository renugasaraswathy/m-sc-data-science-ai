---
title: "Lesson 5: Food Delivery Use Case"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 6: Standard Data Pipeline Architecture</span> → Lesson 5: Food Delivery Use Case

---

# Food Delivery Use Case

*Bringing the week together with a Zomato / Swiggy style app: you order a pizza and many kinds of data start flying around.*

## Key Concepts

### The data in play
- Order details (pizza, restaurant, address), the payment transaction, the delivery partner's GPS location, and restaurant updates (an item sold out). Collecting it is **data ingestion**.

### Ingestion: batch, micro-batch, real-time
| Pattern | Food delivery example |
|---|---|
| **Batch** | Midnight report: biryanis sold yesterday, deliveries delayed, all in one shot |
| **Micro-batch** | Restaurant menu changes every 5 minutes; delivery-partner shift timings every 10 minutes |
| **Real-time** | "Driver picked up your order" shown instantly, not 10 minutes later |

### Change data capture
- A restaurant raises a pizza price from $2.99 to $3.49 or marks it sold out. Waiting until midnight would show customers wrong menus.
- **Debezium** watches the restaurant database logs and sends each change to **Kafka** instantly; the pricing engine, recommendation system and customer app all update without delay.
- Used in fintech for balance updates, e-commerce for inventory sync, food delivery for menu accuracy. Without it you may sell something that doesn't exist.

### Batch vs real-time questions
- "What was the average delivery time in Bengaluru last month?" → **batch** problem: historical data with **Spark or BigQuery**.
- "Where is my order right now?" → **real-time streaming**, updating every few seconds with **Kafka and Flink**.

### Lambda vs Kappa here
- **Lambda**: batch layer for history, speed layer for live streams, serving layer merges them.
- **Kappa**: everything is a stream; historical data is replayed as events.

### Event-driven architecture
- The app is like a giant WhatsApp group where systems, not people, talk. Every action is an **event** sent to Kafka: order placed, restaurant accepted, driver GPS update (every few seconds), payment confirmed or fraud flagged.
- Listeners: the **notification service** ("driver is 5 minutes away"), **fraud detection** (flags suspicious orders), **dynamic pricing** (raises delivery fee in rain or during IPL matches).
- Decoupled design: each system works and evolves independently.

### The combined architecture
```mermaid
flowchart LR
    SRC["Sources<br/>orders, payments, GPS, menus"] --> ING["Ingestion layer<br/>batch, micro-batch, real-time<br/>CDC keeps menus fresh"]
    ING --> K["Kafka events"]
    ING --> PROC["Processing layer<br/>Spark for batch, Flink for streaming"]
    PROC --> LH["Data lakehouse<br/>stores all data"]
    LH --> SERVE["Serving layer<br/>BI dashboards, KPIs, live order tracking"]
    K --> EV["Event-driven consumers<br/>fraud checks, pricing, notifications"]
```

- ★ Layers: **ingestion** (batch + micro-batch + real-time, CDC for restaurant and menu data), **processing** (Spark batch, Flink streaming), **lakehouse** storage, **serving** (BI dashboards, live tracking KPIs), and **event-driven consumers**. This is how Zomato, Swiggy and Uber Eats work behind the scenes: scalable, reactive, always ready.
- Added note: the transcript wrote "Blink" and "BI dashboards for the upstream"; these are **Flink** and BI dashboards for operations.
