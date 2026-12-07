---
title: "Lesson 3: The Well-Architected Framework (Six Pillars)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 2: Cloud Architecture & Design Principles</span> → Lesson 3: The Well-Architected Framework (Six Pillars)

---

# The Well-Architected Framework (Six Pillars)

## Key Concepts

### 1. What the framework is and why it exists

- A way to **design, review and continuously improve** cloud systems using proven best practices. Introduced by **AWS**, but the ideas are universal.
- **Why it exists:** teams kept hitting the same problems: apps that worked small but broke under growth, security added late (rework), manual fragile operations, and costs creeping up unseen. AWS studied thousands of customer workloads and found most problems were **architectural blind spots**, not cloud services failing.
- ★ Key idea: **balance**. You can't judge a system by one metric (just performance or cost). If **one pillar is weak, the whole architecture is fragile**. A system can be very secure but hard to operate, or very fast but too costly.
- How it's used: structured questions per pillar during **design discussions, architecture reviews, migrations and after incidents**, to find risks and prioritise fixes. It builds a culture of *continuous* improvement, not one-time design.

```mermaid
flowchart TD
    W["Well-architected<br/>cloud system"] --> O["Operational excellence"]
    W --> S["Security"]
    W --> R["Reliability"]
    W --> P["Performance efficiency"]
    W --> C["Cost optimisation"]
    W --> U["Sustainability"]
```

| Pillar | Focus |
|---|---|
| Operational excellence | Operate, monitor and improve systems over time |
| Security | Protect data, systems and assets |
| Reliability | Recover from failures, meet availability expectations |
| Performance efficiency | Use resources effectively as demand changes |
| Cost optimisation | Control and optimise cloud spend |
| Sustainability | Minimise environmental impact |

---

### 2. Security, Reliability and Cost Optimisation

#### Security pillar
- Protect **data, systems and identities**. Follows the **shared responsibility model**: provider secures the underlying infrastructure, **you** secure what you deploy on it.
- Four parts:
    - **Identity**: **least privilege**, so users and services get only the permissions they truly need.
    - **Data protection**: encrypt **at rest** (stored) and **in transit** (moving). Managed key services protect and rotate keys.
    - **Infrastructure protection**: network isolation, private endpoints, firewalls, DDoS protection.
    - **Detection and response**: logs, monitoring and alerts to spot unusual activity early.
- ★ Security is stronger when **built in from the start**, not added later.

#### Reliability pillar
- Keep operating correctly when components fail. Use **redundancy, automation and recovery strategies** (see Lesson 2).
- **Change management** matters: automated deployments, **infrastructure as code** and controlled rollouts cut outages caused by human error.
- Two metrics, both set by **business requirements**, not technical preference:

| Metric | Question it answers |
|---|---|
| **RTO** (Recovery Time Objective) | How **quickly** must the system recover? |
| **RPO** (Recovery Point Objective) | How much **data loss** is acceptable? |

#### Cost optimisation pillar
- Use resources effectively so money isn't wasted.
    - **Right-sizing**: over-provisioning feels safe but wastes money.
    - **Demand-based scaling**: scale down when demand drops, up when it rises.
    - **Pricing models**: providers offer several, which cut cost when used correctly.
    - **Storage optimisation**: move older data to cheaper storage.
- ★ Cost optimisation is **not a one-time exercise**.
- Together: security reduces risk, reliability protects revenue and trust, cost optimisation keeps it sustainable. **Balance all three**, don't maximise one.

*Added note:* the transcript says "Data production". It means data **protection**.

---

### 3. Operational Excellence, Performance Efficiency and Sustainability

| Pillar | Core ideas |
|---|---|
| **Operational excellence** | Run systems efficiently and keep improving. **Automate** over manual work (manual doesn't scale and causes errors): provisioning, backups, recovery. **Observability**: expose **metrics, logs and traces**, otherwise troubleshooting is guesswork. Assume failures will happen: fast detection, effective response, **post-incident reviews** so it doesn't repeat |
| **Performance efficiency** | Use the **right resources, not more, not less**. Appropriate performance, not maximum. Pick the right compute, storage and network. Use **stateless services, caching, asynchronous processing**. Encourage **experimentation**: test configurations, measure, keep optimising. **Managed services** often give better performance with less operational work |
| **Sustainability** | Reduce environmental impact. Over-provisioned and **idle** resources use energy for no value. **Autoscaling and serverless** use resources only when needed. **Data lifecycle management**: archive or delete unused data. Organisations now track **carbon impact** next to cost and performance |

- Operational excellence = run and improve well. Performance efficiency = use resources wisely as you scale. Sustainability = responsible and future-ready.

*Added note:* the transcript says "ideal resources". It means **idle** resources.
