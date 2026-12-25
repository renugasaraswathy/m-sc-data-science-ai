---
title: "Lesson 1: Serverless Computing and AWS Lambda (Live Session)"
---

[Cloud Services and Platforms](../index.md) → <span class="week-crumb">Week 10: Serverless and Lambda</span> → Lesson 1: Serverless Computing and AWS Lambda (Live Session)

---

# Serverless Computing and AWS Lambda (Live Session)

*Source: the Week 10 live class (theory plus a live S3 → Lambda demo) and its slides. No recorded-lecture notes were available.*

## Key Concepts

### 1. What Serverless Means

- **Serverless** = you write the code, and the cloud provider manages the servers, scaling, patching and infrastructure.
- ★ **Servers still exist.** You just never see, size or maintain them.
- **Analogy used in class:** own car vs taxi.

| | **Own car (EC2 / traditional)** | **Taxi (serverless)** |
|---|---|---|
| You manage | Fuel, servicing, parking (server, patching, scaling) | Nothing, just book the ride |
| Cost | Paid even when parked | **Pay per use** (per execution) |
| Best when | You travel **daily** (steady, constant load) | You travel **rarely** or unpredictably (airport trip, a holiday abroad) |
| Scaling | Fixed seats (a 6-seater stays a 6-seater) | Book any size when needed |

- **Why move beyond EC2?** An always-on server waiting for a file upload burns money and CPU while idle, and it is awkward to scale up and down.
- *Added note:* the same idea applies to other AWS services. **S3, DynamoDB and Fargate** are also "serverless" in the sense that you don't manage servers. **Lambda** is AWS's *function* service, the one most people mean by "serverless".

#### Common misconceptions (class poll)
| Claim | True? |
|---|---|
| Serverless has no server anywhere | **No**: AWS runs the servers for you |
| Serverless can't scale | **No**: it scales automatically |
| Serverless is only used for APIs | **No**: files, schedules, databases, IoT and more |

**Worked example** *(numbers added)*: an app gets 10 uploads a day and each takes about 1 second to process. That is 10 s of work in a day of 86,400 s, so the work is 10 ÷ 86,400 ≈ **0.012 %** of the day. An EC2 server running 24×7 would be idle about 99.99 % of the time. This is why class said the answer to the poll is **Lambda, run only when a photo is uploaded** (not EC2, not auto scaling, not a big server).

---

### 2. When to Use (and Not Use) Serverless

★ Use serverless for **rare, small, event-driven** work. Use your "own car" (EC2/containers) for **steady, constant, heavy** work.

```mermaid
flowchart TD
    A["New piece of work"] --> B{"Runs constantly,<br/>all day?"}
    B -->|Yes| C["Server / container<br/>(own car)"]
    B -->|"No, only on an event or schedule"| D{"Small and short?"}
    D -->|Yes| E["Serverless / Lambda<br/>(taxi)"]
    D -->|"No, big or long"| C
```

**Good fits (from class):**
- A file is uploaded or deleted (for example, a file over 50 MB, or a file you want to log).
- A rarely used feature such as **changing a profile picture**, when the rest of the app is split into services (user service, profile service, product service) and one of them is hardly used.
- An API rule such as "if someone hits the API more than 5 times, log it" or "if no products come back, show 5 defaults".
- A **database change** that should trigger a workflow or alarm.
- A **scheduled job** ("every night at 11:00 copy data from A to B" or "empty the staging database"): a few lines of Python, no server.
- Image processing, data pipelines (ETL), notification systems, APIs and small microservices. Almost everywhere in modern cloud.

**Poor fit:** something used constantly (daily commute: renting every day is more expensive than owning) and anything that is large or long-running.

- Lambda vs "run a script on EC2 from the command line": on EC2 you run it **on a server you manage**. A Lambda function is **invoked by an event**, with no server for you to start.
- *Added note:* Lambda is not a listener that sits waiting. AWS starts an environment **when the event arrives** and removes it later, which is what makes it cheap.
- *Added note:* two honest trade-offs the class skipped. Lambda has a **maximum run time of 15 minutes** per call, and the first call after a quiet period can be slower (a **cold start**). Both are reasons to keep functions small and to keep long or constant work off Lambda.

---

### 3. How Lambda Works

- **AWS Lambda** is a function you upload; AWS runs it only when a **trigger** fires.
- Setup choices: **runtime** (Python, Node.js, and so on, plus version), **memory**, **code**, and the **trigger**.
- ★ Keep functions **small**: faster, cheaper, easier to read. "Complex" depends on the code you write, not on Lambda itself.

```mermaid
flowchart LR
    A["Event<br/>(upload, API call,<br/>DB change, schedule)"] --> B["AWS receives request"]
    B --> C["Allocates an environment"]
    C --> D["Runs your code"]
    D --> E["Returns the response"]
    E --> F["Terminates the environment"]
```

**Common triggers (event sources):**

| Source | Event |
|---|---|
| **S3** | File uploaded or deleted |
| **API Gateway** | HTTP request |
| **DynamoDB** | Data changed |
| **EventBridge** | Scheduled jobs (for example every night at 11:00) |

- ★ **Everything becomes an event source** (IoT and Alexa too). **Golden rule: events drive execution, not machines.** Takeaway line: *in serverless, you don't run code, events do.*
- At the end of a run the environment is **frozen or terminated**. A frozen one can be reused by the next event, which is why repeat calls are faster.

- Billing is **per execution** (and the time and memory used), so with rare events the cost is very small.
- **Security:** AWS secures the servers. **You** still secure your code: don't put keys in it, and give the function only the permissions it needs.

---

### 4. Live Demo: S3 Upload Triggers a Lambda Function

```mermaid
flowchart LR
    A["Upload a file<br/>to S3 bucket"] --> B["S3 creates an event"]
    B --> C["Lambda function runs"]
    C --> D["Prints to<br/>CloudWatch Logs"]
```

**Steps**
1. **S3 → Create bucket.** The bucket name must be **globally unique** (add a random suffix). Keep the defaults.
2. **Lambda → Create function → Author from scratch.** Give it a name (class used `image-upload-processor`) and choose a **runtime** (class used **Python 3.13**).
3. Replace the sample code with the handler below, then click **Deploy**.
4. **Add trigger → S3.** Choose your bucket, event type **All object create events**, tick the acknowledgement, then **Add**. Prefix and suffix filters are optional.
5. **Upload a file** to the bucket (class uploaded two slide decks).
6. Lambda → **Monitor → View CloudWatch logs.** Each upload shows a log line, and the Monitor tab shows invocation count, duration and success rate (2 invocations, 100 % success in class).

```python
def lambda_handler(event, context):
    record = event["Records"][0]
    bucket = record["s3"]["bucket"]["name"]
    key = record["s3"]["object"]["key"]
    print(f"New file uploaded: {key} in bucket {bucket}")
    return {"statusCode": 200}
```

*Added note:* the lecturer shared the code as a link, so this handler is a reconstruction from what he described (read the bucket and file name from the event, print them, return a status). Check it against the shared version. The Python version doesn't need to be 3.13: any supported runtime works if the code matches it.

- Whatever you want to do (check the size, resize an image, copy the file) goes **inside the handler**, in the language you know.
- `print` output lands in **CloudWatch Logs**, and that is how you see what happened.
- ★ **What just happened:** S3 detected the event → sent the trigger to Lambda → Lambda ran the logic → logs went to CloudWatch. That is pure **event-driven execution**.
- ★ **Why it matters:** instant reaction to a change, **no idle server**, automatic scaling, and low cost when events are rare.
- *Added note:* the console creates an **execution role** for the function with permission to write logs. Reading the file from S3 inside the code would need extra permission on that role (least privilege, as in [Week 4](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md)).
- **Clean up:** delete the bucket (empty it first) and the function after the demo.

---

### 5. Questions from the Class

- **Lambda vs serverless?** Serverless is the model (the taxi idea). **Lambda is AWS's product** for it. Other clouds use other names.
- **Are there security threats in serverless?** The platform is secured by AWS, but threats come from **your code** (for example hard-coded keys) and from using it for sensitive jobs such as login or order history without care. This is the [shared responsibility model](../week-01-introduction-to-cloud-computing/lesson-02-cloud-service-models.md) again.
- **Assignment tip (S3 → Lambda → NoSQL):** if the trigger screen is not visible to the assignment IAM user, class said to post a screenshot taken as the **root user** on the discussion forum, if the assessor agrees.
- *Added note:* using root is a stop-gap only. The better fix is to give the IAM user **read access to Lambda and S3 triggers**, never to use root for normal work ([Week 4](../week-04-security-and-iam/lesson-01-iam-identity-is-the-new-firewall-live-session.md)). Don't paste real keys or account IDs into screenshots.

---

### 6. Live Takeaway

- Serverless means: **write code, run it on an event, pay per run, no server management.**
- The pattern from this class: **event → Lambda → result**, with storage (S3) and data (DynamoDB) feeding it.
- Choose by pattern: **rare, small, event-driven → serverless. Steady and heavy → servers or containers.**
- **Next week:** monitoring and optimisation: how to monitor Lambda and serverless systems, metrics, logs and alerts, debugging failures and performance issues, and optimising cost and execution efficiency. See [Week 11](../week-11-monitoring-and-cost-optimization/lesson-01-monitoring-and-cost-optimization-live-session.md).
