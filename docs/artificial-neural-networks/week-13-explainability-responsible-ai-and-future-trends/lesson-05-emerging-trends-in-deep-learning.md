---
title: "Lesson 5: Emerging Trends in Deep Learning"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 13: Explainability, Responsible AI and Future Trends</span> → Lesson 5: Emerging Trends in Deep Learning

---

# Emerging Trends in Deep Learning

## Key Concepts

### 1. Transformers and Attention Everywhere

- Before transformers: **RNNs / LSTMs / GRUs**, processing data **sequentially**: slow, hard to scale, poor on **long-range dependencies**.
- Transformers **removed recurrence** and use **attention** as the core mechanism: not all parts of the input matter equally, so **focus dynamically on what is relevant**.
- Used almost everywhere: **language** (translation, chatbots, search), **vision**, **audio and speech**, and **multimodal** systems.
- ★ Why they won: **scalability**. They train **in parallel** on massive datasets, performance keeps improving with more data and compute, and they learn **reusable representations**, which suits **foundation models**.

#### Practical points from the live class
- Transformers read the **whole text in one go**, handle **long contexts** and parallelise. That is why a chatbot can remember earlier parts of a conversation.
- All state-of-the-art language, vision and multimodal models are now transformer based. A later deep-learning specialisation covers them properly.

> **Added note:** the lecturer said the shift to transformers was "in 2016". The transformer paper (*Attention Is All You Need*) is from **2017**.

---

### 2. Diffusion Models and Generative AI

- Most models so far are **predictive** (classify, regress, rank). **Generative** models **create new data** (a realistic new image, speech in a new voice) by learning the **structure of the data distribution**.
- **Diffusion idea:** take a clean image, **gradually add noise** until it is pure static. Train a model to **reverse** that, removing noise **step by step**. Generation = start from noise and denoise until a meaningful sample appears.

```mermaid
flowchart LR
    A["Clean image"] -->|"add noise step by step"| B["Pure noise"]
    B -->|"model learns to denoise step by step"| C["New image"]
```

- Strengths: **high quality, diverse** outputs and **stable training** (many small steps), unlike earlier hard-to-train generative models.
- Powers **text-to-image**, editing, inpainting, style transfer. Often **combined with transformers** for conditioning on text.

#### Practical points from the live class
- Earlier generative approaches (**autoencoders**, encoder-decoder sequence generators) were once the main thing and have **lost popularity** to transformers and newer models.

---

### 3. Future Directions: Efficiency, Scaling, Multimodality

| Trend | Meaning |
|---|---|
| **Efficiency** | models run in products for millions of users, so they must be **fast, reliable and cost efficient**. Same or better output with **less compute** |
| **Scaling** | bigger models and more data gave general, flexible **foundation models**, but cost a lot of money and energy. Now **smarter scaling**: better data, architectures and training, not only size |
| **Multimodality** | handling **text, images and audio together** in one model (e.g. answer questions about a document with text and pictures, generate images from text) |
| **Responsibility and alignment** | interpretable, fair, trustworthy systems; rules, laws and **governance** |

- ★ The future is not just larger models but **efficient, responsibly scaled, multimodal and reliably deployed** ones.

#### Practical points from the live class
- The industry is now chasing **responsibility** most, since the other three are largely achieved.
