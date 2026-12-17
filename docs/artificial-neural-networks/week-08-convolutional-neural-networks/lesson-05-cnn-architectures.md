---
title: "Lesson 5: CNN Architectures"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 8: Convolutional Neural Networks</span> → Lesson 5: CNN Architectures

---

# CNN Architectures

## Key Concepts

### The story at a glance
```mermaid
flowchart LR
    A["LeNet<br/>CNNs work"] --> B["AlexNet<br/>CNNs scale"]
    B --> C["VGG<br/>depth matters"]
    C --> D["ResNet<br/>skip connections<br/>make depth trainable"]
    D --> E["MobileNet, EfficientNet<br/>efficiency"]
```

> You do **not** need to memorise these architectures. This is for awareness of **how the design ideas evolved**.

---

### 1. LeNet and AlexNet: Early Breakthroughs

#### Background
- The core CNN ideas are **old**. Early CNNs were **shallow**, trained on **small datasets** and applied to **constrained problems**. Limited computing power and a lack of large labelled datasets made deep models hard to train.

#### LeNet
- One of the earliest successful CNNs, built for **handwritten digit recognition** (10 classes, 0 to 9).
- Pattern: **convolution, pooling, convolution, pooling**, then **fully connected layers** for classification. That is exactly the **feature extraction, then decision-making** pipeline from Lesson 4.
- ★ It showed that convolution, pooling and fully connected layers can form **one end-to-end trainable model**.
- It did not take off immediately: **small datasets, too little compute**, and **simpler models were competitive**. It was **ahead of its time**.

#### AlexNet: the turning point
- Same high-level structure as LeNet, but **much larger**: more convolutional layers, many more filters, far greater depth.
- ★ It showed CNNs could **scale to large real-world image datasets** and **beat traditional computer-vision methods by a large margin**.
- Ideas that made deep CNNs practical:

| Ingredient | Why it mattered |
|---|---|
| **ReLU activations** | eased the training difficulties of deep networks |
| **GPUs** | made large-scale training feasible |
| **Dropout** | reduced overfitting |
| **Large dataset** | gave the depth something to learn from |

- Lesson: deep CNNs work when **data, hardware and architecture** all line up.

#### Practical points from the live class
- LeNet used **28 × 28 handwritten-digit images** (the common digits dataset you will see on Kaggle) and a **10-class** output.
- AlexNet was also a fairly **simple** network, but **deeper and trained on a bigger dataset**, and it arrived when **GPUs, more data, dropout and ReLU** were available.

---

### 2. VGG and ResNet

#### The question: why not keep adding layers?
- Depth gives hierarchical features and deeper CNNs often did better. So researchers asked: **if depth helps, why not add layers forever?**

#### VGG: depth through simplicity
- A **very uniform design**: repeatedly stack **small 3 × 3 convolutions**, with **pooling at regular intervals**.
- Lessons: **depth matters**, and **several small convolutions beat fewer large ones**.
- Limitation: very deep plain networks became **hard to train**, and **costly**.

> **Added note:** two stacked 3 × 3 convolutions see the same 5 × 5 region as one 5 × 5 convolution but use fewer parameters (2 × 9 = 18 vs 25 per channel pair) and add an extra non-linearity.

#### The degradation problem
- Adding layers sometimes led to **higher *training* error**. So the cause is **not overfitting**; it is **difficulty optimising** very deep models. The capacity is there, but standard training cannot use it.

#### ResNet: skip (residual) connections
- Let information **bypass one or more layers** through a **shortcut**. Instead of learning a full transformation, a block learns the **residual**: how the output should **differ from the input**.

`output = F(x) + x`

```mermaid
flowchart LR
    X["Input x"] --> L["Layers learn F(x)"]
    L --> A(("+"))
    X -->|"skip connection"| A
    A --> Y["Output F(x) + x"]
```

- ★ Benefits: information and **gradients flow more directly**, optimisation is easier, the risk of **vanishing gradients** drops, and networks with **dozens or hundreds of layers** become trainable.
- Lesson: **architecture design, not just depth**, decides how well a deep network trains.

#### Practical points from the live class
- Intuition used in class: in a very deep network, by the time you reach the lower layers the network may have "**forgotten**" parts of the input, so a skip connection **brings that information back** and makes it available to later layers.
- Unlike an MLP, where information flows along **one single path**, ResNet adds a **skip connection**.
- **Q: Isn't it repeating the information, and could a feature get amplified?** The input is simply **passed on again**; the network can still learn which parts matter. Feature importance does change, but the network learns better because it can **re-extract crucial information from `x`**.
- A student compared it to decision trees. The lecturer did not see a real analogy: in ResNet the whole input is used to learn a function and the input is added back, while a tree splits the data step by step.

> **Added note:** the "network forgets the input" picture is a helpful intuition, but the main reason ResNets train well is the **easier optimisation and gradient flow** described in the videos: the gradient has a direct path through the `+ x` shortcut, so it does not shrink layer after layer.

---

### 3. EfficientNet and MobileNets: Modern, Efficient CNNs

> The videos cover these **at a high level only** and recommend the **original research papers** for detail.

#### Why efficiency matters
- Real deployments often run on **phones, embedded devices or large production systems**, where **memory, computation and latency** all matter. **Accuracy alone is not enough.**

#### MobileNets: cheaper convolutions
- Designed for **resource-constrained** devices.
- Key idea: **separate spatial computation from channel-wise computation**. Instead of one full convolution, break it into **simpler, much cheaper operations**.
- Result: a strong balance of performance and efficiency, so CNNs can run on smartphones and edge devices.

> **Added note:** this is called a **depthwise separable convolution**: a **depthwise** step (one spatial filter per channel) followed by a **pointwise 1 × 1** convolution that mixes channels. For a 3 × 3 filter it cuts the computation by roughly **8 to 9 times**.

#### EfficientNet: balanced scaling
- Looks at **how CNNs are scaled**. The old way was to make a model bigger by increasing **depth, width or input resolution**, often unevenly.
- EfficientNet **scales all three together in a principled way**, giving **better accuracy for a given compute budget**, with **fewer parameters and lower computation**.

| Family | Source of efficiency |
|---|---|
| **MobileNets** | **lightweight architecture** (cheaper convolutions) |
| **EfficientNet** | **balanced scaling** of depth, width and resolution |

#### The shift in design philosophy
- Earlier: optimise for **accuracy**. Now: balance **accuracy, efficiency, scalability and deployability**. Architecture choices depend on **where and how the model will be used**, not just benchmark scores.
