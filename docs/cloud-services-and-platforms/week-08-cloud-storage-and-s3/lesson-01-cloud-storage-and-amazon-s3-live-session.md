---
title: "Lesson 1: Cloud Storage and Amazon S3 (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 8: Cloud Storage and S3</span> → Lesson 1: Cloud Storage and Amazon S3 (Live Session)

---

# Cloud Storage and Amazon S3 (Live Session)

*Source: the Week 8 live class and its slides. No recorded-lecture notes were available for this week. This was a theory session with no demo.*

## Key Concepts

### 1. Why Storage Exists

- Netflix stores movies, LinkedIn stores resumes and profile images, Instagram stores millions of photos and videos. They can't rely on one server's hard drive: they need storage that is **scalable, reliable and accessible**.
- **Storage** permanently saves data so it can be retrieved later. Without it, a photo you upload today is gone tomorrow: no photos, videos, backups or documents.
- Cloud applications generate data constantly: user uploads, logs, transactions, images, videos, backups. ★ Storage isn't optional, it's fundamental to almost every application.
- Where should an app keep large volumes of images and video? Not the local server disk (hard to scale and share), not a network file system, not a database (too heavy). ★ **Cloud object storage.**

#### Why not just store files on the application server?
- **Single point of failure:** if the server fails or is replaced, the only copy is gone or unreachable.
- **Hard to share:** if a user uploads to server 1, servers 2 and 3 don't have the file (so you'd need extra syncing). A **central store such as S3** solves this.
- **Tight coupling of storage and compute:** you can't scale them independently. Needing more CPU would force you to buy storage you don't need, and the other way round.
- ★ **Modern cloud architecture separates compute and storage.** Companies prefer cloud storage for availability, accessibility, elasticity, cost and scalability.

---

### 2. Three Types of Storage

| | **Block** | **File** | **Object** |
|---|---|---|---|
| Organises data as | Fixed-size blocks | Files in folders (a hierarchy) | Individual **objects** |
| AWS example | **EBS** | **EFS** | **S3** |
| Best for | OS disks, virtual machines, databases | Shared files that several servers need to access | Millions of images, videos, backups, data files |

- Each type solves a different problem. **Choose by requirement**: block for an EC2 disk, file for a shared folder, object for huge amounts of unstructured data.

---

### 3. Object Storage and Amazon S3

- **Amazon S3 (Simple Storage Service)** is the best-known object store. Data is kept as **objects**, each containing:

| Part | Meaning | Example (`profile.jpg`) |
|---|---|---|
| **Data** | The content itself | The image |
| **Metadata** | Information describing it | Type, size, upload date |
| **Unique identifier (key)** | How you find it inside the bucket | The object key |

- **Bucket** = the container. **Object** = a stored item. The **key is unique within the bucket**, and you use it to retrieve the object.
- **Flat, not a file system:** S3 has no real folders. The console **shows** folders for convenience, but each object is a key with a long name (for example a path-like key). It is accessed through an **API**.
- *Added note:* the lecturer called an object "a JSON object". It is better to think of it as **data + metadata (key-value pairs) + a key**, not a JSON document. The "key and value" idea is the same.

```mermaid
flowchart LR
    U["User"] --> B["Browser"] --> I["Internet"] --> A["AWS cloud"]
    subgraph R["Region"]
        S["S3 bucket<br/>objects: image1, log1, data"]
    end
    A --> S
```

#### Characteristics
| Property | Meaning |
|---|---|
| **Massive scalability** | Practically unlimited. No attaching disks as you grow |
| **Durability** | The chance stored data **remains intact** over time. S3 is designed for **99.999999999% (eleven nines)**, through redundant storage |
| **Availability** | Whether the data can be **accessed when you need it** |
| **Cost-efficiency** | **Storage classes** priced by how often you access the data |

- **Durability vs availability** (key analogy): you give Avinash a key. *Durability* = after 20 or 30 years he still has it. *Availability* = whenever you ask for it, he hands it over. A service can keep data safe yet be briefly unreachable.
- Worked example (eleven nines) *(Added note: calculation added)*: store 10,000,000 (10^7) objects. At a loss probability of 10^-11 per object per year, you'd expect 10^7 x 10^-11 = 10^-4 objects lost a year, which is about **one object every 10,000 years**.

#### S3 vs a traditional file system
| | File system | S3 |
|---|---|---|
| Structure | Hierarchical folders | **Flat** objects with keys |
| Attached to | A single server | Accessed over an **API** from anywhere |
| Scaling | Limited, hard to share | Virtually unlimited |

- Imagine thousands of servers each writing logs to their own disks: very hard to manage. One central bucket is far simpler.

#### Where S3 is used
- **Data lakes**, backup storage and logs, machine-learning datasets, **static website hosting** (HTML sites).
- A **data lake** is a centralised repository that holds large amounts of **structured and unstructured data in its original format**, ready for analytics, logging and backups. S3 is a common home for one.

---

### 4. Data Ingestion Pipelines

- **Data ingestion** = collecting data from different sources and bringing it into a storage or processing system, often straight into S3.
- Sources: application logs, IoT devices, user uploads, streaming data, batch exports.

| | **Batch ingestion** | **Event-driven ingestion** |
|---|---|---|
| When | At **scheduled intervals** (nightly, daily, weekly) | **Immediately** when an event occurs |
| Data size | Large volumes together | Small units |
| Latency | Higher | **Low** |
| Suits | **Analytics** workloads | **Real-time** systems |
| Examples | Nightly database export, daily analytics logs, weekly backups | A file upload, an application event, a system log |

- **Modern architectures combine both:** event-driven for small, immediate work, batch for backups and bulk analytics.

#### Example: image-processing pipeline
```mermaid
flowchart LR
    A["User uploads image"] --> B["Stored in S3"] --> C["Event triggers processing<br/>(for example a Lambda function)"] --> D["Processed image stored back in S3"]
```
- Benefits: **scalable storage, event-based automation, cost-efficient** (you pay for processing only when something arrives).

#### Why S3 suits data workflows
- Virtually unlimited capacity, high durability, cost-efficient storage classes, integrates with analytics tools, and supports both batch and event-driven pipelines. Widely used in modern data engineering.

---

### 5. Live Takeaway and What's Next

- ★ **Storage is not just for saving data. In cloud architectures it actively drives computation**: uploads trigger workflows, data lakes power analytics, event-driven pipelines react to new data. Storage becomes a core part of application logic.
- Logs kept in S3 can later be analysed to understand behaviour. Stored data can feed reports and business insight.
- **Next week:** cloud **databases**: types of cloud databases, relational vs NoSQL, and managed database services in AWS (see [the next lesson](../week-09-databases-rds-and-dynamodb/lesson-01-rds-vs-dynamodb-live-session.md)). This joins compute, storage and databases into a complete architecture.
