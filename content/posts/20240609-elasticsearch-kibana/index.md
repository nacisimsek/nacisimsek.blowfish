---
title: "Elasticsearch Indexing and Kibana Dashboard with Python"
summary: "Index one million market sales lines into Elasticsearch 7.17 with pandas and the Python bulk helper, design a mapping with an edge n-gram analyzer and a geo_point, check the index in Kibana Dev Tools and build a sales per hour chart with Kibana Lens."
description: "Step by step guide to run Elasticsearch and Kibana 7.17.0 on Docker Compose, clean a semicolon separated CSV file with decimal commas in pandas, create an index with a custom edge n-gram analyzer and keyword, float, date and geo_point fields, bulk index 593,048 documents with elasticsearch-py 7.17.0, read the index health in Kibana Dev Tools and build a Lens line chart for a dashboard."
categories: ["Elasticsearch", "Kibana", "Docker", "Data Engineering"]
tags: ["tutorial", "elasticsearch", "kibana", "python", "pandas", "bulk-api", "mapping", "edge-ngram", "geo-point", "docker-compose", "dashboard"]
date: 2024-06-09
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Elasticsearch Indexing and Kibana Dashboard with Python

In the [previous article](../20240609-airflow-nginx-minio/), Airflow copied sales files into object storage every hour. Files in a bucket are safe, but nobody can search them. A store manager wants to type "mak" and see every pasta product, and the sales team wants a chart of the sales per hour, not a CSV file with one million lines. This is where a search engine and a dashboard tool help.

In this article, we will run Elasticsearch and Kibana 7.17.0 on Docker, clean a market sales file with one million lines in a Python notebook, design an index with a custom analyzer and a geo point field, and bulk index the data with the official Python client. Then we will check the index in Kibana Dev Tools and build a sales per hour chart with Kibana Lens. At the end, we will see how the same index can be filled from a PySpark DataFrame when the files get bigger.

## 🎯 What We Will Cover

- **The stack**: a single node Elasticsearch and Kibana on Docker Compose
- **The data**: a semicolon separated sales file with decimal commas and 28 columns
- **Index design**: settings with an edge n-gram analyzer, and mappings for text, keyword, float, date and geo_point fields
- **Cleaning in pandas**: missing values, invalid coordinates and decimal commas
- **Bulk indexing**: a Python generator and `helpers.bulk()`
- **Checks in Kibana Dev Tools**: `_cat/indices`, index health, count and search
- **Kibana Lens**: a line chart of the sales per hour for a dashboard
- **PySpark option**: the Elasticsearch connector for Spark

{{< alert icon="circle-info" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- Docker with Docker Compose. The compose file gives Elasticsearch a 1 GB heap
- A Python environment with Jupyter. I used the conda Python 3.12 environment from the [Spark deployment article](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac); PySpark 3.5.1 was already installed in it
- The Python packages `pandas`, `numpy` and `elasticsearch==7.17.0`
- Basic knowledge of [DataFrames](../20240607-spark-dataframe/), in Spark or in pandas

{{< /alert >}}

## 🏗️ The Architecture

The pipeline has three parts. A Python notebook reads the CSV file with pandas, cleans it and sends the rows to Elasticsearch with the bulk API. Elasticsearch stores the rows as documents in the index `market_data`. Kibana reads the same index for queries in Dev Tools and for charts in Lens.

![Flow from the CSV file through a Python notebook with pandas and the bulk helper into the Elasticsearch index market_data, then to Kibana Dev Tools and Kibana Lens](es-kibana-flow.png)

## 🐳 Step 1: Start Elasticsearch and Kibana

### The Compose File

Create a folder, for example `elastic-kibana`, and save this file as `docker-compose.yaml` in it:

```yaml
version: '3.8'
services:
  es:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.0-arm64
    container_name: es
    environment:
      - node.name=es
      - cluster.name=es-docker-single
      - discovery.seed_hosts=es
      - discovery.type=single-node
      #- cluster.initial_master_nodes=es
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms1024m -Xmx1024m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - data:/usr/share/elasticsearch/data
    ports:
      - 9200:9200
    networks:
      - elastic

  kib:
    image: docker.elastic.co/kibana/kibana:7.17.0-arm64
    depends_on:
      - es
    container_name: kib
    ports:
      - 5601:5601
    environment:
      ELASTICSEARCH_URL: http://es:9200
      ELASTICSEARCH_HOSTS: http://es:9200
    networks:
      - elastic

volumes:
  data:
    driver: local

networks:
  elastic:
    driver: bridge
```

| Setting | What it does |
|---|---|
| `discovery.type=single-node` | Starts one node that elects itself as master, without looking for other nodes |
| `bootstrap.memory_lock=true` with `memlock: -1` | Locks the Elasticsearch memory, so the operating system does not swap it out |
| `ES_JAVA_OPTS=-Xms1024m -Xmx1024m` | Fixes the JVM heap at 1 GB (same start and max size) |
| `data` volume | Keeps the indices when the container is recreated |
| `ELASTICSEARCH_HOSTS` | Tells Kibana where Elasticsearch runs inside the Docker network |
| Ports 9200 and 5601 | The Elasticsearch REST API and the Kibana web UI |

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The `-arm64` image tags are for Apple silicon and other ARM machines. On an x86 machine, use the same tags without the `-arm64` suffix, for example `docker.elastic.co/elasticsearch/elasticsearch:7.17.0`. More settings are in the [Elasticsearch Docker guide](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html).

{{< /alert >}}

### Start the Containers

```bash
cd elastic-kibana
docker compose up -d
docker ps --format 'table {{.ID}}\t{{.Names}}\t{{.Status}}'
```

```text
CONTAINER ID   NAMES   STATUS
...
9a49133830f0   kib     Up 26 hours
28b08a2b40a0   es      Up 26 hours
```

My machine also ran the containers of a local Kubernetes cluster, so I removed those lines from the output. The two lines that count are `kib` and `es`.

### Check Elasticsearch

Open [http://localhost:9200](http://localhost:9200) in a browser, or call it with `curl`:

```bash
curl http://localhost:9200
```

```json
{
  "name" : "es",
  "cluster_name" : "es-docker-single",
  "cluster_uuid" : "okQSfg4qQ8-J4ltmZ4qCpg",
  "version" : {
    "number" : "7.17.0",
    "build_flavor" : "default",
    "build_type" : "docker",
    "build_hash" : "bee86328705acaa9a6daede7140defd4d9ec56bd",
    "build_date" : "2022-01-28T08:36:04.875279988Z",
    "build_snapshot" : false,
    "lucene_version" : "8.11.1",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

The node name and the cluster name come from the compose file, and the version is 7.17.0 on Lucene 8.11.1. Kibana is ready at [http://localhost:5601](http://localhost:5601) a few moments later.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

This setup has no security: no user, no password and no TLS. Every client in this article prints the warning `Elasticsearch built-in security features are not enabled`. This is fine for a lab on a laptop, never for a shared or public machine. The [minimal security setup](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/security-minimal-setup.html) explains how to turn on passwords.

{{< /alert >}}

## 📋 Step 2: Explore the Dataset

### Install the Python Client

The Python client must match the major version of the cluster, so we pin it to 7.17.0:

```bash
pip install pyspark
pip install elasticsearch==7.17.0
pip list | grep elasticsearch
```

```text
Requirement already satisfied: pyspark in .../envs/py312/lib/python3.12/site-packages (3.5.1)
Requirement already satisfied: py4j==0.10.9.7 in .../envs/py312/lib/python3.12/site-packages (from pyspark) (0.10.9.7)
Requirement already satisfied: elasticsearch==7.17.0 in .../envs/py312/lib/python3.12/site-packages (7.17.0)
Requirement already satisfied: urllib3<2,>=1.21.1 in .../envs/py312/lib/python3.12/site-packages (from elasticsearch==7.17.0) (1.26.18)
Requirement already satisfied: certifi in .../envs/py312/lib/python3.12/site-packages (from elasticsearch==7.17.0) (2024.2.2)
elasticsearch     7.17.0
```

### Read the CSV File

The file `market1mil.csv` holds sales lines of a market chain from 2017: one row per product on a receipt, with the product, the amount, the price, the branch, the city, the coordinates of the branch, the brand and three category levels. The columns are separated with `;`, and the numbers use a comma as the decimal sign, for example a price of `2,65`.

```python
from elasticsearch import Elasticsearch, helpers
import pandas as pd

es = Elasticsearch("http://localhost:9200")

df = pd.read_csv("elasticsearch/market1mil.csv", delimiter=';', on_bad_lines='skip')
```

```text
DtypeWarning: Columns (17) have mixed types. Specify dtype option on import or set low_memory=False.
```

`on_bad_lines='skip'` drops lines that pandas cannot split into the right number of columns. The `DtypeWarning` says that column 17 (`CLIENTCODE`) holds numbers in some parts of the file and text in others. We do not index this column, so we can ignore the warning here.

```python
row_count = len(df)
print(f"The DataFrame has {row_count} rows.")
df.info()
```

```text
The DataFrame has 999840 rows.
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 999840 entries, 0 to 999839
Data columns (total 28 columns):
 #   Column                Non-Null Count   Dtype
---  ------                --------------   -----
 0   LOGICALREF            999840 non-null  int64
 1   COUNT_                999840 non-null  int64
 2   ITEMCODE              987739 non-null  float64
 3   ITEMNAME              987739 non-null  object
 4   FICHENO               999840 non-null  int64
 5   DATE_                 999840 non-null  object
 6   AMOUNT                999840 non-null  object
 7   PRICE                 999840 non-null  object
 8   LINENETTOTAL          999840 non-null  object
 9   LINENET               999840 non-null  object
 10  BRANCHNR              999840 non-null  int64
 11  BRANCH                999840 non-null  object
 12  SALESMAN              999840 non-null  object
 13  CITY                  999840 non-null  object
 14  REGION                999840 non-null  object
 15  LATITUDE              999840 non-null  object
 16  LONGITUDE             999840 non-null  object
 17  CLIENTCODE            969496 non-null  object
 18  CLIENTNAME            969477 non-null  object
 19  BRANDCODE             942444 non-null  object
 20  BRAND                 942444 non-null  object
 21  CATEGORY_NAME1        987739 non-null  object
 22  CATEGORY_NAME2        954263 non-null  object
 23  CATEGORY_NAME3        654858 non-null  object
 24  STARTDATE             999840 non-null  object
 25  ENDDATE               999840 non-null  object
 26  SPECODE               969477 non-null  object
 27  CAPIBLOCK_CREADEDDATE 969477 non-null  object
dtypes: float64(1), int64(4), object(23)
memory usage: 213.6+ MB
```

This output already shows most of the cleaning work:

| What we see | Column | What we do |
|---|---|---|
| Numbers stored as `object` because of the decimal comma | `AMOUNT`, `PRICE`, `LINENETTOTAL` | Replace `,` with `.` and convert to `float` |
| Coordinates stored as `object` | `LATITUDE`, `LONGITUDE` | Same conversion, plus a range check for the longitude |
| Dates stored as text, for example `2.01.2017 00:00` in `DATE_` | `STARTDATE` | Convert to a pandas datetime, then to ISO 8601 text |
| Missing values in 11 of the 28 columns | for example `CATEGORY_NAME3` with only 654858 values | Drop incomplete rows |
| Customer columns | `CLIENTCODE`, `CLIENTNAME` | Leave them out of the index: the dashboard does not need personal data |

## 🗂️ Step 3: Design the Index

Elasticsearch can guess field types when the first document arrives (dynamic mapping), but the guess is often wrong: a price sent as text becomes a `text` field, and Kibana cannot sum it. So we create the index first, with our own settings and mappings.

### Settings and Mappings

```python
market_index_settings = {
    "settings": {
        "index": {
            "analysis": {
                "analyzer": {
                    "custom_analyzer": {
                        "type": "custom",
                        "tokenizer": "standard",
                        "filter": ["lowercase", "custom_edge_ngram", "asciifolding"]
                    }
                },
                "filter": {
                    "custom_edge_ngram": {
                        "type": "edge_ngram",
                        "min_gram": 2,
                        "max_gram": 10
                    }
                }
            }
        }
    },
    "mappings": {
        "properties": {
            "LOGICALREF": {"type": "integer"},
            "ITEMCODE": {"type": "integer"},
            "ITEMNAME": {
                "type": "text",
                "analyzer": "custom_analyzer"
            },
            "AMOUNT": {"type": "float"},
            "PRICE": {"type": "float"},
            "LINENETTOTAL": {"type": "float"},
            "BRANCH": {"type": "keyword"},
            "CITY": {"type": "keyword"},
            "BRAND": {"type": "keyword"},
            "STARTDATE": {"type": "date"},
            "LOCATION": {"type": "geo_point"}
        }
    }
}
```

The custom analyzer makes search as you type work on product names. It runs four steps on every product name:

1. The `standard` tokenizer splits the name into words, for example `BIZIM MAKARNA BONCUK` into `BIZIM`, `MAKARNA` and `BONCUK`
2. The `lowercase` filter turns `MAKARNA` into `makarna`
3. The [edge n-gram filter](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/analysis-edgengram-tokenfilter.html) keeps the start of every word with 2 to 10 characters: `ma`, `mak`, `maka`, `makar`, `makarn` and `makarna`
4. The `asciifolding` filter turns letters such as `ş` or `ü` into their ASCII form (`s`, `u`), so a user can search without them

Because the index now holds `mak` as a term, a search for `mak` finds `MAKARNA` without a slow wildcard query.

| Field | Type | Why |
|---|---|---|
| `LOGICALREF`, `ITEMCODE` | `integer` | IDs. `LOGICALREF` also becomes the document `_id` |
| `ITEMNAME` | `text` with `custom_analyzer` | Full text search and search as you type |
| `AMOUNT`, `PRICE`, `LINENETTOTAL` | `float` | Sums and averages in charts |
| `BRANCH`, `CITY`, `BRAND` | `keyword` | Exact filters and terms aggregations (top cities, top brands) |
| `STARTDATE` | `date` | Time based charts and the Kibana time picker |
| `LOCATION` | [`geo_point`](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/geo-point.html) | One field built from latitude and longitude, for maps and distance queries |

### Create the Index

The code deletes an older index with the same name first, so the notebook can run again from the top:

```python
es_index_name = "market_data"

try:
    es.indices.delete(index=es_index_name)
except Exception as e:
    print(f"No index found or error deleting the index: {e}")

es.indices.create(index=es_index_name, body=market_index_settings)
```

```text
ElasticsearchWarning: Elasticsearch built-in security features are not enabled. Without authentication, your cluster could be accessible to anyone. See https://www.elastic.co/guide/en/elasticsearch/reference/7.17/security-minimal-setup.html to enable security.
DeprecationWarning: The 'body' parameter is deprecated for the 'create' API and will be removed in a future version. Instead use API parameters directly. See https://github.com/elastic/elasticsearch-py/issues/1698 for more information
{'acknowledged': True, 'shards_acknowledged': True, 'index': 'market_data'}
```

`acknowledged: True` means the index exists with our settings. The first warning is the security warning from Step 1. The second one is about the client API: newer client versions take the settings and the mappings as separate parameters.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

To remove the `DeprecationWarning`, pass the two parts as parameters instead of one `body`:

```python
es.indices.create(
    index=es_index_name,
    settings=market_index_settings["settings"],
    mappings=market_index_settings["mappings"],
)
```

{{< /alert >}}

## 🧹 Step 4: Clean and Convert the Data

### Drop Incomplete Rows

```python
df.dropna(inplace=True)
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `dropna()` without a `subset` drops a row when any of the 28 columns is empty
- `CATEGORY_NAME3` has only 654858 values, so at most 654858 rows can stay
- This is strict: a sales line without a third category level is still a valid sale. In a real project, drop rows only on the columns that you index, for example `df.dropna(subset=["ITEMNAME", "LINENETTOTAL", "STARTDATE"])`

{{< /alert >}}

### Validate the Longitude

A `geo_point` accepts a longitude only between -180 and 180. One bad value makes Elasticsearch reject the whole document, so we check every value before indexing:

```python
import numpy as np

# Function to validate and correct longitude values
def validate_longitude(lon):
    try:
        # Try converting to float and check if in valid range
        lon_float = float(str(lon).replace(',', '.'))
        if -180 <= lon_float <= 180:
            return lon_float
        else:
            # If not in the valid range, set to NaN
            return np.nan
    except ValueError:
        # In case of conversion failure, also set to NaN
        return np.nan

# Apply the validation function to the LONGITUDE column
df['LONGITUDE'] = df['LONGITUDE'].apply(validate_longitude)

# Drop rows where LONGITUDE is NaN (i.e., was invalid)
df.dropna(subset=['LONGITUDE'], inplace=True)
```

### Convert Dates and Decimal Numbers

```python
# Convert STARTDATE to datetime format
df['STARTDATE'] = pd.to_datetime(df['STARTDATE'], errors='coerce')

# Convert 'LATITUDE' and 'LONGITUDE' to string first, then replace ',' with '.' and convert to float
df['LATITUDE'] = df['LATITUDE'].astype(str).str.replace(',', '.').astype(float)
df['LONGITUDE'] = df['LONGITUDE'].astype(str).str.replace(',', '.').astype(float)

# Convert 'AMOUNT', 'PRICE', and 'LINENETTOTAL' from string with commas as decimal points to float
df['AMOUNT'] = df['AMOUNT'].str.replace(',', '.').astype(float)
df['PRICE'] = df['PRICE'].str.replace(',', '.').astype(float)
df['LINENETTOTAL'] = df['LINENETTOTAL'].str.replace(',', '.').astype(float)
```

`errors='coerce'` turns a date that pandas cannot read into `NaT` instead of stopping the notebook. `LONGITUDE` is already a float after the range check, and `.str.replace()` works only on text, so `astype(str)` turns both coordinate columns into text first.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

The dates in this file are written day first: `2.01.2017 00:00` in `DATE_` is 2 January 2017. `pd.to_datetime()` reads an ambiguous date month first by default, so 2 January can become 1 February. If `STARTDATE` uses the same format, give pandas the format explicitly, for example `pd.to_datetime(df['STARTDATE'], format='%d.%m.%Y %H:%M', errors='coerce')`, and check a few values before you index.

{{< /alert >}}

## 📤 Step 5: Bulk Index the Documents

Sending 600 thousand documents one by one would mean 600 thousand HTTP requests. The [bulk helper](https://elasticsearch-py.readthedocs.io/en/v7.17.0/helpers.html) of the Python client groups the documents into bulk requests for us. It takes any iterable of actions, so we write a generator that turns one DataFrame row into one Elasticsearch action:

```python
def df_to_es(df, es_index):
    for df_idx, row in df.iterrows():
        # Ensure STARTDATE is a datetime object before formatting
        start_date_formatted = row['STARTDATE'].strftime('%Y-%m-%dT%H:%M:%SZ') if pd.notnull(row['STARTDATE']) else None

        # Transform the DataFrame row to match the Elasticsearch document structure
        doc = {
            "_index": es_index,
            "_id": row['LOGICALREF'],  # Use LOGICALREF as the unique identifier
            "_source": {
                "LOGICALREF": row['LOGICALREF'],
                "ITEMCODE": row['ITEMCODE'],
                "ITEMNAME": row['ITEMNAME'],
                "AMOUNT": row['AMOUNT'],
                "PRICE": row['PRICE'],
                "LINENETTOTAL": row['LINENETTOTAL'],
                "BRANCH": row['BRANCH'],
                "CITY": row['CITY'],
                "BRAND": row['BRAND'],
                "STARTDATE": start_date_formatted,
                "LOCATION": {
                    "lat": row['LATITUDE'] if pd.notnull(row['LATITUDE']) else None,
                    "lon": row['LONGITUDE'] if pd.notnull(row['LONGITUDE']) else None
                } if pd.notnull(row['LATITUDE']) and pd.notnull(row['LONGITUDE']) else None
            }
        }
        yield doc
```

```python
helpers.bulk(es, df_to_es(df, es_index_name), raise_on_error=False)
```

```text
ElasticsearchWarning: Elasticsearch built-in security features are not enabled. Without authentication, your cluster could be accessible to anyone. See https://www.elastic.co/guide/en/elasticsearch/reference/7.17/security-minimal-setup.html to enable security.
(593048, [])
```

The result is a pair: 593048 documents were indexed, and the list of errors is empty. From 999840 rows in the file, 593048 passed the cleaning and reached the index.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- The generator yields one action at a time, so the notebook does not build a second copy of the data in memory
- `_id` is `LOGICALREF`. If we run the bulk again, Elasticsearch overwrites the same documents instead of adding duplicates
- `LOCATION` is an object with `lat` and `lon`, a format that a `geo_point` field accepts
- `raise_on_error=False` returns the failed documents in the second value instead of stopping at the first error. Always check that this list is empty
- `helpers.bulk()` sends 500 documents per request by default (`chunk_size`). For more speed, try a bigger `chunk_size` or `helpers.parallel_bulk()`

{{< /alert >}}

## 🔍 Step 6: Check the Index in Kibana Dev Tools

Open Kibana at [http://localhost:5601](http://localhost:5601), then **Management > Dev Tools**. The console sends REST requests to Elasticsearch, with auto complete. First, list the indices:

```text
GET /_cat/indices?v
```

![Kibana Dev Tools console with the GET _cat/indices?v request and the response, where the market_data index shows yellow health, 1 primary shard, 1 replica and 593048 documents](kibana-dev-tools-cat-indices.png)

The line for our index:

```text
health status index        uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   market_data  uAj5OFBbRzmkZ5AEmf2Egg   1   1     593048            0     84.9mb         84.9mb
```

The index holds 593048 documents, the same number that the bulk helper returned, in 84.9 MB. The indices with a dot at the start of the name are system indices of Elasticsearch and Kibana. The small `online-retail` index with two documents comes from test requests that I sent earlier in the same console.

### Why the Health Is Yellow

`pri 1 rep 1` means one primary shard and one replica shard. Elasticsearch never puts a replica on the same node as its primary, and our cluster has only one node. So the replica stays unassigned, and the health is yellow. All data is searchable; only the copy is missing. On a single node lab, set the replicas to zero, and the index turns green:

```text
PUT /market_data/_settings
{
  "index": {
    "number_of_replicas": 0
  }
}
```

### Count and Search

These requests check the content. Run them in the same console:

```text
GET /market_data/_count

GET /market_data/_search
{
  "size": 5
}
```

`_count` returns the number of documents, and `_search` with `size: 5` returns five documents with their `_source`, so you can check the converted numbers, the ISO dates and the `LOCATION` objects.

To test the edge n-gram analyzer, search for the start of a product name:

```text
GET /market_data/_search
{
  "query": {
    "match": {
      "ITEMNAME": "makar"
    }
  }
}
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

Our analyzer runs at index time and at search time. At search time, it also cuts the query into n-grams, so `makar` also matches every name with a word that starts with `ma`. The usual fix is a [search analyzer](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/search-analyzer.html) without the n-gram filter: add `"search_analyzer": "standard"` next to `"analyzer": "custom_analyzer"` in the `ITEMNAME` mapping.

{{< /alert >}}

## 📊 Step 7: Build the Kibana Chart and Dashboard

### Create an Index Pattern

Kibana 7.17 reads data through an index pattern. Open **Stack Management > Index Patterns > Create index pattern**, enter `market_data` as the name, and choose `STARTDATE` as the timestamp field. The timestamp field connects the index to the time picker at the top of the Kibana pages.

### Create a Lens Line Chart

Open **Dashboard > Create dashboard > Create visualization**. This opens [Kibana Lens](https://www.elastic.co/guide/en/kibana/7.17/lens.html), the drag and drop chart editor:

1. Select the `market_data` index pattern on the left. Lens lists the available fields of the index
2. Choose **Line** as the chart type
3. Drag `STARTDATE` to the **Horizontal axis**. Lens builds a date histogram with an interval that fits the time range, here one hour
4. Drag `LINENETTOTAL` to the **Vertical axis** and choose **Sum**
5. Set the time range in the time picker. In my chart, it was 2 April 2017 07:34 to 4 April 2017 05:03

![Kibana Lens line chart of the market_data index with STARTDATE per hour on the horizontal axis and the sum of LINENETTOTAL on the vertical axis for 2 to 4 April 2017, with a tooltip of 1,465.09 at 17:00 on 2 April](kibana-lens-sales-per-hour.png)

The chart shows the daily rhythm of the shops: the sales rise during the day, reach a peak in the evening and drop to zero at night. The tooltip shows a sum of 1,465.09 for the hour 2017-04-02 17:00.

### Save the Dashboard

Use the save button at the top right to put the chart on the dashboard (or **Save to library** to reuse it in other dashboards), then save the dashboard with a name. When new documents arrive in `market_data`, the dashboard shows them on the next refresh.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The mapping already prepares more panels for the same dashboard:

- A bar chart of the sum of `LINENETTOTAL` by `CITY` or `BRAND`, because both are `keyword` fields
- A map of the branches in **Maps**, because `LOCATION` is a `geo_point`
- A metric panel with the number of sales lines in the selected time range

`ITEMNAME` is a `text` field, so Lens cannot group by it. For a "top products" chart, add a `keyword` sub-field with [multi-fields](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/multi-fields.html), for example `"fields": {"raw": {"type": "keyword"}}`, and group by `ITEMNAME.raw`.

{{< /alert >}}

## ⚡ Option: Index the Same Data from PySpark

The pandas notebook reads the whole file into the memory of one machine and sends the documents from one process. This works for one million rows. For bigger files, the Spark jobs from the earlier articles can write to Elasticsearch directly with the [Elasticsearch connector for Apache Spark](https://www.elastic.co/guide/en/elasticsearch/hadoop/7.17/spark.html), and every executor sends its own partitions in parallel.

Start Spark with the connector package. Its version must fit your Elasticsearch version and your Spark version, so check the support matrix in the connector documentation before you pick one:

```bash
pyspark --packages org.elasticsearch:elasticsearch-spark-30_2.12:<version>
```

Then write a cleaned DataFrame to the index that we created in Step 3:

```python
(clean_df.write
    .format("org.elasticsearch.spark.sql")
    .option("es.nodes", "localhost")
    .option("es.port", "9200")
    .option("es.nodes.wan.only", "true")
    .option("es.mapping.id", "LOGICALREF")
    .mode("append")
    .save("market_data"))
```

`es.mapping.id` plays the same role as `_id` in our generator, and `es.nodes.wan.only` tells the connector to use only the address that we give, which is what we need for Elasticsearch in Docker on a laptop. I did not run this variant in this lab, so it has no output here. The cleaning steps of Step 4 translate to the Spark functions from the [clean up article](../20240606-spark-cleanup-data/) and the [DataFrame article](../20240607-spark-dataframe/): `regexp_replace` for the decimal commas, `to_timestamp` with a day first pattern, and `filter` for the longitude range.

## 🛠️ Warnings and Errors We Met

| Message | Where | Meaning and fix |
|---|---|---|
| `DtypeWarning: Columns (17) have mixed types` | `pd.read_csv()` | A column holds numbers and text. Ignore it if the column is not used, or set `dtype` for it |
| `Elasticsearch built-in security features are not enabled` | Every request | No authentication in the lab. Turn on security outside a laptop |
| `DeprecationWarning: The 'body' parameter is deprecated` | `es.indices.create()` | Pass `settings` and `mappings` as parameters |
| Health `yellow` | `GET /_cat/indices?v` | A replica cannot be placed on a single node. Set `number_of_replicas` to 0 |

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Create the mapping before the first document**: dynamic mapping guesses types, and a wrong type needs a full reindex
2. **Use `keyword` for filters and groups, `text` for search**: add a `keyword` sub-field when a field needs both
3. **Use a separate search analyzer** with edge n-grams, so short queries do not match too much
4. **Use a stable `_id`** from the source system, so a reload overwrites documents instead of adding duplicates
5. **Read the bulk result**: the number of indexed documents and the error list tell you if every row arrived
6. **Parse dates with an explicit format**, and store them in ISO 8601
7. **Do not index personal data** that the dashboard does not need
8. **Turn on security** (users, passwords, TLS) on every shared cluster
9. **Plan replicas for your node count**: one replica needs at least two nodes
10. **Match client, connector and cluster versions**, here 7.17.0 for the cluster and the Python client

{{< /alert >}}

## 🎯 Summary

We loaded one million market sales lines into a searchable index and built a chart on it:

- ✅ **Stack**: Elasticsearch and Kibana 7.17.0 as a single node on Docker Compose
- ✅ **Index design**: an edge n-gram analyzer for search as you type, plus `keyword`, `float`, `date` and `geo_point` fields
- ✅ **Cleaning**: decimal commas, invalid longitudes and incomplete rows in pandas, from 999840 rows to 593048 documents
- ✅ **Bulk indexing**: a generator and `helpers.bulk()`, with an empty error list
- ✅ **Checks**: `_cat/indices` in Dev Tools, and why a single node shows yellow health
- ✅ **Dashboard**: a Lens line chart with the sum of `LINENETTOTAL` per hour
- ✅ **Scale out**: the Elasticsearch connector for Spark for bigger files

In the [next article](../20240609-debezium-cdc-flink/), we will capture every change in a PostgreSQL database with Debezium and stream it through Kafka, instead of loading files in batches.

## 📚 Related Articles

- [Apache Airflow Introduction: An Hourly Pipeline from Nginx to MinIO](../20240609-airflow-nginx-minio/)
- [Spark DataFrame Operations on a Multi-Table Retail Dataset](../20240607-spark-dataframe/)
- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Change Data Capture (CDC) Pipeline with Debezium, Kafka, Spark and Flink](../20240609-debezium-cdc-flink/)

If you have questions about Elasticsearch mappings or Kibana dashboards, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
