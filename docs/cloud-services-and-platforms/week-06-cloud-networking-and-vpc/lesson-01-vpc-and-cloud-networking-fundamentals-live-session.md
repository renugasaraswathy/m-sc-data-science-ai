---
title: "Lesson 1: VPC and Cloud Networking Fundamentals (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 6: Cloud Networking and VPC</span> → Lesson 1: VPC and Cloud Networking Fundamentals (Live Session)

---

# VPC and Cloud Networking Fundamentals (Live Session)

*Source: the Week 6 live class and its slides. No recorded-lecture notes were available for this week.*

## Key Concepts

### 1. Why Networking Matters

Creating resources is only half the job. You must also decide how they talk to each other and how users reach them. Three ideas:

| Idea | Meaning |
|---|---|
| **Traffic flow** | How data moves from one resource to another |
| **Exposure** | Which resources can be reached from the internet or other systems (public vs private) |
| **Isolation** | Keeping resources separate so they don't all have unrestricted access to each other |

- Example: a public website must receive user requests, but its database usually should **not** be reachable from the internet.
- ★ **Compute runs the application, the network connects it.** A running EC2 instance is **not** automatically reachable. Like a laptop that is on but not connected to Wi-Fi. "Running" only means the virtual machine is up.
- Two typical failures to debug:
    - A website on EC2 can't be opened, even though the app runs → check security group, route table, network ACL, public IP, listening port.
    - An EC2 app can't reach its RDS database → does the database allow traffic from the app, and is the network path right?

---

### 2. VPC and Its Components

- A **VPC (Virtual Private Cloud)** is a **private, isolated virtual network inside a public cloud**, where you control networking, security and connectivity. Analogy: a **gated society**.
- Why: without it everything sits in one big shared network, so security risk rises, traffic can't be isolated and the design gets messy. Like departments (finance, HR, engineering) that shouldn't all access each other.

| Component | Job | Analogy |
|---|---|---|
| **VPC** | The overall isolated network | The IT park / gated society |
| **Subnet** | A smaller section of the VPC (public or private) | A building / neighbourhood |
| **CIDR** | Defines the **IP address range** of the VPC or subnet | The blocks (A to D) available in the society |
| **Route table** | Decides **where traffic goes** | Road signs |
| **Internet gateway (IGW)** | Connects the VPC to the public internet | The society's main gate |
| **NAT gateway** | Lets **private** resources start **outbound** internet connections without being reachable from outside | A courier who fetches things for you but can't walk into your flat |
| **Security group (SG)** | **Instance-level** virtual firewall | The lock on each apartment |
| **Network ACL (NACL)** | **Subnet-level** firewall | The security checkpoint for the neighbourhood |
| **VPN gateway** | Connects an on-premises network to the VPC | |
| **VPC endpoint** | Private access to AWS services without using the public internet | |

```mermaid
flowchart TD
    I["Internet"] --> IGW["Internet gateway"]
    subgraph VPC["VPC (CIDR range)"]
        IGW --> RT1["Route table"]
        subgraph PUB["Public subnet"]
            W["Web EC2"]
        end
        subgraph PRI["Private subnet"]
            D["RDS database"]
        end
        RT1 --> W
        W --> D
        N["NAT gateway<br/>in the public subnet"] --> IGW
        D -.-> N
    end
```

- ★ Interviewers rarely ask "what is a VPC". They ask you to **explain it with an analogy or draw a design** (for example web server + database).

**CIDR, with numbers** *(Added note: the numbers were not given in class, this is standard AWS behaviour)*
- A `/16` range such as `10.0.0.0/16` holds 2^(32-16) = **65,536** addresses. A `/24` subnet such as `10.0.1.0/24` holds 2^8 = **256**. AWS reserves 5 addresses in each subnet, so **251** are usable.

---

### 3. Public vs Private

#### What makes a subnet public?
- ★ A subnet is public when its **route table has a route to the internet gateway** (a default route, `0.0.0.0/0` → IGW). Not the CIDR range, not a public IP on its own.
- A **private subnet** has **no direct route** to the IGW. Its resources may use a **NAT gateway** for outbound traffic.

#### What makes an instance actually reachable? (all three needed)
```mermaid
flowchart LR
    A["Public IP"] --> D["Reachable from the internet"]
    B["Route to internet gateway"] --> D
    C["Security group allows the traffic"] --> D
```
- Remove any one and it is **not reachable**. (A public IP with no route is like a pool with no road to it.) The application must also listen on the right port, and the NACL must not block it.

#### Misconceptions
- **Public does not mean insecure** (Amazon.com is public). **Private does not mean safe** (a private resource with everything allowed is still unsafe). Security depends on configuration.
- **CIDR is not exposure.** The IP range doesn't decide whether something is reachable.
- **NAT is outbound only.** It does not give inbound access.

---

### 4. Security Group vs Network ACL

| | Security group | Network ACL |
|---|---|---|
| Level | **Instance** (resource) | **Subnet** |
| Rules | **Allow** only | **Allow and Deny** |
| Evaluation | All rules are evaluated | Rules checked in **number order** (lowest first) |
| State | Stateful: reply traffic is automatically allowed | **Stateless**: you must also allow the **return** traffic/ports |
| Typical use | Which **ports** and sources may reach the instance (22, 80, 443; allow 443 from the load balancer) | Blocking a **malicious IP range** |

- **Order on the way in:** traffic hits the **NACL first** (subnet boundary), then the **security group** (instance).
- Example of NACL use: one IP keeps trying to log in with many passwords daily. You can't deny a specific IP in a security group, but a NACL can **deny** it.
- Remember: **SG = ports, NACL = IP ranges (and explicit denies).**
- *Added note:* the stateful/stateless point is from the slides and class remarks. It is the usual follow-up question.

---

### 5. How a Request Travels (the Facebook walkthrough)

```mermaid
flowchart TD
    U["User"] --> DNS["DNS: domain to IP"]
    DNS --> IGW["Internet gateway"]
    IGW --> RT["Route table"]
    RT --> NACL["Network ACL"]
    NACL --> SG["Security group"]
    SG --> EC2["EC2 web server"]
    EC2 --> PIP["Private IP network"]
    PIP --> IRT["Internal route table"]
    IRT --> DSG["Database security group"]
    DSG --> DB["RDS database"]
    DB --> R["Response back to the user"]
```

| Component | Facebook analogy |
|---|---|
| User | You opening Facebook in a browser |
| DNS | Finds the IP address of facebook.com |
| Internet gateway | The front door that accepts internet traffic |
| Route table | Decides which subnet or server gets the request |
| Network ACL | Subnet-level filter that blocks unwanted traffic (bots, bad IPs) |
| Security group | Personal firewall on each web server |
| EC2 | The web or application server processing the request |
| Private IP | Internal network for server-to-server traffic |
| Internal route table | Sends requests from the web server to the right backend or database |
| Database security group | Lets only trusted application servers reach user data |
| RDS | Stores profile, posts, friends, messages |

- Everyday version: a courier enters the society (gate), security checks them (NACL), road signs guide them (route table), and the **apartment lock** (security group) decides if they get in.

---

### 6. Troubleshooting: Where Can Traffic Break?

Networking is **deterministic**: check each hop in order.

| Break point | Example |
|---|---|
| Wrong route table association | Subnet linked to the wrong route table |
| Missing `0.0.0.0/0` route | No default route to the IGW |
| Security group not allowing the source | Port not opened, or wrong source |
| NACL blocking ports, including **return** traffic | Stateless rules not mirrored |
| Wrong database port | App points at the wrong DB port |

**Good checking order:** 1) EC2 running? 2) Public IP? 3) Route table? 4) Internet gateway? 5) Security group? 6) NACL? 7) Is the application listening on the correct port?

*(This is a debugging order. The packet path in section 5 is a different thing.)*

---

### 7. Common Mistakes and the Two-Tier Design

| Mistake | Do this instead |
|---|---|
| Making the database public "just to test" | Keep it **private**, allow only the app |
| One security group for every tier | Separate SGs for web, app and database |
| Ignoring NACL rules | Remember they can block traffic, including return traffic |
| Confusing CIDR with exposure | Exposure comes from routes, public IP and rules |
| Assuming NAT allows inbound | NAT is outbound only |

#### Two-tier architecture (a favourite interview design question)
```mermaid
flowchart LR
    I["Internet"] --> W["Public subnet<br/>Web EC2"]
    W --> D["Private subnet<br/>RDS database"]
```

| Layer | Security group rule |
|---|---|
| Web (public subnet) | Allow **HTTP/HTTPS** from the internet. Restrict **SSH** to authorised addresses, or use a managed access method |
| Database (private subnet) | Allow the **database port (for example MySQL 3306)** **only from the web server's security group** |

- This separates the public-facing app from the data layer and follows **least privilege** (see [the IAM lesson](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md)).

---

### 8. Summary, Glossary and What's Next

★ **Networking decides the path, security decides the permission, and together they decide whether traffic succeeds.**

| Term | Full form | Meaning |
|---|---|---|
| VPC | Virtual Private Cloud | Your private virtual network in AWS |
| EC2 | Elastic Compute Cloud | AWS virtual machine |
| RDS | Relational Database Service | AWS managed relational database |
| CIDR | Classless Inter-Domain Routing | Defines the IP range of a VPC or subnet |
| IGW | Internet Gateway | Connects a VPC to the internet |
| NAT gateway | Network Address Translation gateway | Managed service giving private resources **outbound** internet access |
| NACL | Network Access Control List | Subnet-level firewall, allow and deny |
| SG | Security Group | Instance-level firewall |
| DNS | Domain Name System | Turns domain names into IP addresses |

- *Added note:* the lecturer once described the NAT gateway as serving "the public subnet". It sits **in** a public subnet and serves the **private** subnets (as the slides say).
- **Next week:** containers and orchestration. **Docker** gets a live demo. **Kubernetes** will be covered as theory (pods and so on, and possibly a small YAML file if time allows). Students can request a Kubernetes demo on the discussion forum.
- The assignment can use any cloud, but **AWS is preferred**. Try creating a VPC and subnets yourself in the console.
