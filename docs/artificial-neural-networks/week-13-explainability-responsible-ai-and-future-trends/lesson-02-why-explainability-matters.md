---
title: "Lesson 2: Why Explainability Matters"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 13: Explainability, Responsible AI and Future Trends</span> → Lesson 2: Why Explainability Matters

---

# Why Explainability Matters

## Key Concepts

### 1. Why Explainability Matters in Modern AI

- Traditional ML judged a model by **test accuracy**, even if its reasoning was opaque. That breaks down in **high-stakes** uses (healthcare, finance, hiring, legal): *why* a decision was made matters as much as *what* it was.
- Deep networks **do not explain themselves**. They can be accurate and confident while relying on **incorrect, biased or dangerous** patterns: shortcuts and spurious correlations that go unnoticed until harm occurs.
- ★ **High accuracy does not guarantee correct reasoning.** Two models can score the same while using very different internal signals.

| Explainability helps to... | |
|---|---|
| inspect and **debug** model behaviour | check reasoning against **domain knowledge** |
| **detect bias** | meet **regulatory and audit** demands |

- It is a **safety mechanism**: it is about **risk reduction**, not only curiosity.

#### Practical points from the live class
- Compare with **linear regression**: you can read each feature's weight. In a neural network you have **no clue** what the hidden layers are doing for a given output.
- A model may learn **noise or spurious correlations**. Example: a financial model must not be biased by **gender or race**; explainability helps uncover that.
- **Regulation example:** if a bank denies a loan, it needs a **justification**. Without transparency the system is not acceptable. Regulated domains (banking, audit, legal) still prefer **simple models**, often logistic regression, because they are easy to explain. Even a move to **XGBoost** has been hard for them.
- Where regulation is light (say, an **OTT recommendation system**) a complex neural network with **post-hoc explanations** is fine.

---

### 2. Interpretability vs Explainability

| | **Interpretability** | **Explainability** |
|---|---|---|
| Meaning | the model is **understandable by design** | **after training**, add methods to explain a (black-box) model |
| Nature | **intrinsic** | **external / post hoc** |
| Scope | **global** understanding of the whole model | usually **local**: explains **one prediction** |
| Models | linear/logistic regression, small decision trees, rule-based systems | complex deep models |
| Cost | limited complexity | needs extra methods, may mislead |
| Examples of tools | read the equation or the tree | feature attribution, saliency maps, LIME, SHAP |

- They are **not interchangeable**, and mixing them up creates wrong expectations.
- Choosing between them is a **design decision**: strict-transparency domains favour interpretable models; most modern deep learning relies on explainability.

```mermaid
flowchart TD
    A["Need for transparency"] --> B{"How strict?"}
    B -->|"very strict<br/>law, credit, audit"| C["Interpretable model<br/>logistic regression, small tree"]
    B -->|"performance matters most"| D["Complex model + post-hoc explanation<br/>LIME, SHAP, saliency, Grad-CAM"]
```
