---
title: "Lesson 1: Decision Trees"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 4: Decision Trees</span> → Lesson 1: Decision Trees

---

# Decision Trees

## Key Concepts

### 1. The Intuition of Decision Trees

#### Where decision trees fit
```mermaid
flowchart TD
    A["Machine learning"] --> B["Supervised<br/>X and labels Y"]
    A --> C["Unsupervised<br/>only X"]
    B --> B1["Classification<br/>Y is a category<br/>(decision trees start here)"]
    B --> B2["Regression<br/>Y is a number"]
    C --> C1["Clustering"]
    C --> C2["Association rules"]
```

- Classification = putting items into **predefined bins** (apple, orange, banana). The bins are the **class labels**.
- Examples: spam / not spam for an email, default / no default for a loan application.
- A trained model predicts the label for new data where only `X` is known.

#### A tree is how humans already decide
- **Laptop example:** of 400–500 laptops, you filter by your most important criterion first, then the next, and so on.

```mermaid
flowchart TD
    A["Processor = i7 ?"] -->|"no"| X["ignore these"]
    A -->|"yes"| B["RAM = 64 GB ?"]
    B -->|"no"| Y["ignore these"]
    B -->|"yes"| C["Disk = 1 TB SSD ?"]
    C -->|"no"| Z["ignore these"]
    C -->|"yes"| D["Shortlisted laptop"]
```

- **Loan example:** a human clerk checking the application can be replaced by a tree.

```mermaid
flowchart TD
    A["Salaried ?"] -->|"yes"| B["Last year's ITR > 10 lakh ?"]
    A -->|"no"| C["Last year's ITR > 20 lakh ?"]
    B -->|"yes"| B1["Approve"]
    B -->|"no"| B2["Reject"]
    C -->|"yes"| C1["Approve"]
    C -->|"no"| C2["Reject"]
```

- ★ A decision tree learns this **hierarchy of questions from the data** and answers them in order. The path followed gives the prediction.

#### Anatomy of a tree
```mermaid
flowchart TD
    R["Root node<br/>first decision, head of the tree"] -->|"branch = attribute value"| I["Internal node<br/>another decision point"]
    R -->|"branch"| L1["Leaf node<br/>class label"]
    I -->|"branch"| L2["Leaf node<br/>class label"]
    I -->|"branch"| L3["Leaf node<br/>class label"]
```

| Part | What it is |
|---|---|
| **Root node** | the top decision point (attribute + condition) |
| **Internal / decision node** | any other non-leaf node — also an attribute + condition |
| **Branch / edge** | one attribute value (or range) leading to the next node |
| **Leaf node** | the end of a path — holds the **class label** (approve, reject, a laptop) |

#### Why decision trees are popular
- ★ **White box model** — easy to interpret. Trace the path from root to leaf and you can explain *exactly* why a loan was approved (salaried = yes → ITR > 10 lakh = yes → approve). This is transparent to users and stakeholders.
- **Easy to set up** — needs less data preprocessing than most other classifiers.

#### Induction vs deduction
| | Tree **induction** | Tree **deduction** |
|---|---|---|
| What | **building** the tree from labelled training data | **using** the finished tree to predict for new data |
| Phase | training | prediction / testing |

#### Worked example: tax evasion prediction
- Training data: one row per person, with attributes and a binary class label (`Cheat` = yes / no).

| Attribute | Type | Values |
|---|---|---|
| Refund | categorical | yes, no |
| Marital status | categorical | single, married, divorced |
| Taxable income | continuous | any number |
| **Class label** | categorical | yes, no |

- **Induction idea:** pick an attribute, split the samples so the child nodes are **pure** (only one class). Why a particular attribute is chosen comes in topic 3.

```mermaid
flowchart TD
    A["Refund ?"] -->|"yes"| B["Leaf: No"]
    A -->|"no"| C["Marital status ?"]
    C -->|"married"| D["Leaf: No"]
    C -->|"single or divorced"| E["Taxable income<br/>(below 80K / above 80K) ?"]
```

- Refund = yes always ended in class `No`, so it becomes a leaf. Refund = no still had both classes, so it is split again on the next-best attribute (marital status, then taxable income).
- **Deduction:** a test sample with Refund = no, Marital status = married → start at the root, follow *no*, then *married* → reach the leaf → predict **No**.

---

### 2. The Art of the Split: Handling Different Attributes

#### Greedy strategy
- ★ At each step the algorithm picks the split that is **best right now**, without looking ahead, and **never backtracks**.
    - It optimises **locally** at every node.
    - If an earlier choice turns out poor later, the tree is not changed.
    - So a decision tree **does not guarantee the global optimum**.

```mermaid
flowchart TD
    A["Root: best attribute right now = A"] --> B["Child 1: best here = C"]
    A --> C["Child 2: best here = B"]
```

#### Three questions in tree induction
| # | Question | Covered in |
|---|---|---|
| 1 | **Which attribute** should I split on? | topic 3 (impurity measures) |
| 2 | **How** do I split it? | this topic |
| 3 | **When** do I stop? | topic 4 |

#### How to split depends on the attribute type
- Four attribute types from preprocessing (nominal, ordinal, interval, ratio), grouped here into three: **nominal**, **ordinal**, **continuous** (interval + ratio).

```mermaid
flowchart TD
    A["Attribute type"] --> N["Nominal<br/>names only (car type, colour)"]
    A --> O["Ordinal<br/>ordered (small, medium, large)"]
    A --> C["Continuous<br/>infinite values (income, age)"]
    N --> N1["Multi-way split"]
    N --> N2["Binary split"]
    O --> O1["Multi-way split"]
    O --> O2["Binary split<br/>(order must be kept)"]
    C --> C1["Discretisation<br/>(bins, multi-way)"]
    C --> C2["Binary split<br/>(threshold)"]
```

#### Nominal attributes (e.g. car type: family / sports / luxury)
- Only `=` and `≠` make sense between values.

| Split | How | Pros | Cons |
|---|---|---|---|
| **Multi-way** | one branch per distinct value (3 values → 3 children) | simple and intuitive | children may get **very few records**, which hurts the model |
| **Binary** | divide the values into **two non-overlapping subsets** (e.g. {family, luxury} vs {sports}) | only 2 children | finding the best grouping is hard: `2^(k−1) − 1` possible groupings for `k` values |

- Added note: for 3 values that is only 3 groupings; it becomes huge as `k` grows (10 values → 511).

#### Ordinal attributes (e.g. small / medium / large)
- Multi-way and binary both work, but ★ **order must be preserved** when values are grouped.
    - ✓ {small, medium} vs {large}, or {small} vs {medium, large}
    - ✗ {small, large} vs {medium} — order is broken, so it has no logical meaning

#### Continuous attributes (e.g. taxable income, age, temperature)
- Infinite possible values, so there are two strategies:

| Strategy | Example |
|---|---|
| **Discretisation** (multi-way) | age into bins of 25: 1–25, 26–50, 51–75, 76–100. Income into: < 10K, 10K–25K, 25K–50K, 50K–80K, > 80K |
| **Binary decision** | taxable income > 80K? → yes / no |

- Choose binary or multi-way depending on the use case.

---

### 3. Finding the Best Split: Impurity Measures

#### Goal: pure (homogeneous) child nodes
- A **pure / homogeneous** node has tuples of only **one** class (or almost all of one class). A node with a 5 : 5 mix is **impure**.
- Why purity matters: at a pure node you can predict with confidence. A 9 : 1 node → predict the majority class with ~90% confidence. A 5 : 5 node → no clear prediction, so **split it further**.

```mermaid
flowchart TD
    P["Parent: mixed classes"] -->|"split on A"| C1["Child 1: all C0<br/>pure, predict C0, stop"]
    P --> C2["Child 2: mix of C0 and C1<br/>impure, split again"]
    C2 --> G1["all C0, stop"]
    C2 --> G2["all C1, stop"]
```

- An **impurity measure** takes the class distribution of a node and returns **one number**: **0 for a pure node, maximum for the most mixed node**.

```mermaid
flowchart LR
    A["Impurity measures"] --> B["Entropy<br/>ID3, C4.5"]
    A --> C["Gini index<br/>CART, scikit-learn default"]
    A --> D["Misclassification error<br/>rarely used"]
```

#### 1. Entropy
- From information theory: the amount of **uncertainty / chaos** in a node. High entropy = mixed = impure. Low entropy = mostly one class.
- `p_i` = proportion of tuples in the node that belong to class `i`.

```
Entropy(t) = − Σ p_i · log₂(p_i)
```

- Example: a node with 3 of class A and 7 of class B → `p_A = 0.3`, `p_B = 0.7` → entropy = **0.88**.

#### Information gain (what the tree actually uses)
- ★ Entropy alone isn't used to pick an attribute. The tree uses **information gain**:

```
Information gain = Entropy(parent) − weighted average of Entropy(children)
```

- **Weighted** because a child holding 8 samples should count for more than one holding 2.
- ★ Compute the information gain for **every** attribute and split on the one with the **highest** gain.

#### 2. Gini index
- The probability of **misclassifying a randomly chosen element** if it were labelled at random using the node's class distribution.

```
Gini(t) = 1 − Σ p_j²
```

- Pure node = 0. For two classes the maximum is 0.5.

#### Gini split (what the tree actually uses)
```
Gini split = Σ (n_child / n_parent) · Gini(child)       (weighted average of the children's Gini)
```

- The parent's Gini isn't needed for this. ★ Compute it for every attribute and choose the **lowest** Gini split (the largest drop from the parent).
- **Added note:** the lecturer said "higher value, choose that attribute". That is the wrong way round. Lower Gini = purer children = better split. (Information gain is the one where *higher* is better.)

#### 3. Misclassification error
```
Error(t) = 1 − max(p_i)
```

- The error you'd make by predicting the largest class in the node. Simple, but **rarely used** in practice.

#### Worked comparison: three candidate child nodes (two classes C1, C2)
| Child | C1 : C2 | Entropy | Gini | Misclassification error |
|---|---|---|---|---|
| **A** | 0 : 6 | **0** | **0** | **0** |
| **B** | 1 : 5 | 0.65 | 0.278 | 0.167 |
| **C** | 2 : 4 | 0.92 | 0.444 | 0.333 |

- All three measures agree: A (pure) < B < C. So splitting on the attribute that gives child A is the best choice; the attribute giving child C is a poor split.

#### Worked example: Gini split
- Parent: 6 of C1, 6 of C2 → Gini = `1 − 0.5² − 0.5² = 0.5` (maximally impure, must split).
- Split into Node 1 (7 tuples: 5 C1, 2 C2) and Node 2 (5 tuples: 1 C1, 4 C2):
    - Gini(Node 1) = `1 − (5/7)² − (2/7)² = 0.408`
    - Gini(Node 2) = `1 − (1/5)² − (4/5)² = 0.32`
    - Gini split = `(7/12)(0.408) + (5/12)(0.32) = 0.371`
- **Added note:** the transcript quotes 0.27 for Node 1 and a Gini split of 0.295, which don't follow from the formula with these counts. The values above are recomputed. The slide's class counts weren't readable, so check them against the slide.

#### Comparing the three (binary classification)
- Plot impurity against `p` = proportion of the positive class:

| `p` | Entropy | Gini | Misclassification |
|---|---|---|---|
| 0 or 1 (pure) | 0 | 0 | 0 |
| 0.5 (most mixed) | **1** (maximum) | **0.5** (maximum) | **0.5** (maximum) |

- All three are 0 at the pure ends and peak at 50 : 50. Entropy ranges 0 → 1; Gini and misclassification error range 0 → 0.5.

---

### 4. From Induction to Application: Stopping, Overfitting, and Advantages

#### The ID3 algorithm (a basic decision tree algorithm)
- ID3 is one implementation of the decision-tree idea; there are other variants (C4.5, CART).
- **Top-down, greedy, recursive** — the full dataset is at the root.

```mermaid
flowchart TD
    A["Start at a node with its training samples"] --> B["Pick the best attribute<br/>(highest information gain<br/>or lowest Gini split)"]
    B --> C["Assign it as the node's decision attribute"]
    C --> D["Create a child for each value / group<br/>and sort the samples into children"]
    D --> E{"Stopping<br/>condition met ?"}
    E -->|"no (child is impure)"| A
    E -->|"yes"| F["Make it a leaf"]
```

- Greedy and no backtracking, as in topic 2.

#### When to stop: three stopping conditions
```mermaid
flowchart TD
    A["Stop splitting a node when"] --> B["1. Pure node<br/>all records are one class, impurity = 0"]
    A --> C["2. No useful split left<br/>no attribute gives a significant<br/>impurity reduction, or records are<br/>indistinguishable"]
    A --> D["3. Early termination = pre-pruning<br/>stop on purpose using a threshold"]
    D --> D1["Minimum samples to split"]
    D --> D2["Maximum tree depth"]
    D --> D3["Minimum improvement in impurity"]
```

| Pre-pruning rule | Why |
|---|---|
| **Minimum samples to split** | a node with, say, 2 samples may hold a **noisy** record. Splitting it into two "pure" leaves would classify new data from that one noisy sample |
| **Maximum tree depth** | a deeper tree means more comparisons per prediction (depth 5 → at most 5 checks; depth 500 → 500, which is costly) |
| **Minimum improvement in impurity** | if a split reduces impurity (information gain) by very little, it isn't worth taking. A smaller, generalised tree beats an over-grown one |

- ★ Rather than a perfectly-fitting tree, prefer a **generalised** tree.

#### Underfitting and overfitting in decision trees
- **Model complexity** of a tree is controlled mainly by its **depth** (and by minimum samples / minimum gain).
- Train error = trained and tested on the training set. Test error = trained on training set, tested on a separate test set.

```mermaid
flowchart LR
    A["Depth ≈ 1<br/>UNDERFITTING<br/>high train error, high test error<br/>too simple, high bias"] --> B["Moderate depth<br/>SWEET SPOT<br/>generalises"]
    B --> C["Unbounded depth<br/>OVERFITTING<br/>very low train error, high test error<br/>learns noise, high variance"]
```

| | Underfitting | Overfitting |
|---|---|---|
| Tree | too shallow / too simple | too deep, leaves with a single record |
| Train error | high | very low |
| Test error | high | high |
| Bias / variance | high bias | high variance (low bias) |
| Cause | model too simple for the data | model has over-learned noise, anomalies, outliers |

- ★ **High variance** = change the dataset slightly and the error jumps around.
- **Student analogy:** a student memorises the exact practice exam, then fails the real exam when the questions change slightly. Memorising is not learning.
- A leaf with a **single** noisy record causes misclassification on new data. ★ To stay near the sweet spot, limit the depth, require a minimum number of samples to split, or require a minimum impurity improvement. These are all forms of pre-pruning.

#### Advantages of decision trees
| Advantage | Why |
|---|---|
| **Cheap to build** | relatively inexpensive compared with other algorithms |
| **Very fast prediction** | just walk one root-to-leaf path |
| **Easy to interpret** | the path explains the decision (white box) |
| **Competitive accuracy** | comparable to other classification algorithms |

- **Homework from the video:** write the time complexity of building a decision tree.
