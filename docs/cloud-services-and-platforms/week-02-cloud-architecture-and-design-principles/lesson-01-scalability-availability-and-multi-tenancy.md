---
title: "Lesson 1: Scalability, Availability & Multi-tenancy"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 2: Cloud Architecture & Design Principles</span> → Lesson 1: Scalability, Availability & Multi-tenancy

---

# Scalability, Availability & Multi-tenancy

## Key Concepts

### 0. Module introduction: how architects think
- Week 1 was *what* the cloud is. Week 2 is *how cloud systems are designed*.
- Cloud is not just spinning up virtual machines. It is designing systems that **scale smoothly, perform well, survive failures and stay secure**.
- Topics ahead: scalability, elasticity, HA vs fault tolerance, multi-tenancy, reliability, performance, trade-offs, then the AWS, Azure and Google frameworks and cross-cloud principles.

---

### 1. Scalability and Elasticity

#### Scalability
- **Scalability** = a system's ability to **handle growth without failing** (more users, requests or data) while still meeting performance expectations.
- Why it matters: real traffic is unpredictable. A sale or viral event can spike demand, and an architecture that can't grow will fail.

```mermaid
flowchart TD
    S["Scalability"] --> V["Vertical (scale up)<br/>make ONE machine bigger"]
    S --> H["Horizontal (scale out)<br/>add MORE machines"]
```

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| What | Add CPU, memory or faster storage to one machine | Add more machines and spread the work |
| Pros | Simple, often no application change | No theoretical upper limit, better availability and fault tolerance, no downtime |
| Cons | Hardware limit, often needs downtime, high-end machines are expensive | More moving parts to manage |
| Best for | Traditional databases, monolithic applications | Web apps, microservices, NoSQL databases |
| Analogy | Make one worker stronger | Hire more workers |

- ★ **Cloud strongly favours horizontal scaling.**

#### Elasticity
- Scalability = *can* the system grow. **Elasticity** = can it **grow and shrink automatically** with demand, with no manual work.
- Done by **autoscaling groups / autoscalers**, which watch metrics (CPU, request volume) and adjust capacity.
- It avoids two extremes:
    - **Over-provisioning**: wastes money on idle resources.
    - **Under-provisioning**: slow system, bad user experience.
- Essential for food delivery, ride sharing, streaming and flash sales.

```mermaid
flowchart LR
    A["Traffic rises"] --> B["Autoscaler sees high CPU / requests"] --> C["Adds machines"]
    D["Traffic drops"] --> E["Autoscaler sees low load"] --> F["Removes machines, saves cost"]
```

- ★ Scalability enables growth. Elasticity adds **automation and cost efficiency**. Together they are the foundation of **cloud-native architecture**.

*Added note:* the transcript says "microservers" and "NoSQL databases also" for horizontal scaling. "Microservers" means **microservices**.

---

### 2. High Availability vs Fault Tolerance

- In distributed systems, **failure is expected, not exceptional**: servers crash, networks break, zones go down. The question is how the system *responds*.

| | High availability (HA) | Fault tolerance (FT) |
|---|---|---|
| Goal | Be up **most of the time**, minimise downtime | **Zero visible downtime**, failure absorbed instantly |
| On failure | Brief interruption, then quick recovery | No interruption, delay or error for users |
| How | Redundancy, load balancers, health checks, failover, multiple **availability zones** | Duplicate components running **at the same time** (**active-active**), real-time data sync, no single point of failure |
| Complexity and cost | Moderate, cost-effective | Extremely complex and expensive |
| Used for | Web apps, SaaS, mobile backends, APIs | Banking and transactions, stock exchanges, air traffic control, medical monitoring |
| Analogy | **Backup generator**: power goes out briefly, then returns | **Two power supplies** running together: one fails, the other takes over instantly |

```mermaid
flowchart LR
    U["Users"] --> LB["Load balancer<br/>+ health checks"]
    LB --> Z1["Zone A"]
    LB --> Z2["Zone B"]
    Z1 -. "zone fails" .-> X["Traffic auto-routed<br/>to healthy zone"]
    X --> Z2
```

- ★ Most cloud systems aim for **HA, not full FT**. FT is only for when downtime is completely unacceptable.
- The right choice depends on **business impact, cost and operational maturity**, not on chasing perfection.

*Added note:* the transcript says "machine critical systems". It means **mission-critical** systems.

---

### 3. Multi-tenancy

- **Multi-tenancy** = one application and infrastructure serves **many customers (tenants)**, with each tenant's data and access kept isolated. A tenant can be a user, a company or an organisation.
- Why: a separate application per customer would be far too expensive. Sharing cuts cost and scales to millions of users. Behind almost every SaaS platform.

**Three goals that must hold together**

```mermaid
flowchart LR
    A["Isolation<br/>no tenant sees another's data"] --- B["Fair resource use<br/>no tenant slows others"] --- C["Scalability<br/>tenants grow at different rates"]
```

**Three models**

| Model | How it works | Pros | Cons |
|---|---|---|---|
| **Shared everything** | All tenants share the application *and* database. Data separated logically | Highly scalable, cheapest | Needs very careful isolation logic |
| **Shared app, separate databases** | Shared application, each tenant has its own database | Better isolation, simpler backups | More cost and operational effort |
| **Fully isolated** | Each tenant gets a dedicated application and database | Strongest isolation, preferred in regulated industries | Most expensive, hardest to scale |

- **Noisy neighbour problem**: one tenant uses too many resources and hurts the others. Reduced with **quotas / rate limits**, plus autoscaling and tiered service plans (covered later).
- **Security risk**: tenants share a system, so one vulnerability can affect many. Needs strong access control, encryption and **tenant-aware security checks**.
- ★ Multi-tenancy is a core decision that directly affects **cost, security, scalability and compliance**. Choose the model by business need.

*Added note:* the transcript says "mitigate this using codes, which we also call rate limits". It means **quotas** (a transcription error).
