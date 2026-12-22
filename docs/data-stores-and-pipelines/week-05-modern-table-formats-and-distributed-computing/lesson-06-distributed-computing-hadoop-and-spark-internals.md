---
title: "Lesson 6: Distributed Computing, Hadoop and Spark Internals"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 5: Modern Table Formats and Distributed Computing</span> → Lesson 6: Distributed Computing, Hadoop and Spark Internals

---

# Distributed Computing, Hadoop and Spark Internals

*Covered in the live class (Modern Data Platform Architecture). Understanding these internals explains what actually happens when you run Spark code.*

```mermaid
flowchart LR
    A["Single machine"] --> B["Distributed computing"] --> C["Hadoop<br/>HDFS + MapReduce"] --> D["YARN"] --> E["Spark<br/>in-memory"] --> F["Table formats<br/>Hudi, Delta, Iceberg"]
```

## Key Concepts

### 1. Why distributed computing
#### Big data and the 3 Vs
- Big data is defined mainly by **volume, velocity, variety** (later extended to 5 Vs and more). ★ **Understand the problem first**: a high-end cluster on a small job may be slower than one computer.
- Social media shows all three: millions of uploads per second (**velocity**), full history kept for years (**volume**), videos, images, text and comments in one app (**variety**).

| Company | Scale |
|---|---|
| Netflix | Hundreds of TBs |
| YouTube | Petabytes |
| Amazon | Billions of events |
| Uber | Millions of trips |

#### Why a single machine is not enough
- One machine means one CPU, limited RAM and local disks. A 10 TB dataset on a 1 TB, 16 GB machine must be processed in about 10 rounds, writing intermediate results to disk and combining them at the end: slow and inefficient.

#### Distributed computing
- ★ A **collection of computers working together as a single system** on the same task: 1000 boxes take one person 10 hours, but 10 people about 1 hour.
- Benefits: **high performance** (parallel work: a 1 GB file split into four 250 MB parts on four machines), **easy horizontal scaling** (add a cheap **commodity** machine), **high availability** (replication), **cost-effective** (vertical scaling, i.e. bigger RAM/CPU in one machine, is limited and costly).
- **Challenges**: where to store data, who does which task, what if a machine crashes (replicas cost resources, so unreplicated data can be lost), and ★ **communication**: network time raises latency when machines must coordinate.
- **Distributed computing vs load balancer**: distributed computing is the **model**; a load balancer is a **technique inside it** that spreads work so all nodes are used (otherwise 5 of 10 nodes sit idle). AWS example: several EC2 instances = distributed computing; Elastic Load Balancer = makes it efficient.

---

### 2. Hadoop architecture
- A framework installed on a cluster of commodity machines to solve the problems above (storage, scheduling, failures, communication). Not much used for new work today, but worth knowing.

```mermaid
flowchart TB
    C["Client"] --> H["HDFS: storage"]
    C --> M["MapReduce: processing"]
    H --> NN["Name node: metadata<br/>(which data on which node)"]
    H --> SNN["Secondary name node: backup of metadata"]
    H --> DN["Data nodes: the actual data"]
    M --> JT["Job tracker: job + resource management"]
    M --> TT["Task trackers: run tasks on each data node"]
```

| Part | Job |
|---|---|
| **HDFS** (Hadoop Distributed File System) | Distributed storage |
| Name node | Stores **metadata**: e.g. records 1-100 are on node 3, replicas on nodes 5 and 8 |
| Secondary name node | Backup copy of the name node's information |
| Data nodes | Hold the data |
| **MapReduce** | Distributed processing engine (Hadoop 1.0 = HDFS + MapReduce) |
| Job tracker | Splits a client's job, allocates resources, manages the job |
| Task tracker | Runs on each node and does the processing |

- ★ **Send the program to the data, not the data to the program.** The program is small, the data is huge, so moving data costs far more. The job tracker starts task trackers on the nodes that hold the needed data; their results are combined (map, shuffle and sort, reduce) and returned.
- **Racks**: a rack is a set of nodes with its own switch; racks connect through further switches. Crossing switches costs more communication.

#### Replication factor
- HDFS keeps **3 copies** of each block so that data survives a node or a whole-rack failure. The point of the layout: at least one copy in **another rack** (survives a rack failure) and copies close together (re-creating a lost copy from the same rack is cheap).
- Added note: the live class described this as "two copies in one rack, one in another". HDFS's standard default placement is: first copy on the writer's node, second on a node in a **different rack**, third on a **different node in that second rack**. The reasoning (rack failure safety plus cheap in-rack recovery) is the same.

#### Hadoop 2.0: YARN
- Hadoop's storage worked well; its **processing** did not scale: the **job tracker did both job management and resource management**, so it became a bottleneck as the cluster grew.
- **YARN (Yet Another Resource Negotiator)** splits the work:

| YARN component | Job |
|---|---|
| Resource manager | Tracks cluster resources (CPU, RAM, storage) and allocates them to jobs |
| Node manager | Runs on each node and executes tasks (like the old task tracker) |
| Application manager | Keeps the details of each job separately (job 1, 2, 3 running together) |

#### Limits of MapReduce
- Every map's **intermediate result is written to disk**, then read again for the next step (read, process, write, read, process, write...). Writes are costlier than reads.
- Originally Java only, so less flexible (Scala and Python came later).

---

### 3. Why Spark
- ★ **Spark philosophy: process data in memory.** Intermediate results stay in **RAM**; only if they don't fit does Spark spill to disk. Result: about **10x to 100x faster** than Hadoop MapReduce.
- ★ **Spark is not Hadoop. Spark ≈ MapReduce**: a **processing engine, not storage**. It can sit on HDFS, a data lake or other storage. (Hadoop can also use other storage, but HDFS is its default.)
- Works with Python, the most widely used language today.
- Like Hadoop, Spark pulls **only the data a job needs**, not everything.

```mermaid
flowchart LR
    subgraph H["Hadoop MapReduce"]
        H1["Read disk"] --> H2["Process"] --> H3["Write disk"] --> H4["Read again"] --> H5["Process"]
    end
    subgraph S["Spark"]
        S1["Read"] --> S2["Process in RAM"] --> S3["Process in RAM"] --> S4["Result"]
    end
```

---

### 4. How Spark runs your code (internals)
- **Transformation** = a step before output (`filter`, `map`, `groupBy`): only builds a plan, no output. **Action** = brings output (`show`, `count`, `write`): triggers execution.

```mermaid
flowchart TB
    U["User code"] --> D["Driver program<br/>creates Spark context / session"]
    D --> R["RDD / DataFrame transformations"]
    R --> G["DAG (plan)"]
    G --> DS["DAG scheduler<br/>splits into stages"]
    DS --> TS["Task scheduler<br/>sends tasks to executors"]
    CM["Cluster manager<br/>allocates resources"] --> EX
    TS --> EX["Executors on worker nodes<br/>run tasks in parallel"]
    EX --> RES["Results back to driver, then client"]
```

- **Job** = the whole application request. **Stage** = a group of tasks that can run without moving data between nodes. **Task** = the unit of work on one partition.
- **Independent work** (e.g. `filter`: each node filters its own data) vs **dependent work** (e.g. `groupBy`: needs data from all nodes, so a **shuffle** and sort happens first). Shuffles mark the stage boundaries.
- **DAG** (directed acyclic graph): `Read → Filter → GroupBy → Aggregate`. Spark builds it first and does not run anything directly.
- Added note: stages are cut at **shuffle boundaries** (so `filter` and `map` stay in one stage, `groupBy` starts a new one). `show` and `count` are actions that trigger a job, not stages. The live class said "one RDD per stage"; strictly, **every transformation creates a new RDD**, and a stage groups several of them.

| Scheduler | What it does |
|---|---|
| **DAG scheduler** | Turns the logical plan (RDD lineage) into stages, finds **shuffle boundaries**, splits into **ShuffleMapStage** (intermediate) and **ResultStage** (final), passes tasks to the task scheduler |
| **Task scheduler** | Maps tasks to executors; **locality scheduling** (run where the data is); **retries** failed tasks a set number of times; **speculative execution** (duplicate a slow "straggler" task on another node) |

- Executors play the role the task tracker had in MapReduce.
- Added note: the Spark session wraps the Spark context (the live class used the two interchangeably).

#### RDD (Resilient Distributed Dataset)
```mermaid
flowchart LR
    R["RDD"] --> A["Resilient<br/>fault tolerant via lineage graph"]
    R --> B["Distributed<br/>partitions across machines"]
    R --> C["Dataset<br/>collection of data"]
```

- **Resilient**: if one of 5 nodes fails, Spark does not fail the job at once. It uses the **lineage graph** to rebuild only the lost part on a new node, retries several times, and fails only if retries run out.
- **Distributed**: records 1-500 in an RDD partition on node 1, 501-1000 on node 2.
- **Immutable**: a filter creates one RDD, a group by creates a **new** RDD; nothing is overwritten.
- Lazy evaluation is linked to RDDs and the DAG (the live class continues from here).
- Is the **driver** a single point of failure? The live class said no, it is just one component. Added note: in standard Spark the driver coordinates the application, so if the driver dies the application fails unless the deployment restarts it. Tasks and executors, by contrast, are retried.

#### Practical points from the live class (follow-up session)
- ★ **An RDD is a data structure, not a component and not a piece of data.** It is how Spark manages data internally so that it is fault tolerant and distributed. That is why an RDD **has no size**: how well the data is managed (not how big it is) decides how fast the work runs.
- **Resilient = lineage graph.** For every step Spark records how the data was built, a checkpoint-like trail. If a task fails, it restarts from that point using the lineage.
- **Immutable = never changed in place.** Run a `groupBy`, then change the transformation: Spark builds a **new** RDD, the old one stays.

**Lazy evaluation (a likely interview question)**
- ★ Transformations only describe the work. **Nothing runs until an action** (`show`, `count`, `write`). Until then Spark just builds the **DAG** (a plan), so it can plan first and execute once.

```mermaid
flowchart LR
    R["Read"] --> F["Filter"] --> G["GroupBy"] --> A["Action: show / count"]
    R -. "plan only, nothing runs" .-> F
    F -. "plan only, nothing runs" .-> G
    A --> X["Execution starts"]
```

- **Why a DAG:** *directed* (one-way dependency: no reading, no filtering; no filtering, no group by), *acyclic* (no loops), a *graph* (stages as nodes, dependencies as edges).
- **Independent vs dependent work** (10-node example): `filter` runs on all 10 nodes at once with 10 executors, each on its own data. `groupBy` is dependent, so results are **shuffled** together first, then the group by runs. Reading, filtering and grouping are three stages in the plan.

**The whole flow in one picture**
```mermaid
flowchart TB
    U["User code (high level)"] --> DF["DataFrames, backed by RDDs"]
    DF --> T["Transformations build the DAG"]
    T --> DS["DAG scheduler: checks dependencies,<br/>cuts shuffle boundaries into stages and tasks"]
    DS --> TS["Task scheduler: one task per partition,<br/>sent to executors where the data is"]
    TS --> E["Executors run tasks in parallel"]
    E --> C["Final result back to the client"]
```
- ★ **Key idea:** you write a high-level program; **Spark takes responsibility for planning, distributing and executing** it across the cluster.

**Intermediate results and memory**
- Spark still reads from disk, but **intermediate results** (the output of one step, input of the next) are kept in RAM, close to the processing. Example: during a sale, products people searched a minute ago are served from memory, with no disk I/O.
- A dataset **bigger than RAM** is brought in **stage by stage**, not all at once; only the intermediate results stay in memory.
- Added note: Spark spills to disk when memory runs out. To keep a result in memory for reuse, call `cache()` or `persist()` yourself; shuffle output is also written to local disk between stages.

**Moving code to data, and failures**

| | Data to the model | Model to the data (Hadoop, Spark) |
|---|---|---|
| What moves | Large data over the network | A small program |
| Cost | Slow for big data | Cheap |

- ★ **Locality scheduling**: send the task to the worker node that already holds the data.
- **Slow or failed executor** (4 of 5 finished, 1 hangs): Spark does not give up. It **retries the task on another executor** holding a copy of the data, a configured number of times, and fails the job only after that. **Speculative execution** runs a duplicate of a slow straggler elsewhere; whichever finishes first wins and the other is cancelled.
- Added note: the live class said Hadoop cancels the whole job when heartbeats stop. Strictly, MapReduce also **re-runs failed tasks** (a limited number of attempts) and fails the job only after that. Spark's edge is that it recovers a lost partition from the **lineage** and skips the disk round trips.

**Interview answers to have ready**
- *What is an RDD?* Resilient (lineage), Distributed (partitions across nodes), Dataset (collection), and immutable.
- *Why is Spark a lazy evaluator?* It makes no execution until an action is called; it keeps a DAG plan and executes once, when the action arrives.

---

### 5. Evolution beyond Spark
- Spark solved **processing**. The next problems were **storage management, transactions, updates, deletes and versioning**, solved by the table formats in this week's earlier lessons ([Why Modern Table Formats](lesson-01-why-modern-table-formats.md), [Iceberg](lesson-02-apache-iceberg.md), [Delta Lake](lesson-03-delta-lake.md), [Hudi](lesson-04-apache-hudi.md)).

#### Q&A from the live class
- **Database to Hadoop/Spark?** Bring data from the database into the lake or HDFS; MapReduce or Spark processes it. Spark can also connect directly to databases and stores such as Redis or DynamoDB; the next session will show how Spark works with databases.
- **Lakes vs Hadoop?** A data lake is storage, Spark is processing: Spark combines with a lake, HDFS or other storage.
- **How big can an RDD be?** The question does not apply: an RDD is a data structure, not data, so it has no size.
- **What if the data does not fit in memory?** Spark brings the data in stage by stage and keeps only the intermediate results in RAM (see above).
- **Why use Spark when lakes like S3 exist?** A lake **stores**, Spark **processes**. Even with a lake, updates, deletes and versioning are still hard, which is why Hudi, Iceberg and Delta Lake were added: see [Why Modern Table Formats](lesson-01-why-modern-table-formats.md).
