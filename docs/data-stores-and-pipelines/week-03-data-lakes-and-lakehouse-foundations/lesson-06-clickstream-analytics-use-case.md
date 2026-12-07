---
title: "Lesson 6: Clickstream Analytics Use Case"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 3: Data Lakes and Lakehouse Foundations</span> → Lesson 6: Clickstream Analytics Use Case

---

# Clickstream Analytics Use Case

## Key Concepts

### 1. The scenario
- Every interaction on an online shop (landing on home, searching, viewing a product, adding to cart, checkout, payment, purchase) is an **event**. A log of these events is **clickstream data**, a trail of a user's journey.

| What we can do | Example |
|---|---|
| Most-viewed products | 40% of visitors view one sneaker → promote, restock or discount |
| Understand the user journey | Home → category → product → cart → checkout; big drop between cart and checkout hints at friction (shipping cost, slow payment) |
| Personalise recommendations | 10 minutes on DSLR cameras → suggest lenses and tripods |
| Detect abnormal behaviour | One IP viewing thousands of products in seconds → a bot |
| Track campaigns | How many from a Diwali-sale ad actually bought |
| Cart-abandonment reasons | See at which stage users drop off |
| Conversion by segment | Device, city or campaign |

- ★ It drives revenue: marketing targets better, product improves UX, fraud teams act, management decides with data. Data engineers collect, store and make it usable near real time.

---

### 2. The pipeline (Bronze → Silver → Gold with Spark)

```mermaid
flowchart LR
    A["Website events"] -->|"ingest"| B["Bronze: raw S3<br/>partitioned by event type"]
    B -->|"Spark DataFrame<br/>(in memory)"| C["Silver: cleaned Parquet<br/>partitioned by event_date"]
    C --> D["Gold: aggregations<br/>campaign, device, city, hour"]
    D --> E["BI / reports"]
```

#### Bronze
- Raw clickstream in S3, partitioned by **event type**: add_to_cart, checkout, homepage, payment, purchase, search, view_product
- About **1 lakh users and nearly 1 million events**
- Different events carry different fields: a *view product* event has user ID, session ID, event time, product ID, city, device type (desktop, mobile, tablet), campaign (or none) and IP address; a *homepage* event has product ID null
- Loaded from disk into a Spark DataFrame (memory) for fast processing

#### Silver (clean and enrich)
- Cast event time to a proper **timestamp**
- Drop rows where **event_type is null** (useless for analysis)
- Derive extra columns: event date, hour, day, month, year
- Write to the silver S3 path as **Parquet**, partitioned by **event_date**, compressed with **Snappy** by default

#### Gold (analytics)
| Question | How |
|---|---|
| Total purchases per campaign | Filter purchase events, group by campaign, sum purchase value |
| Conversion rate by device | Add-to-cart events vs purchase events per device type. Overall: 47,943 add-to-cart vs 47,605 purchases, about 99%. Desktop had the most purchases. |
| Product views per city | Views per product ID in each city (e.g. Bangalore) |
| Device usage by city | e.g. about 67,197 mobile users in Bangalore |
| Hourly active users | e.g. about 34,000 active users at hour 12 |
| Top campaigns by purchase | Facebook ad led with about 35,784 purchases, so keep investing in it |
| Users with several simultaneous sessions | Spot possible fraud or bots scraping the site |

- Results can be written back to the gold layer (S3) or exposed as tables on top of it
- Business payoff: better sales, GMV, revenue and profit
- ★ The use case ties the week together: lake (S3) + Medallion layers + Parquet + Spark
