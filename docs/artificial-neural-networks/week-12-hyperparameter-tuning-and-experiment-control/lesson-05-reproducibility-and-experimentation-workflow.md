---
title: "Lesson 5: Reproducibility and a Systematic Experimentation Workflow"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 12: Hyperparameter Tuning and Experiment Control</span> → Lesson 5: Reproducibility and a Systematic Experimentation Workflow

---

# Reproducibility and a Systematic Experimentation Workflow

## Key Concepts

### 1. Ensuring Reproducibility

- **Reproducibility** = same code under the same conditions gives the **same results**. Easy in ordinary software, **surprisingly hard in deep learning**.

**Why it breaks**
- **Random weight initialisation.**
- **Data shuffling** differs per run (mini-batch sampling).
- **Non-deterministic GPU operations.**
- **Dropout** is random by design.
- Multi-threading and parallel execution can reorder computations.

**Why it matters:** you cannot trust improvements, cannot **isolate the cause** of a change when debugging, and cannot **fairly compare** experiments.

**Demo:** the same code run twice with **no seeds** gave **94% vs 93.6%**. With the NumPy and PyTorch seeds and the data split seed set (42), both runs gave **exactly 92.3%**.

**Checklist**
- Fix **all random seeds** (NumPy, PyTorch, the data split).
- Fix the **train/validation/test splits**.
- **Log all hyperparameters** and reuse them exactly.
- **Save model checkpoints**.
- Track **software versions** (framework, drivers, hardware).
- Avoid mixing multiple runs in the same logs.
- ★ Reproducibility is **not automatic. It must be engineered.**

#### Practical points from the live class
- Seeds appear in earlier notebooks too (e.g. `train_test_split(..., random_state=42)`). Without a fixed split you do not know whether a change came from your **learning rate** or from a **different data split**.
- In the demo the two unseeded runs happened to match, which is chance. Normally they differ.
- Related practical question: when a **time-series** dataset has a class that only appears early (e.g. room occupancy 0-3, ~80% zeros), a chronological split can leave it out of validation and test. Ideally **keep the chronology**; breaking it is a judgement call depending on how large that class is. This was left as a discussion point.

> **Added note:** the lecturer mentioned seeding "CUDA or PySpark". The relevant libraries here are **PyTorch** (including its CUDA seed) and **NumPy**.

---

### 2. A Systematic Experimentation Workflow

```mermaid
flowchart TD
    A["1. Define the problem<br/>dataset, metric, what success looks like"] --> B["2. Build a baseline<br/>simple classical model + simple network"]
    B --> C["3. Plan the tuning<br/>which hyperparameters, ranges, validation strategy"]
    C --> D["4. Run controlled experiments<br/>fixed seeds, tracked configs, checkpoints, logs"]
    D --> E["5. Select the best model on VALIDATION data"]
    E --> F["6. Evaluate ONCE on the test set"]
```

- **Baseline first:** it shows the pipeline works and gives a reference, so you can tell **real improvement from random fluctuation**. It also tells you whether a complex model earns its cost.
- ★ **Never use the test set for tuning.** Select on validation, test **once** at the end, to stay protected from overfitting to your experiments.

#### Practical points from the live class
- Everything has a **cost in production**, so **the simpler the better**. A neural network must justify itself against a simple model.
- If tuning leaves two or three equal candidates, train each and compare on the held-out data.
