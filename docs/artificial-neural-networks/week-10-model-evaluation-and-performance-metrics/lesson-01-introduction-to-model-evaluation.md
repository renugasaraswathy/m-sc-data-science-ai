---
title: "Lesson 1: Introduction to Model Evaluation"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 10: Model Evaluation and Performance Metrics</span> → Lesson 1: Introduction to Model Evaluation

---

# Introduction to Model Evaluation

## Key Concepts

### Training a model is not the end of the story
- A network can reach **very high training accuracy** and still do badly in practice.
- Deep models can **overfit without obvious warning signs**, make **confident but wrong** predictions, or **break when inputs change slightly**.
- ★ That is why **evaluation is a core part of every deep learning workflow**, not an afterthought.

### Why neural networks are harder to evaluate
- They output **probabilities**, not just class labels.
- A model can be accurate overall yet **poorly calibrated**: its confidence does not match reality.
- Example: a fraud model with **99% accuracy** may still give **95-99% fraud probability** to many legitimate transactions. Accuracy alone cannot reveal that.
- They learn complex decision boundaries, so many failures are **invisible from accuracy alone**.

### Evaluation has four dimensions
```mermaid
flowchart TD
    A["Good model"] --> B["Predictive performance<br/>are the predictions right?"]
    A --> C["Generalisation<br/>does it hold on unseen data?"]
    A --> D["Confidence and calibration<br/>does its confidence match reality?"]
    A --> E["Robustness and uncertainty<br/>is it stable under small changes?"]
```

- ★ **No single metric captures all four.** Each reveals a different side of the model.

### Where this module fits
| Earlier modules | This module | Next module |
|---|---|---|
| how networks **work** and are **trained** | how to **evaluate and trust** a trained model | how to **diagnose** training problems and fix them |

#### Practical points from the live class
- The sessions from here on are **practical demos** (the theory part of the course is done): what to keep in mind when you actually implement neural networks.
- The lab notebooks are on the portal. **Run them yourself** and change the settings.
- A **sample paper** was promised for upload (the exam is about a month away).
