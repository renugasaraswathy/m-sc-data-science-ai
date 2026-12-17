---
title: "Lesson 1: Introduction to Sequence Models"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 9: Sequence Models</span> → Lesson 1: Introduction to Sequence Models

---

# Introduction to Sequence Models

## Key Concepts

### Where we are
- Week 8 covered **CNNs** for spatial data (images). This week moves to **sequential and temporal data**, where **context, order and history matter**.
- Understanding one data point **in isolation is not enough**: we need models that reason about **what came before**.

### Why order matters
- Data often arrives as a sequence: **text, speech, time series, user behaviour over time**.
- **The same values in a different order can mean something entirely different.** "Dog bites a man" and "man bites a dog" use the same words.
- This dependence on order is what separates sequence data from the data that feed-forward and convolutional networks handle.

### Why not just use what we already know?
- Feed-forward networks (MLPs) process inputs **independently**, with **no built-in memory** or context over time.
- To handle sequences, a model needs a **state that evolves as new inputs arrive**. That motivates a new family of architectures.

### Roadmap of the week
```mermaid
flowchart TD
    A["What sequence models are<br/>and why MLPs fail"] --> B["RNNs<br/>recurrence + hidden state"]
    B --> C["Vanishing gradients<br/>in RNNs"]
    C --> D["LSTM and GRU<br/>gates fix long-term memory"]
    D --> E["Limits of recurrent models"]
    E --> F["Attention and Transformers<br/>(high-level view)"]
```

#### Practical points from the live class
- **Last week**: CNNs for image data. **This week**: sequence models, from **RNNs, LSTMs and GRUs** (how one improves on the other, and their applications) to a **very high-level look at transformers and attention**, the mechanism behind today's generative AI models such as ChatGPT.
- **Looking ahead**: the next three classes are more **demo-style**: model evaluation and metrics (a quick refresher; they depend on the **task**, regression or classification, not on whether the model is a neural network), then learning behaviour in neural networks (**flat vs sharp minima**, overfitting patterns, how to spot them while training).
