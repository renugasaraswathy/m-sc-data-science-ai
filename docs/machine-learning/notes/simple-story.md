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
