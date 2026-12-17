---
title: "Lesson 3: Loss Surfaces, Minima and Overfitting Patterns"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 10: Model Evaluation and Performance Metrics</span> → Lesson 3: Loss Surfaces, Minima and Overfitting Patterns

---

# Loss Surfaces, Minima and Overfitting Patterns

## Key Concepts

### 1. Loss Surfaces: Intuition and Shape

#### What a loss surface is
- The loss depends on the model's **parameters** (weights and biases). Optimisation happens in **parameter space**, not input space.
- A **loss surface** shows how the loss changes as the parameters change. Each point is one setting of all the weights, and its **height is the loss**. Training = moving across it towards low regions.

#### Why deep-network surfaces are complicated
- Non-linear activations, many stacked layers and a huge number of parameters give **many minima, flat regions and many saddle points**.

| Point | Behaviour |
|---|---|
| **Local minimum** | loss rises in **every** direction |
| **Saddle point** | downhill in some directions, uphill in others |

- In high dimensions **saddle points are far more common than bad local minima**, so many training difficulties come from saddles.

#### Shape controls learning
| Region | Gradients | Effect |
|---|---|---|
| **Steep** | large | fast updates, but possibly **unstable** |
| **Flat** | small | slow but **stable** updates |

- Surface geometry affects how sensitive training is to the **learning rate**, and different regions give **different generalisation**, which leads to flat vs sharp minima.

#### Practical points from the live class
- You usually **cannot tell** whether you are stuck in a local minimum. Learning-rate and training-configuration changes (last module) are how you try to escape.
- **Same training loss does not mean same quality.** Two weight settings can have identical training loss but behave very differently on unseen data, because the **surrounding region** of the surface differs.

---

### 2. Flat vs Sharp Minima

```mermaid
flowchart LR
    A["Flat minimum<br/>wide valley"] --> B["small weight or data change<br/>loss barely moves"] --> C["robust, generalises better"]
    D["Sharp minimum<br/>narrow pit"] --> E["small change<br/>loss jumps"] --> F["sensitive, prone to overfitting"]
```

- **Flat minimum**: loss changes slowly when parameters are nudged. **Sharp minimum**: loss rises quickly for a tiny nudge.
- ★ The **width** of the valley matters, not just its depth. Many nearby parameter settings give low loss in a flat one.
- **Which one training reaches** depends on **learning rate, batch size and SGD noise**. Noisier optimisation tends to explore wider regions and favours flatter minima.
- Flatness is an **intuitive, qualitative idea**, not a precise number. It depends on parameter scaling and the loss formulation.

#### Practical points from the live class
- Both minima can show the **same loss value**, but we **always prefer the flat one** because the model is more consistent and less sensitive to noise.

---

### 3. Overfitting Patterns in Deep Models

#### What overfitting looks like in practice
- Deep networks have huge capacity, so **training loss looks smooth** even while overfitting begins. It may appear **late, gradually**, or be hidden by noisy validation metrics. You cannot judge from one final number.
- ★ **The key signal is the relationship between training and validation loss over time**: training keeps falling while validation improves, then **flattens or rises**.
- **Loss is a better diagnostic than accuracy.** Accuracy may keep rising or only wobble. A rising validation loss often means the model is becoming **confidently wrong**.

#### Demo: low vs high capacity
- Synthetic data (`make_classification`, 1000 samples, 20 features, 70/30 split, standard scaling, tensors).
- **Low-capacity net**: 20 → 16 → 1 (ReLU, sigmoid). **High-capacity net**: 20 → 128 → several 128-wide layers → 1, deliberately too big for the data.
- Loss: **binary cross-entropy**. Optimiser: **Adam, lr 0.01**. 100 epochs.

| Model | Training vs validation loss | Accuracy curves |
|---|---|---|
| Low capacity | move **together** | similar |
| High capacity | together at first, then validation loss **turns up** (around epoch 12-15) | **hard to tell apart** |

**Takeaways**
- Overfitting is **progressive, not sudden**, and excess capacity lets a model fit training data extremely well.
- ★ **Validation loss is more reliable than accuracy.** Always watch the loss curves.

#### Practical points from the live class
- Why accuracy hides it: it is a **percentage** (97 vs 95 looks small), while loss has a finer scale and is more sensitive.
- When validation loss turns upward you can **lower the learning rate, stop training there (early stopping), or reduce model complexity**, depending on the analysis.
- A training function you will reuse: loop over epochs, `model.train()`, forward pass, loss, `loss.backward()`, `optimizer.step()`; then `model.eval()` to compute **validation loss and accuracy**. Append all four per epoch.
- The **dataset here is tiny**, which is not suitable for real neural-network work. It is only for demonstration.
