---
title: "Lesson 2: Sequence Models and Why Feed-Forward Networks Fail"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 9: Sequence Models</span> → Lesson 2: Sequence Models and Why Feed-Forward Networks Fail

---

# Sequence Models and Why Feed-Forward Networks Fail

## Key Concepts

### 1. What Are Sequence Models?

#### Sequential data
- Data that arrives **in order**, where **each element depends on what came before**. The order is crucial; changing it often changes the meaning.
- A sequence is the **values plus the order they appear in**, with **context accumulating over time**. This separates it from standard tabular data.

#### Sequence models
- Neural networks built to handle sequential data. They process inputs **one step at a time** and keep an **internal state** that summarises the past.
- So the output at any step depends on the **current input and the history**. This ability to **maintain and update state over time** is what models temporal dependencies.

#### Why not squash the sequence into one fixed-length vector?
- Collapsing a sequence into a vector **loses order and timing**, and patterns spanning several steps may be missed. Sequence models **keep the temporal structure**.

#### Types of sequence tasks
| Type | Input → Output | Examples |
|---|---|---|
| **Sequence to one** | whole sequence → **one** value | sentiment analysis, next-day stock price, classifying a time series |
| **Sequence to sequence** | sequence → **sequence** (can differ in length) | machine translation (English → Hindi), speech recognition (audio → text) |
| **Sequence labelling** | a **label for every element** | part-of-speech tagging, named entity recognition (NER) |

```mermaid
flowchart LR
    A["Sequence to one<br/>many inputs → 1 output"] --- B["Sequence to sequence<br/>many → many"]
    B --- C["Sequence labelling<br/>one label per element"]
```

#### Practical points from the live class
- **Examples of sequential data**: daily **temperature** (today depends on yesterday, and on the last week's trend) and **stock prices** (rarely jump suddenly; they are **auto-correlated**, correlated with themselves).
- ★ **Never shuffle a sequence.** Feed it in **chronological order**. We also have **no control over the order**, because it is how the data naturally occurs. (The same idea as the **time-based train/validation/test split** from Week 7.)
- **Sequence to one**: the whole sequence goes in, and the output is a single word, number or class (for example a review → positive, negative or neutral).
- **Sequence to sequence**: input and output can have **different numbers of words**, depending on the languages.
- **Sequence labelling**: **POS tagging** marks nouns, pronouns and adjectives; **NER** finds entities such as **people, places and organisations**. Entities matter because the **relationships between them** (for example a boy, the city Bangalore, his school) feed many downstream tasks. These tasks were big before the generative-AI era.

---

### 2. Why Feed-Forward Networks Fail on Sequences

#### What feed-forward networks assume
- They take a **fixed-length input vector** and process it as a whole. There is **no notion of order or time**.
- They assume data is **i.i.d.** (independent and identically distributed): the same input vector always gives the same output, whatever surrounds it.

#### Why sequences break that
- Sequence elements are **not independent**: meaning depends on **position and on earlier elements**. **Shuffling can change or destroy the meaning**.
- Feed-forward networks have **no built-in memory**: nothing stores information about earlier inputs, so they cannot **accumulate information over time**.

★ **This is a structural limitation**, not a data, training or tuning problem. Even a perfectly trained MLP lacks **recurrence and memory**.

```mermaid
flowchart LR
    A["Feed-forward network"] --> B["Whole input at once"]
    B --> C["No order, no time"]
    B --> D["No memory of past inputs"]
    C --> E["Cannot model sequences"]
    D --> E
```

#### Practical points from the live class
- **The classic examples**: "man killed a bird" vs "bird killed a man" have opposite meanings, and "I am a girl" vs "I girl am" differ too. A feed-forward model has no way to treat the order as meaningful.
- **No carry-over between sentences**: if sentence 2 depends on sentence 1, an MLP **forgets** sentence 1. There is **no context**.
- **The book analogy**: when you read page 3 you need to remember the **crux** of pages 1 and 2 (key relationships, not every word). Sequence models try to do the same in a network.
- **Are sequence models expensive?** (a student question) **Yes**, they are pretty expensive because they must remember things. Different architectures use different mechanisms for **how much to remember and what to remember** (RNN, LSTM and so on).
- **Is this the only way?** Sequence modelling is the way to deal with sequences, but it has **evolved**: it started with **RNNs** and today uses **transformers**, which process the sequence very differently.

> **Added note:** strictly, an MLP given a *fixed-length* vector can learn position-specific weights, so a shuffled input is a different input vector. The real problems are that it needs a **fixed length**, it has **no weight sharing across positions**, and it has **no memory carried across steps**. That is why it cannot handle variable-length sequences naturally.

#### The key idea: recurrence
- **Recurrence** = **looping information back into the network**, so the **hidden state** works as **internal memory**.
- Book analogy: reading page 2, you feed in **page 2 (fresh input)** *and* **the context from page 1**. Reading page 3, you feed in page 3 *and* a context that combines pages 1 and 2, and so on.
