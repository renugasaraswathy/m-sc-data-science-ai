---
title: "Lesson 5: Attention and Transformers"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 9: Sequence Models</span> → Lesson 5: Attention and Transformers

---

# Attention and Transformers

## Key Concepts

### 1. Limitations of RNN-Based Models

RNNs were a major breakthrough, and LSTMs and GRUs improved long-term modelling, yet limits remain:

| Limitation | Why |
|---|---|
| **Sequential processing** | each step needs the previous hidden state, so computation **cannot be parallelised across time**. Training on long sequences is **slow**, a bottleneck on hardware built for parallel work |
| **Very long sequences** | gates **reduce** but do not **eliminate** vanishing gradients; performance often **degrades** when important dependencies are far apart |
| **Fixed-size hidden state** | the **whole history is squeezed into one vector**: an **information bottleneck**; details are lost |
| **Weak global context** | focus drifts to **recent inputs**; relating the start and end of a long sentence is hard because information must pass through many states |

#### Practical points from the live class
- **Step by step**: input 1 goes in, the states update, then input 2, and so on. Input 2 needs the updated states from input 1, so you **cannot pass them together**.
- Even **LSTMs have limits**: past a point they cannot maintain all the state, because **everything is compressed into one state**. So there is **more focus on recent context** and **less on overall context**, and **global relationships cannot be modelled**.

---

### 2. Why Attention Was Introduced

#### The key question
- *Do we really need to remember everything, or can we **look back when needed**?*

#### Human intuition
- Example sentence: *"The **book** that you gave me last year, which I read during my vacation, turned out to be extremely insightful."* At the end, you do not rely on a compressed summary; your attention goes **back to "the book"**. **Not every word matters equally.**

#### What attention does
- Instead of squeezing the sequence into one hidden state, the model can **access all parts of the sequence directly** and give **different weights (importance)** to different elements: **a weighted focus over the sequence**.

| | Recurrence | Attention |
|---|---|---|
| Idea | **memory compression** (everything stored in one evolving state) | **selective access** (the model learns *where to look*) |

#### Why it helps
1. **Direct access to distant elements**, so long-range dependencies are easier.
2. Reduces the **fixed-size-state bottleneck**.
3. Better **global relationships** across the sequence.

```mermaid
flowchart LR
    A["Whole sequence<br/>(all words visible)"] --> B["Attention weights<br/>importance of each word"]
    B --> C["Weighted combination<br/>of relevant parts"]
    C --> D["Output"]
```

#### Practical points from the live class
- **Analogy**: you do not remember a story word by word; you keep the **key elements** (character A, character B, how they are related, where they live, the order of events) and **prioritise** them. Attention gives the model that **selective focus**.
- **Weighted focus**: the model reads the **entire paragraph at once**. If a paragraph is about one character, perhaps **90% of attention** goes to three key words and the remaining **10% is spread** across the rest. Similar to a **weighted average**.
- The maths (**queries, keys and values**) is in the original paper and is **out of scope** here; the intuition is enough.
- Recommended reading: the research paper **"Attention Is All You Need"**.

> **Added note:** that paper was published in **2017** (the live class said 2016). The idea of attention in translation models is a little older (about 2014).

---

### 3. Transformers: A High-Level View

#### The progression
```mermaid
flowchart LR
    A["RNN<br/>step by step,<br/>memory compression"] --> B["Attention<br/>look back where needed"]
    B --> C["Transformer<br/>attention ONLY,<br/>no recurrence"]
```

- A **transformer** is a sequence model **built entirely on attention**. No recurrence, and no convolution for sequence modelling. It processes **all elements in parallel** and uses attention to model relationships between them.
- The central component is **self-attention**: each element can **directly consider all other elements**, rather than passing information step by step through time.

#### Advantages
- **Much faster training** on long sequences (parallel).
- **Direct long-range dependencies** with no memory compression.
- **Scales extremely well** with more data and bigger models, so they dominate modern deep learning.

| | **RNNs** | **Transformers** |
|---|---|---|
| Processing | **sequential** | **all at once (parallel)** |
| Past information | stored in a **hidden state** | accessed **dynamically through attention** |

#### Where they are used
- Started in **NLP**; now also **machine translation, language modelling, speech, computer vision and multimodal tasks**. They are the models underneath **ChatGPT and other generative AI** systems.

> The module only introduces transformers **at a concept level**.

#### Practical points from the live class
- **Roughly how it works**: the whole paragraph goes in, the **attention mechanism looks at all words** and gives each an **attention weight**, the results are **combined**, and they flow to the **output layers**.
- **Parallel processing** (a student question): it mostly refers to the **input**, since all inputs can be passed to the model at once.
- Transformers are a topic in their own right (it would take **several sessions**). Here the aim is just to know **what attention and a transformer are**, at a high level.

> **Added note:** the "parallel" benefit applies fully to **training** and to reading the input. When a transformer **generates** text, it still produces **one token at a time**, each depending on the previous ones, which is the point the student was raising.
