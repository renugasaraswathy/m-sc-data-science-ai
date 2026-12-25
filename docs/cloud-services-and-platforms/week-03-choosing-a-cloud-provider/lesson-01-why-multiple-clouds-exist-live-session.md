---
title: "Lesson 1: Why Multiple Clouds Exist (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 3: Choosing a Cloud Provider</span> → Lesson 1: Why Multiple Clouds Exist (Live Session)

---

# Why Multiple Clouds Exist (Live Session)

*Source: the Week 3 live class only. No recorded-lecture notes were available for this week, so these notes cover just what was taught live.*

## Key Concepts

### 1. The Big Question: Why Doesn't One Cloud Win?

- Compute, storage and databases exist on **every** cloud. So why do companies actively choose different ones?
- ★ Every major cloud can do roughly the same things, but each is **built with different priorities**. The session was about **strategy and trade-offs**, not memorising services.
- Last week's question was *how much responsibility do you want?* This week's is *why are there several giants?* It is a **design philosophy** question, not a competition.
- Analogy: different vehicles all move you, but not all are built for the same road.
- Beginners assume "cloud is cloud, all identical". That is a **half-truth**: the core idea is the same, what each cloud optimises is not.

```mermaid
flowchart LR
    G["Same goal:<br/>run workloads in the cloud"] --> A["AWS<br/>flexibility"]
    G --> B["Azure<br/>enterprise stability"]
    G --> C["GCP<br/>data and performance"]
```

---

### 2. Cloud Is Physical: Where Should Your System Run?

The cloud is real buildings and data centres around the world. If your users are only in India, should the system run only in India, only in the US, or both? ★ It depends, and three things drive the answer:

| Factor | Why it matters |
|---|---|
| **Distance** | Distance affects **speed** (latency). Run close to your users |
| **Laws** | Data protection and compliance rules (healthcare, finance, government) may require data to stay **inside the country**. India has such rules too |
| **Outages** | A disaster at one data centre hits **availability**. A backup in another region protects customers |

- A sensible pattern from the class: **primary region local, backup in a different region**.
- This is why providers invest billions in global infrastructure.

---

### 3. Service Equivalence: Same Idea, Different Names

| Idea | AWS | Azure | GCP |
|---|---|---|---|
| Virtual machine | EC2 instance | Virtual Machine | Compute Engine |

- Virtual machines, storage, databases and networking exist on all three. The function is the same, only the **names and the way you manage them** differ.
- ★ Strong cloud engineers **don't memorise names**, they learn the **patterns**. Once you understand the idea, moving between clouds is easy.
- When a client asks which cloud to use, **ask questions first**, then decide.

---

### 4. How Each Cloud Grew (Strengths and Positioning)

| Cloud | Grew by serving | Known for |
|---|---|---|
| **AWS** | Startups and internet companies | Flexibility, a huge range of services, fast experimentation. "A giant toolbox" |
| **Azure** | Enterprises, especially those already on **Microsoft products** or running a **hybrid** set-up (part on-premises, part cloud) | Governance, identity, enterprise integration. "The bridge for traditional companies" that want to migrate slowly or keep both |
| **GCP** | Google's own needs: search, YouTube, big data | Performance, analytics, global networking, ML-friendly services |

- ★ **No cloud is "best". There is only best for the situation.** Requirements and project background decide.
- Don't favour a cloud just because you know it. Even AWS staff sometimes look outside AWS when it serves the customer better. The aim is a smooth result for the customer, not loyalty to a vendor.

---

### 5. Cost, Compliance and Availability: Business Decisions

At this point cloud choice stops being purely technical.

```mermaid
flowchart TD
    D["Cloud decision"] --> C["Cost"]
    D --> P["Compliance"]
    D --> V["Availability"]
```

| Pillar | Key point |
|---|---|
| **Cost** | Everyone watches cost, however large the company. Pay-as-you-go sounds cheap but **bad decisions get expensive fast**: a forgotten instance left running keeps billing. Use billing alerts and triggers |
| **Compliance** | Healthcare, finance and government have strict rules. ★ A compliant cloud does **not** make your application compliant. You still have to meet the rules yourself |
| **Availability** | More regions → faster for more users and a backup if one fails, but **more complexity and higher cost** |

- ★ **You can't optimise everything at once.** Architecture is choosing your priorities.
- Why doesn't every bank pick the same cloud? Because of **existing systems, identity tools, compliance history and team skills**. Cloud choice is about **fit**, not features.

#### Who does what
```mermaid
flowchart LR
    S["Stakeholders<br/>state the needs"] --> A["Architects<br/>decide the trade-offs<br/>and which cloud or service"]
    A --> D["DevOps<br/>automate it"]
    D --> E["Cloud engineers<br/>build it"]
```

---

### 6. Compute: Where Most Cloud Problems Start

- Scaling, cost spikes and performance issues almost always trace back to **compute** (the virtual machines running your application).
- Same idea everywhere, different philosophy:

| | AWS (EC2) | Azure | GCP |
|---|---|---|---|
| Compute flavour | Many instance types and endless options for experimentation | Strong enterprise integration and hybrid focus | **Custom machine types** for high performance |

- Don't ask "which cloud is best?". Ask:
    - What **workload** am I running?
    - Do I need **CPU-heavy** or **memory-heavy** compute?
    - Is it **AI / ML**?
    - Is it **cost-sensitive**?
- Once these are answered, the cloud choice becomes obvious.
- The wider module (compute, databases and so on) is covered in more depth in later weeks.

---

### 7. Worked Scenario: The Fintech Startup

**Requirements:** fast growth, AI analytics, global users, a **small operations team**.

| Cloud | Fit | Reason |
|---|---|---|
| **GCP** | Strong | Data, AI analytics and global scale |
| **AWS** | Strong | Global reach and scaling are all there, with a very wide service range |
| **Azure** | Weak | No enterprise or legacy integration is needed |

- The class voted mostly for GCP, with AWS close behind. Both are acceptable. With **only** AI analytics, GCP would be the clear choice.
- *Added note:* the lecturer first said "GCP or AWS", then said "GCP or Azure", then said Azure would **not** fit. The consistent answer, and the reasoning given, is **GCP or AWS, not Azure**.
- Some situations call for **all three** clouds. Beyond the big three there are also Alibaba Cloud, Oracle Cloud and DigitalOcean, which target particular needs. The big three lead because they have been around longest.

#### Real reasons companies chose their cloud (from the class)
| Cloud | Reason given |
|---|---|
| Azure | Integrating data across multiple databases, using Microsoft services, existing services |
| AWS | Microservice scalability |
| GCP | Analytics and ML, lower cost than Azure, **committed-use discounts** (long-term commitment for a lower price), the Vertex AI suite and GPUs |

- ★ When you join a team, don't just ask "why AWS?". Ask **why this cloud for this problem**: "We use Azure. What do we integrate with?" or "We do data analytics. Why not GCP?"

---

### 8. Migrating Between Clouds (Q&A)

**Question:** I start on AWS (EC2, S3). A year later I want to move to Azure. Is it possible, and what are the risks?

- ★ **Yes, it is possible and common.** It takes real **effort** (rewiring), and most organisations start on one cloud and move later.

| Risk | What it means |
|---|---|
| **Vendor lock-in** | Using cloud-specific services (for example **DynamoDB**, AWS's NoSQL database, similar in spirit to MongoDB) means you can't move that part as it is, because the service exists only on that provider |
| **Data transfer cost** | Moving large data across clouds is billed. Small data is fine, **10 TB** is expensive |
| **Downtime / availability** | Migrating region by region leaves only **one active region** at a time. If it fails there is no backup to redirect users to |

- **Mitigation:** plan early. A good architect advises **avoiding tightly cloud-specific services** from the start, keeps dependencies low, and uses tools like **Terraform** to make moves easier.
- Migration tools give an **ETA** before you start, so you can decide whether the timeline is acceptable. Faster services cost more, so speed depends on your budget and priorities.

#### SLA during a migration
- Asked: whose SLA applies if something fails mid-migration, AWS or Azure?
- *Added note:* the lecturer's answer was loose. The standard position is that each provider's SLA covers only the **availability of its own services**, and neither promises how long your migration takes or covers a failure caused by your migration plan. **Migration risk sits with you**, so plan the cut-over, keep a rollback path, and use the tool's ETA to set expectations.

---

### 9. Practical Points

- **Redshift Serverless "SubscriptionRequiredException" error** (AWS says the Access Key ID needs a subscription): the account hasn't **activated the service** yet. Open the AWS console → Redshift → Redshift Serverless, enable it and accept the terms. It is **not** an IAM or access-key permission problem. Also check the **region** you are using. It works on free credits, but **terminate resources when done**, since usage is still charged.
- **Certifications (AWS):** levels run Foundational (Cloud Practitioner) → Associate → Professional (plus Specialty). This 13-week elective prepares you for **Cloud Practitioner**.
    - AWS **Skill Builder** has free practice and a free learning badge for Cloud Practitioner, so you needn't pay for the exam first.
    - Then aim for **Associate**. If you already have cloud experience, jump straight to Associate. Don't leap to Professional.
    - For **data engineering** roles, Associate is a fair level. Higher certifications give an edge to people with little work experience competing with experienced engineers.
    - The college is not expected to provide exam vouchers (the lecturer's understanding, not confirmed).

---

### 10. Summary and What's Next

- ★ Strong cloud engineers **understand patterns, trade-offs and positioning** (which cloud for which problem), not service names.
- If a team favours a cloud just because it knows it, take responsibility for suggesting the one that **solves the project's problem**.
- **Next week (Week 4): security.** A few AWS services will be picked and studied in depth, including access control and protection from disasters.
