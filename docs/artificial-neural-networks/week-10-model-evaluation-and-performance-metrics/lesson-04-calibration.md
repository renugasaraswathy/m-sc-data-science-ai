---
title: "Lesson 4: Calibration"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 10: Model Evaluation and Performance Metrics</span> → Lesson 4: Calibration

---

# Calibration

## Key Concepts

### 1. Calibration Fundamentals

#### What calibration means
- Accuracy does not say **how confident** a model should be. A model can be accurate yet badly calibrated.
- ★ **Calibration = honesty about confidence.** If the model says 80% confident, it should be right about **80% of the time** in those cases. It is not about being right, but about **knowing how sure to be**.

| Miscalibration | Meaning |
|---|---|
| **Overconfident** | predicted probability is **higher** than the real accuracy |
| **Underconfident** | predicted probability is **lower** than the accuracy justifies |

- Both matter because downstream systems use the probabilities directly. Modern networks tend to be **overconfident**, and **softmax outputs are often mistaken for true confidence**.

#### Reliability curve (diagram)
```mermaid
flowchart LR
    A["Model probabilities"] --> B["Group into bins<br/>0-10%, 10-20%, ... 90-100%"]
    B --> C["Per bin: average confidence<br/>vs actual accuracy"]
    C --> D["Plot: x = confidence, y = accuracy"]
    D --> E["Perfect calibration = diagonal line"]
```

- **Above** the diagonal: model **underconfident**. **Below** the diagonal: model **overconfident**.

#### Expected calibration error (ECE)
- One number that summarises the reliability curve: the **weighted average gap** between confidence and accuracy across the bins. **Lower = better calibrated.**
- Handy for **comparing models quickly** without reading plots.

> **Added note:** the live class described ECE as "the area between the curve and the diagonal". That is only a rough picture. Precisely, it is the **average of the per-bin gaps, weighted by how many predictions fall in each bin**.

#### Demo
- Binary data, moderately deep network, 50 epochs: **accuracy about 95%**, probabilities mostly near 0 or 1 (very confident).
- **ECE ≈ 0.045**, i.e. predicted probabilities are off from the true correctness by about **4-5 percentage points** on average. Like saying "80% confident" actually means 75-85% correct.

#### Practical points from the live class
- In the demo some bins were far off: a bin where the model predicted about 30% had an actual positive rate near 70% (**underconfident**), and another where it said ~80% was right only ~50% of the time (**overconfident**). A well-calibrated model hugs the diagonal.
- **How confidence is computed:** bucket the predicted probabilities (10 bins), take every prediction in a bucket, and see how often those are actually right. It should match the bucket's probability.
- **Why it matters:** if the data distribution shifts slightly, an under- or overconfident model's real-world performance will not match what you saw in training.
- Always create this view for binary classifiers. **Accuracy is one metric, calibration is another.**

---

### 2. Improving Calibration: Temperature Scaling and Ensembles

Both are applied to an **already-trained model**, without retraining.

| Method | How it works | Demo result |
|---|---|---|
| **Temperature scaling** | divide the **logits** by a temperature T, then apply sigmoid/softmax. T > 1 softens overconfident outputs | T = 2: **ECE 4.5% → about 2%**, accuracy unchanged (~95%) |
| **Ensembles** | average the probabilities of several independently trained models. Each is overconfident in a different way, so averaging reduces extreme confidence | simulated 5-model ensemble: ECE ~4.1% (small gain) |

- ★ Temperature scaling **fixes confidence directly and does not change accuracy**. Ensembles improve calibration **indirectly** through averaging. Both reduce overconfidence.
- Calibration is essential whenever **probabilities drive decisions**.
- In the demo the ensemble was only **simulated** (small perturbations to the logits), not five truly separate networks.

#### Practical points from the live class
- Temperature scaling and other calibration methods are "good to know". The details are not the focus.
