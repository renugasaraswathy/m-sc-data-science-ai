---
title: "Lesson 2: Cloud Service Models"
---

[Cloud Services and Platforms](../../index.md) → <span class="week-crumb">Week 1: Introduction to Cloud Computing</span> → Lesson 2: Cloud Service Models

---

# Cloud Service Models

## Key Concepts

### 1. IaaS, PaaS, SaaS

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| Provider gives | VMs, storage, network, load balancers, compute infra | Infra + security patching + runtime + environment + scaling | A complete software product, ready to use |
| You manage | Everything on top of the raw infra — OS, security config, etc. | Just write and run your application code | Nothing — you just use it |
| Analogy | Renting an empty apartment | Renting a furnished apartment | Staying in a hotel |
| Examples | Virtual machines | Elastic Beanstalk | Gmail, Zoom |
| Cloud examples | AWS EC2, Azure Virtual Machines, Google Compute Engine | AWS Elastic Beanstalk | Gmail, Zoom, Office 365, Dropbox, Salesforce |
| Typical user | A company migrating old applications that need full control of the server environment | A startup building a new web app without hiring infrastructure engineers | Companies using HR systems, email, CRM, video conferencing and file storage |

- ★ These three models define **how much the provider manages and how much you manage**.
- They are the base for later topics: cloud architecture, deployment models and cost optimisation.
- **Analogy details:**
  - **IaaS:** the building, electricity and water are provided, but inside you bring furniture, set up the rooms and maintain the interior.
  - **PaaS:** you walk in with your bag. Furniture, lights and paint are already done.
  - **SaaS:** you don't clean, repair or manage anything. You just use the room.

*Added note:* the transcripts have a few slips. "Infra as a software" means IaaS, "Elastic Beanstack" is Elastic Beanstalk, and the comparison video calls PaaS a "semi-furnished house" while the earlier video says "furnished apartment". Both mean the same: ready to live in, with the basics set up.

---

### 2. Comparing the Models: Who Manages What?

Picture the stack of layers from the hardware up to your data:

```mermaid
flowchart TD
    A["Networking"] --> B["Servers"] --> C["Storage"] --> D["Virtualisation"] --> E["OS"] --> F["Runtime"] --> G["Application"] --> H["Data"]
```

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Networking, servers, storage | Provider | Provider | Provider |
| Virtualisation | Provider | Provider | Provider |
| OS | **You** | Provider | Provider |
| Runtime (and scaling) | **You** | Provider | Provider |
| Application | **You** | **You** (your code) | Provider |
| Data | **You** | **You** | Provider (you just use the software) |
| Result | Maximum control, most responsibility | Fast development, no server management | Zero maintenance, maximum convenience |

*Added note:* the lecture says the provider "manages everything" in SaaS, but you still own your data and decide who can access it (user accounts, sharing settings). See the shared responsibility model below.

#### Choosing by priority
```mermaid
flowchart TD
    Q["What matters most to you?"]
    Q -->|"Control"| I["IaaS<br/>e.g. legacy systems with custom OS settings"]
    Q -->|"Speed of development"| P["PaaS<br/>e.g. startups with fast development cycles"]
    Q -->|"Ease of use"| S["SaaS<br/>e.g. Gmail, Zoom, Salesforce: log in and use"]
```

- ★ Most modern companies use **a combination of all three**, because each solves a different business problem.
- Housing analogy in one line: IaaS = empty apartment, PaaS = ready-to-live-in home, SaaS = hotel.

---

### 3. Shared Responsibility Model

The cloud provider and you share the work of security. The split is easy to remember:

```mermaid
flowchart LR
    subgraph P["Provider: security OF the cloud"]
        P1["Physical data centres"]
        P2["Servers and hardware"]
        P3["Networking equipment"]
        P4["Power, cooling, physical access"]
        P5["Global infrastructure"]
        P6["Virtualisation layer and hypervisors"]
    end
    subgraph C["You: security IN the cloud"]
        C1["Your data"]
        C2["Application logic"]
        C3["User management and accounts"]
        C4["Network settings:<br/>security groups, firewalls"]
        C5["Encryption settings"]
        C6["OS patching, if you manage the OS (IaaS)"]
    end
```

- ★ **Provider = security *of* the cloud. Customer = security *in* the cloud.**
- You should never worry about someone walking into an AWS data centre and unplugging a server. The provider handles that.
- **The cloud is secure, but your configuration decides whether you are.** If you accidentally make a resource public, that is your responsibility, not the provider's.

| Analogy | Cloud |
|---|---|
| A high-security apartment building: guards, CCTV, locked gates | The provider protects the building and environment |
| Inside your flat: lock your door, secure your valuables, don't leave windows open | You secure your data, accounts and settings |
| If you leave the door unlocked, you can't blame the building management | A misconfiguration is your fault |

#### Real-world example
- A company stores sensitive data in an **S3 bucket** (AWS storage). AWS secures the storage hardware and network.
- If the company sets the permissions wrongly and makes the bucket public, the data is exposed. This exact mistake has happened many times.

#### Why it matters
- It removes confusion about who handles what.
- It gives you flexibility: you decide your security settings, access policies, encryption and data protection strategy.
- How much you must handle depends on the service model (you patch the OS in IaaS, much less in PaaS and SaaS).
