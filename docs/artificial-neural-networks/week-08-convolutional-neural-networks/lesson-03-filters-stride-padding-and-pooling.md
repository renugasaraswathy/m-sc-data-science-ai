---
title: "Lesson 3: Filters, Stride, Padding and Pooling"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 8: Convolutional Neural Networks</span> → Lesson 3: Filters, Stride, Padding and Pooling

---

# Filters, Stride, Padding and Pooling

## Key Concepts

### 1. Filters: What They Learn

#### A filter is a learnable pattern detector
- A filter is a **small set of learnable weights**. Think of it as defining **a pattern the network is looking for**.
- Training adjusts the weights so the filter **responds strongly to useful structures** in the data.

#### What filters learn at different depths
| Layer depth | Input the filter sees | Typical patterns |
|---|---|---|
| **Early layers** | raw pixel values | **edges, corners, colour transitions** (the basic visual building blocks) |
| **Deeper layers** | feature maps from earlier layers | **textures, repeated motifs, parts of objects** (combinations of simpler patterns) |

#### Filters are not hand-designed
- Filters **start from random values**. Through **back propagation and optimisation** they gradually improve at the task.
- Meaningful patterns **emerge** with no manual feature engineering. This is a key strength of CNNs.

```mermaid
flowchart LR
    A["Random filter values"] --> B["Forward pass<br/>compute loss"]
    B --> C["Back propagation<br/>gradient for each filter value"]
    C --> D["Optimiser updates<br/>the filter values"]
    D --> B
    D --> E["Useful pattern detectors<br/>(edges, textures, parts)"]
```

#### Practical points from the live class
- **How the filter values are learned**: exactly like MLP weights. Start with **random values**, do a **forward pass**, compute the **loss**, **back propagate**, take an **optimiser step**, repeat. A 2 × 2 filter has **4 values** to adjust, the same way an MLP adjusts its weights and biases. The maths of backprop through a convolution is complicated and **not needed by hand**, since libraries do it. Just understand the process.
- **The filter values are the weights** of the convolutional layer. The loss you chase is the final task loss (for example classification), and the filters get adjusted to reduce it.
- **Is information destroyed?** (a student question) **No, it is summarised.** A 3 × 3 region becomes one value, but that value says "this region is (or is not) like my pattern". The feature map keeps the useful information about **where** the pattern is.
- **Hand-designed vs learned filters**: in traditional computer vision people also used convolutions, but the **kernels were handcrafted** (like hand-written rules). With neural networks we **learn** the kernels, which is like **automatic feature engineering**. Each learned kernel extracts a new kind of information from the image.
- **Patterns differ by data type**: in tabular data a pattern is something like "feature 1 is highly correlated with feature 2". In images the patterns are **edges, contours and shapes**.
- **Is convolution the forward pass?** It is **one step** of it. The whole movement through the network (CNN layer, then the MLP, then the output) is the forward pass.
- **Vanishing and exploding gradients in CNNs**: handled the same way as in MLPs, with **batch normalisation and activation functions such as ReLU** applied on the feature maps.

---

### 2. Stride and Padding: Controlling Output Size

#### Why output size matters
- Each convolution **changes the spatial size**. Without care, feature maps **shrink very quickly**, and too-small maps **lose information**. So output size is a **design choice**, not a side effect.

#### Stride: how far the filter moves
- **Stride = how many pixels the filter moves at each step.**
- Stride 1 moves one pixel at a time. A larger stride **skips positions**, so the filter is applied at **fewer locations** and the **output is smaller**.
- Trade-off: **larger stride = cheaper but less spatial detail**; smaller stride = more detail, more compute.

Example: 7 × 7 image, 3 × 3 filter.
- **Stride 1** → output **5 × 5** (5 positions across).
- **Stride 2** → output **3 × 3** (3 positions across).

#### Padding: handling the borders
- **Padding adds extra pixels (usually zeros) around the input.**
- Without padding, **border pixels are used fewer times than central ones**, so edge information is lost quickly. Padding lets filters be applied **more uniformly** and lets you **control the output size**.
- Common choices: **no padding ("valid")** and **same padding** (keeps the spatial size).

Example: 3 × 3 image, 2 × 2 filter, stride 1.
- **No padding** → output **2 × 2**.
- **Padding of 1** (image becomes 5 × 5) → output **4 × 4**.

#### The output-size formula
For input size `n`, filter size `f`, padding `p`, stride `s`:

`output size = floor( (n + 2p − f) / s ) + 1`

| n | f | p | s | Output |
|---|---|---|---|---|
| 7 | 3 | 0 | 1 | 5 |
| 7 | 3 | 0 | 2 | 3 |
| 3 | 2 | 0 | 1 | 2 |
| 3 | 2 | 1 | 1 | 4 |
| 8 | 3 | 1 | 1 | 8 (same padding keeps the size) |

> **Added note:** the formula was not written out in the videos or the live class; it just generalises their examples (and the examples above all match it). For a filter of odd size `f` and stride 1, padding `p = (f − 1) / 2` gives "same" padding.

#### Practical points from the live class
- **Overlap and stride**: ideally consecutive filter positions **overlap**, so a pattern spanning two blocks is still seen. So you normally keep **stride no bigger than the filter size**; jumping to a completely new block each time is **possible but not preferred**.
- **Why padding helps the corners** (2 × 2 filter on a 3 × 3 image, no padding):
    - the centre cell takes part in **4** windows, edge cells in **2**, corner cells in **only 1**;
    - after padding with a ring of zeros, the original corner cell now takes part in **4** windows too. So the filter gets **more exposure to the edges and corners**, and can learn patterns there.
- **More padding makes the output bigger**, because the input itself grew. Stride and padding together decide the **output feature-map size**.

---

### 3. Pooling

#### Why pool
- After convolution, feature maps still hold a lot of fine spatial detail. In many tasks **small shifts or distortions should not change the prediction**.
- **Pooling** makes the network more robust to such variations: it focuses on **whether a pattern is present rather than its exact location**.

#### How it works
- Pooling **summarises a small local region** of a feature map with a simple fixed rule.
- It is applied **independently to each feature map** and has **no learnable parameters**.

| Type | Rule | Example (a 2 × 2 region 1, 3, 2, 4) |
|---|---|---|
| **Max pooling** | keep the **largest** value | **4** |
| **Average pooling** | take the **mean** | **2.5** |

#### Effects
- A **2 × 2 pool with stride 2 halves the height and width** (and the number of values by 4).
- The **depth (number of channels) is unchanged**.
- Less computation in deeper layers, and a degree of invariance to small shifts.

```mermaid
flowchart LR
    A["Feature map<br/>4 × 4"] --> B["2 × 2 pool, stride 2<br/>(non-overlapping)"]
    B --> C["Pooled map<br/>2 × 2"]
```

#### Pooling vs strided convolution
| | Pooling | Strided convolution |
|---|---|---|
| Rule | **fixed** (max or mean) | **learned** filters |
| Parameters | **none** | yes |
| Purpose | **robustness** to small shifts | **down-sampling plus feature learning** |

#### Practical points from the live class
- **Pooling regions do not overlap**: each group of 4 values is combined into one, then the next group, and so on.
- **Intuition**: a dog's ear tilted slightly up in one photo and down in another is still a dog. Summarising local regions stops tiny shifts from changing the prediction, and it reduces the variance in the data.
- **Max vs average pooling** (a student's question the lecturer could not answer on the spot):

> **Added note:** **max pooling** is the usual default after convolutions, because a high value means "this pattern is **somewhere** in this region", which is what detectors want. **Average pooling** smooths a region and keeps overall intensity; in modern networks it is mostly used as **global average pooling** (averaging each whole feature map to one number) just before the classifier. Both are cheap and parameter-free, so in practice you try them and compare validation results.

> **Added note:** convolution is **translation-equivariant** (shift the input and the feature map shifts with it). Pooling then gives approximate **translation invariance** over small shifts, which is why CNNs recognise an object in slightly different positions.

---

### 4. Putting It Together: The Convolutional Block

#### The standard block
```mermaid
flowchart LR
    A["Input<br/>H × W × C"] --> B["Convolution<br/>K filters"]
    B --> C["Non-linear activation<br/>(ReLU)"]
    C --> D["Pooling<br/>(optional)"]
    D --> E["Output feature maps"]
```

| Component | Role |
|---|---|
| **Convolution** | extracts patterns and **increases depth** (more feature maps) |
| **Stride and padding** | control how the filter moves and **how much spatial detail is kept** |
| **Pooling** | reduces spatial size further and adds **robustness to small shifts** |

#### Worked shape example
- Input: **H × W × C**. Apply **K filters of 3 × 3, stride 1, padding 1**. Padding keeps the size, so the output is **H × W × K**.
- Then **2 × 2 pooling with stride 2**: the output is **H/2 × W/2 × K**.
- Common pattern: **spatial size shrinks while depth grows**.

#### Design trade-offs
- **More filters** = richer, more diverse patterns, but **more computation**.
- **Larger stride or aggressive pooling** = faster and lighter, but may **discard fine spatial detail**.
- Good design balances **representation power** with **spatial resolution** for the task.

#### Practical points from the live class
- **All of padding, stride and pooling are optional.** Choose them by what the network needs:
    - if edge patterns carry useful information and are not being learned, **add padding**;
    - if you need a **smaller** output feature map, use a **larger stride** or a **different kernel size**.
