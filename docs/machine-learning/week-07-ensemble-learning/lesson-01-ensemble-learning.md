---
title: "Lesson 1: Ensemble Learning"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 7: Ensemble Learning</span> → Lesson 1: Ensemble Learning

---

# Ensemble Learning

## Key Concepts

### 1. Foundations of Ensemble Learning: The Power of Many

#### The idea: ask several doctors
- You have chest pain. Doctor 1 says *open-heart surgery*. You are not sure, so you see Doctor 2 (*looks gastric*) and Doctor 3 (*gastric*). You decide from the **combined** opinions.
- A single model, however complex, is like **one doctor**: it has its own weaknesses and blind spots, and trusting one "magical" model is risky.
- **Ensemble learning** = build **many models** (M1, M2, M3, …) and **combine** their results into one final prediction. This is the **wisdom of the crowd**.
- Parliament is another example: citizens do not decide each bill, ~550 representatives do, and the bill passes by **majority vote**.

#### How an ensemble works

```mermaid
flowchart TD
    A["Training data"] --> B["Train many classifiers<br/>C1, C2, C3, ... Ck"]
    B --> C["Unseen test sample goes<br/>to every classifier"]
    C --> D["Each one makes a prediction"]
    D --> E["Combine the predictions"]
    E --> F["Final ensemble prediction"]
```

#### Three questions every ensemble must answer
| # | Question | Examples |
|---|---|---|
| 1 | **Which algorithm** builds the classifiers? Same for all or different? | decision tree, kNN, rule-based, SVM |
| 2 | **What architecture**? How are the classifiers arranged? | **parallel** (independent) or **sequential** (a chain) |
| 3 | **How are results combined**? | majority voting, averaging, weighted average |

#### Why combine models? (the rationale)
- **Statistical reason**: models with **similar training performance** can **generalise very differently**. Averaging many of them **smooths out errors** and lowers the risk of picking the one model that does badly on new data.
- **Computational reason**: finding the single best algorithm for a dataset needs an exhaustive search (and can get stuck). Training several and combining them avoids that.
- **Representational reason**: mentioned in the lecture, but not developed.

#### Bias and variance (the error picture)
- **Model complexity** example with a decision tree: depth 1 (a **stump**) is very simple; unlimited depth is very complex.

| Region | Train error | Test error | Meaning |
|---|---|---|---|
| **Underfitting** (too simple) | high | high | **high bias**: model does not match the data |
| **Sweet spot** | some | some | the target |
| **Overfitting** (too complex) | very low | high | **high variance**: learned noise and outliers, so a small change in data changes results a lot |

- Total error = **bias error + variance error + irreducible error** (irreducible comes from poor-quality data and is not the focus).
- ★ Two ensemble strategies:
    - **Bagging** (bootstrap aggregation) → attacks **variance** (overfitting) and pushes the model into the sweet spot.
    - **Boosting** → attacks **bias**: combines **weak** classifiers into a strong, complex one.

---

### 2. Bagging and the Need for Random Forests

#### The problem: deep trees overfit
- A deep, unpruned decision tree learns the training data **perfectly**, including **random noise**. It then performs badly on unseen data and depends too much on the exact training set.
- Bagging-based algorithms force the model back into the **sweet spot** between underfitting and overfitting.

#### Bagging = bootstrapping + aggregation

```mermaid
flowchart TD
    A["Original data D<br/>(n samples, d features)"] --> B["Bootstrapping: create K bags<br/>random sampling WITH replacement"]
    B --> C1["Bag 1 → Classifier 1"]
    B --> C2["Bag 2 → Classifier 2"]
    B --> C3["Bag K → Classifier K"]
    C1 --> D["Aggregation"]
    C2 --> D
    C3 --> D
    D --> E["Final prediction"]
```

- **Bootstrapping**: make many **bags** (training subsets) by **random sampling with replacement**, then train **one independent classifier per bag** (the *base learners* / *base estimators*).
- **Aggregation**: pass the test sample to **all** the classifiers and combine:
    - **classification** → **majority voting** (3 trees say 1, 1, 0 → predict 1)
    - **regression** → **averaging** (petrol price predictions 100, 101, 102 → predict 101)
- ★ Why it reduces overfitting: **no single model sees the complete dataset**, so none can memorise all of it.

> **Added note:** the lecture says each bag is smaller than n. In the standard bootstrap each bag is usually the **same size n**, drawn with replacement, so about 63% of distinct records appear in a bag and the rest repeat. Either way, no bag contains the complete original data.

#### Bagged decision trees (Bagged DT)
| | Bagged decision trees |
|---|---|
| Which algorithm | decision trees, **unpruned** (unlimited height) |
| Architecture | **parallel**: bags and trees are independent, so bag creation and training can run in parallel |
| Combine | majority voting (or averaging for regression) |

- **Why trees are used as base learners**: fast to build and highly explainable, **but** unstable (a small data change gives a different tree) and high variance. Bagging fixes the instability.
- **Benefits**: higher accuracy, better generalisation, less overfitting, more robust than a single tree.

#### Robustness and adversarial attack
- A single tree is **fragile**: change one input value slightly (e.g. `1,1,1` to `1,1,0`) and the predicted class can flip. Forcing a wrong prediction with a tiny change is an **adversarial attack** (evasion) and shows **poor robustness**.
- Bagged trees are **more robust**, but **not perfectly so**.

#### The remaining weakness: correlated trees
- Trees are built **greedily** (pick the feature with the highest information gain first), and every tree sees **all the features**.
- Bags are all subsets of the same data, so they look alike → the same top feature wins at the root every time → the **trees come out very similar (correlated)**.
- Similar trees make **weak aggregation**: averaging copies of the same mistake does not help much.
- ★ Fix: force the trees to be **different** → **random forest**.

---

### 3. Random Forest: An Ensemble of Diverse Trees

#### Idea
- Proposed by **Breiman in 2001**; one of the most popular ML classifiers: fast, robust and (somewhat) explainable.
- It is a **bagging algorithm** with one extra step: **random feature selection**. Bagging samples the **rows**; random forest also samples the **columns**.

```mermaid
flowchart TD
    A["Original data<br/>n samples, d features"] --> B["Bag 1: sample rows<br/>AND a subset of d1 features"]
    A --> C["Bag 2: different rows,<br/>different feature subset"]
    A --> D["Bag K: ..."]
    B --> B1["Decision tree 1"]
    C --> C1["Decision tree 2"]
    D --> D1["Decision tree K"]
    B1 --> E["Majority voting"]
    C1 --> E
    D1 --> E
    E --> F["Final prediction"]
```

- Each tree gets the **same number** of features (d1 = d2 = d3 …), but **different** ones (tree 1 gets A,B,C; tree 2 gets A,B,D; …).
- ★ **Why this works**: if feature D is missing from a tree's subset, the tree **cannot use it**, even if D has the highest information gain. It must build with what it has → the trees end up **different** → **less correlated** → the ensemble is stronger.

> **Added note:** in standard random forest (and in scikit-learn) the **feature subset is drawn afresh at every split** of a tree, **without replacement**, rather than once per tree. The goal is the same: stop one dominant feature from controlling every tree.

#### Defaults (scikit-learn)
- **100 trees**, height **unrestricted**, bootstrap sampling of records, random feature subset, majority voting.

#### Decision tree vs bagged DT vs random forest
| | Decision tree | Bagged decision trees | Random forest |
|---|---|---|---|
| Data sampling (rows) | none, all data | bootstrap | bootstrap |
| Features per tree | all | **all** | **random subset** |
| Tree similarity | n/a | **highly correlated** | **less correlated** |
| Robustness / variance | weak | better | **best of the three** |
| Parallelisable | n/a | yes | yes |

#### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| highly generalisable | **memory heavy**: 100 trees must all be stored |
| handles **high-dimensional** data | can be **slow at prediction** (many trees to query), though training parallelises |
| robust to **outliers and noise** | moves towards a **black box** |
| copes with **irrelevant features** (random feature selection) | |
| easily **parallelised**, so very fast to train | |

- **Interpretability slides**: one decision tree is highly interpretable → bagged trees less → random forest even less (you would have to trace 100 trees).

---

### 4. Boosting and AdaBoost: A Sequential Approach to Learning

#### Boosting vs bagging: different philosophies
- **Bagging**: use complex models (deep trees) that overfit, and **reduce variance** by averaging many independent ones.
- **Boosting**: start from a **weak classifier** (a very simple one) on **complex data**, and combine many of them into a **strong, complex** classifier. It **reduces bias** (underfitting).
- **Weak learner example**: a decision tree of **depth 1**, called a **decision stump**. It can only draw a line **parallel to one axis**, so alone it makes many errors.

#### Analogy: going to better and better specialists
- General doctor: slightly reduces the pain → heart specialist: reduces it more → super-specialist: reduces it more again. You **combine** their advice with **weights**. Each doctor deals with what the earlier one did not fix.

#### The three ensemble questions for AdaBoost
| Question | Bagging / random forest | AdaBoost |
|---|---|---|
| Algorithm | decision trees (full height) | decision **stumps** (height 1) |
| Architecture | **parallel** | **sequential** (a chain) |
| Combine | **majority voting** (equal votes) | **weighted** combination |

#### How AdaBoost works

```mermaid
flowchart TD
    A["Step 1: all training samples<br/>get EQUAL weight"] --> B["Train weak model M1"]
    B --> C["Raise the weight of samples M1 got WRONG<br/>Lower the weight of samples it got right"]
    C --> D["Train M2 on the re-weighted data<br/>(focuses on the earlier mistakes)"]
    D --> E["Update weights again"]
    E --> F["Train M3, M4, ... in sequence"]
    F --> G["Final model = weighted combination of M1, M2, M3, ..."]
```

- **Level 1: sample weights.** The bags are created from **weights**; samples that were misclassified get a higher chance of being seen next time.
- **Level 2: model weights.** In the final answer, a model with **less error gets a higher weight**; one with more error gets less.
- Worked picture from the lecture: one stump alone mislabels 3 points. Stump 2 fixes some of these, and stump 3 fixes others. **Combining the three axis-parallel lines gives a complex, non-axis-parallel boundary** that a single stump could never draw.
- AdaBoost was proposed in **1997**. Other well-known boosting algorithms: **gradient boosting, XGBoost, LightGBM**.
- Homework from the lecture: check in scikit-learn how many trees AdaBoost uses by default.

#### Bagging vs boosting
| | Bagging (e.g. random forest) | Boosting (e.g. AdaBoost) |
|---|---|---|
| Main aim | reduce **overfitting** (**variance**) | reduce **underfitting** (**bias**) |
| Base learner | full-height decision trees | weak learners: **stumps** (height 1) |
| Training | **independent, parallel** | **sequential**; each model fixes the previous model's mistakes |
| Data | random bags (equal importance) | samples **re-weighted** towards past mistakes |
| Combine | **equal** majority vote / average | **weighted** by model performance |
| Parallelisable | **highly** | **not really** (each step needs the last) |

#### Big picture

```mermaid
flowchart TD
    A["Ensemble learning<br/>combine many models"] --> B["Bagging<br/>parallel, reduces variance"]
    A --> C["Boosting<br/>sequential, reduces bias"]
    B --> B1["Bagged decision trees"]
    B --> B2["Random forest<br/>(+ random features)"]
    C --> C1["AdaBoost<br/>(stumps)"]
    C --> C2["Gradient boosting, XGBoost, LightGBM"]
```
