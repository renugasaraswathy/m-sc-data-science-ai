---
title: "Lesson 4: Practical Strategies for Good Generalisation"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 7: Regularisation and Generalisation</span> → Lesson 4: Practical Strategies for Good Generalisation

---

# Practical Strategies for Good Generalisation

## Key Concepts

### 1. Data Augmentation

#### Why
- Good generalisation needs **large, diverse** data, but labelled data is often **expensive, slow or impossible** to collect. With little data, models **overfit**.

#### The idea
- **Artificially increase the size and diversity** of the training set by applying **label-preserving transformations** to existing examples. Each transformed copy is treated as a **new training example**.
- Example: a cat image can be **flipped, rotated, blurred, or have its exposure and contrast changed**; it is still a cat.
- The model sees many realistic variations, so it **cannot memorise exact samples** and becomes **invariant to small, realistic changes**, learning more stable, transferable features.

| Data type | Common augmentations |
|---|---|
| **Images** | rotation, flips, cropping, colour adjustment |
| **Text** | synonym replacement, paraphrasing |
| **Audio** | noise injection, time shifting |

- ★ The transformation must **preserve the label** (a cat must not become a dog).
- Most useful on **small datasets**, but must be applied **carefully**: unrealistic augmentations confuse the model and hurt performance. **Domain knowledge** decides what is appropriate.

#### Practical points from the live class
- Wrong augmentation produces **garbage data → garbage output**, so apply it critically.
- It is **trickier for numerical/tabular data**, where it is harder to know a change keeps the label.

---

### 2. Training Set-up for Good Generalisation

Generalisation is not controlled only by explicit regularisers (L1, L2, dropout). **How you train** also matters, and some set-up choices act as **implicit regularisers**. Even with strong regularisation, a poor set-up can still overfit.

| Choice | Effect on generalisation |
|---|---|
| **Batch size** | **Small** batches give **noisy gradients**, which helps the optimiser avoid **sharp minima** that fit the training data too precisely. **Large** batches give smooth, stable updates but may converge to solutions that **generalise less**. In practice smaller batches often generalise better. |
| **Learning rate** | Very **large** → unstable training. Very **small** → lets the model fit the training data extremely precisely, raising the risk of **memorisation**. Consider it **together with the number of epochs**. |
| **Model capacity** | Too little → underfits; too much → overfits. Depends on data size and complexity. **Start simple, then add complexity as needed.** |
| **Monitoring** | Use a **representative validation set** and track validation metrics **alongside training loss**; use **early stopping** once validation stops improving. Without monitoring you cannot diagnose or prevent overfitting. |

---

### 3. Combining Regularisation Methods

- **No single method** fixes every source of overfitting. They act at different stages, so combining them controls overfitting from several angles.

| Method | What it targets |
|---|---|
| **L2** | limits the **size of weights**, smoother solutions |
| **Dropout** | stops neurons from **co-adapting** |
| **Batch normalisation** | stabilises activations; adds noise through batch statistics |
| **Early stopping** | prevents **over-training** |
| **Data augmentation** | increases **data diversity** |

#### Common combinations
- **L2 + data augmentation**: control complexity while adding data diversity.
- **Batch norm + moderate dropout.**
- **Early stopping + learning-rate scheduling**: control training duration.
- **Smaller batch sizes + L2**: better generalisation.

#### Watch out for interactions
- BN already adds noise, so it can reduce the need for **strong dropout**.
- **Very strong dropout + very small batches** can make training **unstable**.
- **Too many methods at once** can cause **underfitting**. Balance the strength; do not maximise it.

#### Incremental approach
```mermaid
flowchart LR
    A["Simple baseline model"] --> B["Add ONE technique"]
    B --> C["Watch validation performance"]
    C --> D["Adjust its strength gradually"]
    D --> E["Add the next only if needed"]
```

#### Practical points from the live class
- **In what order to try things** (the lecturer's own habit):
    1. **Dropout** first, once the model is complex (it is the easiest).
    2. Then **batch normalisation**.
    3. Then **L1 / L2**.
    - On a **simple model**, skip dropout and prefer **L1 / L2**.
    - **Early stopping** (always) and **learning-rate scheduling** (usually) are done **regardless**.
- **L2 and batch norm** do somewhat similar things, so a student asked whether they cancel out. The lecturer's advice: typically **choose one** rather than applying both.
- The strength of **`λ`** or the **dropout rate** is a hyperparameter found by trying several values and watching the training and validation curves.
- Choosing between a **simpler model** and a **lower loss** depends on the problem: you need a low enough loss, but within that prefer the simpler model. If a complex model is too costly to deploy, that can decide it.
- A deep network is largely a **black box**, but you control cost and complexity through **depth and width** (the number of layers and neurons). Explainability methods give only hints, unlike linear or logistic regression.

> **Added note:** applying **both** weight decay (L2) and batch norm is in fact very common in modern practice. They interact (with BN the scale of the weights stops mattering, so weight decay mainly changes the effective learning rate), so treat the "choose one" advice as a simplification and test on your own validation curves.

---

### 4. Practical Checklist for Preventing Overfitting

Overfitting rarely has one cause (data, capacity, training set-up, or a mix). **Random fixes** such as "add some dropout" often fail, so work through a checklist: **diagnose first, then intervene**.

```mermaid
flowchart TD
    A["1. Diagnose<br/>compare training and validation"] --> B["2. Check the data"]
    B --> C["3. Revisit model complexity"]
    C --> D["4. Check the training configuration"]
    D --> E["5. Add regularisation and re-test<br/>one change at a time"]
```

| Step | What to check |
|---|---|
| **1. Diagnose** | large gap between training and validation? validation loss rising? unstable validation? ★ **First ask: underfitting or overfitting?** The wrong diagnosis means the wrong fix. |
| **2. Data** | enough **size and diversity**? Is the validation set **representative**? Any **data leakage** between train and validation? If data is limited, can **augmentation** add realistic variety? |
| **3. Model complexity** | is the model **too big for the data**? Reduce depth or width, or add **L2 / dropout**. Aim for the **simplest model that performs well**. |
| **4. Training configuration** | is the **batch size too large**, the **learning rate too small**, or training running **too many epochs**? Is **early stopping** on and validation being monitored? |

- Good generalisation comes from **data-level, model-level and training-level** changes together, from many small thoughtful choices, never one technique.

#### Practical points from the live class
- Quick summary of each tool: **L2** controls weight magnitude, **L1** eliminates some weights, **dropout** prevents co-adaptation, **batch norm** stabilises values, **early stopping** limits effective training time, **augmentation** adds data diversity.
- If you see **high variance (overfitting)**: dropout is simplest for a non-trivial model; for a simple model prefer L1 / L2. If things still do not improve, try batch normalisation. Always use early stopping.
- There is **no single right order**; it depends on how training progresses.
