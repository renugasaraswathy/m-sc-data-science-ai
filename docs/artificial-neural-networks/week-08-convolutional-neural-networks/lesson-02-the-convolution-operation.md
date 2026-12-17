---
title: "Lesson 2: The Convolution Operation"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 8: Convolutional Neural Networks</span> → Lesson 2: The Convolution Operation

---

# The Convolution Operation

## Key Concepts

### 1. What is a Convolution?

#### The problem it solves
- Meaningful information in an image is **not in single pixels**. Edges, corners and small textures come from **relationships between neighbouring pixels**. These are **local patterns**.
- A fully connected layer processes all pixels together. The **same pattern at a different location** looks like a completely different input, so learning is inefficient and needs many parameters.

#### The idea
- A convolution uses a **small grid of learnable weights** called a **filter** (also called a **kernel**; the two words mean the same thing).
- The filter is applied to **small regions** of the image, and the **same filter is reused at every location**.
- ★ Think of it as **local pattern matching**: at each place the filter is compared with the local pixels. A **close match gives a strong response**, a poor match gives a weak one.

```mermaid
flowchart LR
    A["Small filter<br/>(learnable weights)"] --> B["Slide over the image"]
    B --> C["At each position:<br/>compare filter with local patch"]
    C --> D["Strong response = pattern present<br/>Weak response = pattern absent"]
```

---

### 2. How Convolution Works

#### The components
| Part | What it is |
|---|---|
| **Input** | an image or a feature map |
| **Filter / kernel** | a small grid of **learnable weights** (much smaller than the image) |
| **Output** | a new grid called a **feature map** |

#### One location: multiply and add
- Place the filter over a patch. **Multiply each filter value by the matching pixel, then add everything up**. That gives **one output number**: how well the filter matches that patch. (This is a **dot product**.)

Worked example: a 3 × 3 patch and a 3 × 3 filter.

```
Patch        Filter
1 2 1        1 0 -1
0 1 0        1 0 -1
2 1 2        1 0 -1
```

Multiply matching cells, row by row, then add:

`(1·1 + 2·0 + 1·−1) + (0·1 + 1·0 + 0·−1) + (2·1 + 1·0 + 2·−1) = 0 + 0 + 0 = 0`

(The exact number does not matter. What matters is that it measures the **strength of the match**.)

> **Added note:** this filter (`1 0 -1` in every row) is a **vertical-edge detector**: it responds when the left side is brighter than the right side. It is a good example of a "pattern" a filter can encode.

#### Sliding the filter
- After one location, **shift the filter** and repeat at every valid position. The filter weights **never change** while it moves. This reuse is **weight sharing**.
- Collecting all the outputs gives the **output feature map**.

Worked example: a 4 × 4 image with the same 3 × 3 filter (stride 1).

```
Image            Output (2 × 2)
1 2 1 1          0 2
0 1 0 0          0 1
2 1 2 1
1 1 1 1
```

The filter visits **4 positions** (top-left, top-right, bottom-left, bottom-right), so the output is 2 × 2.

```mermaid
flowchart LR
    A["Place filter<br/>on a patch"] --> B["Multiply matching values"]
    B --> C["Add them up:<br/>ONE number"]
    C --> D["Slide filter one step"]
    D --> A
    C --> E["All numbers together<br/>= feature map"]
```

#### Why this is powerful
1. **Local connectivity** captures spatial structure.
2. **Weight sharing** drastically cuts the number of parameters.
3. Because the same filter is used everywhere, the model detects a pattern **regardless of its position**.

> **Added note:** in deep-learning libraries the operation is technically **cross-correlation** (the filter is *not* flipped, unlike the strict mathematical convolution). Because the filter values are **learned**, the difference does not matter, so everyone just says "convolution".

#### Practical points from the live class
- **Convolution is a known operation from maths** (advanced maths courses cover it). In a CNN we use it on a matrix of pixel values.
- **Reading the output**: a **higher value** means the filter and that image patch are **well matched** (like a high dot product between two aligned vectors). A **low value** means a weak match or none.
- **Intuition with a circle**: if the filter's numbers are arranged like a curve, then over a part of the image that contains a curve of the same shape the output is **high**; over a different part it is **low**. So the filter tells you **which regions contain the pattern**.
- **"What is the reference for a high value?"** (a student question):
    - There is **no fixed reference or threshold**. It is **relative**, just like intermediate dot products in an MLP, which are never compared to anything. They only matter through the **final outcome**.
    - The filter values are **learned during training** so that they help reduce the final loss. Early in training the filter may look like a straight line; after more passes it becomes more curved and matches the shape better.
- **There is no output "for the kernel"**: the output is a product of the kernel and the input image region.
- **Filter size**: there is **no rule**. The region of the image you look at must have **exactly the same size as the kernel**, because you multiply matching elements.
    - A 3 × 3 image with a **2 × 2** kernel gives a **2 × 2** output.
    - A 3 × 3 image with a **3 × 3** kernel gives a **1 × 1** output (one value, because one placement covers the whole image).
    - A 3 × 3 image with a **1 × 1** kernel gives a **3 × 3** output.
- **The big picture of the flow**: image → convolution layer (filter) → feature map → flatten → MLP layers → output. The convolution layer is the first stage; later stages are usually the familiar fully connected layers.
- **At the end of the day** (Arindam's question): a CNN trained on many images learns filters; at test time those learned filters respond to patterns, and the later layers turn that into a decision such as "house" or "circle".

---

### 3. Feature Maps: Extracting Patterns from Images

#### What a feature map is
- The **collection of all output values** from one filter. It encodes **where in the image a particular pattern is detected**.
- It works as a **spatial response map**: **high values** = strong match, **low values** = weak or none.
- Its layout **matches locations in the original image**, so it keeps information about **where** a pattern occurs, not just whether it occurs.

#### One filter, one feature map
- Each filter is trained to detect a **specific pattern** (a vertical edge, a horizontal edge, a simple texture). **One filter produces exactly one feature map.**
- Applying **multiple filters** to the same image gives **multiple feature maps**, each highlighting a different aspect.

#### What a feature map is *not*
- It is **not an image in the usual sense**: it does not hold pixel brightness. It holds the **response of a learned filter**.
- In deeper layers the maps become **more abstract**, representing **combinations of simpler patterns**. Feature maps are **learned representations**, not raw data.

```mermaid
flowchart TD
    A["Input image"] --> B["Filter 1: vertical edges"]
    A --> C["Filter 2: horizontal edges"]
    A --> D["Filter 3: a texture"]
    B --> E["Feature map 1"]
    C --> F["Feature map 2"]
    D --> G["Feature map 3"]
```

#### Practical points from the live class
- **Feature map = the output grid you get after applying the kernel.** Where it is high, that part of the image resembles the pattern in the kernel more than other regions do.
- **Are the feature maps connected to each other?** (a student question) Right now they are **independent**; they are **combined later**, usually by flattening and passing them to an MLP.

---

### 4. Channels and Multiple Filters

#### Real images have channels
- A **grayscale** image has **1 channel**. An **RGB** image has **3** (red, green, blue). So an image is a **3D volume**: height × width × depth (channels), not just a flat grid.
- Intermediate feature maps also have many channels.

#### One filter spans all input channels
- A single filter has a **separate set of weights for each input channel**.
- At a location it convolves **each channel independently**, then **sums the results across channels** into **one number**.
- ★ **Multiple input channels change how the filter computes, not how many feature maps it makes. One filter still gives exactly one feature map.**

Example from the live class: an input of **5 × 5 × 6** (6 channels) needs a filter such as **2 × 2 × 6**. Sliding it over the image gives **one** feature map.

#### Multiple filters per layer
- One filter can detect only **one type** of pattern. A real layer uses **many filters**, each learning a **different pattern**.
- The layer then outputs a **stack of feature maps**.
- ★ **Output depth = number of filters.**

```mermaid
flowchart LR
    A["Input<br/>H × W × C"] --> B["K filters<br/>each F × F × C"]
    B --> C["Output<br/>H' × W' × K"]
```

#### Depth in a CNN
- As we go deeper, **spatial size usually shrinks** but **depth (number of feature maps) usually grows**. This is a shift from **precise spatial detail** to **richer, more abstract representation**.

> **Added note:** "depth" is used in two ways. The **depth of a layer's output** is the **number of filters** (feature maps). The **depth of the network** is the **number of layers**. The live class compared the first to "hidden layers"; keep the two meanings apart.

#### Parameter count of a convolutional layer
`parameters = (F × F × C_in) × K + K` (weights for each of K filters, plus one bias per filter), where `F` is the filter size, `C_in` the input channels and `K` the number of filters. It does **not** depend on the image height or width.

#### Practical points from the live class
- Images in practice are **tensors** (height × width × channels), not matrices. RGB has 3 channels, but there can be more.
- **Where do filter values come from?** They are **learned** (see Lesson 3). For now just assume the kernel holds some numbers.
