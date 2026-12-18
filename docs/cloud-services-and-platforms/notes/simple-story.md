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

### 0. How to learn this course (Week 0)

```mermaid
flowchart LR
    A["Recordings<br/>the what"] --> B["Live sessions<br/>the why"] --> C["Assignments<br/>check understanding"]
```

- Don't expect to understand everything on the first watch. **Confusion is a sign you are learning.**
- When something breaks, don't act first (beginner) or search a tutorial first (intermediate). **Ask first** (professional): what failed, what changed, which assumption is wrong?
- Most cloud failures come from **wrong assumptions, copied architectures and misunderstood responsibility**, not from missing tools.
- The plan: why cloud → the three providers → a deep dive into AWS → containers → databases → DevOps and Terraform, with cost and monitoring along the way.

Go deeper: [Course Orientation (Live Session)](../week-00-orientation/lesson-01-course-orientation-live-session.md)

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
- **Why it really exists:** not faster servers, but problems the old way couldn't solve: you had to **predict demand** in advance (too little crashes, too much wastes money), servers took **weeks** to arrive, **people** couldn't scale like software, and **failure** was certain. Cloud takes over the operational burden so teams focus on their product. The price: less control, provider dependency and a new pricing model.

**Worked example (the "predict demand" problem)**
- Formula: utilisation = used capacity / built capacity; idle = 1 - utilisation
- A company expects 10,000 users a day and, to be safe, builds for 100,000 (10x the forecast).
- Traffic turns out to be only 20,000: 20,000 / 100,000 = 20% used, so **80% of the servers sit idle** (money wasted).
- Traffic jumps to 1 million instead: 1,000,000 / 100,000 = 10x the capacity, so the system is slow or crashes.
- Either way the old way loses. In the cloud capacity follows real demand, so you don't need to be right in advance.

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
- Pick by priority: **control** → IaaS, **speed of development** → PaaS, **ease of use** → SaaS. Most companies mix all three.

---

### 4. Who keeps it safe? The shared responsibility model

```mermaid
flowchart LR
    A["Provider<br/>security OF the cloud<br/>buildings, hardware, network"] --- B["You<br/>security IN the cloud<br/>data, accounts, settings"]
```

- Like a secure apartment block: the building is guarded, but **you lock your own door**.
- A storage bucket left public by mistake is **your** problem, not the provider's.

Go deeper: [Cloud Service Models](../week-01-introduction-to-cloud-computing/lesson-02-cloud-service-models.md)

---

### 5. Where does the cloud run? Deployment models

| Model | What it is | Pick it when |
|---|---|---|
| **Public** | Shared provider infrastructure (AWS, Azure, Google Cloud) | You want low cost, scale and speed |
| **Private** | Dedicated to one organisation | You need strict control, security or compliance |
| **Hybrid** | Public + private, connected | Sensitive data stays private, public-facing apps scale |
| **Multi-cloud** | Several public providers | You want the best tool from each and no lock-in |

- Easy to mix up: **hybrid mixes environments, multi-cloud mixes providers**.
- Choose using four questions: **cost, security and compliance, scalability, vendor strategy**.

Go deeper: [Cloud Deployment Models](../week-01-introduction-to-cloud-computing/lesson-03-cloud-deployment-models.md)

---

### 6. Cloud in the real world, and where it is heading
- **Uses:** training AI models on rented GPUs, handling data from millions of IoT devices, and running web and mobile apps that scale up and down with demand.
- **Case studies:** Netflix (scale and global delivery), Uber (real time, low latency), Dropbox (storage and syncing).
- **Trends:** serverless, AI plus cloud, edge computing, Kubernetes and containers, green cloud, industry-specific clouds.

Go deeper: [Real-World Applications, Case Studies & Trends](../week-01-introduction-to-cloud-computing/lesson-04-real-world-applications-and-trends.md)

---

### 7. How to design for the cloud (Week 2)

```mermaid
flowchart LR
    A["Expect failure"] --> B["Scale out, automatically"] --> C["Balance the trade-offs"] --> D["Review against the six pillars"]
```

- **Scale:** vertical = a bigger machine, horizontal = more machines (the cloud's favourite). **Elasticity** = grow *and shrink* automatically.
- **Stay up:** **high availability** = back online fast (most systems). **Fault tolerance** = no visible downtime (costly, only for critical systems). Reliability means *design for failure*.
- **Share safely:** **multi-tenancy** serves many customers on one system, so it needs isolation and limits on noisy neighbours.
- **Be fast:** pick the right compute and storage, keep network calls few, cache, load balance. Scalability is not the same as performance.
- **Trade-offs:** speed, cost, resilience and simplicity pull against each other, so there are no perfect designs, only justified ones.
- **Six pillars** (AWS Well-Architected): operational excellence, security, reliability, performance efficiency, cost optimisation, sustainability. Azure and Google have their own versions of the same ideas (Google adds **SRE**: measured reliability with error budgets).
- **Cross-cloud rules that never change:** design for failure, automate, prefer managed services, stay stateless, secure everything, watch cost, observe, think global.

Go deeper: [Scalability, Availability & Multi-tenancy](../week-02-cloud-architecture-and-design-principles/lesson-01-scalability-availability-and-multi-tenancy.md), [Reliability, Performance & Trade-offs](../week-02-cloud-architecture-and-design-principles/lesson-02-reliability-performance-and-trade-offs.md), [Well-Architected Framework](../week-02-cloud-architecture-and-design-principles/lesson-03-well-architected-framework-six-pillars.md), [Azure & Google Frameworks and Cross-Cloud Principles](../week-02-cloud-architecture-and-design-principles/lesson-04-provider-frameworks-and-cross-cloud-principles.md)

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
| Shared responsibility | Provider secures the cloud, you secure what you put in it |
| Public cloud | Shared provider infrastructure, pay as you go |
| Private cloud | Infrastructure used by one organisation only |
| Hybrid cloud | Public and private cloud working together |
| Multi-cloud | Using several public cloud providers |
| Vendor lock-in | Depending so much on one provider that switching is hard |
| Serverless | You write functions, the cloud runs them and handles the servers |
| Edge computing | Processing data near the device instead of in a distant data centre |
| Container / Kubernetes | A packaged application / the tool that runs and manages many of them |
| Horizontal / vertical scaling | Add more machines / make one machine bigger |
| High availability | Designed to recover quickly, so it is up most of the time |
| Fault tolerance | Keeps running with no visible interruption when a part fails |
| Multi-tenancy | Many customers sharing one system, with their data kept separate |
| Noisy neighbour | One tenant using so much that others slow down |
| RTO / RPO | How fast you must recover / how much data loss is acceptable |
| SRE, SLI, SLO | Google's way of measuring reliability: what you measure, and the target |
| Error budget | How much failure is acceptable |
| Stateless | The app keeps no data itself, so any copy can serve any request |
| Observability | Seeing inside a system through logs, metrics and traces |
