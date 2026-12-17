---
title: "Lesson 5: Robustness and Uncertainty"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 10: Model Evaluation and Performance Metrics</span> → Lesson 5: Robustness and Uncertainty

---

# Robustness and Uncertainty

## Key Concepts

### 1. Why Neural Networks Fail Under Perturbations

#### The idea
- Real inputs are never clean: noisy measurements, imperfect sensors, natural variation. A reliable model should be **stable under small changes**.
- A **perturbation** is a small, realistic change that does **not** change the true label.
- ★ **Robustness is a separate property** from accuracy. A model can be accurate **and** well calibrated, yet fragile.

#### Example
- An image of a polar bear: 85% confident "polar bear". Add a tiny, invisible perturbation and the model becomes **100% confident it is a dishwasher**.
- ★ **Instability plus confidence** is the dangerous combination.

#### Why it happens
- **Highly non-linear** decision boundaries.
- **High-dimensional inputs**: small changes along certain directions have large effects.
- Training optimises **average performance**, not **local stability**.

#### Robustness vs generalisation
| | Generalisation | Robustness |
|---|---|---|
| About | performance on **new** examples | stability **around** a given example |
| Tested by | a standard test set | **perturbation tests** |

- A model can generalise well and still be locally unstable. Trustworthy systems need **both**. Standard test sets never probe the neighbourhood of each point.

#### Practical points from the live class
- Real data also **drifts over time** (new user groups, changed conditions), so small variation is normal and the model should cope.
- Deeper networks are prone to this because you never know **which random patterns** they have learned.
- Example: changing rooms from 2 to 2.1 should not change a house price tenfold.

---

### 2. Perturbation Tests and Sensitivity Curves

```mermaid
flowchart LR
    A["Train normally<br/>once"] --> B["Baseline accuracy<br/>on clean test data"]
    B --> C["Add Gaussian noise to X_test<br/>strength 0 → 1"]
    C --> D["Measure accuracy<br/>at each noise level"]
    D --> E["Plot sensitivity curve"]
```

- Baseline accuracy ≈ 95%. Only the **test inputs** are perturbed. The **model is not retrained**.

| Curve shape | Meaning |
|---|---|
| **Flat** | very robust (rare in practice) |
| **Gradual decline** | graceful degradation, the healthy case |
| **Sharp collapse** | high sensitivity: the model learned fragile patterns |

- In the demo: no change up to noise ≈ 0.1, a slight drop around 0.2 (to ~92-93%), then a steady decline.
- ★ **Two models can have the same accuracy and very different robustness.** A model that fails under tiny perturbations cannot be trusted in production.

#### Practical points from the live class
- Intuition: a feature value of 10 may arrive as 9.8 or 10.1 because of **measurement error**. Predictions should stay consistent.
- A student asked whether this is training on noisy data. **No.** Noise is added to `X_test` only, then predictions and accuracy are recomputed.

---

### 3. Uncertainty: Softmax, Entropy and Multi-class Probabilities

- Networks output **probability distributions**, not just predictions.
- **Confidence** = the **highest** predicted probability. **Uncertainty** = how **spread out** the probabilities are.

| Entropy | Meaning |
|---|---|
| **Low** | probability concentrated on one class: confident |
| **High** | probability spread across classes: uncertain |

- Demo: 4-class problem, accuracy ≈ 86%. For each sample you get a probability vector, the predicted class, and its **softmax entropy**.
- Entropy distribution is **skewed towards 0** (mostly confident, sometimes uncertain).
- ★ **Correct** predictions: average entropy ≈ **0.17**. **Incorrect** predictions: ≈ **0.49**. Wrong answers tend to be **less certain**, so entropy is a useful warning signal.
- Caveat: uncertainty is **informative but imperfect**. Models can still be **confidently wrong**. Treat it as a **signal, not a guarantee**.
