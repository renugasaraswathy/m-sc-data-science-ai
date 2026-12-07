---
title: "Lesson 4: ACID vs BASE Models"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 1: Foundations of Data Storage Paradigms</span> → Lesson 4: ACID vs BASE Models

---

# ACID vs BASE Models

## Key Concepts

### ACID Properties

#### Atomicity
- A transaction completes entirely, or not at all
- Example: a bank transfer from one account to another — either both the debit and credit happen, or neither does

#### Consistency
- The database moves between valid states, enforced through constraints like unique keys, foreign keys, and not-null rules

#### Isolation
- Each transaction executes as if it were running on its own, independent of other concurrent transactions
- Example: two people withdrawing from the same account at the same time shouldn't interfere with each other's transaction

#### Durability
- Once a transaction is committed, its changes are permanent — the system survives failures without losing it
- Example: an order confirmation, once given, still holds even if the system crashes right after

#### Practical points from the live class
- ★ **ACID is built into every transactional database** (PostgreSQL, MySQL, Oracle). You don't switch it on; you use it by wrapping work in a transaction (`BEGIN … COMMIT / ROLLBACK`).
- The demo used a **ride-sharing database** in PostgreSQL with three tables, which shows each constraint type:

| Table | Columns / constraints |
|---|---|
| `riders` | `rider_id` PRIMARY KEY (unique + not null), `name` NOT NULL, `phone` UNIQUE, `city` |
| `drivers` | `driver_id` PRIMARY KEY, `name`, `vehicle_no`, `city`, `status` CHECK (must be `available`, `busy` or `offline`) |
| `bookings` | `booking_id`, `rider_id` and `driver_id` as FOREIGN KEYs, `pickup_time` NOT NULL, `drop_time` nullable (filled when the ride ends), `fare` |

- **Atomicity demo**: one transaction inserts two rows; the second uses a `driver_id` that doesn't exist, so the foreign key fails → the whole transaction must be **rolled back**, including the first (valid) insert. "Do it completely or do nothing."
- **Consistency demo**: constraints keep the data valid. Adding `CHECK (fare > 0)` rejects a negative fare, just as two ATM withdrawals must never push a balance below zero.
- **Isolation demo**: in terminal 1, `BEGIN` + `UPDATE` a booking row and do **not** commit. In terminal 2, update the same row → it **hangs** until terminal 1 commits or rolls back, then it goes through.
- **Durability vs integrity** (often confused):
    - **Integrity** is about the data *inside* the tables being valid (constraints).
    - **Durability** is about the *system* surviving a crash: committed data is recovered exactly as it was.

```mermaid
flowchart LR
    A["BEGIN"] --> B["Insert 1: OK"]
    B --> C["Insert 2: fails<br/>(foreign key)"]
    C --> D["ROLLBACK<br/>(Insert 1 undone too)"]
    B -.->|"all steps succeed"| E["COMMIT<br/>(durable)"]
```

- Added note: the lecturer described isolation as "one transaction at a time". Precisely, isolation means concurrent transactions don't see each other's *uncommitted* changes. In PostgreSQL, only conflicting writes to the same row wait for each other; unrelated work runs in parallel.
- Added note: the lecturer's "consistency" examples (ATM balance, same value on every server) mix two ideas. **ACID consistency** = the database only moves between *valid* states (constraints). **CAP consistency** = every server shows the same data. Don't confuse them.
- Export a query result to a CSV file from `psql` with `\copy (SELECT …) TO 'bookings.csv' CSV HEADER` (CSV header = include column names). This CSV is reused in Week 3.

### BASE

```mermaid
flowchart LR
    A["Basically Available:<br/>guarantees a response even if outdated"] --> BASE["BASE"]
    B["Soft State:<br/>system state can change over time,<br/>even without new input"] --> BASE
    C["Eventual Consistency:<br/>system becomes consistent over time"] --> BASE
```

- BASE prioritises scalability and speed — the trade-off distributed systems often make instead of strict ACID guarantees

### Distributed Systems

```mermaid
flowchart TB
    D["Distributed System"]
    D --> DEC["Decentralisation:<br/>no single point of failure"]
    D --> SC["Scalability:<br/>handles more load by adding more machines"]
    D --> FT["Fault Tolerance:<br/>can recover from node failures"]
    D --> R["Replication:<br/>data is stored in multiple places"]
```

### CAP Theorem
- Introduced as three properties of a distributed system: **C**onsistency, **A**vailability, **P**artition tolerance

#### Practical points from the live class
- ★ **Why CAP matters**: a single server can give C and A (no network, so no partition). Once data is spread over several servers, the network can fail, slow down or drop. In real distributed systems **P is always there**, so the real choice is **C or A** while a partition lasts.

```mermaid
flowchart TB
    P["Network partition happens"] --> Q{"What matters most?"}
    Q -->|"Correct data"| CP["CP: strong consistency<br/>refuse or delay requests<br/>(availability suffers)"]
    Q -->|"Always answer"| AP["AP: eventual consistency<br/>serve possibly stale data<br/>(consistency suffers)"]
```

- **Ride-sharing example**: Server A and Server B both say driver D100 is *available*. User A books D100 on Server A, then the network between the servers fails. Server B still says *available*, so user B can book the same driver → a double booking. To avoid it, the system must choose consistency (stop answering) over availability.
- **Strong vs eventual consistency**
    - **Strong**: updates are visible everywhere immediately → **CP** (availability is sacrificed).
    - **Eventual**: updates reach all servers *later*, not immediately → **AP** (always responds, may be stale).

| Choose | When | Examples |
|---|---|---|
| **CP** (consistency first) | Wrong data is costly | Banking balance, railway ticket booking (IRCTC Tatkal), payments |
| **AP** (availability first) | Slightly stale data is harmless; the app must never hang | Social media likes, "recommended for you", ticket *search* results |

- ★ **One application, both models**: no real application uses only one. IRCTC-style search can be AP (a train may show "available" then flip to "regret" after refresh), while booking and payment are CP and always read confirmed data. Netflix and food-delivery apps likewise use ACID/SQL stores for payments and AP-style stores for recommendations.
- You don't give up A or C completely: you decide **which one to prioritise at each phase** of the application.
- **Distributed system** = a cluster of computers working for the same purpose, each holding the data so a user can connect to any of them. A web server such as Apache Tomcat is *not* a distributed data system.
- Transactional databases can also be distributed; the difference is what we expect from them (ACID guarantees) versus BASE systems (availability and scale).
