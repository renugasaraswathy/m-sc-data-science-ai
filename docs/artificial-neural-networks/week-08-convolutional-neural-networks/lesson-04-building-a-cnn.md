---
title: "Lesson 4: Building a CNN"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 8: Convolutional Neural Networks</span> → Lesson 4: Building a CNN

---

# Building a CNN

## Key Concepts

### 1. Stacking Convolutional Layers

#### Why one layer is not enough
- A single convolutional layer detects **simple local patterns** (edges, basic textures). Real images have **complex structures**, which need **many simple patterns combined**.

#### How stacking works
- The **output of one layer becomes the input of the next**. Deeper layers work on **feature maps**, not raw pixels.
- So each layer sees a **larger effective context** of the original image. This growing context is the **receptive field**.

#### Hierarchical feature learning
```mermaid
flowchart LR
    A["Pixels"] --> B["Early layers:<br/>edges, corners"]
    B --> C["Middle layers:<br/>textures, motifs, contours"]
    C --> D["Deep layers:<br/>object parts"]
    D --> E["Whole object<br/>dog, cat or bird"]
```

#### How the representation changes with depth
- **Spatial size gradually decreases** (stride and pooling).
- The **number of feature maps increases**.
- In effect, **spatial detail is traded for semantic richness**.

#### Practical points from the live class
- Each convolution layer produces output that **looks like an image** (an N × M grid), so it can be **passed to another convolution layer**, and then another. These are **latent / intermediate features**.
- This is the **hierarchical learning** we saw in MLPs: the first layer finds **edges**, the next **contours and corners**, the next **parts and shapes**, and finally the **object**.
- With **enough data**, deeper CNNs give clearly better results. Without enough data they overfit (Week 7).

---

### 2. Fully Connected Layers After the Convolutions

#### Why they are needed
- After several convolutional blocks we have **feature maps** that say **what patterns are present and where**. But they are still **spatial**.
- Tasks such as classification or regression need a **single decision** that uses **information from the whole image**. Convolutions are great at **local** patterns, not **global reasoning**.

#### Flattening bridges the gap
- **Flattening** reshapes the multi-dimensional feature maps (H × W × C) into **one 1D vector of length H·W·C**.
- It involves **no learning**, only a change of shape.
- Fully connected layers then **combine all extracted features** and learn the **global decision**. From here the network behaves like the **MLPs** from earlier weeks.

```mermaid
flowchart LR
    A["Image"] --> B["Conv + pool blocks<br/>(feature extractor)"]
    B --> C["Feature maps<br/>H × W × C"]
    C --> D["Flatten<br/>vector"]
    D --> E["Fully connected layers<br/>(decision maker)"]
    E --> F["Class scores<br/>or regression value"]
```

★ **Convolutional layers = feature extractors. Fully connected layers = final reasoning.** The whole network is trained **end to end**.

#### Practical points from the live class
- A **3 × 3** output is reshaped into a vector of **9** values (a 9 × 1 or 1 × 9 vector), which goes into an MLP and finally the output layer (regression or classification, depending on the task).
- Once all patterns are learned, the vector carries **global information** that is turned into **one prediction**.

---

### 3. Common CNN Components

| Component | What it does | Where it goes |
|---|---|---|
| **Activation** (ReLU, Leaky ReLU) | adds **non-linearity**; without it, stacked convolutions collapse into **one linear transformation** | after each convolution (or after batch norm) |
| **Batch normalisation** | normalises activations within a mini-batch, giving **faster, more stable training** and often a mild **regularising** effect | typically **after the convolution, before the activation** |
| **Dropout** | randomly drops activations during training so the network cannot rely on a few dominant features | mostly in the **fully connected layers**; used **cautiously in convolutional layers**, where too much dropout disrupts spatial feature learning |
| **Pooling** | reduces spatial size | after some blocks |

#### The common pattern
```mermaid
flowchart LR
    A["Convolution"] --> B["Batch norm"]
    B --> C["Activation (ReLU)"]
    C --> D["Pooling (sometimes)"]
    D --> E["Repeat"]
```

- Knowing this repeating pattern helps you **read, design and debug** CNN architectures.

#### Practical points from the live class
- People typically use **ReLU or Leaky ReLU** in CNNs.
- **Batch norm** reduces the variance in the data and keeps the **intermediate values** from exploding. **Dropout** is again used for regularisation. All of this is **reused from MLPs**.

> **Added note:** the live class said batch norm keeps "the filter or kernel values" in range. Batch norm actually normalises the **activations** (the values flowing between layers), not the kernel weights themselves. Keeping activations in a stable range indirectly helps the weights train stably.

---

### 4. End-to-End Example: A Simple CNN

#### The pipeline
```mermaid
flowchart TD
    A["Input image"] --> B["Conv + BatchNorm + ReLU"]
    B --> C["Pooling"]
    C --> D["Conv + BatchNorm + ReLU"]
    D --> E["Pooling"]
    E --> F["Flatten"]
    F --> G["Fully connected layers"]
    G --> H["Output"]
```

#### What each stage does
- **Early layers**: convolutions find **local patterns** (edges, corners, simple textures). Batch norm stabilises learning, activations allow complex patterns. The network works out **what patterns exist**.
- **Deeper layers**: **pooling** reduces spatial size and keeps the most important information, so representations become **more abstract** and **less tied to exact position**. It also reduces compute and adds robustness to small shifts.
- **End**: the high-level feature maps are **flattened**; fully connected layers perform **global reasoning** to give the final output, like an MLP working on learned features.

#### A concrete shape walk-through
> **Added note:** an illustrative example (not taken from the videos), for a 28 × 28 grayscale image and 10 classes.

| Stage | Output shape |
|---|---|
| Input | 28 × 28 × 1 |
| Conv 3 × 3, 16 filters, padding 1 (+ BN + ReLU) | 28 × 28 × 16 |
| Max pool 2 × 2 | 14 × 14 × 16 |
| Conv 3 × 3, 32 filters, padding 1 (+ BN + ReLU) | 14 × 14 × 32 |
| Max pool 2 × 2 | 7 × 7 × 32 |
| Flatten | 1,568 values |
| Fully connected (+ dropout) | 64 |
| Output (softmax) | 10 class probabilities |

- Notice the pattern: **height and width fall (28 → 14 → 7) while depth rises (1 → 16 → 32)**.

#### Practical points from the live class
- The whole network is trained with the **same recipe as an MLP**: forward pass, loss, back propagation, optimiser step. The CNN simply uses filters instead of fully connected weights in its early layers.
- Real networks can be much deeper, but this simple pipeline contains **all the essential building blocks**.
