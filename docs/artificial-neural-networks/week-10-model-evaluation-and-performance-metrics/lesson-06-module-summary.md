---
title: "Lesson 6: Module Summary"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 10: Model Evaluation and Performance Metrics</span> → Lesson 6: Module Summary

---

# Module Summary

## Key Concepts

### The big picture
```mermaid
flowchart TD
    A["Evaluating a neural network"] --> B["Accuracy<br/>confusion matrix, precision, recall, F1"]
    A --> C["Learning behaviour<br/>loss surface, flat vs sharp minima,<br/>train vs validation curves"]
    A --> D["Calibration<br/>reliability curve, ECE"]
    A --> E["Robustness<br/>perturbation tests, sensitivity curve"]
    A --> F["Uncertainty<br/>softmax entropy"]
```

### What each dimension measures
| Dimension | Question | Tool |
|---|---|---|
| **Correctness** | how often is it right? | accuracy, precision, recall, F1 |
| **Confidence quality** | does its confidence match reality? | reliability curve, ECE |
| **Stability** | does it survive small input changes? | perturbation test, sensitivity curve |
| **Ambiguity** | how unsure is it? | softmax entropy |

### Key insights to carry forward
- ★ **Accuracy alone is not enough.** It does not show confidence, stability or ambiguity.
- Probabilistic outputs need **careful interpretation, not blind thresholding**. Metrics depend on the threshold.
- Loss surfaces explain training behaviour. **Flat minima generalise better** than sharp ones, and **validation loss** reveals overfitting earlier and more reliably than accuracy.
- **Calibration**: confidence should match correctness. Temperature scaling can fix it without changing accuracy.
- **Robustness** must be tested explicitly. Prefer a **gradual** decline over a sharp collapse.
- **Uncertainty** is a signal, not a guarantee: models can be confidently wrong.
- Trustworthy models do well across **all** these dimensions.

### What's next: diagnosing models
- The next module moves from **evaluating outcomes** to **diagnosing causes**: **gradient flow, activation behaviour, parameter distributions** and systematic **debugging workflows**. The goal is to see why models behave as they do and how to fix them.

#### Practical points from the live class
- Next sessions: gradient flow across layers, vanishing and exploding gradients visualised, dead ReLUs, and **TensorBoard**.
- Sample question papers were promised.
