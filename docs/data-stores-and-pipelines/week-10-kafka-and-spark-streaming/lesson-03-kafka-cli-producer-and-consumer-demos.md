---
title: "Lesson 3: Kafka CLI, Producer and Consumer Demos"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 10: Kafka and Spark Streaming</span> → Lesson 3: Kafka CLI, Producer and Consumer Demos

---

# Kafka CLI, Producer and Consumer Demos

*Hands-on: create a topic, send messages and read them back, first with Kafka's command-line tools, then with PySpark programs.*

## Key Concepts

### 1. Basic Kafka CLI commands
#### Start Kafka
- On the demo EC2 machine: start **ZooKeeper** first (in the background), then the **Kafka server**. Check with `jps` (lists Java processes; Kafka should appear).
- Added note: newer Kafka versions use **KRaft** and need no ZooKeeper (see [Kafka Architecture](lesson-02-kafka-architecture.md)). The transcript's "GPS" is `jps`.

```mermaid
flowchart LR
    Z["Start ZooKeeper"] --> K["Start Kafka server"] --> J["jps: Kafka is running"] --> T["Create topic"] --> PC["Producer and consumer"]
```

#### Topic commands (`kafka-topics.sh`)
| Task | Command shape |
|---|---|
| Create | `kafka-topics.sh --create --topic message-stream --bootstrap-server <host:port> --partitions 1 --replication-factor 1` |
| List | `kafka-topics.sh --list --bootstrap-server <host:port>` |
| Describe | `kafka-topics.sh --describe --topic <name> --bootstrap-server <host:port>`: shows partition count, leader and replicas |
| Delete | `kafka-topics.sh --delete --topic <name> --bootstrap-server <host:port>`: "scheduled for deletion", gone within seconds |

- Describe on the 1-partition topic: partition count 1, replication factor 1, leader 0, replicas 0 (one partition, so no extra replicas).
- A second topic created with **3 partitions** shows partitions 0, 1, 2 on describe. Only the partition number changes in the create command.

#### Producer and consumer from the console
| Tool | What you pass |
|---|---|
| `kafka-console-producer.sh` | the broker list and the topic |
| `kafka-console-consumer.sh` | the bootstrap server, the topic, and where to start (`--from-beginning`) |

- Use two terminals: type messages in the producer and they appear in the consumer within milliseconds. Think of the producer terminal as a separate application publishing, and the consumer as another application reading live.
- Added note: the transcript writes the script names without hyphens (`kafkatopics.sh`).

---

### 2. Writing a Kafka producer (PySpark)
#### What the program does
```mermaid
flowchart LR
    A["Spark session<br/>with Kafka package"] --> B["Synthetic tweets:<br/>user, tweet, timestamp"] --> C["Add key = username<br/>value = JSON of the row"] --> D["write.format kafka<br/>topic test-producer"] --> E["Wait 5 s,<br/>send next batch"]
```
- Create the Spark session and include the **Kafka connector package** (needed to talk to Kafka).
- Build a small list of users and tweet texts (**synthetic data**) and send them in **micro-batches** (10 batches, 5 seconds apart; the wait is optional) to simulate live tweeting.
- Kafka needs **key and value**: key = the **username**, value = the row as a **JSON string**. Select only those two columns, then write:

```python
(df.select(F.col("user").alias("key"), F.to_json(F.struct("*")).alias("value"))
   .write.format("kafka")
   .option("kafka.bootstrap.servers", "localhost:9092")
   .option("topic", "test-producer")
   .save())
```
- Submit the job with `spark-submit`, passing the Kafka **dependency package** and the program name.

#### What happened in the demo
- The topic did not exist yet, so list the topics first (only `message-stream`), then **create `test-producer`** before running.
- A first run failed on a **syntax issue caused by a comment**; fixed and re-run. Batch 1 was sent, then up to batch 10.
- Checking with the console consumer showed nothing because the demo used the wrong topic name: **`test-produce` instead of `test-producer`** ★. A wrong topic name gives an empty consumer, not an error.

---

### 3. Writing a Kafka consumer (PySpark)
```mermaid
flowchart TB
    A["spark.readStream.format kafka<br/>broker, topic, startingOffsets"] --> B["Streaming DataFrame:<br/>key, value (binary), topic, partition,<br/>offset, timestamp, timestampType"]
    B --> C["CAST value to string"] --> D["from_json with schema<br/>user, tweet, timestamp"] --> E["Flatten to columns"] --> F["writeStream: append mode, console"] --> G["awaitTermination"]
```
- `startingOffsets`: **`earliest`** reads from the first offset (say 0 to 1000: starts at 0); **`latest`** reads only new messages arriving after the consumer starts.
- The Kafka source gives a **fixed default schema**: key and value as **binary** plus metadata (topic, partition, offset, timestamp, timestamp type). You are interested in the value, so cast it to string, then parse the JSON with a schema you define (matching what the producer sent).
- `outputMode("append")`: only **new rows** are written. `format("console")` prints them. `awaitTermination()` keeps the query running.

```python
schema = StructType([StructField("user", StringType()),
                     StructField("tweet", StringType()),
                     StructField("timestamp", StringType())])

parsed = (raw.selectExpr("CAST(value AS STRING) AS json")
             .select(F.from_json("json", schema).alias("d")).select("d.*"))

parsed.writeStream.outputMode("append").format("console").start().awaitTermination()
```
- Run with `spark-submit` and the same Kafka package (in a virtual environment; can run in the background with output sent to a log). In production you cannot use the console tools, so you write a consumer program.

#### What happened in the demo
- First attempt: "**broker may not be available**". `jps` showed no Kafka. Fix: stop both services, **start ZooKeeper again, then Kafka**; Kafka appeared in `jps` and the topic data was still there (messages are stored).
- Batch 0 read everything published earlier; then "streaming query has been idle and waiting for new data" meant no new data. Re-running the producer made new batches (3, then up to 10) appear in the consumer within milliseconds.
- After the producer finished, the consumer went idle again but kept running.

### Troubleshooting checklist (from the demos)
| Symptom | Likely cause |
|---|---|
| Consumer shows nothing | Wrong topic name; topic not created |
| "Broker may not be available" | ZooKeeper or Kafka not running: restart ZooKeeper first, then Kafka; check `jps` |
| Producer job errors at start | Typo or comment syntax in the script; missing Kafka package |
| Consumer "idle" message | No new data, not an error |

---

### 4. Live class: food-delivery events through Kafka, end to end
*Covered in the live class (Week 11 session). The same flow as above, with a plain Python producer and a food-delivery data set (one JSON order event per line). The lab disconnected before the real-time analytics part, so that was left for later.*

```mermaid
flowchart LR
    F["order_events.jsonl"] --> P["Python producer<br/>key = order_id"] --> T["Topic food-delivery-events<br/>3 partitions"]
    T --> C1["Console consumer<br/>from the beginning"]
    T --> C2["PySpark readStream<br/>(structured streaming)"]
```

#### 1. Start Kafka without ZooKeeper (KRaft)
- The lab Kafka runs in **KRaft mode**: Kafka's own metadata manager, **no ZooKeeper**. Steps: generate a **random cluster ID** with `kafka-storage.sh random-uuid`, **format the storage** with that ID and the KRaft properties file (`kafka-storage.sh format`), then start the server with `kafka-server-start.sh` and the KRaft `server.properties`.
- ★ **Format only once.** Formatting again on a real system wipes the existing data.
- Check that the broker answers: `kafka-broker-api-versions.sh --bootstrap-server localhost:9092` lists the supported APIs. Port **9092** is the broker. Start the broker **before** creating topics.

#### 2. Create and describe the topic
```bash
kafka-topics.sh --create --topic food-delivery-events \
  --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
kafka-topics.sh --describe --topic food-delivery-events --bootstrap-server localhost:9092
```
- Replication factor **1** because the lab has a single broker; with several brokers you raise it as needed. `--describe` shows **partitions 0, 1 and 2**, each with its own **leader**, replica and **ISR** (in-sync replicas = the replicas that are up to date).

#### 3. The producer program
- Install the library inside the virtual environment: `pip install kafka-python`. The data set has these fields per event: `event_id`, `order_id`, `customer_id`, `restaurant_id`, `event_type`, `event_time`, `delivery_partner_id`, `order_amount`, `delivery_area`. Look at the file first, because the program is written for that structure.

```python
import json, time
from kafka import KafkaProducer

producer = KafkaProducer(
    bootstrap_servers="localhost:9092",
    key_serializer=lambda k: k.encode("utf-8"),
    value_serializer=lambda v: json.dumps(v).encode("utf-8"),
)
try:
    with open(DATA_PATH) as f:
        for line in f:
            if not line.strip():
                continue                          # skip empty lines
            event = json.loads(line)
            producer.send("food-delivery-events",
                          key=str(event["order_id"]), value=event)
            time.sleep(1)                         # simulate real time
except FileNotFoundError:
    print("Dataset not found")
except Exception as e:
    print("Producer error:", e)
finally:
    producer.flush(); producer.close()
```
- ★ **Key = `order_id`.** Kafka sends messages with the same key to the same partition, so all events of one order stay **in order** in one partition.
- **Serializers:** Kafka stores **bytes**, so the producer turns the JSON into bytes (UTF-8 here; another encoding is possible). Added note: the live class said the **broker** decodes; in fact the broker stores the bytes untouched and the **consumer** deserialises them.
- `time.sleep(1)` only simulates real time; without it the whole file goes in at once. `flush()` after every message is **not** done in production; here it is used for the demo. The two `except` blocks separate "file not found" from any other producer error.

#### 4. Consume the events
- **Console consumer** on the topic with `--from-beginning`: events appear as the producer sends them, one per second.
- **PySpark structured streaming** (new terminal; PySpark started with the Kafka package):

```python
raw = (spark.readStream.format("kafka")
       .option("kafka.bootstrap.servers", "localhost:9092")
       .option("subscribe", "food-delivery-events")
       .option("startingOffsets", "earliest")        # or "latest"
       .load())
food = raw.selectExpr("CAST(key AS STRING) AS order_key", "CAST(value AS STRING) AS event_value",
                      "topic", "partition", "offset", "timestamp")
(food.writeStream.format("console").outputMode("append")
     .option("truncate", "false")
     .option("checkpointLocation", "/tmp/chk")
     .start())
```
- `earliest` starts from the first message; `latest` only new ones. **Checkpoint location:** records progress so that after a sudden stop the query **resumes where it failed**.

#### Who is who in the app
- The **mobile app / order service is the producer**; the **driver app, restaurant and payment gateway are consumers**. Each event (order placed, picked up, delivered) goes through the same topic.
