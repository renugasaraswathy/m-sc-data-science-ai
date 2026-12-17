---
title: "Lesson 1: K-means Clustering"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 10: K-means Clustering</span> → Lesson 1: K-means Clustering

---

# K-means Clustering

## Key Concepts

### 1. The K-means Algorithm

#### What k-means is
- Proposed by **Lloyd in 1957**, long before modern computers. Still one of the most popular clustering algorithms: simple but powerful.
- **Definition**: given `n` unlabelled points (each with `d` attributes), **partition** them into **`k` disjoint (non-overlapping) clusters** so that the **sum of squared errors (SSE)** is as small as possible.
- **k-means** = `k` groups, each represented by its **mean** (centre), called the **centroid** (the average of the points in the cluster).

Connecting it to last week's vocabulary:

| Property | k-means |
|---|---|
| Learning type | **unsupervised** (no labels) |
| Partitioning | **flat** (single-level) |
| Membership | **hard** (each point in exactly one cluster) |
| Similarity | **distance-based** (Euclidean) |
| Mode of operation | **sequential** (the 4 steps cannot run in parallel) |
| Best at finding | **spherical, globular** clusters |

#### Input and output
- **Input**: the `n` unlabelled points **and** the number of clusters **`k`** (you must supply it).
- **Output**: a cluster assignment for every point (one of `k` clusters).

#### The four steps
```mermaid
flowchart TD
    A["1. Initialise<br/>place k centroids at random"] --> B["2. Assign<br/>each point to its NEAREST centroid"]
    B --> C["3. Update<br/>move each centroid to the mean<br/>of the points assigned to it"]
    C --> D{"4. Loop: converged?"}
    D -->|"no"| B
    D -->|"yes"| E["Final clusters"]
```

| Step | What happens | Detail |
|---|---|---|
| **1. Initialisation** | pick `k` starting centroids at random | usually placed **on top of `k` random data points**, though they can also be anywhere in the space |
| **2. Cluster assignment** | compute the **Euclidean distance** from every point to every centroid and assign the point to the **closest** one | `dist = √((x2−x1)² + (y2−y1)²)` |
| **3. Recompute centroids** | each centroid moves to the **average** of its cluster's points | new `x` = (x1 + x2 + x3) / 3, same for `y` |
| **4. Loop** | go back to step 2 | until the stopping rule is met |

#### Toy example (6 points, k = 2)
- Start with C1 on P1 and C2 on P4. For P2: distance to C1 is **1**, to C2 is **6.7** → P2 joins C1.
- After the assignment: P1, P2, P3 → C1 and P4, P5, P6 → C2.
- Recompute: C1 = the average of P1, P2, P3; C2 = the average of P4, P5, P6. Then repeat from the assignment step.
- With two blobs of points the centroids move towards each blob's centre, points near the boundary switch sides, and after a few rounds the two natural clusters are found.
- With `k = 3` on three blobs the same loop settles on three clusters.

#### When does it stop? (stopping criteria)
Any one, or a combination, of:
1. **Cluster membership stops changing** between iterations.
2. **Centroids barely move** between iterations.
3. A **maximum number of iterations** is reached (so it cannot run forever; tunable).

> **Added note:** the lecturer quotes scikit-learn's default maximum as 100. In current scikit-learn the default `max_iter` is **300**, and the default initialisation is **k-means++**.

#### Practical points from the live class
- **Intuition**: similarity = **proximity**. *Mall example*: a tight group of 5 customers who spend little on many items are **budget spenders**; others spend a lot on few items (**luxury**) or a moderate amount on a moderate number (**moderate**). With no labels, the pattern in the data separates them.
- **Vs hierarchical**: hierarchical clustering builds a whole tree and you read `k` from it; k-means is the simplest method but you must pass **`k`** (the `n_clusters` hyperparameter) **before fitting**.
- **Walk-through** (3 groups of ×, + and −, `k = 3`):
    1. Start with a random split into 3 groups and compute each group's **centroid** (its geometric centre).
    2. Measure the **Euclidean distance** from every point to every centroid. A point that is closer to another centroid is **mis-assigned**, so it moves to that cluster.
    3. The clusters changed shape, so the **centroids shift**. Recompute the distances and reassign again.
    4. Repeat until **no point changes cluster and the centroids stop moving**. That is **convergence**.
- The assign-then-update loop is the **expectation / maximisation** idea (the lecturer's wording): assign points, then re-estimate the centres.
- **Convergence** can take only 2 or 3 iterations on easy data.

> **Added note:** the lecturer described the start as "randomly creating cluster boundaries". In the standard algorithm (and in the steps above) the random part is the **starting centroids**; the clusters then follow from nearest-centroid assignment.

---

### 2. K-means Objective Function and Convergence

#### What k-means minimises
- k-means is not random: it is an **optimisation algorithm** that looks for the **most compact** partition, meaning the smallest **within-cluster variation**.
- Error of one point = its **distance to its cluster's centroid** (squared). If every point sat on its centroid, the error would be 0.
- The loss is the **sum of squared errors (SSE)**:

`SSE = Σ over clusters i = 1..k  ( Σ over points x in cluster i  ‖ x − μi ‖² )`

- The **inner** sum = within-cluster variation of one cluster. The **outer** sum repeats this for all `k` clusters.
- Squaring removes the sign, so points on opposite sides of the centroid do not cancel.
- The centroid itself is the **mean**: `μ = (x1 + x2 + ... + xm) / m`, computed per dimension.

#### Alternating optimisation
Both middle steps lower the SSE, one at a time:

| Step | Fixed | Optimised |
|---|---|---|
| **2. Assignment** | the centroids | which centroid each point joins (nearest = smallest error) |
| **3. Update** | the cluster memberships | where each centroid sits (the mean = the best centre) |

★ Because the two steps **alternate**, k-means is called **alternating optimisation**.

#### SSE only goes down
- Toy example: after iteration 1 the SSE was **8** (cluster 1 = 2, cluster 2 = 6). After iteration 2 it dropped to about **4** (1.34 + 2.67).
- ★ **SSE never increases**; it falls or stays the same, then stabilises. So k-means **always converges** to a solution.

```mermaid
flowchart LR
    A["Iteration 1<br/>SSE = 8"] --> B["Iteration 2<br/>SSE ≈ 4"]
    B --> C["Iteration 3<br/>SSE same or lower"]
    C --> D["Stable: converged"]
```

#### Local vs global optimum
- Converging does **not** mean finding the **best possible** clustering. k-means is a **greedy** strategy: each step picks the best option **right now** without looking at the whole picture.
- Picture the SSE as a hilly landscape. Depending on where the centroids start you may roll into a small valley (**local optimum**) instead of the deepest one (**global optimum**).
- **Same data, different results**: with three natural clusters, a bad start can return three clusters that cut the data in the wrong places.
- ⚠ **k-means gives no error for a bad result.** Even if you pass `k = 3` on data that is really one blob, it will happily return three clusters. In 2-D you can see this; in **n dimensions it is very hard to spot**.
- So k-means is **sensitive to the initial centroids** and guarantees only a **local** optimum.

#### Practical points from the live class
- The objective is the **within-cluster sum of squares (WCSS)**. In scikit-learn it is called **`inertia_`**. A lower value means points sit closer to their centroids.
- Why it never rises: with centroids fixed, picking the **nearest** centroid minimises each point's squared distance; with assignments fixed, the **mean** minimises the squared distance within each cluster. Neither step increases WCSS, and there are only finitely many assignments, so it settles at a **stable assignment (a local optimum)**.

---

### 3. Challenges and Solutions in K-means

```mermaid
flowchart TD
    A["Challenges"] --> B["1. Poor random initialisation<br/>local optimum"]
    A --> C["2. Empty clusters"]
    A --> D["3. Inherent limits:<br/>sizes, densities, shapes, outliers"]
```

#### Challenge 1: random initialisation
- A poor start gives a **suboptimal clustering**, and the algorithm will not warn you.
- **Solution A: run k-means many times** (10 to 50) with different random starts. Note the SSE of each run and **keep the run with the lowest SSE** (for example runs give 5, 6 and 4 → keep the 4).
    - This means repeating the **whole algorithm**, not adding iterations.
- **Solution B: k-means++**, a smarter initialisation that spreads the starting centroids out (for example choosing starting centroids **as far apart as possible**) instead of purely random picks. It does not guarantee the global optimum, but it usually gives better results.

> **Added note:** the lecture describes k-means++ as using another clustering algorithm to find the centroids. In the standard method it picks the first centroid at random and then picks each next centroid with probability **proportional to its squared distance from the nearest centroid already chosen**, so far-away points are more likely to be chosen. It is the default in scikit-learn.

#### Challenge 2: empty clusters
- If a centroid starts in a bad spot, **no point may be closest to it**. That cluster stays empty and the centroid never moves, so k-means returns fewer real clusters than `k`.
- **Fixes** (two strategies from the lecture):
    1. **Re-seed the empty centroid** with the point that contributes **most to the SSE**, and reassign. That point becomes its own new cluster.
    2. **Split the cluster with the highest SSE** into two (run k-means with `k = 2` inside it) and drop the empty one.

#### Challenge 3: built-in limitations
k-means minimises SSE around centres, which gives it biases:

| Problem | Why it happens | Result |
|---|---|---|
| **Different sizes** | the objective favours clusters of **similar size** | a big cluster gets cut into pieces |
| **Different densities** | it assumes similar density | wrong splits |
| **Non-globular shapes** | it is **centre-based** and works only for **convex, spherical** (Voronoi-cell) clusters | fails on crescents, rings, long snakes |
| **Outliers** | an outlier is assigned to a cluster and **pulls the centroid** towards it | a poor centroid position |

#### Workarounds
- **Use a larger `k`** (say 10 when you expect 3). You get many small clusters of similar size, density and shape, then **merge** the similar ones in **post-processing** to recover the natural clusters.
- **Pre-processing**
    - **Normalise / scale** the data. k-means uses Euclidean distance, so a feature with large numbers would dominate.
    - **Remove outliers** before clustering.
- **Post-processing**
    - Treat tiny clusters (for example one point) as **outliers**.
    - **Split "loose" clusters** (high SSE).
    - **Merge** clusters that are very close.

#### Practical points from the live class
- **Reproducibility**: run **multiple initialisations** and keep the fit with the **lowest inertia**; set **`random_state`** so results repeat; compare cluster profiles across runs.
- **Outliers** pull the centroids, and **scaling** matters because it is distance-based.
- **Shapes**: k-means suits **circular, spherical or elliptical** clusters. For irregular shapes use **DBSCAN** (density-based); for heavily **mixed** points use a **Gaussian mixture model** (soft clustering).
- **Q&A: how do I know if the shape suits k-means?** Plot the data (the training data, in practice). If you could still see **separable groups with the colours removed**, k-means will work well. If the groups are curved, non-linear, or **overlap and mix**, k-means is unlikely to give a good result (not *always* a failure).
- ★ **When unsure, try several algorithms**, tune each, and pick the one with the best **silhouette score**. Clustering has no confusion matrix; the silhouette score plays the role that F1 or accuracy plays in supervised learning.

> **Added note:** the lecturer linked "huge data" to a big distance matrix. k-means only computes point-to-centroid distances (`N × K`), not all pairs, which is why it scales much better than hierarchical clustering (`N × N`).

---

### 4. Strengths, Limitations, Complexity and Best Practices

#### Pros and cons
| Strengths | Limitations |
|---|---|
| **Fast and scalable**: fine for medium-sized data (50 million points would struggle) | you must **choose `k`** in advance (hard in 50 dimensions) |
| **Simple**: two real computations (assign and update) | **sensitive to initialisation**; prone to **local minima** |
| **Guaranteed to converge** (though maybe not to the global optimum) | struggles with **non-globular** shapes, varying sizes and densities |
| | **sensitive to outliers** |

#### Time complexity: `O(I · K · N · D)`
`I` = iterations, `K` = clusters, `N` = points, `D` = dimensions.

| Step | Cost | Why |
|---|---|---|
| 1. Initialise | constant | random numbers |
| 2. Assign | `N · K · D` | distance from each of `N` points to each of `K` centroids, over `D` dimensions |
| 3. Update | `N · K · D` | averaging the points of each cluster, per dimension |
| 4. Loop | × `I` | repeat for `I` iterations |

- This is very good compared with other clustering algorithms. It is linear in `N`, which is why k-means scales.

#### Best practices
```mermaid
flowchart LR
    A["Scale the data"] --> B["Remove or handle outliers"]
    B --> C["Choose k<br/>(elbow method, silhouette score)"]
    C --> D["Initialise smartly<br/>(k-means++, run many times)"]
    D --> E["Run k-means"]
    E --> F["Post-process<br/>(merge, split, drop tiny clusters)"]
    F --> G["Have a domain expert<br/>check the clusters make sense"]
```

- ★ **Scale the data**: unscaled data can give very poor results.
- **Choosing `k`**: use the **elbow method** and the **silhouette score** to find good candidates (covered in later modules).
- **Initialise smartly** (k-means++) or **run several times**.
- **Interpret the clusters with a domain expert**, to check the patterns make sense in context.

---

### 5. Choosing `k`, Workflow and a Worked Demo

*(Covered in the live class.)*

#### Elbow method
```mermaid
flowchart LR
    A["For k = 1…10"] --> B["Fit k-means,<br/>record WCSS (inertia)"]
    B --> C["Plot WCSS against k"]
    C --> D["Pick the elbow:<br/>where the steep fall flattens"]
```
- WCSS **always falls** as `k` grows. The elbow is the point after which extra clusters barely reduce it.

#### Silhouette coefficient
- `s = (b − a) / max(a, b)`, where **`a`** = mean distance from the point to the **other points in its own cluster** and **`b`** = mean distance to the points of the **nearest other cluster**.
- Well-separated data has `b > a`. **Near +1** = well separated, **near 0** = overlapping, **negative** = probably in the wrong cluster. Choose the `k` with the **highest** score.

> **Added note:** the live class described `b` as the distance to the nearest cluster's **centroid**. The standard definition uses the **mean distance to that cluster's points**.

#### Practical workflow
1. Inspect feature meanings, missing values, outliers and duplicates.
2. Choose features that represent similarity.
3. **Scale** them (outliers have a big effect on a distance-based method).
4. Pick `k` (elbow + silhouette), run k-means.
5. **Summarise each cluster** (counts, averages) and record the preprocessing, `k` and random seed so it is reproducible.

#### Worked demo: Online Retail customers (same data as the Week 11 lesson)
- Cleaning: remove cancelled invoices (`InvoiceNo` starting with `C`), keep `Quantity > 0` and `UnitPrice > 0`; some `CustomerID` and `Description` values are missing and need handling.
- Build **customer-level features** (recency, frequency, monetary, quantity, products), then **StandardScaler** (mean 0, standard deviation 1).
- Loop `n_clusters` over 2…10 with `KMeans` (from `sklearn.cluster`), collect `inertia_` and silhouette scores, and plot both. **Both pointed to `k = 4`** (the elbow's steep drop ends around 4 to 5).
- Fit `KMeans(n_clusters=4)`, then **profile each cluster** (mean of each feature, customers per cluster, average spend).
- **Lesson from the plot**: the scatter plot showed the clusters **mixing** and not clearly separable, so k-means was **not a great fit** for this data even with a "best" `k`. This is where a GMM or another method could be tried.
