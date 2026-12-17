---
title: "Lesson 6: Module Summary"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 9: Sequence Models</span> → Lesson 6: Module Summary

---

# Module Summary

## Key Concepts

### The big picture
```mermaid
flowchart TD
    A["Order matters<br/>text, speech, time series"] --> B["Feed-forward nets fail<br/>no memory, no order"]
    B --> C["RNN<br/>recurrence + hidden state<br/>trained by BPTT"]
    C --> D["Problem: vanishing gradients,<br/>sequential training"]
    D --> E["LSTM / GRU<br/>gates control memory"]
    E --> F["Problem: still sequential,<br/>fixed-size state bottleneck"]
    F --> G["Attention<br/>selective access"]
    G --> H["Transformers<br/>attention only, parallel"]
```

### Key insights to carry forward
- ★ In sequence data, **meaning depends on order and history**. Feed-forward networks treat inputs as independent and have **no memory**, a **structural** limitation.
- **RNNs** add **recurrence** and a **hidden state**, reusing the same weights at every step, trained with **backpropagation through time**.
- **Vanishing gradients** make it hard for basic RNNs to learn **long-term dependencies**; training is also **inherently sequential**.
- **LSTMs and GRUs** use **gates** to remember, forget and expose information, learning long-term dependencies much better.

| Model | Memory | Gates | Character |
|---|---|---|---|
| **RNN** | one hidden state | none | simple, short sequences |
| **LSTM** | cell state + hidden state | forget, input, output | most control, more parameters |
| **GRU** | one hidden state | update, reset | lighter, faster, often as good |

- **Attention** replaces "remember everything in one state" with "**look where it matters**". **Transformers** rely **only** on attention, allowing **parallel computation** and **global dependencies**, so they dominate modern sequence modelling.
- Each step in the evolution (RNN → LSTM/GRU → transformer) was driven by **a limitation of the previous model**.

### What's next: evaluating models
- The next module moves from **building** to **evaluating** models: classical metrics (**accuracy, precision, recall, F1, confusion matrix**) viewed through neural-network outputs and probabilities, plus NN-specific ideas such as **overfitting behaviour, loss-surface characteristics, calibration** (reliability curves, expected calibration error), and **robustness, uncertainty and confidence**.

#### Practical points from the live class
- The next sessions are **demo-style**: metrics refresher, then **flat vs sharp minima** (and why one is preferred), overfitting patterns and how to identify them while training.
- Transformers and attention were introduced only to build **awareness** of the terms. They are not an expected outcome of this course.
