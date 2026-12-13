---
title: "Lesson 1: Linear Regression"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 8: Regression</span> → Lesson 1: Linear Regression

---

# Linear Regression

## Key Concepts

### 1. Introduction to Regression

#### Classification vs regression
- Both are **supervised learning**: the data has inputs `X` and the correct answer `Y`, and we learn the mapping from `X` to `Y`.
- The only difference is the **type of `Y`**.

| | Classification | Regression |
|---|---|---|
| Predicts | a **class label** (finite, fixed set) | a **continuous number** |
| Number of possible answers | small (2, 3, ...) | infinite |
| Examples | spam / not spam, cat / dog / fish, pass / fail | house price, gold price, temperature, exam score, stock value |

- Regression output can be anything from minus infinity to plus infinity. Classification (e.g. logistic regression) outputs a **probability between 0 and 1** and then a class.

#### What regression does
- **Goal**: given input features `X` (one or many), predict a continuous target `Y`. Regression is a **prediction engine**.
- We need a function `F` (the **hypothesis function**, also written `h(x)`) so that `F(x)` is as close as possible to the true `y`. The best `F` is the one with the **minimum error**.
- Example: living area → house price. Row 1: 2104 sq ft → 400. Row 2: 1600 sq ft → 330. The model learns the mapping, then predicts the price for a size it has never seen (say 5000).

```mermaid
flowchart TD
    A["Original data (X, Y)"] --> B["Split"]
    B --> C["Training data"]
    B --> D["Test data"]
    C --> E["Learning algorithm builds<br/>hypothesis function F(x)"]
    E --> F["Give F the test inputs"]
    D --> F
    F --> G["Predicted y-hat"]
    G --> H["Compare with true y:<br/>the difference is the error"]
```

#### Linear hypothesis: fit a line
- If we **assume** the relationship between `x` and `y` is linear, `F` is a straight line:

`h(x) = θ0 + θ1·x`  (the school form is `y = mx + c`)

| Symbol | School name | ML name | Meaning |
|---|---|---|---|
| `θ0` | `c` | **intercept** (bias) | where the line cuts the y-axis |
| `θ1` | `m` | **slope** (coefficient, weight) | how much `y` changes when `x` goes up by 1 |

- `θ0` and `θ1` are the **parameters**. Learning = finding the best values.
- Many lines can be drawn through the same points. Which one is best? **The one with the minimum error.**
- Example: age → salary. Plot the points, fit a line, and read off the salary for age 45.

#### One feature vs many features

| | Simple linear regression | Multiple linear regression |
|---|---|---|
| Predictors | **one** feature `x` | **many** features `x1, x2, x3 ...` |
| Equation | `y = θ0 + θ1·x1` | `y = θ0 + θ1·x1 + θ2·x2 + θ3·x3` |
| Picture | a **line** | a **plane** (2 features) or **hyperplane** (more) |

- House price depends on living area **and** bedrooms **and** location, so we need one `θ` per feature.

#### Practical points from the live class
- **Problem statement**: the model must **extract the relationship** between the predictors and the target, for example how size, bedrooms and location score each affect price, and how they affect it in combination. No human can memorise every price.
- **Predictor** (independent) variables are the inputs; the **target** (dependent) variable is what we predict.
- **Coefficient = weightage.** Its size shows how much importance the model gives that variable. The **intercept** is where the line meets the y-axis.
- **Typical uses**: house price, salary, temperature, gold price, sales forecasting.
- **Stock prediction is not plain linear regression.** It uses **time series** (trend, seasonality, cycles) with methods such as **ARIMA** (AutoRegressive Integrated Moving Average), which extend the linear idea.

> **Added note:** the lecture says "multiple target variables" in one place. The correct term is **multiple predictor variables and one target variable**.

##### Q&A: coefficients vs SHAP, and negative coefficients
- ★ **Bigger coefficient = more important feature** (when features are on the same scale). SHAP and random-forest feature importance give essentially the same ranking.
- **Explaining to stakeholders**: do not explain gradient descent. Say *"the model gives location the highest weight, so price is most sensitive to location"*. A unit change in a feature changes the prediction by its coefficient, holding the others fixed.
- ★ **A negative coefficient does not mean "unimportant".** It means an **inverse relationship** (price up → sales down). A **tiny** coefficient is what suggests little effect.
- If a sign **contradicts business sense** (price goes up, sales go up), **investigate**: a hidden or confounding variable, an interaction, a feature that was not scaled, or skewed data may be the cause. This is where **subject-matter experts (SMEs)** step in.

> **Added note:** "tiny" is only meaningful when features are on a comparable scale. A coefficient of 0.0009 on a feature measured in millions can still matter a lot. Compare coefficients **after scaling**.

---

### 2. The Cost Function for Linear Regression

#### Why we need a cost function
- A **cost function** (also **loss** or **error function**) measures the **penalty** when the model predicts wrongly. It is how we tell which line is best.
- **Prediction error** for one point = predicted value minus actual value. Example: the model predicts 104, the truth is 103 → error 1. On the graph it is the **vertical distance** from the point to the line.
- A perfect line has error 0, but in the real world points never sit exactly on the line.

#### From one error to a total error
```mermaid
flowchart TD
    A["Error of one point<br/>(predicted − actual)"] --> B["Just add them all up?"]
    B --> C["No: + and − errors cancel,<br/>a bad model can total 0"]
    C --> D["Option 1: sum of ABSOLUTE errors<br/>(ignore the sign)"]
    C --> E["Option 2 (preferred): sum of SQUARED errors"]
    E --> F["Divide by number of points<br/>= mean squared error (MSE)"]
```

★ **Why squared error is the standard choice**
1. **No cancelling**: squares are always positive.
2. **Big mistakes cost much more**: an error of 2 costs 4, an error of 20 costs 400.
3. **Differentiable**: smooth, so it is easy to find the minimum with calculus.

#### The cost function
With `m` data points and the line `h(x) = θ0 + θ1·x`:

`J(θ0, θ1) = (1 / 2m) · Σ ( h(x) − y )²`

- It is the **mean squared error**; the extra `2` in `2m` is only there to make the derivative tidy.
- The model's two tunable knobs are `θ0` (intercept) and `θ1` (slope). **Learning = choose the `θ0`, `θ1` that make `J` as small as possible.**

#### The shape of the cost function
- **Fix `θ0`, vary only `θ1`**: plotting `J` against `θ1` gives a **U-shaped curve** (a parabola). The bottom of the U is the best slope. A poor line sits high on the curve, the best line at the bottom.
- **Vary both `θ0` and `θ1`**: `J` becomes a **bowl-shaped surface**. The surface is **convex**, so it has **one global minimum** and no other traps. The `θ0`, `θ1` at the bottom of the bowl give the best-fit line.

#### Two ways to find the best θ
| Closed-form solution | Iterative solution |
|---|---|
| solve directly with an equation | start somewhere and improve step by step |
| | **gradient descent** (next topic) |

#### Practical points from the live class
- ★ The same idea in the lecturer's words: infinitely many lines can pass through a scatter of points. Compare any **three** lines: one too steep (`y` jumps for a tiny change in `x`), one flat (`y` ignores `x`), and one that follows the pattern. The model picks the third **by calculation, not by eye**: it computes the residual for every point and keeps the line with the **smallest cost**.
- **Residual** = the prediction error of one observation. Example: the true price is 95 lakh and the model says 94.5 lakh → the residual is 0.5 lakh (₹50,000).
- Small residuals on the **test data** suggest the model will do well on **unseen data**.
- Analogy: A makes 70% errors, B 50%, C 10%. For a critical job you pick C. The best line is the one with the lowest error in the same way.

> **Added note:** the videos define error as *predicted − actual*; many books use *actual − predicted* for the residual. After squaring, the cost is identical.

---

### 3. Optimization with Gradient Descent

#### The hill analogy
- You stand on the side of a hill and want to reach the bottom as fast as possible. The hill is the **cost surface**, the bottom is the **minimum**.
- Strategy: **look around → find the steepest downhill direction → take a small step → repeat** until you reach the bottom.

```mermaid
flowchart TD
    A["Start at a random θ0, θ1"] --> B["Compute the slope<br/>(partial derivatives of J)"]
    B --> C["Step in the OPPOSITE direction<br/>of the slope, size set by α"]
    C --> D{"Reached the bottom?<br/>(steps have become tiny)"}
    D -->|"no"| B
    D -->|"yes"| E["Stop: best θ0, θ1 found"]
```

- The **gradient** (made of partial derivatives) points **uphill**, so we move along the **negative gradient** to go **downhill**.
- `∂J/∂θ0` tells us how the cost changes with a small tweak of `θ0`. `∂J/∂θ1` does the same for `θ1`.

#### The update rule
`θj := θj − α · ∂J/∂θj`  (for `j = 0` and `j = 1`)

- If the slope at your position is **negative** (curve falling to the right) → subtracting a negative number moves you **right**.
- If the slope is **positive** → you move **left**. Either way you go towards the minimum.

> **Added note:** for the squared-error cost above, the two slopes work out to `∂J/∂θ0 = (1/m) Σ (h(x) − y)` and `∂J/∂θ1 = (1/m) Σ (h(x) − y) · x`.

#### `α`: the learning rate
| α too small | α just right | α too large |
|---|---|---|
| tiny steps, **very slow** to reach the bottom | reaches the bottom in a reasonable number of steps | steps overshoot and **bounce across the valley**; may never settle |

- `α` is a **hyperparameter** (set by us, not learned). It can be tuned with **grid search and cross-validation**.

#### Update both parameters together
- ★ **Compute both partial derivatives first, then update `θ0` and `θ1` simultaneously.**
- Wrong way: update `θ0`, then use the new `θ0` to compute the step for `θ1`.

#### Summary
- Gradient descent is an **iterative optimisation algorithm** that minimises the cost function by repeatedly stepping **against the gradient**.
- `α` controls the **step size**.

#### Practical points from the live class
- Watch the dot: the **first steps are big** and the **steps shrink** near the minimum, because the slope flattens, so `α · slope` becomes small.
- **When it stops**: when the point barely moves between iterations. The `θ` values at that point are the coefficients, and they define the **line of best fit**.
- Gradient descent is why nobody can say "why exactly 3.5?": the number comes out of the optimisation, not a hand-written rule.
- For the maths behind convergence, the lecturer offered to share research papers (the notes here keep to the intuition).

---

### 4. Preparing Data and Checking Assumptions

*(Covered in the live class; the recorded videos do not go into these.)*

#### Assumptions of linear regression (a common interview question)
| Assumption | Meaning |
|---|---|
| **Linearity** | the target really changes linearly with the predictors; if the pattern is curved, a line will not capture it |
| **Independence** | observations are independent of each other |
| **Constant variance** (homoscedasticity) | the spread of the residuals stays **stable** across the fitted values; it should not grow as values grow |
| **No multicollinearity** | predictors should not be strongly correlated with each other |

> **Added note:** multicollinearity mainly makes the **coefficients unstable and hard to interpret**. The lecture also links it to overfitting; removing one of two overlapping features can help a model generalise, as in the demo below.

#### Prepare features before fitting
```mermaid
flowchart LR
    A["Raw data"] --> B["Check missing values,<br/>duplicates, inconsistencies<br/>then impute"]
    B --> C["Encode categorical<br/>variables as numbers"]
    C --> D["Scale features to a<br/>common range"]
    D --> E["Train / test split"]
    E --> F["Fit model, evaluate on test set"]
```

- **Encoding**: a categorical column cannot go into the model as text. Use **one-hot encoding** (`pd.get_dummies`), categorical encoding or frequency encoding. One column becomes several 0/1 columns.
- ★ **Scaling**: if size is in thousands and bedrooms is 1 to 5, the model may treat size as far more important just because its numbers are big. **Min-max** or **standardisation** puts everything on a common range, so coefficients can be compared fairly.

> **Added note:** scaling is essential when training with gradient descent and when you want to compare coefficients. Plain least-squares predictions do not change with scaling.

---

### 5. Evaluating a Regression Model

*(Covered in the live class; the recorded videos only introduce mean squared error.)*

| Metric | Formula in words | Notes |
|---|---|---|
| **MAE** (mean absolute error) | average of the **absolute** difference between predicted and actual | same unit as the target |
| **MSE** (mean squared error) | average of `(predicted − actual)²` | punishes big errors; unit is squared |
| **RMSE** (root mean squared error) | square root of MSE | back in the target's unit |
| **R²** (R-squared) | share of the variation in the target explained by the predictors | usually **0 to 1**; **higher = better fit** |

- ★ **MAE, MSE and RMSE have no universal "good" threshold.** Smaller is better, but "small" depends on the target's scale. **R²** is easier to judge: 0.95 means the model explains about 95% of the variation.
- Other metrics mentioned: **MAPE** (mean absolute percentage error) and **adjusted R²**.
- Classification used the confusion matrix, precision, recall, F1 and AUC. Regression uses the error metrics above to measure the size of the residuals.

> **Added note:** on **test** data R² can be negative if the model is worse than simply predicting the mean.

---

### 6. Hands-On: Linear Regression in Practice

*(Covered in the live class; the recorded videos do not go into this.)*

#### Workflow
```mermaid
flowchart TD
    A["Define the prediction target"] --> B["Explore the data"]
    B --> C["Split into train and test"]
    C --> D["Train a baseline model"]
    D --> E["Evaluate on the test data"]
    E --> F["Improve: remove correlated features,<br/>tune, compare"]
```

#### Demo: 50 Startups dataset
- **Columns**: R&D spend, administration spend, marketing spend, state, **profit** (the target).
- **Explore**: shape, summary statistics, missing values, then **scatter plots** of each predictor against profit.
    - **Marketing spend vs profit**: clear upward relationship.
    - **R&D spend vs profit**: upward trend, somewhat curved.
    - **Administration spend vs profit**: almost no relationship (a flat line) → a **weak predictor**.
- **Average profit by state**: highest in Florida, then New York, lowest in California. The state counts were fairly balanced.
- **Prepare**: one-hot encode `state` (3 new columns), split into `X` and `y`, **train-test split**, then **min-max scale** to the 0 to 1 range.
- **Fit**: `LinearRegression().fit(X_train, y_train)`. Check `.intercept_` and `.coef_` (one coefficient per feature, 6 in total here). Predict on the test set and compute MSE, RMSE and R².
- **Correlation heat map**: marketing spend and R&D spend are correlated at about **0.72**. Removing marketing spend and refitting raised the test **R² from about 0.934 to 0.947** (a gain of about 1.3%). So the model explains roughly 95% of the variation.
- With **many** features, plot the correlation heat map to see which features relate to the target and which overlap each other.

> **Added note:** 0.72 is only a moderate correlation, and the R² gain is small, so treat this as an illustration rather than proof. Always confirm on a held-out test set.

#### Q&A: why did the projection drop from 5% to 4.5%?
A monthly regression model (80 to 90 features) now projects 0.5 points lower. Stakeholders ask why.

```mermaid
flowchart TD
    A["Projection dropped"] --> B["Step 1: did the DATA change?<br/>compare feature distributions with<br/>the previous run (descriptive statistics)"]
    B --> C{"Any key feature changed sharply?"}
    C -->|"yes"| D["List those features, check<br/>their link to the target"]
    C -->|"no"| E["Step 2: did the RELATIONSHIP change?<br/>is the new data related to the<br/>target differently than in training?"]
    E --> F["Look for outliers or unusual<br/>records and involve domain experts"]
```

- Start with the **most important features** (say the top 10) and look for a sharp rise or fall.
- There is **no shortcut tool**: the investigation needs understanding of the data. (The lecturer noted that an LLM connected to the data source could speed this up.)
- Two possible causes: the **data distribution** changed, or the **relationship** between a feature and the target changed (for example, new outliers where a small property has a very high price).

#### Tips for the assignment
- For every change made to the data (**imputation, capping, wrangling**), add a short **impact assessment**: how many records were affected and what changed.
- Exploration alone does not need this, but any modification does.
