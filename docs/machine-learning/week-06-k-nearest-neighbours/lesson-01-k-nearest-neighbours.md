---
title: "Lesson 1: k-Nearest Neighbours"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 6: k-Nearest Neighbours</span> → Lesson 1: k-Nearest Neighbours

---

# k-Nearest Neighbours

## Key Concepts

### 1. Lazy Learning and the Intuition of kNN

#### Eager vs lazy learning
- So far (decision trees, rule-based classifiers) the philosophy is the same: from the training data, **build a model up front** (a tree or a set of rules), then use it to predict. This is **eager learning**.
- **Lazy learning** builds **no model**. It stores the training data as it is, and does the work **only when a test sample arrives**.

```mermaid
flowchart TD
    subgraph E["Eager learning"]
        E1["Training data"] --> E2["Build a model<br/>(tree, rules)"] --> E3["Test sample → use the model"]
    end
    subgraph L["Lazy learning"]
        L1["Training data"] --> L2["Just store it"] --> L3["Test sample → compare with<br/>the stored data → predict"]
    end
```

| | Eager learner | Lazy learner |
|---|---|---|
| Examples | decision tree, rule-based classifier, Naive Bayes, SVM | **kNN**, rote learner |
| Model | one single hypothesis built from all the data (a *global* model) | none; **the stored training data is the knowledge** |
| Training time | long, computationally expensive | **almost zero** (just load and store) |
| Prediction time | **very fast** (walk a tree / find a rule) | **slow** (distance to every training record) |
| Data used to predict | the whole generalised model | only the **neighbours** of the test sample |

- ★ Eager learners pay the cost at **training** time; lazy learners pay it at **prediction** time.
- Lazy learners are also called **instance-based learners**. Two kinds: **rote learners** and **nearest-neighbour** algorithms.

#### Rote learner: exact match only
- Memorise the whole training set. For a test record, find a training record that **matches exactly** and copy its class.
- Example (play golf? attributes: temperature, outlook, humidity, windy): test = (cool, sunny, normal, false) matches a training row exactly whose class is *yes* → predict **yes**.
- ★ If there is **no exact match**, a rote learner **fails**: it cannot predict at all.

#### Nearest neighbour: approximate match
- Instead of an exact match, look for the **most similar** records. If 3 of the 4 attributes match, the record is "approximately similar".
- Example: 4 training rows match on 3 of 4 attributes; 3 say *yes*, 1 says *no* → resolve by **majority voting** → predict **yes**.
- Philosophy: **"birds of a feather flock together"**, or *if it walks like a duck, quacks like a duck and looks like a duck, it is probably a duck.* Points that are close in feature space probably share a class.

#### What "k" means
- **k** = how many nearest neighbours are used for the vote. 1-NN uses the single closest record, 5-NN the five closest, and so on.

```mermaid
flowchart LR
    A["Test sample arrives"] --> B["Compute distance to<br/>ALL training samples"]
    B --> C["Pick the k closest"]
    C --> D["Vote on their class labels"]
    D --> E["Predicted class"]
```

---

### 2. The kNN Algorithm

#### The three steps
```mermaid
flowchart TD
    A["Store training data as it is<br/>(minor preprocessing)"] --> B["1. Distance / similarity computation<br/>test sample vs every training sample"]
    B --> C["2. Find the k nearest neighbours<br/>(smallest distances)"]
    C --> D["3. Voting<br/>majority class of those k decides"]
```

- Two design choices are still open: **which distance to use** and **which k** (topic 3).

#### Effect of k on the same data
| k | Result in the lecture's example |
|---|---|
| **1** | the single closest record is negative → predict **negative** |
| **2** | one neighbour is positive, one negative → **tie**; the closer (negative) one gets more weight → **negative** |
| **3** | the majority of the 3 are positive → predict **positive** |

- ★ The **same data can give different predictions for different k**, so k matters.

#### Breaking ties: uniform vs distance weighting
- **Uniform weights** — every neighbour gets an equal vote. With 2 neighbours of different classes there is no way to break the tie.
- **Distance weights** — **closer neighbours get a higher weight**, farther ones a lower weight. This resolves ties and also changes the decision boundary slightly (seen with k = 11).

#### 1-NN: Voronoi cells and the decision boundary
- **Voronoi cell** of a training point `P` = the **area of influence** of `P`: all locations that are closer to `P` than to any other training point. Any test point inside the cell takes `P`'s class (1-NN).
- How to draw it: join two neighbouring training points with a line and draw the **perpendicular bisector** (a perpendicular through the middle); repeat with each neighbour. The enclosed region is the cell.
- **Voronoi tessellation** = all the cells together. The **classification boundary** is made only of the cell edges where the two neighbouring points have **different classes**. Edges between two points of the same class are not part of the boundary.

```mermaid
flowchart TD
    A["Training points"] --> B["Draw a Voronoi cell for each<br/>(perpendicular bisectors)"]
    B --> C["Look at each cell edge"]
    C --> D{"Neighbouring points<br/>have different classes?"}
    D -->|"yes"| E["Edge is part of the<br/>classification boundary"]
    D -->|"no"| F["Not a boundary"]
```

| 1-NN | |
|---|---|
| ✓ Advantage | very easy and fast to compute, and gives a **very complex** boundary |
| ✗ Disadvantage | **very high chance of overfitting**: a single noisy point can cause wrong predictions around it |

- Larger k (e.g. 11) smooths the boundary because many neighbours vote.

---

### 3. Practical Issues: Distance, Scaling, Choosing k, Dimensionality

#### Choosing the distance measure
| Data type | Distance | Meaning |
|---|---|---|
| **Numerical** | **Euclidean** | straight-line ("as the crow flies") distance. In 2-D: `d = √((x₂ − x₁)² + (y₂ − y₁)²)`; add one squared term per extra dimension. 0 = identical, large = very dissimilar |
| **Categorical** | **Hamming** | the **number of attributes in which two records differ** |

#### Scaling problem
- Euclidean distance treats every attribute equally. ★ An attribute with a **large range dominates** the distance and an attribute with a small range is effectively ignored.
- Example: *height* in metres and *income* in the tens of thousands → income decides everything.
- ★ **Fix: scale all attributes to a similar range** before using kNN:

| Method | Formula |
|---|---|
| **Min-max normalisation** | `x' = (x − x_min) / (x_max − x_min)` (range 0 to 1) |
| **Z-score normalisation** | `x' = (x − mean) / standard deviation` |

#### Choosing k: the bias–variance trade-off
```mermaid
flowchart LR
    A["k = 1<br/>low bias, HIGH variance<br/>overfits, unstable boundary"] --> B["Moderate k<br/>(find by trial)"]
    B --> C["k = n (all points)<br/>HIGH bias, low variance<br/>always predicts the majority class"]
```

- k = 1: jagged, unstable boundary that follows noise. k = n: every training point is a neighbour, so every test point gets the **majority class**, whatever it looks like.
- ★ There is **no single metric** that gives the best k. Find it by **trial and error with cross-validation** (e.g. 5-fold): try several values of k and keep the one that gives stable, good results.

#### Curse of dimensionality
- ★ kNN **degrades badly as the number of features grows**. Each distance needs one term per dimension, and the space grows exponentially, so it gets very slow.
- Added note: besides being slower, in high dimensions the data becomes sparse and the nearest and farthest points end up almost equally far, so "nearest" loses its meaning.
- **Fix: reduce the features first** with feature selection / dimensionality reduction (attribute subset selection, forward selection, backward elimination, PCA), then run kNN.

#### Counter-intuitive results
- Euclidean distance looks only at **magnitude** of differences, so two pairs of records that are very different in nature can end up with the **same distance** (the lecture's example: two different pairs both at distance 1.4).

#### Time complexity
- For one test sample, with `n` training points and `d` dimensions:
    - distances to every training point: **O(n · d)**
    - picking the k smallest: **O(n log k)**
    - total: **O(n·d + n log k)**
- So kNN is slow when `n` is large **or** `d` is large.

#### Advantages and limitations
| Advantages | Limitations |
|---|---|
| simple and intuitive | slow prediction (all distances computed at test time) |
| **no training phase** (lazy) | needs feature **scaling** |
| gives very **complex non-linear** boundaries, good for complex data distributions | suffers from the **curse of dimensionality** |
| flexible and can perform very well | **poor interpretability** (unlike rules, you can't point to a rule that fired) |
| | can give counter-intuitive results; k must be tuned |

- ★ **Use kNN when** the data is **low-dimensional** and you want a complex boundary where **interpretability is not the main concern**.

#### Eager vs lazy: the big picture
```mermaid
flowchart TD
    A["Classification models"] --> B["Eager<br/>build the model up front"]
    A --> C["Lazy<br/>compute at prediction time"]
    B --> B1["Decision tree"]
    B --> B2["Rule-based classifier<br/>(very interpretable)"]
    C --> C1["kNN<br/>(complex boundary, poor interpretability)"]
```
