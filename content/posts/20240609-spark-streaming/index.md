---
title: "Spark Structured Streaming Hands On: From Kafka to Kafka"
summary: "Build a Spark Structured Streaming job that reads IoT temperature readings from one Kafka topic, parses and enriches them with event-time fields, and writes JSON results to a second Kafka topic, with checkpoints, triggers and output modes explained."
description: "Hands-on guide with a local Kafka cluster and PySpark 3.5.0: create topics with the CLI and an idempotent Python AdminClient helper, route messages with a plain Python consumer, stream a CSV dataset into Kafka, read it with readStream, fix a date pattern trap, test with the console sink, write back to Kafka with to_json and a checkpoint, and choose output modes and triggers."
categories: ["Spark", "Kafka", "Streaming", "Data Engineering"]
tags: ["tutorial", "spark", "pyspark", "structured-streaming", "kafka", "streaming", "checkpoint", "watermark", "confluent-kafka", "python"]
date: 2024-06-09
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Spark Structured Streaming Hands On: From Kafka to Kafka

So far in this Spark series, all our data was at rest: CSV files, JSON columns and database tables. Many systems do not wait for a nightly file. A sensor sends a reading every few seconds, a shop sends an order event the moment a customer pays, and the business wants to see the result now, not tomorrow. Kafka keeps these events, and Spark Structured Streaming lets us process them with the same DataFrame API that we used in the batch articles.

In the [previous article](../20240609-spark-json-process/), we flattened nested JSON. In the Kafka articles, we [deployed a cluster](../20240602-kafka-deploy/), [managed topics](../20240603-kafka-topics/) and [wrote producers and consumers in Python](../20240604-kafka-python-operations/). In this article, we will connect the two worlds: we will stream IoT temperature readings into a Kafka topic, read them with Spark Structured Streaming, add event-time fields (year, month and day of the week), and write the enriched records as JSON to a second topic. Before Spark, we will warm up with a plain Python consumer, so we can see what Spark does for us.

## 🎯 What We Will Cover

- **The architecture**: two topics with a Spark streaming job in the middle
- **A local Kafka cluster**: ZooKeeper and three brokers with Homebrew
- **Topics**: the CLI, a delete trap and an idempotent Python helper
- **Warm-up**: a plain Python consumer that routes messages into files
- **The IoT dataset**: streaming a CSV file into Kafka with a data generator
- **Reading Kafka with Spark**: `readStream`, the Kafka source columns and starting offsets
- **Parsing and enriching**: `split`, `to_timestamp` and a date pattern trap
- **Testing and writing**: the console sink, the Kafka sink and the checkpoint
- **Going further**: output modes, triggers, windows and watermarks

{{< alert icon="circle-info" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A local Spark setup with Jupyter. I used Apache Spark 3.5.0 from Homebrew and JupyterLab in a conda Python 3.12 environment. If you directly opened this article without setting up your environment, follow the [local setup section](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac) of the deployment article first.
- A Kafka cluster. I ran Kafka on my Mac with Homebrew, in ZooKeeper mode with three brokers, and used `localhost:9093` as the bootstrap server. The [Kubernetes Kafka cluster](../20240602-kafka-deploy/) works too (see the Tip in Step 1).
- The `confluent-kafka` Python package for the warm-up scripts, as installed in the [Kafka Python article](../20240604-kafka-python-operations/)
- Basic Kafka knowledge: topics, partitions and consumer groups from the [Kafka topics article](../20240603-kafka-topics/)

{{< /alert >}}

## 🏗️ The Architecture

The pipeline has five parts. A data generator reads a CSV file and sends one row at a time to the topic `iot-temp-raw`. A Spark Structured Streaming job reads that topic, parses each CSV line into columns, adds the year, the month and the day of the week from the reading time, and writes every record as JSON to the topic `iot-temp-enriched`. A console consumer shows the result. The checkpoint folder lets the Spark job continue where it stopped after a restart.

![Data generator to Kafka topic iot-temp-raw, Spark Structured Streaming, Kafka topic iot-temp-enriched and a console consumer, with a checkpoint folder](kafka-spark-kafka-flow.png)

The important idea: Spark Structured Streaming treats the topic as a table that grows all the time. We write a normal DataFrame query, and Spark runs it again and again on the new rows in small batches, called micro-batches.

## 🚀 Step 1: Start a Local Kafka Cluster

With Homebrew on a Mac, the Kafka scripts are in `/opt/homebrew/bin` and the configuration files are in `/opt/homebrew/etc/kafka`. For a three-broker cluster on one machine, I made three copies of `server.properties`: `server-1.properties`, `server-2.properties` and `server-3.properties`. Each copy needs its own `broker.id`, its own listener port and its own `log.dirs` folder. In my setup, the first broker listens on `localhost:9093`, so all commands in this article use that address.

Start ZooKeeper and the three brokers, each in its own terminal tab:

```bash
# Terminal 1: ZooKeeper
zookeeper-server-start /opt/homebrew/etc/kafka/zookeeper.properties

# Terminals 2, 3 and 4: one broker each
kafka-server-start /opt/homebrew/etc/kafka/server-1.properties
kafka-server-start /opt/homebrew/etc/kafka/server-2.properties
kafka-server-start /opt/homebrew/etc/kafka/server-3.properties
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- Every broker on the same machine needs a unique `broker.id`, port and `log.dirs`
- A topic with replication factor 3 needs three running brokers
- For the streaming job itself, one broker is enough: I started only ZooKeeper and `server-1.properties`, and created the two IoT topics with the broker defaults

{{< /alert >}}

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Checked in December 2026: Homebrew now installs Kafka 4.4.0. Since Kafka 4.0, Kafka runs only in KRaft mode, and the `zookeeper-server-start` script is no longer part of Kafka. To repeat these exact steps, use a Kafka 3.x installation. Or use a KRaft cluster, like the one in the [Kafka deployment article](../20240602-kafka-deploy/). The Spark code in this article does not change; only the bootstrap servers do.

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

If you use the Kubernetes Kafka cluster from the [deployment article](../20240602-kafka-deploy/), keep its port forwards running and replace `localhost:9093` with `localhost:19092,localhost:19093,localhost:19094` in every command and in the Spark options below. Nothing else in this article changes.

{{< /alert >}}

## 📋 Step 2: Create the Topics

We need two topics: one for the raw readings and one for the enriched records.

```bash
kafka-topics --create --topic iot-temp-raw --bootstrap-server localhost:9093
kafka-topics --create --topic iot-temp-enriched --bootstrap-server localhost:9093

# List the topics
kafka-topics --bootstrap-server localhost:9093 --list
```

Without `--partitions` and `--replication-factor`, Kafka uses the broker defaults (`num.partitions` and `default.replication.factor` in the broker configuration).

### A Trap: Deleting a Topic That Does Not Exist

For the warm-up in Step 3, I wanted an empty topic called `topic1`. The simplest way to empty a topic is to delete it and create it again. The first command failed, because the topic did not exist yet:

```bash
kafka-topics --bootstrap-server localhost:9093 --delete --topic topic1
```

```text
Error while executing topic command : Topic 'topic1' does not exist as expected
[2023-12-31 14:25:22,196] ERROR java.lang.IllegalArgumentException: Topic 'topic1' does not exist as expected
	at kafka.admin.TopicCommand$.kafka$admin$TopicCommand$$ensureTopicExists(TopicCommand.scala:400)
	at kafka.admin.TopicCommand$TopicService.deleteTopic(TopicCommand.scala:360)
	at kafka.admin.TopicCommand$.main(TopicCommand.scala:65)
	at kafka.admin.TopicCommand.main(TopicCommand.scala)
 (kafka.admin.TopicCommand$)
```

Creating it worked, with three partitions and three replicas on the three brokers:

```bash
kafka-topics --bootstrap-server localhost:9093 --create --topic topic1 --partitions 3 --replication-factor 3
```

```text
Created topic topic1.
```

In a script, both directions are a problem: a delete fails when the topic is missing, and a create fails when the topic is already there. A setup script should check first and act only when needed.

### An Idempotent Topic Helper in Python

The function below creates a topic only if no topic with the same name exists. It uses the `AdminClient` from `confluent-kafka`. Save it as `create_topic.py`:

```python
from confluent_kafka.admin import NewTopic, AdminClient
import sys

def create_a_new_topic_if_not_exists(admin_client, topic_name="example-topic", num_partitions=1, replication_factor=1):
    # Get the list of topic names from the Kafka cluster
    topic_metadata = admin_client.list_topics(timeout=10)
    existing_topics = topic_metadata.topics.keys()

    # Check if the topic already exists
    if topic_name in existing_topics:
        print(f"Topic '{topic_name}' already exists.")
    else:
        # Define the topic configuration
        topic_config = NewTopic(
            topic_name,
            num_partitions=num_partitions,
            replication_factor=replication_factor
        )

        # Create the topic
        try:
            admin_client.create_topics([topic_config])
            print(f"Topic '{topic_name}' created successfully.")
        except Exception as e:
            print(f"Failed to create topic '{topic_name}': {e}")


if __name__ == "__main__":
    if len(sys.argv) != 5:
        print("Usage: python create_topic.py <bootstrap_servers> <topic_name> <num_partitions> <replication_factor>")
        sys.exit(1)

    bootstrap_servers = sys.argv[1]
    topic_name = sys.argv[2]
    num_partitions = int(sys.argv[3])
    replication_factor = int(sys.argv[4])

    admin_client = AdminClient({'bootstrap.servers': bootstrap_servers})
    create_a_new_topic_if_not_exists(admin_client, topic_name, num_partitions, replication_factor)
```

Run it once:

```bash
python create_topic.py localhost:9093 my-new-topic 3 2
```

```text
Topic 'my-new-topic' created successfully.
```

The new topic is in the list (the other topics are left over from earlier tests on this cluster):

```bash
kafka-topics --bootstrap-server localhost:9093 --list
```

```text
__consumer_offsets
my-new-topic
quote
region
region_topic
topic1
```

Run it a second time with the same arguments. Nothing changes, and the script says why:

```bash
python create_topic.py localhost:9093 my-new-topic 3 2
```

```text
Topic 'my-new-topic' already exists.
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

In `confluent-kafka`, `create_topics()` is asynchronous. It returns a dictionary with one future per topic, and an error such as "not enough brokers for the replication factor" shows up only in that future. To be sure that the topic exists before the next step, wait for the result:

```python
futures = admin_client.create_topics([topic_config])
futures[topic_name].result()  # raises an exception if the creation failed
```

{{< /alert >}}

## 🧪 Step 3: Warm-Up with a Plain Python Consumer

Before we hand the work to Spark, let us do a small routing job by hand. We fill `topic1` with the iris flower dataset (150 rows, three species) and write each message into one file per species, together with the topic name and the partition number. Messages with any other species go to `other_out.txt`.

To produce the data, I used a small Python data generator script, `dataframe_to_kafka.py`. It reads a CSV file with pandas and sends each row to Kafka as one comma-separated text message, with a short pause between rows. Its default input file is the iris dataset, and its default broker is `localhost:9092`, so we pass our broker with `-b`:

```bash
python dataframe_to_kafka.py -t topic1 -b localhost:9093
```

The consumer reads `topic1`, takes the species from the last field of each message and appends the message to the file for that species. Save it as `route_by_species.py`:

```python
from confluent_kafka import Consumer, KafkaError
import os

# Kafka configuration
topic_name = 'topic1'
bootstrap_servers = 'localhost:9093'

# Path to store output files
output_dir = '/tmp/kafka_out/'
os.makedirs(output_dir, exist_ok=True)

conf = {
    'bootstrap.servers': bootstrap_servers,
    'group.id': 'my-group',
    'auto.offset.reset': 'earliest',
}

consumer = Consumer(conf)
consumer.subscribe([topic_name])

def process_message(message):
    try:
        # Decode the message and split by comma
        decoded_msg = message.value().decode('utf-8')
        parts = decoded_msg.split(',')

        # Topic, partition and the message fields, separated by |
        species = parts[-1]
        content = '|'.join([topic_name, str(message.partition())] + parts)

        # Pick the output file based on the species
        if species in ['Iris-setosa', 'Iris-versicolor', 'Iris-virginica']:
            file_name = f"{species.lower().replace(' ', '_')}_out.txt"
        else:
            file_name = "other_out.txt"

        with open(os.path.join(output_dir, file_name), 'a') as file:
            file.write(content + '\n')

    except Exception as e:
        print(f"Error processing message: {e}")

while True:
    msg = consumer.poll(1.0)

    if msg is None:
        continue
    if msg.error():
        if msg.error().code() == KafkaError._PARTITION_EOF:
            continue
        else:
            print(msg.error())
            break

    process_message(msg)

consumer.close()
```

```bash
python route_by_species.py
```

To check the result, first count the species in the source file:

```bash
awk -F, 'NR > 1 {print $5}' iris.csv | sort | uniq -c | awk '{print $2": "$1}'
```

```text
Iris-setosa: 50
Iris-versicolor: 50
Iris-virginica: 50
```

Then look at the output folder:

```bash
ls -ltr /tmp/kafka_out
```

```text
total 24
-rw-r--r--@ 1 nacisimsek  wheel  1850 Dec 31 15:00 iris-setosa_out.txt
-rw-r--r--@ 1 nacisimsek  wheel  2050 Dec 31 15:00 iris-versicolor_out.txt
-rw-r--r--@ 1 nacisimsek  wheel  2000 Dec 31 15:00 iris-virginica_out.txt
```

```bash
tree /tmp/kafka_out
```

```text
.
├── iris-setosa_out.txt
├── iris-versicolor_out.txt
└── iris-virginica_out.txt

1 directory, 3 files
```

There is no `other_out.txt`, because all 150 messages had one of the three species. Each line in the files holds the topic, the partition and the five fields of the row, separated by `|`. The three file sizes fit 50 lines each.

This small script works, but look at what it has to do by hand: poll in a loop, decode and split every message, decide where each record goes, and trust the consumer group to remember the position. Spark Structured Streaming takes over most of this work:

| Topic | Plain Python consumer | Spark Structured Streaming |
|---|---|---|
| Position in the topic | Consumer group offsets in Kafka | Offsets in the checkpoint folder |
| Parsing | Python code per message | DataFrame functions per micro-batch |
| Parallel work | More consumers in the group, up to the partition count | Spark tasks, by default one per Kafka partition |
| Writing results | Our own file or producer code | Built-in sinks: Kafka, files, console, `foreachBatch` |
| Restart | From the last committed group offset | From the last finished batch in the checkpoint |

## 📥 Step 4: Stream the IoT Dataset into Kafka

The dataset holds temperature readings from IoT devices, as a CSV file with five columns. In the copy I used, there are 97,606 readings from one room (`Room Admin`), measured inside (`In`) or outside (`Out`), between 28 July and 8 December 2018. The rows are sorted newest first. This is how the file starts:

```bash
head IOT-temp.csv
```

```text
id,room_id/id,noted_date,temp,out/in
__export__.temp_log_196134_bd201015,Room Admin,08-12-2018 09:30,29,In
__export__.temp_log_196131_7bca51bc,Room Admin,08-12-2018 09:30,29,In
__export__.temp_log_196127_522915e3,Room Admin,08-12-2018 09:29,41,Out
__export__.temp_log_196128_be0919cf,Room Admin,08-12-2018 09:29,41,Out
__export__.temp_log_196126_d30b72fb,Room Admin,08-12-2018 09:29,31,In
__export__.temp_log_196125_b0fa0b41,Room Admin,08-12-2018 09:29,31,In
__export__.temp_log_196121_01544d45,Room Admin,08-12-2018 09:28,29,In
__export__.temp_log_196122_f8b80a9f,Room Admin,08-12-2018 09:28,29,In
__export__.temp_log_196111_6b7a0848,Room Admin,08-12-2018 09:26,29,In
```

| Column | Meaning | Example |
|---|---|---|
| `id` | Unique id of the reading | `__export__.temp_log_196134_bd201015` |
| `room_id/id` | Room name | `Room Admin` |
| `noted_date` | Reading time as text, day first | `08-12-2018 09:30` |
| `temp` | Temperature as a whole number | `29` |
| `out/in` | Inside or outside sensor | `In` |

Set up the data generator in its own virtual environment and send the file to `iot-temp-raw`:

```bash
cd data-generator
python3 -m virtualenv datagen
source datagen/bin/activate
pip install -r requirements.txt

python dataframe_to_kafka.py \
    --input ~/datasets/IOT-temp.csv \
    --topic iot-temp-raw \
    -b localhost:9093 \
    -k 1 -r 1
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The value of each message is one CSV row without the header, for example `__export__.temp_log_196134_bd201015,Room Admin,08-12-2018 09:30,29,In`
- `-k 1` uses the column at index 1 (the room) as the message key. With only one room, all messages have the same key, land in the same partition and keep their order
- `-r 1` sends the file once
- The generator waits 0.5 seconds after each row by default (`-rst`). For the full file, that is 97,606 x 0.5 seconds, more than 13 hours. Set a smaller `-rst` for a quick test

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

Without a data generator, the Kafka console producer can send the same CSV lines. It sends all rows at once and without a key, which is fine for this job:

```bash
tail -n +2 ~/datasets/IOT-temp.csv | kafka-console-producer --bootstrap-server localhost:9093 --topic iot-temp-raw
```

{{< /alert >}}

## ⚡ Step 5: Read the Topic with Spark

Spark does not include the Kafka connector by default. We add it as a package when we create the `SparkSession`, and Spark downloads it with its dependencies at the first start:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import split, to_timestamp, year, month, dayofweek

spark = SparkSession.builder \
    .appName("IoT Data Enrichment") \
    .config("spark.jars.packages", "org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.0") \
    .getOrCreate()
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

The package coordinates must match your Spark installation. `spark-sql-kafka-0-10_2.12:3.5.0` means Scala 2.12 and Spark 3.5.0, which is the Homebrew Spark from the [deployment article](../20240605-spark-deploy/). With Spark 3.4.1, as in the Docker standalone cluster of that article, use version `3.4.1` of the package.

{{< /alert >}}

Now we define the streaming source. It looks like a batch read, but with `readStream` instead of `read`:

```python
dfRaw = spark \
    .readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "localhost:9093") \
    .option("subscribe", "iot-temp-raw") \
    .load() \
    .selectExpr("CAST(value AS STRING)")
```

Nothing runs yet. `dfRaw` is a streaming DataFrame, and Spark starts reading only when we start a query in Step 7. The Kafka source always gives the same columns:

| Column | Type | Content |
|---|---|---|
| `key` | binary | Message key |
| `value` | binary | Message body |
| `topic` | string | Topic name |
| `partition` | int | Partition number |
| `offset` | long | Offset in the partition |
| `timestamp` | timestamp | Message timestamp |
| `timestampType` | int | Create time or log append time |

`key` and `value` arrive as bytes. `CAST(value AS STRING)` turns the body into the CSV text that the generator sent.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

A new streaming query starts at the end of the topic by default (`startingOffsets` is `latest`), so it sees only messages that arrive after it starts. If the generator is already running, or you want to process the whole topic, add `.option("startingOffsets", "earliest")` to the reader. The option counts only for the first start; after that, the checkpoint decides where the query continues.

{{< /alert >}}

## 🔀 Step 6: Parse and Enrich the Messages

Each value is one CSV line, so we split it on the comma and pick the five parts by position. At the same time, we give the columns simple names: `room_id` and `out_in` instead of `room_id/id` and `out/in`, because a slash in a column name needs backticks in every expression.

```python
# Split the value column into its five parts
split_cols = split(dfRaw['value'], ',')

dfParsed = dfRaw.withColumn('id', split_cols.getItem(0)) \
    .withColumn('room_id', split_cols.getItem(1)) \
    .withColumn('noted_date', split_cols.getItem(2)) \
    .withColumn('temp', split_cols.getItem(3).cast('integer')) \
    .withColumn('out_in', split_cols.getItem(4)) \
    .select('id', 'room_id', 'noted_date', 'temp', 'out_in')
```

Now the enrichment: we turn `noted_date` into a real timestamp and take the year, the month and the day of the week from it.

```python
dfEnriched = dfParsed \
    .withColumn("noted_date", to_timestamp("noted_date", "dd-MM-yyyy HH:mm")) \
    .withColumn("year", year("noted_date")) \
    .withColumn("month", month("noted_date")) \
    .withColumn("dayOfWeek", dayofweek("noted_date"))
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Trap:**

My first version used the pattern `MM-dd-yyyy HH:mm`. The file stores the day first: `08-12-2018` is 8 December, not 12 August. With a month-first pattern, some dates come out wrong, and a value like `28-07-2018 07:06` cannot be parsed at all, because there is no month 28. In my copy of the dataset, 47,662 of the 97,606 rows have a day above 12. Also use `HH` (hours 0 to 23) and not `hh` (hours 1 to 12, for times with AM or PM): more than half of the readings are at 13:00 or later.

{{< /alert >}}

A date pattern is quick to test before we start any stream. A small static DataFrame with one row where the day is above 12 shows the problem at once:

```python
test_df = spark.createDataFrame([("08-12-2018 09:30",), ("28-07-2018 07:06",)], ["noted_date"])
test_df.select("noted_date", to_timestamp("noted_date", "dd-MM-yyyy HH:mm").alias("parsed")).show()
```

`dayofweek()` returns a number from 1 (Sunday) to 7 (Saturday). For example, 8 December 2018 was a Saturday, so the first readings in the file get `dayOfWeek` 7.

## 🧪 Step 7: Check the Stream with the Console Sink

Before we write anything to Kafka, we print the enriched rows to the console. The console sink is only for tests: it shows each micro-batch and keeps nothing.

```python
query = dfEnriched \
    .writeStream \
    .outputMode("append") \
    .format("console") \
    .option("truncate", "false") \
    .trigger(processingTime='5 seconds') \
    .start()

query.awaitTermination()
```

- `outputMode("append")` writes only the new rows of each batch. Our query has no aggregation, so every input row becomes exactly one output row, and append is the right mode.
- `trigger(processingTime='5 seconds')` starts a micro-batch every five seconds with all messages that arrived since the last one.
- `truncate` set to `false` prints full column values.

When you run this in a terminal with `spark-submit`, the console shows a new batch table every five seconds. In Jupyter, the batches appear in the terminal where JupyterLab runs, not in the notebook.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

`awaitTermination()` blocks until the query stops. In my first notebook, I started the Kafka query with `awaitTermination()` and put the console query after it, so the console query never started. In a notebook, leave out `awaitTermination()`, check the query with `query.status` and `query.lastProgress`, and stop it with `query.stop()` before you start the next one. In a script with several queries, start all of them and then call `spark.streams.awaitAnyTermination()` once.

{{< /alert >}}

## 📤 Step 8: Write the Enriched Stream back to Kafka

The Kafka sink expects a `value` column (string or binary) and, optionally, a `key` column. We use the reading id as the key and pack all columns of the row into one JSON object with `to_json(struct(*))`:

```python
dfToKafka = dfEnriched.selectExpr("CAST(id AS STRING) AS key", "to_json(struct(*)) AS value")

query = dfToKafka \
    .writeStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "localhost:9093") \
    .option("topic", "iot-temp-enriched") \
    .option("checkpointLocation", "checkpoint/iot-temp-enriched") \
    .start()

query.awaitTermination()
```

Each value is a JSON object with the eight columns `id`, `room_id`, `noted_date`, `temp`, `out_in`, `year`, `month` and `dayOfWeek`. `to_json` leaves out a field when its value is null, which is one more reason to get the date pattern right.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `to_json(struct(*))` turns every column of the row into one JSON object, so the consumer gets named fields instead of a position-based CSV line
- The `topic` option sets the target topic for all rows; without it, a `topic` column in the DataFrame can set the topic per row
- The Kafka sink needs a `checkpointLocation`. Spark refuses to start the query without one, unless `spark.sql.streaming.checkpointLocation` is set for the session
- The Kafka sink writes at least once: after a failure, the last batch can be written again, so consumers of `iot-temp-enriched` should handle duplicates (the `id` key helps)

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The key decides the partition. The reading `id` is different for every message, so the records spread over all partitions of `iot-temp-enriched`, and there is no order between them. If a consumer needs the readings of one room in order, use `room_id` as the key instead.

{{< /alert >}}

### What Is in the Checkpoint?

The checkpoint folder is the memory of the query. Spark writes the offset range of each micro-batch to `offsets/` before it processes the batch, and a marker to `commits/` when the batch is done. After a restart, Spark reads both folders and continues with the first batch that is not committed. A stateful query (for example a window aggregation) also keeps its state there.

| Situation | What happens |
|---|---|
| Restart with the same checkpoint | The query continues after the last finished batch |
| New, empty checkpoint folder | The query starts again, from `startingOffsets` |
| Two queries share one checkpoint | Not supported: each query needs its own folder |
| Query code changes a lot (new aggregation, new source) | The old checkpoint may not fit; start with a new folder |

On a laptop, a local folder is fine. On a cluster, put the checkpoint on storage that all nodes can reach and that survives a node failure, such as HDFS or an S3-compatible object store.

## 👀 Step 9: Watch the Enriched Topic

Open a new terminal and start a console consumer on the target topic. With `print.key=true`, it shows the reading id in front of each JSON value:

```bash
kafka-console-consumer \
    --bootstrap-server localhost:9093 \
    --topic iot-temp-enriched \
    --property print.key=true
```

Add `--from-beginning` to see the records that Spark wrote before the consumer started.

While the job runs, the Spark UI at `http://localhost:4040` has a **Structured Streaming** tab with the input rate, the processing rate and the batch duration of each query. In the notebook, `query.lastProgress` shows the same numbers for the last batch. The processing rate must stay above the input rate; if it does not, the query falls more and more behind the topic.

## 📊 Output Modes and Triggers in Short

Our job is stateless: each output row depends on one input row only. Once a query aggregates, the output mode and the trigger matter more.

| Output mode | What is written | Typical use |
|---|---|---|
| `append` (default) | Only new rows that will not change anymore | Stateless queries like ours, aggregations with a watermark |
| `update` | Only rows that changed in this batch | Running counts and averages |
| `complete` | The whole result table in every batch | Small aggregations, dashboards |

| Trigger | Python | Behavior |
|---|---|---|
| Default | no `.trigger()` | Next micro-batch as soon as the previous one is done |
| Fixed interval | `.trigger(processingTime='5 seconds')` | One micro-batch per interval |
| Available now | `.trigger(availableNow=True)` | Processes everything that is in the topic, in several batches, then stops |
| Once | `.trigger(once=True)` | One batch, then stops; deprecated in favor of available now |
| Continuous | `.trigger(continuous='1 second')` | Experimental low-latency mode, only for simple queries |

`availableNow` is useful for jobs that run on a schedule: a scheduler (for example Airflow, in the next article) starts the job, the job catches up with the topic and stops, and the checkpoint remembers the position for the next run.

## 🛠️ Going Further: Windows and Watermarks

With the enriched stream, a natural next step is a stateful query, for example the average temperature per hour for inside and outside sensors. Spark keeps the open windows in its state, and a watermark tells Spark how long to wait for late readings before it closes a window:

```python
from pyspark.sql.functions import window, avg

dfHourly = dfEnriched \
    .withWatermark("noted_date", "10 minutes") \
    .groupBy(window("noted_date", "1 hour"), "out_in") \
    .agg(avg("temp").alias("avg_temp"))

query = dfHourly.writeStream \
    .outputMode("update") \
    .format("console") \
    .option("truncate", "false") \
    .start()
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

The watermark follows the latest event time that Spark has seen. Our file is sorted newest first: in my copy, the reading time goes back 27,919 times from one row to the next and never forward. Streamed in this order, Spark sees 8 December first and treats almost every later row as late, so it can drop them. For a window test, reverse the rows and keep the header (`tail -r` on macOS, `tac` on Linux):

```bash
(head -n 1 IOT-temp.csv; tail -n +2 IOT-temp.csv | tail -r) > IOT-temp-asc.csv
```

{{< /alert >}}

For sinks that Spark does not support directly, such as a JDBC database or several targets at once, `foreachBatch` gives you each micro-batch as a normal DataFrame, so you can use every batch writer from the earlier articles.

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Match the Kafka package to Spark**: the package version and the Scala version must match the Spark installation
2. **Test parsing on static data first**: check date patterns with rows where the day is above 12
3. **One checkpoint per query**: on storage that survives a node failure, never shared
4. **Do not delete a checkpoint to fix a query**, unless you really want to start over
5. **Choose the key on purpose**: an entity key keeps the order per entity, a unique key spreads the load
6. **Use the console sink only for tests**, and stop test queries with `query.stop()`
7. **Plan for duplicates**: the Kafka sink is at least once, so consumers should be idempotent
8. **Set `startingOffsets` for the first run** when you need the history of a topic
9. **Watch the processing rate**: it must stay above the input rate
10. **Make topic setup idempotent**: check before you create or delete

{{< /alert >}}

## 🎯 Summary

We built a complete streaming pipeline from one Kafka topic to another:

- ✅ **Kafka setup**: a local cluster with three brokers, topics from the CLI and an idempotent Python helper
- ✅ **Warm-up**: a plain Python consumer that routed 150 iris messages into one file per species
- ✅ **Data in motion**: a data generator that streams the IoT CSV file into `iot-temp-raw`, one row at a time
- ✅ **Reading**: `readStream` with the Kafka source, the matching connector package and the starting offsets
- ✅ **Enriching**: `split`, a correct day-first `to_timestamp` pattern, and the year, the month and the day of the week
- ✅ **Writing**: JSON values with `to_json(struct(*))`, a key, the Kafka sink and a checkpoint
- ✅ **Concepts**: output modes, triggers, at-least-once delivery, and why the event time order matters for watermarks

So far, we started every job by hand. In the [next article](../20240609-airflow-nginx-minio/), we will let Apache Airflow run a pipeline for us: it will fetch data from a web server and store it in an object store. Later, in the [CDC article](../20240609-debezium-cdc-flink/), the same Kafka plus Spark pattern will process change events from a database.

## 📚 Related Articles

- [Deploy Multi-Node Kafka Cluster on Kubernetes with KRaft Mode](../20240602-kafka-deploy/)
- [Kafka Topics Management and Operations](../20240603-kafka-topics/)
- [Kafka Python Operations and Data Streaming](../20240604-kafka-python-operations/)
- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Processing Complex Nested JSON with Spark](../20240609-spark-json-process/)
- [Apache Airflow Introduction: An Hourly Pipeline from Nginx to MinIO](../20240609-airflow-nginx-minio/)
- [Change Data Capture (CDC) Pipeline with Debezium, Kafka, Spark and Flink](../20240609-debezium-cdc-flink/)

If you have questions about streaming with Spark and Kafka, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
