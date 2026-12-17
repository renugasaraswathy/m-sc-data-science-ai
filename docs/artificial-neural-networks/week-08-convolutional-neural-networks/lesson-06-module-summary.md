---
title: "Lesson 6: Module Summary"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 8: Convolutional Neural Networks</span> → Lesson 6: Module Summary

---

# Module Summary

## Key Concepts

### The big picture
```mermaid
flowchart TD
    A["Images are spatial data<br/>local patterns, repeated everywhere"] --> B["Convolution<br/>shared filter slides over the image"]
    B --> C["Feature maps<br/>where each pattern appears"]
    C --> D["Design choices<br/>filters, stride, padding, pooling"]
    D --> E["Stack blocks<br/>hierarchical features"]
    E --> F["Flatten + fully connected layers<br/>prediction"]
    F --> G["Architectures<br/>LeNet → AlexNet → VGG → ResNet → MobileNet / EfficientNet"]
```

### Key insights to carry forward
- ★ CNNs fit **image and spatial data** because they use **local connectivity**, **weight sharing** and **hierarchical feature learning**.
- A **convolution** slides a small **learnable filter** over the input, giving one output number per position (a local weighted sum). **One filter produces one feature map.**
- A filter **spans all input channels**. A layer uses **many filters**, so **output depth = number of filters**.
- **Stride** and **padding** control how the **spatial size** changes. **Pooling** shrinks it further and adds **robustness to small shifts**, with no parameters and no change to the number of channels.
- Going deeper, **spatial detail falls while semantic richness rises**. This **spatial-to-semantic** transformation defines CNNs.
- A CNN pipeline: **convolution blocks** (conv, batch norm, activation, pooling) → **flatten** → **fully connected layers** → output. Convolutions **extract features**, fully connected layers **decide**.
- Architectures evolved as follows:

| Model | Main contribution |
|---|---|
| **LeNet** | showed convolution, pooling and fully connected layers can be trained **end to end** |
| **AlexNet** | showed deep CNNs **scale** to large datasets (ReLU, GPUs, dropout) |
| **VGG** | showed the **power of depth** with a simple repeated design |
| **ResNet** | **residual connections** made very deep networks **trainable** |
| **MobileNet / EfficientNet** | **efficiency**: cheaper convolutions and balanced scaling |

### Quick formulas
| Quantity | Formula |
|---|---|
| Output size | `floor((n + 2p − f) / s) + 1` |
| Parameters of a conv layer | `(f × f × C_in) × K + K` |
| Flattened length | `H × W × C` |

> **Added note:** both formulas are my generalisation of the lessons' examples; they were not stated in the videos or the live class.

### What's next: sequences
- Next we move from **spatial data** to **sequential and temporal data**, where the **order of inputs matters**: **RNNs, LSTMs and GRUs**, why feed-forward networks are not enough for sequences, the limits of recurrent models, and the motivation for **attention and transformers**.

#### Practical points from the live class
- The next class covers **sequence data with RNNs and LSTMs**.
- Open question from the class: **when to prefer max over average pooling** (see Lesson 3 for the added note).
- For the architectures, read the **original papers** if you want depth; you do not need to memorise the layer lists.
