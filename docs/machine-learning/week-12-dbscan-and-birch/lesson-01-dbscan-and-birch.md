---
title: "Lesson 1: DBSCAN and BIRCH"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 12: DBSCAN and BIRCH</span> → Lesson 1: DBSCAN and BIRCH

---

# DBSCAN and BIRCH

## Key Concepts

### 1. Density-Based Clustering and the Ideas Behind DBSCAN

#### Why we need a new philosophy
| Algorithm | Good at | Weak at |
|---|---|---|
| **k-means** | very fast, simple | only **spherical (globular)** clusters; **sensitive to outliers**; needs `k` |
| **Hierarchical** | rich dendrogram, any cut level | expensive (about `n³` time), depends on the **linkage** choice |
| **Density-based (DBSCAN)** | **any shape**, finds **noise**, **no `k` needed** | struggles with clusters of **different density** |

- ★ k-means is **centre-based** and judges similarity by **distance**. On two curved, interlocking shapes it gives **no error**, just **wrong clusters**.
- The new idea: **a cluster is a dense region of points, separated from other clusters by a region of low density.**
- *Analogy*: a city is "dense" when many people live in a small area. Some people live in crowded neighbourhoods (engineers here, doctors there), and a few live alone on the outskirts. DBSCAN finds the neighbourhoods and flags the lonely houses.

**DBSCAN** = **D**ensity-**B**ased **S**patial **C**lustering of **A**pplications with **N**oise.

#### Quantifying density: two parameters
```mermaid
flowchart LR
    A["Pick a point"] --> B["Draw a circle of radius eps around it"]
    B --> C["Count the points inside"]
    C --> D{"At least minPts?"}
    D -->|"yes"| E["Dense region: core point"]
    D -->|"no"| F["Not dense around this point"]
```

| Parameter | sklearn name | Meaning |
|---|---|---|
| **epsilon (eps)** | `eps` | the **radius** of the neighbourhood. Points inside (or on the boundary) are **neighbours** |
| **minPts** | `min_samples` | the **minimum number of points** inside that radius for the area to count as dense |

- Both are **hyperparameters you must pass**. Unlike k-means, you do **not** pass the number of clusters; DBSCAN **finds it itself**.
- **eps too large** → neighbourhoods are big, separate clusters **merge** (misassignment). **eps too small** → fewer neighbours, clusters **fragment** and **more points become noise**.
- **minPts too small** → sparse regions get treated as clusters. **minPts too large** → more points become noise.

#### Three kinds of point
```mermaid
flowchart TD
    A["Take a point, count its neighbours within eps"] --> B{"At least minPts?"}
    B -->|"yes"| C["CORE point<br/>heart of a dense region"]
    B -->|"no"| D{"Is a core point within its eps?"}
    D -->|"yes"| E["BORDER point<br/>edge of a cluster"]
    D -->|"no"| F["NOISE point (outlier)<br/>belongs to nothing"]
```

| Point | Test | Role |
|---|---|---|
| **Core** | at least `minPts` points within `eps` (the point itself counts) | in the middle of a dense region; **can grow a cluster** |
| **Border** | fewer than `minPts`, **but inside the neighbourhood of a core point** | on the edge of a cluster; **belongs to it but cannot grow it** |
| **Noise** | fewer than `minPts` **and** no core point nearby | isolated; **not forced into any cluster** |

- ★ Always test in this **order**: core first, then border, then noise.
- Worked check (video): `eps` = 2 cm, `minPts` = 5. Point A has 5 points in its circle → **core**. Point B has only 3 but A is among them → **border**. Point C has 2 and neither of them is a core point → **noise**.
- *City analogy*: a dense apartment complex = core, a house at the edge of the residential area = border, a house far out on the outskirts = noise.

#### Reachability and connectivity
| Term | Meaning | Symmetric? |
|---|---|---|
| **Directly density-reachable** | `P` is inside the `eps` neighbourhood of a **core** point `Q` | **No** (one-way) |
| **Density-reachable** | there is a **chain of core points**, each directly reachable from the previous, leading from `Q` to `P` | **No** |
| **Density-connected** | there is a third point `O` from which **both** `P` and `Q` are density-reachable | **Yes** |

```mermaid
flowchart LR
    Q["Core Q"] --> C1["Core"] --> C2["Core"] --> P["Border P"]
```

- A border point can be reached **from** a core point, but a core point cannot be reached **from** a border point (the border point is not dense enough to "launch" anything).
- **Density-connected** links two border points on **opposite sides** of the same cluster through a core point in the middle. That is what lets one cluster be a long, curved shape.
- Two points that are **neither reachable nor connected** (no chain of neighbours between them) end up in **different clusters**.

#### Practical points from the live class
- DBSCAN is the right tool when data is **not linearly separable** (curved or irregular shapes). A straight dividing line, or nearest-centroid logic, will mis-assign points; k-means would also **force the outliers into some cluster**.
- The lecturer's analogy: DBSCAN **keeps the "outskirts" houses as outliers** instead of putting them in the engineers' or doctors' area.
- Because it flags noise, DBSCAN doubles as an **outlier detector**.
- A quick comparison from the class:

| | k-means | Hierarchical | DBSCAN |
|---|---|---|---|
| Number of clusters | **you give `k`** | **cut the dendrogram** | **found automatically** (from density) |
| Cluster shape | compact, spherical | depends on linkage | **any shape** |
| Outliers | forced into a cluster | forced into a cluster | **labelled as noise** |

---

### 2. The DBSCAN Algorithm, Tuning and Evaluation

#### What counts as a cluster
A set of points `C` is a DBSCAN cluster when two conditions hold:
- **Maximality**: any two points in `C` are **density-connected**.
- **Connectivity**: if `P` is in `C` and `S` is density-reachable from `P`, then `S` is **also** in `C`.

So a cluster is the **largest possible group of density-connected points**.

#### The algorithm
```mermaid
flowchart TD
    A["Label every point: core, border or noise"] --> B["Take an unlabelled core point"]
    B --> C["Give it a NEW cluster label"]
    C --> D["Label every point inside its eps circle with the same cluster"]
    D --> E["Repeat from each newly reached CORE point<br/>(expand the cluster)"]
    E --> F{"No more points to expand?"}
    F -->|"no"| D
    F -->|"yes"| G{"Any unlabelled core point left?"}
    G -->|"yes"| B
    G -->|"no"| H["Done: the rest are noise"]
```

- ★ **Only core points expand a cluster.** Border points join it but stop the growth. Noise points are never visited by an expansion.
- Output: a **label for each point**: `0, 1, 2, …` for clusters and **`-1` for noise**. The numbers are just names; cluster 0 is **not** better than cluster 1.
- *Example from the video*: a data set with **6 natural curved clusters** is found cleanly, and the leftover points are labelled noise. k-means and hierarchical clustering would not find them.

#### Strengths and weaknesses
| Strengths | Weaknesses |
|---|---|
| finds **arbitrary-shaped** clusters (it links locally dense regions, it does not assume a shape) | **varying density**: `eps` and `minPts` are **global and fixed**, so clusters of very different density cannot all be found with one setting |
| **robust to noise**: outliers are separated automatically | results are **sensitive** to `eps`, `minPts`, scaling and the distance metric |
| **no `k` needed** | **high time complexity** (about `n²` in the plain version) and runtime depends on the neighbour search |
| | in **high dimensions** distances become less informative |

> **Added note:** with a spatial index (k-d tree or ball tree, which scikit-learn uses automatically when it can) the average cost drops towards `O(n log n)`; the plain version is `O(n²)`. Deriving the complexity was left as homework in the video.

#### Choosing the parameters
- **`minPts`**: there is no fixed formula. The common starting heuristic is **`minPts ≥ d + 1`**, where `d` is the number of dimensions (features). For 2-D data about **4** is a reasonable start. More features → larger `minPts`. It is a **rule of thumb, not a law**; combine it with **domain knowledge**.
- **`eps`**: use the **k-distance plot** (an elbow method, like the one for k-means).

```mermaid
flowchart TD
    A["Choose minPts (call it k)"] --> B["For every point, find the distance to its k-th nearest neighbour"]
    B --> C["Sort these distances and plot them"]
    C --> D["Find the ELBOW where the curve starts to shoot up"]
    D --> E["The distance at the elbow = eps"]
```

> **Added note:** in the live class the elbow of the k-distance plot was described as "the best value of k". It actually gives the best **`eps`**; here `k` is just **`minPts`**, which you chose first.

- `eps` and `minPts` are **tuned together**: change either one and the clusters can change a lot (especially where dense regions are close to each other).

#### Practical points from the live class
- **Tuning workflow:**

```mermaid
flowchart LR
    A["Scale the numeric features"] --> B["Pick a reasonable minPts"]
    B --> C["k-distance plot to get eps"]
    C --> D["Try combinations of eps and minPts"]
    D --> E["Validate with silhouette and domain sense"]
```

- ★ **Scale the features.** DBSCAN works on distances (usually **Euclidean**, the straight-line distance). If income is in the lakhs and age is two digits, income dominates who is a neighbour. Use **standard scaling**.
- **Effects of the settings (recap):**

| Setting | Too small | Too large |
|---|---|---|
| `eps` | clusters fragment, **more noise** | different clusters **merge** |
| `minPts` | sparse regions become clusters | **more points become noise** |

- **Reading the output**: every point gets a label; **`-1` = noise**; clusters are `0, 1, 2…`. Check **cluster sizes**, the **noise percentage**, and then **plot it** and **profile each cluster**.
- **Evaluation**: silhouette score, Davies-Bouldin index, Calinski-Harabasz index, number of clusters and **noise percentage** (this last one is specific to DBSCAN). Also check stability when you change the parameters slightly.
- ⚠ **Do not automatically read all noise as fraud, defects or anomalies.** Noise only means "not in a dense region"; confirm with domain knowledge.
- **Where it helps**: geospatial **hotspot discovery**, **GPS trajectory** grouping, exploratory **customer/behaviour segmentation**, **image and point-cloud** analysis.
- **End-to-end checklist**: define the use case → clean and scale features → choose the distance metric → tune `eps`/`minPts` → fit DBSCAN → inspect labels → profile clusters → validate with domain context.
- **Demo (scikit-learn)**: `from sklearn.cluster import DBSCAN`. Make **nested (curved) data plus a few outliers**, scale it with `StandardScaler`, fit `DBSCAN(eps=…, min_samples=…)`. The result had **3 labels**: noise (`-1`) about 9 points, cluster 0 about 240, cluster 1 about 100. The plot showed core points as solid dots, **border points hollow**, and noise as **red crosses**. The fitted model also exposes which points are core (`core_sample_indices_`).

---

### 3. Why We Need Scalable Clustering: the Idea Behind BIRCH

#### The scalability problem
- k-means, agglomerative clustering and DBSCAN all **degrade fast** on very large data (say **1 million points**).

| Algorithm | Why it struggles |
|---|---|
| **Agglomerative** | builds an `n × n` **proximity matrix**: about **`n³` time** (sometimes `n² log n`) and **`n²` memory**. For 1 million points that is not feasible |
| **k-means** | cost `I · k · n · d`, and it is an **in-memory algorithm**: every iteration touches every point |
| **DBSCAN** | neighbour search over all points: about `n²` in the plain version |

- **In-memory** means the whole data set must sit in **RAM**. If half of it is on disk, the CPU keeps fetching data from disk (**page faults**) in **every iteration**, which is very slow.

#### The three-step scalable idea
```mermaid
flowchart LR
    A["1. Scan the data once<br/>(it need not all fit in memory)"] --> B["2. Build a compact in-memory SUMMARY"]
    B --> C["3. Cluster the summary,<br/>then pass over the data to assign points"]
```

- ★ **Trade-off**: far less time and memory, but you may get **rough, not perfect, clusters**. That is acceptable for huge data.

**BIRCH** = **B**alanced **I**terative **R**educing and **C**lustering using **H**ierarchies. It is the popular scalable algorithm built on this idea.

#### Summarising a tight cluster: the Clustering Feature (CF)
- BIRCH first finds many **very tightly packed mini-clusters**. These are **not** the final natural clusters; they are just a way to **reduce the data**.
- Instead of storing every point of a mini-cluster (or even only its centroid), it stores a **clustering feature**, a 3-tuple:

| Part | Name | Meaning |
|---|---|---|
| **N** | number of points | a single number |
| **LS** | **linear sum** | the **vector sum** of the points (tracks the centre of mass) |
| **SS** | **squared sum** | the sum of the **squared** coordinates, one number (tracks the spread) |

**Worked example (2-D):** points `(2,5)`, `(3,2)`, `(4,4)`.
- `N = 3`
- `LS = (2+3+4, 5+2+4) = (9, 11)`
- `SS = 2² + 5² + 3² + 2² + 4² + 4² = 74`
- So `CF = (3, (9, 11), 74)`.

**1-D example:** points `1, 2, 3` → `N = 3`, `LS = 6`, `SS = 1 + 4 + 9 = 14`.

#### What a CF gives you
- **Centroid** = `LS / N`. (1-D example: `6 / 3 = 2`.)
- **Radius** (how tight the cluster is) and **diameter** (spread of pairwise distances) can also be computed from `N`, `LS` and `SS` alone (left as homework in the video).

> **Added note:** with `LS` as a vector, `|LS|²` is the sum of its squared components. Radius `R = √( SS/N − |LS/N|² )`. Diameter `D = √( (2·N·SS − 2·|LS|²) / (N·(N−1)) )`. Check on `1, 2, 3`: `R = √(14/3 − 4) ≈ 0.82` and `D = √2 ≈ 1.41`, which match the direct calculations.

- ★ **CFs are additive**: the CF of two merged clusters is just the **component-wise sum** `CF1 + CF2 = (N1+N2, LS1+LS2, SS1+SS2)`. That makes merging mini-clusters cheap.
- **Power of summarising**: a mini-cluster of many points in 10 dimensions needs `N × 10` numbers; its CF needs only **12 numbers** (1 for `N`, 10 for `LS`, 1 for `SS`), however many points it holds.

> **Added note:** the video said 10,000 points × 10 dimensions needs "10,000 numbers"; it would be 100,000. The CF is still just 12 numbers.

---

### 4. The BIRCH Algorithm and the CF Tree

#### The four phases
```mermaid
flowchart TD
    A["Phase 1: scan the data once, build the CF tree (in memory)"] --> B["Phase 2 (optional): condense / rebalance the tree"]
    B --> C["Phase 3: global clustering of the leaf CFs<br/>with any normal algorithm (k-means, agglomerative, DBSCAN)"]
    C --> D["Phase 4: second pass, assign every original point<br/>to its nearest natural cluster centroid"]
```

- ★ Each original point is read only **twice**: once in phase 1 and once in phase 4. So the time depends on how well the **tree** is organised, not on repeated passes over all `n` points.
- Phase 3 works on the **CFs (centroids)**, not on the raw points, so a normal algorithm can handle it in memory.

#### Building the CF tree (phase 1)
- Process points **one by one**. For each new point:
    1. Find the **nearest CF** (distance to its centroid `LS/N`).
    2. If the point is **within the threshold**, **absorb** it: update that CF (`N`, `LS`, `SS`).
    3. Otherwise **start a new CF** containing just this point.
- Checking against thousands of CFs one by one is slow, so the CFs are arranged in a **CF tree**, a **height-balanced B+ tree**. Each node holds several CF entries; a parent CF **summarises** its children. Leaf nodes hold the **tight mini-clusters**.

```mermaid
flowchart TD
    R["Root: CFs that summarise whole sub-trees"] --> N1["Node: CF, CF, CF"]
    R --> N2["Node: CF, CF"]
    N1 --> L1["Leaf: tight mini-clusters"]
    N1 --> L2["Leaf: tight mini-clusters"]
    N2 --> L3["Leaf: tight mini-clusters"]
```

- A new point starts at the **root**, follows the **closest CF** downwards, and ends at the right leaf, like inserting into a binary search tree.

| Parameter | Meaning |
|---|---|
| **Branching factor** | the **maximum number of CF entries per node** |
| **Threshold** | the **maximum size (radius or diameter)** of a leaf mini-cluster; a point is absorbed only if the cluster stays within it |

- **Node splitting**: if adding a new CF would give a node more entries than the branching factor, the node **splits in two**, and this can **ripple upward** (even splitting the root and making the tree one level deeper). That is normal.

> **Added note:** the video said the scikit-learn default branching factor is 10; in `sklearn.cluster.Birch` the defaults are `threshold=0.5`, `branching_factor=50` and `n_clusters=3`. Check the current documentation.

#### Limitations of BIRCH
- **Sensitive to insertion order**: shuffling the points can give a different CF tree.
- **Spherical bias**: leaf mini-clusters are limited by a radius/diameter, so they are **roughly spherical**.
- Because of that it **may miss natural, irregular clusters**. You trade **accuracy for speed**.

#### Putting week 11 and 12 together
| Need | Reach for |
|---|---|
| Quick, simple, spherical clusters, `k` known | **k-means** |
| A hierarchy / taxonomy, small data | **Hierarchical** |
| Odd shapes, outliers, `k` unknown | **DBSCAN** |
| **Huge** data that does not fit in memory | **BIRCH** (then cluster its summary) |
