---
title: "Lesson 5: Debugging Workflow, TensorBoard and Experiment Tracking"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 11: Model Diagnostics and Debugging</span> → Lesson 5: Debugging Workflow, TensorBoard and Experiment Tracking

---

# Debugging Workflow, TensorBoard and Experiment Tracking

## Key Concepts

### 1. A Structured Debugging Workflow

- Professionals **do not guess or randomly change hyperparameters**. They **measure** gradients, activations and parameters.

| Signal | Tells you |
|---|---|
| **Gradients** | is the learning signal flowing? |
| **Activations** | are neurons alive and responsive? |
| **Parameters** | is the model actually changing? |

**Symptom → first check**
| Symptom | Check first |
|---|---|
| loss stuck | **gradients** |
| loss unstable | **weight norms and batch-norm statistics** |
| underfitting | **activations** |
| "something feels off" | **parameters** (frozen or broken layers) |

```mermaid
flowchart LR
    A["Observe the problem"] --> B["Inspect gradients"] --> C["Inspect activations"] --> D["Inspect parameters"] --> E["Apply a fix"] --> F["Re-measure"]
    F --> A
```

#### Worked example: a deliberately broken network
Excessive depth, **learning rate 10**, no normalisation.
1. **Loss and gradient norm:** loss jumps up and plateaus high; gradient norm spikes then stays flat and high. ★ *Flat high loss plus flat high gradient = learning rate too large.*
2. **Layer-wise gradients:** at the end, almost zero everywhere: gradient flow **collapsed**.
3. **Activations:** fraction of dead ReLUs rises sharply to **80-90% in the final layers**.
4. **Weight norms:** look stable (nothing is updating).

**Root-cause chain:** high learning rate → unstable early updates → ReLUs die → gradients blocked → training stalls **without any explicit divergence**. Loss alone would not show this.

**Fix:** *primary* = cut the learning rate by 10-100× (10 → 0.01); loss then falls smoothly, gradients decay normally, dead ReLUs disappear. *Secondary* = He initialisation, batch normalisation, Leaky ReLU, gradient clipping, but none compensates for a wrong learning rate.

#### Practical points from the live class
- ★ **Order of fixes:** learning rate first → initialisation → normalisation or gradient clipping (and activation change).
- In the demo, an lr of 10 gave a loss that jumped up and flattened; after lr = 0.01 it followed the usual decreasing curve and dead ReLUs fell back to about 50-55%.
- This skill comes with **practice**.

---

### 2. TensorBoard for Model Diagnostics

- **TensorBoard** = a real-time **dashboard** for training: monitor runs, compare experiments, inspect internals. Hand-written plots become too cumbersome, so use a tool.
- **How it works:** create a `SummaryWriter` with a **log directory** (one per run), and call `add_scalar` (loss, gradient norm) and histogram logging (weights, biases) during training. TensorBoard reads those logs; in Colab you launch it with a notebook command.
- **Tabs:** *Scalars* (loss curves, gradient norm), *Histograms* (weight and bias distributions per layer).

**Advice:** start with **loss and gradients**, then drill down only if something looks wrong.
**Mistakes:** watching too many signals at once, focusing on single points instead of **trends**, treating TensorBoard as a replacement for debugging (it is for **monitoring**).

#### Practical points from the live class
- Most useful when training runs for **hours or days**: you can check progress and **stop early**, then **resume from the last checkpoint**.
- The dashboard can be an **information overload**, so use it mindfully. Whatever you want tracked must be **logged in your script**.

---

### 3. Experiment Tracking Best Practices

- Goal: **reproducibility, not sophistication**. Questions like "which learning rate worked best?" and "can I reproduce this next week?" need records.
- An experiment = **model + dataset + hyperparameters + logged metrics/artefacts + a unique ID**. Record all five together.

**Habits**
- Keep hyperparameters in a **config dictionary / JSON** (model, learning rate, optimiser, batch size, epochs, seed), not hard-coded.
- Give every run a **unique experiment ID** (name + timestamp) so logs are never overwritten.
- Save the **config next to the outputs**, with **one TensorBoard log folder per run**.
- Minimum to record: architecture, hyperparameters, **random seed**, training metrics, logs and plots.
- ★ "If you cannot reproduce an experiment, it might as well not exist."
- Mistakes: overwriting logs, forgetting hyperparameters, relying on memory, leaving results only in notebooks.

#### Practical points from the live class
- **In real projects:** start with a good **EDA** to find the features that matter (every extra feature costs pipeline work). Build a **baseline** with a simple model (XGBoost or random forest) first, then check whether a neural network adds value. **For most tabular data you do not need a neural network.** They shine for recommendation, NLP, images.
- **Getting proficient:** practise on **Kaggle** datasets, rebuild assignment-style problems, and **read research papers**.
