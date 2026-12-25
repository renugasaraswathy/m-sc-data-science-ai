---
title: "Lesson 1: Amazon RDS vs DynamoDB (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 9: Databases (RDS and DynamoDB)</span> → Lesson 1: Amazon RDS vs DynamoDB (Live Session)

---

# Amazon RDS vs DynamoDB (Live Session)

*Source: the Week 9 live class and its slides (the slides cover the second half of the session). No recorded-lecture notes were available. There was no hands-on lab in the live class.*

## Key Concepts

### 1. Why Databases, and SQL vs NoSQL

- **Files** go in storage (for example photos and songs in S3). **Business and user information** goes in a database.

| App | In storage (S3) | In the database |
|---|---|---|
| Instagram | Photos | Captions, comments, likes |
| Amazon | Product images | Product details, customer orders, payments |
| Spotify | Songs | Playlists, user profiles |

- A **database** is an organised collection of data that can be stored, searched, updated and managed efficiently.
- **Why not Excel?** With 500 million customers and 2 billion orders, Excel can't handle the size, searching and updating are very hard, and complex queries become impossible.

| | **SQL (relational)** | **NoSQL** |
|---|---|---|
| Format | Tables (rows and columns) | Key-value or documents (JSON-like items) |
| Schema | **Fixed** | **Flexible** |
| Relationships | Yes (primary and foreign keys, **joins**) | Generally none (can be modelled, but not the strength) |
| Guarantees | **ACID** | **Eventual consistency**, very scalable |
| Typical use | Banking, orders, payments, ERP | Social media, sessions, carts, anything needing very fast reads at scale |

- AWS services: **Amazon RDS** (managed relational) and **Amazon DynamoDB** (managed NoSQL). Both are **managed services**, but built for different workloads.
- *Added note:* DynamoDB is an **AWS-only** service (like MongoDB in style, but you can't run it elsewhere). Relying on it is an example of the **vendor lock-in** from the [Week 3 lesson](../week-03-choosing-a-cloud-provider/lesson-01-why-multiple-clouds-exist-live-session.md).

---

### 2. ACID and Eventual Consistency

| Letter | Property | Meaning |
|---|---|---|
| **A** | **Atomicity** | All steps succeed or **all fail together** (0 or 1) |
| **C** | **Consistency** | A transaction moves the database from one **valid state to another** |
| **I** | **Isolation** | Simultaneous transactions don't interfere with each other |
| **D** | **Durability** | Committed data is **permanent**, even if something fails afterwards |

**Worked example (atomicity)** *(numbers added)*: Arjun has 5,000 and Pankaj has 2,000. Arjun sends 1,000. Either both steps happen (4,000 and 3,000, total still 7,000) or neither does. It must never end with Arjun debited but Pankaj not credited.

- Consistency example from class: Arjun buys the last item, so everyone then sees it as unavailable.
- *Added note:* strictly, **C** in ACID means rules and constraints always hold (the data stays valid). "Everyone sees the update at once" is the strong-consistency idea that RDS gives you in practice.

#### Eventual consistency (NoSQL)
- Data may **not be updated everywhere immediately**. A write lands on the primary copy first and other copies catch up after a short time (seconds or less). Reads are **very fast**, and the system is very **available and scalable**.
- Real examples: after a purchase, "out of stock" shows up a moment late. A new reel or product listing takes a little while to appear for others.
- ★ **Trade-off:** want **strong consistency** → RDS. Want **massive scalability and speed** → DynamoDB.
- *Added note:* DynamoDB reads are eventually consistent by default, but you can request **strongly consistent reads**, and DynamoDB also supports **transactions**. The lecturer also said this (NoSQL can do transactions and keys), but it isn't its strength. Also, the multiple copies used for this are **replicas**. **Sharding** (mentioned in class) splits the data into pieces across servers, which is a different idea.

---

### 3. Choosing: Start from the Access Pattern

★ **Database selection starts from the access pattern**, not from popularity or what you already know. A wrong choice hurts **latency, cost and scaling**.

```mermaid
flowchart TD
    A["1. List the main read and write queries"] --> B["2. Note latency and consistency needs"]
    B --> C["3. Estimate scale and traffic spikes"]
    C --> D["4. Pick RDS, DynamoDB or both"]
    D --> E["5. Validate with a small workload test"]
```

#### Quick questions from class
| Question | Answer |
|---|---|
| 50K user events per second: which style first? | **NoSQL** (DynamoDB, built for high-throughput key-based work) |
| Strong relationships and joins? | **SQL** |
| Millisecond key-based lookup (session, cart, profile by ID)? | **NoSQL** |
| What fails first at scale in SQL? | Scaling is harder (storage and compute) |
| How does ops overhead hurt a team? | Time spent patching servers, managing backups and handling failure is time **not** spent building features. Managed services reduce this |

#### Mapping queries to a database
| Query | Choice |
|---|---|
| `getUserById` (simple known-key lookup) | **DynamoDB** |
| Order + payment + invoice together | **RDS** (multi-step, transactional) |
| High-volume event writes (click streams) | **DynamoDB** |
| Reporting and analytics (aggregations, joins) | **RDS** |

★ **Database choice depends on the query pattern, not the data type.** Don't force one database to serve incompatible needs.

---

### 4. Amazon RDS

- **Relational Database Service:** managed MySQL, PostgreSQL, SQL Server and similar. AWS handles **backups, patching, monitoring and failover**.
- Fits: **orders, payments, invoices**, banking, college ERP, inventory. Teams that rely on **SQL joins**, or have an existing app on MySQL, Postgres or SQL Server.
- **Scaling:** RDS scales **vertically**, plus **read replicas** (from the slides) to spread read traffic. Writes still go to one primary. **Multi-AZ** gives availability (a standby copy), **not** read scale.
- Strong query power with moderate latency, great for relational operations and reporting.

---

### 5. Amazon DynamoDB

- Stores **items as JSON-like objects** (key-value / document). A NoSQL database, similar in idea to MongoDB.
- Fits: **session storage and user state, shopping carts, profile metadata, gaming, IoT, chat apps, low-latency API lookups at high requests per second.**
- Not ideal for **join-heavy or ad hoc analytics**.
- **Scaling:** **horizontal**, by partitioning. **On-demand capacity mode** handles unpredictable traffic by scaling up and down automatically.
- **Very low latency** for key access and very high throughput on known access patterns.

#### Primary key
| Option | What it is |
|---|---|
| **Partition key** only | One unique attribute (for example `userId`) |
| **Partition key + sort key** | Partition key picks the partition. **Sort key** orders and groups related items (for example product ID plus type, or album then track) |

- The **partition key decides where an item is stored** and spreads data and traffic. The **sort key** groups related items so they can be fetched fast.

#### Partitions and the hot-partition problem
```mermaid
flowchart LR
    R["Many requests"] --> P1["Partition: admin<br/>few requests"]
    R --> P2["Partition: customer<br/>almost all requests"]
    R --> P3["Partition: supplier<br/>few requests"]
```
- DynamoDB spreads data over many **physical partitions**. A **hot partition** is one that receives far more traffic than the others, which causes **throttling and higher latency**.
- **Bad key:** a low-variety key such as user *type* (admin, customer, buyer, supplier), or the same value (for example "admin") on every request, because most traffic piles onto one partition.
- **Better key:** a **unique value such as a user ID**, so requests spread out.
- ★ A unique key is **not an automatic guarantee**. If a few keys receive most of the traffic, they can still be hot. Good DynamoDB design is also about **distributing access evenly**.
- A student asked about limits on partition key + sort key combinations. Poor combinations lead back to hot-partition issues.

---

### 6. Comparison and Trade-offs

| | **RDS** | **DynamoDB** |
|---|---|---|
| Schema | Fixed, predefined columns | Flexible |
| Relationships | Joins, strong transactions | No traditional joins (transactions exist but aren't the strength) |
| Scaling | Vertical + read replicas (Multi-AZ is for availability, not read scale) | Native horizontal (partitioning), on-demand mode |
| Consistency | Strong (ACID) | Eventual by default |
| Latency profile | Moderate, strong queries | Very low for key access |
| Best at | Reporting, relational operations | Operational lookups, huge scale |
| Ops | Managed, you still size and scale the instance | Managed, scaling model differs |

- **Latency** = time to finish one operation (for example 10 ms). **Throughput** = work handled in a period (for example 10,000 requests per second). They are different things.
- *Added note (numbers added):* at 10 ms per request one worker finishes 100 requests per second, so 10,000 per second needs about **100 requests in flight at once** (10,000 x 0.010).
- Trade-off from the slides: **query flexibility vs predictable speed**. RDS has strong query power with some latency variability, DynamoDB gives consistent low-latency key access and very high throughput on known patterns.
- ★ **There is no winner.** The right choice depends on workload, access pattern and requirements.

| Use case | Choice |
|---|---|
| Core banking, ERP, inventory management | **RDS** |
| Shopping cart, gaming, IoT sessions, chat | **DynamoDB** |
| Marketplace / e-commerce | **Both (hybrid)** |
| Audit reporting plus live lookups | Split between SQL and NoSQL |

#### Hybrid e-commerce
```mermaid
flowchart LR
    S["E-commerce app"] --> A["RDS<br/>orders, payments, inventory"]
    S --> B["DynamoDB<br/>cart, sessions, recommendation state"]
```

#### Reporting vs operational lookup
| Workload | Best fit |
|---|---|
| **Reporting / BI**: aggregations, joins, ad hoc queries (for example a monthly sales report) | **RDS** |
| **Operational API lookup**: session or state by key (for example fetching a user at login) | **DynamoDB** |

- Rule of thumb: **page load / fast lookups → NoSQL. Transactions and relationships → SQL.** Using both in one site is normal (Amazon, Flipkart, Walmart do).
- A student noted newer **hybrid databases** offer key-value speed with ACID properties. The lecturer agreed, but for most real systems the two-database approach is still standard.

---

### 7. Managed vs Self-Managed

| | **Self-managed** (install MySQL on EC2) | **Managed** (RDS, DynamoDB) |
|---|---|---|
| Control | Maximum | Less |
| Effort | You patch, back up, handle failover | AWS does it |
| Speed to deliver | Slower | Faster |

- ★ **Industry default: managed, unless a strict constraint exists.** Managed services give faster delivery for product teams and better default reliability and observability. Self-managed gives maximum control but maximum ops burden (patching, backups, failover).
- Installing databases yourself on EC2 works fine (and you can use non-AWS databases too, as before the cloud). The course compares AWS services because it is teaching AWS.

---

### 8. Decision Tree, Design Habits and What's Next

```mermaid
flowchart TD
    A["1. Need joins and complex SQL?"] -->|Yes| R["RDS path"]
    A -->|No| B["2. Need ultra-fast key-value at huge scale?"]
    B -->|Yes| D["DynamoDB path"]
    B -->|Both patterns exist| H["3. Hybrid path"]
```

- Ask in order, and **anchor every branch to access patterns**.
- **Summary framework:** data model follows access pattern. RDS for relational integrity and SQL depth. DynamoDB for scale and low-latency key access. **Hybrid is often the practical enterprise answer.**
- ★ **Live takeaway:** access patterns drive database choice. Starting from workload behaviour makes decisions clearer, faster and more cost-effective.

- If asked to design a database, **don't answer straight away with the one you know**. Ask first:
    - What are we storing?
    - How will the app read and write it?
    - Do we need relationships and transactions?
    - How many requests, and how will it grow?
    - What latency and consistency are needed?
- In interviews and system design, **think out loud** and ask many questions.
- Who decides? Usually an **architect or principal engineer**, but developers should bring the read/write analysis and argue the case.
- ★ Design for **workload behaviour, not service popularity.**
- **Next week:** **serverless automation**: event-driven orchestration, automated workflows, and building data actions **without server management**. The database choice feeds the automation layer.
- No lab for this topic, but the assignment uses a **Lambda function that stores data in a NoSQL collection**, which is the practical way to explore it.
