---
title: "Lesson 4: Practical Data Analysis Steps"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 12: CI/CD for Data Pipelines</span> → Lesson 4: Practical Data Analysis Steps

---

# Practical Data Analysis Steps

*These two videos were part of this week's folder but cover general data analysis (pandas), not CI/CD. They are kept here as a short revision of cleaning steps that complement [Data Cleaning](../week-09-data-quality-and-join-optimization/lesson-01-data-cleaning.md).*

## Key Concepts

### 1. Why analyse data, and the four types
- Data analysis is essential for **decision making**: inspect data, **clean** it, **transform** it, **interpret patterns**. A model learns a pattern and predicts future values. Example: if you know tomorrow's demand for a biscuit is 100 units, you stock 100; stocking 50 loses 50 sales, revenue and profit.

| Type | Question | Example |
|---|---|---|
| **Descriptive** | What happened? | Sales fell last week |
| **Diagnostic** | Why did it happen? | Check traffic sources, device breakdown, user journey when website conversion drops |
| **Predictive** | What might happen next? | Forecast 100 sales tomorrow |
| **Prescriptive** | How can we make it happen? | If only 60 sales come, what actions bring it back to 100? |

---

### 2. The step-by-step workflow (Jupyter or Colab, pandas)
```mermaid
flowchart LR
    A["Import libraries"] --> B["Load data<br/>read_csv / read_json / read_excel"] --> C["Describe<br/>shape, head, tail, columns, info, describe"] --> D["Drop duplicates"] --> E["Fix types and special characters"] --> F["Handle missing values"] --> G["Handle outliers"]
```

| Step | pandas |
|---|---|
| Load | `pd.read_csv`, `pd.read_json`, `pd.read_excel` (Excel `.xlsx`); for CSVs with mixed delimiters, pass the separators you expect |
| Look | `df.shape`, `df.head()` (first 5 rows), `df.tail()` (last 5), `df.columns`, `df.info()` (types and non-null counts), `df.describe()` |
| Duplicates | `df.drop_duplicates(inplace=True)` |
| Types | `pd.to_numeric(df["col"], errors="coerce")` to turn strings into numbers; `df.replace(...)` to remove special characters |
| Missing values | `fillna` with mean, median or mode; **kNN imputer** as a smarter option; for categorical columns use the **mode** |
| Outliers | The **quantile (IQR) method** using the 25th and 75th percentiles; not every column needs treating |

- Added note: the transcript says "pd.toNumeric" and "Excel SX"; the correct names are `pd.to_numeric` and `.xlsx`. It also says the mode is "the maximum number in a column"; the **mode is the most frequent value**.
- Added note: the quantile rule is the IQR rule: lower = Q1 - 1.5 x IQR, upper = Q3 + 1.5 x IQR. Example: Q1 = 20, Q3 = 60 gives IQR 40, bounds -40 and 120.
- These steps are **cleaning and exploration only**, without feature engineering. After them comes **exploratory data analysis (EDA)**, including categorical values, the first step of a data science project.
