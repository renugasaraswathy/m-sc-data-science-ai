---
title: "Lesson 5: Module Summary"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 7: Regularisation and Generalisation</span> → Lesson 5: Module Summary

---

# Module Summary

## Key Concepts

### The big picture
```mermaid
flowchart TD
    A["Generalisation<br/>works on UNSEEN data, not just training data"] --> B["Underfitting vs overfitting<br/>capacity and data"]
    B --> C["Bias-variance trade-off"]
    C --> D["Diagnose with training vs validation curves"]
    D --> E["Regularisation toolkit<br/>L1, L2, dropout, batch norm,<br/>early stopping, augmentation"]
    E --> F["Training set-up choices<br/>batch size, learning rate, capacity, monitoring"]
    F --> G["Combine thoughtfully:<br/>diagnose first, one change at a time"]
```

### Key insights to carry forward
- ★ **Strong training performance alone is not enough.** What matters is performance on **unseen data**.
- **Underfitting** = too simple to capture the patterns. **Overfitting** = too complex, memorises noise. The **bias-variance trade-off** explains the tension; good generalisation sits between the extremes.
- Each technique attacks overfitting from a **different angle**:

| Technique | What it does |
|---|---|
| **L1 / L2** | explicit penalties on weights: L2 shrinks them, L1 zeroes some |
| **Dropout** | prevents co-adaptation by adding randomness during training |
| **Batch normalisation** | stabilises training and often acts as an implicit regulariser |
| **Early stopping** | prevents over-training |
| **Data augmentation** | increases effective data diversity |

- Generalisation is **not one technique**. **Batch size, learning rate, model capacity and training duration** strongly shape it. **Validation monitoring and early stopping** are central to detecting and preventing overfitting.
- In practice, generalisation comes from the **interaction of data, architecture and training configuration**.

### What's next: convolutional neural networks
- So far we used **fully connected** networks. Next is a new class of models for **spatial data**: **convolutional neural networks (CNNs)**.
- CNNs use **learned filters** to extract **edges, textures and shapes**, and power modern computer vision.

#### Practical points from the live class
- The whole next class is about CNNs (image-related models).
- Some of these topics also have their own **original research papers** (for example batch normalisation) if you want to read further.
