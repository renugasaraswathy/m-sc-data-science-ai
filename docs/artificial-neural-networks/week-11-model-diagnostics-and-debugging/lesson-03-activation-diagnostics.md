---
title: "Lesson 3: Activation Diagnostics"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 11: Model Diagnostics and Debugging</span> → Lesson 3: Activation Diagnostics

---

# Activation Diagnostics

## Key Concepts

### 1. Dead ReLUs: Detection and Causes

- A ReLU outputs **0 for negative inputs**. Its gradient there is **also 0**, so the neuron's weights stop updating and it **cannot recover**. These are **permanent dead regions**.
- **Detect** by registering a **forward hook** on the ReLU layers and measuring the **fraction of activations that are exactly zero**, per layer and per epoch.
- Demo: a **deliberately high learning rate (1.5)**, 100 epochs. Some layers quickly reach **70-80% zeros**.

**Common causes:** high learning rate, poor initialisation, large negative biases, deep networks without normalisation.

#### Practical points from the live class
- Demo with lr = 10: layers 1, 3 and 5 tracked; after about epoch 20, **70-75% of the ReLUs in layers 3 and 5 were dead**, leaving only ~25% working.
- ★ **Rule of thumb:** roughly **40-60% zeros is normal and healthy** for ReLU (sparsity). Above about **60-65%** is a concern.
- Fixes: **lower the learning rate, better initialisation, batch normalisation, or switch to Leaky ReLU**.
- After changing hyperparameters you must **retrain from scratch**.
- ReLU is the focus because it is the most commonly used activation.

---

### 2. Activation Saturation in Sigmoid and Tanh

- **Saturation**: sigmoid flattens near **0 and 1**, tanh near **−1 and 1**. There the **derivative is close to 0**, so gradients shrink, learning slows or stops and early layers stop updating.

| | Healthy | Saturated |
|---|---|---|
| Sigmoid activations | spread in the middle (about 0.2-0.8), bell-shaped | piled up at **0 and 1**, almost nothing in between |
| Tanh activations | bell-shaped around 0 | piled up at **−1 and +1** |

- Demo: saturation was **induced by forcing large pre-activations** (very large initial weights).

| Dead ReLU | Saturated sigmoid/tanh |
|---|---|
| outputs **exactly 0** | outputs a **near-constant** value |
| both give near-zero gradients, both silently reduce capacity | |

#### Practical points from the live class
- Real-world causes: **very large initial weights**, values exploding through the network, or a network that **needs normalisation but has none**.
- The fix is a change to **weights, learning rate or normalisation**; then iterate and compare.

---

### 3. Monitoring Activation Distributions

**Healthy** (ReLU net, lr 0.01, 20 epochs):
- **Across layers:** box plots with similar spread and medians; no layer collapsed or saturated.
- **Across time** (one layer, several epochs): similar distributions, no drift or collapse.
- **Fraction of zeros over time:** hovers around **50%**, stable or slowly varying.

★ **The trend matters most.** A slow, unbounded rise in the zero fraction signals growing dead ReLUs, and it can happen **while the training loss still decreases**.

```mermaid
flowchart TD
    A["Check activation plots"] --> B{"Distributions similar<br/>across layers and epochs?"}
    B -->|"yes"| C["Healthy: move on"]
    B -->|"no"| D{"What pattern?"}
    D -->|"zero fraction rising"| E["Dead ReLUs: lower lr, Leaky ReLU, better init"]
    D -->|"piled at limits"| F["Saturation: fix init, add normalisation"]
```
