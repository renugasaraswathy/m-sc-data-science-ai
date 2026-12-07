---
title: "Lesson 2: Medallion Architecture"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 3: Data Lakes and Lakehouse Foundations</span> → Lesson 2: Medallion Architecture

---

# Medallion Architecture

## Key Concepts

### The three layers
- A layered way to organise a lake so data is reliable, clean and ready for analytics
- Analogy: a juice factory. Raw fruit from the farm (Bronze) → washed, sorted, cut (Silver) → blended and bottled (Gold)

```mermaid
flowchart LR
    S["Batch + streaming sources"] --> BR["Bronze<br/>raw, as-is"]
    BR --> SI["Silver<br/>cleaned, conformed"]
    SI --> GO["Gold<br/>business-ready aggregates"]
    GO --> BI["BI tools and ML models"]
```

| Layer | What it holds | Typical work |
|---|---|---|
| **Bronze** | Data exactly as it comes (JSON web logs, supplier CSVs, IoT readings), including duplicates and missing values | None: ★ "don't throw anything away" so you can always reprocess |
| **Silver** | Cleaned and organised data | Fix formats (one date format), remove duplicates, convert currency, merge customer details from several systems, drop bot traffic |
| **Gold** | Data shaped for a business purpose | Aggregations and KPIs (monthly sales by region, conversion rate), ready for reports, dashboards, AI |

### Example: top 5 most visited pages in the last 7 days
```mermaid
flowchart TD
    A["Bronze: clicks_raw.csv<br/>session ID, user ID, timestamp, page URL, user agent<br/>(duplicates and missing values kept)"]
    A --> B["Silver: proper timestamp, bots removed,<br/>URLs trimmed to the page type, de-duplicated"]
    B --> C["Gold: group by page type, count visits,<br/>sort, take top 5"]
```

- Sample gold result: home page 3 visits, product page 1, search page 1; can extend to funnel analysis, time on page, conversion rates
- Benefit: analytics rest on trusted, high-quality data, and the original source is always there to reprocess
