---
title: "Change Data Capture (CDC) Pipeline with Debezium, Kafka, Spark and Flink"
summary: "Capture inserts, updates and deletes from PostgreSQL with Debezium, stream them through Kafka, parse the change events with Spark Structured Streaming and write them to MinIO, then run the same pipeline with PyFlink."
description: "Step by step CDC pipeline on Docker Compose: PostgreSQL 15.2, Debezium 2.1 on Kafka Connect, Kafka, a Spark 3.4.1 Structured Streaming job that parses the Debezium envelope (before, after, op, ts_ms) and writes CSV files to MinIO, REPLICA IDENTITY FULL, primary keys as message keys, tombstones, and the same pipeline with PyFlink 1.18.1 and the Flink Kafka connector 3.1.0-1.18."
categories: ["CDC", "Kafka", "Spark", "Flink", "Data Engineering"]
tags: ["tutorial", "cdc", "debezium", "kafka-connect", "postgresql", "kafka", "spark-streaming", "pyspark", "pyflink", "flink", "minio", "docker-compose"]
date: 2024-06-09
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Change Data Capture (CDC) Pipeline with Debezium, Kafka, Spark and Flink

In the [previous article](../20240609-elasticsearch-kibana/), we loaded a whole file into Elasticsearch in one batch. Many teams copy their database tables the same way: every night, a job reads the full table. This puts load on the database, the copy is one day old, and a row that was deleted during the day disappears without a trace.

Change Data Capture (CDC) solves this. A CDC tool reads the database log and sends one event for every insert, update and delete, a moment after it happens. Each event carries the row before and after the change.

In this article, we will build a complete CDC pipeline on Docker Compose: PostgreSQL as the source, Debezium on Kafka Connect to capture the changes, Kafka to carry them, a Spark Structured Streaming job to parse the change events, and MinIO as the object storage at the end. Then we will run the same pipeline with Apache Flink and PyFlink.

## 🎯 What We Will Cover

- **The stack**: ZooKeeper, Kafka, PostgreSQL, Kafka Connect with Debezium, Spark and MinIO on Docker Compose
- **The Debezium connector**: register it over the REST API and check its status
- **Change events**: what Debezium writes for an insert, an update and a delete
- **PostgreSQL settings**: `REPLICA IDENTITY FULL` and a primary key
- **Spark Structured Streaming**: parse the change events and write them to MinIO
- **Flink**: the same pipeline as a PyFlink Table API job

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- Docker with Docker Compose. I used [Colima](https://github.com/abiosoft/colima) on a Mac with 4 CPUs and 8 GB of memory.
- The `spark/` and `spark_client/` folders from the [standalone cluster in the Spark deployment article](../20240605-spark-deploy/#-option-2-standalone-spark-cluster-on-docker). We reuse the same images here.
- `curl` and `jq` to talk to the Kafka Connect REST API
- Basic Kafka knowledge (see the [Kafka topics article](../20240603-kafka-topics/)) and the [Spark Structured Streaming article](../20240609-spark-streaming/)
- MinIO basics. Read the MinIO note in the [Docker Compose step of the Spark deployment article](../20240605-spark-deploy/#step-5-write-docker-composeyaml) first, because the open-source MinIO project is archived now.

{{< /alert >}}

## 🏗️ The Architecture

![CDC pipeline: a data generator writes to PostgreSQL, Debezium on Kafka Connect captures the changes into a Kafka topic, Spark or Flink parses them and writes files to MinIO](cdc-pipeline-flow.png)

A data generator inserts customer rows into a PostgreSQL table. PostgreSQL writes every change into its write-ahead log (WAL). Debezium runs as a source connector inside Kafka Connect: it reads the WAL through logical decoding and turns each change into a JSON event. Kafka Connect writes these events to a Kafka topic, one topic per table. A streaming job (Spark first, Flink later) reads the topic, extracts the fields we need, and writes the result as files into a MinIO bucket.

| Component | Image or version | Role | Port |
|---|---|---|---|
| ZooKeeper | `quay.io/debezium/zookeeper:2.1` | Coordination for Kafka | 2181 |
| Kafka | `quay.io/debezium/kafka:2.1` | Carries the change events | 9092 |
| PostgreSQL | `quay.io/debezium/example-postgres:2.1` (PostgreSQL 15.2) | Source database | 5432 |
| Kafka Connect | `quay.io/debezium/connect:2.1` (Debezium 2.1.4.Final) | Runs the Debezium connector | 8083 |
| Spark master and worker | `spark-base:3.4.1` (built from `spark/Dockerfile`) | Spark 3.4.1 standalone cluster | 8080, 7077 |
| Spark client | built from `spark_client/Dockerfile` | Runs `spark-submit` | 8888, 4041 |
| MinIO | `minio/minio:RELEASE.2023-05-04T21-44-30Z` | S3-compatible object storage | 9000, 9001 |

Debezium does not query the table, so the extra load on PostgreSQL stays small. And because Kafka sits in the middle, Spark, Flink or any other consumer can read the same events at its own speed.

## 🐳 Step 1: Start the Stack with Docker Compose

### Start Colima

The Spark image installs OpenJDK under an `amd64` path and the client image downloads the `linux-amd64` MinIO client. On an Apple Silicon Mac, I started Colima with x86_64 emulation so these images build and run unchanged:

```bash
colima start --cpu 4 --memory 8 --arch x86_64
```

```text
INFO[0000] starting colima
INFO[0000] runtime: docker
INFO[0000] starting ...                                  context=vm
INFO[0057] provisioning ...                              context=docker
INFO[0059] starting ...                                  context=docker
INFO[0067] done
```

### Project Layout

```text
cdc-pipeline/
├── docker-compose.yaml
├── debezium-postgres-connector.json
├── spark/                      # from the Spark deployment article
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── spark-defaults.conf
│   ├── spark-master.sh
│   └── spark-worker.sh
└── spark_client/               # from the Spark deployment article
    ├── Dockerfile
    ├── requirements.txt
    └── examples/
        └── streaming/
            ├── debezium_change_data_capture.py
            └── streaming_kafka_to_minio.py
```

Build the Spark base image first, because the master, the worker and the client all start from it:

```bash
cd cdc-pipeline
docker build -t spark-base:3.4.1 ./spark
```

### The Compose File

The Debezium team publishes ready images for ZooKeeper, Kafka, Kafka Connect with all Debezium connectors, and an example PostgreSQL that is already prepared for logical decoding. We combine them with the Spark cluster and MinIO on one network.

```yaml
version: '3.8'
services:
  spark-master:
    container_name: spark-master
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: "2g"
    image: spark-base:3.4.1
    ports:
      - "4040:4040"
      - "7077:7077"
      - "8080:8080"
      - "18080:18080"
    networks:
      - cdc-net
    command: sh spark-master.sh

  spark-worker:
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: "2g"
    image: spark-base:3.4.1
    depends_on:
      - spark-master
    ports:
      - "8081-8089:8081"
    networks:
      - cdc-net
    command: sh spark-worker.sh

  spark-client:
    container_name: spark-client
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: "2g"
    build: spark_client
    ports:
      - "8888:8888"
      - "4041:4040"
    networks:
      - cdc-net
    volumes:
      - ./spark_client/examples:/opt/examples
    command: sleep infinity

  # S3 compatible object storage: MinIO
  minio:
    container_name: minio
    image: "minio/minio:RELEASE.2023-05-04T21-44-30Z"
    volumes:
      - minio:/data
    ports:
      - "9000:9000"
      - "9001:9001"
    networks:
      - cdc-net
    environment:
      MINIO_ACCESS_KEY: "minioadmin"
      MINIO_SECRET_KEY: "minioadmin123"
    command: server /data --console-address ":9001"

  zookeeper:
    image: quay.io/debezium/zookeeper:2.1
    ports:
      - 2181:2181
      - 2888:2888
      - 3888:3888
    networks:
      - cdc-net

  kafka:
    container_name: kafka
    image: quay.io/debezium/kafka:2.1
    ports:
      - 9092:9092
    environment:
      - ZOOKEEPER_CONNECT=zookeeper:2181
    networks:
      - cdc-net

  postgres:
    container_name: postgres
    image: quay.io/debezium/example-postgres:2.1
    ports:
      - 5432:5432
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres-db-volume:/var/lib/postgresql/data
    networks:
      - cdc-net

  connect:
    container_name: connect
    image: quay.io/debezium/connect:2.1
    ports:
      - 8083:8083
    depends_on:
      - kafka
      - postgres
    environment:
      - BOOTSTRAP_SERVERS=kafka:9092
      - GROUP_ID=1
      - CONFIG_STORAGE_TOPIC=my_connect_configs
      - OFFSET_STORAGE_TOPIC=my_connect_offsets
      - STATUS_STORAGE_TOPIC=my_connect_statuses
    networks:
      - cdc-net

volumes:
  minio:
  postgres-db-volume:

networks:
  cdc-net:
```

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Configuration Parameters:**

- **BOOTSTRAP_SERVERS**: the Kafka address for Kafka Connect
- **GROUP_ID**: the Kafka Connect cluster id. Workers with the same id share the connectors.
- **CONFIG, OFFSET and STATUS_STORAGE_TOPIC**: Kafka Connect stores the connector configs, the source offsets (how far Debezium has read the WAL) and the status in Kafka, so a restarted Connect container continues where it stopped

{{< /alert >}}

### Start Everything

```bash
docker-compose up --build -d
```

```text
[+] Running 8/8
 ✔ Container spark-client                 Started
 ✔ Container cdc-pipeline-zookeeper-1     Started
 ✔ Container postgres                     Started
 ✔ Container kafka                        Started
 ✔ Container minio                        Started
 ✔ Container connect                      Started
 ✔ Container spark-master                 Started
 ✔ Container cdc-pipeline-spark-worker-1  Started
```

All eight containers started, but one of them did not stay up. `docker ps -a` showed the `connect` container as exited a few minutes later:

```text
CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS                      NAMES
f09598312374   quay.io/debezium/connect:2.1   "/docker-entrypoint.…"   20 minutes ago   Exited (2) 18 minutes ago   connect
...
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Trap:**

`depends_on` only waits until the Kafka and PostgreSQL containers are started, not until Kafka is ready to accept connections. If Kafka Connect starts too early, it can exit. Start it again once Kafka is up:

```bash
docker-compose up -d connect
```

A `healthcheck` on the Kafka service together with `depends_on: condition: service_healthy` removes this race for good.

{{< /alert >}}

```text
[+] Running 3/3
 ✔ Container kafka     Running
 ✔ Container postgres  Running
 ✔ Container connect   Started
```

Now all containers are up:

```bash
docker ps --format 'table {{.ID}}\t{{.Names}}\t{{.Status}}'
```

```text
CONTAINER ID   NAMES                         STATUS
f09598312374   connect                       Up 10 minutes
612847d778af   cdc-pipeline-spark-worker-1   Up 35 minutes
73ce1f44b0b2   minio                         Up 36 minutes
8f5b846adb94   cdc-pipeline-zookeeper-1      Up 35 minutes
d2ac023dc27b   spark-client                  Up 36 minutes
fa330c7e6e15   postgres                      Up 36 minutes
12ed38aa1a73   spark-master                  Up 35 minutes
e39c1e49bbc0   kafka                         Up 36 minutes
```

## 🔌 Step 2: Register the Debezium PostgreSQL Connector

Kafka Connect runs, but it does not capture anything yet. We create a connector instance by sending its configuration to the Kafka Connect REST API.

`debezium-postgres-connector.json`:

```json
{
    "name": "debezium-postgres-connectordb2",
    "config": {
        "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
        "tasksMax": 1,
        "database.hostname": "postgres",
        "database.port": "5432",
        "database.user": "postgres",
        "database.password": "postgres",
        "database.dbname": "postgres",
        "table.include.list": "public.customers1",
        "topic.prefix": "dbserver4",
        "schema.history.internal.kafka.bootstrap.servers": "kafka:9092",
        "schema.history.internal.kafka.topic": "schema-changes.links"
    }
}
```

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Configuration Parameters:**

- **database.\***: how to reach the database. `postgres` is the service name in the compose network.
- **table.include.list**: capture only `public.customers1`. Without it, Debezium captures every table.
- **topic.prefix**: a logical server name and the first part of every topic name
- **schema.history.internal.\***: the PostgreSQL connector keeps no schema history topic, so these lines have no effect here (the MySQL connector needs them)

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The Kafka Connect key is `tasks.max`, not `tasksMax`. Kafka Connect stores an unknown key without a warning (see `"tasksMax":"1"` in the response below). Here it does not matter, because the PostgreSQL connector always runs one task.

{{< /alert >}}

Send the file with `curl`:

```bash
curl -i -X POST -H "Accept:application/json" -H "Content-Type:application/json" \
  http://localhost:8083/connectors/ -d @debezium-postgres-connector.json
```

```text
HTTP/1.1 201 Created
Date: Sun, 17 Mar 2024 10:23:59 GMT
Location: http://localhost:8083/connectors/debezium-postgres-connectordb2
Content-Type: application/json
Content-Length: 538
Server: Jetty(9.4.48.v20220622)

{"name":"debezium-postgres-connectordb2","config":{"connector.class":"io.debezium.connector.postgresql.PostgresConnector","tasksMax":"1","database.hostname":"postgres","database.port":"5432","database.user":"postgres","database.password":"postgres","database.dbname":"postgres","table.include.list":"public.customers1","topic.prefix":"dbserver4","schema.history.internal.kafka.bootstrap.servers":"kafka:9092","schema.history.internal.kafka.topic":"schema-changes.links","name":"debezium-postgres-connectordb2"},"tasks":[],"type":"source"}
```

Check that the connector exists:

```bash
curl -s http://localhost:8083/connectors | jq '.'
```

```text
[
  "debezium-postgres-connectordb2"
]
```

And check that the connector and its task are running:

```bash
curl -s http://localhost:8083/connectors/debezium-postgres-connectordb2/status | jq '.'
```

```text
{
  "name": "debezium-postgres-connectordb2",
  "connector": {
    "state": "RUNNING",
    "worker_id": "172.18.0.9:8083"
  },
  "tasks": [
    {
      "id": 0,
      "state": "RUNNING",
      "worker_id": "172.18.0.9:8083"
    }
  ],
  "type": "source"
}
```

### Which Topic Will Debezium Use?

Debezium builds the topic name from the prefix, the schema and the table: `<topic.prefix>.<schema>.<table>`. With our config, the change events of `public.customers1` go to:

```text
dbserver4.public.customers1
```

Right after the registration, only the internal topics exist:

```bash
docker exec kafka /kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --list
```

```text
__consumer_offsets
my_connect_configs
my_connect_offsets
my_connect_statuses
```

The CDC topic appears with the first captured change. After the data generator in Step 4 has started, the same command shows it:

```text
__consumer_offsets
dbserver4.public.customers1
my_connect_configs
my_connect_offsets
my_connect_statuses
```

## 📥 Step 3: Watch the Topic with a Console Consumer

Open a new terminal and start a console consumer on the CDC topic. `print.key=true` shows the Kafka message key in front of each value, which will be important later:

```bash
docker-compose exec kafka /kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server kafka:9092 \
  --from-beginning \
  --property print.key=true \
  --topic dbserver4.public.customers1
```

```text
[2024-03-17 10:27:32,613] WARN [Consumer clientId=console-consumer, groupId=console-consumer-60491] Error while fetching metadata with correlation id 2 : {dbserver4.public.customers1=LEADER_NOT_AVAILABLE} (org.apache.kafka.clients.NetworkClient)
```

The warning only means that the topic does not exist yet. Leave the consumer running: it picks up the topic as soon as Debezium creates it.

## 🧪 Step 4: Load Customers into PostgreSQL

As test data, we use the customers table of the retail_db sample from the [DataFrame article](../20240607-spark-dataframe/): an id, first and last name, e-mail, password, street, city, state and zip code. E-mail and password are already masked as `XXXXXXXXX` in the file.

To see the events arrive one by one, I used a small Python data generator script, `dataframe_to_postgresql.py`. It reads a CSV file with pandas and writes it into a table in small batches with SQLAlchemy. Its requirements:

```text
kafka-python==2.0.2
pandas<=1.4.3
pyarrow==14.0.2
SQLAlchemy==1.3.24
Flask-SQLAlchemy==2.5.1
```

I prepared a virtual environment for it and started it against the `postgres` container. The table `customers1` does not exist before; the script creates it:

```bash
python3 -m virtualenv datagen
source datagen/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install psycopg2
pip install --upgrade "sqlalchemy>=1.4.0"

python dataframe_to_postgresql.py -i ~/datasets/customers.csv -hst localhost -p 5432 -s , \
  -u postgres -psw postgres -db postgres -t customers1 -rst 1 -es csv
```

```text
input: ~/datasets/customers.csv
...
table: customers1
sep: ,
row_sleep_time: 1.0
...
batch_size 10
primary_key False
postgresql+psycopg2://postgres:postgres@localhost:5432/postgres
0-10
1/12435 processed, % 99.99 will be completed in 207.23 mins.
10-20
2/12435 processed, % 99.98 will be completed in 207.22 mins.
20-30
3/12435 processed, % 99.98 will be completed in 207.20 mins.
...
```

We do not need the whole file. I stopped the generator with `Ctrl+C` after about 1000 rows.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

You can do the same without the generator. Create the table with the same column types and load the CSV file with `\copy`. Debezium then captures every row as an insert event:

```sql
CREATE TABLE customers1 (
  "customerId" BIGINT,
  "customerFName" TEXT,
  "customerLName" TEXT,
  "customerEmail" TEXT,
  "customerPassword" TEXT,
  "customerStreet" TEXT,
  "customerCity" TEXT,
  "customerState" TEXT,
  "customerZipcode" BIGINT
);

\copy customers1 FROM '/tmp/customers.csv' WITH (FORMAT csv, HEADER true);
```

Copy the file into the container first with `docker cp customers.csv postgres:/tmp/`.

{{< /alert >}}

### The First Change Event

As soon as the first rows arrive in PostgreSQL, the console consumer prints one event per row. Each event is a single line: the key, a tab, and the value. The value has two parts: a long `schema` part that describes the fields, and the `payload` with the data. Here is the first insert, with the schema part shortened:

```text
null	{"schema":{"type":"struct","fields":[ ... ],"optional":false,"name":"dbserver4.public.customers1.Envelope","version":1},"payload":{"before":null,"after":{"customerId":1,"customerFName":"Richard","customerLName":"Hernandez","customerEmail":"XXXXXXXXX","customerPassword":"XXXXXXXXX","customerStreet":"6303 Heather Plaza","customerCity":"Brownsville","customerState":"TX","customerZipcode":78521},"source":{"version":"2.1.4.Final","connector":"postgresql","name":"dbserver4","ts_ms":1710675104533,"snapshot":"false","db":"postgres","sequence":"[\"34384552\",\"34384552\"]","schema":"public","table":"customers1","txId":758,"lsn":34384552,"xmin":null},"op":"c","ts_ms":1710675105335,"transaction":null}}
```

The same payload as a tree is easier to read:

![The payload of the first insert event as a tree: before is null, op is c, after holds the new row, source holds the Debezium version 2.1.4.Final, the table customers1, the transaction id and the log sequence number](debezium-insert-event-tree.png)

This structure is the Debezium envelope. Every event in this topic has the same fields:

| Field | Meaning | In the first insert |
|---|---|---|
| `before` | The row before the change | `null`, because the row did not exist |
| `after` | The row after the change | The new customer row |
| `source` | Where the change comes from: connector version, database, table, transaction id (`txId`), log position (`lsn`) | `2.1.4.Final`, `customers1`, `txId` 758 |
| `op` | The operation: `c` create, `u` update, `d` delete, `r` read during an initial snapshot | `c` |
| `ts_ms` | When Debezium processed the event, in epoch milliseconds | `1710675105335` |

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `source.ts_ms` is the time of the change in the database, the top-level `ts_ms` the time Debezium processed it: about 0.8 seconds later here.
- `"snapshot":"false"` marks a live change. For a table that already has rows, Debezium first reads them with `op` set to `r`.
- The key is `null`, because the table has no primary key yet. We fix that in the next step.

{{< /alert >}}

## 🛠️ Step 5: Prepare the Table for Updates and Deletes

Inserts work out of the box. For updates and deletes, two table settings decide how useful the events are. Connect to PostgreSQL:

```bash
docker exec -it postgres bash
psql -U postgres -d postgres
```

```text
psql (15.2 (Debian 15.2-1.pgdg110+1))
Type "help" for help.

postgres=# \dt
           List of relations
 Schema |    Name    | Type  |  Owner
--------+------------+-------+----------
 public | customers1 | table | postgres
(1 row)
```

### Capture the Full Old Row

By default, PostgreSQL writes only the primary key of the old row into the WAL for an update or a delete. Our table has no primary key, so the `before` image would be almost empty. `REPLICA IDENTITY FULL` tells PostgreSQL to log the complete old row:

```sql
ALTER TABLE customers1 REPLICA IDENTITY FULL;
```

```text
ALTER TABLE
```

Now delete a customer:

```sql
DELETE FROM customers1 WHERE "customerId" = 50;
```

The consumer prints the delete event. Its payload, formatted for reading and with the `source` block shortened:

```json
{
  "before": {
    "customerId": 50,
    "customerFName": "Mary",
    "customerLName": "Kim",
    "customerEmail": "XXXXXXXXX",
    "customerPassword": "XXXXXXXXX",
    "customerStreet": "938 Rustic Pine Ridge",
    "customerCity": "San Bernardino",
    "customerState": "CA",
    "customerZipcode": 92410
  },
  "after": null,
  "source": { ... "table": "customers1", "txId": 863, "lsn": 34747952 ... },
  "op": "d",
  "ts_ms": 1710676533659,
  "transaction": null
}
```

Thanks to `REPLICA IDENTITY FULL`, the `before` image holds the complete deleted row, and `after` is `null`. The key of this message is still `null`.

### Add a Primary Key

A primary key gives every event a message key. Kafka sends all messages with the same key to the same partition, so all changes of one customer stay in order:

```sql
ALTER TABLE public.customers1 ADD CONSTRAINT customers_pk PRIMARY KEY ("customerId");
```

```text
ALTER TABLE
```

Now update a customer:

```sql
UPDATE customers1 SET "customerFName" = 'NSIMSEK' WHERE "customerId" = 21;
```

This time the line starts with a real key instead of `null`:

```text
{"schema":{"type":"struct","fields":[{"type":"int64","optional":false,"field":"customerId"}],"optional":false,"name":"dbserver4.public.customers1.Key"},"payload":{"customerId":21}}	{"schema":{ ... },"payload":{ ... }}
```

And the payload of the value shows the row before and after the update:

```json
{
  "before": {
    "customerId": 21,
    "customerFName": "William",
    "customerLName": "Zimmerman",
    "customerEmail": "XXXXXXXXX",
    "customerPassword": "XXXXXXXXX",
    "customerStreet": "3323 Old Willow Mall ",
    "customerCity": "Caguas",
    "customerState": "PR",
    "customerZipcode": 725
  },
  "after": {
    "customerId": 21,
    "customerFName": "NSIMSEK",
    "customerLName": "Zimmerman",
    "customerEmail": "XXXXXXXXX",
    "customerPassword": "XXXXXXXXX",
    "customerStreet": "3323 Old Willow Mall ",
    "customerCity": "Caguas",
    "customerState": "PR",
    "customerZipcode": 725
  },
  "source": { ... "table": "customers1", "txId": 866, "lsn": 34765512 ... },
  "op": "u",
  "ts_ms": 1710681453203,
  "transaction": null
}
```

Also note that in the schema part, `customerId` changed from `"optional":true` to `"optional":false` after we added the primary key: Debezium follows schema changes of the table.

## ⚡ Step 6: Parse the Change Events with Spark Structured Streaming

The events are in Kafka. Now Spark reads them, keeps only the fields we need, and writes the result to MinIO. If you are new to Structured Streaming, the [Spark streaming article](../20240609-spark-streaming/) explains `readStream`, checkpoints and output modes in detail.

### Create the Bucket

Open the MinIO console at `http://localhost:9001`, log in with the MinIO keys from the compose file, and create a bucket called `dataset`. From the client container, the MinIO client from the deployment article does the same:

```bash
docker exec -it spark-client mc mb local-minio/dataset
```

### Print the Parsed Events to the Console

The first job prints the parsed events to the console, so we can check the parsing before we write any files. Save it as `spark_client/examples/streaming/debezium_change_data_capture.py`:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import from_json, col
from pyspark.sql.types import *

# Initialize Spark Session
spark = SparkSession.builder \
    .appName("Stream From Kafka") \
    .getOrCreate()

spark.sparkContext.setLogLevel('ERROR')

# Schema definition for the Kafka JSON payload
customerFields = [
    StructField("customerId", StringType()),
    StructField("customerFName", StringType()),
    StructField("customerLName", StringType()),
    StructField("customerEmail", StringType()),
    StructField("customerPassword", StringType()),
    StructField("customerStreet", StringType()),
    StructField("customerCity", StringType()),
    StructField("customerState", StringType()),
    StructField("customerZipcode", StringType())
]

schema = StructType([
    StructField("payload", StructType([
        StructField("before", StructType(customerFields)),
        StructField("after", StructType(customerFields)),
        StructField("ts_ms", StringType()),
        StructField("op", StringType())
    ]))
])

# Read from Kafka
lines = spark \
    .readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:9092") \
    .option("subscribe", "dbserver4.public.customers1") \
    .load()

# Select and cast the value field to string
lines2 = lines.selectExpr("CAST(value AS STRING)")

# Parse the JSON data
parsedData = lines2.select(from_json(col("value"), schema).alias("data"))

# Flatten the data and select fields
flattenedData = parsedData.select(
    col("data.payload.before.*"),
    col("data.payload.after.*"),
    col("data.payload.ts_ms"),
    col("data.payload.op")
)

# Define checkpoint location
checkpoint_dir = "file:///tmp/streaming/read_from_kafka"

# Write the streaming output to console
streamingQuery = flattenedData \
    .writeStream \
    .format("console") \
    .outputMode("append") \
    .trigger(processingTime="1 second") \
    .option("checkpointLocation", checkpoint_dir) \
    .option("numRows", 10) \
    .option("truncate", False) \
    .start()

# Start streaming
streamingQuery.awaitTermination()
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The schema covers only what we need: `before`, `after`, `ts_ms` and `op`. `from_json` ignores the rest.
- All fields are read as strings, the simplest choice for a first version.
- `data.payload.before.*` expands the struct into one column per field, so `before` and `after` columns get the same names. The Flink version below uses prefixes instead.

{{< /alert >}}

Submit it from the client container. The `--packages` option downloads the Kafka source for Spark 3.4.1:

```bash
docker exec -it spark-client bash

spark-submit --master local \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.4.1,io.delta:delta-core_2.12:2.4.0 \
  opt/examples/streaming/debezium_change_data_capture.py
```

The job now waits for new events. Delete a customer in the `psql` session:

```sql
DELETE FROM customers1 WHERE "customerId" = 55;
```

Spark prints the next micro-batch:

```text
Batch: 1
-------------------------------------------
+----------+-------------+-------------+-------------+----------------+------------------+------------+-------------+---------------+----------+-------------+-------------+-------------+----------------+--------------+------------+-------------+---------------+-------------+----+
|customerId|customerFName|customerLName|customerEmail|customerPassword|customerStreet    |customerCity|customerState|customerZipcode|customerId|customerFName|customerLName|customerEmail|customerPassword|customerStreet|customerCity|customerState|customerZipcode|ts_ms        |op  |
+----------+-------------+-------------+-------------+----------------+------------------+------------+-------------+---------------+----------+-------------+-------------+-------------+----------------+--------------+------------+-------------+---------------+-------------+----+
|55        |Janet        |Farley       |XXXXXXXXX    |XXXXXXXXX       |6512 Middle Parade|Phoenix     |AZ           |85029          |null      |null         |null         |null         |null            |null          |null        |null         |null           |1710681282876|d   |
|null      |null         |null         |null         |null            |null              |null        |null         |null           |null      |null         |null         |null         |null            |null          |null        |null         |null           |null         |null|
+----------+-------------+-------------+-------------+----------------+------------------+------------+-------------+---------------+----------+-------------+-------------+-------------+----------------+--------------+------------+-------------+---------------+-------------+----+
```

The first nine columns are the `before` image, the next nine the `after` image. The delete has a full `before` row, an empty `after` row and `op` `d`.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Trap:**

The second row is all `null`. This is the tombstone: after a delete event, Debezium sends a second message with the same key and an empty value, so that Kafka log compaction can remove all messages of that key later. `from_json` turns the empty value into a `null` struct, and we get a row of nulls. Filter tombstones before parsing:

```python
lines2 = lines.where(col("value").isNotNull()).selectExpr("CAST(value AS STRING)")
```

Or switch them off in the connector with `"tombstones.on.delete": "false"` if no consumer needs compaction.

{{< /alert >}}

Now update a customer:

```sql
UPDATE customers1 SET "customerFName" = 'NSIMSEK' WHERE "customerId" = 21;
```

```text
-------------------------------------------
Batch: 2
-------------------------------------------
+----------+-------------+-------------+-------------+----------------+---------------------+------------+-------------+---------------+----------+-------------+-------------+-------------+----------------+---------------------+------------+-------------+---------------+-------------+---+
|customerId|customerFName|customerLName|customerEmail|customerPassword|customerStreet       |customerCity|customerState|customerZipcode|customerId|customerFName|customerLName|customerEmail|customerPassword|customerStreet       |customerCity|customerState|customerZipcode|ts_ms        |op |
+----------+-------------+-------------+-------------+----------------+---------------------+------------+-------------+---------------+----------+-------------+-------------+-------------+----------------+---------------------+------------+-------------+---------------+-------------+---+
|21        |William      |Zimmerman    |XXXXXXXXX    |XXXXXXXXX       |3323 Old Willow Mall |Caguas      |PR           |725            |21        |NSIMSEK      |Zimmerman    |XXXXXXXXX    |XXXXXXXXX       |3323 Old Willow Mall |Caguas      |PR           |725            |1710681453203|u  |
+----------+-------------+-------------+-------------+----------------+---------------------+------------+-------------+---------------+----------+-------------+-------------+-------------+----------------+---------------------+------------+-------------+---------------+-------------+---+
```

The update has both images: `customerFName` is `William` before and `NSIMSEK` after. The `ts_ms` value `1710681453203` is the same one we saw in the console consumer for this update in Step 5.

### Write the Changes to MinIO

The second job, `spark_client/examples/streaming/streaming_kafka_to_minio.py`, has the same schema, Kafka source, parsing and flattening as the console job. Only two parts change. The SparkSession gets the MinIO settings:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import from_json, col
from pyspark.sql.types import *

# MinIO credentials (the keys from the compose file)
accessKeyId='minioadmin'
secretAccessKey='minioadmin123'

# create a SparkSession
spark = SparkSession.builder \
.appName("Spark Example MinIO") \
.config("spark.jars.packages", "org.apache.hadoop:hadoop-aws:3.3.0,io.delta:delta-core_2.12:2.4.0") \
.config("spark.hadoop.fs.s3a.access.key", accessKeyId) \
.config("spark.hadoop.fs.s3a.secret.key", secretAccessKey) \
.config("spark.hadoop.fs.s3a.path.style.access", True) \
.config("spark.hadoop.fs.s3a.impl", "org.apache.hadoop.fs.s3a.S3AFileSystem") \
.config("spark.hadoop.fs.s3a.endpoint", "http://minio:9000") \
.getOrCreate()

spark.sparkContext.setLogLevel('ERROR')

# customerFields, schema, readStream, from_json and flattenedData:
# exactly as in debezium_change_data_capture.py
```

And the sink writes CSV files to the bucket, with the checkpoint in the bucket too:

```python
# Define checkpoint location
checkpoint_dir = "s3a://dataset/checkpoint"

# Define MinIO (S3) output path
minio_output_path = "s3a://dataset/customers-parquet"

# Write the streaming output to MinIO
streamingQuery = flattenedData \
    .writeStream \
    .format("csv") \
    .outputMode("append") \
    .option("path", minio_output_path) \
    .option("checkpointLocation", checkpoint_dir) \
    .start()

# Start streaming
streamingQuery.awaitTermination()
```

```bash
spark-submit --master local \
  --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.4.1,io.delta:delta-core_2.12:2.4.0 \
  opt/examples/streaming/streaming_kafka_to_minio.py
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The `fs.s3a.*` settings send every `s3a://` path to MinIO, with path-style URLs (`http://minio:9000/<bucket>`).
- The S3A classes come from `hadoop-aws-3.3.4.jar` and the AWS SDK bundle that the Spark image from the deployment article already has in `/opt/spark/jars`. The `spark.jars.packages` line in the builder has no effect under `spark-submit`, because packages are resolved when `spark-submit` starts; use `--packages` instead.
- The checkpoint stores the Kafka offsets of each micro-batch, so a restarted job continues where it stopped.
- `delta-core` is in the package list, but this job does not use Delta Lake.

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The folder is called `customers-parquet`, but `.format("csv")` writes CSV files, which are easy to check by eye. For analytics, switch to `.format("parquet")` and name the folder after the format.

{{< /alert >}}

Update one more customer:

```sql
UPDATE customers1 SET "customerFName" = 'NSIMSEK' WHERE "customerId" = 28;
```

In the MinIO console, the `customers-parquet` folder now has one CSV file per micro-batch, next to the `_spark_metadata` folder that the file sink uses to track committed files:

![MinIO console showing the dataset bucket with 22 objects (5.3 KiB) and the customers-parquet folder with a _spark_metadata folder and six part CSV files](minio-spark-cdc-output.png)

The file for the last update holds exactly one line: the old row, the new row, `ts_ms` and `op`:

```text
28,Timothy,Smith,XXXXXXXXX,XXXXXXXXX,9366 Colonial Horse Close,Longview,WA,98632,28,NSIMSEK,Smith,XXXXXXXXX,XXXXXXXXX,9366 Colonial Horse Close,Longview,WA,98632,1710682656387,u
```

## 🔄 Step 7: Inserts, Updates and Deletes at a Glance

Here are the events we captured, side by side:

| Change in PostgreSQL | `op` | `before` | `after` | Kafka key |
|---|---|---|---|---|
| Data generator inserts customer 1 | `c` | `null` | Richard Hernandez | `null` (no primary key yet) |
| `DELETE` customer 50 | `d` | Mary Kim, full row | `null` | `null` (no primary key yet) |
| Tombstone after a delete | none | value is empty | value is empty | same key as the delete |
| `UPDATE` customer 21 | `u` | William Zimmerman | NSIMSEK Zimmerman | `{"customerId":21}` |

An insert has only `after`, a delete only `before`, an update both. A target system can rebuild the current table by applying the events in order per key, which is why `op` and `ts_ms` must stay in the output.

## 🐿️ Step 8: The Same Pipeline on Apache Flink

Spark processes the stream in micro-batches. Apache Flink processes every event as it arrives and keeps its state with checkpoints, which makes it a natural fit for CDC. I rebuilt the second half of the pipeline with PyFlink: the Kafka topic stays the same, only the Spark job is replaced by a Flink job.

### Build a PyFlink Image

The official Flink image does not contain Python. This Dockerfile adds Python, PyFlink, the Kafka SQL connector and the S3 filesystem plugins. I left out a list of debugging tools (vim, curl, tree and similar) that my image also installs:

```dockerfile
FROM flink:1.18.1-scala_2.12

# Install Python3, pip3 and PyFlink
RUN apt-get update -y && \
    apt-get install -y python3 python3-pip python3-dev && rm -rf /var/lib/apt/lists/* && \
    ln -s /usr/bin/python3 /usr/bin/python && \
    pip3 install apache-flink==1.18.1

# Add Kafka connector
RUN wget -P /opt/flink/lib https://repo.maven.apache.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.1.0-1.18/flink-sql-connector-kafka-3.1.0-1.18.jar

# Set up the environment variables
ENV FLINK_HOME=/opt/flink
ENV PATH=$PATH:$FLINK_HOME/bin

# Create plugin directories for both S3 connectors
RUN mkdir -p $FLINK_HOME/plugins/s3-fs-presto && \
    mkdir -p $FLINK_HOME/plugins/s3-fs-hadoop

# Move the S3 filesystem connector JARs to the plugin directories
RUN mv $FLINK_HOME/opt/flink-s3-fs-presto-1.18.1.jar $FLINK_HOME/plugins/s3-fs-presto/ && \
    mv $FLINK_HOME/opt/flink-s3-fs-hadoop-1.18.1.jar $FLINK_HOME/plugins/s3-fs-hadoop/

RUN chown -R flink:flink /opt/flink/plugins/
RUN chown -R flink:flink /opt/flink/lib/
```

```bash
docker build -t naci-pyflink:1.18.1 .
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- PyFlink (`apache-flink==1.18.1`) must match the Flink runtime (`flink:1.18.1`). The connector version `3.1.0-1.18` means release 3.1.0, built for Flink 1.18.
- Flink loads filesystems as plugins: the S3 JARs in `/opt/flink/opt` only become active in their own folder under `/opt/flink/plugins`. The `s3a://` scheme comes from `s3-fs-hadoop`.

{{< /alert >}}

### Add Flink to the Compose File

Add a JobManager and a TaskManager to the compose file. Both Flink and the Spark worker want port 8081 for their web UI, so in my Flink setup I commented out the three Spark services:

```yaml
  flink-jobmanager:
    image: naci-pyflink:1.18.1
    container_name: flink-jobmanager
    ports:
      - "8081:8081"  # Flink Web UI
    command: jobmanager
    environment:
      - JOB_MANAGER_RPC_ADDRESS=flink-jobmanager
    networks:
      - cdc-net

  flink-taskmanager:
    image: naci-pyflink:1.18.1
    container_name: flink-taskmanager
    depends_on:
      - flink-jobmanager
    command: taskmanager
    environment:
      - JOB_MANAGER_RPC_ADDRESS=flink-jobmanager
    networks:
      - cdc-net
```

In the Flink variant of my compose file, I also moved MinIO to `minio/minio:RELEASE.2024-04-06T05-26-02Z-cpuv1`. This release reads the admin keys from `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` instead of the older `MINIO_ACCESS_KEY` and `MINIO_SECRET_KEY` variables.

The S3 plugin also needs to know where MinIO is and which keys to use. My notes do not record how I passed these settings, so here is one common way with the official Flink image: the `FLINK_PROPERTIES` variable, added to the `environment` of both Flink services:

```yaml
    environment:
      - JOB_MANAGER_RPC_ADDRESS=flink-jobmanager
      - |
        FLINK_PROPERTIES=
        s3.endpoint: http://minio:9000
        s3.path.style.access: true
        s3.access-key: minioadmin
        s3.secret-key: minioadmin123
```

### The PyFlink Job

The job uses the Table API. It declares the Kafka topic as a source table with a nested schema for the Debezium envelope, declares a folder in MinIO as a sink table, and connects the two with one `INSERT INTO ... SELECT` statement. Save it as `cdc_to_minio_job.py`:

```python
from pyflink.table import EnvironmentSettings, StreamTableEnvironment, DataTypes, Schema, FormatDescriptor, TableDescriptor, TableEnvironment
from pyflink.datastream import StreamExecutionEnvironment

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(10000)  # checkpoint every 10000 milliseconds (10 seconds)

t_env = StreamTableEnvironment.create(env)

# Define the simplified schema for the Kafka JSON structure
kafka_source_schema = Schema.new_builder() \
    .column("payload", DataTypes.ROW([
        DataTypes.FIELD("before", DataTypes.ROW([
            DataTypes.FIELD("customerId", DataTypes.BIGINT()),
            DataTypes.FIELD("customerFName", DataTypes.STRING()),
            DataTypes.FIELD("customerLName", DataTypes.STRING()),
            DataTypes.FIELD("customerEmail", DataTypes.STRING()),
            DataTypes.FIELD("customerPassword", DataTypes.STRING()),
            DataTypes.FIELD("customerStreet", DataTypes.STRING()),
            DataTypes.FIELD("customerCity", DataTypes.STRING()),
            DataTypes.FIELD("customerState", DataTypes.STRING()),
            DataTypes.FIELD("customerZipcode", DataTypes.BIGINT()),
        ]).nullable()),
        DataTypes.FIELD("after", DataTypes.ROW([
            DataTypes.FIELD("customerId", DataTypes.BIGINT()),
            DataTypes.FIELD("customerFName", DataTypes.STRING()),
            DataTypes.FIELD("customerLName", DataTypes.STRING()),
            DataTypes.FIELD("customerEmail", DataTypes.STRING()),
            DataTypes.FIELD("customerPassword", DataTypes.STRING()),
            DataTypes.FIELD("customerStreet", DataTypes.STRING()),
            DataTypes.FIELD("customerCity", DataTypes.STRING()),
            DataTypes.FIELD("customerState", DataTypes.STRING()),
            DataTypes.FIELD("customerZipcode", DataTypes.BIGINT()),
        ]).nullable()),
        DataTypes.FIELD("op", DataTypes.STRING()),
        DataTypes.FIELD("ts_ms", DataTypes.BIGINT()),
    ])) \
    .build()

# Define Kafka source
kafka_source = TableDescriptor.for_connector("kafka") \
    .option("topic", "dbserver4.public.customers1") \
    .option("properties.bootstrap.servers", "kafka:9092") \
    .option("properties.group.id", "flink_group") \
    .option("scan.startup.mode", "earliest-offset") \
    .format("json") \
    .schema(kafka_source_schema) \
    .build()

t_env.create_temporary_table("kafka_source", kafka_source)

# Define MinIO (S3) sink with the schema matching the SELECT query
minio_sink_schema = Schema.new_builder() \
    .column("before_customerId", DataTypes.BIGINT()) \
    .column("before_customerFName", DataTypes.STRING()) \
    .column("before_customerLName", DataTypes.STRING()) \
    .column("before_customerEmail", DataTypes.STRING()) \
    .column("before_customerPassword", DataTypes.STRING()) \
    .column("before_customerStreet", DataTypes.STRING()) \
    .column("before_customerCity", DataTypes.STRING()) \
    .column("before_customerState", DataTypes.STRING()) \
    .column("before_customerZipcode", DataTypes.BIGINT()) \
    .column("after_customerId", DataTypes.BIGINT()) \
    .column("after_customerFName", DataTypes.STRING()) \
    .column("after_customerLName", DataTypes.STRING()) \
    .column("after_customerEmail", DataTypes.STRING()) \
    .column("after_customerPassword", DataTypes.STRING()) \
    .column("after_customerStreet", DataTypes.STRING()) \
    .column("after_customerCity", DataTypes.STRING()) \
    .column("after_customerState", DataTypes.STRING()) \
    .column("after_customerZipcode", DataTypes.BIGINT()) \
    .column("operation", DataTypes.STRING()) \
    .column("timestamp_ms", DataTypes.BIGINT()) \
    .build()

# Sink to MinIO as JSON (CSV did not work as expected)
minio_sink = TableDescriptor.for_connector("filesystem") \
  .option("path", "s3a://dataset/customers-cdc-json") \
  .format("json") \
  .option("sink.partition-commit.policy.kind", "success-file") \
  .option("sink.rolling-policy.file-size", "1KB") \
  .option("sink.rolling-policy.rollover-interval", "1s") \
  .schema(minio_sink_schema) \
  .build()

t_env.create_temporary_table("minio_sink", minio_sink)

# Insert data from Kafka source to MinIO sink
minio_result=t_env.execute_sql("""
    INSERT INTO minio_sink
    SELECT
        payload.before.customerId AS before_customerId,
        payload.before.customerFName AS before_customerFName,
        payload.before.customerLName AS before_customerLName,
        payload.before.customerEmail AS before_customerEmail,
        payload.before.customerPassword AS before_customerPassword,
        payload.before.customerStreet AS before_customerStreet,
        payload.before.customerCity AS before_customerCity,
        payload.before.customerState AS before_customerState,
        payload.before.customerZipcode AS before_customerZipcode,
        payload.after.customerId AS after_customerId,
        payload.after.customerFName AS after_customerFName,
        payload.after.customerLName AS after_customerLName,
        payload.after.customerEmail AS after_customerEmail,
        payload.after.customerPassword AS after_customerPassword,
        payload.after.customerStreet AS after_customerStreet,
        payload.after.customerCity AS after_customerCity,
        payload.after.customerState AS after_customerState,
        payload.after.customerZipcode AS after_customerZipcode,
        payload.op AS operation,
        payload.ts_ms AS timestamp_ms
    FROM kafka_source
""")
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- **Checkpointing is required.** In streaming mode, the filesystem sink finalizes files only when a checkpoint completes. Without `enable_checkpointing`, no finished files show up in MinIO.
- **Real types.** `customerId`, `customerZipcode` and `ts_ms` are `BIGINT`, as Debezium declares them.
- **Clear names.** The `before_` and `after_` prefixes avoid duplicate column names.
- **Small files on purpose.** The rolling policy (1 KB or 1 second) shows results quickly during a test; use larger files in production.
- **JSON sink.** My CSV attempts did not give the result I wanted, so I switched to JSON.

{{< /alert >}}

### Submit the Job

Copy the job into the JobManager container and submit it with the Flink CLI. The job then shows up in the Flink Web UI at `http://localhost:8081`:

```bash
docker cp cdc_to_minio_job.py flink-jobmanager:/opt/flink/cdc_to_minio_job.py
docker exec -it flink-jobmanager flink run -py /opt/flink/cdc_to_minio_job.py
```

Then update a few customers in PostgreSQL, as before. Each update ends up as a small JSON file in the bucket. Here is the content of one of the files that the Flink job wrote to MinIO:

```json
{"before_customerId":9,"before_customerFName":"Mary","before_customerLName":"Perez","before_customerEmail":"XXXXXXXXX","before_customerPassword":"XXXXXXXXX","before_customerStreet":"3616 Quaking Street","before_customerCity":"Caguas","before_customerState":"PR","before_customerZipcode":725,"after_customerId":9,"after_customerFName":"NSIMSEK","after_customerLName":"Perez","after_customerEmail":"XXXXXXXXX","after_customerPassword":"XXXXXXXXX","after_customerStreet":"3616 Quaking Street","after_customerCity":"Caguas","after_customerState":"PR","after_customerZipcode":725,"operation":"u","timestamp_ms":1712848526754}
```

Every field now has a clear name, the numbers are real numbers, and the operation is easy to filter on.

### Spark or Flink for This Pipeline?

| Aspect | Spark Structured Streaming job | PyFlink job |
|---|---|---|
| Versions in this setup | Spark 3.4.1, `spark-sql-kafka-0-10_2.12:3.4.1` | Flink 1.18.1, `flink-sql-connector-kafka-3.1.0-1.18` |
| Processing model | Micro-batches (here every second) | Event by event |
| Parsing the envelope | `from_json` with a `StructType` | `json` format with a nested `ROW` schema |
| Column types | All strings | `BIGINT` for ids, zip codes and `ts_ms` |
| Column names | Duplicated for `before` and `after` | `before_` and `after_` prefixes |
| Output in MinIO | CSV, one file per micro-batch | JSON, files closed on checkpoints |
| Progress tracking | Checkpoint folder in `s3a://dataset/checkpoint` | Flink checkpoints every 10 seconds |

Spark is a good choice when the team already runs Spark for batch jobs. Flink fits when events need low latency or stateful logic such as joins, deduplication or aggregations per key.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

If you want to go further with Flink after this pipeline, these newer articles on this site build on the same ideas:

- [Store Aggregates, Not Event Lists, in Flink State](../20261122-store-aggregates-not-event-lists-in-flink-state/): keep state small when you aggregate per key
- [One Spare TaskManager Cut Flink Node Loss Catch-Up From 439 s to 29 s](../20261129-one-spare-taskmanager-cut-flink-node-loss-catch-up-from-439/): recover faster when a node is lost
- [Three Fixes That Got a Shared Streaming Lab Ready for 40 Parallel Users](../20261115-three-fixes-shared-streaming-lab-40-parallel-users/): many Flink jobs for many users on one platform

{{< /alert >}}

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Give every captured table a primary key**, so changes of one row share a message key and stay in order
2. **Set `REPLICA IDENTITY FULL`** where consumers need the old values of updates and deletes
3. **Handle tombstones** in the consumer, or switch them off with `tombstones.on.delete`
4. **Use real connector keys** (`tasks.max`), because Kafka Connect accepts unknown keys silently
5. **Monitor the connector status** over the REST API, not only once after the deployment
6. **Keep `op` and `ts_ms`** in the target, so changes can be ordered and deletes applied
7. **Store checkpoints on durable storage**, never in a container's `/tmp`
8. **Keep credentials out of code**: use environment variables or a secret store

{{< /alert >}}

## 🎯 Summary

We built a complete change data capture pipeline, from a database row to a file in object storage:

- ✅ **Stack**: PostgreSQL 15.2, Debezium 2.1 on Kafka Connect, Kafka, Spark 3.4.1 and MinIO on Docker Compose
- ✅ **Change events**: the Debezium envelope with `before`, `after`, `source`, `op` and `ts_ms`
- ✅ **Table settings**: `REPLICA IDENTITY FULL` for full old rows, a primary key for message keys
- ✅ **Spark**: parsed the events with `from_json` and wrote CSV files to MinIO
- ✅ **Traps**: Kafka Connect starting too early, tombstone rows, and a package setting that `spark-submit` ignores
- ✅ **Flink**: the same pipeline in PyFlink, with typed columns and JSON files committed on checkpoints

With CDC, the target no longer waits for a nightly copy: every insert, update and delete reaches the data lake within seconds.

## 📚 Related Articles

- [Elasticsearch Indexing and Kibana Dashboard with Python](../20240609-elasticsearch-kibana/)
- [Spark Structured Streaming Hands On: From Kafka to Kafka](../20240609-spark-streaming/)
- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Deploy Multi-Node Kafka Cluster on Kubernetes with KRaft Mode](../20240602-kafka-deploy/)
- [Kafka Topics Management and Operations](../20240603-kafka-topics/)
- [Store Aggregates, Not Event Lists, in Flink State](../20261122-store-aggregates-not-event-lists-in-flink-state/)

If you have questions about CDC pipelines with Debezium, Spark or Flink, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
