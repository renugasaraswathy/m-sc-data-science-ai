---
title: "Lesson 1: Data Fundamentals and Preprocessing"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 2: Data Preprocessing</span> → Lesson 1: Data Fundamentals and Preprocessing

---

# Data Fundamentals and Preprocessing

## Key Concepts

### 1. Data Objects, Attributes, and Types

#### Dataset, data objects, and attributes
- A **dataset** is a structured collection of data objects (e.g. a bank passbook: one row
  per transaction, with date, transaction ID, credit, debit, balance as columns).
- In a table, **rows** are data objects and **columns** are attributes.
    - **Data object** — also called record, point, case, sample, entity, instance, tuple.
    - **Attribute** — a property/characteristic of an object; also called feature,
      variable, field.
    - **Attribute value** — the specific number or symbol an attribute takes for one
      object (e.g. *Marital Status* has values Single / Married / Divorced).
- A collection of attribute values together describes one object.

#### Attribute types
```mermaid
flowchart TD
    A["Attributes"] --> B["Qualitative<br/>(categorical) — measures a quality"]
    A --> C["Quantitative<br/>(numerical) — measures a quantity"]
    B --> D["Nominal"]
    B --> E["Ordinal"]
    C --> F["Interval"]
    C --> G["Ratio"]
```

| Type | Meaning | Examples | Operations that make sense |
|---|---|---|---|
| **Nominal** | Labels that only distinguish one value from another | ID number, eye colour, zip code | `=`, `≠` (distinctness) |
| **Ordinal** | Values can be ranked; distance between values has no meaning | Grades (A > B > C), rank, height as tall/medium/short | distinctness + order (`<`, `>`) |
| **Interval** | Differences are meaningful, fixed unit, **no true zero** | Calendar dates, temperature (°C) | distinctness, order, `+`, `−` |
| **Ratio** | Differences **and ratios** are meaningful, has a **true zero** | Length, time, count | all of the above + `×`, `÷` |

- Each type adds one more allowed operation on top of the previous one — ★ this decides
  which statistics/algorithms are valid for an attribute.
- Ratio makes sense because of the true zero: 10 km is twice 5 km. (20 °C is *not* twice
  10 °C, since 0 °C isn't "no temperature".)

#### Discrete vs continuous attributes
- **Discrete** — finite/countable set of values (zip code, binary 0/1 with cardinality 2).
- **Continuous** — infinitely many possible values (temperature: 10, 10.1, 10.11, ...).

---

### 2. Dataset Formats

#### Why structure matters
- ★ The structure of a dataset determines which questions you can ask and which analysis
  tools you can apply. Choosing the right representation is a critical early step.

```mermaid
flowchart TD
    A["Dataset formats"] --> B["Record data<br/>fixed set of attributes per record"]
    A --> C["Graph data<br/>objects + relationships"]
    A --> D["Ordered data<br/>order of objects matters"]
    B --> B1["Data matrix"]
    B --> B2["Document data"]
    B --> B3["Transactional data"]
    C --> C1["Web links / social networks"]
    C --> C2["Molecular structures"]
    D --> D1["Genome sequences"]
    D --> D2["Spatio-temporal data"]
```

#### Record data
- A collection of records, each with a fixed set of attributes (tabular data).
- Three special cases:
    - **Data matrix** — all attributes numerical, so each object is a point in
      multi-dimensional space.
    - **Document data** — each document is a *term vector*: every distinct term in the
      collection is an attribute, and the value is how often it appears (e.g. "team" 3
      times, "coach" 0 times). Results in a very **sparse** matrix.
    - **Transactional data** — each record is a *set of items* bought together (e.g.
      TID 1 → {bread, coke, milk}); attributes are not fixed per record.

#### Graph data
- Used when the **relationships between objects** matter more than their attributes.
- Web: nodes = pages, edges = hyperlinks. Analysing this graph powers Google's
  PageRank (shows pages in descending order of importance).
- Chemistry: nodes = atoms, edges = chemical bonds.

#### Ordered data
- Objects form a sequence where **order matters** (A, then B, then C...).
- Examples: genome sequences, transaction sequences; spatio-temporal data carries both
  location and time.

---

### 3. Data Quality Issues

#### Ideal vs real world
- Ideal assumption: data is perfect, complete, ready for modelling.
- Reality: raw data is **messy, incomplete, and inconsistent**.
- ★ **Garbage in, garbage out** — poor-quality data → poor-quality model, whether
  predictive or descriptive.

#### What is data quality?
- Data quality = the overall utility of a dataset for its **intended purpose**.
- Data has quality if it satisfies the requirements of the intended user — it is
  **subjective**. Same Amazon dataset can be good for an R&D manager (questions about
  product innovation) but poor for a delivery manager (questions about on-time delivery).
- Example: a credit-card fraud detector needs thousands of labelled transactions;
  without labels the data is poor quality for that purpose.

#### Dimensions of data quality
| Dimension | Question it asks | Example of failure |
|---|---|---|
| **Accuracy** | Is the data correct? | Customer name misspelled |
| **Completeness** | Is everything needed present? | Address field half-empty |
| **Consistency** | Does the data contradict itself? | Age doesn't match date of birth |
| **Timeliness** | Is it up to date? | Outdated current address |
| **Believability** | How much can we trust it? | — |
| **Interpretability** | Can people easily understand it? | — |

#### Common data quality problems
```mermaid
flowchart TD
    A["Data quality problems"] --> B["Noise"]
    A --> C["Outliers"]
    A --> D["Missing values"]
    A --> E["Duplicate data"]
    A --> F["Inconsistent values"]
```

- **Noise** — random error/variance added to the true value (like static on a phone
  line). Causes: faulty sensors, transmission problems, data-entry mistakes (e.g. census
  forms digitised by hand, or wrong answers given deliberately).
- **Outliers** — ★ *legitimate* objects whose characteristics differ considerably from
  most of the data. **Noise is an error; an outlier is extreme but real.**
    - **As a nuisance:** distorts statistics. For `1, 2, 3, 4, 100` the mean is **22**;
      without the outlier it is **2.5**.
    - **As the goal:** the point of the analysis is to find them — credit-card fraud
      detection, network intrusion detection.
- **Missing values** — information not collected, attribute not applicable, or
  equipment malfunction.
- **Duplicate data** — duplicate/near-duplicate objects or attributes, typically after
  merging multiple sources.
- **Inconsistent values** — contradictions within or across records.

#### Data preprocessing as the solution
- Poor data → bad business decisions, reduced trust in the system, wasted time/resources.
- **Data preprocessing** = steps applied to raw data to prepare it for later analysis.
- Two goals:
    1. **Improve data quality** — handle noise, missing values, inconsistencies.
    2. **Make data fit the model** — structure it so the ML/mining algorithm works well.

#### Practical points from the live class
- **Know your data first (data profiling):** before changing anything, understand what
  each attribute means, its data type, and the quality baseline. Terms: *observations* =
  rows, *attributes / features* = columns (ML terms; rows/columns are Excel terms).
  Profiling checklist, in order:
    1. Shape — number of observations × attributes (`df.shape`)
    2. Data types
    3. Unique values, non-null / missing counts
    4. Duplicate records (`df.duplicated().sum()`)
    5. Placeholders for missing values (`?`, blanks, whitespace)
    6. Summary statistics and distributions to spot suspicious ranges
- Profile first, then choose a preprocessing strategy **based on evidence**.
- **Placeholders hide missing values.** In the `adult.csv` data, `?` appears in
  *occupation* (2,809), *work class* (2,799) and *native country* (857). Replace them with
  `NaN` first (`df.replace("?", np.nan)`), then handle them as normal missing values.
- **Inconsistent entries:** e.g. a PIN code column containing a name, or gender recorded as
  `Male`, `male`, `M`, `m`, `Female`, `F`, `f` — to a computer these are six values, not
  two. Spot them, then fix or set to null.
- **Duplicates must be dropped before modelling:** they add rows without adding
  information and push the model towards overfitting. (`adult.csv`: 48,842 rows, 52
  duplicates → 48,785 after `drop_duplicates()`.)
- **Expected vs unexpected outliers → different treatment:**

| | Unexpected (error) | Expected (genuine) |
|---|---|---|
| Example | heart rate of 20,000 | CEO / CXO salaries in an employee income column |
| Treatment | **cap** to a plausible value (e.g. 80–85) | **don't cap** — it would distort the data; **transform** instead (log, min-max, z-score, robust scaling) |

- **Box-plot (IQR) rule:** `IQR = Q3 − Q1`; upper whisker = `Q3 + 1.5 × IQR`, lower whisker
  = `Q1 − 1.5 × IQR`; points outside are outliers. After any transformation, re-check how
  many outliers remain.
- **Skewness:** a roughly **normal** distribution is the most reliable input for a
  continuous variable; reduce skew with a **log transformation**.
- **Noise** also includes typos and unwanted symbols (hyphens, `@`, `%`, `!`, `?`).

---

### 4. Data Preprocessing Techniques

Preprocessing is a *set of tasks*, not a single action. Four major groups:

```mermaid
flowchart LR
    A["Raw, messy data"] --> B["Data cleaning"]
    B --> C["Data integration"]
    C --> D["Data transformation"]
    D --> E["Data reduction"]
    E --> F["High-quality data<br/>ready for modelling"]
```

#### Data cleaning
Fixes the quality issues from the previous section.

**Handling missing values**
```mermaid
flowchart TD
    A["Missing value"] --> B["Ignore the tuple"]
    A --> C["Fill manually<br/>(tedious, infeasible at scale)"]
    A --> D["Fill with a global constant"]
    A --> E["Fill with a local constant<br/>(per group of tuples)"]
    A --> F["Fill with central tendency<br/>(mean / median)"]
    A --> G["Fill using a rule<br/>(if A = 1 then B = 2)"]
    A --> H["Predict with a model"]
```

**Handling noisy data**
- **Binning** (local smoothing) — sort values, partition into equal-size bins, then
  replace each value in a bin with the bin's mean, median, or boundary value.
- **Regression** — fit a regression function; the fitted line represents the smoothed
  data.
- **Outlier analysis** — cluster the data; points falling outside the clusters are
  potential noise, to be handled separately.

#### Data integration
- Merging data from multiple sources — must be done carefully.
- Typical problems:
    - **Entity identification** — matching the same attribute/entity across sources.
    - **Data value conflicts** — same person recorded as "John Smith" in one table and
      "J.D. Smith" in another.
    - **Redundancy** — blind merging duplicates attributes/tuples.
- Example: India's voter ID, passport, driving licence, etc. were considered for merging
  into one master table to identify every citizen uniquely. Entity-identification,
  value-conflict and redundancy issues made it impractical, so Aadhaar was built from
  scratch instead. ★ Integration is tedious and time-consuming.

#### Data transformation
- Changes the **scale and structure** of data to suit the algorithm — it is not about
  fixing errors.

**Normalisation** — stops attributes with large magnitudes from dominating
distance-based calculations (e.g. income in lakhs swamps age 1–100 in Euclidean
distance) and speeds up training.

| | Min-max normalisation | Z-score normalisation |
|---|---|---|
| Based on | minimum and maximum | mean and standard deviation |
| Result | values mapped linearly to a new range | values centred on 0, in units of std dev |
| Formula | `v' = (v − min) / (max − min) × (new_max − new_min) + new_min` | `v' = (v − mean) / std_dev` |

**Aggregation** — roll data up to a coarser level (city → state → country, quarterly →
yearly). Reduces data volume, changes scale, and gives more stable data with less
variability.

#### Data reduction
- Goal: a much smaller representation that keeps the **integrity** of the original, so
  model building is faster and feasible.
- Reduce columns, rows, or both.

```mermaid
flowchart TD
    A["Data reduction"] --> B["Dimensionality reduction<br/>(fewer attributes)"]
    A --> C["Numerosity reduction<br/>(fewer objects)"]
    B --> B1["Remove irrelevant attributes<br/>e.g. student ID for predicting GPA"]
    B --> B2["Remove redundant attributes<br/>carry the same information"]
    B --> B3["Attribute subset selection<br/>forward selection, backward elimination,<br/>decision-tree induction"]
    C --> C1["Histograms"]
    C --> C2["Clustering"]
    C --> C3["Sampling<br/>simple random with / without replacement,<br/>stratified"]
```

- **Forward selection** — start with an empty attribute set, add attributes one at a
  time, tracking performance; keep the best subset. **Backward elimination** works the
  other way, starting from all attributes.
- **Sampling** — use a representative sample that behaves almost like the full dataset.

#### Practical points from the live class
- ★ **Preprocessing is most of the work.** Roughly 80% of the pre-deployment model
  lifecycle (50–60% of it just feature engineering). Fitting a model is 2–3 lines
  (`fit(X_train, y_train)`, `predict(X_test)`) plus a grid search for hyperparameters;
  preparing the data is what takes time.
- ★ **Don't impute blindly** (`fillna` with any value, or the plain column mean).
  Example: cars priced Maruti 500K, Mercedes 5M, Maruti 600K, Mercedes *missing* — the
  column mean (~2M) would price a Mercedes like a mid-range car.
    - **Better: group-by-and-impute** — impute from the same group (Maruti average 550K,
      Mercedes average 6M from 5M and 7M).
    - **Dropping is the last resort:** `dropna(axis=0)` removes the *entire row* for a
      single missing cell, losing values of other (possibly important) variables.
    - **Categorical columns:** impute with the mode or a constant such as `"Not known"`
      (used for work class / occupation / native country, where the missingness looked
      random).
    - **If missingness is not random, it carries information.** E.g. a "sugar" test missing
      because the doctor didn't order it. Add an **`is_missing` flag (0/1)** instead of
      imputing and losing that signal.
- **Text standardisation:** convert all variants to one format so the system sees the
  right number of categories (`df.gender.unique()` goes from 6 values to 2). Typical steps
  for string columns: `astype(str)`, `str.strip()` (hidden leading/trailing spaces),
  regex replace of whitespace (`\s`) and special characters (`\W`), and
  upper/lower-casing.
- **Categorical encoding:** convert categories into numbers, e.g. male → 0, female → 1
  (the lecturer called this one-hot encoding; strictly, one-hot makes one 0/1 column per
  category, while mapping to a single 0/1 column is binary/label encoding — *added
  note*). For **high-cardinality** columns, group rare categories or use frequency-based
  encoding.
- **Why scale:** attributes with large raw values (e.g. `fnlwgt`, or a 6-digit PIN code)
  can look "more significant" to a model than small-range ones (age, hours per week) purely
  because of magnitude. Scaling puts them on a comparable range and reduces outlier
  effects.

| Method | Result |
|---|---|
| **Min-max** | maps values into 0 to 1 |
| **Standardisation (z-score)** | mean 0, standard deviation 1; most values fall roughly within −3 to +3, and values beyond are treated as outliers (*added note: no hard bounds, this is a rule of thumb*) |
| **Robust scaling** | uses the median and quartiles (IQR), so outliers barely affect it |

  Which one to use depends on the data.
- **Feature engineering** = creating new features from existing ones. Examples:
  `capital_net = capital_gain − capital_loss`; `is_long_workweek = 1 if hours_per_week
  ≥ 45 else 0`; a bank credit score (e.g. CIBIL) is a derived feature, not stored raw.
- **Data reduction in practice:** drop attributes that are unrelated to the target, and
  attributes highly correlated with each other (**multicollinearity**) — or combine them
  into one new attribute.
- **Integration** is done with joins (inner, left, right). If the join key itself has
  nulls, you must clean before integrating.
- **Splitting for modelling:** separate predictors `X` (all columns except the target) and
  target `y` (a pandas Series), then
  `train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)`.
    - `test_size=0.2` → 20% test, 80% train (here 39,028 train / 9,757 test rows).
    - `random_state` → any integer; makes the split **reproducible**.
    - `stratify=y` → keeps class proportions the same in both sets (matters when classes
      are imbalanced).

```mermaid
flowchart LR
    A["Profile the data"] --> B["Clean"]
    B --> C["Validate"]
    C --> D["Transform"]
    D --> E["Split train / test"]
    E --> F["Apply fitted<br/>transformations"]
    F --> G["Model"]
```

- ★ **Order is not fixed.** "There is no thumb rule in machine learning." The only firm
  rule: **data must be cleaned before it reaches the model**; cleaning is usually done
  first, but you can integrate first if the join keys are well established, and so on.
  Which order works best depends on the problem, so try variants and keep what gives the
  best model.
- **Debugging a poor model — check after every step.** If a model underperforms, suspect
  the preprocessing too (imputation, scaling, or their combination):
    - Compare the correlation between a predictor and the target **before and after**
      imputation — a big drop signals a bad imputation.
    - Use statistical tests (chi-square, ANOVA, Mann-Whitney U) to see whether a single
      variable or a combination affects the target.
    - Refine step by step (e.g. text: remove special characters → also standardise →
      more refined steps), measuring performance at each stage.
- **Project estimates:** consider the number of data sources and attributes, sanity checks
  per attribute, correlation/multicollinearity checks, feature selection (iterative
  trial and error), choosing KPIs, and later retraining (e.g. quarterly). The lecturer's
  rough first-model estimate: about 6–8 months without Gen AI, 2–3 months with it
  (assuming the team already understands the data and domain).
