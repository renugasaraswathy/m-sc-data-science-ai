---
title: "Lesson 1: IAM, Identity Is the New Firewall (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 4: Security and IAM</span> → Lesson 1: IAM, Identity Is the New Firewall (Live Session)

---

# IAM: Identity Is the New Firewall (Live Session)

*Source: the Week 4 live class and its slides. No recorded-lecture notes were available for this week, so these notes cover just what was taught live (the recordings had the console demo).*

## Key Concepts

### 1. Why IAM Matters

- IAM (Identity and Access Management) is not "create a user, attach a policy, done". **Every permission you assign is a security design decision.**
- ★ Most cloud breaches are **not** AWS failing. They are **IAM misconfigured on the customer's side**: over-permissioned accounts, leaked access keys (for example pushed to GitHub), or access given to someone who doesn't know what they are doing. This is the [shared responsibility model](../week-01-introduction-to-cloud-computing/lesson-02-cloud-service-models.md) in action.
- Dangerous beliefs to drop:
    - "AWS secures everything automatically"
    - "We are too small to be attacked"
    - "Admin access is easier"
- **Admin access for everyone is the fastest way to destroy production by accident.** Example: an intern with full permissions runs `terraform destroy` (a short command that tears down all the infrastructure the code created) in the wrong account. This happens regularly. The difference between teams is who takes precautions *before* the disaster.

#### Identity is the new firewall
| | Traditional data centre | Cloud |
|---|---|---|
| Security based on | Firewalls and network boundaries (inside vs outside) | **Identity**. There is no "inside" |
| Every request | Trusted if internal | API-driven, so **every request must be authenticated and authorised** (human, EC2, serverless service) |

---

### 2. The Four IAM Building Blocks

```mermaid
flowchart LR
    U["User<br/>a person"] --> G["Group<br/>a set of people"]
    G --> P["Policy<br/>what is allowed or denied"]
    R["Role<br/>a service or temporary access"] --> P
```

| Block | What it is | Use it when |
|---|---|---|
| **User** | A **permanent identity** with long-term credentials (password, access keys). Used for console login, CLI on a laptop, sometimes CI/CD | A **human** logs in regularly |
| **Group** | A bundle of permissions with **no credentials** of its own. Attach a policy **once** to the group instead of 10 times to 10 users | Many people need the same access. Leaver → remove from group. Joiner → add to group (like Linux users and groups) |
| **Role** | A **temporary identity**: credentials expire and rotate automatically, **no hard-coded keys** | A **service** needs access (for example EC2 → S3), cross-account access, or temporary elevation |
| **Policy** | A **JSON document** that **allows or denies** actions on resources. The enforcement logic and the guardrail | You need a reusable permission template or a hard boundary |

- ★ **Humans use users. Services use roles.**
- **Should an EC2 instance use an IAM user? No.** Don't store access keys on the server. Attach a **role**: AWS injects temporary credentials, rotates them automatically, and nothing is stored in code.
- **Why temporary credentials are so strong:** attackers love long-term keys. A key that stays the same for months gives them time to find and misuse it. Credentials that keep changing are far harder to exploit.
- **Role wiring in plain words:** create the role, attach it to service A, and allow A to talk to service B. AWS handles the credentials.

#### The root account
- The account you created with your card details is the **root account**. It has all permissions by default.
- ★ **Never use root for day-to-day work.** Create IAM users with only the permissions needed.
- Why: if everyone shares root, you can't tell **who did what**. With one user per person, AWS records each action against its user, so you can trace who left a service running or deleted a resource. *Added note:* the service that records this is **AWS CloudTrail** (the lecturer said "certain services within AWS").

#### Policies and the `*` wildcard
- In a policy, `*` means **all**. `"s3:*"` means every action on S3, and a `*` for the service means everything.
- With a policy that allows everything, a human error (a command meant only to look at a service that ends up deleting or terminating it) simply succeeds. A tight policy **blocks the accident** whether it was intentional or not.
- *Added note:* the lecturer said a policy "overpowers" admin access given to a role or group. This is true specifically for an **explicit Deny**: in AWS, an explicit deny **always wins** over any allow. A policy that merely allows less does not override an admin allow from elsewhere.

---

### 3. Choosing Between Them (Design Scenario)

**Startup:** 5 developers, 1 finance person, 1 CI/CD pipeline, 2 EC2 instances. How to structure IAM?

```mermaid
flowchart TD
    A["5 developers"] --> A1["IAM group: Developers<br/>one policy, start read-only,<br/>widen only when needed"]
    B["2 EC2 instances"] --> B1["IAM role attached to each<br/>temporary credentials, no keys"]
    C["1 finance person"] --> C1["Read-only access scoped to billing and cost"]
    D["CI/CD pipeline"] --> D1["Role with only deployment permissions"]
```

- *Added note:* the lecturer said the finance person "writes the policy" for how services are used. The sensible reading is the finance person gets **read-only billing and cost visibility**, while the architect writes the policies. The CI/CD row was not discussed live, it applies the same rules (a role with narrow rights).
- Method: **question everything.** What do they need access for? What type of access? Then decide whether a user, group, role or policy fits.

**Quick rule of thumb**
| You need... | When |
|---|---|
| A **user** | someone logs in regularly |
| A **group** | the same permissions apply to a set of people |
| A **role** | access is automated or temporary |
| A **policy** | you want a reusable permission template or a hard limit |

---

### 4. Least Privilege and Blast Radius

- ★ **Least privilege:** give only the permissions needed. Nothing more, nothing less. The foundation of every IAM design.
- Example: an S3 bucket holds logs and backups. "It's only logs" is **not** a reason for admin access: logs are what tell you what went wrong after a disaster. Give **read-only**, so anyone can read but nobody can delete or move them.
- **Why teams still hand out admin:** convenience, deadlines, getting the job done. This is exactly why breaches happen there. If you are pushed to give admin access, step back and apply least privilege. The breach will come later, and the fix lands on you.
- **Blast radius:** how far damage spreads if one thing is compromised. If one EC2 instance is compromised, which other services does it talk to, and what do they trust? Real architects design to keep this small.
- ★ Security is invisible until something breaks. Short-term speed invites long-term risk.

---

### 5. Real Mistakes and How a Breach Unfolds

#### When to use what (practical scenarios from the slides)
| Use a... | When | Scenarios |
|---|---|---|
| **Role** | Access is temporary or automated, you want to avoid storing keys, services talk to services | EC2 → S3 with no keys stored. **GitHub Actions assumes a role** to deploy. A **third-party auditor** gets temporary access |
| **Policy** | Defining and reusing permission sets, enforcing least privilege | `ReadOnlyAccess` for interns. `S3UploadOnly` for app servers. `BillingViewOnly` for the finance team |

- **Least privilege vs convenience:** giving `AdministratorAccess` is quick (short-term speed), scoping permissions carefully is safe (long-term). **Avoid wildcard (`*`) permissions** to reduce the blast radius.

#### Good practice and its payoff
| Practice | Result |
|---|---|
| EC2 uses an IAM role (no keys stored) | Temporary credentials only, no secret leakage risk |
| Users managed through groups | Permissions assigned once per team, faster onboarding, fewer errors |
| **Temporary admin role**: engineers assume it only when needed | Smaller blast radius |
| Billing-only policy for finance | No accidental infrastructure changes |

#### Common mistakes and their impact
| Mistake | What happened | Impact |
|---|---|---|
| **Hard-coded access keys in code** | Keys leaked on GitHub | Attacker ran crypto miners, huge bill |
| **Over-permissive policy (`*:*`)** | An intern accidentally deleted a production S3 bucket | Data loss and downtime |
| **Sharing one admin user** | No individual tracking | Can't audit who changed production |
| **No roles for services** | Long-term credentials sit on servers | Stolen credentials, full account compromise |

*(Class discussion of the same mistakes:)*

| Mistake | What goes wrong |
|---|---|
| **Hard-coded keys leaked** | Anyone can use your account. Example: **crypto mining** on your resources. They earn, **you pay the bill** |
| **Shared admin account** | No audit trail. The account owner is answerable for a high bill and for changes nobody can trace. A big no, even between close friends |
| **Not using roles between services** | Relying on encrypted or stored keys is a gift to attackers. Roles use rotating, temporary credentials |

```mermaid
flowchart LR
    A["Credentials leaked"] --> B["Privilege escalation<br/>no least privilege"] --> C["Data exfiltration"] --> D["Logs disabled<br/>to hide the trail"]
```

- **Where IAM stops it:** **least privilege** (no permission to delete, disable logs or override rules) and **roles** (with no long-term keys to leak, the chain rarely starts).
- ★ What's worse than being hacked? **Not knowing who did what.** This matters most in banking and healthcare (patient records, diagnoses, prescriptions).

---

### 6. Quiz Review and Exam Technique

The three most-missed questions in the graded quiz:
| Question topic | Correct idea (from the course notes) |
|---|---|
| Trade-off when designing for **ultra-low latency** | **Cost**: lower latency needs more regions, closer deployment and data copies. See [Reliability, Performance & Trade-offs](../week-02-cloud-architecture-and-design-principles/lesson-02-reliability-performance-and-trade-offs.md) |
| What the **customer** owns in the shared responsibility model | Security **in** the cloud: data, accounts and access (IAM), configuration. See [Cloud Service Models](../week-01-introduction-to-cloud-computing/lesson-02-cloud-service-models.md) |
| **High availability vs fault tolerance** | HA = recovers quickly, small downtime. Fault tolerance = no visible interruption. See [Scalability, Availability & Multi-tenancy](../week-02-cloud-architecture-and-design-principles/lesson-01-scalability-availability-and-multi-tenancy.md) |

- *Added note:* the lecturer named the three topics but gave no answers live (an answer key may be shared later). The answers above come from earlier lesson notes.
- Tip: when a question makes you pick a side, think in **trade-offs** and ask what a cloud architect would choose, the option that is both effective and **safest**.

---

### 7. Summary and What's Next

- Users for humans, groups for sets of people, roles for services and temporary access, policies as guardrails. **Least privilege, no shared admin, no hard-coded keys.**
- **Next week:** from security thinking to **speed thinking**: launching compute, storage and networking in minutes, and doing it securely, building towards thinking like a cloud architect. Complete the recorded labs beforehand.
- *Added note:* the slide's "What's next" says storage types, while the lecturer previewed compute and fast provisioning. Week 5's class covered compute (EC2).
