---
title: "Lesson 4: Running a Hyperparameter Tuning Experiment"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 12: Hyperparameter Tuning and Experiment Control</span> → Lesson 4: Running a Hyperparameter Tuning Experiment

---

# Running a Hyperparameter Tuning Experiment

## Key Concepts

### A complete, professional tuning run
The aim is a **reliable, systematic workflow**, not the maximum accuracy. It must: compare models **fairly**, use a **validation set**, **stop bad runs early**, **save the best model**, and **track configurations and results**.

```mermaid
flowchart TD
    A["Train / validation split"] --> B["Sample hyperparameters<br/>learning rate from a distribution,<br/>batch size from a few choices"]
    B --> C["Train with early stopping"]
    C --> D["Evaluate on validation data"]
    D --> E{"Better than best so far?"}
    E -->|"yes"| F["Save as best model (checkpoint)"]
    E -->|"no"| G["Next trial"]
    F --> G
    G --> B
```

- Fixed architecture, so only the hyperparameters change the outcome. The search space uses **distributions** instead of fixed values.
- Demo: **10 random-search trials**; best validation accuracy **95.5%** at **lr = 0.001, batch size 32**. The best model is saved for later evaluation or deployment.

### Early stopping with patience
- Stop when performance stops improving, to **avoid wasted computation** on poor configurations and to limit overfitting.
- **Patience** = how many epochs to wait for an improvement after the best result.

```text
best_val_acc = 0; epochs_without_improvement = 0
each epoch: train, evaluate on validation
    if val_acc > best_val_acc:  best_val_acc = val_acc; save best weights; counter = 0
    else:                       counter += 1
    if counter > patience:      stop and return best_val_acc, best weights
```

- The demo used patience = 5 (deliberately small so it runs quickly).
- Return **the best validation accuracy and the best weights** (the checkpoint), not the last epoch.

#### Practical points from the live class
- If the patience limit is hit **in the very first epochs**, something is wrong with the network (e.g. the learning rate or batch size). That should not normally happen.
- If the tuning leaves two or three equally good configurations, **train each properly** and choose by validation and test performance.
- You can carve a **test set** out with the same split function.
- A tuning run with **tracked** results lets you pick "the best hyperparameters for this accuracy" and keep that model.
