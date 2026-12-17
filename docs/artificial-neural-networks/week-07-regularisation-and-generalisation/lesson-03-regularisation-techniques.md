---
title: "Lesson 3: Regularisation Techniques"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 7: Regularisation and Generalisation</span> → Lesson 3: Regularisation Techniques

---

# Regularisation Techniques

## Key Concepts

### 1. L1 and L2 Regularisation

#### Why regularisation
- Networks have very high capacity. Optimisation answers *how to reduce the loss*, **not which solutions are preferable**, so it does not stop overfitting.
- **Regularisation** explicitly **constrains learning**, biasing the model towards **simpler, more generalisable** solutions.
- It is built into the objective: instead of minimising only the data loss, minimise a **regularised loss**.

`Total loss = data loss + λ · (penalty on model complexity)`

- **`λ` (lambda)** sets the trade-off: **larger `λ`** = more emphasis on simplicity, **smaller `λ`** = more emphasis on fitting the data.
- Intuition (from the live class): as the model gets more complex, a **proportionate penalty** is added to the loss. It is similar in spirit to the **adjusted R²** idea in linear regression.

| | L2 (weight decay) | L1 |
|---|---|---|
| Penalty | **sum of squared weights**: `λ Σ wᵢ²` | **sum of absolute weights**: `λ Σ |wᵢ|` |
| Effect on large weights | penalised **much more** (squared) | penalised in proportion |
| What it does | **shrinks weights smoothly** towards 0, but **never exactly 0** | drives many weights **exactly to 0** → **sparsity / feature selection** |
| Result | smooth, stable models; weights small and spread over many features | simpler model with fewer active features |
| Constraint shape | a smooth **circle** (the "L2 ball") | a **diamond with sharp corners** on the axes |
| Typical use | **most common in deep networks** | when **sparsity** is wanted |

#### The geometric picture (two weights, β₁ and β₂)
- The **concentric ellipses** are contours of the **unregularised loss**. The centre is the best weights if there were no penalty; loss rises as you move outward.
- The penalty defines a **constraint region** (circle for L2, diamond for L1). The regularised solution is the **first point where the smallest loss ellipse touches the region**.
- **L2**: the circle is smooth, so the touch point is usually somewhere along the curve → both weights **shrink but stay non-zero**.
- **L1**: the diamond has **corners on the axes**, so the ellipse is likely to touch a **corner** → one weight becomes **exactly 0**.
- At the touch point the loss is **a bit higher** than the unconstrained minimum, but the weights are in a healthy range, which is what we want.

```mermaid
flowchart LR
    A["Loss contours (ellipses)"] --> B["Touch the constraint region"]
    B --> C["Circle (L2):<br/>smooth touch → small, non-zero weights"]
    B --> D["Diamond (L1):<br/>touch a corner → some weights exactly 0"]
```

#### Practical points from the live class
- Adding the penalty works the same for **linear regression** (penalise the betas) and for networks (penalise the weights): keep the weights **small and well distributed**.
- **How to choose**: use **L1** when you want a **simpler model** or to **eliminate features**; use **L2** when you want **smaller weights** and a more general model.
- **Objective in one line**: L2 controls the **magnitude** of weights; L1 **removes** some weights completely (e.g. 20 of 100 parameters become 0).
- **Tuning `λ`**: train with **several values of `λ`** and keep the one where the training and validation curves look best (it is iterative). A neural-network model typically needs **50 to 60 trials** over hyperparameters and architectures.
- **How it plugs into training**: regularisation just **changes the definition of the loss** (e.g. cross-entropy + L1). The **optimiser** then minimises that new loss, so no change to the optimiser is needed.
- You add the penalty **when overfitting shows up**, not in every scenario.

> **Added note:** the live class described the constraint as "the sum of weights should be 1". It is really a **budget** (`Σ wᵢ² ≤ t` for L2, `Σ |wᵢ| ≤ t` for L1); the exact size does not matter for the intuition. The penalty form and the constraint form are two views of the same idea. Also, regularisation usually penalises the **weights**, **not the biases**.

> **Added note:** why L2 is called **weight decay**: its gradient adds `2λw` to each weight's gradient, so every update shrinks the weight by a small factor before applying the data gradient.

---

### 2. Dropout

#### Why it is needed
- Large networks overfit partly because neurons **co-adapt**: some neurons rely heavily on others to be right. That makes the model **fragile** and dependent on specific activations.
- **Dropout reduces the reliance on any single neuron.**

#### The idea
- **During training**, randomly **deactivate (drop)** a subset of neurons. Dropped neurons take no part in the **forward or backward pass** for that step.
- The dropping is redone **independently for each mini-batch**, so the architecture **changes slightly every iteration**: the model effectively samples a **random sub-network** each time.
- The model cannot depend on a fixed set of features, so it learns **redundant, distributed representations**. Dropout also **injects noise**, which acts as a regulariser.

```mermaid
flowchart LR
    A["Mini-batch 1<br/>drop some neurons"] --> B["Forward + backward<br/>on the thinned network"]
    B --> C["Mini-batch 2<br/>drop a DIFFERENT random set"]
    C --> D["…"]
    D --> E["Inference:<br/>use the FULL network"]
```

#### Mathematics
- Each neuron's output is multiplied by a random mask `m` drawn from a **Bernoulli** distribution: `m = 1` keeps the neuron, `m = 0` drops it. **`p`** = the probability of **keeping** a neuron.
- ★ **Only during training.** At **inference all neurons are active**.
- To keep the expected activation the same in training and inference, outputs are scaled. **Inverted dropout** does the scaling **during training** (divide by `p`) so inference needs no change.

#### Choosing the rate
| Layer | Typical dropout rate (video) |
|---|---|
| Input layers | about **0.1 to 0.3** |
| Hidden layers | about **0.3 to 0.5** |

- The rate is a **hyperparameter** that needs tuning.
- Dropout is **less effective in very small networks** and is often combined with **L2**.

#### Practical points from the live class
- **Co-adaptation** (explained): without dropout two neurons can end up learning **the same thing** or becoming **correlated** in what they learn (not seeing the same input, but their *learning* moves together). Dropping one sometimes and the other at other times **breaks that correlation**, so they learn different patterns. This is intentional.
- When a few neurons are missing, the **remaining ones are under pressure to learn the pattern** themselves.
- **Rates in practice**: the lecturer usually keeps dropout to about **10-30%** and finds **50%** high. A neuron being dropped most of the time is possible but **rare**, because the rate is small.
- **Dropout is the first thing to try** once a model becomes complex enough: it is **easy to implement**. L1 and L2 are tried after, because they are more involved.
- ⚠ Dropout on an **already simple model** can cause **underfitting**. Use it for complex models.
- Dropout is used **when overfitting** shows up.

---

### 3. Batch Normalisation

#### The problem it solves
- During training, the **distribution of activations in each layer shifts** as earlier layers change, even slightly. This slows convergence and makes training sensitive to the **learning rate** and **initialisation**.
- **Batch normalisation (BN)** stabilises this by normalising the layer inputs **within each mini-batch**.

#### How it works
For a mini-batch of `m` activations `x₁ … xₘ`:

| Step | Formula |
|---|---|
| Mean | `μ = (1/m) Σ xᵢ` |
| Variance | `σ² = (1/m) Σ (xᵢ − μ)²` |
| Normalise | `x̂ᵢ = (xᵢ − μ) / √(σ² + ε)` (zero mean, unit variance; `ε` is tiny, for numerical stability) |
| Scale and shift | `yᵢ = γ · x̂ᵢ + β` with **learnable** `γ` (scale) and `β` (shift) |

- `γ` and `β` let the network **recover any scaling or shifting it needs**, so BN stabilises training **without limiting what the network can represent**.

> **Added note:** the video and live class say "divide by the variance". The correct step divides by the **standard deviation**, `√(variance + ε)`.

#### Why it also helps generalisation
- Each mini-batch has slightly different statistics, which adds **noise** to training. This acts as an **implicit regulariser**, similar in spirit to dropout, even though BN was not designed for it.
- Benefits: allows **higher learning rates**, **less sensitivity to initialisation**, **faster convergence**, and sometimes **less need for other regularisers**.

#### Practical points from the live class
- What gets normalised: the **inputs flowing into a layer** (the intermediate output, i.e. the **Z values**), **not the weights**. Standardising the raw inputs at the start is not enough, because the values can **blow up** after many calculations and ReLU-type activations.
- ★ BN is mainly a **stability mechanism** (faster, more stable training), more than a direct anti-overfitting tool.
- It is related to the **normalisation of gradients** discussed in the last module, but here the **input values** are normalised. It can be done **per feature** or **per layer** (several variants exist).
- **Relation to L2**: with well-behaved activations, weights also stay in a reasonable range, so the **need for L2 shrinks**.

> **Added note:** at **inference** time BN does not use the current batch's statistics. It uses **running averages** of the mean and variance collected during training.

---

### 4. Early Stopping

#### The idea
- Overfitting develops gradually: training loss keeps falling while the model gets **worse on unseen data**. More training is **not always better**.
- **Monitor the validation set.** When validation performance **stops improving for a set number of epochs**, **stop training** and keep the parameters from the **best validation epoch**.

```mermaid
flowchart TD
    A["Train one epoch"] --> B["Measure validation loss"]
    B --> C{"Better than the best so far?"}
    C -->|"yes"| D["Save checkpoint, reset patience"]
    C -->|"no"| E["Patience counter + 1"]
    D --> A
    E --> F{"Patience used up?"}
    F -->|"no"| A
    F -->|"yes"| G["Stop and restore the best checkpoint"]
```

- Training loss falls steadily; **validation loss falls, hits a minimum, then rises**. Early stopping picks the model at that **minimum**.
- **Why it regularises**: stopping early limits how complex the learned model can become, stops weights from growing too large, and biases the model towards **simpler solutions**.

#### Practical considerations
- **Patience**: wait a few epochs so that a small blip in validation performance does not stop training too soon.
- **Restore the best weights** (from the epoch with the best validation score), not the last ones.
- The **validation set must be representative** of the real data.
- It needs **no change to the architecture** and combines well with other methods.

#### Practical points from the live class
- Models are **saved regularly during training as checkpoints**; stopping means going back to the **checkpoint of the best epoch**.
- ★ Early stopping is done for **essentially every model**, and is commonly paired with **learning-rate scheduling**.
