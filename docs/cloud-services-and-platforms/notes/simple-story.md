---
title: "The Simple Story"
---

[Cloud Services and Platforms](../index.md) → Notes → The Simple Story

---

# The Simple Story

## Key Concepts

### The whole course in one line
**Rent computing instead of owning it.** You pay for what you use, and you choose how much of the work the provider does for you.

```mermaid
flowchart LR
    A["Own servers<br/>big upfront cost"] --> B["Rent servers<br/>pay as you go"]
    B --> C["Choose how much<br/>to manage yourself"]
```

---

### 1. How we got here

```mermaid
flowchart LR
    A["1960s<br/>Sharing computers"] --> B["1990s<br/>Virtualisation<br/>one server, many VMs"]
    B --> C["2006<br/>AWS: rent servers<br/>in one click"]
    C --> D["2010<br/>Azure and Google Cloud"]
```

- **Cloud computing** = services delivered over the internet, paid for as you use them.
- Three key traits: **scalability** (grow when needed), **elasticity** (grow *and shrink* with usage), **on-demand** (available instantly).

---

### 2. Why it matters

| Benefit | In plain words |
|---|---|
| Cost savings | Pay for use, no big maintenance or upgrade bills |
| Fast innovation | Infrastructure is one click away, so you reach the market sooner |
| Scalability and elasticity | Handle busy and quiet periods |
| Global reach | Expand to Europe without building a data centre |
| Reliability | If one region fails, traffic moves to another |
| Security and compliance | Provider's security and certifications |

Go deeper: [Cloud Evolution & Fundamentals](../week-01-introduction-to-cloud-computing/lesson-01-cloud-evolution-and-fundamentals.md)

---

### 3. How much do you want to manage? IaaS, PaaS, SaaS

```mermaid
flowchart LR
    A["IaaS<br/>empty apartment"] --> B["PaaS<br/>furnished apartment"] --> C["SaaS<br/>hotel"]
```

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| Provider gives | VMs, storage, network | Infrastructure + runtime + patching + scaling | A finished product |
| You manage | OS, security config, everything above the hardware | Only your application code | Nothing, just use it |
| Example | Virtual machines | Elastic Beanstalk | Gmail, Zoom |

- Going from IaaS to SaaS: **more convenience, less control**.

Go deeper: [Cloud Service Models](../week-01-introduction-to-cloud-computing/lesson-02-cloud-service-models.md)

---

### Glossary
| Word | Plain meaning |
|---|---|
| Cloud computing | Renting computing services over the internet |
| Virtualisation | Running several virtual machines on one physical server |
| Scalability | Ability to grow capacity |
| Elasticity | Growing and shrinking automatically with demand |
| IaaS | You rent raw infrastructure |
| PaaS | You rent a ready platform and run your code |
| SaaS | You use a finished application |
