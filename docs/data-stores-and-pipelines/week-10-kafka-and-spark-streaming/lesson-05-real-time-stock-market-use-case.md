---
title: "Lesson 5: Real-Time Stock Market Use Case"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 10: Kafka and Spark Streaming</span> → Lesson 5: Real-Time Stock Market Use Case

---

# Real-Time Stock Market Use Case

*Goal: a real-time analytics pipeline that mimics how hedge funds, trading bots or analysts watch stock prices, news sentiment and market behaviour to produce live insights and alerts. It ties together Kafka and Spark Structured Streaming; the "dashboard" is the console.*

## Key Concepts

### Architecture
- Ingredients: live **stock prices** (Yahoo Finance library), **news headlines** for each stock, **sentiment scores** (NLTK's VADER), **Spark Structured Streaming**, **Kafka** for message passing, **console** output.
- Added note: the transcript writes "Wazer" or "weather" for **VADER**, a pre-trained sentiment lexicon in NLTK, and "Yahoo underscore Finance" for the `yfinance` library.

```mermaid
flowchart LR
    API["Live stock prices<br/>and news"] --> PR["Spark producer:<br/>fetch, score sentiment, enrich"]
    PR --> KT["Kafka topic<br/>stock-stream"]
    KT --> CO["Spark consumer:<br/>real-time KPIs"]
    CO --> OUT["Console output<br/>(or a real-time DB and BI tool)"]
```

### The producer
1. Download the **sentiment lexicon** and create the sentiment analyser; start a Spark session.
2. Track three stocks: **Apple, Microsoft, Google**. Set the Kafka broker and topic `stock-stream`.
3. Two helper functions: `get_stock_price` (latest price) and `get_sentiment` (latest news headlines and their sentiment score). They are wrapped as **UDFs** (user-defined functions) so Spark can call them per row.
4. **Expand each row to all symbols**: add an array column of the three symbols and use **`explode`** so one stream tracks several stocks.
5. **Enrich** each row with live price and sentiment.
6. **Format for Kafka**: key = the **stock symbol**; value = a **JSON string** of symbol, price, news and timestamp (Kafka wants string key and value).
7. `writeStream` to Kafka with the broker and topic, a **checkpoint location** (offsets, for fault tolerance) and output mode **append** (append-only suits a Kafka sink).
- Run for about **five minutes** only, to avoid overloading the Kafka topic on the demo EC2 machine.

### The consumer and its KPIs
- Define the same schema as the producer: **symbol, price, news, timestamp**. Set thresholds (positive and negative sentiment, momentum change to flag up or down, headlines per minute for a news burst).
- `readStream` from Kafka with `startingOffsets = earliest` (earliest = the first message, for example offset 0 of 0-1000; `latest` = only new ones), cast `value` to string, parse JSON, **split the news column into headline and sentiment**, cast price to double.

| KPI | What it tells you |
|---|---|
| **Moving average and volatility** (5-minute **tumbling window**, average and standard deviation) | How stable the market is |
| **Momentum** (open vs close, percentage change) | Is the price jumping or dropping |
| **Sentiment signal** | **Buy, sell or hold** based on news sentiment |
| **Divergence detection** | News sentiment and price move in **opposite** directions |
| **Volatility spike** | High standard deviation: possible abnormal price movement |
| **News burst** | Too many headlines in a short time (for example about 60 headlines for Microsoft) |
| **Stock-level sentiment index** | Average sentiment per stock over time |
| **Market-level sentiment index** | Sentiment aggregated across all stocks |

```mermaid
flowchart TB
    R["Kafka stream"] --> P["Parse and enrich"] --> W["5-minute tumbling window"]
    W --> K1["Moving average, volatility"]
    W --> K2["Momentum"]
    W --> K3["Sentiment signal: buy, sell, hold"]
    W --> K4["Divergence, volatility spike, news burst"]
    W --> K5["Stock and market sentiment index"]
```

### Running the demo
1. Check Kafka is running (it was not): start **ZooKeeper**, then the **Kafka server**; list topics (none).
2. **Create the `stock-stream` topic**; list again.
3. Open a second session for the consumer; **start the producer**, then start the **consumer** while the producer keeps producing.
4. Output on the console: symbol, price, headline, sentiment, then each KPI. In the demo: signal "**neutral, hold**" (sentiment 0, since the headlines were from the previous day and carried no sentiment), a **news burst** for Microsoft, **no volatility spike**, open and close prices with percentage change, volatility per stock.
5. After five minutes the producer was stopped; the consumer stopped receiving data but kept computing on what it already had.
- To go further: write results to a **real-time database** and connect a BI tool instead of printing to the console.
- Added note: the transcript says "V8 tools"; it means BI tools. The demo output is not investment advice: with no sentiment in the news, "hold" is simply the default.

### Why this use case matters
| Concept | Where it shows up |
|---|---|
| Producer and topic | Spark job writing enriched JSON to `stock-stream` |
| Key by symbol | Same stock stays in the same partition, ordered |
| Consumer and offsets | Reads from `earliest`, checkpoint tracks progress |
| Structured Streaming | Windowed aggregations, `from_json`, output modes |
| Micro-batch vs real-time | Streaming KPIs refreshed continuously |
