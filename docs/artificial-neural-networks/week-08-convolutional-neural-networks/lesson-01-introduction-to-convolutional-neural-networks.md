---
title: "Lesson 1: Introduction to Convolutional Neural Networks"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 8: Convolutional Neural Networks</span> → Lesson 1: Introduction to Convolutional Neural Networks

---

# Introduction to Convolutional Neural Networks

## Key Concepts

### Where we are
- Weeks 1 to 7 covered the **basics of neural networks**: the perceptron and logistic neuron, multilayer perceptrons, activation functions, forward and backward propagation, optimisers, and generalisation and regularisation.
- All of that used **fully connected networks** (MLPs) on a **flat vector** of inputs. This week introduces a model built for **spatial data such as images**: the **convolutional neural network (CNN)**.

### The limits of fully connected networks
- In an MLP the input is a **flat vector**. Each input dimension is handled **independently**, with no idea of which inputs are neighbours.
- Every input is connected to **every neuron** in the next layer. This causes two problems:
    1. The model does **not explicitly capture relationships between nearby inputs**.
    2. The **number of parameters explodes** as the input grows.
- For images this means inefficient models that need **many parameters and lots of data**.

> **Added note (a feel for the numbers):** a small 224 × 224 colour image has 224 × 224 × 3 = **150,528 inputs**. One fully connected layer of 1,000 neurons would need about **150 million weights**. A convolutional layer with 64 filters of size 3 × 3 needs only **3 × 3 × 3 × 64 + 64 = 1,792 parameters**, because the same small filter is reused everywhere.

### Why images are different
- **Spatial locality**: pixels that are close together are highly correlated. Patterns such as **edges and corners** are made by *small local groups* of pixels.
- **Repetition**: the same kind of pattern can appear at **many different places** in an image.
- A model that ignores these two properties throws away information the data already contains.

```mermaid
flowchart LR
    A["Image"] --> B["Local patterns<br/>edges, corners, textures"]
    B --> C["Same pattern can appear<br/>at many positions"]
    C --> D["Need: look locally +<br/>reuse the same detector everywhere"]
    D --> E["Convolutional layer"]
```

### The three ideas behind CNNs
| Idea | Meaning | Benefit |
|---|---|---|
| **Local connectivity** | each neuron looks at a **small patch**, not the whole input | captures spatial structure |
| **Weight sharing** | the **same set of weights** is applied at every location | far fewer parameters; detects a pattern **wherever** it appears |
| **Hierarchical feature learning** | early layers learn **edges and corners**, deeper layers combine them into **textures, shapes, then whole objects** | raw pixels become increasingly abstract, meaningful features |

★ A CNN learns **what** pattern to look for independent of **where** it appears.

### Roadmap of the week
```mermaid
flowchart TD
    A["Convolution and feature maps"] --> B["Design choices<br/>filters, stride, padding, pooling"]
    B --> C["A full CNN<br/>stacking, flattening, fully connected layers"]
    C --> D["Classic and modern architectures<br/>LeNet, AlexNet, VGG, ResNet, MobileNet, EfficientNet"]
```

#### Practical points from the live class
- **Recap of the course so far**: perceptron / logistic neuron → multilayer perceptrons (why we need depth) → activation functions → forward propagation and back propagation → optimisation → generalisation and regularisation. That is the **foundation you need before deep learning courses**.
- **Tabular vs unstructured data**:
    - Until now we mostly used **tabular data**: several features and one outcome.
    - **Unstructured data** (images, text, voice) is where neural networks really shine. This week is **images**; next week is **sequences** (RNNs and LSTMs).
- **Why order matters for images but not for tables**:
    - In a house-price model it does **not matter** whether "size of the house" is input number 1 or input number 10.
    - In an image, **where** things are matters a lot. A window must connect to the wall around it, the wall to the hut, the hut to the scene. Everything is related to the **pixels around it**. That is why an image is **spatial data** and needs a specialised architecture.
- Typical image tasks are **classification** (put an image into one of a few classes) and **object identification**, so a CNN usually ends in a classifier.
