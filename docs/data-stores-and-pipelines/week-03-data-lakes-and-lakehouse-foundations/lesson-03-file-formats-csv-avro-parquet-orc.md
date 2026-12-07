---
title: "Lesson 3: File Formats (CSV, Avro, Parquet, ORC)"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 3: Data Lakes and Lakehouse Foundations</span> → Lesson 3: File Formats (CSV, Avro, Parquet, ORC)

---

# File Formats (CSV, Avro, Parquet, ORC)

## Key Concepts

### CSV
- Comma-separated values: one line per row, values separated by commas
- Popular because it is simple (a text editor will do), universal (Excel to Python) and human-readable
- ★ **Weakness: no data types enforced.** A row with age = "thirty" next to age = 25 is stored as-is; Parquet would reject it
- Use for small datasets, quick sharing, readability. Avoid for large-scale analytics, frequent queries and nested data.

### Apache Parquet (columnar)
- Stores data **column by column**
- Better compression (e.g. 100 GB can shrink to 40 to 50 GB), reads only the columns needed (a 100-column table where you need 2: CSV reads 100, Parquet reads 2), **schema enforcement** (wrong types caught early), supports arrays and structs
- Not human-readable; read it through Spark or Pandas along with its schema
- Best for analytics

### Apache Avro (row-based)
- Compact **binary row** format, fast writes, ideal for streaming and ingestion (popular with Kafka and real-time pipelines)
- **Self-describing**: the schema (JSON) is embedded in the file, so any reader knows the structure
- ★ Parquet = columns together, great for analysis. Avro = rows together, great for streaming. Both carry a schema.

### Comparison and benchmark
| | CSV | Avro | Parquet | ORC |
|---|---|---|---|---|
| Layout | Row | Row | Columnar | Columnar |
| Compression | None | Built-in (Snappy) | Built-in (Snappy, gzip) | Built-in (Zlib, Snappy) |
| Schema | No | Yes | Yes | Yes |
| Nested data | No | Yes | Yes | Yes |
| Read speed (analytics) | Slow | Medium | Fast | Fastest (Hive/Spark) |
| Write speed | Very fast | Fast | Moderate | Moderate |
| Storage size | Large | Smaller | Smaller | Smallest |
| Best for | Small data and sharing | Streaming and ingestion | General analytics | Heavy Hadoop/Hive analytics |
| Compatibility | Universal | Big-data tools | Universal analytics tools | Hadoop ecosystem |

**Benchmark: NYC taxi data, 1 million rows**

| | CSV | Avro | Parquet | ORC |
|---|---|---|---|---|
| Size | about 250 MB | about 120 MB | about 60 MB | about 55 MB |
| Query time | 3.2 s | 2.5 s | 0.6 s | 0.5 s |
| Write time | 0.8 s | 0.9 s | 1.4 s | 1.5 s |

- ★ Rule of thumb: CSV for small shareable data, Avro for streaming and ingestion, Parquet or ORC for analytics in a modern lake

#### Practical points from the live class
- ★ **How Parquet reads a file** (the layout is a file → row groups → a column chunk per column per group):

```mermaid
flowchart LR
    A["1. Read file metadata"] --> B["2. Locate the needed row groups"]
    B --> C["3. Pick only the needed column chunks"]
    C --> D["4. Decode / decompress"]
    D --> E["5. Aggregate in the query engine"]
```

- So I/O is cut twice: by **row-group selection** (skip groups that can't match, using the metadata) and by **column selection** (read only what the query uses). Example: revenue for bookings 101 to 110 that all sit in row group 1 → read only that group, only the booking ID and fare chunks.
- Added note: the lecturer called the metadata "a metadata file". In Parquet it is stored **inside the file** (in the footer). How rows are split into groups is decided by the writer (usually by size or row count, in write order), not by a business rule; the footer keeps min/max statistics per group, which is what lets the reader skip groups.
- ★ **Three different ideas, often confused**:

| | Question it answers | Kind of thing | Example |
|---|---|---|---|
| **Partitioning** | Which subset of data should we scan? | Data organisation | `year=2026/month=10` folders |
| **Indexing** | How do we find matching records quickly? | Access structure | booking_id → index → page |
| **Columnar layout** | Which attributes should we read? | Physical storage | read only city and fare |

- Combine them: partition pruning → index / metadata filtering → column selection → scan
- In practice, raw CSV/JSON lands in the lake first and is converted to Parquet for analysis (see Lesson 4)

#### Practical points from the live class (follow-up session)
- **Parquet is a file format, not a tool.** Columnar storage makes analytics faster, but "columnar is faster than row" is never absolute; it depends on the workload.
- **How row groups are decided**: the number of rows per row group is set by the **Parquet writer's configuration** (target row-group size). Inside each row group, the data is split again by column.
- ★ **Predicate pushdown vs projection pushdown** (a common interview question):

```mermaid
flowchart TD
    Q["Query: WHERE year = 2026 AND fare > 5000<br/>SELECT driver, fare"] --> P["1. Partition pruning<br/>read only the year=2026 files"]
    P --> R["2. Predicate pushdown<br/>use each row group's min/max for fare<br/>skip groups that cannot match"]
    R --> C["3. Projection pushdown<br/>read only the driver and fare column chunks"]
    C --> OUT["Result"]
```

| | Reduces | How |
|---|---|---|
| **Predicate pushdown** (row-group pruning) | Rows / data considered | The filter is pushed down to the storage layer; per-row-group **min and max** statistics in the metadata show which groups can't contain matches (e.g. a group with fare 500 to 1,500 can't hold fare > 5,000). More than one group may qualify. |
| **Projection pushdown** | Columns read | Only the column chunks the query selects are read. With `SELECT *` every column is needed, so only row-group skipping helps. |

- Min and max are kept **per row group**, not for the whole file.
- In SQL, filters (WHERE) are logically applied before the projection (SELECT); pushdown applies the same idea inside the file reader.
- **DuckDB and Parquet**: DuckDB can read Parquet files directly; PostgreSQL cannot (hence the CSV export earlier). Spark can both read and write Parquet.
- Added note: the lecturer again described DuckDB's own table storage as "row-based". DuckDB stores its tables **column-wise** in its own file format; the point he was making is that it does not store data *as Parquet*, but can query Parquet in place.
