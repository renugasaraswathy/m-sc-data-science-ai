---
title: "Lesson 1: EC2, Scaling and Load Balancing (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 5: Compute and Virtualization</span> → Lesson 1: EC2, Scaling and Load Balancing (Live Session)

---

# EC2, Scaling and Load Balancing (Live Session)

*Source: the Week 5 live class and its slides. No recorded-lecture notes were available for this week. The class was about 30 minutes of theory and a live demo.*

## Key Concepts

### 1. What Is Compute, and Why One Big Server Isn't the Answer

- **Compute = processing power.** It is the "brain" of an application (storage is the memory). It runs websites, APIs, databases, ML models, recommendation engines.
- Question: from 100 users to 1 million, do you choose a **powerful server or a smarter architecture**? ★ **A smarter architecture.**
- Restaurant analogy: before a festival rush you don't hire one superstar chef. You pre-prepare, add a floor (scale), optimise, and hire more staff.
- **A bigger server still fails:** hardware fails, traffic is unpredictable, software crashes, maintenance needs downtime, and a powerful server can still be flooded by **bot traffic**.
- ★ **A single machine is a single point of failure.** Use one only for something with a small, limited audience (such as a portfolio site).
- What happens to one EC2 instance when traffic jumps from 100 to 50,000 users:

```mermaid
flowchart LR
    A["Traffic spike"] --> B["CPU overload"] --> C["Memory exhaustion"] --> D["Application crash"] --> E["Revenue loss"]
```

- ★ **Failure comes from poor architecture, not lack of hardware.** The real problem is **availability + scaling + resilience**, not raw power. Even WhatsApp goes down briefly now and then.

---

### 2. Vertical vs Horizontal Scaling

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| What | A **bigger** machine (more CPU, RAM) | **More** machines, load spread across them |
| Limit | Hardware limit | Almost unlimited |
| Failure | Single point of failure | If one fails, others carry on |
| Cost / effort | Simpler and cheaper at first | More to set up, better resilience |
| Analogy | One strong building (limited floors) | An apartment complex (add more buildings) |

- **Use vertical when** you know your maximum demand and it is modest (a local gym app with at most ~30-40K users). **Use horizontal for** huge or unpredictable demand (Netflix, Hotstar).
- ★ Most teams **start vertical** and move to horizontal as they grow. Switching later is possible: scale the big server down and add more servers.
- Analogy: one famous wrestler builds your house vs 100 workers. If the wrestler is injured, work stops.
- Why Netflix prefers horizontal: **fault tolerance** (if some servers fail the rest serve traffic), **high availability**, **elastic capacity** and **cost optimisation**. This is the foundation of cloud-native design.
- *Added note:* the lecturer called this "fault tolerance". Strictly, surviving a server loss with a brief blip is **high availability**; true fault tolerance means no visible interruption at all (see [the HA vs fault tolerance notes](../week-02-cloud-architecture-and-design-principles/lesson-01-scalability-availability-and-multi-tenancy.md)).

---

### 3. Load Balancer (ELB)

- Without one, all requests hit one server even if you have many (like 8 waiters but only one working). The load balancer is the **receptionist** who sends each request to a suitable server.
- **Elastic Load Balancer (ELB) does:** distribute traffic across instances, **send only to healthy instances** (and flag unhealthy ones), work with Auto Scaling, enable **zero downtime**.
- **It does not:** make your application faster or fix bad code. It is a **traffic police, not a road-widening project**.
- Distribution methods include round robin, random and least load.

| | **Application Load Balancer (ALB)** | **Network Load Balancer (NLB)** |
|---|---|---|
| Works at | Application level (HTTP/HTTPS) | Network level |
| Best for | Websites and APIs | Very high performance, low latency (for example gaming) |

- *Added note:* the lecturer said the NLB sends players to the nearest regional game server. Choosing the nearest **region** is normally done with DNS-based routing (for example Route 53), not by the NLB itself.

---

### 4. Auto Scaling

- Why: you can't scale by hand every day when demand swings (100 users one day, 1 million the next, such as a Hotstar match). ★ **Humans sleep, auto scaling doesn't.**
- You set three numbers:

| Setting | Example | Meaning |
|---|---|---|
| **Minimum** | 2 | Always at least this many running |
| **Desired** | 4 | The target count now |
| **Maximum** | 10 | Never go above this |

- It adds instances when traffic rises, **removes** them when it falls, and **replaces failed instances automatically**.
- **Why a maximum?** Cost and abuse. A bot or malicious script could keep hitting the site and push the count (and your bill) up. Teams set a sensible max (often 6 to 8 in industry), and **raise an alert** when the count gets high so they can check for an attack and block that traffic.
- *Added note:* the lecturer described auto scaling as "vertical scaling increasing". It is **horizontal**: it adds and removes **instances**, not CPU or RAM on one machine.

#### Auto scaling vs load balancer (interview favourite)
| | Auto Scaling | Load Balancer |
|---|---|---|
| Job | Changes **how many** servers exist | Decides **which** server gets each request |

**Worked example** (each server can take at most 40 users)
- 50 users, 2 servers: the balancer splits the load, for example 30 + 20. No scaling needed.
- 100 users: 100 / 40 = 2.5, so **3 servers** are needed. Auto Scaling adds the third; the balancer then shares the load (for example 40 + 40 + 20).
- *Added note:* the lecturer's live numbers for this example were muddled, so this is a recalculation with the same idea.

---

### 5. Putting It Together: Production Architecture

```mermaid
flowchart TD
    U["Users"] --> IG["Internet gateway"]
    IG --> LB["Load balancer"]
    subgraph VPC["VPC (virtual private cloud)"]
        LB --> A["EC2 in Zone A"]
        LB --> B["EC2 in Zone B"]
        ASG["Auto Scaling group<br/>adds or removes instances"] -.-> A
        ASG -.-> B
    end
    M["Monitoring and alerts"] -.-> VPC
```

- A typical startup stack: **EC2 + load balancer + Auto Scaling + security groups + monitoring**. EC2 is never used alone.
- **Subnets** split the VPC into public and private parts. **Availability zones** are separate data-centre locations.
- *Added note:* the lecturer's example used Zone A, B, C as "India, Australia, USA". Availability zones are separate data centres **inside one region** (for example Mumbai). Different countries are different **regions**.
- **What if traffic is twice your design limit (2 million vs 1 million)?** First check **monitoring**: is it a bot attack or real users? If real, raise the Auto Scaling min and max. If not, block that traffic (for example with security group rules).
- **Startup story:** day 1: 50 users, day 3: 10,000, day 60 (viral): 500,000. Without scaling it crashes, with scaling it grows.

---

### 6. EC2 Basics

- **EC2 (Elastic Compute Cloud)** = a computer in the cloud. No hardware, no data centre, launched in minutes. Run websites, APIs, databases, back ends, ML, Docker containers. How much you manage yourself is your choice (IaaS-style).
- Why it matters: a site that works on your laptop isn't reachable by others until it is deployed on a server they can reach.
- **AMI (Amazon Machine Image):** the template for the machine's OS (Amazon Linux, Ubuntu, Windows, Red Hat). Check that your choice is **free-tier eligible**.
- **Instance type** `t3.micro`: 2 vCPU, 1 GB memory. Free-tier friendly.
- **Key pair:** used to log in over SSH. Choose **PEM** (OpenSSH) or **PPK** (for PuTTY), and keep the file safe.
- **Security group:** a **firewall controlling who can reach your server**.
    - **Inbound rules:** traffic allowed *into* the server, by protocol, port and source.
    - **Outbound rules:** traffic allowed out.
    - Source "anywhere" opens a port to everyone. "My IP" limits it to you. Port 22 = SSH, port 80 = HTTP, port 443 = HTTPS.
- **Public vs private instance:** a private one has **no public IP** and isn't exposed to the internet (typical for databases and application servers). A **bastion** instance is a public stepping stone for reaching private ones.

---

### 7. Live Demo: Deploy a Node.js App on EC2

#### Free-credit account notes
- New accounts get about **$100 credit at sign-up**, plus up to **$100 more** for exploring services (usable for 6 months, for eligible services only). After that, upgrade or **delete resources and the account** to avoid bills.
- Sign-up needs email verification, a card (debit or credit; some are rejected) and **ID verification** (for example Aadhaar). Mismatched addresses can cause trouble later, so fix them. Don't enable auto-pay. Pick the **Mumbai (ap-south-1)** region.
- Use an **IAM user** for daily work (see [the IAM lesson](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md)). The console UI changes often, so understand the **why**, not the click path.

#### Steps
```mermaid
flowchart TD
    A["Launch instance<br/>AMI, t3.micro, key pair,<br/>public IP, security group"] --> B["Connect<br/>EC2 Instance Connect in browser"]
    B --> C["Update and install Node.js"]
    C --> D["Write app.js"]
    D --> E["Open port 80 inbound"]
    E --> F["Run the app, browse to the public IP"]
    F --> G["Terminate the instance"]
```

1. **Launch** the instance, enabling **auto-assign public IP** (in the network settings). A default or VPC setup may leave it private and then you get no public IPv4 to connect to.
2. **Connect** from the console's **Connect** button (the fastest way).
3. **Update and install**: `sudo dnf update -y`, then `sudo dnf install nodejs -y`. Check with `node -v` and `npm -v`. (**npm** = Node's package manager, for libraries beyond built-ins.)
4. **Create the app:** `mkdir demo-app`, `cd demo-app`, `nano app.js`. Save in nano with **Ctrl+O, Enter**, exit with **Ctrl+X**.

```javascript
const http = require("http");
const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/html" });
  res.end(`
    <h1>Hello BITS Students</h1>
    <h2>Node.js running on AWS EC2</h2>
  `);
});
server.listen(80, () => {
  console.log("Server running on port 80");
});
```

5. **Open the port.** Security group → **Inbound rules → Edit** → add **HTTP, port 80, source anywhere**. Without this the page won't load, even though the app is running. If your app listens on another port (for example 8181), open that port instead.
6. **Run it:** `sudo node app.js` (**sudo** because port 80 is privileged). Browse to `http://<public-IP>` (use **http**, not https).
7. After editing the code you must **stop (Ctrl+C) and re-run** the app for changes to show.
8. **Terminate** the instance when done: **Instance state → Terminate**. Terminating avoids charges and saves your credit.

- The class voted between two things to deploy. **Node.js was chosen** for the live demo.

| Feature | Apache | Node.js |
|---|---|---|
| Type | Web server | Runtime environment |
| Best for | Static websites | Dynamic applications |
| Language | HTML/CSS | JavaScript |
| Setup | Very easy | Easy |
| Real-world use | Company websites | APIs, backend services |
| Learning focus | Infrastructure | Application + infrastructure |

#### Option 1 (homework): Apache
1. Install: `sudo yum update -y`, then `sudo yum install httpd -y`
2. Start: `sudo systemctl start httpd`
3. Start on every reboot: `sudo systemctl enable httpd`
4. Check: `sudo systemctl status httpd`
5. Create the page: `sudo nano /var/www/html/index.html` with a simple HTML page ("Hello BITS Students, this Apache website is running on EC2")
6. Open `http://<public-IP>` (port 80 must be open in the security group)
- Other ways to get code onto the server: upload files directly, pull from **S3**, or connect from the command line with the AWS tools.

---

### 8. Live Takeaways

- ★ **Availability matters more than one powerful server.** Three small servers beat one large one.
- Never use EC2 alone: pair it with a load balancer, auto scaling, security groups and monitoring.
- Always **terminate** what you aren't using. Running instances keep charging, so terminating is the most important last step (EC2 → Instances → select → Instance state → Terminate).
- Quick glossary from the slides: **EC2** = the cloud server where the app runs. **Security group** = the virtual firewall controlling who can reach it. **Custom ports** = the channels where an app receives traffic (for example 80 or 3000). **Node.js** = the runtime that executes JavaScript on the server.
- **Next week:** how networking design controls security and performance (VPC).
