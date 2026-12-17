---
title: "Lesson 2: Gradient Flow Diagnostics"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 11: Model Diagnostics and Debugging</span> → Lesson 2: Gradient Flow Diagnostics

---

# Gradient Flow Diagnostics

## Key Concepts

### 1. Why Gradient Flow Matters

- Learning happens through **gradients**. If they do not flow, parameters do not update meaningfully and **training can look normal while learning is blocked**.
- Depth hides this: gradients are transformed layer after layer, so some layers get almost **no signal** and others get **huge** updates. You only see it by inspecting **layer by layer**.

| Symptom | Meaning |
|---|---|
| near-zero gradients in **early** layers | vanishing |
| gradients blow up in some layers | exploding, unstable updates |
| wildly different magnitudes across layers | imbalanced learning |

- Loss curves alone can **fool** you: a slowly falling loss looks like learning while parts of the network are frozen.
- ★ Experienced practitioners inspect gradients **first**, because fixing gradient flow often fixes downstream issues automatically.

#### Practical points from the live class
- Update rule: **w_new = w_old − η · ∂L/∂w**. If a layer's gradient is tiny, its weights barely change, so **that layer is not learning**.

> **Added note:** the lecturer wrote the update with a plus sign in passing. Gradient descent **subtracts** η times the gradient.

---

### 2. Vanishing and Exploding Gradients: Layer-wise Behaviour

**Demo setup:** binary classification data, a deliberately **deep network (depth 10)**, because the problems hit the **early layers** and are easier to see with many layers. Track the **average gradient magnitude per layer**. Layer 10 is near the output, layer 0 near the input.

| Case | How it was induced | What the plot shows |
|---|---|---|
| **Vanishing** | initialise with **very small** weights | gradients shrink towards the early layers (scale about 10⁻¹²). Layers 0 and 1 get essentially nothing |
| **Exploding** | initialise with **very large** weights | gradients blow up towards the early layers (values in the hundreds up to over a million) |

- Both are **layer-specific**: vanishing **starves early layers**, exploding **destabilises training**.
- Plotting both on one axis hides the vanishing case because the exploding values dwarf it. Plot them **separately**.
- This motivates better **initialisation, activation choice and normalisation**.

#### Practical points from the live class
- ★ **How to read the plot:** every layer should receive some gradient, in a broadly similar band. There is **no fixed threshold**. Compare **relatively across layers**, and be worried by values **very close to zero**.
- The points are **independent layer values**, not a trend you compare neighbour to neighbour: layer 4 and layer 5 are separate quantities.
- Small initial weights are **one common cause** of vanishing gradients, not the only one. Large initial weights are a common cause of exploding gradients.
- Re-running with a different weight scale (e.g. 0.5) changes the picture. Training is **stochastic**, so results change unless the **seed** is fixed. Experiment with learning rate and initialisation (normal, He, Xavier) in the notebook.
- Debugging is like diagnosing a patient: some checks show symptoms, others do not. Do these checks as **hygiene** on any model, and dig in when training misbehaves.

---

### 3. Measuring Gradient Flow in Practice

- Track the **L2 norm of each layer's gradients at every training step**, then plot.
- Demo: moderately deep network, 30 epochs, gradient history captured.

**Two views**
- **Per-layer bar/line plot (one point in training):** is any layer near zero? Is anything exploding? A healthy profile has **no near-zero layer** and values in a reasonable range.
- **Heat map (rows = layers, columns = epochs):** bright = large gradient, dark = small. Healthy = gradients present in most layers over time, with natural fluctuation. **An entire row going dark for long = a dead or untrained layer.**

**Warning signs:** early layers near zero, sudden explosions, highly unstable gradients across epochs.

#### Practical points from the live class
- Three things to check: **magnitude across layers**, whether **early layers get usable gradients**, and whether values are **stable over time**.
- ★ **Near-zero gradients at the very start and the very end of training are normal.** Early on, little has been learned yet. Late on, the network has converged so updates shrink. Dark patches mid-training can come from flat regions or plateaus of the loss surface.

---

### 4. Real Examples of Gradient Pathologies

Same network and data, only the configuration changes. Each failure has a **signature**.

| Pathology | Typical cause | Signature |
|---|---|---|
| **Vanishing** | deep network + `tanh` + standard init | early layers **dark / tiny**, gradients grow only near the output |
| **Exploding** | too-high learning rate (e.g. 20) in a deep net | tiny early gradients, **steep growth** towards later layers (uneven amplification first, full explosion later) |
| **Dead gradient path** | extremely small init (e.g. 10⁻⁵), frozen layers, explicit gradient blocking | gradient norm **exactly 0 in every layer** |

- Dead paths are **not numerical decay**: they are a **configuration or architecture** problem.
- ★ Quick recognition: vanishing = **early layers go dark**; exploding = **large unstable spikes**; dead path = **uniformly zero**.
- Diagnose first, fix second. Most issues come from **configuration choices**.
