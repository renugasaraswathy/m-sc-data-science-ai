---
title: "Lesson 1: Rule-Based Classification"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 5: Rule-Based Classification</span> → Lesson 1: Rule-Based Classification

---

# Rule-Based Classification

## Key Concepts

### 1. Foundations of Rule-Based Classification

#### What a rule-based classifier is
- Classification = predict a discrete label (spam / not spam, churn / stay) for a record with attributes `A1, A2, A3 …`. The model `F` can be a decision tree, or a **rule-based classifier**.
- ★ A rule-based classifier is a **collection of simple `IF condition THEN conclusion` rules**. It is popular because it is **intuitive and human-readable**.

```mermaid
flowchart LR
    A["Rule:<br/>IF condition THEN conclusion"] --> B["Left side (LHS)<br/>rule antecedent / precondition"]
    A --> C["Right side (RHS)<br/>rule consequent / conclusion"]
    B --> B1["attribute = value<br/>joined with AND"]
    C --> C1["the class label"]
```

| Term | Meaning |
|---|---|
| **Antecedent (precondition)** | the `IF` part: one or more `attribute = value` conditions joined with **AND** |
| **Consequent (conclusion)** | the `THEN` part: the predicted class label |
| **Triggered / covers** | the antecedent is true for a record, so the rule fires and the record is "covered" |
| **Simple rule** | uses one attribute, e.g. `IF age = youth THEN buys_computer = yes` |
| **Complex rule** | uses several, e.g. `IF age = youth AND student = yes THEN buys_computer = yes` |

- If the `IF` part is false (age ≠ youth) the rule is **not** triggered.

#### Judging a rule: coverage and accuracy
- A classifier can have hundreds of rules. Two numbers say how good each one is.

| Metric | Formula | Question it answers |
|---|---|---|
| **Coverage** | `n_covers / |D|` | How **broad** is the rule: for what fraction of all records does it fire? |
| **Accuracy** | `n_correct / n_covers` | When it fires, how often is it **right**? |

- `n_covers` = records where the antecedent is true. `n_correct` = of those, records whose actual class equals the rule's conclusion. `|D|` = total records.
- ★ Coverage says how often a rule applies; accuracy says how good it is when it applies. We want rules with **high accuracy**.

| | Meaning |
|---|---|
| High coverage, low accuracy | very general, but wrong most of the time |
| Low coverage, high accuracy | rarely fires, but right whenever it does |

#### Worked example: buys_computer (14 records)
- Attributes: age (youth / middle-aged / senior), income (low / medium / high), student (yes / no), credit rating (fair / excellent). Class: `buys_computer` yes / no.
- Rule: `IF age = youth THEN buys_computer = yes`
    - Fires for 5 of 14 records → **coverage = 5/14 = 35.7%**.
    - Of those 5, the actual class is *yes* for only 2 → **accuracy = 2/5 = 40%**.
    - So the rule is correct only 40% of the time it is used, worse than a coin flip, which makes it a poor rule.

---

### 2. Rule Generation: the Indirect Method

#### Two ways to get rules
```mermaid
flowchart TD
    A["How to generate rules"] --> B["Direct method<br/>read the data and write rules<br/>(RIPPER, CN2 → topic 3)"]
    A --> C["Indirect method<br/>build another model first,<br/>then extract rules from it"]
    C --> C1["e.g. decision tree (ID3, C4.5)<br/>or neural network"]
```

#### Extracting rules from a decision tree
```mermaid
flowchart TD
    A["Training data"] --> B["Build a decision tree<br/>(surrogate model)"]
    B --> C["Walk each path from root to a leaf"]
    C --> D["Conditions on the path → antecedent<br/>(joined with AND)"]
    C --> E["Leaf class label → consequent"]
    D --> F["One rule per leaf"]
    E --> F
```

- ★ **One rule per root-to-leaf path**, so the number of rules = the number of leaf nodes.
- Example tree (root = age) gives 5 rules:
    1. `IF age = youth AND student = no THEN no`
    2. `IF age = youth AND student = yes THEN yes`
    3. `IF age = middle-aged THEN yes`
    4. `IF age = senior AND credit = fair THEN no`
    5. `IF age = senior AND credit = excellent THEN yes`
- No information is lost: the rules hold exactly what the tree holds.

#### Two properties you get for free
| Property | Meaning | Why it helps |
|---|---|---|
| **Mutually exclusive** | for any record, **at most one** rule fires | no conflicting predictions |
| **Exhaustive** | for any record, **at least one** rule fires | every record gets a prediction |

#### Rule simplification
- Tree-path rules can be long. Example: an intrusion-detection system scans **millions of packets** (malicious / benign) against many rules; every extra condition is another comparison, so long rules make it slow.
- **Simplify (prune)** a rule by dropping conditions: a path need not start from the root.
    - `IF refund = no AND marital = married THEN no` → `IF marital = married THEN no`
- ★ Cost: simplified rules **lose mutual exclusion and exhaustiveness**, so two problems appear.

```mermaid
flowchart TD
    A["Simplified rules"] --> B["Not mutually exclusive<br/>several rules fire for one record"]
    A --> C["Not exhaustive<br/>no rule fires for a record"]
    B --> B1["Need a conflict-resolution strategy"]
    C --> C1["Need a default rule"]
```

#### Problem 1: conflicts (more than one rule fires)
- Example: `R1: IF temperature > 80 THEN yes` and `R2: IF wind = strong THEN no`. A record with temperature 85 and strong wind fires both, with different answers.
- Fix: put the rules in an **order** and use the **first rule that fires**; ignore the rest.

| Strategy | How rules are ordered |
|---|---|
| **Size ordering** | the rule with the **most conditions** (toughest antecedent) goes first, the simplest last |
| **Rule-based ordering** | rank each rule by its own quality: **accuracy**, coverage, antecedent size, or **expert advice** |
| **Class-based ordering** | group the rules that predict the same class, then order the **groups** with the most important class first |

- Class-based examples: intrusion detection → *malicious* rules above *benign*; cancer detection → *cancer* rules above *benign*. The costlier error is the class you check first.
- Example: 5 ordered rules, a test record fires rules 4 and 5 with different classes → the higher-ranked one wins.

#### Problem 2: no rule fires → default rule
- **Default rule**: `IF (no condition) THEN class`, always placed **last** so it fires only when nothing else does.
- Predict the **majority class**, or the more important class (e.g. *malicious* / *cancer*, so a human reviews it later) rather than the less important *benign*.

#### The finished indirect-method classifier
```mermaid
flowchart LR
    A["Build decision tree"] --> B["Extract rules<br/>(1 per leaf)"]
    B --> C["Simplify rules"]
    C --> D["Order rules<br/>(accuracy, coverage, size, class, expert)"]
    D --> E["Add default rule at the end"]
```

---

### 3. Rule Generation: the Direct Method (Sequential Covering)

- **Direct method:** learn rules straight from the data, with no surrogate model. Best-known algorithms: **CN2** and **RIPPER**, both built on **sequential covering**.
- **Sequential** = learn rules one at a time. **Covering** = once a rule is learned, remove the records it covers.

#### The 5-step algorithm
```mermaid
flowchart TD
    A["1. Start with all training data<br/>and an empty rule set"] --> B["2. Learn-One-Rule<br/>write a rule covering many records of<br/>ONE class and very few of the other"]
    B --> C["3. Remove the records covered by the rule"]
    C --> D{"4. Records left and<br/>new rules still accurate enough?"}
    D -->|"yes"| B
    D -->|"no"| E["5. Add the default rule"]
```

- Picture it on a 2-D scatter of positive and negative points: rule 1 boxes a group of mostly positive points, those points are removed, rule 2 boxes the next group, and so on.
- A rule covering only one class has accuracy 100%; one covering a few of the other class has slightly lower accuracy. Stop when accuracy falls below a threshold or no records remain.

#### Learn-One-Rule: start broad, then tighten
```mermaid
flowchart LR
    A["A3 = 1<br/>covers positives and negatives<br/>accuracy poor"] --> B["A3 = 1 AND A1 = 2<br/>mostly positives<br/>accuracy better"]
    B --> C["A3 = 1 AND A1 = 2 AND A8 = 5<br/>only positives<br/>accuracy 100%"]
```

- ★ Start with a general rule and **keep adding conditions (AND)** until accuracy reaches the threshold. Then fix this rule, remove what it covers, and learn the next.

#### FOIL information gain: is the rule improving?
- Checks whether adding a condition made the rule **purer**, much like information gain for trees.
- **Added note:** the transcript's formula was unreadable. The standard form is below, where `p0, n0` = positive / negative records covered **before** adding the condition and `p1, n1` = **after**:

```
FOIL gain = p1 × ( log₂( p1 / (p1 + n1) ) − log₂( p0 / (p0 + n0) ) )
```

- Gain **positive** → the rule got better, keep going. Stop when it reaches the accuracy threshold.

---

### 4. Advantages of Rule-Based Classifiers

| Advantage | Why |
|---|---|
| **Highly interpretable** | you can trace *why* a prediction was made: which rule fired and which conditions held |
| **Highly expressive** | as much information as a decision tree |
| **Fast** | e.g. firewalls and intrusion detection: *if traffic comes from this IP, allow; otherwise block*, with all ports closed except 2 or 3 |
| **Good accuracy** | comparable to other modern classifiers |

- ★ Prediction accuracy is only part of the story: with rules you can also **inspect and validate the logic** behind each prediction.
