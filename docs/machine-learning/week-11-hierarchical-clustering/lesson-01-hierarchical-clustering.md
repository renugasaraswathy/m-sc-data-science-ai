---
title: "Lesson 1: Hierarchical Clustering"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 11: Hierarchical Clustering</span> → Lesson 1: Hierarchical Clustering

---

# Hierarchical Clustering

## Key Concepts

### 1. Introduction to Hierarchical Clustering

#### The problem with k-means: choosing `k`
- k-means is **partition-based, hard, sequential, distance-based and centre-based**. Its input is the `n` points **and** `k`. It **cannot find `k` on its own**.
- Pass the wrong `k` and k-means gives **no error**, just **poor clusters**. The aim of any clustering algorithm is to find the **natural clusters** in the data.
- In 2-D you can *see* the natural clusters. With 100 or 500 dimensions (real data) you cannot, so you need another way to pick `k`.

| Way to pick `k` | How it works |
|---|---|
| **Elbow method** (heuristic) | run k-means for `k = 1, 2, 3, …`, plot **total SSE** (y) against `k` (x), pick the **elbow** where the steep drop flattens |
| **Domain expert** | a human says which `k` is meaningful and actionable (e.g. 3 or 4 customer segments) |
| **Both together** | the elbow suggests `k = 2 or 3`, the expert chooses between them |

- SSE reaches **0 when `k = n`** (every point is its own cluster), so the curve always keeps falling. You look for where the fall becomes marginal.
- ★ The elbow method is a **heuristic, not a guarantee**. Sometimes the curve is smooth and **no clear elbow** exists.

#### What hierarchical clustering is
- It produces **nested clusters**: small clusters are merged step by step into bigger ones (or big ones split into smaller ones), giving a **hierarchy**, like a tree.
- ★ You **do not pass `k`** up front. You build the **whole tree first**, then **cut it at the level you need**.
- Analogy: **Earth → continents → countries → states → districts → localities**. Ask *"how many continents?"* and you cut the tree at the continent level (5 clusters). Ask *"how many states?"* and you cut lower. The question decides the cut.
- Useful wherever data really has a taxonomy, such as biology and geography.

```mermaid
flowchart TD
    A["Earth (1 cluster)"] --> B["Continents (5 clusters)"]
    B --> C["Countries"]
    C --> D["States"]
    D --> E["Districts"]
```

#### The dendrogram
- The key output is the **dendrogram**: a **tree diagram that records the sequence of merges (or splits)**.
- **Leaves** (bottom, x axis) = the individual data points. **Root** (top) = one cluster with everything.
- **Y axis** = an error or dissimilarity measure at which the merge happened: **distance**, **SSE**, radius or diameter (it depends on the source).
- Why the SSE rises: when each point is its own cluster, SSE = 0 (the point *is* its centroid). Merging two points puts a centroid between them, so SSE goes up. The root, holding everything, has the **highest** SSE.
- **Cutting** the dendrogram with a horizontal line at a chosen height gives a **flat clustering**. With 12 points: a cut at height 0 gives `k = 12`; a cut a bit higher might give `k = 8`; a cut at the top gives `k = 1`.

#### Two ways to build the tree
```mermaid
flowchart LR
    A["Hierarchical clustering"] --> B["Agglomerative (bottom-up)<br/>each point is a cluster,<br/>keep merging the most similar"]
    A --> C["Divisive (top-down)<br/>one big cluster,<br/>keep splitting"]
    B --> D["Dendrogram"]
    C --> D
```

| | Agglomerative | Divisive |
|---|---|---|
| Direction | **bottom-up** | **top-down** |
| Start | every point is its own cluster | all points in one cluster |
| Each step | **merge** the two most similar clusters | **split** a cluster using a measure of dissimilarity |
| End | one cluster at the root | one point per cluster at the leaves |
| Popularity | **most commonly used** | rarer; example: bisecting k-means |

#### Practical points from the live class
- The lecturer stressed that the dendrogram is **not a decision tree**: a decision tree is built **top-down** by recursive splitting on attributes; an agglomerative dendrogram is built **bottom-up** by merging.
- **How to read the dendrogram (★):**
    - **Low merge height** → the merged groups are **close / similar**. **High merge height** → **more dissimilar** groups were forced together.
    - Example: A and B merge at a low height; the group A-B-C-D merges with E-F at a very high height. So A and B are **much more similar** to each other than A is to F.
    - A **long vertical line** means a big jump in dissimilarity before the next merge.
- Clustering has no target variable, so it is used for **segmentation**: customers, markets, documents.

---

### 2. Divisive Hierarchical Clustering: Bisecting k-means

#### The idea
- **Bisecting k-means** = run **k-means with `k = 2` again and again**, each time splitting one cluster into two.
- It is the most popular divisive method. A **partition-based** algorithm (k-means) is used to build a **hierarchy**.

#### The algorithm
```mermaid
flowchart TD
    A["1. Put all points in one cluster"] --> B["2. Pick the cluster with the<br/>HIGHEST SSE"]
    B --> C["3. Split it in two with k-means (k = 2)"]
    C --> D["4. Add the two new clusters to the list"]
    D --> E{"Every cluster has<br/>one point (or a cut level is reached)?"}
    E -->|"no"| B
    E -->|"yes"| F["Dendrogram is complete"]
```

- **Which cluster to split next?** The one with the **highest SSE** (the most spread out, least tight).
- **Picture example**: 10 natural blobs. Start with one cluster → blue and red → split the one with higher SSE → green, blue, red → and so on. After 9 splits you have **10 clusters that match the 10 natural blobs**. You can stop at any level (a "continent cut", "country cut", etc.) or continue to single points.
- Two points that are in **the same cluster at a high level** can end up in **different clusters at a lower level**: they are alike at a coarse level but dissimilar at a fine one (Pakistan and India are in the same *Asia* cluster but different *country* clusters).

#### Strengths and weaknesses
| Strengths | Weaknesses |
|---|---|
| **No `k` needed in advance**: build the full tree, then cut where it makes sense | **Computationally heavy**: runs k-means many times |
| Many problems (biology, geography) are naturally **hierarchical** | **Greedy**: a split can never be undone, so it can end in a **local optimum** |

- **Greedy problem, example**: 3 natural clusters. After a few splits, one natural cluster has been cut in two. There is **no merge step** to repair it, so the algorithm reports 4 clusters (wrong). You could post-process by merging, but that is not part of bisecting k-means.
- **Time complexity (rough)**: one k-means run with `k = 2` costs about `I · N · D` (the `K` becomes the constant 2). The number of splitting levels grows like the tree height, about `log K`, so the total is roughly `I · N · D · log K`.

> **Added note:** the video quotes the height as `log K`; this assumes the splits are reasonably balanced. Treat the formula as a rough guide, not an exact bound.

---

### 3. Agglomerative Hierarchical Clustering and Linkage

#### The algorithm (bottom-up)
```mermaid
flowchart TD
    A["1. Every point is its own cluster"] --> B["2. Build the proximity<br/>(distance) matrix"]
    B --> C["3. Merge the two closest clusters"]
    C --> D["4. Update the proximity matrix"]
    D --> E{"Only one cluster left?"}
    E -->|"no"| C
    E -->|"yes"| F["Dendrogram is complete"]
```

- **Proximity matrix**: an `n × n` table of the **distance (or similarity) between every pair of clusters**. The diagonal is 0 (a cluster is at distance 0 from itself) and the table is symmetric, so you need only half of it.
- **Convention**: similarity is **inversely related to distance**. Close = similar, far = dissimilar. Distance for two points: `√((x2−x1)² + (y2−y1)²)`.
- **Merge, then update**: when C2 and C5 merge, their rows and columns are replaced by **one** row and column for "C2 ∪ C5". You must **recompute the distance from the new cluster to every other cluster**.
- **Defining similarity** (how far apart two clusters are) is separate from **merging** (always merge the two *most similar* ones under whichever definition you chose).

#### The big question: how far apart are two *clusters*?
For single points a distance is enough. For clusters with many points you need a rule, called the **linkage criterion**.

```mermaid
flowchart LR
    A["Linkage criterion"] --> B["Single (MIN)<br/>closest pair"]
    A --> C["Complete (MAX)<br/>farthest pair"]
    A --> D["Group average<br/>average of all pairs"]
    A --> E["Centroid<br/>distance between the centres"]
    A --> F["Ward<br/>smallest rise in SSE"]
```

| Linkage | Distance between cluster A and B is… | Strengths | Weaknesses |
|---|---|---|---|
| **Single (MIN)** | the **shortest** distance between any point in A and any point in B | flexible: finds **non-globular, complex shapes** | **chaining effect**; very **sensitive to noise and outliers** (two noisy points can link two clusters) |
| **Complete (MAX)** | the **longest** distance between any point in A and any point in B | **less sensitive to noise and outliers**; gives **globular** clusters | tends to produce **large, bulky clusters** |
| **Group average** | the **average** of all pairwise distances between A's and B's points | a compromise between single and complete | needs all pairwise distances |
| **Centroid** | the distance between the two **centroids** | easy to picture | |
| **Ward's method** | the **increase in total SSE** if A and B were merged; always merge the pair with the **smallest increase** | close in spirit to k-means (it minimises variance) | |

- The proximity matrix **starts the same** for every linkage; they differ only in **how it is updated after a merge**, and so in the order of later merges.
- **Toy example (6 points, single linkage)**: the closest pair, P3 and P6, merge first. Then P2 and P5; then {3,6} with {2,5}; then P4; then P1. All linkages merge {3,6} first, but later merges differ.

#### Complexity
| Step | Cost |
|---|---|
| Build the proximity matrix (all pairs) | `O(n²)` |
| Naive version: find the minimum each of `n` merges | **`O(n³)`**: very slow |
| Smarter data structures (e.g. a heap) | **`O(n² log n)`** |

- ★ Both time and memory are at least `n²`, so plain agglomerative clustering **does not scale to very large data**.

#### Practical points from the live class
- **Worked example (6 points A–F)**: step 1 every point alone → A+B merge and C+D merge (equal distance) → E+F merge → AB joins CD → ABCD joins EF → one cluster. The merge order is exactly what the dendrogram draws.
- **Distance measures**: **Euclidean** (the default, straight-line); **Manhattan** for more complex or mixed data; **cosine similarity** for text or document clustering (compares the angle between vectors).
- ★ **Added note (correction):** in the live class complete linkage was described as the maximum distance "between any two points inside the cluster". The correct definition is the maximum distance between a point in **one cluster and a point in the other cluster**. Single linkage likewise compares points **across** the two clusters.
- **Added note:** the lecturer said average linkage is the usual choice and that centroids are "not used". Centroid linkage does exist (it is in the recorded video above); average linkage and **Ward** are simply the most common in practice. Ward needs **Euclidean** distance.
- Average linkage in the live class: the distance between clusters {A,B} and {C,D} is the **mean of AC, AD, BC, BD**.
- For other clustering styles: if the data points are **heavily mixed**, a hard-boundary algorithm (k-means, hierarchical) is a poor fit. Use a **Gaussian mixture model (GMM)**, which gives each point a **likelihood for each cluster** (soft clustering).

---

### 4. Choosing the Number of Clusters, Evaluation and a Worked Demo

*(Covered in the live class.)*

#### Choosing the number of clusters
```mermaid
flowchart TD
    A["Build the dendrogram"] --> B["Find the LONGEST vertical gap<br/>between successive merges"]
    B --> C["Draw a horizontal line through it"]
    C --> D["Count the vertical lines it crosses<br/>= number of clusters"]
    D --> E["Cross-check with silhouette score<br/>and the elbow method"]
```

- ★ **Dendrogram cut**: a large vertical gap means the algorithm had to jump to a much larger dissimilarity to merge again, so cutting **inside that gap** is a natural place. If the line crosses 4 vertical lines, `k = 4`.
- Unlike k-means (where `k` must be chosen before running and then validated), hierarchical clustering builds the tree first and lets you read `k` off it.
- **Use three checks together**: the **dendrogram cut**, the **highest silhouette score** and the **elbow method**. For clean, well-separated data all three usually agree. When clusters overlap, they may disagree, and the **silhouette score** is the tie-breaker.
- **Elbow**: for each `k`, compute the **within-cluster sum of squares (WCSS)**, plot against `k`, and pick the point after which adding clusters barely helps (e.g. the bend at `k = 3`).

#### Evaluating the clusters
- **Silhouette score** is one of the best ways to evaluate hierarchical clustering. Other options: **Davies-Bouldin index** (lower is better) and **Calinski-Harabasz index** (higher is better).
- For one point `i`:

| Symbol | Meaning |
|---|---|
| `a(i)` | **mean distance from `i` to the other points in its own cluster** |
| `b(i)` | **mean distance from `i` to the points in the nearest other cluster** |
| `s(i)` | `(b − a) / max(a, b)`, from **−1 to +1** |

- A good clustering has **`b` large and `a` small**: clusters are tight and far apart. Compute the score for several values of `k` and **choose the `k` with the highest silhouette**.

> **Added note (corrections):** the live class described `a` as the distance from each point to its cluster **centroid**, and described a bad clustering as "between-cluster sum of squares smaller than within-cluster sum of squares". The standard silhouette definition uses **mean distances to other points** (table above), not centroids. A score near 0 means a point sits on the border between clusters; negative means it is probably in the wrong cluster.

#### Strengths, limitations and pitfalls
| Strengths | Limitations and pitfalls |
|---|---|
| builds a **full hierarchy**; you can try several cuts | **merges (or splits) cannot be undone** |
| **no `k` needed before building** the tree (a drawback of k-means) | **sensitive** to the distance and linkage you choose |
| good for **exploration** | **`O(n²)` memory** for the distance matrix: poor **scalability** on big data, slow |
| the dendrogram is easy to interpret | **sensitive to outliers and unscaled features** |

- **Why `n²` memory?** For `n` points the distance matrix has `n × n` entries (4 points → 16 values; the diagonal is all 0). It grows very quickly.
- ★ **Always scale the features** (and treat outliers) for k-means **and** hierarchical clustering, otherwise one big-valued feature dominates the grouping.

#### Practical workflow
```mermaid
flowchart TD
    A["Inspect data: types, missing values,<br/>distributions, outliers"] --> B["Encode categoricals,<br/>scale numeric features"]
    B --> C["Choose distance and linkage"]
    C --> D["Fit the hierarchy<br/>and inspect the dendrogram"]
    D --> E["Compare plausible cuts"]
    E --> F["Evaluate and profile the clusters<br/>before acting on them"]
```

#### Worked demo: customer segmentation on Online Retail data
- **Data**: `OnlineRetail.xlsx` (about 541,000 transactions, 8 columns): `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`. **There is no target variable.**

```mermaid
flowchart TD
    A["Load data, check types and missing values"] --> B["Clean"]
    B --> C["Engineer customer-level features (RFM + quantity)"]
    C --> D["Scale the features"]
    D --> E["Linkage: Ward + Euclidean → dendrogram"]
    E --> F["Silhouette score for k = 2…8"]
    F --> G["Agglomerative clustering with best k (here 4)"]
    G --> H["Plot and profile the clusters"]
```

- **Cleaning**: drop duplicates; remove **cancelled invoices** (`InvoiceNo` starts with `C`); keep only rows with **`Quantity > 0` and `UnitPrice > 0`**. In industry, when you find impossible values like negative quantities, you **confirm with the data team or domain expert** and correct them rather than just deleting.
- **Feature engineering** (one row per customer): **Recency** (how recently they bought), **Frequency** (number of unique invoices), **Monetary** (total sales value) and **total quantity**.
- **Scale**: the raw ranges differ wildly (frequency is single digits, monetary is huge), so monetary and quantity would dominate. Use a **log transform** or **standard scaling** (mean 0, standard deviation 1).
- **Model**: linkage with **Ward** and **Euclidean**, then plot the dendrogram. A dendrogram of a whole dataset is unreadable, so for a clearer picture **plot a small sample (e.g. 80 points)**. It only illustrates the shape; it is not the real tree.
- **Choosing `k`**: silhouette score for `k = 2 … 8`, plotted against `k`. The best was **`k = 4`**, so fit agglomerative clustering with 4 clusters and plot them (clusters 0 to 3 in different colours).

> **Added note:** `n²` memory means agglomerative clustering on 541,000 raw rows is not practical. The clustering is run on the **customer-level table** (one row per customer, a few thousand rows), not on the raw transactions. The lecturer's "540,000 records" refers to the raw data.

> **Added note:** the lecturer said scikit-learn offers both agglomerative **and divisive** clustering. scikit-learn has `AgglomerativeClustering` (and, since version 1.1, `BisectingKMeans` for divisive); the dendrogram itself is usually drawn with **SciPy** (`scipy.cluster.hierarchy.linkage` and `dendrogram`). Silhouette score is `sklearn.metrics.silhouette_score`.
