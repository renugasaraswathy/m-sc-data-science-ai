---
title: "The Simple Story"
---

[Machine Learning](../index.md) → Notes → The Simple Story

---

# The Simple Story

## Key Concepts

### The whole course in one loop
Machine learning is **learning from past examples to handle new ones**, and checking honestly that it works on data it has never seen.

```mermaid
flowchart LR
    A["Get good data"] --> B["Learn from examples"]
    B --> C["Test on unseen data"]
    C --> D["Fix what is wrong"]
    D --> B
```

- The running example: **a bank deciding whether a customer will leave, default, or buy a product**.

---

### 1. What machine learning is
Instead of writing the rules by hand, you show the machine many examples and let it find the rules.

```mermaid
flowchart TD
    A["Machine learning"] --> B["Supervised<br/>examples come with answers"]
    A --> C["Unsupervised<br/>no answers, find groups / patterns"]
    A --> D["Reinforcement<br/>learn from rewards and penalties"]
    B --> B1["Classification: pick a category"]
    B --> B2["Regression: predict a number"]
    C --> C1["Clustering"]
    C --> C2["Association rules"]
```

- **Supervised**: every training example has a **label** (the answer key). *Will this customer churn? yes/no* is classification. *What will this house cost?* is regression.
- **Unsupervised**: no labels. You group customers by behaviour, or find items bought together.
- The **ML lifecycle**: define the problem → collect data → clean it → create features → train several models → evaluate → deploy → monitor and retrain.
- Data is split into **train** (learn), **validation** (tune) and **test** (final honest check).

Go deeper: [Week 1, Machine Learning Paradigms and Workflow](../week-01-introduction-to-machine-learning/lesson-01-machine-learning-paradigms-and-workflow.md)

---

### 2. Fix the data first
A model is only as good as its data: **garbage in, garbage out**. This is about 80% of the real work.

```mermaid
flowchart LR
    A["Raw, messy data"] --> B["Clean"]
    B --> C["Integrate"]
    C --> D["Transform"]
    D --> E["Reduce"]
    E --> F["Model-ready data"]
```

- **Clean**: fill missing values *with a strategy* (group-by-and-impute, not blind averages; dropping rows is the last resort), remove duplicates, fix inconsistent entries (`M`, `m`, `Male`), handle outliers.
- **Outliers**: cap the impossible ones (a heart rate of 20,000), transform the genuine ones (a CEO's salary).
- **Integrate**: join data from several sources. The join keys must be reliable.
- **Transform**: put features on a similar scale (min-max, z-score), and encode categories as numbers.
- **Reduce**: drop useless or highly overlapping features; create better ones (**feature engineering**).
- There is no fixed order, but data must be clean before it reaches a model.

Go deeper: [Week 2, Data Fundamentals and Preprocessing](../week-02-data-preprocessing/lesson-01-data-fundamentals-and-preprocessing.md)

---

### 3. Classification: pick the category
Learn a function `F` so that `F(X)` predicts the label `Y` for new data.

```mermaid
flowchart TD
    A["Labelled data (X, Y)"] --> B["Split into train and test"]
    B --> C["Train on train set"]
    C --> D["Predict on test set"]
    D --> E["Compare with true labels"]
    E --> F["Good enough? Deploy"]
```

- Test data must **never** be used for training. That would be cheating.
- The **confusion matrix** counts four outcomes: **TP, TN, FP, FN**. Every metric comes from these.
- Which metric to use depends on the cost of each mistake:
    - **Accuracy**: how often it is right overall. Misleading when one class is rare.
    - **Precision**: of those I flagged, how many were right?
    - **Recall**: of the real ones, how many did I catch?
    - **F1**: balance of precision and recall. **ROC AUC**: separation across all thresholds.
- **Underfitting**: too simple, bad everywhere. **Overfitting**: memorised the training data, bad on new data. The goal is **generalisation**.
- **Logistic regression** is called "regression" but outputs a **probability**, then a class using a threshold (e.g. 0.5).
- Don't pick the algorithm by eye. **Fit several, compare the metrics, keep the best.**
- Practical fixes: **stratified split**, **k-fold cross-validation**, class weights or resampling for **imbalanced** data, **regularisation** (L1/L2) against overfitting, and **retraining** as data drifts.

Go deeper: [Week 3, Classification Fundamentals and Model Evaluation](../week-03-introduction-to-classification/lesson-01-classification-fundamentals-and-model-evaluation.md)

---

### 4. Decision trees: ask questions until the answer is clear
A decision tree is a **flowchart learned from data**: it asks one question at a time (*is the customer salaried? is income above 10 lakh?*) until it reaches an answer.

```mermaid
flowchart TD
    A["Training data"] --> B["Pick the best question (attribute)"]
    B --> C["Split the data"]
    C --> D{"Pure enough,<br/>or time to stop?"}
    D -->|"no"| B
    D -->|"yes"| E["Leaf = predicted class"]
```

- **Parts**: root (first question), internal nodes (other questions), branches (answers), leaves (class labels).
- **Building** the tree is *induction*; **using** it to predict is *deduction*. Prediction is just one walk from root to leaf.
- It is a **white box**: the path explains the decision, and it needs little preprocessing.
- **Greedy**: each step picks the best split *right now* and never goes back, so the tree is not guaranteed to be the best possible.
- **How to split** depends on the attribute type: nominal and ordinal (multi-way or binary, but keep the order for ordinal), continuous (bins or a threshold like income > 80K).
- **Which question first?** The one that makes the child nodes **purest**. Impurity is measured by **entropy**, **Gini** or misclassification error (0 = pure). The tree picks the highest **information gain** or the lowest **Gini split**.
- **When to stop**: the node is pure, no split helps, or we stop early on purpose (**pre-pruning**: minimum samples, maximum depth, minimum improvement).
- A tree grown too deep **overfits** (memorises noise, high variance); one too shallow **underfits** (high bias). Aim for the sweet spot.
- Strengths: cheap to build, very fast to predict, easy to explain, accuracy comparable to other classifiers.

Go deeper: [Week 4, Decision Trees](../week-04-decision-trees/lesson-01-decision-trees.md)

---

### 5. Rule-based classification: a list of IF-THEN rules
Instead of a tree, the model is a **set of rules** such as `IF age = youth AND student = yes THEN buys = yes`.

```mermaid
flowchart TD
    A["Get rules"] --> B["Indirect: build a tree,<br/>one rule per leaf"]
    A --> C["Direct: sequential covering<br/>learn a rule, remove what it covers, repeat"]
    B --> D["Simplify, order, add default rule"]
    C --> D
```

- A rule has an **antecedent** (the `IF`, conditions joined by AND) and a **consequent** (the predicted class). When the `IF` is true, the rule **fires**.
- Judge a rule with **coverage** (how often it fires) and **accuracy** (how often it is right when it fires).
- Rules from a tree are **mutually exclusive** (one fires) and **exhaustive** (at least one fires). **Simplifying** them makes them faster but breaks both.
- Fix **conflicts** by ordering the rules (by size, quality, or the most important class first). Fix **gaps** with a **default rule** at the end.
- The **direct method** starts with a broad rule and adds conditions until it is accurate, removes the covered records, then repeats (CN2, RIPPER).
- Strengths: easy to read and explain, fast, accuracy comparable to other classifiers.

Go deeper: [Week 5, Rule-Based Classification](../week-05-rule-based-classification/lesson-01-rule-based-classification.md)

---

### 6. k-Nearest Neighbours: ask the neighbours
Trees and rules are **eager**: they build a model first. kNN is **lazy**: it builds nothing, keeps the data, and decides only when a new record arrives.

```mermaid
flowchart LR
    A["New record"] --> B["Measure distance<br/>to every stored record"]
    B --> C["Take the k closest"]
    C --> D["Majority vote → class"]
```

- **Idea**: records that are close to each other probably share a class (*birds of a feather flock together*).
- **Distance**: Euclidean for numbers, Hamming (count of differing attributes) for categories.
- **Scale first**: otherwise the feature with the biggest numbers decides everything (min-max or z-score).
- **Choosing k**: k = 1 overfits (noisy, jagged boundary), k = all always predicts the majority class. Pick k by trial with cross-validation. Distance-weighted votes help break ties.
- **Weak spots**: slow at prediction time, struggles with many features (curse of dimensionality), hard to explain. Reduce features first.
- **Strengths**: simple, no training, very flexible non-linear boundaries.

Go deeper: [Week 6, k-Nearest Neighbours](../week-06-k-nearest-neighbours/lesson-01-k-nearest-neighbours.md)

---

### 7. Ensembles: ask many models, not one
One model can be wrong in its own way. An **ensemble** trains **many models** and **combines** their answers (*ask several doctors*).

```mermaid
flowchart TD
    A["Many models, combined"] --> B["Bagging<br/>parallel, equal votes<br/>cuts overfitting (variance)"]
    A --> C["Boosting<br/>a chain, weighted votes<br/>cuts underfitting (bias)"]
    B --> B1["Random forest"]
    C --> C1["AdaBoost"]
```

- Every ensemble answers three questions: **which algorithm**, **what architecture** (parallel or sequential), **how to combine** (vote, average, weighted).
- **Bagging**: give each tree a random **bootstrap** sample (with replacement), train them independently, take a **majority vote**. No tree sees all the data, so none memorises it.
- **Random forest** = bagging + a **random subset of features**, so the trees stop copying each other. Strong and robust, but memory-heavy and hard to interpret.
- **Boosting**: start with **weak** models (decision stumps, depth 1). Each new model focuses on the samples the last one got wrong, and better models get a bigger say. **AdaBoost** is the basic version.

Go deeper: [Week 7, Ensemble Learning](../week-07-ensemble-learning/lesson-01-ensemble-learning.md)

---

### Glossary
| Word | Plain meaning |
|---|---|
| Feature / attribute | One column of input data |
| Label / target | The answer the model should predict |
| Supervised | Learning from examples that have answers |
| Classification | Predicting a category |
| Regression | Predicting a number |
| Imputation | Filling in missing values |
| Outlier | A value far from the rest |
| Feature engineering | Creating new, more useful features |
| Train / validation / test | Learn / tune / final check |
| Confusion matrix | Table of TP, TN, FP, FN |
| Precision / recall | How right my flags are / how many real ones I caught |
| Overfitting | Memorised the training data, fails on new data |
| Generalisation | Working well on unseen data |
| Cross-validation | Rotating which slice of the data is used to validate |
| Regularisation | Penalising large coefficients to stop overfitting |
| Decision tree | A flowchart of questions learned from data |
| Root / internal / leaf node | First question / other questions / final answer (class label) |
| Induction / deduction | Building the tree / using it to predict |
| Greedy | Pick the best option right now, never go back |
| Pure node | A node containing only one class |
| Entropy / Gini | Numbers measuring how mixed a node is (0 = pure) |
| Information gain | Drop in entropy from a split; higher is better |
| Pre-pruning | Stopping the tree early (depth, minimum samples, minimum gain) |
| Rule antecedent / consequent | The IF part / the THEN part (class) of a rule |
| Coverage / rule accuracy | How often a rule fires / how often it is right when it does |
| Default rule | Last-resort rule that fires when nothing else does |
| Sequential covering | Learn one rule, remove the records it covers, repeat |
| Eager / lazy learning | Build a model first / just store data and compute at prediction time |
| kNN | Predict by voting among the k closest stored records |
| Euclidean / Hamming distance | Straight-line distance for numbers / count of differing attributes |
| Voronoi cell | The area closest to one training point |
| Curse of dimensionality | kNN getting slow and less meaningful as features multiply |
| Ensemble | Many models combined into one prediction |
| Bagging / bootstrap | Train on random samples drawn with replacement, then aggregate |
| Random forest | Bagged trees that also use random feature subsets |
| Boosting / AdaBoost | A chain of weak models, each fixing the last one's mistakes |
| Decision stump | A decision tree of depth 1 (a weak learner) |
| Bias / variance | Error from a model too simple / too sensitive to the data |
