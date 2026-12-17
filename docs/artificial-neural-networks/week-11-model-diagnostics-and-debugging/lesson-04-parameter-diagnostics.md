---
title: "Lesson 4: Parameter Diagnostics"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 11: Model Diagnostics and Debugging</span> → Lesson 4: Parameter Diagnostics

---

# Parameter Diagnostics

## Key Concepts

### 1. Weight Distribution Drift

- Weight distributions reveal whether learning is **balanced across layers**, whether weights are **collapsing or exploding**, and whether some layers are **effectively untrained**. Loss curves often hide these.
- Stable setup (lr 0.01, 20 epochs): at the final epoch the layers show **similar distributions**, no extreme spread or collapse, no layer dominating. Over time one layer's distribution stays **largely stable**.

#### Practical points from the live class
- In the demo, weights in every layer sat in roughly **−0.1 to +0.1**. What you want: similar across layers, **no extremes**, and no **sudden jumps over time** (a jump means a huge gradient was applied).
- ★ In practice, **most problems are found in the first two steps** (gradients, activations). The weights are the last place you look.

---

### 2. Weight Norms and Training Signals

- A **weight norm** compresses a layer's weights into one number: a "heartbeat" of training. It shows how large updates are, whether pressure is balanced, and whether weights are exploding, shrinking or frozen.
- Healthy: hidden layers have **similar L2 norms** that grow **smoothly and gradually**. The **output layer** has a smaller norm and grows more slowly (it maps to a single logit, has fewer parameters and is tightly tied to the loss).

| Norm behaviour | Meaning |
|---|---|
| **flat** | layer frozen or undertrained |
| **exploding / spikes** | unstable optimisation |
| **smooth growth** | healthy |

- ★ **Trends matter more than absolute values.** Different layers are *expected* to behave differently.

---

### 3. BatchNorm Statistics and Diagnostics

- A batch-norm layer keeps a **running mean and running variance** of the activations it sees. Monitoring them reveals unstable feature distributions or layers not learning.
- Demo: BN inserted **between each linear layer and its activation**; running mean/variance recorded per layer and epoch.
- At the final epoch the layers show **different** mean and variance magnitudes. That is **normal**: each layer works at a different abstraction level.
- Misconceptions: statistics do **not** need to converge to the same value, **small variance is not inherently bad**, and these are **diagnostic tools, not correctness tests**.

#### Practical points from the live class
- Batch norm is used in the **forward pass only**, to keep each layer's outputs in a sensible range. It is like standard-scaling the inputs, but applied **between layers**. It is not a backpropagation step.
- You can picture it as an extra layer, though it is really a **transformation**.
- BN statistics are rarely needed: a "when nothing else works" option.

> **Added note:** the lecturer described batch norm as "not a learning step" and "mean divided by variance". Precisely, it **subtracts the batch mean and divides by the standard deviation**, then applies **learnable scale and shift parameters** (γ and β), so it does have a few trainable parameters.

---

### 4. Identifying Parameter Anomalies

Compare against a **healthy baseline** (smooth norm growth, no frozen or exploding layer).

| Anomaly | How it was induced | Signal |
|---|---|---|
| **Frozen layer** | `requires_grad = False` on one layer | that layer's weight norm is **flat** across epochs (a misconfiguration) |
| **Exploding weights** | learning rate raised | norms **grow rapidly and unevenly**, sudden spikes, risk of divergence or NaNs |
| **Undertrained output layer** | much smaller learning rate for the output layer | one layer's norm grows **much more slowly**; a bottleneck |

- ★ Flat norms = frozen or disconnected, rapid growth = instability, slow growth = undertraining.
