---
title: "Lesson 3: Recurrent Neural Networks"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 9: Sequence Models</span> → Lesson 3: Recurrent Neural Networks

---

# Recurrent Neural Networks

## Key Concepts

### 1. RNN Architecture and Recurrent Computation

#### The structure
- An RNN processes input **one step at a time**. At each time step `t` it receives:
    1. the **current input** `xₜ`, and
    2. the **hidden state from the previous step** `hₜ₋₁`.
- The **hidden state** is a **compact summary of everything seen so far**. It is the model's **memory**.
- The new hidden state is a function of both: **`hₜ = f(xₜ, hₜ₋₁)`**. This recurrent link lets information flow across time.

> **Added note:** the usual form is `hₜ = tanh(Wₓ·xₜ + W_h·hₜ₋₁ + b)`, and an output such as `yₜ = W_y·hₜ + c`. The videos only describe `f` in words.

#### Parameter sharing
- The **same transformation and the same weights are reused at every time step**. That lets the model generalise across **different sequence lengths and positions**.

```mermaid
flowchart LR
    X1["x₁"] --> R1["RNN cell"]
    H0["h₀"] --> R1
    R1 -->|"h₁"| R2["RNN cell<br/>(same weights)"]
    X2["x₂"] --> R2
    R2 -->|"h₂"| R3["RNN cell<br/>(same weights)"]
    X3["x₃"] --> R3
    R1 --> Y1["output₁"]
    R2 --> Y2["output₂"]
    R3 --> Y3["output₃"]
```

#### Unrolling
- **Unrolling** draws the RNN as a **chain of repeated blocks, one per time step**, all with **the same weights**.
- ★ It does **not create multiple networks**. It only makes the temporal structure visible.
- Why unroll: it shows **how earlier inputs affect later steps**, helps reason about **gradient flow in training**, and gives a clear mental model of step-by-step processing.

#### Practical points from the live class
- **What the cell does**: the block takes `xₜ` and `hₜ₋₁`, does some processing, and produces an **output** and an **updated hidden state** `hₜ`. With "I am a girl", the first RNN step gets "I", the next gets "am", then "a", then "girl", each time passing the hidden state on.
- **Unrolled example**: feed "I" → output L0 and a new hidden state; feed "am" to the **same block** → L1; feed "a" → L2; and so on.
- **Which outputs do we use?** It depends on the **task**: **sequence to one** (such as sentiment) usually uses only the **last** output; **sequence to sequence** (such as translation) uses **all** the step outputs. The number of outputs is not reduced.
- **Training uses backpropagation through time (BPTT)**: gradients flow from **later time steps to earlier ones**, just as they flowed from later layers to earlier layers in an MLP. The **same weight is shared across time**, so its gradient is built from its **contribution at every time step**, and finally **one updated value** is applied. (The detailed maths is skipped; the intuition is enough.)

---

### 2. The Vanishing Gradient Problem in RNNs

#### How RNNs learn
- RNNs are trained with **backpropagation through time (BPTT)**: the RNN is **unrolled**, and errors from later steps are sent **back to earlier steps**.
- Because parameters are shared, gradients pass through **many repeated computations**.

#### Why gradients vanish
- On the way back, gradients are **repeatedly multiplied by the same weight matrices and by activation-function derivatives**.
- If those factors are **less than 1**, repeated multiplication **shrinks the gradient exponentially**, towards 0. Activations that squash values make it worse.
- So **early time steps get almost no learning signal**.

```mermaid
flowchart RL
    L["Loss at last step"] -->|"× small factor"| S3["Step n-1"]
    S3 -->|"× small factor"| S2["Step n-2"]
    S2 -->|"× small factor"| S1["…"]
    S1 -->|"≈ 0 gradient"| S0["Step 1<br/>(almost no learning)"]
```

#### Consequences
- The model is **biased towards recent inputs** and effectively **ignores early ones**.
- Basic RNNs struggle with **long-term dependencies** (relationships between distant elements), especially on **long sequences or long time series**.
- ★ This is **structural**, not caused by too little data, a poor optimiser or bad hyperparameters. A longer sequence means a **deeper effective network**, so the problem cannot be avoided.

This explains why LSTMs and GRUs were introduced.

#### Practical points from the live class
- It is the **same vanishing-gradient idea as deep feed-forward networks** (Week 5): think of each time step as a layer, and moving back in time as moving back through layers.
- **Human analogy**: it is hard for us to remember something from long ago, and the model behaves the same way. By the time it reaches the last line it may have "forgotten" the first.
- Result: **RNNs work well for short sequences** and are **not the right model for longer ones**. This is the **major limitation of RNNs**.
- **Clarification** (a student question): it is **not** that early layers learn early data and later layers learn later data. The same cell is reused; the **gradient signal from early words is just tiny**, so the impact of early words on the weight update is minimal compared with recent words.
- **Weights in an RNN** (a student question): there **are** weights and biases, but they are **shared across time** and are not changed while processing one sequence. After backpropagation, **one updated value** is produced, mostly shaped by the steps where the contribution to the error was large (for example the word "girl" rather than "I").

> **Added note:** gradients can also **explode** (factors greater than 1). The remedies from Week 6, such as **gradient clipping**, matter for RNNs too. Vanishing is the harder one, and it is what LSTMs and GRUs address.
