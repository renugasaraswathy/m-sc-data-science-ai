---
title: "Lesson 3: Cloud Deployment Models"
---

[Cloud Services and Platforms](../../index.md) → <span class="week-crumb">Week 1: Introduction to Cloud Computing</span> → Lesson 3: Cloud Deployment Models

---

# Cloud Deployment Models

## Key Concepts

### 1. Public vs Private Cloud

The service models (IaaS, PaaS, SaaS) say *how much you manage*. Deployment models say *where and for whom the cloud runs*.

| | Public cloud | Private cloud |
|---|---|---|
| **What it is** | Services delivered over the internet. The underlying infrastructure is **shared among many customers** | Infrastructure (servers, storage, networking) **dedicated to a single organisation** |
| **Your data** | Not mixed with others' data. Everyone just uses the same large platform | Used by one organisation only |
| **Where it runs** | The provider's data centres: **AWS, Microsoft Azure, Google Cloud (GCP)** | The company's own data centres, a third-party provider, or built on technology like **VMware or OpenStack** |
| **Cost** | Pay only for what you use. No hardware to buy, no servers to maintain | Significant investment in hardware, data centres and IT teams |
| **Best for** | Scalability, flexibility, low upfront cost | Full control, high security, strict compliance, custom configurations |
| **Who uses it** | Startups and tech companies | Banks and government agencies (regulatory needs) |
| **Analogy** | A **public gym**: you don't own the equipment, you get access when you need it, and someone else handles maintenance | A **home gym**: all the equipment is yours, nobody else uses it, you control everything |

- ★ Public cloud = shared infrastructure, pay-as-you-go, high flexibility. Private cloud = dedicated infrastructure, high control, high security.
- Both are widely used, depending on business needs.

---

### 2. Hybrid and Multi-Cloud

```mermaid
flowchart LR
    subgraph H["Hybrid cloud: mixing environments"]
        H1["Private cloud<br/>sensitive data"] <--> H2["Public cloud<br/>scalable apps"]
    end
    subgraph M["Multi-cloud: mixing providers"]
        M1["AWS"] --- M2["Azure"] --- M3["Google Cloud"]
    end
```

| | Hybrid cloud | Multi-cloud |
|---|---|---|
| **What it is** | **Public + private cloud** working together as one connected system. Applications can move or interact between them | A company uses **several public cloud providers** (for example AWS + Azure, GCP + AWS, or all three). **No private cloud involved** |
| **Why use it** | Best of both: sensitive data stays private, high-scalability apps run in public. Workloads shift with demand and costs are optimised | Avoid **vendor lock-in**, use the best tool from each provider, improve reliability (if one cloud has an outage the other keeps running), negotiate better pricing |
| **Example** | A hospital keeps patient records in a private cloud, while its appointment booking runs on a public cloud for scalability. The two systems talk to each other | A global company runs its ML models on Google Cloud (TensorFlow optimisations), its e-commerce platform on AWS (scalability) and its internal tools on Azure (Microsoft integration) |
| **Who uses it** | Healthcare, finance, large enterprises, government: they need both scalability and strict control | Tech giants, AI companies, global service providers: they need the best features of several platforms |
| **Analogy** | Owning a car **and** using Uber: your own car for important trips, Uber for flexibility or extra capacity | Having credit cards from several banks: one for cashback, one for travel points, one for lounge access. Use the best card for each situation |
| **In one phrase** | **Control + flexibility** | **Choice + redundancy** |

- ★ **Hybrid mixes environments** (public + private). **Multi-cloud mixes providers** (several public clouds). People often confuse the two.
- Both are very common because no single cloud provider fits every business need.

---

### 3. Choosing the Right Cloud Model

Four factors drive the choice:

| Factor | What to ask | Leans towards |
|---|---|---|
| **Cost and budget** | Do we want the lowest upfront cost, minimal maintenance and pay-as-you-go? | **Public** (startups, small businesses, fast-growing companies). Private needs big spending on hardware, data centres and IT teams, so it is mainly large enterprises that need full control |
| **Security and compliance** | Is our data very sensitive or regulated (banking, government, healthcare)? We can't risk storing certain data in a **multi-tenant** environment | **Private** or **hybrid**: keep sensitive data private, use public for scalable work |
| **Performance and scalability** | Do we get sudden traffic spikes (festival sales, ticket bookings such as IRCTC train bookings)? | **Public**, because of elasticity and global infrastructure. Private can struggle, since you are limited by your own hardware. **Hybrid** also works: keep core systems private and **burst** into public cloud when demand rises |
| **Vendor strategy and technical needs** | Do we want the best tools from several providers, or to avoid depending on one vendor? | **Multi-cloud**: for example AWS for compute, Google Cloud for AI/ML, Azure for Microsoft integration. It also gives redundancy if one cloud has an outage |

*Added note:* **multi-tenant** means many customers share the same underlying infrastructure, which is how public cloud works.

#### Quick decision guide
```mermaid
flowchart TD
    Q["What is the main need?"]
    Q -->|"Cost efficiency, scalability,<br/>global reach, fast deployment"| PU["Public cloud"]
    Q -->|"Strict data control, security,<br/>compliance"| PR["Private cloud"]
    Q -->|"Control for sensitive systems AND<br/>scalability for public-facing apps"| HY["Hybrid cloud"]
    Q -->|"Strengths of different providers,<br/>avoid vendor lock-in"| MU["Multi-cloud"]
```
