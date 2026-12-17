---
title: "Lesson 3: Automated Hyperparameter Search"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 12: Hyperparameter Tuning and Experiment Control</span> → Lesson 3: Automated Hyperparameter Search

---

# Automated Hyperparameter Search

## Key Concepts

### 1. Why Manual Tuning Is Not Enough

- Beginners try a few values and change things when it fails. That breaks down quickly because training dynamics are **highly non-linear**: small changes can completely change behaviour, so intuition is unreliable.
- The search space **explodes**: 4 hyperparameters with 10 options each = **10,000 experiments**.
- Humans also stick to **familiar values and early results**, which introduces bias and misses better settings.
- Automated search explores widely, **removes bias** and finds settings people would not try.

---

### 2. Grid Search and Random Search

```mermaid
flowchart LR
    A["Define the search space<br/>learning rate, batch size"] --> B{"Method"}
    B -->|"grid"| C["try every combination"]
    B -->|"random"| D["sample N random combinations"]
    C --> E["pick best validation score"]
    D --> E
```

| | Grid search | Random search |
|---|---|---|
| Idea | try **all** combinations of listed values | **sample** values from distributions, for a fixed number of trials |
| Pros | exhaustive, simple | covers more distinct values, finds good settings sooner |
| Cons | expensive, **wastes trials on unimportant dimensions** | results vary between runs |

- Demo: 3 learning rates × 3 batch sizes = **9 runs** for grid search. Best accuracy **92.5%** at lr 0.01 (batch 32 and 64 tied). Learning rate mattered more than batch size.
- Random search with the **same 9 trials** hit 92.5% on its very first trial and explored learning rates not on the grid.
- ★ Random search is the **default baseline in practice**. Both need a **validation split** and a **fixed training budget**.

#### Practical points from the live class
- **Why random tends to win:** not every hyperparameter matters equally, and with few important ones, random trials try **many distinct values of those**, while a grid repeats the same few. Over many runs random reaches good results faster, though on one run either can win by luck.
- Many configurations give **nearly the same score** (e.g. 92.5 vs 92.08), so a good one often appears early. When results are close, a sensible rule is to **pick the best validation score**.
- Another sensible manual approach: **fix batch size from your hardware**, then narrow down the learning rate by trying a few values in a range ("binary-search-like" narrowing).

---

### 3. Bayesian Optimisation (High-Level Intuition)

- Each training run is **expensive**, so we want good settings in **few trials**.
- Idea: treat performance as an **unknown function of the hyperparameters**. Every run gives one data point. Fit a **probabilistic model** of that function and use it to decide **what to try next**: "given what I have seen, where is the most promising place?"
- It balances two goals:

| Goal | Meaning |
|---|---|
| **Exploration** | try uncertain regions to discover new possibilities |
| **Exploitation** | refine near the best settings found so far |

- Finds good hyperparameters with **far fewer trials** than grid or random search.
- ★ You rarely code it yourself. Use libraries: **Optuna, Hyperopt, Ray Tune**, which plug into your training code.

#### Practical points from the live class
- Example: after ~10-15 trials the model learns the relationship between (batch size, learning rate) and accuracy, then either samples **near the current best** (exploitation) or **somewhere new** (exploration).
- Bayesian optimisation is mostly what is used for **real industrial problems**. Manual or simple search is fine for small data and small networks.
- The manual grid/random code was shown **so the concepts are clear**, not because you would normally write it.
