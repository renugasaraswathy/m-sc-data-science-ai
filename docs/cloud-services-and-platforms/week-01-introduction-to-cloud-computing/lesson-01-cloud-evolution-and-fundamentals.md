---
title: "Lesson 1: Cloud Evolution & Fundamentals"
---

[Cloud Services and Platforms](../../index.md) → <span class="week-crumb">Week 1: Introduction to Cloud Computing</span> → Lesson 1: Cloud Evolution & Fundamentals

---

# Cloud Evolution & Fundamentals

## Key Concepts

### 1. Cloud Evolution

```mermaid
flowchart LR
    A["1960s<br/>Sharing Computers"] --> B["1990s<br/>Virtualisation<br/>(one physical server → multiple VMs)"]
    B --> C["2006<br/>AWS — renting servers,<br/>one-click provisioning, no upfront costs"]
    C --> D["2010<br/>Microsoft Azure,<br/>Google Cloud"]
```

| Era | What happened | Why it mattered |
|---|---|---|
| **1960s** | Computers were huge and very expensive, so organisations could not buy many. **Time sharing**: many people shared one computer, each getting a small slice of time | ★ The first spark of cloud computing: sharing a powerful resource |
| **1990s** | **Virtualisation** (VMware): one physical server runs several virtual machines (VMs) | No need to buy a new physical server for every application. Cheaper, more flexible, more efficient |
| **2006** | **AWS** launched. For the first time, companies could *rent* servers over the internet | Need a server at 2 a.m.? Click a button and it is ready in seconds. Before, you needed a data centre, an IT team and expensive hardware |
| **2010** | Cloud adoption exploded: **Azure** and **Google Cloud** launched | Companies saw cloud as the future, not a trend |

*Added note:* virtualisation itself is older than the 1990s (it was used on mainframes). VMware made it common on ordinary servers.

#### Cloud is everywhere today
- Watching Netflix, booking an Uber, saving a file on Google Drive or Dropbox: all cloud.
- AI models are trained on cloud GPU clusters.
- Banking, healthcare, gaming, education and entertainment all run on it.

#### The Uber analogy
| Buying a car | Using Uber |
|---|---|
| You pay for maintenance, repairs, fuel and insurance | You pay only when you need a ride |
| You own it, so it is your problem | You don't own it, so no repair worries |
| = buying and running **your own servers** | = **cloud**: use servers only when you need them |

#### Startup example
- A new startup that had to buy physical servers might spend **millions upfront** (the lecturer's figure was 20 million, as an illustration).
- With cloud they can start with a couple of dollars, scale up as users grow and pay only for what they use.

---

### 2. Cloud & Key Traits

#### What is Cloud Computing
- Delivery of cloud services over the internet
- Pay for what you use — instead of physically maintaining servers, you rent them when you need them
- Increasing capacity is easy
- The services include servers, storage, databases, networking, analytics, AI tools and more, from providers such as Amazon, Microsoft and Google.
- ★ **Computing as a utility**, like electricity or water: turn it on when you need it, off when you don't.

#### Key Traits
- **Scalability** — expand as needed
- **Elasticity** — scale up or down based on usage
- **On-demand service**

| Trait | Meaning | Example | Analogy |
|---|---|---|---|
| **Scalability** | Grow to handle more load when needed | A website with 100 users gets featured on Instagram and 1 lakh people arrive. Your own servers crash because they can't grow. In the cloud you add more virtual servers | Adding more chairs in a restaurant when more customers arrive |
| **Elasticity** | Scale **up and down automatically** with real-time demand | Diwali or New Year sales bring 5 to 10 times the usual traffic. Capacity rises for the sale, then falls, so you don't pay for extra when you don't need it | A rubber band: stretches under pressure, returns to size afterwards |
| **On-demand self-service** | Get resources yourself, instantly | Earlier: raise a ticket, wait for approval, procurement and installation (days or weeks). Now: log in, click, ready in seconds | Ordering on Swiggy or Zomato instead of calling the restaurant |

- ★ **Scalability** is the ability to grow. **Elasticity** is growing *and shrinking* automatically as demand changes.

#### The three traits working together
```mermaid
flowchart LR
    A["Office rush hour:<br/>thousands of users"] --> B["Servers scale up"]
    B --> C["Late night:<br/>few users"]
    C --> D["Servers scale down"]
    D --> E["App stays fast,<br/>cost stays low"]
```
- Example: a ride-booking app. Peak hours need many servers, late night needs few. The cloud adjusts both ways, so you save money and users stay happy.

---

### 3. Why Cloud Matters Today

```mermaid
flowchart TD
    W["Why Cloud Matters Today"]
    W --> C["Cost Savings:<br/>pay for what you use — no huge<br/>maintenance/upgrade costs"]
    W --> F["Fast Innovation:<br/>infra available instantly, one click away<br/>— faster speed to market"]
    W --> S["Scalability & Elasticity"]
    W --> G["Global Reach:<br/>e.g. expanding to Europe doesn't require<br/>setting up physical data centres"]
    W --> R["Reliability & Availability:<br/>if one region goes down, traffic routes<br/>to another — fewer outages"]
    W --> SC["Security & Compliance"]
```

| Driver | The old way | With cloud |
|---|---|---|
| **Cost savings** | Buy, maintain and upgrade servers, and pay a big IT team. Millions upfront | **Pay-as-you-go**: no upfront cost, no hardware failures to handle, no data centre |
| **Fast innovation** | Setting up infrastructure for a new product took weeks or months | Need a server, database, load balancer or AI/ML tool? One click each. Experiment and ship faster |
| **Scalability and elasticity** | A big sale (say 20 times usual traffic) crashes the systems | Resources scale up automatically and scale down afterwards: smooth performance, no downtime |
| **Global reach** | A data centre in every new country | Providers already have data centres worldwide, so you reach international users with better performance and **lower latency** |
| **Reliability and high availability** | Hard and expensive to build | Highly **fault tolerant**: if one server fails another takes over, and if one region goes down traffic moves to another |
| **Security and compliance** | You build it all yourself | Providers invest billions in security. Important for banking, healthcare and e-commerce |

- ★ The customer still has security responsibilities. See the [shared responsibility model](lesson-02-cloud-service-models.md).

#### Real-world examples
- **COVID-19 remote work:** video calls, file sharing and messaging all ran on the cloud. Companies already on cloud adapted quickly, and those relying on physical data centres struggled. Cloud became a necessity, not an option.
- **Fintech startup:** serving customers across India with its own servers and data centres would take months and millions of rupees. On cloud it can launch in days, scale automatically and pay only for use. This is why almost every startup today is born on the cloud.

---

### 4. Why the Cloud Exists: the Problem-First View (live class)

★ The lecturer's main point: cloud did not appear because servers got faster or hardware got cheaper. It appeared as a **response to business problems that could no longer be solved the old way**. Cloud is not just "server rental", it lets a business **move at the speed of its ideas**.

#### Problem 1: You must predict the future
- A company expects **10,000 users a day** and, to be safe, builds for **1 lakh (100,000)**. Is that safe? Either way it loses:

```mermaid
flowchart TD
    P["Plan infrastructure<br/>in advance"] --> A["Traffic jumps to 1 million"]
    P --> B["Traffic is only 20,000"]
    A --> A1["Slow or crashing system → customers leave → brand damage"]
    B --> B1["80% of servers idle → money wasted → awkward questions from leadership"]
```

- ★ Old infrastructure planning needed **accurate future prediction**, and the future is rarely accurate. **Cloud removes the need to be right in advance**: capacity follows real demand, not guesses.

#### Problem 2: The hidden timeline
- Before cloud, *buying* servers was not the same as *using* them: ordering, shipping (weeks), setup (days), then network and security work. Often 2 to 3 weeks or more.
- What if your idea succeeds **faster than your infrastructure is ready**? That is a business disaster, not a technical one.
- Cloud fixes it: infrastructure is available **before you need it**, provisioning takes **minutes**, scaling follows **demand**.

#### Problem 3: Humans don't scale like software (Netflix)
- Netflix has global users, constant feature releases and almost **zero tolerance for downtime**. A lag or outage during a binge (for example a big season launch) costs a lot.
- It could not work if people had to buy servers each time usage changed or plan capacity by hand for every experiment. Not because servers are bad, but because **human-managed infrastructure can't keep up with that speed**.
- **Chaos Monkey**: Netflix deliberately breaks parts of its own system to see how fast it recovers. Cloud made it **safe to try, fail and try again**.
- ★ Cloud enables **continuous experimentation without fear**, which is how modern products survive.

#### Problem 4: The people cost
- How many engineers does a company need just to patch servers, monitor, respond to incidents, manage backups and handle failures? Is that creating business value, or only **preventing disaster**?
- Cloud lets **small operations teams** focus on application logic, data and users, because many failures are handled at platform level.
- ★ Cloud reduces **human cognitive load**, not just hardware load. Buying hardware is easy. Having enough skilled people to run it well is the hard part.

#### Problem 5: Failure is certain
```mermaid
flowchart LR
    A["Before cloud:<br/>one data centre"] --> B["Hardware fails → full outage<br/>→ days to repair or replace"]
    C["With cloud:<br/>many regions and facilities"] --> D["Failure assumed,<br/>design works around it"]
```
- No matter how good the architect, systems fail. In cloud, failure is treated as **normal, not shameful**.
- ★ Cloud doesn't prevent failure. It **assumes failure and designs around it**, giving a resilient infrastructure. See [Week 2](../week-02-cloud-architecture-and-design-principles/lesson-02-reliability-performance-and-trade-offs.md).

#### The trade-off (cloud is not magic)
| What you get | What you give up |
|---|---|
| Speed | Some **control** |
| Flexibility | **Dependency on the provider** |
| Lower operational burden | A different, more complex **pricing model** |

#### The one-sentence answer
- *What problem does cloud primarily solve?* It **reduces the operational burden** so teams can focus on their application and business logic. Any problem a provider can manage on your behalf (scaling, billing, automation while you're offline, global reach) is a reason for a cloud service to exist.
- Summary of why cloud exists: **businesses face uncertainty, demand is unpredictable, humans don't scale like software, and speed beats perfection.**
- Services keep multiplying because each new one takes over another load. Providers now offer hundreds, and each new market trend (streaming, analytics, AI) brings new services.

#### Practical points from the live class
- **Cloud is not mandatory for survival.** Many legacy companies still run mostly on-premises, and some use only one or two cloud services. Cloud makes things easier, not the only way.
- **Legacy example (healthcare):** a US healthcare records system, more than 10 years old on physical servers, ran fine, but most effort went into **maintenance rather than new features**. The team realised the operational load was the blocker and began migrating to the cloud (for example onto AWS **EC2**). Companies in this half-way state are **hybrid**.
- **Startups often start fully on cloud**, with no hardware of their own.
- **Migration:** providers offer many dedicated migration services (the lecturer said about 12 on AWS, with equivalents on Azure and GCP), which shows how many companies are moving.
- **Backups:** a fully cloud company can still control its data. Providers have services that **automate backups**, covered in later modules.
- **If cloud is so reliable, why do big apps (like Instagram) still go down?** Cloud still runs on **physical data centres**, and hardware can be damaged, replaced or stuck. Rarely, a whole **region** has a serious outage (it has happened on AWS and Azure), and every app in that region is affected for a while. Providers keep building more data centres and stronger infrastructure, and apps can reduce the risk by using more than one region.
- **Will AI/ML replace cloud jobs?** The lecturer's view (a Amazon engineer of 5+ years): automation makes the work easier but doesn't replace humans. Even heavily automated AI services, such as Amazon's Rufus shopping assistant, still needed **engineers to update and oversee them**.
- **Why cloud for a Data Science / AI course?** Data and AI tools (for example Snowflake, Databricks) are themselves built on cloud, AI and ML. Whatever the role, cloud knowledge helps you solve problems with less operational load, which is why it is an elective here.
- **Coming next in the live class:** service models (how much control you give up for how much convenience). Later modules: providers, then AWS services, then Kubernetes among other topics.

*Added note (lecturer's figures, not verified):* the lecturer said AWS grew from about 150 to **400+ services**, and mentioned a news item about AWS and Google launching **"4,000 data centres in India"**. AWS lists over 200 services, and 4,000 data centres looks like a slip. Treat both as rough, and check the current numbers before using them.

*Added note:* the lecturer used Netflix's Chaos Monkey only as a one-line example. It is a real tool Netflix built for this purpose, and the idea is usually called **chaos engineering**.
