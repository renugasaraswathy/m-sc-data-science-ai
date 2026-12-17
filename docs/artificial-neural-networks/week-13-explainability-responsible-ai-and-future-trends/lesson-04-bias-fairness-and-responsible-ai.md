---
title: "Lesson 4: Bias, Fairness and Responsible AI"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 13: Explainability, Responsible AI and Future Trends</span> → Lesson 4: Bias, Fairness and Responsible AI

---

# Bias, Fairness and Responsible AI

## Key Concepts

### 1. Bias and Fairness in AI Systems

- **Bias** = **systematic differences in how a model behaves across groups**. It is not about opinions or intent.
- Example: a loan model approves fewer applicants from one group **even with similar financial profiles**. It may be accurate overall while its **errors are unevenly distributed**, invisible in aggregate metrics.

**Where bias comes from (usually the data, not malice)**
| Source | Example |
|---|---|
| **Historical bias** | past hiring favoured certain groups, so the model reproduces it |
| **Representation bias** | few images of certain skin tones, so face recognition is worse for them |
| **Measurement bias** | using **zip code** as a proxy for creditworthiness encodes socio-economic or racial information |
| **Deployment bias** | a healthcare model trained in one country, used in another |
| (also) **data and labelling bias, context change** | rare classes under-sampled; meanings that shift over time |

- ★ **Accuracy ≠ fairness.** A diagnosis model with **95% accuracy** is unfair if its errors fall mostly on one group (e.g. under-diagnosing women). Optimising the **average** hides disparities. Fairness asks **who the model is right or wrong for**.
- Consequences: denied opportunities (finance), delayed treatment (healthcare), reinforced inequality (legal). It is an **ethical, legal and social** responsibility, not only a technical one.

#### Practical points from the live class
- Imbalance example: a cat vs dinosaur classifier with very few dinosaur images has very different **error rates per class**, a pure data bias.
- **Representation bias example:** historical income or employment data under-represents women, so a model trained on it predicts poorly for today.
- How practitioners work: split the data into **groups using domain knowledge** (gender, race, rural vs urban), **compare error rates across groups**, and aim for good performance **at group level, not only overall**. Required in credit, finance, legal and government-benefit settings.

---

### 2. Fairness Metrics and Detection

- Start by identifying **protected attributes** (gender, race), split the validation data by group, and **compute metrics per group**. Large gaps signal possible unfairness.
- Example: a 90%-accurate loan model approves **80%** of one group but only **50%** of another with similar profiles. Accuracy alone hides it.

| Metric | Question it asks |
|---|---|
| **Demographic parity** | do all groups get **positive outcomes at similar rates**? |
| **Equal opportunity** | among people who **truly deserve** a positive outcome, are groups treated equally? (equal true-positive rate) |
| **Equalised odds** | equal **correct approvals and incorrect rejections** across groups |

- ★ These metrics **can conflict**. If groups have different **base rates** (e.g. disease prevalence), it may be **mathematically impossible** to satisfy demographic parity and equalised odds together. Fairness involves **explicit trade-offs and value judgements**.
- Monitor during validation **and deployment**. Example finding: a much higher **false-negative rate** for one group means investigate. It is **continuous, not a one-time check**.

---

### 3. Mitigation Strategies

```mermaid
flowchart LR
    A["Pre-processing<br/>fix the data"] --> B["In-processing<br/>change the training"] --> C["Post-processing<br/>adjust the decisions"]
```

| Stage | Examples |
|---|---|
| **Pre-processing** | **rebalance** (resample or reweight) under-represented groups; **correct biased labels** |
| **In-processing** | add a **fairness constraint to the loss** that penalises error-rate gaps; **adversarial debiasing** (a second model tries to infer the protected attribute from the representation, the main model learns to prevent it) |
| **Post-processing** | different **decision thresholds per group** to equalise false-negative rates (easy, but raises transparency and policy questions) |

- Fairness interventions often **reduce overall accuracy**, and helping one group may hurt another. Mitigation is **not purely technical**: it needs **value judgements**, depends on context, and there is **no universal solution**.
- Responsible AI = conscious design, **documentation and ongoing monitoring**, not a one-time fix.

#### Practical points from the live class
- **AI governance** falls under "responsibility". It is mostly **theoretical and evolving**: how governments set rules as AI-driven failures, outages and **job impacts** grow.
