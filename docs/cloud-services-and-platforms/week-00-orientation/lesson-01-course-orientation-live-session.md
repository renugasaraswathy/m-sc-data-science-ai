---
title: "Lesson 1: Course Orientation (Live Session)"
---

[Cloud Services and Platforms](../../index.md) → <span class="week-crumb">Week 0: Orientation</span> → Lesson 1: Course Orientation (Live Session)

---

# Course Orientation (Live Session)

## Key Concepts

### 1. How to Use This Course

The session did not teach cloud, AWS or DevOps. It set the **mental foundation** for the 13 weeks. Most learners struggle in technical programs not because the content is hard, but because they don't know how to approach learning it.

| Part of the course | What it is for | What to expect |
|---|---|---|
| **Recordings** | Introduce the terms, services and mechanics (like learning new words in a language) | You are **not** expected to understand every detail on the first watch. There is a lot to learn |
| **Live sessions** | Cover the gap: the **why**. Why does this behave like this? Why does it fail in real systems? A different angle on the same topics, and exploring beyond what was taught | Not a repeat of the recordings and not a pure Q&A. Repeated or interesting doubts from the week get picked up |
| **Assignments and quizzes** | Check you have the right level of understanding | Not a punishment. Making mistakes in an exam is far cheaper than making them in production |
| **Your role** | Watch the recordings, join live with curiosity, aim for understanding rather than memorising, ask **why**, not just **how** | |

- ★ You are **not expected to know the answers immediately** after a video. You are expected to **think more clearly over time**.
- If you come expecting repetition, you'll be bored. If you come expecting clarity, you'll benefit.

#### Confusion is a signal, not a problem
```mermaid
flowchart LR
    subgraph S["Students often expect"]
        S1["Clarity"] --> S2["Confidence"]
    end
    subgraph P["Professionals accept"]
        P1["Confusion"] --> P2["Reason it through"] --> P3["Clarity"]
    end
```
- Even experienced people constantly feel slightly uncomfortable, because they still have to work out what is going on and how to solve it. Confusion means you are learning, so all doubts are welcome.

---

### 2. Three Ways of Thinking When Something Breaks

| Level | Habit | Strength | Weakness |
|---|---|---|---|
| **Beginner: action first** | "Do something quickly" | A natural human instinct | Treats **symptoms, not causes**. Like seeing smoke and opening all the windows without checking where the fire is |
| **Intermediate: tutorial first** | Search for a blog, article or video | Learning from others' experience is progress | A tutorial solves *someone else's* problem. You can build things but struggle when something deviates even slightly |
| **Professional: question first** | Start with questions | Builds a mental model before acting | Takes discipline |

The professional's questions:
```mermaid
flowchart TD
    A["Something went wrong"] --> B["What exactly failed?"]
    B --> C["What changed earlier?"]
    C --> D["Which assumptions might be wrong?"]
    D --> E["Form a mental model"]
    E --> F["Then use documentation, search or tutorials"]
```

- ★ The difference is **not knowledge, it is the sequence of thinking**. Professionals may still Google, but only after forming a mental model.
- The program moves you one step along this path rather than jumping to the end. It is fine to be completely new to cloud. Complexity increases at a steady pace.
- *Added note:* the lecturer said there is no right or wrong answer to the opening poll. This is a thinking model to aim for, not a test.

---

### 3. Why Cloud Projects Fail

Most cloud failures the lecturer has seen were not caused by missing tools or not knowing AWS. The common causes were:
- **Wrong assumptions**
- Not having a clear picture of what the issue actually is
- **Copying someone else's architecture**
- **Misunderstood responsibility**

- Working with cloud is not about putting the whole load on the provider, or taking all of it yourself. It is about managing the **shared responsibility** (see [the shared responsibility model](../week-01-introduction-to-cloud-computing/lesson-02-cloud-service-models.md)).
- Don't blindly trust the **defaults**.
- ★ The course aims to reduce these blind spots, not by giving answers but by helping you **ask better questions**.

#### Where you should be by week 13
- Think **architecturally**, not just follow SOP steps or a textbook.
- Understand the **why** behind each design.
- Ask sharper, more meaningful technical questions.

---

### 4. The Course Plan and What to Expect

```mermaid
flowchart TD
    A["What is cloud, why use it,<br/>what happens without it"] --> B["The providers:<br/>AWS, Azure, GCP"]
    B --> C["Deep dive into AWS:<br/>the most in-demand services,<br/>theory, practice and assignments"]
    C --> D["Containerisation<br/>and orchestration"]
    D --> E["Databases in the cloud"]
    E --> F["DevOps and Terraform"]
    G["Cost monitoring and observability<br/>(along the way)"] -.-> C
```

| Topic | What was said |
|---|---|
| **Length and format** | 13 weeks. Live sessions are on **Fridays, 9 pm to 10 pm**. Slides will be shared |
| **Cloud platforms** | Introduced together, with Azure and GCP covered in **Module 3** (why several platforms exist and what happens if there is only one). After that the course goes deep on **AWS** |
| **Hands-on** | A balance of concepts and practice. Practical labs appear from about **week 3 to week 13**. You create **your own AWS account**, and a recorded module shows how to create, set up and manage it. Labs start only after that, so setup is not a blocker. Any other tool you need to install also has a recording |
| **Prerequisites** | **None.** No programming language, bash or existing cloud tools needed. Everything is taught step by step. The focus is **how and when to use the cloud** |
| **Who it is for** | A mix of technical and non-technical learners (about half non-technical, from a quick check in the chat). It starts at the basics (what scalability is) and builds up to architecting a whole solution. Non-technical learners are promised to be level with technical ones by the end, and experienced people should level up towards an architect's view: solutions that are simple to implement but cover the whole problem |
| **Cost** | Cost optimisation is covered |
| **Not covered** | **Chaos engineering** (needs a solid foundation first) |
| **CI/CD and model deployment** | Module 12 covers DevOps fundamentals and CI/CD: how a pipeline takes code from your system to deployment. Useful if you come from the ML side and wonder about deploying models |
| **Assignments** | Come around week 10 and put weeks 1 to 9 into practice. Details are kept for later |
| **Link to data science** | Some AWS services are used in data work. Learn them and map them to what you are studying |
| **Related course** | This course is separate from Data Stores and Pipelines. It is **not** a continuation of it |

#### Why this depth
- The course is an **elective**. Going too deep would make it a whole program, and doing everything practically would take more than 25 weeks.
- So it lays a strong foundation and takes learners to the point where they can solve a cloud problem.

#### Certifications and career
- ★ **Certifications are not part of the curriculum** and nothing is mandatory. One lesson explains which certifications exist and which suit your background, for learners who want one.
- A certification **validates** your knowledge and adds credibility. It is not a replacement for learning.
- For a **DevOps** career the lecturer named about six key pillars (CI/CD and cloud among them). This course covers roughly **40%** of the DevOps curriculum, since a lot of it sits inside cloud (the lecturer's estimate). By the end of Module 12 you will have a good idea of the skill set.

#### Reading
- Every module has a **recommended book**, posted on the discussion forum.
- For Thomas Erl's two books, the lecturer recommends *Cloud Computing: Concepts, Technology and Architecture* over *Cloud Computing Design Patterns*.

---

### 5. Questions Raised in the Live Class

| Question | Answer |
|---|---|
| **Is cloud just storing and accessing data on the internet?** | That is one element. The cloud solves many more problems. This is explored step by step, starting with why the cloud exists and what we would lose without it |
| **Are there providers besides AWS, Azure and GCP?** | Roughly 100, including IBM, Oracle, Alibaba and DigitalOcean. People mostly choose the big three for their wide range of features |
| **What if a US provider cut off a country (a "kill switch")?** | The lecturer's view: a global cloud needs many data centres and huge investment. If a provider blocked a country, its data centres there would sit unused, so it would lose too. He compared it to a telecom company refusing a whole country |
| **Will an Indian or other home-grown cloud appear?** | Building one takes a long time. The fastest route is likely a partnership with a global giant to share data centres. A student mentioned Ola (written "Vola" in the transcript) building its own cloud to reduce dependence on the big three |
| **Does data location matter?** | A student pointed out that India requires data to remain in India (AWS has data centres there) and Europe's GDPR requires data to stay within the region. If you hold the data, you can bring services back up even if a cloud service is down. UPI was given as an example |

*Added note:* the lecturer's answer on the "kill switch" is about commercial incentives. It is not a guarantee, and organisations still weigh provider and geopolitical risk, often through **data residency** (keeping data in a chosen country or region) and **multi-cloud** (see [deployment models](../week-01-introduction-to-cloud-computing/lesson-03-cloud-deployment-models.md)). The class chose to take the deeper discussion offline so the non-technical learners were not lost.

#### Next week
The first module starts with the question most people get wrong: **why did cloud computing exist at all, what happens if it was never introduced, and how did it become inevitable?**
