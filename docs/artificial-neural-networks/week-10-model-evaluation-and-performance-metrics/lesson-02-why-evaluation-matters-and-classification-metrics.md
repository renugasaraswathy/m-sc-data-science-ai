---
title: "Lesson 2: Why Evaluation Matters and Classification Metrics"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 10: Model Evaluation and Performance Metrics</span> → Lesson 2: Why Evaluation Matters and Classification Metrics

---

# Why Evaluation Matters and Classification Metrics

## Key Concepts

### 1. Why Evaluation Matters in Neural Networks

#### High accuracy does not mean a reliable model
- A model may **memorise** the training data, use **spurious correlations**, or score well on a benchmark and fail in the real world.
- Example: an image classifier may rely on **background cues** instead of the actual object.
- Networks have very **high capacity**. They can fit complex patterns and even **noise**. Deep networks can be trained to fit **completely random labels**, so strong training performance can mislead.

#### Same accuracy, different behaviour
- Two models can have the **same accuracy** but very different **confidence**: one cautious, one extremely confident even when wrong.
- In healthcare or finance, the **confidence** is as important as the prediction.

#### Hidden failure modes
| Failure | What it looks like |
|---|---|
| Overconfidence | confident on wrong predictions |
| Distribution shift | poor results on slightly different data |
| Fragility | tiny, imperceptible input changes flip the answer |
| Imbalanced data | looks good by always predicting the **majority class** |

- These rarely show up in a **single aggregate metric**, so we look at performance, generalisation, confidence and robustness **together**.

#### Practical points from the live class
- Good performance means four things: **predictive performance**, **generalisation behaviour** (train, validation and test close together), **confidence and calibration**, and **robustness and uncertainty**.
- ★ **Confidence example:** a binary classifier can classify correctly at a 0.5 cut-off while most probabilities sit in the **0.4-0.7 middle zone**. Accuracy looks fine, yet the model is **not confident**. Ideally probabilities sit **near 0 or 1**.
- Likely causes of low confidence: data that is **not well separated**, or a model that has **not learned enough** (train longer, or add depth if it is too simple). You have to dig into it case by case.
- **Robustness example:** changing a house's room count from 2 to 2.1 should not change the predicted price ten times over.

---

### 2. Evaluation Metrics: A Quick Refresher

#### The confusion matrix
- The most detailed summary of a classifier. **Accuracy, precision, recall and F1 are just different ways of summarising it.**
- Running example: **fraud detection**. Positive = fraud, negative = not fraud. Fraud is usually **under 4-5%** of the data.

|  | Predicted fraud | Predicted not fraud |
|---|---|---|
| **Actual fraud** | TP = 60 | FN = 20 |
| **Actual not fraud** | FP = 40 | TN = 880 |

#### Metrics from this table (1000 predictions)
| Metric | Question it answers | Calculation |
|---|---|---|
| **Accuracy** | how often is the model right overall? | (60 + 880) / 1000 = **94%** |
| **Precision** | when it says "fraud", how often is it right? | 60 / (60 + 40) = **60%** |
| **Recall** | of all real fraud, how much did it catch? | 60 / (60 + 20) = **75%** |
| **F1** | one number balancing precision and recall | harmonic mean of the two |

- Accuracy treats all errors equally and hides **what kind** of mistakes happen.
- **High precision** = few false alarms (matters when false positives are costly, e.g. **spam filtering**). **High recall** = few misses (matters when a miss is costly, e.g. **medical diagnosis**).
- ★ Precision and recall **trade off**: a more sensitive model catches more positives (recall up) but raises more false alarms (precision down).
- **F1** = 2 × precision × recall / (precision + recall). Useful with **imbalanced classes** when both error types matter. It still hides the underlying trade-off.
- ★ In neural networks these metrics **depend on the decision threshold** applied to the predicted probability. The same model gives different confusion matrices at different thresholds, so metrics reflect **the model plus your evaluation choices**.

#### Practical points from the live class
**How to remember TP / FP / FN / TN** (rows = actual, columns = prediction):
- The **second word** (positive / negative) is **what the model said**.
- The **first word** (true / false) says **whether the model was right**.
- ★ You do not need to memorise formulas. **Draw the 2×2 matrix** (even in an interview) and read each metric off it: precision looks at the **predicted-positive column**, recall looks at the **actual-positive row**.

**Why the harmonic mean for F1:** if both values are high the result is high, but if **one is low it drags the result down**. So you cannot hide a poor recall behind a great precision.
- **F-beta** scores weight the two differently (e.g. make recall twice as important as precision). F1 is the equal-weight case and is usually enough.
