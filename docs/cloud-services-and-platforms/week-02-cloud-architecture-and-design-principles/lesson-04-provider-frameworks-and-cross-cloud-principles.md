---
title: "Lesson 4: Azure & Google Frameworks and Cross-Cloud Principles"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 2: Cloud Architecture & Design Principles</span> → Lesson 4: Azure & Google Frameworks and Cross-Cloud Principles

---

# Azure & Google Frameworks and Cross-Cloud Principles

## Key Concepts

### 1. Azure Architecture Center

- Microsoft's official guidance for **designing correct systems before building them**. Unlike service documentation (how to configure one service), it covers **how the whole system should be designed**, how components interact, and which decisions give a scalable, secure, reliable result.
- Built mainly for **large organisations migrating to the cloud**, who often have legacy systems, strict compliance needs and **hybrid** set-ups (some on-premises, some in cloud).
- **Reference architectures**: complete blueprints for common cases (web apps, microservices, event-driven systems, analytics, hybrid). Each explains *what* services are used and *why*, with security, reliability, performance and cost trade-offs. Teaches **decision-making, not just implementation**.
- Aligns with the same principles as AWS: **reliability, security, performance, cost optimisation, operational excellence**. ★ Good architecture principles are universal even though services differ.
- **Patterns vs anti-patterns**

| Patterns (use these) | Anti-patterns (avoid these) |
|---|---|
| Retries, circuit breakers, caching, queue-based load levelling | Single point of failure, hard-coded configuration, vertical-only scaling |

---

### 2. Google Cloud Architecture Framework

- Reflects how Google runs huge global systems (Search, YouTube, Gmail, Maps). Focus areas: **operational excellence, security and compliance, reliability, performance optimisation, cost optimisation, sustainability**.
- What is distinctive:

```mermaid
flowchart TD
    G["Google Cloud approach"] --> A["SRE: reliability as a<br/>measurable engineering problem"]
    G --> B["Automation first:<br/>self-healing, auto rollback"]
    G --> C["Global by default:<br/>private fibre network,<br/>multi-region, global load balancing"]
    G --> D["Data and AI focus:<br/>BigQuery, Pub/Sub, Dataflow, Vertex AI"]
    G --> E["Cost and sustainability:<br/>autoscaling, serverless,<br/>carbon-aware placement"]
```

- **Site Reliability Engineering (SRE)**: instead of a vague goal, reliability is measured:

| Term | Meaning |
|---|---|
| **SLI** (service-level indicator) | What you measure (for example latency, error rate) |
| **SLO** (service-level objective) | The target you set for that measure |
| **Error budget** | How much failure is acceptable. Balances **innovation vs stability** |

- Don't chase perfect uptime: design to **fail safely and recover automatically**. Manual recovery steps are discouraged. Failure is an expected condition.

| | AWS Well-Architected | Azure Architecture Center | Google Cloud Architecture Framework |
|---|---|---|---|
| Shape | Six pillars, structured review questions | Reference architectures, patterns and anti-patterns | Focus areas shaped by SRE |
| Flavour | Balance across all pillars | Enterprise migration, hybrid | Automation, global scale, data and AI |

*Added note:* the comparison table is a summary of the lectures, not a table shown in them. The lecture also says Azure "has a similar model" to AWS's pillars.

---

### 3. Cross-Cloud Architecture Principles

- Why: most organisations don't stay on one cloud (they add another for some workloads, or inherit one through acquisitions). Tying decisions tightly to one provider makes systems **hard to move, costly and fragile**. These rules hold on AWS, Azure, Google Cloud or hybrid.

```mermaid
flowchart TD
    X["Cross-cloud principles"] --> P1["Design for failure"]
    X --> P2["Automate everything"]
    X --> P3["Prefer managed services"]
    X --> P4["Stateless design"]
    X --> P5["Security everywhere"]
    X --> P6["Continuous cost control"]
    X --> P7["Observability"]
    X --> P8["Design for global scale"]
```

| Principle | What it means |
|---|---|
| **Design for failure** | Assume servers, networks and zones fail. Remove single points of failure, use redundancy and automatic failover, **degrade gracefully** instead of crashing |
| **Automate everything** | Provisioning, deployment, scaling, backups and recovery. Gives consistency, faster recovery, fewer human errors |
| **Prefer managed services** | Built-in security and scalability, less operational burden, teams focus on business logic |
| **Stateless application design** | Easier to scale and recover. Keep state **outside** the app (database, cache, object storage). This enables elasticity and horizontal scaling |
| **Security** | Least privilege, encryption everywhere, continuous monitoring. Most incidents come from **misconfiguration**, not platform weakness |
| **Cost optimisation** | A shared, **ongoing** job: right resources, autoscaling, remove unused resources |
| **Observability** | Logs, metrics and traces. Without them, diagnosing is guesswork |
| **Global scale** | Multi-region deployment, intelligent traffic routing, edge caching, data replication. **Latency is not accidental, it comes from architecture choices** |

- ★ **Providers and services will change, architecture principles stay.** Architects who know them can design lasting systems on any platform.

---

### 4. Module Recap

```mermaid
flowchart TD
    A["Scalability and elasticity"] --> B["High availability vs fault tolerance"]
    B --> C["Multi-tenancy"]
    C --> D["Reliability"]
    D --> E["Performance"]
    E --> F["Trade-offs"]
    F --> G["Six pillars of the Well-Architected Framework"]
    G --> H["Azure and Google frameworks"]
    H --> I["Cross-cloud principles"]
```

- Next module: **how to choose a cloud provider** based on business needs, plus **cloud career pathways and certifications**.
