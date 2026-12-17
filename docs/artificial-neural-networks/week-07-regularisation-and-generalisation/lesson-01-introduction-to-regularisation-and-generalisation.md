---
title: "Lesson 1: Introduction to Regularisation and Generalisation"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 7: Regularisation and Generalisation</span> → Lesson 1: Introduction to Regularisation and Generalisation

---

# Introduction to Regularisation and Generalisation

## Key Concepts

### Where we are
- Weeks 5 and 6: **backpropagation** gives the gradients, and **optimisers** (gradient descent, momentum, RMSProp, Adam, learning-rate schedules, gradient clipping) use them to update the weights.
- A natural question now: **if the loss goes down and training accuracy goes up, is the model actually good?** Not always.

```mermaid
flowchart LR
    A["Backpropagation<br/>gradients"] --> B["Optimiser<br/>updates weights"]
    B --> C["Training loss falls"]
    C --> D{"Is the model<br/>actually good?"}
    D -->|"only if it works<br/>on UNSEEN data"| E["Generalisation"]
```

### The real goal: generalisation
- In practice a network is **not judged on the data it trained on**. It is judged on **new, unseen data**.
- A model that is great on training data but fails on new inputs is **not useful**, however good its training metrics look.
- ★ Modern networks are very powerful: they can fit complex patterns, **memorise** a whole dataset, and even **learn noise**. So good training performance is easy to get, and it can be **misleading**.
- The gap between training performance and real-world performance is the **generalisation problem**, one of the central challenges in deep learning.

### Why it matters
- Models are deployed on **future data** they have never seen.
- Poor generalisation means **unstable predictions** and models that look good in experiments but **fail in production**.
- Generalisation decides whether a network is actually useful.

### What this week covers
```mermaid
flowchart TD
    A["What generalisation means<br/>train vs generalisation error"] --> B["Underfitting and overfitting"]
    B --> C["Bias-variance trade-off"]
    C --> D["Symptoms of overfitting"]
    D --> E["Regularisation techniques<br/>L1, L2, dropout, batch norm, early stopping"]
    E --> F["Practical strategies<br/>data augmentation, training set-up,<br/>combining methods, checklist"]
```

- Goal of the module: not just to train neural networks, but to train **reliable** ones.

#### Practical points from the live class
- **Last week's recap**: optimisation as a concept, gradient descent and its variants (stochastic, mini-batch), momentum, adaptive optimisers (RMSProp, Adam, used heavily in industry), learning-rate schedules, gradient clipping and what convergence means.
- **This week**: *generalisation* covers underfitting, overfitting and the bias-variance trade-off; *regularisation* methods are the tools that help us **achieve** generalisation.
- These ideas apply to **both deep learning and classical ML**, not only neural networks.
