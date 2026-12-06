---
title: "Deploy a Spark Cluster: Local, Docker and Kubernetes"
summary: "Set up Apache Spark three ways: a local install on a Mac with Homebrew and Jupyter, a standalone cluster with MinIO on Docker Compose, and spark-submit to a local Kubernetes cluster."
description: "Step by step guide to run Apache Spark 3.5.0 locally with Homebrew, Java 11 and Python 3.12, a Spark 3.4.1 standalone cluster with a master, two workers, a client and MinIO on Docker Compose, a short note on YARN, and PySpark on Kubernetes in client mode with the BouncyCastle fix."
categories: ["Spark", "Docker", "Kubernetes", "Data Engineering"]
tags: ["tutorial", "spark", "pyspark", "docker", "docker-compose", "kubernetes", "standalone", "minio", "spark-submit", "jupyter"]
date: 2024-06-05
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Deploy a Spark Cluster: Local, Docker and Kubernetes

In the [Hadoop article](../20240509-hadoop-deploy/), we started a PySpark shell on YARN, and in the [Kafka articles](../20240602-kafka-deploy/) we built a streaming backbone. Before we clean and transform data with PySpark in the next articles, we need a place to run Spark. Spark code does not care much where it runs: the same PySpark script works on a laptop, on a standalone cluster and on Kubernetes. What changes is the master URL, the packaging and a few settings.

In this article, we will deploy Spark in three ways: a local install on a Mac, a standalone cluster with a master, two workers, a client and MinIO on Docker Compose, and a PySpark application submitted to a local Kubernetes cluster. We will also look at the errors I hit on the way and how to fix them.

## 🎯 What We Will Cover

- **Deployment modes**: local, standalone, YARN and Kubernetes at a glance
- **Local Spark on a Mac**: Homebrew, Java 11, a conda Python 3.12 environment and Jupyter
- **Standalone cluster on Docker**: build the images, start the cluster, prepare MinIO and submit a job
- **Spark on YARN**: a short pointer to the Hadoop cluster we already have
- **Spark on Kubernetes**: container images, `spark-submit` in client mode and the BouncyCastle fix

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A Mac with [Homebrew](https://formulae.brew.sh/formula/apache-spark) and [Miniconda](https://docs.anaconda.com/miniconda/) for the local setup
- Docker with Docker Compose for the standalone cluster
- A local Kubernetes cluster and `kubectl` for the last part (I used [Colima](https://github.com/abiosoft/colima) with Kubernetes enabled; Minikube works the same way)
- Basic Python and shell knowledge

{{< /alert >}}

## 🧭 Spark Deployment Modes at a Glance

Every Spark application has one **driver** (it plans the work) and one or more **executors** (they do the work). A **cluster manager** starts the executors. The `--master` value tells Spark which cluster manager to use.

| Mode | Master URL | Where the driver runs |
|---|---|---|
| Local | `local[*]` | Inside your Python process |
| Standalone | `spark://spark-master:7077` | The `spark-client` container (client mode) |
| YARN | `yarn` | The Hadoop master node (client mode) |
| Kubernetes | `k8s://https://127.0.0.1:6443` | Your laptop (client mode) or a pod (cluster mode) |

The table at the [end of this article](#-which-option-should-you-use) compares what each option is good for.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The PySpark code stays the same in every mode
- Only the master URL, the packaging and some settings change
- In **client mode** the driver runs where you start `spark-submit`; in **cluster mode** the cluster manager starts the driver for you

{{< /alert >}}

The official [cluster mode overview](https://spark.apache.org/docs/latest/cluster-overview.html) explains these roles in more detail.

## 💻 Option 1: Local Spark on a Mac

A local install is the fastest way to learn the DataFrame API. I use it for the data clean up and DataFrame articles that follow. My setup was Apache Spark 3.5.0 from Homebrew, Java 11 and Python 3.12 in a conda environment.

### Step 1: Install Spark and Jupyter

Homebrew installs Spark under `/opt/homebrew/Cellar/apache-spark/<version>`.

```bash
brew install apache-spark
brew install jupyter
```

Spark 3.5 runs on Java 11, so make sure a Java 11 JDK is installed and check it:

```bash
java -version
```

### Step 2: Create a Python 3.12 Environment

A separate conda environment keeps the PySpark Python apart from the system Python.

```bash
conda update conda
conda update --all
conda search python=3.12 --info
conda create -n py312 python=3.12
conda activate py312
python --version
```

### Step 3: Set the Environment Variables

PySpark needs to know where Spark, Java and the Python interpreter are. Open your shell profile:

```bash
vi ~/.zshrc
```

Add these lines at the bottom (adjust the conda path if you installed Miniconda somewhere else):

```bash
export SPARK_HOME=/opt/homebrew/Cellar/apache-spark/3.5.0/libexec
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.10.9.7-src.zip:$PYTHONPATH
export JAVA_HOME=$(/usr/libexec/java_home -v 11)
export PYSPARK_PYTHON=$HOME/miniconda3/envs/py312/bin/python
export PYSPARK_DRIVER_PYTHON=$HOME/miniconda3/envs/py312/bin/python
```

Reload the profile, activate the environment and start Jupyter:

```bash
source ~/.zshrc
conda activate py312
jupyter notebook
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

The `py4j` file name in `PYTHONPATH` must match the file in `$SPARK_HOME/python/lib/`. Spark 3.5.0 ships `py4j-0.10.9.7-src.zip`. After a Spark upgrade, check the folder and update both the version in `SPARK_HOME` and the `py4j` file name.

{{< /alert >}}

### Step 4: Start a SparkSession

Create a new notebook and start a session. Without a master URL, PySpark runs in local mode.

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("DataCleaning").getOrCreate()
```

This is the output I got on my Mac (the host name lines are trimmed):

```text
...
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
24/01/08 23:47:43 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
24/01/08 23:47:43 WARN Utils: Service 'SparkUI' could not bind on port 4040. Attempting port 4041.
24/01/08 23:47:43 WARN Utils: Service 'SparkUI' could not bind on port 4041. Attempting port 4042.
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

These warnings are normal. The `NativeCodeLoader` warning only says that Spark uses its Java code instead of native Hadoop libraries. The `SparkUI` lines show that other sessions were still open, so Spark moved the web UI from port 4040 to the next free port (4042 here). Open `http://localhost:4040` (or the port in the log) to see the jobs of your session.

{{< /alert >}}

## 🐳 Option 2: Standalone Spark Cluster on Docker

Local mode runs everything in one process, so you never see how work moves between machines. A standalone cluster on Docker shows the real picture on one laptop: a master, several workers, a client that submits jobs, and MinIO as S3-compatible storage that all nodes can read.

![Spark standalone cluster on Docker with a client, a master, two workers and MinIO on one Docker network](spark-standalone-docker.png)

This cluster uses Spark 3.4.1 with Python 3.8 and OpenJDK 17. I used the same images later as the Spark part of a change data capture pipeline.

### Project Layout

```text
spark-standalone/
├── docker-compose.yaml
├── spark/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── spark-defaults.conf
│   ├── spark-master.sh
│   └── spark-worker.sh
└── spark_client/
    ├── Dockerfile
    ├── requirements.txt
    └── examples/
        └── simple_submit.py
```

### Step 1: Build the Spark Base Image

The master and the workers use the same image. It starts from `python:3.8-slim`, installs OpenJDK 17 and some tools, downloads Spark 3.4.1 and adds the jars for S3 access (`hadoop-aws` 3.3.4 with `aws-java-sdk-bundle` 1.12.262) and the PostgreSQL JDBC driver 42.3.5.

Create `spark/Dockerfile`:

```dockerfile
FROM python:3.8-slim

# Install OpenJDK 17
RUN mkdir -p /usr/share/man/man1 && \
    apt-get update && \
    apt-get install -y openjdk-17-jdk && \
    rm -rf /var/lib/apt/lists/*

ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH=$PATH:$JAVA_HOME/bin
RUN echo $JAVA_HOME

# Tools used inside the containers
RUN apt-get update -y && \
    apt-get install -y libzbar-dev bash gcc git libc-dev curl wget vim nano \
        iputils-ping telnet openssh-client net-tools man unzip vim-tiny bc \
        openssh-server thrift-compiler sudo build-essential && \
    apt-get autoremove -y && \
    apt-get clean

# Install Spark
RUN curl -o spark-3.4.1-bin-hadoop3.tgz https://archive.apache.org/dist/spark/spark-3.4.1/spark-3.4.1-bin-hadoop3.tgz && \
    tar -xzvf spark-3.4.1-bin-hadoop3.tgz && \
    mv spark-3.4.1-bin-hadoop3 /opt/spark && \
    rm -rf spark-3.4.1-bin-hadoop3.tgz

# S3 (MinIO) and PostgreSQL jars
RUN curl -o hadoop-aws-3.3.4.jar https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.4/hadoop-aws-3.3.4.jar && \
    curl -o aws-java-sdk-bundle-1.12.262.jar https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.262/aws-java-sdk-bundle-1.12.262.jar && \
    curl -o postgresql-42.3.5.jar https://jdbc.postgresql.org/download/postgresql-42.3.5.jar && \
    mv aws-java-sdk-bundle-1.12.262.jar hadoop-aws-3.3.4.jar postgresql-42.3.5.jar /opt/spark/jars/

ENV SPARK_HOME=/opt/spark
ENV PATH=$PATH:$SPARK_HOME/bin
ENV PATH=$PATH:$SPARK_HOME/sbin
ENV PYTHONPATH=$SPARK_HOME/python3:$SPARK_HOME/python3/lib/py4j-0.10.7-src.zip:$PYTHONPATH
RUN mkdir -p /opt/spark/history
COPY spark-defaults.conf /opt/spark/conf/spark-defaults.conf

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
ADD spark-master.sh spark-worker.sh /
```

The `spark/requirements.txt` file holds the Python packages for the cluster nodes:

```text
numpy==1.21.2
pandas==1.3.3
requests==2.26.0
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

- The Apache download host `dlcdn.apache.org` only keeps current releases. For Spark 3.4.1, use `archive.apache.org` as in the Dockerfile above.
- On an ARM machine (for example Apple Silicon), Debian installs the JDK under `/usr/lib/jvm/java-17-openjdk-arm64`. Change `JAVA_HOME` to that path, otherwise the Spark scripts do not find Java.

{{< /alert >}}

### Step 2: Write the Master and Worker Start Scripts

The master script starts the Spark History Server, adds a host entry for itself and then starts the master process on port 7077 with the web UI on port 8080.

`spark/spark-master.sh`:

```bash
#!/bin/bash

echo "History server is starting ...."

start-history-server.sh

echo "$(hostname -i) spark-master" >> /etc/hosts

/opt/spark/bin/spark-class org.apache.spark.deploy.master.Master --ip 0.0.0.0 --port 7077 --webui-port 8080
```

The worker script checks that the name `spark-master` resolves. If it does not, it stops, so start the master first. Then it registers the worker at the master.

`spark/spark-worker.sh`:

```bash
#!/bin/bash

if ! getent hosts spark-master; then
  sleep 5
  exit 0
fi

/opt/spark/bin/spark-class org.apache.spark.deploy.worker.Worker spark://spark-master:7077 --webui-port 8081
```

### Step 3: Configure spark-defaults.conf

`spark-defaults.conf` sets cluster-wide defaults: event logs for the History Server and the S3A settings that point Spark to MinIO. Below is the part of the file this cluster needs. The full file I used also had S3 keys and Delta Lake catalog settings; I leave them out here because the keys are set inside the application and the image does not include the Delta Lake jars.

`spark/spark-defaults.conf`:

```properties
spark.eventLog.enabled=true
spark.logConf=true
spark.history.fs.logDirectory=/opt/spark/history
spark.eventLog.dir=/opt/spark/history

spark.network.timeout=10000s
spark.sql.sources.partitionOverwriteMode=dynamic
spark.hadoop.fs.s3a.multiobjectdelete.enable=true
spark.hadoop.fs.s3a.impl=org.apache.hadoop.fs.s3a.S3AFileSystem
spark.hadoop.fs.s3a.fast.upload=true
spark.hadoop.fs.s3a.endpoint=http://minio:9000
spark.hadoop.fs.s3a.path.style.access=true
spark.sql.files.ignoreMissingFiles=true
```

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Configuration Parameters:**

- **spark.eventLog.enabled / spark.eventLog.dir**: write application events so the History Server can show finished jobs
- **spark.hadoop.fs.s3a.endpoint**: send all `s3a://` reads and writes to the MinIO container
- **Path-style access** (`fs.s3a.path.style.access`): MinIO uses path-style URLs (`http://minio:9000/bucket/key`)
- **Dynamic partition overwrite** (`partitionOverwriteMode` set to `dynamic`): overwrite only the partitions that a write touches

{{< /alert >}}

### Step 4: Create the Client Image

The client container is where we run `spark-submit`, JupyterLab and the MinIO client `mc`. It starts from the base image, so it has the same Spark version as the cluster.

`spark_client/Dockerfile`:

```dockerfile
FROM spark-base:3.4.1

# Python packages for the client (JupyterLab, PySpark and friends)
COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Install MinIO Client
RUN curl -o mc https://dl.min.io/client/mc/release/linux-amd64/mc && chmod +x mc && mv mc /usr/local/bin/

RUN mc alias set local-minio http://minio:9000 minioadmin minioadmin123 --api S3v4
```

`spark_client/requirements.txt`:

```text
kafka-python==2.0.2
minio==7.1.0
poyo==0.5.0
pytest==6.2.5
pytz==2021.1
requests==2.26.0
pandas==1.3.3
scikit-learn==0.24.2
joblib==1.0.1
pytest-spark==0.6.0
confluent-kafka==1.7.0
psycopg2-binary==2.9.1
SQLAlchemy==1.3.24
Flask-SQLAlchemy==2.5.1
configparser==5.0.2
Jinja2==2.11.3
Werkzeug==1.0.1
jupyterlab==3.2.5
markupsafe==2.0.1
pyspark==3.4.1
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- Keep `pyspark` in the client at the same version as Spark in the cluster (3.4.1 here)
- `mc alias set` stores the MinIO address and the admin keys under the alias `local-minio`, so later `mc` commands are short

{{< /alert >}}

### Step 5: Write docker-compose.yaml

The compose file starts the master, the workers, the client and MinIO on one network called `spark-net`. Each container is limited to 1 CPU and 2 GB of memory. The worker has no fixed container name and maps a port range, so we can start more than one.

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
      - spark-net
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
      - spark-net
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
      - spark-net
    volumes:
      - ./spark_client/examples:/opt/examples
    command: sleep infinity

  # S3 compatible object storage: MinIO
  minio:
    container_name: minio
    deploy:
        resources:
            limits:
              cpus: '1'
              memory: "2g"
    image: "minio/minio:RELEASE.2023-05-04T21-44-30Z"
    volumes:
      - minio:/data
    ports:
      - "9000:9000"
      - "9001:9001"
    networks:
      - spark-net
    environment:
      MINIO_ACCESS_KEY: "minioadmin"
      MINIO_SECRET_KEY: "minioadmin123"
    command: server /data --console-address ":9001"
    healthcheck:
      test: [ "CMD", "curl", "-f", "http://127.0.0.1:9000/minio/health/live" ]
      interval: 30s
      timeout: 20s
      retries: 3

volumes:
  minio:
    driver: local

networks:
  spark-net:
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Checked in December 2026: the open-source MinIO server and client projects are archived. The `mc` download URL in the client Dockerfile now answers `410 Gone`, and the MinIO images may ask for a registry login. If the build or the pull fails, use another S3-compatible object store and keep the same endpoint name, bucket and keys, or use a MinIO image that you already have in your local Docker cache.

{{< /alert >}}

### Step 6: Build and Start the Cluster

Build the base image first, because the client image starts from it. Then build the client and start everything with two workers.

```bash
cd spark-standalone
docker build -t spark-base:3.4.1 ./spark
docker-compose build
docker-compose up --scale spark-worker=2 -d
```

Wait until the MinIO container shows `(healthy)`:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

If you edited the shell scripts on Windows, they may have Windows line endings, and the containers stop with strange errors. Remove the carriage returns before you build:

```bash
sed -i 's/\r$//' spark/spark-master.sh
sed -i 's/\r$//' spark/spark-worker.sh
```

{{< /alert >}}

### Step 7: Prepare MinIO

Our test job reads a CSV file from a MinIO bucket. First connect to the client container:

```bash
docker exec -it spark-client bash
```

Create a user for Spark, give it read and write rights, and create a bucket named `datasets`:

```bash
# Add user spark
mc admin user add local-minio spark spark12345

# Give the spark user read and write rights
mc admin policy attach local-minio readwrite --user spark

# Create a bucket named datasets
mc mb local-minio/datasets
```

For the test, I used a CSV copy of the classic Iris dataset with the header `SepalLengthCm,SepalWidthCm,PetalLengthCm,PetalWidthCm,Species`. Put the file into `spark_client/examples/` on your machine; the compose file mounts that folder at `/opt/examples` in the client. Then upload it and list the bucket:

```bash
mc cp /opt/examples/iris.csv local-minio/datasets
mc ls local-minio/datasets
```

You can also check the bucket in the MinIO Console at `http://localhost:9001` (user `minioadmin`, password `minioadmin123`).

### Step 8: Submit the First Application

The test application reads the CSV file from MinIO with the `s3a://` scheme and shows the first rows. It sets the S3 keys of the `spark` user at runtime and sleeps for 30 seconds before it stops, so we have time to look at the web UIs.

`spark_client/examples/simple_submit.py`:

```python
import time
from pyspark.sql import SparkSession, functions as F
from pyspark import SparkContext

accessKeyId = 'spark'
secretAccessKey = 'spark12345'

# create a SparkSession
spark = SparkSession.builder.appName("Spark Example MinIO").getOrCreate()


def load_config(spark_context: SparkContext):
    spark_context._jsc.hadoopConfiguration().set('fs.s3a.access.key', accessKeyId)
    spark_context._jsc.hadoopConfiguration().set('fs.s3a.secret.key', secretAccessKey)
    spark_context._jsc.hadoopConfiguration().set('fs.s3a.path.style.access', 'true')
    spark_context._jsc.hadoopConfiguration().set('fs.s3a.impl', 'org.apache.hadoop.fs.s3a.S3AFileSystem')
    spark_context._jsc.hadoopConfiguration().set('fs.s3a.endpoint', 'http://minio:9000')

load_config(spark.sparkContext)

df = spark.read.format('csv').option('header', 'true') \
    .load('s3a://datasets/iris.csv')

df.select(df.columns[:5]).show()
time.sleep(30)

spark.stop()
```

Submit it from the client container to the master:

```bash
spark-submit --master spark://spark-master:7077 /opt/examples/simple_submit.py
```

After a short while, the first rows appear:

```text
+-------------+------------+-------------+------------+-----------+
|SepalLengthCm|SepalWidthCm|PetalLengthCm|PetalWidthCm|    Species|
+-------------+------------+-------------+------------+-----------+
|          5.1|         3.5|          1.4|         0.2|Iris-setosa|
|          4.9|         3.0|          1.4|         0.2|Iris-setosa|
|          4.7|         3.2|          1.3|         0.2|Iris-setosa|
|          4.6|         3.1|          1.5|         0.2|Iris-setosa|
|          5.0|         3.6|          1.4|         0.2|Iris-setosa|
...
+-------------+------------+-------------+------------+-----------+
only showing top 20 rows
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The driver runs in `spark-client`, the executors run on the two workers
- The executors read the file from MinIO over S3A, so every node sees the same data
- The S3 keys in the code are fine for a lab; in real projects, pass them as environment variables or secrets

{{< /alert >}}

### Step 9: Open the Web UIs

While the job sleeps, open the web UIs in your browser:

| UI | URL | What you see |
|---|---|---|
| Spark Master | `http://localhost:8080` | Workers, cores, memory and running applications |
| Application UI | `http://localhost:4041` | Jobs, stages and executors of the running app (the client maps its port 4040 to 4041) |
| Spark History Server | `http://localhost:18080` | Finished applications from the event log on the master |
| Worker UIs | host ports 8081 to 8089 | One port per worker container |
| MinIO Console | `http://localhost:9001` | Buckets and objects |

### Step 10: Use JupyterLab in the Client

For interactive work, start JupyterLab inside the client container:

```bash
docker exec -it spark-client bash
jupyter lab --ip 0.0.0.0 --port 8888 --allow-root
```

Copy the URL with the token from the log into your browser. In a notebook, connect to the cluster with `SparkSession.builder.master("spark://spark-master:7077")`.

When you are done, close the notebook, exit the container and stop the cluster:

```bash
docker-compose down
```

## 🐘 A Short Note on YARN

If you followed the [Hadoop article](../20240509-hadoop-deploy/#yarn-operations), you already have a YARN cluster, and we started `pyspark --master yarn` there. The cluster image has Spark under `/usr/local/spark`. To use it from a notebook, add the port mapping `"8888:8888"` to the `cluster-master` service in that compose file, then install JupyterLab and `findspark` inside the master container:

```bash
docker exec -it cluster-master bash
apt update
apt install -y python3-pip
python3 -m pip install --upgrade pip
python3 -m pip install jupyterlab findspark
```

Then create the session with `yarn` as the master:

```python
import findspark
findspark.init("/usr/local/spark")
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("Spark YARN Example") \
    .master("yarn") \
    .enableHiveSupport() \
    .getOrCreate()
```

`enableHiveSupport()` lets Spark use the Hive tables from the [Hive article](../20240601-hive/). The application then appears in the YARN ResourceManager UI on port 8088.

## ☸️ Option 3: Spark on Kubernetes

Kubernetes can also be the cluster manager. Spark asks the Kubernetes API for executor pods, runs the tasks in them and deletes them when the application ends. I tested this on my Mac with the Homebrew Spark 3.5.0 from Option 1 and a local single-node Kubernetes cluster.

### Step 1: Check the Cluster

```bash
kubectl cluster-info
```

```text
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/https:metrics-server:https/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

The control plane address (`https://127.0.0.1:6443`) becomes the master URL: `k8s://https://127.0.0.1:6443`.

### Step 2: Build the Spark Container Images

Executor pods need a container image with Spark and Python. Spark ships a helper script, `docker-image-tool.sh`, that builds these images from your local Spark install. Run it from the Homebrew Spark folder and pass the Python Dockerfile with `-p`:

```bash
cd /opt/homebrew/Cellar/apache-spark/3.5.0
./bin/docker-image-tool.sh -t v3.5.0 -p libexec/kubernetes/dockerfiles/spark/bindings/python/Dockerfile build
```

The script builds a JVM image `spark` and a Python image `spark-py` with the tag `v3.5.0`:

```bash
docker images | grep spark
```

```text
spark-py                                                 v3.5.0                                      524fb145aba0   9 seconds ago    999MB
spark                                                    v3.5.0                                      9046d9e246ef   29 minutes ago   657MB
...
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The images are built from the same Spark install that runs `spark-submit`, so the driver and the executors use the same Spark version
- The `spark-py` image adds Python and PySpark on top of the `spark` image

{{< /alert >}}

### Step 3: Write the Application

The test application creates a DataFrame with one million rows, adds two columns, counts the rows and prints a part of the data. The 30-second sleep keeps the executor pod alive long enough to watch it.

```bash
mkdir -p ~/spark-on-k8s
cd ~/spark-on-k8s

cat<<EOF | tee spark_on_k8s_app.py
from pyspark.sql import SparkSession, functions as F
from pyspark import SparkContext, SparkConf
from pyspark.sql.types import *
import os, time

spark = SparkSession.builder \
.appName("Spark on K8s") \
.getOrCreate()

df = spark.range(1000000).withColumn("plus_10", F.col("id") + 10).withColumn("plus_20", F.col("id") + 20)

print("*******************************")

print(df.count())

df.printSchema()

df.show(100)

time.sleep(30)

print("Spark is shutting down.")

spark.stop()
EOF
```

### Step 4: Build the Application Image

The application image starts from the `spark-py` base image we just built and copies the script into it:

```dockerfile
FROM spark-py:v3.5.0
USER root
WORKDIR /app
COPY spark_on_k8s_app.py .
```

```bash
docker build -t spark-k8s-app:1.0 .
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

We will start the pods with `imagePullPolicy=Never`, so the image must already exist where Kubernetes runs its containers. On Colima and Docker Desktop, Kubernetes uses the same Docker image store as your shell. On Minikube, run `eval $(minikube docker-env)` before `docker build`, so the image is built inside the Minikube node.

{{< /alert >}}

### Step 5: Submit in Client Mode

In client mode, the driver runs on the laptop and only the executors run as pods. The `local://` path points to the script on the machine that runs the driver.

```bash
cd /opt/homebrew/Cellar/apache-spark/3.5.0
./bin/spark-submit \
    --master k8s://https://127.0.0.1:6443 \
    --deploy-mode client \
    --name pyspark-on-k8s \
    --conf spark.executor.instances=1 \
    --conf spark.kubernetes.container.image=spark-k8s-app:1.0 \
    --conf spark.kubernetes.container.image.pullPolicy=Never \
    local://$HOME/spark-on-k8s/spark_on_k8s_app.py
```

### Step 6: Fix the BouncyCastle Error

My first run failed with this error:

```text
Caused by: io.fabric8.kubernetes.client.KubernetesClientException: JcaPEMKeyConverter is provided by BouncyCastle, an optional dependency. To use support for EC Keys you must explicitly add this dependency to classpath.
```

Spark talks to Kubernetes with the fabric8 client. My kubeconfig uses EC (elliptic curve) keys, and the fabric8 client needs the BouncyCastle libraries to read them. Spark does not ship these jars, so we download them with Maven and copy them into `$SPARK_HOME/jars`:

```bash
brew install maven
mvn dependency:get -DremoteRepositories=https://repo1.maven.org/maven2/ \
                   -DgroupId=org.bouncycastle -DartifactId=bcpkix-jdk15on -Dversion=1.70 \
                   -Dtransitive=true

cp ~/.m2/repository/org/bouncycastle/bcpkix-jdk15on/1.70/bcpkix-jdk15on-1.70.jar $SPARK_HOME/jars
cp ~/.m2/repository/org/bouncycastle/bcprov-jdk15on/1.70/bcprov-jdk15on-1.70.jar $SPARK_HOME/jars
cp ~/.m2/repository/org/bouncycastle/bcutil-jdk15on/1.70/bcutil-jdk15on-1.70.jar $SPARK_HOME/jars
```

With `-Dtransitive=true`, Maven also downloads `bcprov` and `bcutil`, which `bcpkix` needs. After copying the three jars, run the same `spark-submit` command again.

### Step 7: Watch the Executor Pod

While the application runs, list the pods. The last line is our executor pod:

```bash
kubectl get pods -A
```

```text
NAMESPACE     NAME                                      READY   STATUS             RESTARTS         AGE
kube-system   coredns-6799fbcd5-sn2wg                   1/1     Running            22 (90m ago)     30d
kube-system   local-path-provisioner-84db5d44d9-hx5wd   1/1     Running            43 (10m ago)     30d
kube-system   metrics-server-67c658944b-s6cqk           1/1     Running            43 (10m ago)     30d
...
default       pyspark-on-k8s-b9bada8d65c8241a-exec-1    1/1     Running            0                12s
```

As soon as the application finishes, Spark deletes the executor pod.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `spark.executor.instances=1` asks for one executor pod; raise it to scale out
- The pod name starts with the application name (`pyspark-on-k8s`) and ends with `exec-<number>`
- In client mode, the laptop must stay online until the job ends, because the driver runs there

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

For jobs that run every day, `--deploy-mode cluster` starts the driver as a pod too, so nothing depends on your laptop. Another option is the [Spark Operator](https://github.com/kubeflow/spark-operator): you install it with Helm and describe each job as a `SparkApplication` resource in YAML, which fits well into GitOps workflows. The [Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html) page lists all the `spark.kubernetes.*` settings.

{{< /alert >}}

## 📊 Which Option Should You Use?

| Need | Local | Standalone on Docker | YARN | Kubernetes |
|---|---|---|---|---|
| Fast start for learning | ✅ | ⚠️ | ❌ | ❌ |
| See driver, executors and workers | ⚠️ | ✅ | ✅ | ✅ |
| Shared storage for all nodes | ❌ | ✅ (MinIO) | ✅ (HDFS) | ⚠️ (bring your own) |
| Uses an existing Hadoop cluster | ❌ | ❌ | ✅ | ❌ |
| Container images per application | ❌ | ⚠️ | ❌ | ✅ |

For the next articles, the local install is enough. When we submit packaged applications and work with MinIO, the standalone cluster on Docker is the better playground.

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Match versions**: use the same Spark and PySpark version on the client and in the cluster images
2. **Pin everything**: image tags, Spark version and jar versions, so a rebuild gives the same cluster
3. **Keep keys out of code**: use environment variables, Kubernetes secrets or a secret store instead of keys in scripts
4. **Set resource limits**: give every container or pod explicit CPU and memory limits
5. **Keep event logs**: write them to shared storage so the History Server can show finished jobs
6. **Use cluster mode for scheduled jobs**: the driver should not depend on a laptop or a shell session

{{< /alert >}}

## 🎯 Summary

We deployed Apache Spark in three ways and saw what changes between them:

- ✅ **Local mode on a Mac**: Homebrew Spark 3.5.0, Java 11, conda Python 3.12 and Jupyter
- ✅ **Standalone cluster on Docker**: a Spark 3.4.1 master, two workers, a client and MinIO, and a first job that reads from S3
- ✅ **YARN**: the same PySpark code on the Hadoop cluster from the earlier article
- ✅ **Kubernetes**: container images from `docker-image-tool.sh`, `spark-submit` in client mode, and the BouncyCastle fix for EC keys

In the [next article](../20240606-spark-cleanup-data/), we will use the local setup to clean a dirty dataset with PySpark.

## 📚 Related Articles

- [Hadoop Cluster Deployment and Operations](../20240509-hadoop-deploy/)
- [Deploy Multi-Node Kafka Cluster on Kubernetes with KRaft Mode](../20240602-kafka-deploy/)
- [Clean Up Dirty Data with PySpark](../20240606-spark-cleanup-data/)
- [Spark DataFrame Operations on a Multi-Table Retail Dataset](../20240607-spark-dataframe/)
- [Submitting a PySpark Application with spark-submit](../20240608-spark-submit/)
- [Optimizing Spark Applications: Joins, Caching, Partitions and AQE](../20240609-spark-optimization/)
- [Spark Structured Streaming Hands On: From Kafka to Kafka](../20240609-spark-streaming/)

If you have questions about running Spark locally, on Docker or on Kubernetes, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
