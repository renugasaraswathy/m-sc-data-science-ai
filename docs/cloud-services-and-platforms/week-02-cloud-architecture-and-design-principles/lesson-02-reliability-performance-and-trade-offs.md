---
title: "Lesson 2: Reliability, Performance & Trade-offs"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 2: Cloud Architecture & Design Principles</span> → Lesson 2: Reliability, Performance & Trade-offs

---

# Reliability, Performance & Trade-offs

## Key Concepts

### 1. Reliability in Cloud Architecture

- **Reliability** = the system keeps **operating correctly even when parts of it fail**. In the cloud, failure is an **expectation**: hardware fails, networks glitch, software has bugs, whole zones go offline.
- Poor reliability hurts immediately: downtime, lost revenue, broken trust, missed **SLAs**.
- ★ Mindset shift: **design for failure**. Don't try to prevent every failure, plan to recover from it quickly.

```mermaid
flowchart TD
    R["Reliable system"] --> A["Redundancy<br/>duplicate critical parts"]
    R --> B["Fault isolation<br/>a failure hits only a small part"]
    R --> C["Automatic failover<br/>traffic moves to a healthy part"]
    R --> D["Replication<br/>data in more than one place"]
    R --> E["Backups and disaster recovery"]
    R --> F["Health checks, self-healing,<br/>graceful degradation"]
```

| Building block | Meaning |
|---|---|
| **Redundancy** | Several app servers, database replicas or load balancers, so another takes over |
| **Fault isolation** | Spread across zones and keep services separate so one failure doesn't spread |
| **Automatic failover** | Unhealthy component → traffic goes to a healthy one, with no human action |
| **Replication** | **Synchronous**: minimal data loss. **Asynchronous**: better performance |
| **Backups and DR** | Protect against region outages and accidental deletion |
| **Graceful degradation** | Non-critical features fail without taking the whole system down |

- Recovery is guided by two numbers: **how fast** it must recover (**RTO**) and **how much data loss** is acceptable (**RPO**). See Lesson 3 for definitions.
- **Reliability vs availability**
    - **Availability**: is the system up *right now*?
    - **Reliability**: does it work *correctly over time*, including how it handles and recovers from failures?
- ★ Reliability is not just technical. It is a **business requirement**.

*Added note:* the transcript says "automated failure" in the module summary. It means automated **failover**.

---

### 2. Performance Considerations in the Cloud

- Performance = how quickly the system responds, whether it stays **stable under load**, and whether it uses resources **efficiently**. Slow apps lose users, unreliable ones lose trust.
- ★ Cloud performance problems usually come from **architectural decisions, not lack of hardware**.

```mermaid
flowchart LR
    P["Performance"] --> C["Compute<br/>right machine type"]
    P --> S["Storage<br/>right storage type"]
    P --> N["Network<br/>fewer, shorter calls"]
    P --> K["Caching and<br/>data locality"]
    P --> L["Load balancing"]
```

| Area | Key points |
|---|---|
| **Compute** | Match workload to the **compute family** (a family of VM types). CPU-heavy, memory-heavy and GPU workloads behave differently. A general-purpose instance for a memory-heavy job = poor performance *and* wasted cost |
| **Storage** | Judged by **latency, IOPS, throughput**. **Object**: durable and scalable, not low-latency. **Block**: ideal for databases. **In-memory**: fastest, but volatile. The wrong type slows even a good design |
| **Network** | Latency adds up. Cross-zone or cross-region calls add delay, and a "chatty" service multiplies it. **Minimise synchronous calls and keep related services close** |
| **Caching and locality** | Keep frequently used data near the app or user. Less load on databases, faster responses. Tools: **CDNs**, distributed caches, application-level caching |
| **Load balancing** | Spreads traffic evenly, prevents **hotspots**. Advanced routing sends users to the closest or fastest backend |

- ★ **Scalability ≠ performance.** Scalability asks *can it grow?* Performance asks *how well does it behave right now?* A system can scale well and still perform poorly if badly designed.

---

### 3. Trade-offs in Cloud Architecture

- A **trade-off**: improving one part of a system usually costs you something in another. No architecture is at once cheapest, fastest, most resilient *and* simplest.
- ★ Cloud architecture is about **balanced, justified decisions**, not perfect solutions.

| Trade-off | What happens | Who picks which side |
|---|---|---|
| **Latency vs cost** | Lower latency needs more regions, closer deployment and global data copies, so cost rises | A global gaming platform pays more for speed. An internal company tool accepts higher latency to save money |
| **Cost vs resilience** | More redundancy, backups and failover cost more. Lower cost means accepting more risk | A bank invests heavily in resilience. A startup MVP may accept downtime to stay in budget |
| **Performance vs cost** | Bigger machines, faster storage, caches and premium networking raise the bill. Cutting too hard gives a slow app | Aim for **right-sizing**: not the biggest, not the smallest, the right fit |
| **Simplicity vs scalability** | Simple designs are easy to build and understand but don't scale. Distributed systems and microservices scale well but are harder to design, run and debug | Start simple, and accept complexity as scale grows |

```mermaid
flowchart LR
    A["Know what you are optimising for"] --> B["Know what you are giving up"] --> C["Check it fits the business need"]
```

- There is no perfect architecture, only **informed, well-justified decisions**.
