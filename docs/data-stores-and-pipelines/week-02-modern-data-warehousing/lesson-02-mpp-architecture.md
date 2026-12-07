---
title: "Lesson 2: MPP Architecture"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 2: Modern Data Warehousing</span> → Lesson 2: MPP Architecture

---

# MPP Architecture

## Key Concepts

### 1. What is MPP and Why It Matters

#### Massively Parallel Processing (MPP)
- Many nodes each work on a different part of the task **at the same time**, then results are combined
- Data is split across nodes; **each node has its own CPU, memory and storage**
- Analogy: counting 10 million mangoes alone takes forever; 50 people counting 2 lakh each finish fast

```mermaid
flowchart TB
    U["User query"] --> L["Leader / coordinator node"]
    L --> N1["Compute node 1<br/>CPU + memory + storage"]
    L --> N2["Compute node 2"]
    L --> N3["Compute node 3"]
    N1 --> L
    N2 --> L
    N3 --> L
    L --> R["Combined result"]
```

#### Why it matters
| Benefit | Explanation |
|---|---|
| Speed | A 10-billion-row query that takes hours on one machine takes minutes on 50 nodes (200 million rows each) |
| Scalability | Add nodes without rewriting queries; work is distributed automatically |
| Cost efficiency | In the cloud, scale up for heavy jobs and down when idle; pay only for compute used |
| Modern analytics | Complex joins, aggregations, BI dashboards and ML feature stores |

#### Components
| Component | Role |
|---|---|
| **Leader / coordinator node** | The team leader: receives the query, decides how to split it, combines the results (called the *head node* in Azure Synapse) |
| **Compute nodes** | Do the real work with their own CPU, memory, sometimes local storage, independently |
| **Interconnect (network)** | High-speed link so nodes can share intermediate results when needed |
| ★ **Shared-nothing architecture** | Each node uses only its own data slice and resources, so no shared CPU, memory or storage and no bottleneck |

---

### 2. How Queries Are Parallelised

```mermaid
flowchart TD
    A["1. Query sent to coordinator"] --> B["2. Parse and optimise<br/>(check SQL, build plan, find where data lives)"]
    B --> C["3. Distribute fragments<br/>to nodes holding the data"]
    C --> D["4. Local processing<br/>scan, filter, join, aggregate on each node"]
    D --> E["5. Exchange intermediate results<br/>(only if needed, over interconnect)"]
    E --> F["6. Final aggregation by coordinator<br/>sort, format, return"]
```

#### Worked example: total sales by region for 2025
```sql
SELECT region, SUM(sales) FROM orders WHERE year = 2025 GROUP BY region;
```

| Node | Data it holds | Partial result |
|---|---|---|
| Node 1 | North and East | Total for North, total for East |
| Node 2 | South | Total for South |
| Node 3 | West | Total for West |

- Data was already **partitioned by region**, so each node worked only on its own slice and nothing large moved across the network
- The coordinator collected the partial totals and returned the final table

#### Data shuffling
- If a join or grouping needs data from several nodes, MPP does a **shuffle**: moving only the necessary data between nodes
- In the example above, no shuffle was needed because the grouping column matched the partitioning

- ★ Summary: split the work, process locally, aggregate efficiently. This is the engine behind most modern warehouses.
