---
title: "Apache Airflow Introduction: An Hourly Pipeline from Nginx to MinIO"
summary: "Build a first Apache Airflow pipeline: an nginx web server publishes one sales file per hour, an hourly DAG downloads the new file and stores it in a MinIO bucket, with retries, run history and logs in the Airflow UI."
description: "Step by step guide to run Apache Airflow 2.7.1 with PostgreSQL 15 and MinIO on Docker Compose, serve hourly CSV files with nginx, write a PythonOperator DAG that copies each file to a MinIO bucket, test it from the CLI, and fix the logical date, missing file and credentials details."
categories: ["Airflow", "Docker", "Data Engineering"]
tags: ["tutorial", "airflow", "dag", "pythonoperator", "nginx", "minio", "docker-compose", "scheduling", "object-storage"]
date: 2024-06-09
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Apache Airflow Introduction: An Hourly Pipeline from Nginx to MinIO

In the Spark articles, we started every job by hand: we ran a notebook cell, called `spark-submit` or started a streaming query. Real data platforms do not work like that. A shop system exports a new sales file every hour, a partner drops a report every night, and someone must pick up each file on time, store it in the right place, try again when the network fails, and show what happened when something goes wrong. A cron job on one server can start a script, but it does not keep a run history, it does not retry, and it does not show the logs of last Tuesday 15:00 in a web page.

This is the job of a workflow orchestrator. In this article, we will build a first pipeline with Apache Airflow. An nginx web server publishes one CSV file per hour, an hourly Airflow DAG downloads the new file and uploads it to a MinIO bucket, and the Airflow UI shows every run, every retry and every log line. After the first working version, we will look at three details in the DAG that are worth fixing before a pipeline like this runs every hour for real.

## 🎯 What We Will Cover

- **The architecture**: nginx on the host, Airflow, PostgreSQL and MinIO on Docker
- **Airflow in five minutes**: DAGs, tasks, operators, the scheduler and the logical date
- **The data**: hourly supermarket sales files
- **Nginx**: serve the files over HTTP with a Homebrew install
- **Docker Compose**: start Airflow 2.7.1, PostgreSQL 15 and MinIO
- **The DAG**: a `PythonOperator` that downloads a file and uploads it to MinIO
- **Three details worth fixing**: the logical date, a missing file, and the credentials
- **Testing**: list, test and trigger the DAG, then check the bucket

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- Docker with Docker Compose, and at least 4 GB of memory for Docker (the official Airflow compose file checks for this)
- A web server on the host. I used nginx from [Homebrew](https://formulae.brew.sh/formula/nginx) on a Mac; any web server that serves a folder works
- Basic MinIO knowledge. We used MinIO in the [Spark deployment article](../20240605-spark-deploy/#step-7-prepare-minio); read the MinIO note in its Docker Compose step first, because the open-source MinIO project is archived now
- Basic Python knowledge

{{< /alert >}}

## 🏗️ The Architecture

The pipeline has three parts. Nginx runs on the host and serves a folder with hourly CSV files. Airflow runs in Docker with its web server, its scheduler and a PostgreSQL database for its metadata. MinIO runs in the same Docker network and keeps the copied files in a bucket.

![Nginx serves hourly files on port 8081, an hourly Airflow DAG downloads the file with HTTP GET and uploads it to the MinIO bucket raw-data; PostgreSQL keeps the Airflow metadata and the Airflow UI on port 8080 shows runs and logs](nginx-airflow-minio-flow.png)

| Component | Runs on | Port | Role |
|---|---|---|---|
| nginx | The host (Homebrew) | 8081 | Serves `/data/hour_HH_supermarket_sales.csv` |
| Airflow web server | Docker | 8080 | UI: unpause, trigger, logs |
| Airflow scheduler | Docker | 8974 (health check only) | Creates DAG runs and runs the tasks |
| PostgreSQL 15 | Docker | 5432 (inside the network) | Airflow metadata: DAG runs, task states |
| MinIO | Docker | 9000 (S3 API), 9001 (console) | Stores the files in the bucket `raw-data` |

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The containers reach MinIO by its service name, `minio:9000`, because they share a Docker network
- Nginx is not in Docker, so the containers reach it by the IP address of the host
- Nginx listens on 8081, because the Airflow web server already uses 8080

{{< /alert >}}

## 🧭 Airflow in Five Minutes

Airflow is a platform to author, schedule and monitor workflows as Python code. A workflow is a **DAG** (directed acyclic graph): a set of **tasks** with dependencies between them. Each task is an instance of an **operator**, for example a `BashOperator` that runs a shell command or a `PythonOperator` that calls a Python function.

The main components:

- **Web server**: the UI, where we unpause and trigger DAGs and read task logs
- **Scheduler**: reads the DAG files, creates DAG runs when they are due, and hands the tasks to the executor
- **Executor and workers**: run the tasks. With the `LocalExecutor`, the scheduler container runs them as local processes
- **Metadata database**: stores the DAG runs, the task states and the settings (PostgreSQL in our setup)

A few scheduling terms matter for our DAG:

| Term | Meaning |
|---|---|
| Data interval | The time range a run is responsible for. An hourly DAG has intervals like 15:00 to 16:00 |
| Logical date | The start of the data interval (called `execution_date` in older code). The run for 15:00 to 16:00 has the logical date 15:00 and starts after 16:00 |
| `catchup` | When `True`, Airflow creates runs for all past intervals since `start_date`. When `False`, only the latest one |
| `retries`, `retry_delay` | How often and after how long Airflow runs a failed task again |

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

The logical date is not the time the run starts. A scheduled run starts at the **end** of its interval, and its logical date is the **start** of it. We will come back to this in Step 5, because our DAG builds the file name from this date.

{{< /alert >}}

## 📋 The Data

The source system writes one CSV file per hour of the day, named `hour_HH_supermarket_sales.csv`, for example `hour_15_supermarket_sales.csv` for the sales between 15:00 and 15:59. The rows are supermarket sales from three branches in three cities (Yangon, Mandalay and Naypyitaw), with sale dates from January to March 2019. Each file has 18 columns; the last column, `hour`, holds the hour of the sale.

```bash
head -3 hour_15_supermarket_sales.csv
```

```text
invoice_id,branch,city,customer_type,gender,product_line,unit_price,quantity,tax5%,Total,Date,Time,Payment,cogs,gross_margin_percentage,gross_income,rating,hour
319-50-3348,B,Mandalay,Normal,Female,Home and lifestyle,40.3,2,4.03,84.63,3/11/2019,15:30,Ewallet,80.6,4.761904762,4.03,4.4,15
649-29-6775,B,Mandalay,Normal,Male,Fashion accessories,33.52,1,1.676,35.196,2/8/2019,15:31,Cash,33.52,4.761904762,1.676,6.7,15
```

The file for hour 15 has 102 sales rows plus the header. The content does not matter much for the pipeline: Airflow copies the file as it is. What matters is the name, because the DAG must find the right file for each hour.

## 🌐 Step 1: Serve the Files with Nginx

The web server stands for the source system. On a Mac, nginx from Homebrew is enough:

```bash
brew install nginx
```

Homebrew puts the document root at `/opt/homebrew/var/www` and the configuration at `/opt/homebrew/etc/nginx/nginx.conf`. It also sets the default port to 8080, so that nginx can run without `sudo`. Port 8080 is the port of the Airflow web server, so we move nginx to 8081. Open `/opt/homebrew/etc/nginx/nginx.conf` and change the `listen` line of the default `server` block:

```text
server {
    listen       8081;
    server_name  localhost;
    ...
}
```

Create a `data` folder in the document root and copy the hourly files into it:

```bash
mkdir -p /opt/homebrew/var/www/data
cp hour_*_supermarket_sales.csv /opt/homebrew/var/www/data/
```

Check the configuration, start nginx as a background service and request one file:

```bash
nginx -t
brew services start nginx
curl -I http://localhost:8081/data/hour_15_supermarket_sales.csv
```

An `HTTP/1.1 200 OK` status line means the file is served. A `404` means the file name or the folder is wrong.

The Airflow containers cannot use `localhost` to reach nginx, because inside a container `localhost` is the container itself. They need the IP address of the host in the local network. On a Mac, this command prints it for the Wi-Fi interface:

```bash
ipconfig getifaddr en0
```

Inside the Airflow containers, `localhost` is the container itself, so the DAG must use the LAN address of the host that runs nginx. It is shown here as `<host-ip>`, so the base URL for the DAG is `http://<host-ip>:8081/data`.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

With Docker Desktop, containers can also reach the host with the name `host.docker.internal`, for example `http://host.docker.internal:8081/data`. This name does not change when the host gets a new IP address from the router.

{{< /alert >}}

## 🐳 Step 2: Start Airflow and MinIO with Docker Compose

### Project Layout

Airflow reads the DAG files from a folder that we mount into the containers. Create this layout:

```text
airflow-minio/
├── docker-compose.yaml
├── .env
└── airflow/
    ├── dags/
    │   └── nginx_to_minio_dag.py
    ├── logs/
    ├── config/
    └── plugins/
```

```bash
mkdir -p airflow-minio/airflow/{dags,logs,config,plugins}
cd airflow-minio
echo "AIRFLOW_UID=$(id -u)" > .env
```

The `AIRFLOW_UID` variable makes the files that Airflow writes into `logs/` belong to your user on Linux. On a Mac, it only removes a warning.

### The Compose File

The compose file below is based on the official Airflow compose file for Airflow 2.7.1. I kept the services this pipeline needs: PostgreSQL, the Airflow init job, the web server, the scheduler and MinIO. I also removed the resource checks of the official init script to keep the file short. The MinIO credentials are examples; use your own.

```yaml
version: '3.8'

x-airflow-common:
  &airflow-common
  image: ${AIRFLOW_IMAGE_NAME:-apache/airflow:2.7.1}
  environment:
    &airflow-common-env
    AIRFLOW__CORE__EXECUTOR: LocalExecutor
    AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    AIRFLOW__CORE__LOAD_EXAMPLES: 'false'
    _PIP_ADDITIONAL_REQUIREMENTS: 'minio'
  volumes:
    - ./airflow/dags:/opt/airflow/dags
    - ./airflow/logs:/opt/airflow/logs
    - ./airflow/config:/opt/airflow/config
    - ./airflow/plugins:/opt/airflow/plugins
  user: "${AIRFLOW_UID:-50000}:0"
  networks:
    - airflow-net
  depends_on:
    &airflow-common-depends-on
    postgres:
      condition: service_healthy

services:
  postgres:
    image: postgres:15
    container_name: postgres
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - postgres-db-volume:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "airflow"]
      interval: 10s
      retries: 5
      start_period: 5s
    restart: always
    networks:
      - airflow-net

  airflow-init:
    <<: *airflow-common
    container_name: airflow-init
    command: version
    environment:
      <<: *airflow-common-env
      _AIRFLOW_DB_UPGRADE: 'true'
      _AIRFLOW_WWW_USER_CREATE: 'true'
      _AIRFLOW_WWW_USER_USERNAME: airflow
      _AIRFLOW_WWW_USER_PASSWORD: airflow

  airflow-webserver:
    <<: *airflow-common
    command: webserver
    container_name: airflow-webserver
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "--fail", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 30s
    restart: always
    depends_on:
      <<: *airflow-common-depends-on
      airflow-init:
        condition: service_completed_successfully

  airflow-scheduler:
    <<: *airflow-common
    command: scheduler
    container_name: airflow-scheduler
    healthcheck:
      test: ["CMD", "curl", "--fail", "http://localhost:8974/health"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 30s
    restart: always
    depends_on:
      <<: *airflow-common-depends-on
      airflow-init:
        condition: service_completed_successfully

  minio:
    image: minio/minio:RELEASE.2023-06-02T23-17-26Z
    container_name: minio
    restart: always
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin123
    command: server /data --console-address ':9001' --address ':9000'
    volumes:
      - minio:/data
    networks:
      - airflow-net

volumes:
  postgres-db-volume:
  minio:

networks:
  airflow-net:
    driver: bridge
```

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Configuration Parameters:**

- **`x-airflow-common`**: a YAML anchor with the image, the settings and the volumes that the three Airflow services share
- **`AIRFLOW__CORE__EXECUTOR: LocalExecutor`**: runs the tasks as processes in the scheduler container, no Redis or Celery workers needed
- **`AIRFLOW__DATABASE__SQL_ALCHEMY_CONN`**: the metadata database connection to the `postgres` service
- **`_PIP_ADDITIONAL_REQUIREMENTS: 'minio'`**: installs the MinIO Python client when a container starts, because our DAG imports it. The `requests` library is already in the image
- **`airflow-init`**: upgrades the metadata database, creates the UI user `airflow` with the password `airflow`, prints the version and exits
- **`service_completed_successfully`**: the web server and the scheduler wait until the init job has finished

{{< /alert >}}

### Start the Stack

Run the init job first, then start everything:

```bash
docker compose up -d airflow-init
docker compose up -d
```

List the containers and their status:

```bash
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}"
```

After a minute, `airflow-webserver` and `airflow-scheduler` should report `(healthy)`, and `postgres` and `minio` should be up. The `airflow-init` container does not appear, because it exits after its work.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Trap:**

If the Airflow services keep restarting with `ValueError: Unable to configure handler 'processor'`, the containers cannot write into the mounted folders. Give them to the Airflow user (UID 50000 by default) and start again:

```bash
cd airflow/
sudo chown 50000:0 dags logs plugins
cd ..
docker compose up -d
```

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The standalone Spark cluster from the [Spark deployment article](../20240605-spark-deploy/) also publishes port 8080 (the Spark master UI). Stop that stack first, or change one of the published ports, before you start both on the same machine.

{{< /alert >}}

Open the Airflow UI at `http://localhost:8080` and log in with `airflow` / `airflow`. Open the MinIO Console at `http://localhost:9001` and log in with the root user from the compose file.

## 🪣 Step 3: Prepare MinIO

The DAG creates the bucket when it does not exist, so MinIO needs no preparation for a first test. For anything longer than a test, do not give Airflow the root user. In the MinIO Console, create an access key under **Access Keys** and download it. MinIO writes it as a small `credentials.json` file in this format (the values below are placeholders):

```json
{
  "url": "http://127.0.0.1:9000",
  "accessKey": "<your-access-key>",
  "secretKey": "<your-secret-key>",
  "api": "s3v4",
  "path": "auto"
}
```

Keep this file out of Git and out of the `dags/` folder, because everything in `dags/` is readable by every Airflow component. In Step 5, we will move the keys into Airflow Variables.

## 🛠️ Step 4: Write the DAG

Save the following file as `airflow/dags/nginx_to_minio_dag.py`. This is the first working version of my DAG. Only the credentials and the bucket name are changed to match the compose file above.

```python
from datetime import datetime, timedelta
import os
import requests
from io import BytesIO  # Import BytesIO
from airflow import DAG
from airflow.operators.python_operator import PythonOperator
from minio import Minio
from minio.error import S3Error

# Define your MinIO credentials and bucket name
MINIO_URL = 'minio:9000'  # Change to your MinIO instance URL
MINIO_ACCESS_KEY = 'minioadmin'  # Change to your access key
MINIO_SECRET_KEY = 'minioadmin123'  # Change to your secret key
BUCKET_NAME = 'raw-data'

# NGINX server details
NGINX_URL = 'http://<host-ip>:8081/data'

def download_and_upload_to_minio(ds, **kwargs):
    # Determine file name based on execution date
    execution_date = kwargs['execution_date']
    hour_to_process = execution_date.hour - 1  # Files are named based on the previous hour
    file_name = f"hour_{hour_to_process:02}_supermarket_sales.csv"
    download_url = f"{NGINX_URL}/{file_name}"

    # Initialize MinIO client
    minio_client = Minio(
        MINIO_URL,
        access_key=MINIO_ACCESS_KEY,
        secret_key=MINIO_SECRET_KEY,
        secure=False  # Set to True if your MinIO server uses SSL
    )

    # Ensure the bucket exists
    if not minio_client.bucket_exists(BUCKET_NAME):
        minio_client.make_bucket(BUCKET_NAME)

    # Download file
    response = requests.get(download_url)
    if response.status_code == 200:
        # If file exists, convert bytes to a file-like object
        data_file = BytesIO(response.content)
        # Upload to MinIO
        object_name = f"supermarket_sales/{ds}/{file_name}"
        minio_client.put_object(
            BUCKET_NAME,
            object_name,
            data_file,
            length=len(response.content),
            content_type='application/csv'
        )
        print(f"Uploaded {file_name} to {BUCKET_NAME}/{object_name}")
    else:
        print(f"No data for {file_name}, skipping upload.")

default_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'start_date': datetime(2023, 3, 12),
    'email_on_failure': False,
    'email_on_retry': False,
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    'nginx_to_minio',
    default_args=default_args,
    description='A DAG to transfer files from NGINX to MinIO',
    schedule_interval=timedelta(hours=1),
    catchup=False,  # Set to True if you want to backfill
)

t1 = PythonOperator(
    task_id='download_and_upload',
    provide_context=True,
    python_callable=download_and_upload_to_minio,
    dag=dag,
)

t1
```

Let us walk through it.

### The Task Function

`download_and_upload_to_minio` does the whole job in one task:

1. It builds the file name from the date of the run, for example `hour_15_supermarket_sales.csv`
2. It creates a MinIO client for `minio:9000`. `secure=False` means plain HTTP, which is fine inside a local Docker network
3. It creates the bucket if it does not exist yet
4. It downloads the file from nginx with `requests.get`
5. If nginx answers `200`, it wraps the bytes in a `BytesIO` object and uploads them with `put_object`. `put_object` needs the length of the data, so we pass `len(response.content)`
6. If nginx answers anything else, it prints a message and ends

The object name `supermarket_sales/{ds}/{file_name}` puts the files of one day into one folder. `ds` is the logical date as `YYYY-MM-DD`, so the files land under paths like `raw-data/supermarket_sales/2024-06-09/hour_15_supermarket_sales.csv`. A date folder like this keeps the bucket tidy and makes it easy for a later Spark job to read one day.

### The Default Arguments

`default_args` are applied to every task of the DAG:

| Argument | Value | Effect |
|---|---|---|
| `owner` | `airflow` | Shown in the UI, used for filtering |
| `depends_on_past` | `False` | A run does not wait for the same task in the previous run |
| `start_date` | 12 March 2023 | The first possible data interval |
| `email_on_failure`, `email_on_retry` | `False` | No e-mails (no SMTP server in this setup) |
| `retries` | `1` | A failed task runs one more time |
| `retry_delay` | 5 minutes | The wait before the retry |

### The DAG and the Operator

`schedule_interval=timedelta(hours=1)` creates one run per hour. With `catchup=False`, Airflow does not create the thousands of hourly runs between the `start_date` in 2023 and today; it only schedules the latest interval when we unpause the DAG. The `PythonOperator` calls our function and passes the run context (`ds`, `execution_date` and more) as keyword arguments.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- One task is enough here: download and upload belong together, and a retry repeats both
- The bucket check makes the first run work on an empty MinIO
- The date folder in the object name comes from the logical date, not from the wall clock
- `catchup=False` is important when the `start_date` is far in the past

{{< /alert >}}

## ⚠️ Step 5: Three Details Worth Fixing

The DAG above works, and it is a good first version. Before such a DAG runs every hour for a long time, three details deserve a second look.

### Detail 1: Which Hour Does a Run Pick?

The function takes `execution_date.hour - 1`, with the idea that each run picks the file of the previous hour. That is true for a manual trigger, but not for a scheduled run, because the logical date of a scheduled run is already the start of the hour that just ended:

| Run | Logical date | Interval start | Old code picks | New code picks |
|---|---|---|---|---|
| Scheduled, 15:00 to 16:00 (starts after 16:00) | 15:00 | 15:00 | hour 14 | hour 15 |
| Manual, at 16:20 | 16:20 | 15:20 | hour 15 | hour 15 |
| Scheduled, 00:00 to 01:00 | 00:00 | 00:00 | hour `-1` | hour 00 |

The old code uses `execution_date.hour - 1`, and the new code uses `data_interval_start.hour`.

So a scheduled run picks a file one hour older than the interval it belongs to, and the run right after midnight asks for `hour_-1_supermarket_sales.csv`, which never exists. In Airflow 2.7, the run context also has `data_interval_start`. For an hourly `timedelta` schedule, a manual run gets an interval that ends at the trigger time and starts one hour earlier, so `data_interval_start.hour` picks the previous hour in both cases. It also returns 23 for the last hour of the day instead of a negative number.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Airflow passes all dates in UTC by default. If the source system names its files by local time, convert the date to that time zone before you build the file name, or the DAG will look for the wrong hour.

{{< /alert >}}

### Detail 2: A Missing File Ends as Success

When nginx answers `404`, the function prints `No data for ...` and returns normally. Airflow marks the task as **success**, so the run looks fine in the UI, and the retry never happens. Nobody notices that a file is missing. There are two better options:

- Raise `AirflowSkipException`: the task becomes **skipped**, which says "nothing to do" clearly
- Raise an error: the task **fails**, and Airflow retries it after `retry_delay`, which helps when the file arrives a few minutes late

For a network error, the original code already fails, because `requests.get` raises an exception and Airflow retries the task. A `timeout` on the request makes sure a hanging web server does not block the task forever.

### Detail 3: Credentials and Old Airflow 1 Style

The keys are written in the DAG file, and the file is readable by every Airflow component and often ends up in Git. Airflow has Variables and Connections for this. Store the keys of the access key from Step 3 as Variables:

```bash
docker exec -it airflow-scheduler airflow variables set minio_access_key '<your-access-key>'
docker exec -it airflow-scheduler airflow variables set minio_secret_key '<your-secret-key>'
```

The DAG also uses a few Airflow 1 forms that Airflow 2.7 still accepts with a deprecation warning:

| Old form | Airflow 2 form |
|---|---|
| `from airflow.operators.python_operator import PythonOperator` | `from airflow.operators.python import PythonOperator` |
| `provide_context=True` | Not needed: the context is always passed to `**kwargs` |
| `kwargs['execution_date']` | `logical_date` or `data_interval_start` |
| `schedule_interval=...` | `schedule=...` |

### The Improved DAG

Here is a version with the three details fixed. I wrote it after the first version, and it is shown without a run output. Save it as a second file, for example `airflow/dags/nginx_to_minio_v2_dag.py`, so the first DAG keeps its history.

```python
from datetime import datetime, timedelta
from io import BytesIO

import requests
from airflow import DAG
from airflow.exceptions import AirflowSkipException
from airflow.models import Variable
from airflow.operators.python import PythonOperator
from minio import Minio

NGINX_URL = "http://<host-ip>:8081/data"
BUCKET_NAME = "raw-data"


def download_and_upload_to_minio(ds, data_interval_start, **kwargs):
    file_name = f"hour_{data_interval_start.hour:02d}_supermarket_sales.csv"
    response = requests.get(f"{NGINX_URL}/{file_name}", timeout=30)
    if response.status_code == 404:
        raise AirflowSkipException(f"No data for {file_name}")
    response.raise_for_status()

    minio_client = Minio(
        "minio:9000",
        access_key=Variable.get("minio_access_key"),
        secret_key=Variable.get("minio_secret_key"),
        secure=False,
    )
    if not minio_client.bucket_exists(BUCKET_NAME):
        minio_client.make_bucket(BUCKET_NAME)

    object_name = f"supermarket_sales/{ds}/{file_name}"
    minio_client.put_object(
        BUCKET_NAME,
        object_name,
        BytesIO(response.content),
        length=len(response.content),
        content_type="text/csv",
    )
    print(f"Uploaded {file_name} to {BUCKET_NAME}/{object_name}")


with DAG(
    "nginx_to_minio_v2",
    start_date=datetime(2024, 6, 1),
    schedule=timedelta(hours=1),
    catchup=False,
    default_args={"retries": 1, "retry_delay": timedelta(minutes=5)},
    description="Copy the hourly sales file from nginx to MinIO",
) as dag:
    PythonOperator(
        task_id="download_and_upload",
        python_callable=download_and_upload_to_minio,
    )
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The file name comes from `data_interval_start`, so each scheduled run copies the file of its own interval
- A missing file makes the task **skipped**; any other HTTP error makes it **fail** and retry
- The keys come from Airflow Variables at run time, not from the DAG file
- `text/csv` is the registered media type for CSV files
- The `with DAG(...)` block assigns the operator to the DAG without `dag=dag`

{{< /alert >}}

## ▶️ Step 6: Run and Test the DAG

### List the DAGs

The scheduler scans the `dags/` folder every few minutes. Check that it has found our file:

```bash
docker exec -it airflow-scheduler airflow dags list
```

The list shows the DAG id `nginx_to_minio`, the file name and the owner. New DAGs start **paused**. If the DAG does not appear, run `airflow dags list-import-errors` in the same container: a missing Python package or a syntax error shows up there.

### Test One Run from the CLI

`airflow dags test` runs one DAG run in the terminal, without the scheduler, and prints the task log:

```bash
docker exec -it airflow-scheduler airflow dags test nginx_to_minio 2024-06-09T16:00:00+00:00
```

With the logical date 16:00, the first version takes hour 16 minus 1, so it requests `hour_15_supermarket_sales.csv` and uploads it as `raw-data/supermarket_sales/2024-06-09/hour_15_supermarket_sales.csv`. In the log, look for the line that starts with `Uploaded`. If you see `No data for ...` instead, check the URL with `curl` from inside the container:

```bash
docker exec -it airflow-scheduler curl -I http://<host-ip>:8081/data/hour_15_supermarket_sales.csv
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

If you have only one sample file, make a copy under the name that a run asks for, for example `cp hour_15_supermarket_sales.csv hour_14_supermarket_sales.csv` in the nginx `data` folder. The task log prints the file name it requested.

{{< /alert >}}

### Unpause and Trigger

Unpause the DAG in the UI with the toggle next to its name, or from the CLI:

```bash
docker exec -it airflow-scheduler airflow dags unpause nginx_to_minio
docker exec -it airflow-scheduler airflow dags trigger nginx_to_minio
```

After unpausing, the scheduler creates a run for the latest complete hour, and then one run every hour. `trigger` adds a manual run now. In the UI, the **Grid** view shows one column per run and one square per task; click a square and open **Logs** to see the output of the function. A failed task with a retry shows the state **up_for_retry** for five minutes and then runs again.

### Check the Bucket

Open the MinIO Console at `http://localhost:9001`, open the bucket `raw-data` and go to `supermarket_sales/`. There is one folder per date and one file per hour inside. Since the `mc` client is no longer published by the MinIO project, a few lines of Python with the same client library are a good way to list the objects from a script:

```python
from minio import Minio

client = Minio("localhost:9000", access_key="minioadmin", secret_key="minioadmin123", secure=False)
for obj in client.list_objects("raw-data", prefix="supermarket_sales/", recursive=True):
    print(obj.object_name, obj.size)
```

## 📊 Cron or Airflow?

For one script on one machine, cron is enough. The table shows what Airflow adds for a pipeline like ours:

| Need | cron + script | Airflow |
|---|---|---|
| Run every hour | ✅ | ✅ |
| Retry a failed run after a delay | ❌ (write it yourself) | ✅ `retries`, `retry_delay` |
| History of every run with its state | ❌ | ✅ Grid view, metadata database |
| Logs per run in a web UI | ❌ | ✅ |
| Run a past hour again | ⚠️ by hand | ✅ clear a task, or `airflow dags test` with a date |
| Dependencies between tasks | ⚠️ inside the script | ✅ `t1 >> t2` |
| Extra services to run | ✅ none | ⚠️ scheduler, web server, database |

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Build file names from the data interval**, not from the wall clock or `execution_date.hour - 1`
2. **Make missing data visible**: skip or fail the task, never end it as a silent success
3. **Keep tasks idempotent**: a retry or a rerun of the same hour must write the same object, as our fixed object name does
4. **Keep credentials out of DAG files**: use Airflow Variables, Connections or a secrets backend
5. **Set `catchup` on purpose**: `False` for a pipeline that only needs new data, `True` when every past interval must be processed
6. **Set timeouts** on network calls, so a hanging source does not block a worker
7. **Install packages in a custom image** for real deployments; `_PIP_ADDITIONAL_REQUIREMENTS` reinstalls them at every start and is meant for tests
8. **Test with `airflow dags test`** and a fixed logical date before you unpause a DAG

{{< /alert >}}

## 🎯 Summary

We built a first scheduled pipeline with Apache Airflow:

- ✅ **Source**: nginx serves one sales file per hour on port 8081
- ✅ **Platform**: Airflow 2.7.1 with the `LocalExecutor`, PostgreSQL 15 and MinIO on Docker Compose
- ✅ **DAG**: one `PythonOperator` task that downloads the file and uploads it to a date folder in the `raw-data` bucket, every hour, with one retry
- ✅ **Scheduling**: the logical date is the start of the data interval, and the file name must follow it
- ✅ **Robustness**: a skipped task for missing files, a timeout, and keys in Airflow Variables
- ✅ **Operations**: list, test, unpause and trigger from the CLI, and follow runs and logs in the UI

The files now land in object storage, ready for the next step. In the [next article](../20240609-elasticsearch-kibana/), we will index data in Elasticsearch with Python and build a dashboard on it in Kibana.

## 📚 Related Articles

- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Spark Structured Streaming Hands On: From Kafka to Kafka](../20240609-spark-streaming/)
- [Elasticsearch Indexing and Kibana Dashboard with Python](../20240609-elasticsearch-kibana/)
- [Change Data Capture (CDC) Pipeline with Debezium, Kafka, Spark and Flink](../20240609-debezium-cdc-flink/)

If you have questions about scheduling data pipelines with Airflow, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
