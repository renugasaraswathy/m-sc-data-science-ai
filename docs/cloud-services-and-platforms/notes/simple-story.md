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

### 8. Which cloud should you pick? (Week 3)

```mermaid
flowchart LR
    A["Ask about the workload,<br/>users, laws, cost"] --> B["Match to a cloud's strength"] --> C["Accept the trade-offs"]
```

- Every cloud offers the same building blocks (a VM is **EC2** on AWS, **Virtual Machine** on Azure, **Compute Engine** on GCP). They differ in **priorities**, so there is no best cloud, only the best for the situation.

| Cloud | Strength | Typical fit |
|---|---|---|
| **AWS** | Flexibility, huge service range | Startups, internet companies |
| **Azure** | Enterprise, Microsoft and hybrid integration | Traditional companies migrating slowly |
| **GCP** | Data, analytics, ML, global network | Data and AI heavy workloads |

- Decide using **distance** (speed), **laws** (where data may live) and **outages** (backup region), plus **cost, compliance and availability**. More regions means more availability but also more complexity and cost.
- Choose for **fit** (existing systems, identity, skills), not for the cloud you already know.
- **Moving clouds** is possible but costly. Risks: **vendor lock-in** (cloud-only services like DynamoDB), **data transfer cost** (10 TB is expensive) and **downtime**. Plan early, avoid unneeded lock-in and use tools like Terraform.
- Example: a fintech startup with AI analytics, global users and a small ops team fits **GCP or AWS**, not Azure.

Go deeper: [Why Multiple Clouds Exist (Live Session)](../week-03-choosing-a-cloud-provider/lesson-01-why-multiple-clouds-exist-live-session.md)

---

### 9. Who may do what? IAM (Week 4)

```mermaid
flowchart LR
    A["Person"] --> B["User"] --> C["Group"] --> D["Policy"]
    E["Service"] --> F["Role"] --> D
```

- **Identity is the new firewall.** Most breaches come from IAM mistakes on the customer side, not from AWS failing.
- **Humans use users, services use roles.** Groups give one set of permissions to many people. Policies (JSON) allow or deny actions, and an explicit deny always wins.
- Roles give **temporary, auto-rotating credentials**, so there are no hard-coded keys to leak.
- **Least privilege:** only what is needed. Never use the root account, never share an admin account, never hard-code keys. Think about the **blast radius** if one thing is compromised.
- Worst case isn't being hacked, it's **not knowing who did what**.

Go deeper: [IAM, Identity Is the New Firewall (Live Session)](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md)

---

### 10. Running apps without falling over: EC2, scaling, load balancing (Week 5)

```mermaid
flowchart LR
    U["Users"] --> L["Load balancer"] --> E["Several EC2 servers"]
    S["Auto Scaling<br/>min, desired, max"] -.-> E
```

- **EC2** is a computer in the cloud. One server is a **single point of failure**, so prefer **a smarter architecture over a bigger server**.
- **Vertical** = bigger machine (limited). **Horizontal** = more machines (the cloud's way). Most start vertical and grow.
- **Load balancer** decides *which* server gets a request (and skips unhealthy ones). **Auto Scaling** decides *how many* servers exist, between a minimum and a maximum (the cap limits cost and abuse).
- A **security group** is the server's firewall: open only the inbound ports you need (22 SSH, 80 HTTP, 443 HTTPS).
- Worked example: each server handles 40 users. 100 users need 100 / 40 = 2.5, so **3 servers**. Auto Scaling adds the third and the balancer shares the load.
- Demo recipe: launch (public IP) → connect → install Node.js → write `app.js` → open port 80 → `sudo node app.js` → browse to the IP → **terminate** it.

Go deeper: [EC2, Scaling and Load Balancing (Live Session)](../week-05-compute-and-virtualization/lesson-01-ec2-scaling-and-load-balancing-live-session.md)

---

### 11. How things connect: VPC networking (Week 6)

```mermaid
flowchart LR
    I["Internet"] --> G["Internet gateway"] --> W["Public subnet<br/>web server"] --> D["Private subnet<br/>database"]
```

- A **VPC** is your private, isolated network in the cloud (a gated society). **Subnets** split it up, a **route table** says where traffic goes, a **CIDR** range sets the IP addresses.
- **Compute runs the app, the network connects it.** A running EC2 is not automatically reachable.
- **Public subnet** = its route table has a route to the **internet gateway**. An instance is reachable only with **public IP + route to IGW + security group allowing it**.
- **NAT gateway** = private resources can go **out** to the internet, nobody can come **in**.
- **Security group** = instance firewall (allow only, stateful, think *ports*). **NACL** = subnet firewall (allow and deny, stateless, numbered rules, think *IP ranges*). Inbound traffic meets the NACL first, then the security group.
- **Two-tier design:** web in a public subnet, database in a private subnet that accepts the DB port only from the web server's security group.
- Debug in order: running → public IP → route table → IGW → security group → NACL → app port.
- Worked example: a `/16` range holds 2^16 = 65,536 addresses, a `/24` subnet holds 2^8 = 256, and AWS keeps 5 per subnet, so 251 are usable.

Go deeper: [VPC and Cloud Networking Fundamentals (Live Session)](../week-06-cloud-networking-and-vpc/lesson-01-vpc-and-cloud-networking-fundamentals-live-session.md)

---

### 12. Same app everywhere: containers, registries, Kubernetes (Week 7)

```mermaid
flowchart LR
    A["Dockerfile"] --> B["Image"] --> C["Registry (ECR)"] --> D["Containers<br/>dev, QA, prod"]
    E["Kubernetes"] -.-> D
```

- **Environment drift** = "works on my machine": the versions and settings differ between dev, QA and prod.
- A **container** packs the app with everything it needs (a sealed lunchbox). **Dockerfile** → build → **image** → run → **container**. Build once, run the same image everywhere.
- Containers **share the host's kernel**, so they are lighter and faster than virtual machines (which each carry a full OS).
- A **registry** stores images (GitHub is for code, a registry is for images). `docker push` uploads, `docker pull` downloads. ECR is AWS's registry.
- **Kubernetes** is not a VM. It is an **orchestrator**: it schedules containers onto nodes, heals failed ones, scales and does rolling updates. Control plane = API server, scheduler, controller manager, etcd. Each node = kubelet, kube-proxy, pods.
- Pipeline: code → CI build → image → ECR → Kubernetes → users. Rollback is easy with image tags.
- Demo recipe: build → run locally → create ECR repo → `aws configure` → log in → tag → push → on EC2 pull and run. On a server prefer an **IAM role** over stored keys.
- Example: you ask Kubernetes for 3 pods and one crashes. Only 2 run, so the controller starts a new one to get back to 3.

Go deeper: [Docker, Containers, ECR and Kubernetes (Live Session)](../week-07-containers-and-kubernetes/lesson-01-docker-containers-ecr-and-kubernetes-live-session.md)

---

### 13. Where do files live? Cloud storage and S3 (Week 8)

```mermaid
flowchart LR
    A["Upload"] --> B["S3 bucket"] --> C["Event"] --> D["Process"] --> B
```

- Apps need **persistent storage**. Keep files in a central store, not on one server (single point of failure, hard to share, storage and compute can't scale separately).
- **Block** (EBS) = disks for VMs and databases. **File** (EFS) = shared folders. **Object** (S3) = millions of images, videos and backups.
- An S3 **object** = data + metadata + unique **key**, kept in a **bucket**. It is flat (the console only *shows* folders) and used through an API.
- **Durability** (data stays safe, S3 is designed for eleven nines) is not **availability** (you can reach it right now).
- **Ingestion:** **batch** = scheduled, large, higher latency, good for analytics. **Event-driven** = triggered at once, small, low latency. Most systems use both.
- Storage can **drive computation**: an upload triggers processing (for example a Lambda function). A **data lake** holds raw structured and unstructured data for analytics.
- Worked example (eleven nines): 10^7 objects x 10^-11 loss per object per year = 10^-4 lost a year, about one object every 10,000 years.

Go deeper: [Cloud Storage and Amazon S3 (Live Session)](../week-08-cloud-storage-and-s3/lesson-01-cloud-storage-and-amazon-s3-live-session.md)

---

### 14. Where does the data live? RDS vs DynamoDB (Week 9)

```mermaid
flowchart LR
    A["Access pattern"] --> B{"Joins and<br/>transactions?"}
    B -->|Yes| C["RDS (SQL)"]
    B -->|No, fast key lookups at scale| D["DynamoDB (NoSQL)"]
    B -->|Both| E["Use both"]
```

- Files go in storage (S3). Business and user data go in a **database**.
- **SQL (RDS):** tables, fixed schema, joins, **ACID**, scales vertically. Best for orders, payments, banking, reporting.
- **NoSQL (DynamoDB):** key-value items, flexible schema, **eventual consistency**, scales horizontally with very low latency. Best for sessions, carts, gaming, IoT, chat.
- **ACID** = Atomicity (all or nothing), Consistency (valid to valid), Isolation (no interference), Durability (committed is permanent).
- **Choose from the access pattern**: list the reads and writes, then latency and consistency, then scale, then pick RDS, DynamoDB or both, then test.
- DynamoDB key design: **partition key** spreads data, **sort key** groups related items. A bad key causes a **hot partition**.
- Managed services (RDS, DynamoDB) remove patching and backup work. Self-managed on EC2 gives more control and more effort.
- Worked example (atomicity): A has 5,000 and B has 2,000. Sending 1,000 gives 4,000 and 3,000, total 7,000. Either both steps happen or neither.
- Worked example (latency vs throughput): 10 ms per request means one worker does 100 requests per second, so 10,000 per second needs about 10,000 x 0.010 = 100 requests in flight.

Go deeper: [Amazon RDS vs DynamoDB (Live Session)](../week-09-databases-rds-and-dynamodb/lesson-01-rds-vs-dynamodb-live-session.md)

---

### 15. Code that runs only when needed: serverless and Lambda (Week 10)

```mermaid
flowchart LR
    A["Event<br/>(upload, API call, schedule)"] --> B["Lambda function runs"]
    B --> C["Result / logs"]
    B -.-> D["Stops. You pay only for the run"]
```

- **Serverless** = you write the code, AWS manages servers and scaling. Servers still exist, you just don't run them. Analogy: **taxi vs own car**.
- Use it for **rare, small, event-driven** work. Steady, heavy work is cheaper on servers or containers.
- **Lambda** is AWS's function service. Pick runtime, memory, code, and a **trigger** (S3, API Gateway, DynamoDB, EventBridge schedule). Golden rule: **events drive execution, not machines.**
- Lifecycle: event, AWS allocates an environment, runs the code, returns, then freezes or terminates. Limits to remember: about 15 minutes per run, and a possible cold start.
- Demo: S3 upload triggers a Lambda that logs the file name to CloudWatch.
- Worked example: 10 uploads a day, 1 s each = 10 s of work in 86,400 s = about 0.012 % of the day, so an always-on EC2 server is idle about 99.99 % of the time.

Go deeper: [Serverless Computing and AWS Lambda (Live Session)](../week-10-serverless-and-lambda/lesson-01-serverless-computing-and-aws-lambda-live-session.md)

---

### 16. See it and pay less: monitoring and cost (Week 11)

```mermaid
flowchart LR
    A["Metrics<br/>(what)"] --> B["Logs<br/>(why)"]
    B --> C["Alarm<br/>(act)"]
    C --> D["Fix and optimise"]
```

- **CloudWatch** = monitoring (metrics, logs, alarms). **CloudTrail** = auditing (who did what, when, from where).
- **Alarm** fires when a metric crosses a threshold (pick it from the normal pattern, for example 80 %). Actions: notify, scale, run Lambda.
- Cost tools: **billing dashboard**, **Cost Explorer** (filter by service, region, tag), **Budgets** (alerts only, they don't stop resources).
- Cost depends on pricing model: EC2 = uptime, Lambda = executions, S3 = storage, requests and transfer.
- **Tags** (project, team, environment) let you split a shared bill.
- Five rules: **remove, right-size, scale, choose pricing, monitor.**
- Worked example: Cost Explorer shows 10K, 10K, 10K, then 28K, which is (28 - 10) / 10 = 180 % up, so filter by service to find why. Budget ₹50,000: alerts at 80 % = ₹40,000 and 100 % = ₹50,000.

Go deeper: [Monitoring and Cost Optimization (Live Session)](../week-11-monitoring-and-cost-optimization/lesson-01-monitoring-and-cost-optimization-live-session.md)

---

### 17. Shipping safely and often: DevOps and CI/CD (Week 12)

```mermaid
flowchart LR
    A["Code + commit + push"] --> B["Build"]
    B --> C["Test"]
    C --> D["Deploy<br/>Dev, Staging, Prod"]
    D --> E["Monitor"]
    C -.->|"Fails: stop"| A
```

- **DevOps** is a culture (dev and ops together, automate, learn from failure), not a tool or job title. **CI/CD** = continuous integration, then continuous delivery or deployment.
- Old way: manual copying, changes overwritten, slow. New way: every push triggers the same automated build, test and deploy, and every change is tracked.
- **Git** (version control) is not **GitHub** (hosting and collaboration). Flow: clone, branch, commit, push, pull request, tests, review, merge to `main`, pipeline.
- Tools: **GitHub Actions** (YAML in `.github/workflows/`), **GitLab CI** (`.gitlab-ci.yml`), **Jenkins** (self-hosted, `Jenkinsfile`).
- **Fail fast**: one failed test stops the pipeline.
- Release strategies: **blue-green** (two environments, instant rollback, double cost), **rolling** (one instance at a time), **canary** (small share of users first).
- Demo: a push to `main` runs `pytest` on a fresh Ubuntu runner. A wrong test goes red, the fix goes green.
- Worked example (canary): 1,000,000 users, 5 % = 50,000, then 20 % = 200,000, then 100 %. A problem at 5 % touches only 50,000 users.

Go deeper: [DevOps, CI/CD Pipelines and GitHub Actions (Live Session)](../week-12-devops-and-cicd/lesson-01-devops-cicd-pipelines-and-github-actions-live-session.md)

---

### 18. Build the cloud from code: Terraform (Week 13)

```mermaid
flowchart LR
    A["init"] --> B["validate"] --> C["plan<br/>(preview)"] --> D["apply"] --> E["destroy"]
```

- **Infrastructure as Code**: describe resources in files, so builds are repeatable, versioned, reviewable and automatable. Manual console work is inconsistent, slow and untraceable.
- **Declarative** (say the end state, as in Terraform) beats **imperative** (list every step, as in scripts).
- **Drift** = the real cloud differs from the code because of manual edits.
- Building blocks: **provider** (plugin that talks to AWS and others, `hashicorp/aws`), **resource** (EC2, S3, VPC, IAM user), **module** (reusable package).
- **State** (`terraform.tfstate`) is Terraform's memory. Use **remote state** (S3) with **locking** for teams, and keep state out of Git.
- ★ Never `apply` without reading `plan`. Always `destroy` practice resources.
- Worked example: typing `instance_count = 100` instead of 1 makes the plan end "100 to add, 0 to change, 0 to destroy", so you stop before paying. Deepti asks 1 and Abhirami 10, so 1 + 10 = 11 instances exist.
- The course in one line: architecture, networking, security, containers, serverless, monitoring, CI/CD and IaC combine as **automation plus system thinking**.

Go deeper: [Infrastructure as Code with Terraform (Live Session)](../week-13-infrastructure-as-code-and-terraform/lesson-01-infrastructure-as-code-with-terraform-live-session.md)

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
| IAM | The service that controls who can do what in an AWS account |
| Least privilege | Give only the permissions that are needed |
| Blast radius | How far damage spreads if one part is compromised |
| Security group | A firewall for a server: which ports and sources may connect |
| AMI | The machine image (OS template) an EC2 instance starts from |
| Load balancer | Spreads requests across healthy servers |
| Auto Scaling | Adds or removes servers automatically between a minimum and maximum |
| VPC | A private, isolated virtual network inside the cloud |
| Subnet | A smaller section of a VPC, public or private |
| CIDR | The notation that sets an IP address range, such as 10.0.0.0/16 |
| Internet gateway | The VPC's connection to the public internet |
| NAT gateway | Lets private resources reach the internet outbound only |
| NACL | Subnet-level firewall with allow and deny rules |
| Environment drift | The same code behaving differently because each environment differs |
| Docker image / container | The packaged template / a running instance of it |
| Dockerfile | The text file of steps to build an image |
| Container registry | A central store for images (ECR, Docker Hub) |
| Orchestrator | Software that runs and heals many containers across machines (Kubernetes) |
| Pod | The smallest Kubernetes unit, running one or more containers |
| Object storage / bucket | Storage of data as objects with keys, held in a container called a bucket |
| Durability vs availability | Data stays safe over time / data can be reached when needed |
| Data lake | A central store of raw structured and unstructured data for analytics |
| SQL / NoSQL | Table-based relational databases / flexible key-value or document databases |
| ACID | Atomicity, Consistency, Isolation, Durability: the guarantees of relational transactions |
| Eventual consistency | Copies of data catch up after a short delay |
| Partition key / sort key | The key that spreads items across partitions / the key that orders related items |
| Hot partition | One partition getting far more traffic than the others |
| Serverless | You write code, the provider runs the servers and scaling; pay per use |
| Lambda | AWS function service that runs code when an event triggers it |
| Trigger / event source | What starts a Lambda (S3, API Gateway, DynamoDB, EventBridge) |
| Metric / log / alarm | A measurement / a timestamped record / a rule that reacts to a threshold |
| CloudWatch | AWS monitoring: metrics, logs, alarms |
| CloudTrail | AWS audit record of API calls (who, what, when, where) |
| Cost Explorer / Budgets | Cost charts and filters / spend limits with alerts (alerts do not stop resources) |
| Cost tag | A label (project, team, environment) used to split costs |
| Right-sizing | Choosing a resource size that matches real usage |
| DevOps | Culture and practices joining development and operations, with automation |
| CI/CD | Continuous integration, then continuous delivery or deployment |
| Git / GitHub | Version-control tool / platform that hosts repositories and runs Actions |
| Pull request | A request to merge a branch into `main`, with review and tests |
| Pipeline / workflow | Automated build, test and deploy steps (a YAML file in GitHub Actions) |
| Blue-green / rolling / canary | Release strategies: two environments / one instance at a time / small share of users first |
| Infrastructure as Code | Defining cloud resources in code files that a tool builds |
| Terraform | Multi-cloud IaC tool using the HCL language |
| Provider / resource / module | Plugin that talks to a platform / thing Terraform creates / reusable package of config |
| State file | Terraform's record of what it has built (keep it private, use remote state in teams) |
| Plan / apply | Preview changes / make the changes |
| Infrastructure drift | Real resources differing from code because of manual changes |
| Region | A geographic location with cloud data centres |
| Committed-use discount | A lower price in return for a long-term usage commitment |
| Observability | Seeing inside a system through logs, metrics and traces |
