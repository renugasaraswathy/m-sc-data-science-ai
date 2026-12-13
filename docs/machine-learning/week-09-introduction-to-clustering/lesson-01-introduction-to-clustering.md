---
title: "Lesson 1: Introduction to Clustering"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 9: Introduction to Clustering</span> → Lesson 1: Introduction to Clustering

---

# Introduction to Clustering

## Key Concepts

### 1. What Is Clustering?

#### The idea
- **Clustering** = given a set of data points, find **groups (clusters)** so that:
    - points **inside** a group are **very similar** (homogeneous) → **high intra-cluster similarity**
    - points in **different** groups are **very different** → **low inter-cluster similarity**
- The aim of every clustering algorithm is to find the **natural groups** in the data. This is hard to do in practice.
- Points that fit no group are **outliers** (far from every cluster).

```mermaid
flowchart LR
    A["Unlabelled data points"] --> B["Clustering algorithm"]
    B --> C["Cluster A"]
    B --> D["Cluster B"]
    B --> E["Cluster C"]
    B --> F["Outliers<br/>(belong to no cluster)"]
```

#### Supervised vs unsupervised
- Clustering is **unsupervised learning**: **no class label, no answer key**, only features and their values. The job is to find the **inherent pattern** in the data.
- The other unsupervised family in this course is **association (rule) mining**.

| | Supervised (classification) | Unsupervised (clustering) |
|---|---|---|
| Labels | **needed** (class label / target) | **none** |
| Goal | learn a boundary that separates the classes | find natural groups from similarity |
| Example | spam vs not spam | customer segmentation by purchase behaviour |
| How it works | learn a function from training data and labels | statistical **similarity computation** between points |

#### Why clustering is hard: "similar" depends on the question
- Take five students. Group them by **department** → one grouping. By **gender** → a completely different grouping. By **hostel** or **year** → different again.
- The **same data** gives different groups depending on **which similarity you care about**, so we often must **say which attribute or criterion defines similarity**.
- Two pictures (a face and a dog) can be similar in structure and dissimilar in species. Similarity is always "similar in what way?"

#### Applications
| Application | How clustering is used |
|---|---|
| **Document clustering** (Google News, plagiarism checks) | turn each article into a **term / frequency vector** (rows = articles, columns = word counts), find the similarity between articles (1 = identical, 0 = no shared words), group similar ones |
| **Customer / market segmentation** (Amazon) | plot customers on income vs annual spending, find groups such as *high income, high spend* or *high income, low spend*, then target a new product (say, a premium phone) at the right group |
| Other domains | marketing, biology, image processing, social networks, search engines, telecom, astronomy, organising compute clusters |
| **Helping other ML tasks** | **create class labels** (name each cluster A, B, C); **data reduction** (cluster sampling) |

#### Practical points from the live class
- Supervised techniques so far (logistic and linear regression, decision tree, ensembles) all have **predictors and a target**, and build an **equation** that predicts the target. In unsupervised learning **there is no target**, so there is **no classification or regression and no such equation**.
- What happens instead: data are plotted in an **n-axis (n-feature) space** and split into **K groups based on how close the points are**, without any labels.
- ★ **The mall example**

| Customer | Items bought | Bill |
|---|---|---|
| 1 | 5 | ₹1,000 |
| 2 | 6 | ₹900 |
| 3 | 1 | ₹50,000 |
| 4 | 1 | ₹55,000 |

Customers **1 and 2** are close together (about ₹150 to 200 per item): *wise spenders*. Customers **3 and 4** are close together (one very expensive item each): *high spenders*. The two groups are far apart.

- A mall opening a **luxury outlet** (products from ₹40,000) would target customers 3 and 4.
- With 4 customers you can see this by eye; with **millions** of points you need an **algorithm**.
- ★ **Nearby points = similar points.** Whatever the algorithm, the baseline idea is to **group nearby points into one cluster**.
- **Clustering vs classification**: *predict whether a customer will subscribe* → classification. *Group customers by behaviour* → clustering.

---

### 2. Types of Clustering and Types of Clusters

#### Clustering is ambiguous
- Look at one data set: is it **2** clusters, **4** or **6**? All answers can be right, depending on the **level of abstraction** (zoomed out → few clusters, zoomed in → many).
- So there are two sources of ambiguity: **which similarity** you use (topic 1) and **what level of detail** you want.
- Questions every clustering algorithm has to answer: how many clusters? how big is each? should a big cluster be split or small ones merged? how are outliers handled?

#### Five ways to describe a clustering method
```mermaid
flowchart TD
    A["Clustering ideas"] --> B["Membership<br/>hard vs soft"]
    A --> C["Partitioning<br/>flat vs hierarchical"]
    A --> D["Similarity<br/>distance vs connectivity"]
    A --> E["Execution<br/>sequential vs simultaneous"]
    A --> F["Type of cluster found<br/>centre-based, well separated,<br/>contiguous, density-based"]
```

##### Hard vs soft clustering
| | Hard clustering | Soft clustering |
|---|---|---|
| Membership | each point belongs to **exactly one** cluster | a point can belong to **several** clusters |
| Clusters | **non-overlapping** subsets | clusters **can overlap** |
| Extra controls | none | **degree** = the maximum number of clusters one point may join; **strength of association** = how strongly the point belongs to each (point A may belong to C1 and C2 but be closer to C1) |
| Examples | k-means, hierarchical | Gaussian mixture models |

##### Flat (partitional) vs hierarchical clustering
| | Flat / partitional | Hierarchical |
|---|---|---|
| Structure | **one level** of non-overlapping clusters; boundaries do not cross | **nested** clusters in a tree called a **dendrogram** |
| Number of clusters | must be given **in advance** (k-means) | not fixed in advance; cut the tree where you like |
| Example | **k-means** divides `N` points into `K` sets | agglomerative, divisive |

- **Hierarchy example**: Earth → continents → Asia → India → states (Goa, Uttar Pradesh, Rajasthan) → districts (North Goa, South Goa). North Goa and South Goa are in the **same** Goa, India, Asia and Earth clusters. North Goa and Noida share only the India, Asia and Earth clusters. One point belongs to many clusters at different levels.

```mermaid
flowchart TD
    A["Bottom-up: agglomerative<br/>start with every point as its own cluster,<br/>merge the most similar ones"] --> C["Dendrogram<br/>records every merge or split"]
    B["Top-down: divisive<br/>start with one big cluster,<br/>split by dissimilarity"] --> C
```

##### Similarity: distance or connectivity
- **Distance-based**: close points are similar, far points dissimilar.
- **Connectivity-based**: if points are **connected**, they join one cluster **however far apart**; unconnected points stay apart even when close.

##### Sequential vs simultaneous
- **Sequential**: the algorithm runs in ordered steps that cannot overlap. **k-means** has 4 steps run one after another.
- **Simultaneous**: some steps can run **in parallel**. Recall **bagging** (bags and models can be built in parallel) vs **boosting** (nothing can be parallelised).
- *Homework from the lecture*: find a clustering algorithm that can run in a simultaneous fashion.

> **Added note:** in the video the lecturer slips and calls bagging "sequential" once, then states correctly that **bagging is simultaneous** and boosting is sequential.

#### Types of clusters (what the groups look like)
| Type | A point belongs to a cluster if... | Typical shape |
|---|---|---|
| **Centre-based** | it is **closer to that cluster's centre** than to any other centre; the centre is usually the **centroid** (the average of the points) | **symmetrical** (round, oval) |
| **Well separated** | it is closer to **every** point in its cluster than to any point outside | clean and intuitive, **rare in real data** |
| **Contiguous** (connected) | it is close to **at least one** other point in the cluster, so A→B→C chain together by nearest neighbours | **arbitrary / asymmetric** |
| **Density-based** | you can walk to the other points **through a dense area**; a sparse gap separates different clusters | **arbitrary / asymmetric** |

- Density example: A and B are in the same cluster (a dense path joins them). A and C are not (a sparse gap lies between them).

#### Practical points from the live class
- The families of clustering methods and example algorithms:

| Family | Idea | Example algorithms |
|---|---|---|
| **Partitioning** | split the data into K flat groups around centres; gives regular shapes | **k-means**, **k-medoids** |
| **Hierarchical** | build a tree of nested groups (dendrogram) | agglomerative, divisive |
| **Density-based** | group by how crowded the region is; can find irregular shapes | **DBSCAN** |
| **Model-based** | assume the data come from a mixture of distributions | **Gaussian mixture models** |

- Centre- or centroid-based methods (k-means) favour **round or oval** clusters; density-based methods can find **irregular** shapes.
- The next sessions cover **k-means, hierarchical clustering and DBSCAN**.

---

### 3. Similarity, Data Representation and Choosing an Algorithm

#### What decides a good clustering?
A successful clustering rests on **three things**:

```mermaid
flowchart LR
    A["1. The clustering algorithm<br/>(k-means, hierarchical, DBSCAN)"] --> D["Natural clusters found"]
    B["2. The similarity function<br/>(how closeness is defined)"] --> D
    C["3. A way to judge cluster quality"] --> D
```

- With 2-D data you can see the natural clusters by eye. In **n dimensions you cannot**, so the choice of algorithm, similarity and quality measure matters a great deal.
- ★ **No single algorithm works on every dataset or finds every cluster shape.**

#### Two ways to store the data
| | Data matrix | Dissimilarity (proximity) matrix |
|---|---|---|
| Rows | data points (objects) | data points |
| Columns | **attributes / features** | **data points again** |
| Cell holds | the value of feature `j` for object `i` | the **distance, dissimilarity or similarity** between object `i` and object `j` |
| Used by | most algorithms (raw data as given) | heavily by **hierarchical clustering** |

- You convert a data matrix into a proximity matrix using a **proximity measure**.
- The diagonal is **0** when the cells hold distances (a point is at distance 0 from itself). With a **similarity**, higher means more alike; with **dissimilarity / distance**, lower means more alike.

#### Distance measures (for numeric data)
| Measure | What it is | Formula idea |
|---|---|---|
| **Euclidean** (L2 norm) | shortest straight-line distance; used by k-means | square root of the sum of squared differences |
| **Manhattan** (L1 norm) | "city-grid" distance | sum of **absolute** differences, no squaring |
| **Minkowski** | the general form; gives Euclidean or Manhattan for particular settings | |

- For **categorical** or **binary** data, other measures apply (homework, covered in the data-preprocessing course).

#### Choosing a clustering algorithm
| Question | Consequence |
|---|---|
| What **shape** do you expect? | k-means finds spherical clusters well; for arbitrary shapes a spherical method gives poor results |
| How **big** is the data? | k-means is an **in-memory** algorithm (all points must fit in RAM) and slows on huge data; **BIRCH** can keep part of the data on disk |
| **Noise and outliers**? | k-means is very sensitive to outliers; **DBSCAN** copes well |
| Must you give **K** or other inputs? | k-means needs `K`; hierarchical needs a threshold; DBSCAN does not need `K` |
| **Input order** | k-means result does not depend on the order of points; BIRCH can change if the order changes |

#### What an ideal clustering algorithm would do
Scalable · handles all attribute types (nominal, ordinal, interval, ratio) · finds arbitrary shapes · needs little user input · handles noise and outliers · ignores input order · copes with high dimensions · is interpretable · accepts user constraints. ★ **No algorithm today satisfies all of them.**

#### Practical points from the live class
- **Distance measures also include cosine similarity**: the **angle** between two vectors. Two vectors with a **zero angle** are the same direction, so cosine similarity = **1**. **Cosine distance = 1 − cosine similarity.**
- ★ **Feature scaling is essential** (z-score or robust scaling), because distances are computed on the raw numbers. Robust scaling also reduces the effect of outliers.
- The algorithm builds a **distance matrix**: the distance of every point to every other point. Points that are close are treated as similar, just like the mall customers.
- **Document clustering and recommendations**: convert documents to **vectors (embeddings)** and compare them with **cosine similarity**. This is the idea behind semantic search and the recommendation engines of YouTube, Prime and Netflix (suggestions based on the description of what you watched). It also lets you group political, sports and share-market articles together.
- **PCA** is an **unsupervised** technique too, but it is used to find the most important features (dimensionality reduction), which then often feed a supervised model. It is not a clustering method.
- **RAG** and LLMs are part of generative AI (they need deep learning and encoder-decoder models first), not conventional machine learning, and are out of scope here.

---

### 4. Evaluating Clusters, Challenges and Uses

*(Covered mainly in the live class; the recorded videos only describe cluster quality in words.)*

#### What a good cluster looks like
- **High cohesion**: points **within** a cluster are close together (small intra-cluster distance).
- **High separation**: points in **different** clusters are far apart (large inter-cluster distance).
- Quality depends on the **similarity measure** *and* the **algorithm**.
- ★ **Do not ask "which clustering algorithm is best?"** Like supervised learning (try several models and compare metrics), **run several algorithms and keep the one with the best evaluation metrics.**

#### Cluster evaluation metrics
| Metric | What it measures | Better when |
|---|---|---|
| **Silhouette score** | for each point, compares `a` (average distance to its own cluster) with `b` (average distance to the nearest other cluster) | **higher** |
| **Davies-Bouldin index** | the average similarity between each cluster and its most similar cluster | **lower** |
| **Calinski-Harabasz index** | between-cluster dispersion relative to within-cluster dispersion | **higher** |
| **Adjusted Rand index (ARI)** | agreement between predicted clusters and **true labels** (needs labels) | higher |
| **Normalised mutual information (NMI)** | information shared between the clusters and **true labels** (needs labels) | higher |

- The first three are the ones normally used because they need **no labels**; ARI and NMI need known labels.

> **Added note:** the silhouette score for a point is `(b − a) / max(a, b)`, so it lies between −1 and 1. The lecture says "the difference between B and A", first mixing up which one is the intra-cluster distance; **`a` is intra-cluster, `b` is inter-cluster**. The lecture also did not state the direction for Davies-Bouldin; **lower is better**.

#### Challenges of unsupervised learning
| Challenge | Why |
|---|---|
| **Scalability** | the distance matrix is `n × n`; 1 million points means a 1 million × 1 million matrix, which is very expensive |
| **High dimensions** | distances become less informative and noise and computation grow; sparse or mixed data need special representation and preprocessing |
| **Cluster drift** | patterns change over time (more people become high spenders, or moderate spenders appear), so the model must be **recalibrated** and the input distribution **monitored in production** |
| **Interpretability** | overlapping or merging groups are hard to explain |
| **Privacy, fairness and governance** | appropriate use of customer data still matters |

#### More uses of clustering
Customer and market segmentation · document clustering and information organisation · search · telecom · astronomy · discovering patterns, grouping similar entities, and **supporting other ML tasks** (exploring data, creating candidate labels).
