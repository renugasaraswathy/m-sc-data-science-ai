---
title: "Lesson 1: Docker, Containers, ECR and Kubernetes (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 7: Containers and Kubernetes</span> → Lesson 1: Docker, Containers, ECR and Kubernetes (Live Session)

---

# Docker, Containers, ECR and Kubernetes (Live Session)

*Source: the live class and its slides. No recorded-lecture notes were available for this week. The session had three themes: **consistency, portability and orchestration**. Kubernetes was theory only, Docker and ECR were a live demo.*

## Key Concepts

### 1. The Problem: Environment Drift

- **Environment drift:** the same code behaves differently in development, QA and production because the **runtime context differs** (Python or Node version, libraries, OS, configuration). "It works on my machine."
- Analogy: you explain a recipe to a friend and they cook it at home. The result differs because their ingredients, oven and pan differ.
- Example: an app needs Python 3.10+, dev has it, production has an older version, so it fails there.

```mermaid
flowchart LR
    D["Dev<br/>Python 3.12"] --> Q["QA<br/>Python 3.9"] --> P["Prod<br/>Python 3.8"]
    D -. works .-> OK["Works"]
    Q -. fails .-> F1["Fails"]
    P -. fails differently .-> F2["Fails"]
```

---

### 2. Containers and Docker

- A **container** packs an application **with everything it needs to run** (code, runtime, libraries, configuration). Analogy: don't send the recipe, send the **sealed lunchbox** with the cooked food, so it is the same everywhere.
- **Docker** is the platform to **build, package and run** containers.

| Piece | What it is | Analogy |
|---|---|---|
| **Dockerfile** | A text file of instructions for building the image | The steps to pack the lunchbox |
| **Image** | The packaged, ready-to-run template | The packed lunchbox |
| **Container** | A running instance of an image | One serving. You can run many from one image |

```mermaid
flowchart LR
    A["Dockerfile"] -->|docker build| B["Image"] -->|docker run| C["Container"]
```

- ★ **Build the image once, run it in every environment** (dev, QA, prod all use the same image). This removes drift, and makes sharing and **rollback** easy.

#### A Dockerfile, line by line (Python example)
```dockerfile
FROM python:3.12          # base image: fixes the Python version everywhere
WORKDIR /app              # working folder inside the container
COPY requirements.txt .   # copy the dependency list
RUN pip install -r requirements.txt
COPY . .                  # copy your source code into the container
CMD ["python", "app.py"]  # what runs when the container starts
```
- **Build:** `docker build -t myapp:v1 .` (`-t` gives the image a **name and tag**, here version `v1`)
- **Run:** `docker run myapp:v1`. Production runs the same command with the same image.
- Why `COPY`: the image must contain your application code too.

#### Container vs virtual machine
| | Virtual machine | Container |
|---|---|---|
| Includes | A **full guest operating system** | App plus dependencies only |
| Kernel | Own kernel per VM | **Shares the host's kernel** |
| Weight and start-up | Heavy, slower | **Lightweight, fast** |

---

### 3. Container Registry (Docker Hub, ECR and others)

- A **container registry** is a central repository to **store, manage, version and distribute images**. After building, you **push** the image, and QA, Kubernetes or production servers **pull** the exact same one.
- ★ **GitHub is for source code, a registry is for Docker images.**
- Popular registries: **Docker Hub** (public and private), **Amazon ECR**, **Google Artifact Registry**, **Azure Container Registry**, **GitHub Container Registry**.

```mermaid
flowchart LR
    A["Write Dockerfile"] --> B["docker build"] --> C["Image"] -->|docker push| D["Amazon ECR"] -->|docker pull| E["EC2 or Kubernetes"] --> F["Running containers"]
```

---

### 4. Kubernetes (Theory)

- Docker can build images, run containers and package apps. At **hundreds or thousands of containers** it **cannot**: auto-heal failed containers, scale automatically under load, do rolling updates, load balance across containers, schedule containers across machines.
- **Kubernetes (K8s)** is an open-source **container orchestrator** that automates deployment, scaling, networking and management of containerised apps.
- You declare what you want (for example a minimum and maximum number of pods, in a **YAML** file) and Kubernetes keeps reality matching it.

```mermaid
flowchart TD
    U["User or kubectl"] --> API
    subgraph CP["Control plane"]
        API["API server<br/>main entry"] --> SCH["Scheduler<br/>picks the best node"]
        API --> CM["Controller manager<br/>keeps desired state"]
        API --> ET["etcd<br/>stores cluster state"]
    end
    SCH --> N1
    SCH --> N2
    subgraph N1["Worker node 1"]
        K1["kubelet and kube-proxy"] --> P1["Pods with containers"]
    end
    subgraph N2["Worker node 2"]
        K2["kubelet and kube-proxy"] --> P2["Pods with containers"]
    end
```

| Part | Job |
|---|---|
| **API server** | Receives requests |
| **Scheduler** | Chooses which node runs each pod (based on load) |
| **Controller manager** | Maintains the **desired state** (replaces a dead pod) |
| **etcd** | Stores cluster state |
| **kubelet** | On each node, manages the pods |
| **kube-proxy** | Handles networking |
| **Pod** | Runs the application's container(s) |

- This gives automated deployment, scaling, **self-healing** and high availability. If one pod goes down, traffic uses another.
- *Added note:* the lecturer said "control panel" (it is the **control plane**) and once agreed that "Kubernetes is probably a virtual machine". That is **not** right. Kubernetes is not a VM: it is software that schedules containers across **nodes**, and those nodes can be VMs such as EC2 instances. An EC2 instance is one big machine, while a node runs many lightweight containers.

#### Why it matters for microservices and CI/CD
- Independent service deployments, consistent promotion **dev → test → prod**, fast rollback using **image tags**, lower release risk.
- Reference pipeline: **Code → CI build → Docker image → ECR → Kubernetes → Users.** (CI/CD = continuous integration and continuous deployment: a code push or merged PR triggers build and deployment automatically.) The demo covered the path up to ECR and one EC2 server.

#### Quick Q&A prompts from the slides
| Prompt | Short answer |
|---|---|
| What is a container image? | A packaged, reusable template of an application and its dependencies |
| Why does portability matter? | The same app runs unchanged in dev, QA and prod |
| When is Kubernetes needed? | Many containers: self-healing, scaling, rolling updates, auto deployment |
| What does ECR solve? | A central, versioned store so everyone pulls the same image |

---

### 4b. Why Use EC2 in the Demo If Containers Are Lightweight?

- A student asked why EC2 comes after ECR. The container still needs **a machine to run on**. The demo used one EC2 instance to run the pulled image and expose it on a public IP. At scale, Kubernetes (running on such nodes) does this work. The Kubernetes demo was not part of this session.

---

### 5. Live Demo: React Notes App → Docker → ECR → EC2

```mermaid
flowchart LR
    A["Developer machine<br/>React app and Dockerfile"] --> B["docker build<br/>image"] --> C["Amazon ECR"] --> D["EC2 instance<br/>docker pull and run"] --> E["Browser"]
```

Why this app: it needs **Node 16**. Newer Node versions break it, which shows drift. Use **NVM** (Node Version Manager) to switch versions.

| Step | Command or action |
|---|---|
| 1. Get the code | `git clone <repo>`, `cd` into it |
| 2. Run **without** Docker | `node -v` (16.x), `npm install`, `npm start` → opens at `localhost:3000` |
| 3. The Dockerfile | `FROM node:16`, `WORKDIR /app`, `COPY package.json`, `RUN npm install` (node_modules are never uploaded), `COPY . .`, `EXPOSE 3000`, `CMD npm start` |
| 4. Build | `docker build -t notes-app:v1 .` (check in Docker Desktop or `docker images`) |
| 5. Run in a container | `docker run -p 3000:3000 notes-app:v1`. The app now runs **from the container**, not from your code. Use `docker ps` to list and `docker stop` to stop |
| 6. Create an ECR repository | AWS console → **ECR** → create repository (for example `notes-app`). It gives a repo URI |
| 7. Give permissions | Create an **IAM user** with an ECR policy, make an **access key** (the CLI needs it) |
| 8. Configure the CLI | `aws configure` (key, secret, region `ap-south-1`, output `json`). Verify with `aws sts get-caller-identity` |
| 9. Log Docker in to ECR | `aws ecr get-login-password ...` piped to `docker login` (should say **Login Succeeded**) |
| 10. Tag for ECR | `docker tag notes-app:v1 <repo-uri>:v1` |
| 11. Push | `docker push <repo-uri>:v1` (slow for a big image). Refresh ECR to see the `v1` image |
| 12. Connect to EC2 | `ssh -i key.pem ec2-user@<public-IP>` |
| 13. Install Docker on EC2 | `yum update`, install Docker, enable and start it, add `ec2-user` to the docker group, reconnect, check `docker version` |
| 14. Repeat `aws configure` and login on EC2 | So the server may pull from ECR |
| 15. Pull | `docker pull <repo-uri>:v1` (this failed live on a poor network) |
| 16. Run (next class, "step 20") | `docker run` and open the public IP (the matching port must be open in the security group) |

- The image was about **2.5 GB** because it was a **development build** with many packages. A **production build** is much smaller. Fewer packages, smaller image, faster push and pull.
- Tagging with `:v1` is optional but good practice. Replace the tag for each new version.
- Use the region you used for ECR and EC2 consistently (here **ap-south-1**).

#### Security notes (Added notes)
- The IAM user's access key was shown on screen for the demo, and the lecturer said it would be **deleted after class**. Always delete or rotate such keys.
- ★ Connecting this to [the IAM lesson](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md): on the **EC2 server**, prefer an **IAM role** attached to the instance (temporary credentials, nothing stored) rather than typing an access key into `aws configure`. Use the narrow ECR policy (for example an ECR power-user policy) rather than broad EC2 or admin access. Access keys on a laptop for a demo are acceptable, long-lived keys on a server are not.

---

### 6. Live Takeaways and What's Next

- ★ **Containers eliminate environment inconsistency: one artifact, same behaviour. Dev = test = prod.**
- Docker builds and runs, a registry stores and shares, Kubernetes orchestrates at scale.
- Next class continues from pulling the image on EC2 and running it. A **Kubernetes** live demo is not planned (theory only), but students may request one in the forum.
- *Added note:* the slide says the next topic is **cloud storage pipelines** (storage).
