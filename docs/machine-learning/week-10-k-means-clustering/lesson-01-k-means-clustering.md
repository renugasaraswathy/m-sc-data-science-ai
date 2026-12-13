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
