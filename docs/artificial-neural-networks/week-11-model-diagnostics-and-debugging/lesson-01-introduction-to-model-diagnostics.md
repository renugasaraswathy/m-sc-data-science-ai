---
title: "Lesson 1: Introduction to Model Diagnostics"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 11: Model Diagnostics and Debugging</span> → Lesson 1: Introduction to Model Diagnostics

---

# Introduction to Model Diagnostics

## Key Concepts

### From evaluating to diagnosing
- Last module: **evaluation** tells you **what** went wrong (accuracy, calibration, robustness, uncertainty).
- This module: **diagnostics** tells you **where and why** it went wrong **inside** the model. It is about "opening the black box".

### Why debugging neural networks is hard
- Deep, highly non-linear systems with many interacting parts.
- Failures are often **silent**: training runs, the loss may even fall, but **learning is not happening**.
- Common outward symptoms look alike: the model does not learn, training is unstable, the loss **plateaus, explodes (NaN) or behaves erratically**, some layers stop learning.
- ★ These failures are **not random**: they leave **internal signals** that we can read.

### The three diagnostic levels
```mermaid
flowchart LR
    A["1. Gradients<br/>is the learning signal flowing?"] --> B["2. Activations<br/>are neurons alive, dead or saturated?"] --> C["3. Parameters<br/>do weights and norms evolve sensibly?"]
```

- ★ **Always check in this order: gradients → activations → parameters.** A gradient problem flows forward into weight updates, then activations, then outputs.
- The module is **practice driven** (notebooks, plots, real failure patterns). The aim is **diagnostic intuition, not memorisation**.

#### Practical points from the live class
- Common failures you will meet: loss not changing, loss **exploding to NaN**, loss stuck, or very **unstable** loss.
- This is the second of the practical demo sessions. The notebooks are on the portal, so **run them before class**.
