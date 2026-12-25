---
title: "Lesson 1: Infrastructure as Code with Terraform (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 13: Infrastructure as Code and Terraform</span> → Lesson 1: Infrastructure as Code with Terraform (Live Session)

---

# Infrastructure as Code with Terraform (Live Session)

*Source: the Week 13 live class (the final session: theory, then a Terraform demo) and its slides. No recorded-lecture notes were available.*

## Key Concepts

### 1. Why Infrastructure as Code (IaC)

- **Infrastructure as Code** = describe your cloud resources in **code files**, and let a tool create them. Console clicking does not scale.
- ★ Manual console work breaks down as resources and people grow:
  - **Inconsistent**: each person picks different options.
  - **Slow and error-prone**: clicks must be repeated (50 or 100 servers).
  - **No audit trail**: hard to see who changed what.
  - **Knowledge loss**: if the engineer leaves, nobody knows how things were built (class example: Pankoj leaves and Deepti takes over his EC2 setup).
- With IaC the code is **repeatable, versionable (Git), reviewable and automatable**. One file and one command can create 50 identical servers, and the same code builds **dev, staging, QA and prod** the same way.

| | **Manual console** | **IaC (Terraform)** |
|---|---|---|
| Repeat 100 times | Click 100 times | One file, one command |
| Consistency | Varies by person | Same every time |
| History | Hard to trace | In Git: who changed what |
| Recovery | Slow, from memory | Re-run the code |

**Class quiz:** "Create 100 identical EC2 servers: best approach?" → automate with code. "Most reliable for large organisations?" → **Infrastructure as Code**.

#### Infrastructure drift
- **Drift** = the real cloud no longer matches the code, because someone **changed something by hand** (for example deleted or resized an instance in the console).
- Terraform compares your code with reality and shows the difference. Example: code says 2 EC2 instances and a VPC tag, but one instance was deleted by hand, so Terraform notices.
- Avoid it by not mixing manual console edits with Terraform-managed resources.

#### Declarative vs imperative

| | **Declarative** | **Imperative** |
|---|---|---|
| You say | The **end state**: "I want one EC2 instance in this region" | **Every step**: "open EC2, click Instances, click Launch…" |
| Tools | **Terraform**, CloudFormation | Shell/Bash scripts, recorded browser steps (for example Playwright) |
| Weakness | | Breaks when the UI or steps change, so steps need constant re-checking |

- Both are "code", but declarative focuses on the **intended outcome**, so the tool works out the steps. ★ Use declarative.

#### IaC tool overview

| Tool | Scope | Language |
|---|---|---|
| **Terraform** | **Multi-cloud**, widely adopted | **HCL** |
| **CloudFormation** | AWS only | YAML or JSON |
| **ARM templates** | Azure only | JSON |
| **Pulumi** | Multi-cloud | Python, TypeScript, Go and others |

- Terraform stands out because it works across providers and has reusable workflows.
- *Added note:* **Ansible** (named in the Week 12 slides as what's next) is different: it **configures** servers (install software, manage settings) rather than provision cloud resources. This live class covered only Terraform.

---

### 2. The Terraform Workflow

```mermaid
flowchart LR
    A["terraform init<br/>download provider"] --> B["terraform validate<br/>check syntax"]
    B --> C["terraform plan<br/>preview changes"]
    C --> D["terraform apply<br/>create or change"]
    D --> E["terraform destroy<br/>remove when not needed"]
```

| Command | Purpose |
|---|---|
| `terraform init` | Prepares the project and **downloads the provider plugin** |
| `terraform validate` | Checks the configuration's **syntax** is valid |
| `terraform plan` | **Previews** what would be created, changed or destroyed. Changes nothing |
| `terraform apply` | Makes the changes (asks for `yes`) |
| `terraform destroy` | Deletes what Terraform created |

- ★ **Never run `apply` without reading the `plan`.** A good engineer reads plans carefully.
- **Why plan matters:** preview safely, catch mistakes early, review before apply, and see the **blast radius**.

**Worked example (plan)** *(from class, numbers added)*: you meant `instance_count = 1` but typed `100`. `terraform plan` ends with **Plan: 100 to add, 0 to change, 0 to destroy.** You stop before paying for 100 instances. In the team example, Deepti asks for 1 instance and Abhirami for 10, so 1 + 10 = **11** instances would exist, and a plan shows this before anything is built.

- Nothing goes live until `apply`. In the same way, `git commit` alone doesn't publish anything until `git push` ([Week 12](../week-12-devops-and-cicd/lesson-01-devops-cicd-pipelines-and-github-actions-live-session.md)).
- *Added note:* `plan` compares three things: your **code**, the **state file**, and the **real infrastructure**. It shows only what Terraform would change in the resources it manages, not other people's unrelated resources.

---

### 3. Configuration Files, Building Blocks and State

#### Project files

```
terraform-project/
├── main.tf            main infrastructure resources
├── provider.tf        cloud provider configuration
├── variables.tf       input variables
├── terraform.tfvars   values for the variables
├── outputs.tf         values shown after deployment (for example instance ID, public IP)
├── .terraform/        downloaded provider plugins (created by init)
└── terraform.tfstate  tracks deployed infrastructure (created by apply)
```

- A configuration is a set of **`.tf` files**. For the demo everything went into a single **`main.tf`**, but larger projects split it up (like putting HTML, CSS and JS in separate files).

#### Provider, resource, module

| Building block | Meaning | Example |
|---|---|---|
| **Provider** | A **plugin** that lets Terraform talk to a platform (a translator between Terraform and the cloud) | AWS, Azure, Google Cloud, GitHub |
| **Resource** | The **actual object** Terraform creates and manages | EC2 instance, VPC, S3 bucket, IAM user |
| **Module** | A **reusable package** of configuration | One tested "web server" module used by many projects |

- Provider source for AWS: `hashicorp/aws` (`hashicorp` = the publisher and creator of Terraform, `aws` = the provider). `terraform init` downloads it automatically. Without it, Terraform wouldn't know how to create AWS resources.
- Chain: **Terraform → AWS provider → AWS cloud.**

#### State: Terraform's memory
- The `.tf` files are the **desired state**. The **state file** (`terraform.tfstate`) records what Terraform has already built. Terraform compares the two, then works out what to **create, modify or delete**.
- Without state, Terraform couldn't tell which real resources belong to the configuration.

| | **Local state** | **Remote state** |
|---|---|---|
| Stored | On your laptop | In the cloud (for example **Amazon S3**) |
| Users | Single user | **Team collaboration** |
| Risk | Can be lost | Backup and versioning |
| Use | Learning | Production |

- **State locking** lets one change run at a time, which prevents corruption when several people apply.
- *Added note:* the lecturer described sharing state by email or pushing it to GitHub. Don't do that: a state file can contain **secrets** (passwords, keys) in plain text. Keep it out of Git (add `.terraform/` and `*.tfstate*` to `.gitignore`) and use a **remote backend** such as S3 with locking.

---

### 4. Live Demo: Create an EC2 Instance with Terraform

```mermaid
flowchart TD
    A["Install Terraform and AWS CLI"] --> B["Create IAM user and access key"]
    B --> C["aws configure<br/>then aws sts get-caller-identity"]
    C --> D["Create project folder and main.tf"]
    D --> E["terraform init"]
    E --> F["terraform validate"]
    F --> G["terraform plan"]
    G --> H["terraform apply: yes"]
    H --> I["Check EC2 console"]
    I --> J["terraform destroy"]
```

**Steps**
1. **Install** Terraform and the AWS CLI. Check with `terraform --version` and `aws --version` (class had Terraform 1.5.8, any recent version is fine).
2. In AWS, **IAM → Users → Create user** (class used a user named for Terraform). Attach permissions, then **Security credentials → Create access key → CLI**.
3. In a terminal run `aws configure` and enter the access key ID, secret key, region (class used `ap-south-1`) and output format `json`. Verify with `aws sts get-caller-identity`.
4. Create a project folder and open it in an editor (VS Code). Add `main.tf`.
5. Run `terraform init`, `terraform validate`, `terraform plan`, then `terraform apply` and type `yes`.
6. Check the EC2 console, then run `terraform destroy`.

```hcl
# main.tf (reconstructed from what was described)
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "demo" {
  ami           = "<AMI ID for your region>"
  instance_type = "t3.micro"

  tags = {
    Name = "terraform-demo"
  }
}
```

- **Three blocks:** the **`terraform` block** (which provider to download and its version), the **`provider` block** (which region and settings), and the **`resource` block** (what to create: here type `aws_instance`, local name `demo`, AMI, instance type, tags).
- The plan output reads "**1 to add, 0 to change, 0 to destroy**", and the resource block is shown with a `+`.
- *Added note:* the lecturer shared the code through a document, so the code above is reconstructed. **AMI IDs differ by region**, so look up one for your region (or use a data source). Check the instance type is free-tier eligible for your account.
- You can change the tag name, run `plan` again, and `apply`: Terraform changes **in place** what differs.

**What went wrong in the demo:** `apply` failed with an **authorization error** on the lecturer's freshly created account. The fix found after class was to attach **AmazonEC2FullAccess** to the IAM user.
- *Added note:* the user already had administrator access, so a brand-new account still being set up may have been the cause. In your own account, give the IAM user **only the permissions needed** (for example EC2 full access for this demo, not administrator) and **delete the access key and the user** afterwards ([Week 4](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md)). Never share or screenshot keys.

#### Remembering the syntax
- You don't need to memorise every line: Google, documentation or an AI assistant help. But you must **know the concepts** (provider, resource, state, plan) so you know what to ask.
- Exam: no cheat sheet, and class said questions stay basic: the workflow commands, what a provider, resource and module are, what state is, and basic `main.tf` structure.

#### Practice ideas from class
- Create an **S3 bucket** (`resource "aws_s3_bucket"`, bucket names must be **globally unique**), an **IAM user**, an **SNS topic**, a **DynamoDB table**, a **security group**, a **Lambda function**, or a **VPC with subnets and route tables**.
- Only the **resource block** changes. The `terraform` and `provider` blocks and the commands stay the same.
- ★ Always **destroy** what you create, to avoid charges ([Week 11](../week-11-monitoring-and-cost-optimization/lesson-01-monitoring-and-cost-optimization-live-session.md)).

---

### 5. Common Beginner Mistakes

| Mistake | Why it hurts |
|---|---|
| **Applying without reading the plan** | Surprise changes or a huge bill |
| **Hard-coding values** (regions, names, AMIs, secrets) | Hard to reuse, risk of leaking secrets. Use variables |
| **Losing state files** | Terraform forgets what it built |
| **Mixing manual console edits** | Causes drift |
| **Ignoring modular design** | Copy-pasted, hard-to-maintain code |

★ *Tool usage is easy. Safe usage is maturity.*

---

### 6. Course Wrap-Up

- The course connected **architecture, networking, security, DevOps, containers, serverless, monitoring and IaC**.
- **Industry readiness = thinking in systems and automating with intent.** Cloud maturity = **automation plus system thinking.**
- Keep practising with small Terraform projects, read plans carefully, and experiment safely (budget set, resources destroyed).
- Logistics noted in class: a sample paper for the semester exam was shared on the portal. There was no second paper handy. The lecturer would try to share more if possible.
