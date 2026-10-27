---
title: "Lesson 1: Classification Fundamentals and Model Evaluation"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 3: Introduction to Classification</span> → Lesson 1: Classification Fundamentals and Model Evaluation

---

# Classification Fundamentals and Model Evaluation

## Key Concepts

### 1. Foundations of Machine Learning and Supervised Learning

#### What machine learning is
- Traditional approach: a human spells out the rules ("four legs, pointy ears, whiskers,
  meows → cat").
- Machine learning: show the model thousands of labelled examples and let it **find the
  rules/patterns itself**, without being explicitly programmed with them.

```mermaid
flowchart LR
    A["Problem statement<br/>(cat or dog?)"] --> B["Collect data"]
    B --> C["Data preprocessing"]
    C --> D["Choose algorithm<br/>(decision tree, random forest,<br/>Naive Bayes, SVM, rule-based)"]
    D --> E["Train the model"]
    E --> F["Evaluate on new data"]
    F --> G["Deploy"]
```

#### Three types of machine learning
```mermaid
flowchart TD
    A["Machine learning"] --> B["Supervised<br/>learn with a teacher (labels) → prediction"]
    A --> C["Unsupervised<br/>no labels → find patterns / structure"]
    A --> D["Reinforcement<br/>trial and error with rewards / penalties<br/>(not covered in this course)"]
    B --> B1["Classification<br/>discrete labels"]
    B --> B2["Regression<br/>continuous values"]
    C --> C1["Clustering"]
    C --> C2["Association rule mining"]
```

#### Supervised vs unsupervised learning
| | Supervised | Unsupervised |
|---|---|---|
| Data given | `X` **and** class labels `Y` (labelled) | only `X` (unlabelled) |
| Goal | predict the label / outcome for new `X` | discover hidden patterns, structure, distribution |
| Algorithms | classification, regression | clustering, association rule mining |
| Analogy | student learning with a teacher | sorting a box of fruit by colour/size on your own |

- ★ In supervised learning the **label column `Y` is the "supervisor" / answer key**. The
  goal is to learn a function `F` so that `F(X) ≈ Y`, then use `F` on unseen data.
- Unsupervised example: from purchase data you notice customer 101 buys only groceries,
  102 only tech, 103 baby items → grocery shopper / tech shopper / new parent. No
  prediction, just a pattern.

#### Classification vs regression
| | Classification | Regression |
|---|---|---|
| Predicts | a **discrete** class label (finite, predefined) | a **continuous** numerical value |
| Typical number of values of `Y` | small — usually 2 to 10 | infinite |
| Examples | spam / not spam, malware / benign, tumour malignant / benign, sentiment positive / negative / neutral, cat / dog / bird | petrol price, gold price, stock price, salary from age, stopping distance from speed |

- **Binary classification** — 2 classes. **Multi-class** — 3 or more.
- Classification = find a boundary (a line, plane, or curve) that separates the classes;
  a new point is labelled by which side of the boundary it falls on.

---

### 2. Core Principles of Classification

#### Formal definition
- Start with **training data**: records of `(X, Y)`.
    - `X` = the **attribute set** (features `X1, X2, X3, …`) — the model's input.
    - `Y` = the **class label** — a predefined category the record belongs to.
- Task: learn a function/model `F` that maps `X` → `Y`, as accurately as possible.
- Example — will a customer **stay or unsubscribe**? Attributes: age, billing amount,
  months on platform, number of support calls.

#### Class labels must be exhaustive and exclusive
- **Exhaustive** — every record in the training data has a class label (every outcome
  fits one of the classes).
- **Exclusive** — an object belongs to **only one** class; two records with identical
  attribute values cannot have different labels.

#### Real-world classification examples
| Problem | Classes | Example attributes |
|---|---|---|
| Spam detection | spam / not spam | words in the email, sender ID, has attachment |
| Tumour detection | malignant / benign | tumour size, shape, cell texture, boundary regularity |
| Malware detection | malware / benign | file attributes |

#### Two-step process: training then testing
```mermaid
flowchart TD
    A["Labelled data (X, Y)"] --> B["Split into two disjoint sets"]
    B --> C["Training data"]
    B --> D["Test data"]
    C --> E["Learning algorithm<br/>(decision tree, rule-based, ...)"]
    E --> F["Model F"]
    F --> G["Feed only X from test data"]
    D --> G
    G --> H["Predicted Y"]
    H --> I["Compare with true Y"]
    I --> J{"Performance<br/>good enough?"}
    J -->|"yes"| K["Deploy: inference on new X"]
    J -->|"no"| L["Improve the model"]
    L --> E
```

- **Training** builds `F` from the training set. The model can be a rule, e.g. *if age = 60
  and has loan = true → class high*.
- **Testing** estimates how well `F` does on data it has **never seen**.
- The split is conceptual — it's done by random sampling without replacement, not "top
  rows = train, bottom rows = test".
- ★ **Test data must be independent of training data.** Testing on data the model has
  already seen is cheating — like asking an exam question straight off a lecture slide.
  A fair exam applies what was learned to something new.
- During testing the true labels are hidden from the model; they're only used afterwards
  to check the predictions.
- Using the model on new real-world data is called **inference** (deduction).

---

### 3. Evaluating Model Performance

#### Train/test split ratio
- Common split is **70 / 30** (train / test); 80/20, 90/10, 60/40 also appear. ★ There is
  no hard rule.

#### Accuracy by counting (classification)
```mermaid
flowchart TD
    A["For each test tuple"] --> B["Predict Y' = F(X)"]
    B --> C{"Y' = Y ?"}
    C -->|"yes"| D["Correct prediction counter + 1"]
    C -->|"no"| E["Incorrect prediction counter + 1"]
```
- With 1000 tuples split 90/10 → 900 train, 100 test → loop runs 100 times. Correct = 100
  means perfect; 50 / 50 means right half the time.

#### Evaluating regression
- A prediction is rarely exactly right, so measure **how far off** it is: `Y' − Y`
  (e.g. predicted petrol price 101 vs actual 100 → error 1).
- Over `n` test samples:
    - **Absolute error** = `Σ |Y' − Y|`
    - **Average absolute error** = `(1/n) Σ |Y' − Y|`
    - **Squared error** = `(1/n) Σ (Y' − Y)²` (the lecturer calls it "sum of square
      error"; with the `1/n` it is really the **mean squared error**)

#### Confusion matrix (binary classification)
- Pick one class as **positive** and the other as **negative** (malware = positive,
  benign = negative).

| | **Predicted positive** | **Predicted negative** |
|---|---|---|
| **Actually positive** | **TP** — malware predicted as malware | **FN** — malware predicted as benign |
| **Actually negative** | **FP** — benign predicted as malware | **TN** — benign predicted as benign |

- TP and TN are correct predictions; FP and FN are errors. ★ These four numbers are the
  fundamental measures — every other classification metric is derived from them.

#### Metrics derived from the confusion matrix
| Metric | Formula | Question it answers | Also called |
|---|---|---|---|
| **Accuracy** | `(TP + TN) / (TP + TN + FP + FN)` | Overall, how many predictions were right? | — |
| **Precision** | `TP / (TP + FP)` | Of everything I **predicted** positive, how much really was? | PPV (positive predictive value) |
| **NPV** | `TN / (TN + FN)` | Of everything I **predicted** negative, how much really was? | negative predictive value |
| **Recall** | `TP / (TP + FN)` | Of all the **actual** positives, how many did I catch? | TPR, sensitivity |
| **True negative rate** | `TN / (TN + FP)` | Of all the **actual** negatives, how many did I identify? | specificity |

- Easy way to remember the direction:
    - **Precision / NPV** — read the matrix by **column** (what the model *predicted*).
    - **Recall / TNR** — read the matrix by **row** (what was *actually* true).
- Multiply accuracy by 100 to get a percentage.

#### Other evaluation criteria (beyond correctness)
```mermaid
flowchart TD
    A["Classification model quality"] --> B["Accuracy"]
    A --> C["Speed"]
    A --> D["Interpretability"]
    A --> E["Scalability"]
    A --> F["Robustness"]
    C --> C1["Training time"]
    C --> C2["Prediction time"]
```

| Criterion | Meaning | Note |
|---|---|---|
| **Speed** | Training time and prediction (classification) time | ★ A 99%-accurate model is useless if it's too slow. An intrusion-detection system on millions of packets can't take an hour per prediction; a long training time may be acceptable, slow prediction usually isn't. Deep networks can take days/months to train. |
| **Interpretability** | Can you understand *why* the model made a prediction? | **White box** = high interpretability (decision process understandable). **Black box** = low (e.g. complex neural networks). Ideally high. |
| **Scalability** | How the model behaves on larger data / higher load | e.g. trained for 100 tuples/min — can it handle far more? |
| **Robustness** | Can the model cope with noise (and missing values) | — |

---

### 4. Underfitting, Overfitting, and Generalisation

#### Train error vs test error
- **Train error** — model trained on the training set *and tested on the same training set*.
- **Test error** — model trained on the training set but tested on the **separate test set**.
- Plot both against **model complexity** (simple → complex):

```mermaid
flowchart LR
    A["Low complexity<br/>UNDERFITTING<br/>high train error, high test error"] --> B["Medium complexity<br/>GOOD FIT<br/>train error ≈ test error, both low"]
    B --> C["High complexity<br/>OVERFITTING<br/>low train error, high test error"]
```

- As complexity rises, train error keeps falling (towards zero). Test error falls at first,
  then starts **rising** again — that turning point is where overfitting begins.

#### Underfitting vs overfitting vs good fit
| | Underfitting | Good fit | Overfitting |
|---|---|---|---|
| Model complexity | too simple for the data | just right | too complex |
| Train error | **high** | low | **very low** (≈ 0) |
| Test error | **high** | low (close to train error) | **high** |
| What's happening | can't learn the pattern in the data | learns the true underlying pattern | memorises training data (rote learning), including noise |
| Result | poor everywhere — not useful | generalises well | looks great in training, **fails in the real world** |

#### Overfitting and noisy points
- Suppose one positive-class point sits among the other class (a noisy sample).
    - **Good boundary** — ignores that noisy point.
    - **Overfit boundary** — twists around it to classify it "correctly", giving a
      poor boundary that does worse on new data.
- Causes: learning noise, outliers, and minute details instead of the true pattern.

#### Generalisation
- ★ **Generalisation** = a model's ability to make accurate predictions on **new, unseen
  samples drawn from the same distribution** as the training data.
- This is the primary goal of supervised learning. A good model:
    - does **not** need zero error — some error is fine;
    - has train error ≈ test error, so deploying it gives about the error you measured;
    - is judged on an **independent test set**.
- Common failure modes to avoid: underfitting (too simple) and overfitting (too complex).
  How to detect/fix them is covered when specific algorithms are introduced (module 4
  onwards).
