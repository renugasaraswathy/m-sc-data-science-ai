---
title: "Lesson 1: Association Rule Mining"
---

[Machine Learning](../index.md) → <span class="week-crumb">Week 13: Association Rule Mining</span> → Lesson 1: Association Rule Mining

---

# Association Rule Mining

## Key Concepts

### 1. Introduction to Association Rule Mining and Market Basket Analysis

#### What it is
- **Association rule mining** is an **unsupervised** technique: from unlabelled data, find **which items occur together** and write that as rules.
- Clustering finds **groups of similar objects**. Association rule mining finds **items that are frequently bought together**.
- It is **not prediction**: there is no target. It measures the **strength of co-occurrence**.

```mermaid
flowchart TD
    A["Unlabelled data"] --> B["Clustering: groups of similar objects"]
    A --> C["Association rules: items that occur together"]
```

#### The data: a transaction log
| Transaction ID | Items bought |
|---|---|
| 1 | milk, bread |
| 2 | bread, diaper, beer, egg |
| ... | ... |

- A supermarket bill = one **transaction**. One customer can create many transactions (a morning visit and an evening visit are two).
- Big supermarkets create **lakhs of transactions a day**, so we need a systematic way to find the patterns.
- A **rule** looks like `X → Y`: **`X` is the antecedent** (the "if") and **`Y` is the consequent** (the "then"). Example: *bread → milk*. We want only **frequent** patterns, not once-in-a-while ones.

```mermaid
flowchart LR
    A["Step 1: find the FREQUENT itemsets"] --> B["Step 2: derive rules from them"]
```

- ★ **Association, not causation.** *bread → milk* means people **frequently** buy milk with bread. It does **not** mean buying bread **causes** milk to be bought, and it is not "100% of the time".

#### Market basket analysis (the classic use)
Look inside customers' baskets in past transactions, find the products bought together, then act on it:

| Decision | Example |
|---|---|
| **Shelf layout / product placement** | put milk and bread shelves near each other; popular chips brand at eye level with the cheaper in-house brand beside it |
| **Bundle pricing / promotions** | discount milk 5%, bundle it with bread; promote slow-moving stock (e.g. a sugar-free product) by pairing it with something popular |
| **Recommendations (online)** | "people who bought this laptop also bought a bag and headphones", shown just above the reviews |
| **Inventory planning** | washing-machine spares: electronics parts stocked in humid Goa, filters in hard-water regions |

- *The diaper and beer story* (a US store): on Friday evenings men aged 30 to 40 who bought diapers also bought beer (game night). A strange-looking rule makes sense **once you know the context**.
- *Marketing associations* are the same idea in the mind: "Samosa tastes better with Coke".
- Other uses: recommendation engines, web click streams, "my name is …" auto-complete in text.
- Related terms: **frequent itemset** (items bought together often), **frequent subsequence** (PC → OS → antivirus, in order), **frequent substructure** (a frequent part of a tree or graph).

#### Practical points from the live class
- Supermarkets and online shops use this to **arrange shelves and pick recommendations**. Online, related items are shown **just above the reviews** because almost everyone scrolls there.
- ⚠ A discovered association does **not guarantee** that a promotion will raise sales. It is a **hit and trial**; test it.
- Many shoppers walk in for **one item** and leave with several; the layout is designed for that.

---

### 2. Terminology and the Measures: Support, Confidence and Lift

#### Terminology
| Term | Meaning | Example |
|---|---|---|
| **Itemset** | a set of one or more items | `{milk, bread, diaper}` |
| **k-itemset** | an itemset with `k` items | the one above is a **3-itemset** |
| **Support count** `σ(X)` | **number of transactions** that contain `X` | `{milk, bread, diaper}` bought together in 2 of 5 transactions → `σ = 2` |
| **Support** `s(X)` | support count ÷ total transactions | `2 / 5 = 40%` |
| **Frequent itemset** | support ≥ **minimum support** (`minsup`) | |
| **Rule** `X → Y` | if `X` is bought, `Y` tends to be bought too; `X`, `Y` are itemsets and do not overlap | `{milk, diaper} → {beer}` |

- Simplifying assumptions in the lecture: each item appears **at most once per basket** (quantity is ignored), and each item is one product (no sizes or varieties).

#### The two basic measures of a rule `X → Y`
```mermaid
flowchart LR
    A["Support: how often X and Y appear TOGETHER<br/>(how common the rule is)"] --> C["Keep only rules that are both<br/>common AND reliable"]
    B["Confidence: when X appears, how often Y does too<br/>(how reliable the rule is)"] --> C
```

**Formulas**
- Support: `support(X → Y) = σ(X ∪ Y) / N`  (`N` = total transactions)
- Confidence: `confidence(X → Y) = σ(X ∪ Y) / σ(X) = support(X ∪ Y) / support(X)`
- Lift: `lift(X → Y) = confidence(X → Y) / support(Y)`

**Worked example (5 transactions, rule `{milk, diaper} → {beer}`):**
1. `{milk, diaper, beer}` appears in **2** transactions → support = `2/5 = 0.40 = 40%`.
2. `{milk, diaper}` appears in **3** transactions.
3. Confidence = `2/3 ≈ 0.67 = 67%`.
4. Reading: *of the customers who buy milk and diaper, 67% also buy beer.*

★ **Key observation:** every rule made from the **same itemset** has the **same support** (the numerator is the same) but **different confidence** (the denominator changes). E.g. from `{milk, diaper, butter}`: `{milk, diaper} → butter` may be 60% but `{milk, butter} → diaper` 100%.

#### Why lift is needed (live class)
- Support says how often items occur together; confidence says how likely `Y` is given `X`. But if `Y` is **very popular** (everyone buys milk), confidence is high **even if there is no real link**.
- **Lift** compares the rule with what you would expect if `X` and `Y` were **independent**.

| Lift | Meaning |
|---|---|
| **> 1** | **positive association**: they occur together **more** than chance |
| **= 1** | **no association** (independent, e.g. milk and baby diapers) |
| **< 1** | **negative association**: together **less** than expected |

**Worked example (live class):** 1,000 transactions; 200 contain bread, 300 contain milk, 120 contain both. Rule `bread → milk`:
- Support = `120 / 1000 = 12%`
- Confidence = `120 / 200 = 60%`
- Support of milk = `300 / 1000 = 0.30`
- Lift = `0.60 / 0.30 = 2.0` → **greater than 1**: a bread buyer is **twice as likely** to buy milk as a random customer.

**A coincidence example:** if detergent and baby diapers appear together in 100 of 1,000 transactions (support 10%) that is below a 30% threshold; it is chance, not a rule, so you would **not** put diapers beside detergent.

#### The brute-force problem
- With `d` items there are `2^d` possible itemsets and `3^d − 2^(d+1) + 1` possible rules.
- **Worked example:** `d = 6` → `2^6 = 64` itemsets and `3^6 − 2^7 + 1 = 729 − 128 + 1 = 602` rules. For 5 items: `2^5 = 32` itemsets.
- Brute force (list everything, count everything) explodes with `d`, hence the Apriori principle in the next topic.

> **Added note:** `2^d` counts the empty set too; the number of non-empty itemsets is `2^d − 1` (63 for `d = 6`).

---

### 3. The Apriori Algorithm

#### The Apriori principle
- **If an itemset is frequent, then all of its subsets are frequent.**
- Flipped round (the useful form): **if an itemset is infrequent, all of its supersets are infrequent**, so they can be **pruned without counting**.
- Why: support never grows when you add items: `X ⊆ Y ⟹ support(X) ≥ support(Y)`. This is the **anti-monotone property of support**.
- *Example:* if `{Coke}` is bought only once and the minimum is 2, then `{Coke, bread}`, `{Coke, milk, beer}` and every other set containing Coke can be dropped.

> **Added note:** the live class said "if bread is frequent and milk is frequent, then bread-and-milk together must be frequent". That is **not** guaranteed: two popular items can still rarely be bought together. The principle runs the other way: a **frequent** set has **frequent** subsets. Items that are frequent are only **candidates** for building bigger sets; the bigger set must still be **counted**.

#### The algorithm
Notation: `C_k` = candidate `k`-itemsets, `F_k` (also called `L_k`) = frequent `k`-itemsets.

```mermaid
flowchart TD
    A["k = 1: generate candidate 1-itemsets C1"] --> B["Count support, keep those with support >= minsup: F1"]
    B --> C["Generate candidate (k+1)-itemsets from F_k"]
    C --> D["Prune any candidate that has an infrequent subset"]
    D --> E["Count the support of the remaining candidates"]
    E --> F["Keep those with support >= minsup: F_k+1"]
    F --> G{"Is F_k+1 empty?"}
    G -->|"no"| C
    G -->|"yes"| H["Stop. All frequent itemsets found: F1 + F2 + ..."]
```

#### Worked example (minsup count = 2, minconf = 75%)
| Transaction | Items |
|---|---|
| T1 | A, B, C |
| T2 | A, C |
| T3 | A, D |
| T4 | B, E, F |

1. **C1** (singles) with support counts: `A=3, B=2, C=2, D=1, E=1, F=1`.
2. **F1**: keep count ≥ 2 → `{A}, {B}, {C}`. `D, E, F` are infrequent, so any set containing them is **never generated**.
3. **C2** from F1: `{A,B}=1, {A,C}=2, {B,C}=1`.
4. **F2**: only `{A,C}` (count 2).
5. **C3** from F2 is empty → **stop**. Frequent itemsets: `{A}, {B}, {C}, {A,C}`.
6. **Rules from `{A,C}`** (support = `2/4 = 50%`):
    - `A → C`: confidence = `σ(A,C)/σ(A) = 2/3 = 67%` → **below 75%, rejected**.
    - `C → A`: confidence = `σ(A,C)/σ(C) = 2/2 = 100%` → **kept**.
7. Result: the only strong rule is **`C → A`** (support 50%, confidence 100%).

> **Added note:** the video first wrote 75% for `A → C` while working it out, then corrected it to `2/3 ≈ 66-67%`. The correct figure is `2/3`.

#### Generating rules efficiently
- From each frequent itemset, split it into antecedent `X` and consequent `Y`, compute confidence, keep rules with `confidence ≥ minconf`.
- The Apriori idea also prunes rules. Moving items **from the antecedent to the consequent** can only **lower** confidence:
  `conf(ABC → D) ≥ conf(AB → CD) ≥ conf(A → BCD)`
  because the numerator `σ(ABCD)` is the same while the denominators satisfy `σ(ABC) ≤ σ(AB) ≤ σ(A)`.
- So: start with rules whose consequent has **1 item**, drop those below `minconf`, then **merge the survivors** to try consequents of 2 items, and so on. If `AB → CD` fails, any rule with a bigger consequent from the same itemset also fails.

#### Limitations
| Problem | Why |
|---|---|
| **Repeated database scans** | each level (`C1`, `C2`, …) needs another pass over millions of transactions to count support: slow and expensive |
| **Candidate explosion** | a **low** `minsup` produces huge numbers of candidates, and unrelated items start to look "frequent" |
| **Memory and compute** | all those candidates must be held and counted |

- **Ways to improve**: drop rare items early, **tune `minsup` properly**, reduce unnecessary candidate generation. A faster alternative that avoids repeated scanning is **FP-growth** (not covered in this course).
- ★ A low support threshold making `{milk, liquid detergent}` "frequent" does **not** mean they are related.

---

### 4. Preparing the Data and a Worked Demo (covered in the live class)

#### Preparing transaction data
```mermaid
flowchart TD
    A["Raw rows: transaction ID, product"] --> B["Group all products by transaction ID (one basket each)"]
    B --> C["Remove duplicates and returned items"]
    C --> D["Normalise names (Apple vs apple)"]
    D --> E["One-hot encode: True/False per product per basket"]
```

- Case matters: `APPLE` and `apple` would be counted as **different** products unless you normalise.
- `minsup` is a **hyperparameter** and can be tuned like any other.

#### Demo with `mlxtend`
```mermaid
flowchart LR
    A["TransactionEncoder (one-hot baskets)"] --> B["apriori(min_support, max_len)"]
    B --> C["association_rules (support, confidence, lift)"]
    C --> D["Filter: support, confidence, lift thresholds"]
    D --> E["Business action"]
```

- Install **`mlxtend`**; import `TransactionEncoder` (`mlxtend.preprocessing`) and `apriori`, `association_rules` (`mlxtend.frequent_patterns`).
- **Data**: a synthetic data set of **600 baskets** over 15 products (baby wipes, biscuits, bread, butter, cheese, coffee, diaper, egg, milk, pasta, rice, shampoo, sugar, tea, tomato sauce). Most baskets had **3 or 4 items**.
- **Popularity** (items out of 600): milk 174, cheese 171, coffee 143, tomato sauce 132, bread 130.
- **Thresholds**: `min_support = 0.05` ran fine; **0.3 gave no frequent itemsets**; the demo used **0.1** with `max_len = 3`. Frequent pairs included pasta + tomato sauce, sugar + coffee, coffee + biscuits, cheese + eggs, cheese + butter, milk + bread, cheese + milk.
- **Reading a rule**: `pasta → tomato sauce` had **support 0.19, confidence 0.89, lift ≈ 4.06**.
    - Check: support of tomato sauce = `132/600 = 0.22`, so lift = `0.89 / 0.22 ≈ 4.05` ✓.
    - Meaning: the link is **far stronger than popularity alone**; buying pasta makes tomato sauce about four times as likely.
- Rules also came out in **both directions** (pasta → tomato sauce **and** tomato sauce → pasta); sugar ↔ coffee, biscuits ↔ coffee (lift ≈ 3.4), egg ↔ butter (lift ≈ 2.3).
- **Filter for business use**: support > 10%, confidence > 40%, lift > 1.
- **Use the output for**: product recommendations, bundling, **store layout** (which shelf holds what), and **promotions** to move slow stock.

> **Added note:** the live class read the filter aloud with garbled numbers; the thresholds actually used were **support > 0.10, confidence > 0.40 and lift > 1**.
