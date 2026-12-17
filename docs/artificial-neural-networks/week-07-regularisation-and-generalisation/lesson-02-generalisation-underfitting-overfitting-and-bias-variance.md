---
title: "Lesson 2: Generalisation, Underfitting, Overfitting and Bias-Variance"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 7: Regularisation and Generalisation</span> → Lesson 2: Generalisation, Underfitting, Overfitting and Bias-Variance

---

# Generalisation, Underfitting, Overfitting and Bias-Variance

## Key Concepts

### 1. What Is Generalisation and Why It Matters

#### Definition
- A network is always trained on a **finite** dataset, but the real goal is to do well on **new data it has never seen**.
- **Generalisation** = the ability to **transfer what was learned from the training data to unseen data** (validation or test).
- ★ A model generalises well when it learns the **underlying patterns**, not individual training examples or **noise**.

#### Training error vs generalisation error
| | Training error | Generalisation error |
|---|---|---|
| Measures | how well the model fits the **training** data | how well it performs on **unseen** data (validation or test) |
| Tells us | how well it fits known data | how well it has **actually learned** |

- The two can behave **very differently** during training: very low training error with high generalisation error means the model *looks* good but fails on new data.
- Networks have very high **representational capacity**. They can fit complex patterns and even **random noise**, especially when the data is **limited or noisy**, so strong training performance can mislead.
- Real-world data changes over time (users, environments, input distributions), so **generalisation, not training accuracy, decides whether a model is reliable**.
- Optimisation helps the model learn from data; **generalisation decides whether that learning transfers**.

#### Practical points from the live class
- **Generalisation** = performance on **unseen** data.

**Train / validation / test split**

| Set | Typical share | Used for |
|---|---|---|
| **Training** | largest: about 60-80% | the data the model **learns from** |
| **Validation** | about 10-15% | **during training**: tune hyperparameters, choose between model types or architectures, decide **when to stop** |
| **Test** | about 10-15% | **never seen** by the model; used to pick between the final models and to **report the final performance**, evaluated **once** |

- Hyperparameters to tune include the **model type** (logistic regression vs a tree model vs a neural network), the **learning rate**, the **architecture** (layers, neurons) and **activation functions**.
- After **every epoch** you record both the **training** and the **validation** error and compare them.
- ★ **The validation set must not be used for training.** If it were, you could never see the point where validation error turns upward, which is exactly how you spot overfitting.
- The workflow: choose hyperparameters → train on the training set → validate → adjust and repeat → when happy, **test once**.
- "Validation error" and "generalisation error" are used loosely as the same thing; it is mostly terminology.

```mermaid
flowchart LR
    A["Pick hyperparameters"] --> B["Train on training set"]
    B --> C["Check validation error<br/>every epoch"]
    C --> D{"Good enough?"}
    D -->|"no: adjust"| A
    D -->|"yes"| E["Evaluate ONCE on the test set"]
```

**Time-series (temporal) data**
- ★ **Never split temporal data randomly.** Split **chronologically**: earliest part = train, next = validation, latest = test.
- To keep recent data useful, a **rolling window** is common: train on one window, validate and test on the next, then slide forward.
- Random splitting is fine only for ordinary (IID) data. Temporal data, including RNN / LSTM models, needs its own handling.

---

### 2. Underfitting and Overfitting

#### The two failure modes
The goal is not just to fit the data but to fit it **appropriately**. The question is not *whether* the model fits, but *how*.

| | Underfitting | Good fit | Overfitting |
|---|---|---|---|
| Model | **too simple** for the task | just right | **too complex** for the data |
| Picture | a straight line through a curved pattern | follows the real pattern | wiggles through every point, memorising noise |
| **Training error** | **high** | low | **low** (looks excellent) |
| **Generalisation error** | **high** | low | **high** |

- Underfitting: the model has **not learned enough**; it cannot capture the structure of the data.
- Overfitting: the model **memorises noise and spurious details** specific to the training set.
- ★ Comparing the two errors is a simple, powerful **diagnostic**.

#### Why each happens
| Underfitting | Overfitting |
|---|---|
| insufficient **model capacity** | **excessive capacity** (too many layers and neurons for simple data) |
| overly restrictive assumptions | **small or noisy** dataset |
| **inadequate features** | training **too long** without monitoring |
| **excessive regularisation** | complex architecture with no constraints |

#### Model capacity
- **Capacity** = the expressive power of the network, set by the **number of parameters** (the **depth** and **width**: layers and neurons).
- **Low capacity** → struggles with complex patterns → underfits. **High capacity** → can represent very complex functions → risk of overfitting, especially with limited or noisy data.
- ★ The **same model** can underfit or overfit depending on the **amount and quality of data**. It is a property of the **model and data together**.

```mermaid
flowchart LR
    A["Low capacity<br/>train error high<br/>test error high"] --> B["Sweet spot<br/>both low"]
    B --> C["High capacity<br/>train error low<br/>test error high"]
```

#### Practical points from the live class
- Underfitting needs **different fixes** from overfitting: a **more complex model** (more layers or neurons) or **more or better features**. Overfitting is the one regularisation tackles.
- Training time, data size and model capacity together shape how the training and validation curves look.

---

### 3. The Bias-Variance Trade-off

#### Two sources of error
Errors on unseen data do not all come from the same place.

| | Bias | Variance |
|---|---|---|
| Source | **overly simple assumptions** the model makes | **sensitivity to the particular training data** it saw |
| High means | too rigid; makes **systematic errors** however much data it sees | changes a lot if trained on slightly different data; fits **noise** as well as signal; unstable predictions |
| Linked to | **underfitting** | **overfitting** |

#### The trade-off
- As **complexity rises**: **bias falls, variance rises**. As complexity falls: bias rises, variance falls. Improving one often worsens the other.

| Situation | Bias | Variance |
|---|---|---|
| **Underfitting** | high | low |
| **Overfitting** | low | high |
| **Good generalisation** | balanced: flexible enough to capture patterns, stable enough to ignore noise | |

- The goal is to **balance** the two. This guides decisions about model complexity, data usage and training strategy.

#### Practical points from the live class
- **Dartboard picture** (bullseye = true value): shots always landing in the **same off-centre spot** = **high bias, low variance**. Shots **all over the place** = **high variance**.
- **Rule of thumb**: error is some function of bias and variance. The **sweet spot** is where bias and variance are both low; moving left or right of it, one of them rises and the **total error** rises.
- Example: moving from a decision tree to a random forest or XGBoost raises complexity, so bias (and error) drops while variance rises.
- **High bias *and* high variance can happen.** It usually points to something beyond the model itself: **insufficient features** or **too little data**.
- **You cannot calculate the best capacity mathematically** because the function a network learns is far too complex. In practice you **experiment**: try many configurations and keep the best (often 50 to 60 trials for one model).
- You do **not measure bias and variance separately** during training. You watch the **total loss** (a function of both) and make sure it keeps falling.
- ★ **Validation vs test**: the validation set is used **during training** (every epoch, to decide when to stop and compare hyperparameters). The test set is used **once at the end** on the few final models.

> **Added note:** the standard decomposition is `expected error = bias² + variance + irreducible noise`. The live class only said "some function of bias plus variance".

> **Added note:** the lecturer described bias as the "average difference between true and predicted values". More precisely, bias is the **systematic** error that stays even when you average over many training sets, caused by wrong assumptions.

> **Added note (accuracy vs precision):** in the live class a student compared the dartboard to accuracy vs precision. In **measurement science**, bias (off-target) is like low *accuracy* and variance (scatter) is like low *precision*, so the analogy is fair. But these are **not** the same as the classification metrics called accuracy and precision (correct predictions overall / correct positives among predicted positives), so keep the two ideas apart.

---

### 4. Symptoms of Overfitting

Overfitting develops **gradually**, and training metrics keep improving, so it is easy to miss if you only watch training performance. Catching it early saves computation and stops you choosing a poor model.

```mermaid
flowchart TD
    A["Overfitting symptoms"] --> B["Curves: training loss keeps falling,<br/>validation loss flattens, then RISES"]
    A --> C["Unstable validation metrics:<br/>accuracy jumps between epochs or seeds"]
    A --> D["Behaviour: confident on training-like inputs,<br/>poor on slightly shifted ones"]
```

- **Growing gap** between training and validation performance is the clearest sign: the model is no longer learning patterns that generalise.
- **Instability**: validation accuracy swings from epoch to epoch, and small changes in the validation set or **random seed** give noticeably different results.
- **Fragile behaviour**: it fails on simple variations a robust model should handle. This is **memorisation**, not learning.

**Conditions that make it more likely**
- High-capacity models on **small or noisy** datasets.
- Training for **too many epochs** without monitoring.
- Complex architectures **without constraints**.
- ★ Overfitting is caused by the **interaction** of model, data and training set-up, not by one factor.

#### Practical points from the live class
- The objective is for training and validation loss to **move together and both go down**. When validation loss starts to behave differently, that is the point to **act** (stop, or apply another technique).
- Q&A: **do overfitted models have large weights?** Often, but **not always**. Another cause can be an unnecessarily complex model with too many parameters.
