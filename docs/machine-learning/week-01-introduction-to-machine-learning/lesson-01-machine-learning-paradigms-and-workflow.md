---
title: "Lesson 1: Machine Learning Paradigms and Workflow"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 1: Introduction to Machine Learning</span> → Lesson 1: Machine Learning Paradigms and Workflow

---

# Machine Learning Paradigms and Workflow

## Summary
Machine Learning emerged because digitizing everyday physical experience generated
huge volumes of data, creating a need to extract patterns and knowledge from it. This
lecture traces that shift through four historical paradigms of discovery, defines ML,
and introduces two standard workflows for turning raw data into knowledge (KDD and
CRISP-DM), plus a business-intelligence view of the same journey. It then zooms into
**supervised learning** — learning from labelled data — covering its two flavors
(classification and regression) and the training/validation/test workflow used to
build and evaluate a model. It then covers **unsupervised learning** — finding hidden
patterns in unlabelled data — through its two main tasks, clustering and association
rule mining. Finally, it covers **practical considerations** — real-world challenges
(scalability, dimensionality, data quality, and more) that a machine learning pipeline
needs to handle beyond the core algorithms.

## Key Concepts

### 1. Foundations of Machine Learning

#### Why Machine Learning emerged
- Physical, real-world experiences are increasingly captured as digital data (sensors,
  transactions, clicks, images, etc.).
- This digitization → massive volumes of generated data.
- Volume alone isn't useful — the value is in finding patterns and extracting
  knowledge from that data, which is what ML/data science does.

#### The four paradigms of scientific discovery
Each era added a new way of generating knowledge, building on the previous one rather
than replacing it.

```mermaid
timeline
    title Paradigms of Discovery
    Before 1600 : Empirical Science : knowledge from direct observation of the world
    1600 - 1950 : Theoretical Science : knowledge from models and generalizing observations into laws/theories
    1950 - 1990 : Computer Science : knowledge from running simulations of models too complex to solve analytically
    1990 - Now : Data Science / ML : knowledge from uncovering patterns in massive, real-world datasets, often without a hand-built theoretical model first
```

#### Definition of Machine Learning
> The field of study that gives computers the ability to learn without being
> explicitly programmed.

- Contrast with classical programming: instead of hand-coding rules, the system infers
  rules/patterns from data.

#### KDD (Knowledge Discovery in Databases)
The classic pipeline for going from raw data to actionable knowledge.

```mermaid
flowchart LR
    A[Databases<br/>raw data] --> B[Data Integration]
    B --> C[Data Cleaning]
    C --> D[Data Warehouse]
    D --> E[Selection<br/>task-relevant data]
    E --> F[Data Mining]
    F --> G[Pattern Evaluation]
    G --> H[Knowledge]
```

- Each stage narrows and refines the data until only task-relevant, validated patterns
  remain as "knowledge."
- **Data Mining** here is the pattern-extraction step, not the whole pipeline.

#### CRISP-DM (Cross Industry Standard Process for Data Mining)
The most widely used industry framework for data mining/ML projects — organizes the
same idea as KDD around 5 phases.

```mermaid
flowchart TD
    A[Business Understanding] --> C[Prepare Data]
    B[Data Understanding] --> C
    C --> D[Building Model<br/>using Algorithms]
    T[Training Data] --> D
    D --> E["Applying Model &<br/>Performance Evaluation"]
    Te[Test Data] --> E
    E --> F[Deployment]
    F --> G[Knowledge and Actions]
```

| Phase | Stage(s) | What happens |
|---|---|---|
| 1. Prior Knowledge | Business Understanding, Data Understanding | Understand the problem and the data available before touching a model |
| 2. Preparation | Prepare Data | Clean/transform data into a usable form |
| 3. Modeling | Building Model using Algorithms | Train models using training data |
| 4. Application | Applying Model and Performance Evaluation | Evaluate the model against test data |
| 5. Knowledge | Deployment → Knowledge and Actions | Deploy the model and act on what it produces |

- Why it matters: gives teams a repeatable, industry-standard checklist so an ML
  project doesn't skip straight from data to model without understanding the business
  problem first.

#### The Business Intelligence (BI) view
Same overall journey (data → decisions) but framed by *who* does each step and *how
much value* each layer adds — shown as a pyramid, increasing potential to support
business decisions as you go up.

```mermaid
flowchart TD
    A["Data Sources (DBA)<br/>raw data from files, web, DBs"] --> B["Data Exploration (Data Analyst)<br/>statistical summary, querying & reporting"]
    B --> C["Data Mining (Data Analyst)<br/>information discovery / discovering new information"]
    C --> D["Data Presentation (Business Analyst)<br/>visualization techniques"]
    D --> E["Decision Making (End User)<br/>using insights to make business decisions"]
```

- Why it matters: connects the technical pipeline (KDD/CRISP-DM) to organizational
  roles — a DBA, data analyst, business analyst, and end user each own a layer, and
  value/decision-support potential increases as data moves up the pyramid.

#### Types of data used in ML
- **Structured** — fits a fixed schema (e.g. relational tables).
- **Unstructured** — no fixed schema (e.g. free text, images).
- **Time-variant data** — values change over time.
- **Advanced/specialized data types:**
    - **Data stream & sensor data** — continuous, high-velocity data from sensors/IoT.
    - **Time series & sequence data** — ordered observations over time.
    - **Spatial and spatio-temporal data** — location-based, e.g. GPS tracking data.
    - **WWW (web) data** — data generated by/on the web.

#### How machines learn: prediction vs. description
Two fundamental approaches to machine learning, split by whether the "correct answer"
is known in advance.

| | Prediction Methods (Supervised Learning) | Description Methods (Unsupervised Learning) |
|---|---|---|
| Goal | Predict an unknown value | Find interesting, human-interpretable patterns that describe the data |
| How | Learns from examples where the "correct answer" is already known | Explores the data on its own, without any "correct answers" |

#### Practical points from the live class
- **Why machines should learn:** huge volumes of data are generated (one Mumbai–Delhi
  flight, ~2 hours, produces over 1 GB of sensor data), humans can't remember or process
  it, and discarding it wastes it. Storage, cloud computing and distributed processing
  make large-scale analysis possible. Like a calculator, let the machine do what it is
  better at.
- **Data → information → knowledge:** e.g. millions of UPI transactions → payment
  patterns and categories → knowledge the machine retains and reuses (e.g. a purchase
  triggers recommendations of similar items).
- ★ **Machine learning = learning from historic data and applying it to future data.**

```mermaid
flowchart TD
    A["AI<br/>machines that think like humans"] --> B["Machine learning<br/>learns from data"]
    B --> C["Deep learning<br/>complex ML: CNN, RNN, LSTM, GRU"]
    C --> D["Generative AI<br/>transformers: encoder / decoder,<br/>softmax probabilities → tokens"]
    D --> E["Agentic AI<br/>LLM-based agents doing<br/>repetitive tasks, e.g. writing code"]
```

- **End-to-end ML lifecycle:**

```mermaid
flowchart LR
    A["Define business problem"] --> B["Collect data"]
    B --> C["Prepare data<br/>clean + transform"]
    C --> D["Feature engineering"]
    D --> E["Train models"]
    E --> F["Evaluate"]
    F --> G["Deploy"]
    G --> H["Monitor<br/>and retrain"]
```

    - Data collection is often unnecessary at established organisations (data already
      exists) but is a task in itself at startups.
    - Which transformations you apply depends on the model.
    - **Feature engineering** = creating new features from existing ones. Example: a credit
      score (CIBIL) is calculated from income, delinquencies, loan amount, and EMI payment
      history; it isn't a raw attribute.
    - **Monitoring is not optional** after deployment: a model that is no longer watched
      can start giving wrong outputs. Retraining happens periodically.
- **Raw data can't be trusted → data quality check (DQC):** e.g. a heart rate of 10,000
  in healthcare data, or a name where a PIN code should be (data-entry errors). Checking
  missing values, outliers and differing ranges is the data analyst's job; creating
  features is the modeller's.
- **Integrate first or clean first?** There is no rule; either order works. Cleaning
  before integrating means treating each source table separately; the effort is
  roughly the same. But the **join keys must be reliable**: nulls in them make the join
  fail and records drop.
- **More data types:**

| Type | Examples |
|---|---|
| Structured | tabular — Excel, CSV |
| Semi-structured | JSON, XML, logs |
| Unstructured | images, audio, video |
| Time series | stock prices (values stamped against time) |
| Streaming | live data, e.g. a payment appearing in your app the moment it succeeds |
| Multimodal | a combination of types, often stored in NoSQL |

- **Data leakage:** accidentally "spoon-feeding" the model information it wouldn't have
  on unseen data, so it looks good in testing but performs poorly in reality. A reason
  model performance drops; relevant when evaluating models.

---

### 2. Supervised Learning

#### Definition and types
- **Definition:** learning from labelled data — each training example has a known
  correct answer, called a **class label**.
- Why it matters: this is the "prediction methods" branch above — the model's job is
  to generalize from labelled examples to predict the label/value of unseen data.
- Two types: **classification** (predicts a category) and **regression** (predicts a
  numerical value).

A training set is a set of attributes plus the class label/target to predict; the
goal in both cases is to predict that target for an unseen record (not part of the
training set) as accurately as possible.

| | Classification | Regression |
|---|---|---|
| Predicts | A category/class from a **finite** set of possible values | A **continuous** numerical value |
| Examples | rain/no rain, churn/no churn, news article category, dog vs. cat in an image | house price, petrol price, gold price, sales next year, stock price tomorrow, wind velocity and temperature |
| Real-world use cases | Credit card fraud detection, direct marketing, churn detection (stay or leave the platform) | Sales forecasting, price prediction |
| Evaluation metric(s) | Accuracy, precision | Mean Absolute Error (MAE) |

#### Training / Validation / Test workflow
How a supervised model is built and evaluated without "cheating" by testing on data
it was trained on.

```mermaid
flowchart TD
    A[Train Model on Training Set] --> B[Evaluate Model on Validation Set]
    B -->|Tweak model according to results| A
    B --> C[Pick model that does best on Validation Set]
    C --> D[Confirm results on Test Set]
```

- **Training set:** used to fit the model.
- **Validation set:** used to evaluate and tweak the model (e.g. choosing
  hyperparameters or comparing candidate models) without touching the test set.
- **Test set:** held out until the end, used once to confirm the chosen model's
  real-world performance.
- Why it matters: prevents overfitting to a single dataset — tweaking decisions happen
  on the validation set, so the test set gives an unbiased final performance estimate.

#### Practical points from the live class
- **Four learning paradigms:** supervised, unsupervised, semi-supervised, reinforcement.
  **Reinforcement learning** learns from feedback: the model's responses are checked
  (with human intervention, e.g. for a chatbot given grammatically incorrect or noisy
  input) and it is **penalised** when the response is wrong, so it improves.
  Post-deployment monitoring and feedback is one way this happens.
- **Supervised example (anti-money-laundering):** from age, monthly spend and transaction
  count (predictors), predict whether a transaction is fraudulent (target variable).
  Banks' AML teams build such models to catch fraud, terrorist funding and other illegal
  activity. Historic data trains the model; each future transaction's attributes go in and
  a fraud / not-fraud label comes out.
- **Classification vs regression, by target:** categorical target (fraud: yes/no) →
  classification; numeric target (price of a 2BHK flat, car, property) → regression.
- **Validation set is mainly for hyperparameter tuning** (including cross-validation);
  once the best hyperparameters are found, check on the test set. How much data to hold
  out depends on volume: with plenty of data, a smaller share is enough for validation
  and testing (e.g. around 20% held out); with scarce data you need to be more careful.
- **More metrics:**
    - Classification: accuracy, precision, recall, **F1 score** (harmonic mean of
      precision and recall), **ROC AUC** (true positive vs false positive rate), **PR
      AUC**.
    - Regression: **MSE, RMSE, MAPE** (mean absolute percentage error), alongside MAE.
    - *(Added note: the lecturer described recall as "correct negative predictions"; it is
      actually the share of **actual positives** that were found, `TP / (TP + FN)`.)*
- **Underfitting vs overfitting:** the model should capture the **pattern** in the data,
  not the individual data points. Detect it by comparing training and test performance:
  high train accuracy but low test accuracy → **overfitting**; low train accuracy →
  **underfitting**. **Regularisation (L1, L2)** reduces overfitting; mainly used with
  regression models (covered later).

---

### 3. Unsupervised Learning

#### Definition
- No labels and no correct answers in the data.
- Goal isn't prediction — it's finding hidden patterns and structure in the data
  (knowledge discovery).
- This is the "description methods" branch from the prediction vs. description table
  in Foundations of Machine Learning above.

#### Clustering vs. association rule mining

| | Clustering | Association rule mining |
|---|---|---|
| Goal | Group data points so points within one cluster are similar to each other, and points in different clusters are dissimilar | Find relationships between variables, producing dependency rules that predict an item's occurrence from other items occurring in the same transaction |
| How | Minimize intra-cluster distance, maximize inter-cluster distance (distance is inversely proportional to similarity) | Mine transaction data for dependency patterns between items |
| Real-world use cases | News grouping, stock market analysis (stocks that move up/down together), market segmentation | Marketing and sales promotion (e.g. if samosa is bought, coke is also likely to be bought), supermarket shelf management, inventory management |

#### Practical points from the live class
- **Without a target variable the model segregates rather than predicts.** Customer
  segmentation example: from spending patterns and visit counts, cluster customers into
  e.g. young / low income, middle-aged / medium income, older / high income; management
  then rolls out different offers per segment (market segmentation).
- **Association rule mining:** checks how often items occur together (bread and milk,
  bread and jam) using **support, confidence and lift**. Supermarkets place related items
  (e.g. bakery items near bread) on shelves accordingly.

---

### 4. Practical Considerations in Machine Learning

#### Real-world challenges
A machine learning pipeline needs to hold up against practical, real-world conditions
beyond just picking a good algorithm.

- **Scalability** — the pipeline should handle exponentially growing data, with
  efficient processing and memory usage.
- **Dimensionality** — a high number of features means the model has to cope with
  more features; the data required to support them grows exponentially with the
  number of features, and more features also lead to sparsity.
- **Complex & heterogeneous data** — data arrives from various sources and mixed
  types (audio, video, sensors); the pipeline should handle this complexity
  effectively and efficiently.
- **Data quality** — noise, inconsistencies, and missing values are common; the
  pipeline should handle these data quality issues.
- **Data ownership & distribution** — sharing and integrating data from different
  sources raises both political and technical challenges that the pipeline should
  handle.
- **Privacy preservation** — PII must be stored ethically and legally in a protected
  environment (e.g. in line with GDPR).
- **Streaming data** — the pipeline should be able to handle continuous, streaming
  data, not just static batches.

#### Practical points from the live class
- **Algorithm landscape (roadmap for the course):**

| Family | Examples |
|---|---|
| Linear models | linear regression, logistic regression |
| Tree-based | decision tree, random forest, ensembles, boosting |
| Instance-based | k-nearest neighbours |
| Probabilistic | Naive Bayes, Bayesian classifiers |
| Neural networks | artificial, convolutional (images), recurrent (language) |
| Clustering | k-means, DBSCAN, hierarchical |
| Dimensionality reduction | PCA, t-SNE |

  Deep learning adds CNNs (image detection/creation), RNNs (language), transformers
  (encoder–decoder structure behind large language models) and foundation models. The
  course uses **Python**; MLOps/deployment is not covered in depth.
- **Interpretability and "black box" models:** simple models (e.g. linear regression) are
  transparent: you can reproduce their outputs. Complex models (random forest, deep
  neural networks) are effectively **black boxes**: you can see inputs and outputs but
  not exactly why a prediction was made. If you don't understand the output, you can't
  understand the model, so interpretability is a challenge. ("Black box" is an
  informal teaching term, not a formal ML term.)
- **Scalability:** a model should work on limited and on very large data alike.
  **Heterogeneous sources** have different distributions; models should cope with them
  and with noisy data.
- **MLOps** = the whole lifecycle including post-deployment: data management, validation
  and testing, deployment (e.g. ChatGPT is usable because it's deployed in an
  environment), then monitoring and feedback.
- **Modern AI components:** embeddings, vector search and **RAG (retrieval-augmented
  generation)**. Typical flow:

```mermaid
flowchart LR
    A["User question"] --> B["Convert to embedding<br/>(vectorisation)"]
    B --> C["Select relevant documents"]
    C --> D["Language model runs"]
    D --> E["Probabilities → answer generated"]
```

  Also: multi-agent AI, chatbots, predictive dashboards, automation, and **responsible
  AI** (models penalised for offensive output on sensitive topics).
- **Integrated case study — loan fraud / default model:** historic loan data (loan amount,
  date and time, merchant details, location, payment method, customer history — often
  hundreds of attributes); some customers defaulted, some paid regularly, some were
  delinquent (paid EMI after the due date and were penalised). A supervised model or
  neural network outputs a **probability** (e.g. 92% fraud, 8% not fraud), and the
  application is classified from it.
    - Background: Lehman Brothers collapsed in 2008 after lending without collateral;
      afterwards the Basel committee pushed banks to adopt stricter, forward-looking
      fraud/risk models. A bank accepts occasionally refusing a genuine customer rather
      than repeating that outcome. Banks' **credit risk analytics** teams build these.
