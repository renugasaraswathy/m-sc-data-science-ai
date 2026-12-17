---
title: "Lesson 6: Module Summary"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 11: Model Diagnostics and Debugging</span> → Lesson 6: Module Summary

---

# Module Summary

## Key Concepts

### The big picture
> When a network fails, **the answer is inside the model**. Look inside instead of guessing hyperparameters.

```mermaid
flowchart TD
    A["Gradients<br/>vanishing, exploding, dead paths"] --> D["Diagnose"]
    B["Activations<br/>dead ReLU, saturation"] --> D
    C["Parameters<br/>weight drift, norms, frozen layers, BN stats"] --> D
    D --> E["Fix then re-measure"]
```

### Failure modes and their signatures
| Failure | Where you see it | Signature |
|---|---|---|
| Vanishing gradients | gradients | early layers near zero |
| Exploding gradients | gradients | huge, unstable values or spikes |
| Dead gradient path | gradients | exactly zero everywhere |
| Dead ReLUs | activations | fraction of zeros rising above ~60% |
| Saturation (sigmoid/tanh) | activations | values piled at the limits |
| Frozen layer | weight norms | flat line |
| Exploding weights | weight norms | rapid, uneven growth |
| Undertrained layer | weight norms | much slower growth |

### Key insights to carry forward
- ★ **Order:** gradients → activations → parameters. Most problems appear in the first two.
- ★ **Trends over time** matter more than single values.
- **Learning rate is the first thing to debug.**
- Loss curves alone hide silent failures. Use **gradient norms, activation histograms, weight distributions and BN statistics**, and **TensorBoard** to monitor them.
- Workflow: **observe → inspect gradients → inspect activations/parameters → fix → re-measure.**

### What's next
- The next module goes from **diagnosing models** to **designing better experiments**: hyperparameters, architecture choices, automated tuning and **reproducible** experiments.

#### Practical points from the live class
- Most of the debugging happens in the first two steps, so spend your time there.
- The next session is the last demo session, covering hyperparameter tuning and experiment control.
