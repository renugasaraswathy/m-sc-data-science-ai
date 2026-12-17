---
title: "Lesson 4: LSTM and GRU"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 9: Sequence Models</span> → Lesson 4: LSTM and GRU

---

# LSTM and GRU

## Key Concepts

### 1. LSTM: Gates and the Memory Cell

#### Why LSTMs
- Simple RNNs forget early information because gradients vanish. We need a **more structured memory** that **selectively keeps important information**.

#### The core idea
- Add an **explicit memory cell**. Information can be **stored and carried forward with minimal change**.
- ★ LSTMs **separate memory storage from memory updates**, so important information survives long periods, yet the model can still update memory when needed.

#### Two states and three gates
- **Cell state `Cₜ`** = **long-term memory**. **Hidden state `Hₜ`** = the **current output** of the cell.
- **Three learned gates** control the flow of information:

| Gate | Question it answers | Detail |
|---|---|---|
| **Forget gate** | what should be **removed** from memory? | sigmoid output 0 to 1: **close to 1 = keep**, **close to 0 = forget** |
| **Input gate** | what **new information** should be written into memory? | only relevant information is added, so noise does not corrupt memory |
| **Output gate** | how much of memory should be **exposed** as the hidden state and output? | separates memory **storage** from memory **use** |

```mermaid
flowchart LR
    P["Previous cell state C(t-1)"] --> F["Forget gate<br/>what to drop"]
    F --> U(("update"))
    I["Input gate<br/>what to add"] --> U
    X["Current input x(t)<br/>+ previous hidden h(t-1)"] --> F
    X --> I
    X --> O["Output gate"]
    U --> C["New cell state C(t)<br/>(long-term memory)"]
    C --> O
    O --> H["New hidden state h(t)<br/>(output)"]
```

#### How LSTMs help with vanishing gradients
- Information flows through the **memory cell with minimal modification**, so **gradients can also flow across many time steps**. The gates give **smooth, controlled updates**, reducing the risk of vanishing or exploding gradients.
- So LSTMs learn **long-term dependencies** far better than basic RNNs, and remain a foundational architecture.

> **Added note (the equations):** with `σ` = sigmoid, `⊙` = element-wise product and `[h, x]` = the two vectors joined:
> `f = σ(W_f[hₜ₋₁, xₜ] + b_f)` (forget), `i = σ(W_i[hₜ₋₁, xₜ] + b_i)` (input), `c̃ = tanh(W_c[hₜ₋₁, xₜ] + b_c)` (candidate memory), `o = σ(W_o[hₜ₋₁, xₜ] + b_o)` (output).
> **`Cₜ = f ⊙ Cₜ₋₁ + i ⊙ c̃`** and **`Hₜ = o ⊙ tanh(Cₜ)`**.
> The cell update is **additive** (`f ⊙ Cₜ₋₁ + …`) rather than repeated squashing and multiplying, which is why gradients survive through time. The live class said `Cₜ` depends on `Cₜ₋₁` and `xₜ`; in fact the gates also use `Hₜ₋₁`.

#### Practical points from the live class
- **Memory split**: `Cₜ` keeps the **long-term** memory and `Hₜ` the **short-term** (working) memory. The **forget gate** keeps only the **important parts** (the "crux") of pages 1 to 10, instead of everything, so memory does not overflow.
- **Unrolling** works the same way as for RNNs, except **both `Hₜ` and `Cₜ`** are passed from block to block.
- **Why `tanh` and not ReLU?** (a student question) That is how the architecture was designed; there is **no deep reason** for `tanh`. Sigmoid has a clear reason: the forget gate needs **0 to 1 "how much to keep" values**.
- **How does it fix vanishing gradients?** (a student question) Because `Cₜ` is **selectively modified** rather than rewritten every step, gradients no longer flow exactly as in an RNN. (The full explanation needs the maths.)
- **Is sigmoid doing everything?** (a student question) No. The sigmoid in the **forget gate** controls memory retention, but the **input and output gates are equally critical**, since they decide how new information updates the states. The **forget gate** is the new addition compared with an RNN.

> **Added note:** `tanh` is the standard choice for the **candidate memory and the output squashing** because its **bounded range (−1 to 1)** keeps cell values stable. The live class said ReLU is "commonly used" here; in standard LSTMs it is **not** typical, so treat that as a loose remark.
> **Added note:** the live class remarked that "Adam is not an activation function", which is correct: Adam is an optimiser (Week 6).

---

### 2. GRU: A Simpler Alternative to LSTM

#### Why GRUs
- LSTMs work, but they are complex (several gates plus separate states). **Do we need all that in every task?** GRUs keep the strengths with **less complexity**.

#### Structure
- **One hidden state** (memory and output combined) and **two gates**:

| Gate | Role |
|---|---|
| **Update gate** | acts like the LSTM's **forget + input** gates together: decides **how much past to keep** and **how much new information to add** |
| **Reset gate** | decides **how much of the past to use** when computing the new state. Near **0**, the model **ignores history** and focuses on the current input (useful for short-term patterns, or when relevance changes abruptly) |

- In practice GRUs often perform **comparably to LSTMs** with **fewer parameters**, so they **train faster and are easier to tune**. They may be slightly less expressive, but the difference is usually small. They are a practical, efficient alternative.

> **Added note (the equations, one common convention):** `z = σ(W_z[hₜ₋₁, xₜ])`, `r = σ(W_r[hₜ₋₁, xₜ])`, `h̃ = tanh(W[r ⊙ hₜ₋₁, xₜ])`, `hₜ = (1 − z) ⊙ hₜ₋₁ + z ⊙ h̃`. Different papers swap the roles of `z` and `1 − z`.

---

### 3. LSTM vs GRU

| | **LSTM** | **GRU** |
|---|---|---|
| States | **separate** cell state + hidden state | **single** hidden state |
| Gates | **3** (forget, input, output) | **2** (update, reset) |
| Parameters | more | **fewer** (about a quarter fewer for the same size: 3 weight sets instead of 4) |
| Training | slower, more expensive | **faster**, often better on **smaller datasets** |
| Strength | **finer memory control**, very long or complex sequences | **simpler**, comparable accuracy on many tasks |
| Good for | long-range context (such as language modelling), precise control over what is kept | shorter to moderately long sequences, **rapid prototyping** |

- Both solve the **same problem** (long-term dependencies) with gating. **There is no universal winner.**
- ★ **Rule of thumb: start with a GRU, move to an LSTM if you need more expressiveness.**

#### Practical points from the live class
- LSTMs are **slightly better in most cases**, but GRUs are a strong competitor when you care about **computation and training time**.
- Use a **quick GRU first** to see whether the problem is worth solving, then invest time and money in an LSTM.
- You only need a **high-level idea** of all three models (RNN, LSTM, GRU).
- These three were the **mainstream sequence models until about 2017 to 2018**.

---

### 4. Example: Sequence Classification

#### The task
- **Sequence classification**: the input is a **sequence**, the output is **one label or value**, and the prediction depends on the **whole sequence**. Examples: **sentiment** of text, **activity recognition** from sensor data, classifying a **time series**.

#### Worked example: "The movie was not good"
- Process **one word per time step, left to right**:

| Step | Word | What the hidden state holds |
|---|---|---|
| 1 | the | almost nothing yet |
| 2 to 3 | movie, was | context accumulates; still neutral |
| 4 | **not** | hidden state records **negation**; this must be remembered |
| 5 | good | "good" alone is positive, but with the remembered "not" the sentence is **negative** |

- ★ If the model **forgets "not"**, it predicts the wrong sentiment. This is why **memory is essential**.
- After the last word, the **final hidden state** (assumed to hold the whole sequence's information) goes through a **simple classification layer** to give the label.

```mermaid
flowchart LR
    A["the"] --> B["movie"] --> C["was"] --> D["not"] --> E["good"]
    E --> F["Final hidden state"]
    F --> G["Classification layer"]
    G --> H["Negative sentiment"]
```

- For **longer sequences**, plain RNNs may lose early details. **LSTM and GRU gates** help keep "not" until it is needed to interpret "good".
