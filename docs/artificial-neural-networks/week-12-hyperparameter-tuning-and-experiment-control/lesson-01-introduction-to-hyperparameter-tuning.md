---
title: "Lesson 1: Introduction to Hyperparameter Tuning and Experiment Control"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 12: Hyperparameter Tuning and Experiment Control</span> → Lesson 1: Introduction to Hyperparameter Tuning and Experiment Control

---

# Introduction to Hyperparameter Tuning and Experiment Control

## Key Concepts

### Training a model is running an experiment
- Up to now: how networks work, train and fail. Remaining question: **how do we design training runs that actually succeed?**
- Two people can train the same model and get very different results. Training is **not deterministic** in practice: learning rate, batch size, initialisation, data order and randomness all affect the outcome.
- ★ So training is an **experiment**, and experiments must be **controlled**.

```mermaid
flowchart LR
    A["1. Hyperparameters that matter<br/>learning rate, batch size"] --> B["2. Automated tuning<br/>grid, random, Bayesian"] --> C["3. Control and track<br/>reproducibility, workflow"]
```

### The hyperparameters that matter
- A network exposes **hundreds of knobs**, but only a few dominate. Focus on these four first:

| Hyperparameter | Controls |
|---|---|
| **Learning rate** | how fast and how stably it learns |
| **Batch size** | gradient noise and update frequency |
| **Model capacity** (depth, width) | how complex a pattern it can represent |
| **Regularisation strength** | how much it overfits |

- If these are badly chosen, **no optimiser or architecture can save the model**. The rest is fine-tuning.
- ★ Of the four, **learning rate and batch size** come first. Without tuning them, nothing else works.

### They interact: balance, don't tune in silos
| Situation | What it needs |
|---|---|
| large learning rate | a **larger batch size** to steady the noisy updates (see Lesson 2) |
| large model | **stronger regularisation** |
| small dataset | a **smaller model** |

> **Added note:** the video says "a large learning rate may require a smaller batch size". The live class corrected this: it is the other way round. Large learning rate pairs with a **larger** batch, and a small batch (noisy gradients) needs a **smaller** learning rate. See Lesson 2.

#### Practical points from the live class
- Fast learning = **less stable**; slow learning = **more stable**. Tuning looks for the sweet spot: not too slow, not unstable.
- The hyperparameters also decide how much **overfitting** happens and how much **capacity** the model has.
- Course arc: architecture (early weeks) → debugging (last week) → **tuning** → repeating experiments reliably.
- Tuning matters **more for neural networks** than for models like random forest or XGBoost, where skipping it costs less.
