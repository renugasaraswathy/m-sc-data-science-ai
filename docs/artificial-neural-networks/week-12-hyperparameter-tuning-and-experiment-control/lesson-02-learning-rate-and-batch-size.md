---
title: "Lesson 2: Learning Rate and Batch Size"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 12: Hyperparameter Tuning and Experiment Control</span> → Lesson 2: Learning Rate and Batch Size

---

# Learning Rate and Batch Size

## Key Concepts

### 1. Learning Rate: The Most Important Hyperparameter

- Update rule: **w_new = w_old − η · ∂L/∂w**. The **learning rate η** scales **every change to every weight**.
- Picture walking downhill: the gradient gives the **direction**, the learning rate gives the **step size**.

| Learning rate | Behaviour |
|---|---|
| **too small** | loss falls very slowly. Stable but inefficient, can get stuck in poor solutions |
| **just right** | smooth decrease and convergence |
| **too large** | overshoots the minimum: oscillation, in extreme cases **divergence** (NaN) |

**Demo:** same small feed-forward net, four learning rates, loss on a log axis:

| lr | What happened |
|---|---|
| 0.0001 | very slow, stable but inefficient |
| 0.01 | **smooth, converges** (healthy) |
| 0.1 | oscillates, struggles to converge |
| 1 | diverges, training fails |

- A bad learning rate can break training **even with good data and a good model**.
- ★ **Always tune the learning rate first.** Diverging → reduce it. Too slow → increase it **cautiously**.
- It interacts with batch size and the optimiser. Small batches, large models and regularisation all make training **more sensitive** to it.

#### Practical points from the live class
- **There is no universal best value.** Typical start values are around **0.01 or 0.001**, but your data might want 0.1. Do one or two quick runs and watch. A rate that is too high shows up within a few epochs (NaNs, loss shooting up).
- In the **fine-tuning stage** you lower the rate, by a factor of 10 or 100 (learning-rate schedules from earlier weeks).
- Practical routine for a big model (hours or days of training): run the **first 5-10 minutes or ~100 epochs** while watching closely, and only then let it run long. Use TensorBoard to monitor, stop if things go wrong and **resume from a checkpoint**.
- Picking from the demo curves is a **judgement call**: the 0.01 or the 0.1 line could both be defensible depending on other factors.
- With very large datasets you cannot do a full epoch per test. Count **updates** instead and plot the loss from, say, 10-20 updates (a subset or mini-batches).

---

### 2. Batch Size and Its Effect on Training

- **Batch size** = how many samples are used to compute **one gradient update**. It does **not change the objective**, it changes **how we move** on the loss surface.

| Batch size | Updates | Effect |
|---|---|---|
| **Small** (e.g. 16) | frequent, **noisy** | noisy loss curve, often better exploration, can escape sharp regions |
| **Medium** (64, 256) | balanced | the practical choice |
| **Full batch** | one per pass, almost deterministic | smoothest curve, fewer updates, **can converge to sharper minima**, often too big to afford |

- Demo: same data, model and optimiser, only batch size varies (16, 64, 256, full). Small batches show high variability in **gradient magnitude**; large ones are stable; full batch is almost deterministic.
- ★ Trade-off: **stability vs exploration**. In practice **batch size and learning rate are tuned together**.

#### Practical points from the live class
- **How they pair:** a **larger learning rate needs a larger batch**; with a **small batch** (high-variance, noisy gradient) you cannot afford a large learning rate. A larger batch gives a stable gradient, which gives you room to move faster.
- **Batch size and weight updates:** the weights are updated **once per batch**. With 64 per batch, an update happens after each 64 rows. Halving to 32 doubles the number of updates per pass over the data.
- **Choosing it:** batch size is largely limited by **hardware and time per update**, and larger batches are fine if you have the compute (256, 1024, 2048, ...). Then tune the learning rate on top (even a simple "narrow the range" search).
- A bigger batch means the model learns from **more data per step**, so the learning is steadier.

> **Added note:** an **epoch** is one full pass over the training data. A **batch/iteration** is one gradient update. A student's confusion about "epoch vs batch" came from loosely mixing these: the weights are updated per batch, not per epoch.
