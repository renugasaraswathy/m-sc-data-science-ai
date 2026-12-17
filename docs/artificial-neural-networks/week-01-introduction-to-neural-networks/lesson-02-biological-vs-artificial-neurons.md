---
title: "Lesson 2: Biological Neurons vs Artificial Neurons"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 1: Introduction to Neural Networks</span> → Lesson 2: Biological Neurons vs Artificial Neurons

---

# Biological Neurons vs Artificial Neurons

## Key Concepts

### 1. Biological Neurons vs Artificial Neurons

#### Biological neuron
- Works by signal aggregation followed by firing: dendrites collect input signals, the
  soma aggregates them, and the neuron fires along the axon if the aggregated signal
  is strong enough.

#### How biology is abstracted in ANNs
Each part of a biological neuron maps to a specific piece of the artificial neuron.

| Biological Neuron | Artificial Neuron |
|---|---|
| Dendrites — input features `x1, x2, ..., xn` | Inputs |
| Soma — weighted summation | Linear function (`z = Σwᵢxᵢ + b`) |
| Firing | Activation function (`φ`) |
| Axon | Output (`y`) |

#### The artificial neuron
- A neuron is a **parametric nonlinear function**: it first combines inputs linearly,
  then applies a non-linear function to the result.

```mermaid
flowchart LR
    X0["x0 = 1 (bias)"] -->|b| Z(("z"))
    X1["x1"] -->|w1| Z
    X2["x2"] -->|w2| Z
    Xn["xn"] -->|wn| Z
    Z -->|"Linear function"| F["Activation function φ"]
    F -->|"Non-linear output"| Y["Output y"]
```

- **Linear combination:** `z = Σᵢ₌₁ⁿ wᵢxᵢ + b`
- **Non-linear output:** `y = φ(z)`
- Where: `xᵢ` = inputs, `wᵢ` = weights, `b` = bias, `φ(.)` = activation function.

#### Why simple artificial neurons are sufficient
- A single artificial neuron is a weak learner on its own.
- Its power comes from three things working together:
    - A large number of neurons
    - Layered composition
    - End-to-end optimisation using data
- This layered composition gives the deep network form:

```mermaid
flowchart LR
    X["Input x"] --> F1["f1"]
    F1 --> F2["f2"]
    F2 --> Dots["..."]
    Dots --> FL["fL"]
    FL --> Y["Output f(x)"]
```

- `f(x) = f_L(f_{L-1}(...f_1(x)))`
- Overall, deep learning combines: inspiration from biology + performance from
  mathematics + optimisation.

---

### 2. The Neuron as a Simple Feature Detector

#### What a single neuron actually does
- A single artificial neuron performs weighted aggregation, which lets it detect a
  pattern in its input — it isn't a decision-maker on its own.
- The neuron's weights are what define which pattern it detects.
- A single neuron can only detect simple patterns; real intelligence emerges from many
  neurons organised in multiple layers.

```mermaid
flowchart LR
    A["Weighted aggregation"] --> B["Detects a pattern<br/>(defined by its weights)"]
    B --> C["Single neuron: simple patterns only"]
    C --> D["Many neurons in multiple layers: real intelligence"]
```

#### Analogy *(not from the recorded lecture — added for intuition)*
- **A single neuron** = one voter with a very narrow opinion. They only care about one
  specific question (e.g. "is there a vertical edge in the top-left corner?"), weigh
  how much each piece of evidence (input) matters to *their* question, and cast a
  single yes/no-ish signal. They can't tell you "this is a cat" — only whether their
  one narrow pattern showed up.
- **A layer** = a committee of such voters, each specializing in a different narrow
  question, all looking at the same input in parallel.
- **The network (many layers)** = committees stacked on committees — one committee's
  votes become the input evidence for the next committee, which asks more complex
  questions, until the final layer can answer the real question (e.g. "is this a
  cat?").

#### Why not all the same weights? *(added for intuition)*
- Nobody tells a layer what each neuron should look at. The specialisation is
  **emergent**: it comes from random starting weights plus gradient descent.
- If every neuron in a layer started with the **same weights**, they would give the same
  output, receive the same gradient, and get the same update. They would stay exact
  copies forever, so a layer of 100 neurons would act like one neuron (the
  **symmetry problem**). In the analogy: a committee where every voter has the same
  opinion.

```mermaid
flowchart LR
    A["Random different<br/>starting weights"] --> B["Different outputs<br/>per neuron"]
    B --> C["Different gradients<br/>per neuron"]
    C --> D["Different updates"]
    D --> E["Neurons specialise in<br/>different patterns"]
```

- Only the **weights** need to be random. Biases can start at 0.
- Initialising everything to 0 is the worst case: identical neurons, and often zero
  gradients, so nothing learns.
- ★ The loss function then rewards each neuron for finding something useful, which is
  how the "committee of specialists" forms. In practice roles are often messy and
  overlapping; the clean "edge detector" picture is most true for early layers of image
  models.
- Go deeper: [Week 5, Lesson 3: Gradient Flow and Initialisation](../week-05-backpropagation-and-training-dynamics/lesson-03-gradient-flow-and-initialisation.md) (Xavier and He initialisation choose the *scale* of the randomness).
