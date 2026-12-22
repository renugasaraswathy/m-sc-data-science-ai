---
title: "Lesson 3: Calling REST APIs"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 7: Batch Data Ingestion</span> → Lesson 3: Calling REST APIs

---

# Calling REST APIs

```mermaid
flowchart LR
    A["REST API"] -->|"GET with requests"| B["JSON response"] --> C["Python list of records"] --> D["spark.createDataFrame"] --> E["Write Parquet to the lake"]
```

## Key Concepts

### 1. API-based batch ingestion
#### Why use APIs
- Use an API when you **cannot reach the database directly** (typical of SaaS providers), when data changes in **small, frequent chunks** rather than big dumps, or when the system offers REST endpoints made for integration.
- Example: fetch the day's weather from a public API such as OpenWeatherMap instead of downloading a whole dataset.
- Analogy: the API is a **waiter**; you ask for exactly what you need and get it in a consistent format, instead of walking into the kitchen (the database).

#### Python libraries
| Library | Notes |
|---|---|
| **requests** | Simple, human-friendly, the default for batch jobs |
| **httpx** | Supports **async** calls; useful for many parallel requests |
| **urllib** | Built into Python, lower level, rarely used in pipelines |

#### HTTP methods
| Method | Purpose |
|---|---|
| **GET** | Fetch data |
| POST | Create or send data |
| PUT | Update data |
| DELETE | Remove data |

- ★ Batch ingestion mostly uses **GET**, because the goal is to pull data in.

#### The basic pattern: send, check status, parse
```python
import requests

resp = requests.get(url)
if resp.status_code == 200:      # success
    data = resp.json()           # parse
    print(data)
else:
    print(f"Request failed: {resp.status_code}")   # log the error
```

---

### 2. Pagination
- APIs return a **limited number of records per call** (say 100 of 10,000). Loop through pages until no data is left.

```python
page, results = 1, []
while True:
    data = requests.get(url, params={"page": page}).json()
    if not data:            # empty page = no more data
        break
    results.extend(data)
    page += 1
```
- ★ Stop on an **empty page**, otherwise keep appending and increase the page counter. Analogy: flipping through a multi-volume book until it ends.

---

### 3. Demo: weather API into the data lake
```python
cities = {"London": (51.5, -0.12), "New York": (40.7, -74.0), "Tokyo": (35.7, 139.7)}
rows = []
for city, (lat, lon) in cities.items():
    r = requests.get(weather_url, params={"latitude": lat, "longitude": lon}).json()
    rows.append((city, r["temperature"], r["windspeed"], r["time"]))   # field names depend on the API

df = spark.createDataFrame(rows, ["city", "temperature", "wind_speed", "time"])
df.show()
df.write.mode("overwrite").parquet(s3_path)
```
- Loop over cities, call the API with each city's coordinates, collect the results in a list, convert it to a **DataFrame** with `spark.createDataFrame`, then write it to the lake.
- Added note: the narration at the start says "CSV", but the demo code writes **Parquet** to S3; Parquet is used here.
- Pagination can be added to this loop to fetch complete datasets.
