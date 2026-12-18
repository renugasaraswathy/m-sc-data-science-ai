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

**Formulas and example**
- Split sizes: `train + validation + test = 100%` (common: 70 / 15 / 15).
- *Example*: 1,000 labelled customers → 700 to learn, 150 to tune, 150 for the final honest check. The model never sees the last 150 until the end.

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

**Formulas**
- Outlier (box-plot / IQR rule): `IQR = Q3 − Q1`, upper fence = `Q3 + 1.5 × IQR`, lower fence = `Q1 − 1.5 × IQR`.
- Min-max scaling: `v' = (v − min) / (max − min)` (gives 0 to 1). Z-score: `v' = (v − mean) / std_dev`.

**Worked example**
- Incomes (lakh): 10, 20, 30, 40, 100 with `Q1 = 20`, `Q3 = 40` → `IQR = 20`, upper fence = `40 + 30 = 70` → **100 is an outlier**.
- Min-max with `min = 10`, `max = 50`, value 30 → `(30 − 10) / (50 − 10) = 0.5`.
- Z-score with `mean = 50`, `std_dev = 10`, value 70 → `(70 − 50) / 10 = 2.0` (two standard deviations above average).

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

**Formulas**
- `Accuracy = (TP + TN) / (TP + TN + FP + FN)`
- `Precision = TP / (TP + FP)`  ·  `Recall (TPR) = TP / (TP + FN)`  ·  `Specificity (TNR) = TN / (TN + FP)`
- `F1 = 2 × Precision × Recall / (Precision + Recall)`  ·  `FPR = FP / (FP + TN) = 1 − Specificity`
- Logistic regression: `p = e^z / (1 + e^z) = 1 / (1 + e^(−z))`, where `z = mx + c`; predict class 1 if `p ≥ 0.5`.
- Regression errors: `MAE = (1/n) Σ|Y' − Y|`, `MSE = (1/n) Σ(Y' − Y)²`.

**Worked example** (fraud model, positive = fraud; `TP = 60`, `FN = 20`, `FP = 40`, `TN = 880`, total 1,000)
- Accuracy = `(60 + 880) / 1000 = 94%`. It looks great, but only 8% of cases are fraud.
- Precision = `60 / (60 + 40) = 60%`. Recall = `60 / (60 + 20) = 75%`.
- F1 = `2 × 0.60 × 0.75 / (0.60 + 0.75) = 0.667`.
- Specificity = `880 / 920 = 95.7%`, FPR = `40 / 920 = 4.3%`.
- Logistic: `z = 2` → `p = 1 / (1 + e^(−2)) = 0.88` → class 1. `z = 0` → `p = 0.5` (on the boundary).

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

**Formulas** (`p_i` = share of class `i` in the node)
- `Entropy = − Σ p_i · log₂(p_i)`  ·  `Gini = 1 − Σ p_i²`  ·  `Error = 1 − max(p_i)`
- `Information gain = Entropy(parent) − Σ (n_child / n_parent) · Entropy(child)` (higher is better)
- `Gini split = Σ (n_child / n_parent) · Gini(child)` (lower is better)

**Worked example** (parent: 6 of C1 and 6 of C2; split into Node 1 = 5 C1 + 2 C2 and Node 2 = 1 C1 + 4 C2)
- Parent Gini = `1 − 0.5² − 0.5² = 0.5` (maximum impurity); parent entropy = `1`.
- Gini(Node 1) = `1 − (5/7)² − (2/7)² = 0.408`; Gini(Node 2) = `1 − (1/5)² − (4/5)² = 0.32`.
- Gini split = `(7/12)(0.408) + (5/12)(0.32) = 0.371`, which is lower than 0.5, so the split helps.
- Entropy(Node 1) = `0.863`, Entropy(Node 2) = `0.722` → weighted = `0.804` → **information gain = 1 − 0.804 = 0.196**.
- A 3-vs-7 node: `p = 0.3, 0.7` → entropy = `−(0.3 log₂0.3 + 0.7 log₂0.7) = 0.88`.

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

**Formulas**
- `Coverage = n_covers / |D|`  ·  `Accuracy = n_correct / n_covers`
- `FOIL gain = p1 × ( log₂( p1 / (p1 + n1) ) − log₂( p0 / (p0 + n0) ) )` (`p, n` = positive / negative records covered, before (0) and after (1) adding a condition).

**Worked example** (14 records, rule `IF age = youth THEN buys = yes`)
- Fires for 5 of 14 → coverage = `5/14 = 35.7%`. Of those 5, only 2 are *yes* → accuracy = `2/5 = 40%` (a poor rule).
- FOIL, an illustration: before a condition `p0 = 4, n0 = 4`; after adding it `p1 = 3, n1 = 0` → gain = `3 × (log₂(3/3) − log₂(4/8)) = 3 × (0 + 1) = 3` (positive: keep the condition).
- A tree with 5 leaves gives **5 rules** (one per root-to-leaf path).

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

**Formulas**
- Euclidean: `d = √( (x₂ − x₁)² + (y₂ − y₁)² )` (add one squared term per extra feature). Hamming = number of attributes that differ.
- Min-max: `x' = (x − x_min) / (x_max − x_min)`  ·  Z-score: `x' = (x − mean) / std_dev`.

**Worked example**
- Distance between `(1, 2)` and `(4, 6)` = `√(3² + 4²) = √25 = 5`.
- Why scale: height (1.7 m vs 1.8 m) differs by 0.1 while income (₹30,000 vs ₹32,000) differs by 2,000, so income would decide everything. After min-max scaling both are between 0 and 1.
- Voting with `k = 3`: neighbours are *yes, yes, no* → predict **yes**. With `k = 1` only the closest decides (jagged, overfits); with `k = n` every test record gets the **majority class**.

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
- Bagging can mix model types; **random forest** is bagging where **every** model is a tree. Boosting libraries (**XGBoost**, **LightGBM**, **CatBoost**) use trees by default, and XGBoost adds **regularisation** to curb overfitting.
- Neither is always better: compare them on your own data (on imbalanced data, look at precision, recall and F1, not accuracy).

**Formulas**
- Bootstrap bag: sample `n` records **with replacement**; about `1 − (1 − 1/n)ⁿ → 1 − 1/e ≈ 63.2%` of the distinct records appear in a bag.
- Bagging / random forest: **majority vote** (or average for numbers). Boosting: **weighted vote**.
- Total error = `bias² + variance + irreducible error`.
- AdaBoost, standard form: `ε = Σ weights of the misclassified samples`, model weight `α = ½ · ln((1 − ε) / ε)`, then wrong samples `w ← w · e^α`, right ones `w ← w · e^(−α)`, and renormalise so the weights sum to 1.

**Worked example**
- *Bagging vote*: 5 trees say *yes, yes, no, yes, no* → 3 vs 2 → **yes**.
- *AdaBoost round 1* (10 samples, each starts at weight `0.1`; M1 gets 2 wrong): `ε = 0.2`, `α = ½ ln(0.8 / 0.2) = 0.693`.
    - Wrong ones: `0.1 × e^0.693 = 0.2`. Right ones: `0.1 × e^(−0.693) = 0.05`. Total = `2(0.2) + 8(0.05) = 0.8`.
    - Renormalised: wrong ones `0.2 / 0.8 = 0.25` each (together **half** of all weight), right ones `0.0625` each. M2 now concentrates on M1's mistakes.

Go deeper: [Week 7, Ensemble Learning](../week-07-ensemble-learning/lesson-01-ensemble-learning.md)

---

### 8. Regression: predict a number
Classification picks a category. **Regression predicts a number**: *how much profit will this startup make? what will this flat cost?*

```mermaid
flowchart TD
    A["Pick a line<br/>y = θ0 + θ1·x"] --> B["Measure the error<br/>(cost function)"]
    B --> C["Nudge θ0, θ1 downhill<br/>(gradient descent)"]
    C --> D{"Error stopped<br/>shrinking?"}
    D -->|"no"| B
    D -->|"yes"| E["Best-fit line"]
```

- The model is a **line** (one feature) or a **plane** (many features). The numbers it learns are the **intercept** and the **coefficients** (weights). A bigger coefficient means the feature matters more, once features are scaled.
- **Error**: for each point, predicted minus actual (the **residual**). Add up the **squared** errors and average them to get the **cost** (mean squared error). Squaring stops + and − errors cancelling, punishes big misses, and is smooth to optimise.
- **Gradient descent**: like walking downhill in fog. Check the slope, take a small step down, repeat until you reach the bottom of the bowl. The **learning rate** is the step size: too small is slow, too big overshoots.
- **Before fitting**: encode categories, scale features, and avoid features that strongly overlap with each other. The assumptions are **linearity, independence, constant spread of residuals and no multicollinearity**.
- **How good is it?** MAE, MSE and RMSE (smaller is better, but no fixed threshold) and **R²** (the share of variation explained, higher is better).

**Formulas**
- Model: `h(x) = θ0 + θ1·x` (many features: `θ0 + θ1·x1 + θ2·x2 + …`).
- Cost: `J(θ0, θ1) = (1 / 2m) Σ ( h(x) − y )²`.
- Gradient descent: `θj := θj − α · ∂J/∂θj`, with `∂J/∂θ0 = (1/m) Σ (h(x) − y)` and `∂J/∂θ1 = (1/m) Σ (h(x) − y) · x` (update both together).
- `MAE = (1/n) Σ|y − ŷ|`, `MSE = (1/n) Σ(y − ŷ)²`, `RMSE = √MSE`, `R² = 1 − SS_res / SS_tot`.

**Worked example** (data `(1, 2)`, `(2, 4)`, `(3, 6)`; start `θ0 = 0`, `θ1 = 1`; `α = 0.1`)
1. Predictions `1, 2, 3`; errors `h − y = −1, −2, −3`. Cost `J = (1/6)(1 + 4 + 9) = 2.33`.
2. `∂J/∂θ0 = (1/3)(−6) = −2`; `∂J/∂θ1 = (1/3)(−1·1 − 2·2 − 3·3) = −4.67`.
3. Update: `θ0 = 0 − 0.1(−2) = 0.2`; `θ1 = 1 − 0.1(−4.67) = 1.467`.
4. New predictions `1.67, 3.13, 4.60`; new cost `J = 0.47`. **The cost dropped from 2.33 to 0.47**; repeat until it stops shrinking (the best line is `θ0 = 0`, `θ1 = 2`).
5. With the step-4 model: `SS_res = 2.82`, `SS_tot = (2−4)² + 0 + (6−4)² = 8` → `R² = 1 − 2.82 / 8 = 0.65`.
- With the starting line (errors 1, 2, 3): `MAE = 2`, `MSE = 14/3 = 4.67`, `RMSE = 2.16`.

Go deeper: [Week 8, Linear Regression](../week-08-regression/lesson-01-linear-regression.md)

---

### 9. Clustering: find the groups when there are no answers
So far every example had an answer key. In **clustering** there is **no label**: the algorithm just finds **groups of similar points**.

```mermaid
flowchart LR
    A["Unlabelled data"] --> B["Scale the features"]
    B --> C["Measure distance<br/>between points"]
    C --> D["Group nearby points"]
    D --> E["Judge the groups<br/>(silhouette and others)"]
```

- **Goal**: points **in** a cluster are very alike; points in **different** clusters are very different. *Mall example: bargain shoppers (many cheap items) vs luxury buyers (one very expensive item).*
- **Similarity is a choice**: the same students group differently by department, gender or hostel. The same data can show 2, 4 or 6 clusters depending on how closely you look.
- **Ways to cluster**: **hard** (one cluster per point) vs **soft** (a point can partly belong to several); **flat** (k-means) vs **hierarchical** (a tree called a dendrogram).
- **Shapes of clusters**: centre-based (round, like k-means), connected chains, or dense regions (DBSCAN, any shape).
- **Distance**: Euclidean (straight line), Manhattan (city blocks), cosine (angle, used for text). **Scale first**, otherwise big numbers dominate.
- **No best algorithm**: try several and compare with the **silhouette score** (higher is better), Davies-Bouldin (lower is better) or Calinski-Harabasz (higher is better).
- **Watch out for**: huge data (distances between every pair), many features, and clusters that **drift** over time.
- Uses: customer segmentation, grouping documents, recommendations, creating labels for other models.

**Formulas**
- Euclidean `√Σ(aᵢ − bᵢ)²`  ·  Manhattan `Σ|aᵢ − bᵢ|`  ·  Cosine similarity `= (A·B) / (‖A‖ ‖B‖)`, cosine distance `= 1 − similarity`.
- Silhouette of one point: `s = (b − a) / max(a, b)`, `a` = mean distance to its own cluster, `b` = mean distance to the nearest other cluster. Range −1 to +1.

**Worked example**
- Points `(1, 2)` and `(4, 6)`: Euclidean `= √(9 + 16) = 5`; Manhattan `= 3 + 4 = 7`.
- Vectors `(1, 0)` and `(1, 1)`: cosine similarity `= 1 / (1 × √2) = 0.71`, distance `= 0.29`. Same direction → similarity 1.
- Silhouette: `a = 2`, `b = 6` → `s = (6 − 2) / 6 = 0.67` (well separated). If `a = 5`, `b = 4` → `s = −0.2` (probably in the wrong cluster).

Go deeper: [Week 9, Introduction to Clustering](../week-09-introduction-to-clustering/lesson-01-introduction-to-clustering.md)

---

### 10. K-means: the simplest way to cluster
You choose **k**. K-means places **k centres**, then repeats two moves until nothing changes.

```mermaid
flowchart TD
    A["Drop k centroids at random"] --> B["Every point joins its<br/>nearest centroid"]
    B --> C["Move each centroid to the<br/>average of its points"]
    C --> D{"Anything changed?"}
    D -->|"yes"| B
    D -->|"no"| E["Done"]
```

- **What it minimises**: the **sum of squared distances** from each point to its centroid (SSE). Each round the SSE can only go down or stay the same, so it **always stops**.
- **But** it is greedy, so it may stop at a **mediocre** answer that depends on the random start, and it **never warns you**.
- **Fixes**: run it many times and keep the lowest SSE, or use **k-means++** to spread the starting centroids out.
- **Weak spots**: you must pick **k**; it likes **round, similar-sized, similar-density** clusters; **outliers** drag centroids; empty clusters can appear. A bigger `k` plus **merging** afterwards can rescue odd shapes.
- **Good habits**: **scale** the features, remove outliers, choose `k` with the elbow method or the silhouette score, and ask a **domain expert** whether the clusters make sense.
- Fast (cost grows linearly with the number of points), simple, and a sensible first clustering to try.
- **Choosing `k`**: plot the SSE for `k = 1…10` and take the **elbow**, and/or take the `k` with the best **silhouette score**. If the plot shows the groups **mixing**, k-means is a poor fit whatever `k` you pick (try DBSCAN for odd shapes, a Gaussian mixture for overlap).

**Formulas**
- Assignment: join the centroid with the smallest `‖x − μᵢ‖`. Update: `μᵢ = (sum of the points in cluster i) / (number of points)`.
- `SSE = Σᵢ Σ_{x in cluster i} ‖x − μᵢ‖²` (always falls or stays the same).
- Cost: `O(I · K · N · D)` (iterations × clusters × points × dimensions).
- Silhouette `s = (b − a) / max(a, b)`; pick the `k` with the highest score, or the elbow of SSE against `k`.

**Worked example** (1-D points `1, 2, 6, 7`; `k = 2`; bad start `μ1 = 1`, `μ2 = 2`)
1. Assign: 1 → C1 (distance 0 vs 1); 2 → C2 (distance 0 vs 1); 6 and 7 → C2 (much nearer 2 than 1).
2. Update: `μ1 = 1`, `μ2 = (2 + 6 + 7) / 3 = 5`. SSE = `0 + (9 + 1 + 4) = 14`.
3. Assign again: 1 → C1 (0 vs 4), **2 → C1** (1 vs 3), 6, 7 → C2. Update: `μ1 = 1.5`, `μ2 = 6.5`. SSE = `0.25 × 4 = 1.0`.
4. Assign again: nothing moves → **converged**. SSE went `14 → 1`.

Go deeper: [Week 10, K-means Clustering](../week-10-k-means-clustering/lesson-01-k-means-clustering.md)

---

### 11. Hierarchical clustering: build the whole tree, then cut it
No `k` needed up front. Build a **tree of nested clusters** (a dendrogram), then **cut it** at the level you want (*Earth → continents → countries → states*).

```mermaid
flowchart TD
    A["Hierarchical clustering"] --> B["Agglomerative (bottom-up)<br/>every point alone, keep merging<br/>the two closest clusters"]
    A --> C["Divisive (top-down)<br/>one big cluster, keep splitting<br/>(bisecting k-means)"]
    B --> D["Dendrogram"]
    C --> D
    D --> E["Cut at a big vertical gap<br/>= number of clusters"]
```

- **Dendrogram**: leaves are the points; the height of a merge shows how **different** the merged groups were. Low merge = similar, high merge = dissimilar.
- **Bisecting k-means**: split the cluster with the **highest SSE** in two using k-means, again and again. It is **greedy**: a split can never be undone.
- **Agglomerative** needs a **proximity matrix** (distance between every pair) and a rule for the distance between two *clusters*, the **linkage**:
    - **Single**: closest pair (finds odd shapes, but chains and hates noise).
    - **Complete**: farthest pair (compact clusters, less noise-sensitive).
    - **Average**: mean of all pairs. **Ward**: merge the pair that raises SSE the least.
- **Choosing the number of clusters**: cut through the **longest vertical gap**, then cross-check with the **silhouette score** and the elbow method.
- **Costs**: at least `n²` time and memory, so it **does not scale** to huge data. **Scale** the features first and watch outliers.
- *Running example*: group shoppers on **recency, frequency and spend** (RFM) and cut the dendrogram into 4 customer segments.

**Formulas**
- Distance between clusters A and B: **single** `= min d(a, b)`, **complete** `= max d(a, b)`, **average** `= mean of all d(a, b)`, **Ward** `=` the rise in SSE if merged.
- Complexity: agglomerative `O(n² log n)` with a heap (at least `n²` memory; `O(n³)` naively); bisecting k-means about `I · N · D · log K`.
- Cut the dendrogram inside the **largest vertical gap**; the number of vertical lines the cut crosses is `k`.

**Worked example** (1-D points `A = 1`, `B = 2`, `C = 6`, `D = 7`, `E = 15`; single linkage)
1. Merges at height 1: **A + B**, and **C + D**.
2. `AB` to `CD`: closest pair `2 → 6` = **4** → merge at height 4. (Complete linkage would give `7 − 1 = 6`.)
3. `E` to `ABCD`: closest pair `7 → 15` = **8** → merge at height 8.
4. Merge heights `1, 1, 4, 8`. The biggest jump is `4 → 8`, so cut between them: **2 clusters** `{A, B, C, D}` and `{E}`.

Go deeper: [Week 11, Hierarchical Clustering](../week-11-hierarchical-clustering/lesson-01-hierarchical-clustering.md)

---

### 12. DBSCAN and BIRCH: find dense regions, and cluster huge data
**DBSCAN** groups points by **density**, not by centres: a cluster is a crowded region separated from other clusters by an empty gap, so it finds **any shape**, labels **noise**, and needs **no `k`**.

```mermaid
flowchart TD
    A["A point + radius eps"] --> B{"At least minPts points inside?"}
    B -->|"yes"| C["Core point: grows a cluster"]
    B -->|"no"| D{"Is a core point within eps?"}
    D -->|"yes"| E["Border point: joins the cluster, cannot grow it"]
    D -->|"no"| F["Noise (label -1)"]
```

- Two settings: **`eps`** (neighbourhood radius) and **`minPts`** (points needed to call a place dense). Start with `minPts ≥ d + 1`; read `eps` off the **elbow of the k-distance plot**. **Scale** the features first.
- A cluster = a core point plus everything **density-reachable** from it (a chain of core points). Two border points on opposite sides are **density-connected** through a core point.
- Weak spot: **one `eps` for all**, so clusters of very different density do not all work. Plain cost about `n²`.
- **BIRCH** is for data too big for memory: **scan once → summarise → cluster the summary → one more pass to assign points**. It stores each tight mini-cluster as a **clustering feature** `CF = (N, LS, SS)` inside a **CF tree** (controlled by the **branching factor** and **threshold**). It is fast but sensitive to the **order** of points and favours **round** clusters.

**Formulas**
- Core test: `|{ points within eps of p }| ≥ minPts` (the point counts itself).
- `CF = (N, LS, SS)`: `N` = points, `LS = Σ x` (vector), `SS = Σ x²` (one number). Additive: `CF₁ + CF₂ = (N₁ + N₂, LS₁ + LS₂, SS₁ + SS₂)`.
- Centroid `= LS / N`. Radius `R = √( SS/N − ‖LS/N‖² )`. Diameter `D = √( (2·N·SS − 2‖LS‖²) / (N(N − 1)) )`.

**Worked example 1: DBSCAN** (1-D points `1, 2, 3, 4, 8, 9, 20`; `eps = 1.5`)
- With `minPts = 3`: `2` has neighbours `{1, 2, 3}` → core; `3` has `{2, 3, 4}` → core. `1` and `4` have only 2 but sit next to a core → **border**. `8`, `9`, `20` → **noise**. One cluster `{1, 2, 3, 4}`.
- With `minPts = 2`: `8` and `9` now each have 2 (themselves and each other) → core → a **second cluster** `{8, 9}`; only `20` is noise. A smaller `minPts` finds more clusters and less noise.

**Worked example 2: BIRCH clustering feature**
- Points `(2, 5), (3, 2), (4, 4)`: `N = 3`, `LS = (9, 11)`, `SS = 4 + 25 + 9 + 4 + 16 + 16 = 74` → `CF = (3, (9, 11), 74)`. Centroid `= (3, 3.67)`.
- Add a new point `(1, 1)` (`CF = (1, (1, 1), 2)`): merged `CF = (4, (10, 12), 76)`, centroid `(2.5, 3)`. No raw points needed.
- 1-D `1, 2, 3`: `N = 3`, `LS = 6`, `SS = 14`, centroid `2`, `R = √(14/3 − 4) = 0.82`.
- Memory: a mini-cluster in 10 dimensions is always just `1 + 10 + 1 = 12` numbers, however many points it holds.

Go deeper: [Week 12, DBSCAN and BIRCH](../week-12-dbscan-and-birch/lesson-01-dbscan-and-birch.md)

---

### 13. Association rules: what is bought together
No labels and no groups this time: find **items that frequently occur together** in baskets, written as rules `X → Y` (*bread → milk*). This is **association, not causation**.

```mermaid
flowchart TD
    A["Transaction log"] --> B["Find frequent itemsets (Apriori)"]
    B --> C["Make rules X → Y from them"]
    C --> D["Keep rules with enough support, confidence and lift > 1"]
    D --> E["Shelf layout, bundles, recommendations"]
```

- **Apriori principle**: if an itemset is **infrequent**, every bigger itemset containing it is infrequent too, so it is **pruned without counting**.
- Loop: count single items → keep the frequent ones → build pairs only from those → count, keep frequent → triples … until nothing new is frequent. Then build rules and keep the confident ones.
- Weak spots: many passes over the data, and a **low `minsup`** makes the candidates explode (FP-growth is the faster alternative).
- Clean the data first: group by transaction, drop duplicates and returns, normalise names, one-hot encode.

**Formulas**
- `Support(X → Y) = σ(X ∪ Y) / N`
- `Confidence(X → Y) = σ(X ∪ Y) / σ(X)`
- `Lift(X → Y) = Confidence(X → Y) / Support(Y)`  (`> 1` positive, `= 1` independent, `< 1` negative)
- Anti-monotone: `X ⊆ Y ⟹ support(X) ≥ support(Y)`. With `d` items: `2^d` itemsets and `3^d − 2^(d+1) + 1` rules (`d = 6` → 64 and 602).
- `conf(ABC → D) ≥ conf(AB → CD) ≥ conf(A → BCD)`.

**Worked example 1: support, confidence, lift** (1,000 transactions: 200 contain bread, 300 contain milk, 120 contain both)
- Support = `120 / 1000 = 12%`. Confidence(bread → milk) = `120 / 200 = 60%`.
- Support(milk) = `300 / 1000 = 0.30` → Lift = `0.60 / 0.30 = 2.0`: bread buyers are **twice as likely** to buy milk.

**Worked example 2: Apriori** (`minsup count = 2`, `minconf = 75%`; `T1 = {A,B,C}`, `T2 = {A,C}`, `T3 = {A,D}`, `T4 = {B,E,F}`)
1. Singles: `A = 3, B = 2, C = 2, D = 1, E = 1, F = 1` → frequent `{A}, {B}, {C}`.
2. Pairs: `AB = 1, AC = 2, BC = 1` → frequent `{A, C}` only. Triples: none → stop.
3. Rules from `{A, C}` (support `2/4 = 50%`): `A → C` has confidence `2/3 = 67%` (**rejected**); `C → A` has `2/2 = 100%` (**kept**).

Go deeper: [Week 13, Association Rule Mining](../week-13-association-rule-mining/lesson-01-association-rule-mining.md)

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
| Hypothesis function | The function `F(x)` the model learns to predict `y` |
| Intercept / coefficient (weight) | Where the line starts / how much `y` moves per unit of `x` |
| Residual | Prediction error of one data point (predicted minus actual) |
| Cost function (MSE) | Average squared error; the number we try to minimise |
| Gradient descent | Repeated small steps downhill on the cost until the minimum |
| Learning rate (α) | Size of each step in gradient descent |
| Multicollinearity | Predictors that are strongly correlated with each other |
| R² | Share of the target's variation the model explains (higher is better) |
| Clustering / cluster | Grouping unlabelled points by similarity / one such group |
| Unsupervised learning | Learning from data that has no labels |
| Hard / soft clustering | One cluster per point / a point can belong to several |
| Dendrogram | Tree showing how hierarchical clustering merges or splits groups |
| Centroid | The average point of a cluster |
| Proximity (distance) matrix | Table of the distance between every pair of points |
| Cosine similarity | How similar the direction of two vectors is (1 = same) |
| Silhouette score | How well each point fits its own cluster vs the next nearest (higher is better) |
| Cluster drift | Groups changing over time, so the model needs recalibrating |
| k-means | Clustering that repeats "assign to nearest centroid, move centroid to the mean" |
| SSE | Sum of squared distances from points to their centroids; k-means minimises it |
| Local / global optimum | A good-enough answer reached from one start / the best possible answer |
| k-means++ | A smarter, spread-out choice of starting centroids |
| Elbow method | Plotting SSE against `k` and picking where the drop flattens |
| Agglomerative / divisive | Hierarchical clustering built bottom-up (merge) / top-down (split) |
| Bisecting k-means | Divisive clustering: repeatedly split the highest-SSE cluster with k-means (`k = 2`) |
| Linkage | The rule for the distance between two clusters (single, complete, average, Ward) |
| Ward's method | Merge the two clusters whose union raises the total SSE the least |
| Inertia / WCSS | scikit-learn's name for k-means' within-cluster sum of squares (SSE) |
| Density / eps / minPts | How crowded a region is / the neighbourhood radius / points needed to call it dense |
| Core / border / noise point | Dense-region point / edge point of a cluster / outlier in no cluster |
| Density-reachable / connected | Linked by a chain of core points / both reachable from a common core point |
| DBSCAN | Clustering by density: any shape, finds noise, no `k` needed |
| k-distance plot | Distance to the k-th neighbour, sorted; its elbow suggests `eps` |
| BIRCH | Scalable clustering that summarises data into a CF tree first |
| Clustering feature (CF) | `(N, LS, SS)`: count, linear sum, squared sum of a mini-cluster |
| Branching factor / threshold | Max entries per CF-tree node / max size of a leaf mini-cluster |
| Association rule | `X → Y`: when X is in a basket, Y tends to be too |
| Antecedent / consequent | The "if" part `X` / the "then" part `Y` of a rule |
| Itemset / k-itemset | A set of items / one with k items |
| Support / confidence / lift | How often together / how often Y given X / how much better than chance |
| Apriori principle | An infrequent itemset has only infrequent supersets, so prune them |
