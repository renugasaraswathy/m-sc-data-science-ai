---
title: "Lesson 4: Cloud Data Ecosystems (AWS, Azure, GCP)"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 4: Data Infrastructure and Spark Internals</span> → Lesson 4: Cloud Data Ecosystems (AWS, Azure, GCP)

---

# Cloud Data Ecosystems (AWS, Azure, GCP)

## Key Concepts

### Same lifecycle, different service names
| Stage | AWS | Azure | GCP |
|---|---|---|---|
| Streaming ingestion | Kinesis Data Streams / Firehose | Event Hubs (IoT Hub for devices) | Pub/Sub |
| Batch ingestion / migration / ETL | AWS DataSync (on-prem migration) | Data Factory (Data Box for physical migration) | Dataflow (with Pub/Sub) |
| Object storage (lake) | S3 | Azure Data Lake Storage | Google Cloud Storage (GCS) |
| Relational / NoSQL | RDS, DynamoDB, Timestream (time series) | | Cloud SQL, Firestore / Datastore, Bigtable (wide-column, IoT / time series) |
| Warehouse | Redshift | Synapse | BigQuery |
| Processing | Glue (serverless ETL on Spark), EMR (managed Hadoop/Spark), Lambda (event-driven) | Databricks (managed Spark) | Dataflow (Apache Beam), Dataproc (managed Spark/Hadoop) |
| Streaming analytics | Kinesis Data Analytics | Stream Analytics | Dataflow |
| Query in place / search | Athena (serverless SQL on S3), OpenSearch | | |
| ML / AI | SageMaker | Azure ML, Cognitive Services, Bot Services | Vertex AI |
| Visualisation | QuickSight | Power BI | Looker / Looker Studio |
| Security and governance | IAM, Lake Formation, KMS (encryption keys) | Purview (catalogue, lineage, governance) | IAM, Data Catalog |

- ★ Glue, Databricks and Dataproc all run **Apache Spark** underneath.

### End-to-end examples
```mermaid
flowchart LR
    subgraph AWS["AWS: e-commerce (Flipkart-style)"]
        A1["Kinesis<br/>click data"] --> A2["S3"] --> A3["Glue"] --> A4["Redshift"] --> A5["QuickSight"]
        A3 --> A6["SageMaker<br/>recommendations"]
    end
    subgraph AZ["Azure: factory IoT"]
        B1["Event Hubs"] --> B2["Data Lake Storage"] --> B3["Databricks"] --> B4["Synapse"] --> B5["Power BI"]
        B3 --> B6["Azure ML<br/>predictive maintenance"]
    end
    subgraph GC["GCP: Zomato-style"]
        C1["GCS<br/>reviews, orders"] --> C2["Dataflow"] --> C3["BigQuery"] --> C4["Looker"]
        C2 --> C5["Vertex AI<br/>sentiment analysis"]
    end
```

- Choosing a cloud depends on existing enterprise partnerships, team skills, regulatory needs and workload patterns.
