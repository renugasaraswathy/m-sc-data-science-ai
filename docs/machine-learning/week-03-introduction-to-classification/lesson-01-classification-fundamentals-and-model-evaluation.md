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

#### Practical points from the live class
- **Target variable decides the task:** numeric target (house or car price) → regression;
  categorical target → classification. A *discrete* numeric target such as 1–5 star
  ratings is also classification.
- ★ **A model is just an equation.** Linear/logistic regression is a small equation; a
  neural network or LLM is the same idea with billions or trillions of learned weights.
  So **model quality = data quality + training quality** — missing values, untreated
  outliers and no scaling in → a poor model out.
- **Regression output is unbounded** (`y = mx + c` can take any value if `x` can), whereas
  classification works by predicting **probabilities (0 to 1)** and then assigning a class.
- **Common algorithms**

| Regression | Classification |
|---|---|
| Linear, polynomial, ridge / lasso regression, support vector regression | Logistic regression, k-nearest neighbours, Naive Bayes, support vector machine |
| Decision tree (also used for classification) | Decision tree, random forest |
| Neural networks | Neural networks |

- **Applications:** regression — house price, sales / demand forecasting, temperature,
  predicting when a machine needs maintenance. Classification — spam detection, disease
  prediction, customer churn, image classification.
- **Churn example:** *churn* = a customer leaving one provider (telecom, bank) for another.
  Target = stays / churns; predictors = age, monthly bill, tenure, support calls. Customer
  ID is only an identifier, so it is not useful as a predictor. The model gives a
  probability of churn; with a threshold of 0.5 you assign class 1 (churn) if
  `p ≥ 0.5`, else 0. ★ The **threshold is set by domain experts**, not fixed.
- **Decision boundary:** the learned rule that separates the classes. With clean data it is
  simple (a straight line); with irregular or messy data it becomes non-linear and
  wiggly, and a very wiggly boundary is a sign of **overfitting**.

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

#### Practical points from the live class
- **Analogy:** training = studying the books (the historic data), testing = a mock exam,
  deployment = the real exam on unseen questions. A model needs the same preparation.
- **Deployment:** once trained, the model is just an equation of coefficients and
  hyperparameters. For simple models (linear/logistic) you can write the parameters in
  code; for complex "black box" models (random forest, ensembles) you **save the trained
  model as a pickle file** and load it in the backend, where each new observation is
  passed through it to get a prediction.
- **Don't pick the algorithm by looking at the data** — see topic 5 (fit several, compare).

---

### 3. Evaluating Model Performance

#### Train/test split ratio
- Common split is **70 / 30** (train / test); 80/20, 90/10, 60/40 also appear. ★ There is
  no hard rule.

#### Accuracy by counting (classification)
```mermaid
flowchart TD
    A["For each test tuple"] --> B["Predict Y_pred = F(X)"]
    B --> C{"Y_pred = Y ?"}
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
| **F1 score** | `2 × Precision × Recall / (Precision + Recall)` | One number balancing precision and recall (their harmonic mean) | — |
| **False positive rate** | `FP / (FP + TN)` = `1 − specificity` | Of all the actual negatives, how many did I wrongly flag? | FPR |
| **ROC AUC** | area under the ROC curve | How well the model separates the classes across **all** thresholds | — |

- Easy way to remember the direction:
    - **Precision / NPV** — read the matrix by **column** (what the model *predicted*).
    - **Recall / TNR** — read the matrix by **row** (what was *actually* true).
- Multiply accuracy by 100 to get a percentage.

#### Practical points from the live class
- ★ **No single metric evaluates a classifier** — check a combination.
- **ROC curve** = true positive rate plotted against false positive rate over all possible
  thresholds; ROC AUC is the area under it (higher is better, max 1).
- **FN and FP have different business costs** (churn, positive = customer leaves):
    - **False negative** — customer really churns but the model says "stays" → no retention
      offer, customer lost. **Dangerous**: keeping customers matters more than winning new
      ones.
    - **False positive** — customer would have stayed but is flagged as leaving → an
      unnecessary offer. Costs a little, harmless otherwise.
    - Which error to minimise depends on the problem → choose precision vs recall
      accordingly.
- ★ **Accuracy misleads on imbalanced data.** If accuracy is high but precision/recall are
  low, the classes are probably imbalanced. For multi-class problems (often imbalanced)
  prefer precision and recall (or the true negative rate) over accuracy.
- **Metrics must be compared across models** — train every candidate on the *same*
  train/test split and compare (see topic 5).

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

---

### 5. Logistic Regression, Model Selection, and Building Reliable Models

*(Covered in the live class; the recorded videos do not go into these.)*

#### Why logistic regression is a classifier despite its name
- Linear regression: `target = mx + c`, which can be any number.
- Logistic regression keeps the same linear right-hand side `mx` (coefficients learned by
  gradient descent) but puts the **log-odds (logit)** on the left:

```mermaid
flowchart TD
    A["ln( p / (1 − p) ) = mx"] --> B["p / (1 − p) = e^(mx)"]
    B --> C["p = e^(mx) / (1 + e^(mx))"]
    C --> D["e^(mx) is always positive<br/>→ p always lies between 0 and 1"]
    D --> E["p is a probability<br/>→ apply threshold (e.g. 0.5) → class"]
```

- ★ The back end is a regression, but the **output is a probability, then a class** — so it
  works as a classification technique. (Likely interview question.)
- Note `e^(−1)` means `1/e`, not `−e`; the exponential is never negative.

#### Model selection: fit many, keep the best
```mermaid
flowchart LR
    A["Define problem"] --> B["Collect data"]
    B --> C["Preprocess +<br/>feature engineering"]
    C --> D["Train many models<br/>(logistic, kNN, SVM, tree,<br/>random forest, XGBoost, Naive Bayes)"]
    D --> E["Same test set →<br/>compare evaluation metrics"]
    E --> F["Best model wins"]
    F --> G["Tune, then deploy"]
```
- ★ You can't choose the algorithm just by looking at the data: simple algorithms often
  beat complex ones, simple data can overwhelm a complex model at millions of rows and
  hundreds of attributes, and complex data can suit a simple model. In practice, try
  several (compute cost and built-in handling of missing values, as in XGBoost, are
  practical factors), compare, then optimise the winner.

#### Splitting the data
- With plenty of data, 70/30 is fine; with **little data keep training larger** than
  testing ("one book and ten mock tests makes no sense"). Typical: 75–80% train.
- **Stratified sampling** keeps the class proportions the same in train and test. Example:
  95% non-defaulters / 5% defaulters — a purely random split might put all defaulters in
  train (can't test on them) or all in test (model never learns them; accuracy still
  looks like 95%). Stratifying keeps ~5% defaulters in both.

#### K-fold cross-validation
- Split the **training** data into `k` parts (e.g. 5). Each part takes one turn as the
  validation set while the other `k − 1` parts train the model.
- Mainly used when **data is scarce**; also helps pick the best **hyperparameters**.
- Gives a spread, not one number: fold accuracies 82, 85, 83, 84, 86 → about
  **84% ± 2%**, showing how stable the model is.

#### Class imbalance
| Technique | What it does | Drawback |
|---|---|---|
| **Oversampling** | duplicate minority samples until balanced | can cause overfitting |
| **Undersampling** | drop surplus majority samples | can cause underfitting if the minority is tiny |
| **SMOTE** | create *synthetic* minority points (using k-nearest neighbours) | fabricates data, i.e. tampers with the original |
| **Class weights** | higher weight on minority, lower on majority (e.g. `class_weight` in SVM / logistic regression) | none of the above — data untouched |
| **Tree-based models** | splitting-based, less sensitive to imbalance | — |

- Example: bank defaulters are often only ~5% of applications.

#### Regularisation vs calibration
| | Regularisation | Calibration |
|---|---|---|
| What it acts on | the **coefficients** | the model's **output** (probabilities) |
| Goal | stop a complex model overfitting (and chasing outliers) | keep predicted probabilities sensible and reliable |
| How | penalise/shrink large coefficients: **L1 = Lasso** (can shrink to zero), **L2 = Ridge** | check outputs, e.g. a true defaulter should not get `p = 0.1`; **retrain regularly** as data patterns drift (financial models often quarterly) |

- Regularisation matters because a model that gives very high coefficients to some
  variables starts capturing individual data points and outliers instead of the
  **pattern**.
- The lecturer linked an "overconfident" model to overfitting. (Added note: formally, a
  calibrated model's predicted probabilities match real frequencies — of cases given 0.8,
  about 80% are positive.)

#### Handling outliers (don't just delete them)
- Outliers are not removed unless they are clearly erroneous.
- **Cap** impossible values (a heart rate of 20,000 → cap to a plausible value like 72–80).
- If the value is valid, **scale it down**: min-max, standardisation, robust scaling,
  log transformation. Re-check the outlier count after every transformation.
- Order of preprocessing steps isn't fixed; replace "unknown" with null and impute later.

#### Worked example: bank marketing data (logistic regression)
- Data: ~45,000 customers (age, job, marital status, education, balance, housing, loan,
  contact, duration, campaign, previous outcome …). Target = subscribed to a term
  product or not (renamed `is_subscribed`, mapped to 0/1).
- Class balance: ~39,900 "no" vs ~5,200 "yes" → only ~11–12% subscribed.

```mermaid
flowchart TD
    A["Raw data"] --> B["Numeric features"]
    A --> C["Categorical features"]
    B --> B1["Impute (median)"] --> B2["StandardScaler"]
    C --> C1["Impute (most frequent)"] --> C2["One-hot encode"]
    B2 --> D["ColumnTransformer"]
    C2 --> D
    D --> E["LogisticRegression(max_iter=1000)"]
    E --> F["Probabilities → class (≥ 0.5 = 1)"]
```

- Pipeline: `train_test_split` → numeric and categorical pipelines → `ColumnTransformer`
  → logistic regression. Imputing by median/mean/mode is done, but better grouped by
  category rather than blindly.
- Results: accuracy ≈ 0.90, but **precision ≈ 0.63, recall ≈ 0.33, F1 ≈ 0.43**, with
  ~900 misclassifications. ROC AUC looked high too — both misleading because of the
  imbalance.
- ★ Lesson: with imbalanced data, judge by **precision and recall**, then improve with class
  weights (e.g. weight 1 for the majority class and higher for the minority).
