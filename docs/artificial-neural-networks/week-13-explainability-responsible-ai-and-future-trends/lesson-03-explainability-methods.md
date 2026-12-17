---
title: "Lesson 3: Explainability Methods"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 13: Explainability, Responsible AI and Future Trends</span> → Lesson 3: Explainability Methods

---

# Explainability Methods

## Key Concepts

```mermaid
flowchart TD
    A["Explainability methods"] --> B["Feature importance<br/>saliency maps (gradients)"]
    A --> C["Perturbation-based<br/>LIME, SHAP (model-agnostic)"]
    A --> D["Model-specific<br/>Grad-CAM, integrated gradients"]
```

### 1. Feature Importance and Saliency Maps

- **Feature importance** asks: **which inputs mattered most?** Globally (whole model) or locally (one prediction). Example: which **words** drove a sentiment prediction, or which **pixels** drove an image class.
- A **saliency map** gives each **input pixel** an importance score and shows it as a **heat map** (images only).
- **How:** compute the **gradient of the output with respect to each input pixel**. A large gradient means a small change in that pixel changes the output a lot, so it is important.
- Example: for a photo of lions, the **faces** light up red, not the grass or bodies. It shows **where the model is looking** to decide the class.
- Great for **debugging**: is the model looking at meaningful regions or **spurious ones**? But they show **influence, not reasoning**, and can be **noisy and unstable**. Use as a **diagnostic, not proof**.

#### Practical points from the live class
- Packages exist, so you do not code this by hand. What matters is the **intuition**.

---

### 2. Perturbation-based Methods (LIME and SHAP)

- Idea: **if a small change to a feature causes a large change in the prediction, the feature is important.** Same intuition as saliency, but now it is **model-agnostic**: it works with any model, any data, treating the model as a **black box** you only query.

| | **LIME** | **SHAP** |
|---|---|---|
| Stands for | Local Interpretable Model-agnostic Explanations | SHapley Additive exPlanations |
| How | perturb the input many times around **one prediction**, query the black box, **fit a simple local model** (e.g. linear). Its weights are the explanation | treats each feature as a **player** in a game (game theory) and computes its **average contribution** over all feature combinations |
| Character | faster, more heuristic | slower, **theoretically grounded**, more consistent across runs |
| Scope | local | **local and global** |

- Limitations: can be **computationally expensive**, **sensitive to how perturbations are generated**, local explanations may not generalise, and may mislead if perturbed inputs fall off the real data.
- ★ **LIME and SHAP are heavily used in industry**, especially for **tabular data**.

#### Practical points from the live class
- Both answer the same question with **different implementations**.

> **Added note:** the lecture described LIME and SHAP as "almost the same thing". They share the goal, but **LIME fits a local surrogate model** while **SHAP uses Shapley values** with stronger guarantees. They can disagree.

- A student asked about an outlier near a decision boundary. Outliers matter most on **small data**; on large datasets a feature's influence reflects its importance more than a few outliers.

---

### 3. Model-specific Methods

- Generic methods treat the model as a black box. **Model-specific** methods use the network's **internal structure** (activations, gradients).

| Method | Idea | Best for |
|---|---|---|
| **Grad-CAM** (Gradient-weighted Class Activation Mapping) | take the **gradient of the class score with respect to the convolutional feature maps**, combine them into a **heat map** of the regions important for that class | **CNNs and images**; visual, class-specific |
| **Integrated gradients** | **accumulate gradients along a path** from a **baseline input** to the real input, attributing the prediction to input features | more general, feature level; **depends on the baseline choice** |

- Grad-CAM is like saliency, but uses **feature maps** instead of raw input pixels.
- They are still gradient based: can be **noisy, design-sensitive, not causal**.

#### Practical points from the live class
- Visual methods are common for images. For **tabular** data, people mostly use **LIME and SHAP**.

---

### 4. Strengths and Limitations

**Strengths:** more **transparency and trust**, help **debug**, expose **spurious correlations**, vital in regulated domains.

**Limitations**
- Mostly **local** (you cannot learn what the model learned overall), assumption-dependent, **sensitive to noise**, can be **unstable for similar inputs**.
- ★ **Influence, not causation.** The features highlighted are correlated with the output, not necessarily the cause. Same issue in classical ML (trees, forests).
- Biggest risk: **overconfidence**. An explanation that looks sensible is not proof of the true reasoning.

**How to use them well:** as a **diagnostic and investigative tool**; use **multiple methods** and look for consistent patterns; treat explanations as **hypotheses, not facts**; combine with **rigorous evaluation and domain expertise**; focus on **patterns, not single examples**.
