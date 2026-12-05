---
title: "Submitting a PySpark Application with spark-submit"
summary: "Turn notebook code into a PySpark application with a main script and a helper module, run it with spark-submit, and check the settings, paths and packaging before it goes to a cluster."
description: "Step by step guide to package a PySpark data cleaning job for used car listings as main.py plus a helper class, run it with spark-submit, avoid config keys that Spark ignores, understand why a master set in code wins over --master, ship modules with --py-files, and write ORC files or a Hive table."
categories: ["Spark", "Data Engineering"]
tags: ["tutorial", "spark", "pyspark", "spark-submit", "py-files", "orc", "hive", "data-cleaning", "configuration"]
date: 2024-06-08
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Submitting a PySpark Application with spark-submit

A notebook is the best place to explore data. But a notebook is not a job. Nobody wants to open Jupyter at 3 AM to click "Run All", a scheduler cannot click buttons, and a teammate cannot test a function that lives in cell 27. At some point, the code has to become an application: a script with a clear entry point, reusable functions in a module, and one command that starts it.

In the [previous article](../20240607-spark-dataframe/), we answered business questions on a retail dataset in a notebook. In this article, we will take a data cleaning job for used car classified ads, split it into a `main.py` entry point and a helper class, and run it with `spark-submit`. We will then look closely at three details that decide whether the same application also works on a cluster: which settings Spark really uses, where the master URL comes from, and where the output really goes.

## 🎯 What We Will Cover

- **From notebook to application**: why a main script plus a helper module
- **The dataset**: used car classified ads and its three kinds of missing values
- **The helper class**: session, read, format dates, replace missing values, trim, write
- **The entry point**: `main.py` and the first `spark-submit` run
- **Three details to check**: ignored config keys, the master in code, ORC files versus a Hive table
- **Shipping the module**: `--py-files` and deploy modes on a cluster
- **A spark-submit cheat sheet**: the options you will use most

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A local Spark installation with `spark-submit` on the `PATH`. I used Apache Spark 3.5.0 from Homebrew with Java 11 and Python 3.12. If you directly opened this article without setting up your environment, follow the [local setup section](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac) of the deployment article first.
- The used car classified ads file `all_anonymized_2015_11_2017_03.csv` in your project folder
- Basic DataFrame knowledge, as in the [DataFrame operations article](../20240607-spark-dataframe/)
- Optional: the [Docker standalone cluster](../20240605-spark-deploy/#-option-2-standalone-spark-cluster-on-docker) from the deployment article, for the cluster part

{{< /alert >}}

## 🧭 From Notebook to Application

`spark-submit` is the launcher that ships with every Spark installation. It starts the driver with the master URL, the resources and the settings we give it, then runs our script. The same script can run on a laptop, on a standalone cluster, on YARN or on Kubernetes. We saw the cluster side in the [deployment article](../20240605-spark-deploy/), where we submitted a test job to the [Docker standalone master](../20240605-spark-deploy/#step-8-submit-the-first-application) and to [Kubernetes in client mode](../20240605-spark-deploy/#step-5-submit-in-client-mode). This time, the focus is on the application itself.

### Project Layout

The application has one entry point and one helper module:

```text
spark_submit_app/
├── main.py
├── all_anonymized_2015_11_2017_03.csv
└── utility/
    └── my_helpers.py
```

- `main.py` describes **what** happens and in which order: create the session, read, clean, write
- `utility/my_helpers.py` holds a `MyHelpers` class that describes **how** each step works
- The CSV file sits next to `main.py`, because the script reads it with a relative path

![The project with main.py, the helper module and the CSV file goes to spark-submit with master, py-files and conf options. The driver runs main.py and builds the SparkSession from a dictionary, then calls the MyHelpers methods in order: read CSV, format dates, nulls to Unknown, trim strings and write ORC](spark-submit-flow.png)

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- One method per transformation keeps each step small, readable and testable with a tiny DataFrame
- `main.py` reads like a recipe, so a new reader sees the whole flow in one screen
- The same helper class can serve other jobs that need the same cleaning rules

{{< /alert >}}

## 📋 The Dataset

The data is a public collection of used car classified ads. The file name says that it covers November 2015 to March 2017. Every row is one ad with the car's maker, model, mileage, engine data, fuel type, the dates when the ad was created and last seen, and the price in euros.

The raw file starts like this:

```bash
head -n 6 all_anonymized_2015_11_2017_03.csv
```

```text
maker,model,mileage,manufacture_year,engine_displacement,engine_power,body_type,color_slug,stk_year,transmission,door_count,seat_count,fuel_type,date_created,date_last_seen,price_eur
ford,galaxy,151000,2011,2000,103,,,None,man,5,7,diesel,2015-11-14 18:10:06.838319+00,2016-01-27 20:40:15.46361+00,10584.75
skoda,octavia,143476,2012,2000,81,,,None,man,5,5,diesel,2015-11-14 18:10:06.853411+00,2016-01-27 20:40:15.46361+00,8882.31
bmw,,97676,2010,1995,85,,,None,man,5,5,diesel,2015-11-14 18:10:06.861792+00,2016-01-27 20:40:15.46361+00,12065.06
skoda,fabia,111970,2004,1200,47,,,None,man,5,5,gasoline,2015-11-14 18:10:06.872313+00,2016-01-27 20:40:15.46361+00,2960.77
skoda,fabia,128886,2004,1200,47,,,None,man,5,5,gasoline,2015-11-14 18:10:06.880335+00,2016-01-27 20:40:15.46361+00,2738.71
```

| Column | Example values in the first rows | Note |
|---|---|---|
| `maker` | `ford`, `skoda`, `bmw` | Always filled in these rows |
| `model` | `galaxy`, `octavia`, `fabia` | Empty for the `bmw` rows |
| `mileage`, `manufacture_year` | `151000`, `2011` | Numbers |
| `engine_displacement`, `engine_power` | `2000`, `103` | Numbers |
| `body_type`, `color_slug` | (empty) | Empty in all preview rows |
| `stk_year` | `None` | The **text** `None`, not a missing value |
| `transmission` | `man`, `auto` | Short codes |
| `door_count`, `seat_count` | `5`, `7` | Numbers |
| `fuel_type` | `diesel`, `gasoline` | Text |
| `date_created`, `date_last_seen` | `2015-11-14 18:10:06.838319+00` | Timestamps with a UTC offset |
| `price_eur` | `10584.75` | Decimal number |

Here is the same data in Spark, read with a header and schema inference:

```python
df = spark.read.csv("all_anonymized_2015_11_2017_03.csv", header=True, inferSchema=True)
df.show()
```

```text
+------+-------+-------+----------------+-------------------+------------+---------+----------+--------+------------+----------+----------+---------+--------------------+--------------------+---------+
| maker|  model|mileage|manufacture_year|engine_displacement|engine_power|body_type|color_slug|stk_year|transmission|door_count|seat_count|fuel_type|        date_created|      date_last_seen|price_eur|
+------+-------+-------+----------------+-------------------+------------+---------+----------+--------+------------+----------+----------+---------+--------------------+--------------------+---------+
|  ford| galaxy| 151000|            2011|               2000|         103|     NULL|      NULL|    None|         man|         5|         7|   diesel|2015-11-14 19:10:...|2016-01-27 21:40:...| 10584.75|
| skoda|octavia| 143476|            2012|               2000|          81|     NULL|      NULL|    None|         man|         5|         5|   diesel|2015-11-14 19:10:...|2016-01-27 21:40:...|  8882.31|
|   bmw|   NULL|  97676|            2010|               1995|          85|     NULL|      NULL|    None|         man|         5|         5|   diesel|2015-11-14 19:10:...|2016-01-27 21:40:...| 12065.06|
| skoda|  fabia| 111970|            2004|               1200|          47|     NULL|      NULL|    None|         man|         5|         5| gasoline|2015-11-14 19:10:...|2016-01-27 21:40:...|  2960.77|
| skoda|  fabia| 128886|            2004|               1200|          47|     NULL|      NULL|    None|         man|         5|         5| gasoline|2015-11-14 19:10:...|2016-01-27 21:40:...|  2738.71|
...
```

Compare the two outputs and three things stand out:

1. Empty fields such as `body_type` became real `NULL` values
2. `stk_year` still shows `None`: Spark read it as the text "None", so `isNull()` will not find it
3. The timestamps moved by one hour: `18:10` with the `+00` offset became `19:10`. Spark parsed the UTC offset and shows the time in the session time zone, which on my machine was one hour ahead of UTC

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

A column can hide missing values in three ways: a real null, an empty string and a placeholder text such as `None`. A cleaning rule that only checks `isNull()` misses the other two. The helper class below handles all three.

{{< /alert >}}

## 🛠️ Step 1: Build the Helper Class

All transformations live in `utility/my_helpers.py`. This is the import block of the file:

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql import DataFrame

from pyspark.sql.functions import regexp_replace, col, sum
from pyspark.sql.types import StringType, FloatType, IntegerType, DateType, StructType, StructField

from pyspark.sql.functions import col, when, lit
from pyspark.sql.types import StringType

from pyspark.sql.functions import trim
```

Now we go through the class method by method.

### Create the SparkSession from a Dictionary

The first method takes a dictionary of settings and turns every entry into a builder setting. The key gets a `spark.` prefix:

```python
class MyHelpers:

    def get_spark_session(self, session_params: dict) -> SparkSession:
        ## Create spark session and return it.

        builder = SparkSession.builder
        for param, value in session_params.items():
            builder = builder.config("spark." + param, value)
        spark = builder.getOrCreate()
        return spark
```

The idea is good: the caller decides the settings, and the helper does not need to know them in advance. Keep this method in mind; we will come back to it in [Step 4](#-step-4-three-details-to-check-before-a-cluster-run).

### Read the Data

The second method reads any format that Spark supports, with the options from a second dictionary:

```python
    def get_data(self, spark_session: SparkSession, read_params: dict) -> DataFrame:
        ## Put your code here

        return spark_session.read.format(read_params['format']) \
                                 .option("header", read_params['header']) \
                                 .option("inferSchema", read_params['inferSchema']) \
                                 .load(read_params['path'])
```

`format("csv")` together with `load()` is the generic form of `spark.read.csv()`. The same method can read Parquet or ORC by changing one dictionary value.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The read dictionary in `main.py` also has a `sep` key, but this method does not pass it to the reader. It works here because a comma is the default separator for CSV. To pass every reader option without listing them one by one, use `.options(**opts)` with a dictionary of options.

{{< /alert >}}

### Format the Date Columns

The two date columns arrive as timestamps with fractional seconds. This method parses each column with `to_timestamp` and formats it with a fixed pattern:

```python
    def format_dates(self, date_cols: list, input_df: DataFrame) -> DataFrame:
        for col_name in date_cols:
            input_df = input_df.withColumn(col_name, F.date_format(F.to_timestamp(col_name), "yyyy-MM-dd HH:mm:ss"))
        return input_df
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `date_format` returns a **string**, so both columns are text after this step. That is fine for a CSV-like export, but use `to_timestamp` alone if you want to keep a timestamp type.
- The pattern drops the fractional seconds and the UTC offset.
- The formatted time is in the **session time zone**. To keep UTC on every machine, set `spark.sql.session.timeZone` to `UTC`, for example with `--conf spark.sql.session.timeZone=UTC` on the `spark-submit` command.

{{< /alert >}}

### Replace Missing Values with "Unknown"

This method visits every column, and for string columns it replaces a null, an empty string or the text `None` with the text `Unknown`:

```python
    def make_nulls_to_unknown(self, input_df: DataFrame) -> DataFrame:
        ## Replace Null/None/Empty values with Unknown in string columns

        for col_name in input_df.schema.names:
            if isinstance(input_df.schema[col_name].dataType, StringType):
                input_df = input_df.withColumn(col_name, when(
                    col(col_name).isNull() | (col(col_name) == "") | (col(col_name) == "None"), 
                    lit("Unknown")
                ).otherwise(col(col_name)))
        return input_df
```

The type check matters. A numeric column such as `mileage` cannot hold the text `Unknown`, so the method leaves numeric columns alone and only touches string columns like `model`, `body_type`, `color_slug` and `stk_year`.

### Trim All String Columns

The same loop pattern removes leading and trailing spaces from every string column:

```python
    def trim_str_cols(self, input_df) -> DataFrame:
        ## trim all string cols

        for col_name in input_df.schema.names:
            if isinstance(input_df.schema[col_name].dataType, StringType):
                input_df = input_df.withColumn(col_name, trim(col(col_name)))
        return input_df
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

The order of the steps matters. `main.py` replaces missing values first and trims second, so a value that contains only spaces is trimmed to an empty string **after** the empty check. If your data has such values, trim first and then replace the missing values.

{{< /alert >}}

### Write the Result

The last method writes the cleaned DataFrame:

```python
    def write_to_hive(self, input_df: DataFrame):
        # write to hive test1 database cars_cleaned table in orc format
        input_df.write.mode("overwrite").orc("results/cars_cleaned")
```

The comment and the method name talk about a Hive table, but the code writes **ORC files** into the folder `results/cars_cleaned`, relative to the directory where we start the application. `mode("overwrite")` replaces the folder on every run, so we can run the job again without an error. We will see how to write a real Hive table in [Step 4](#-step-4-three-details-to-check-before-a-cluster-run).

## 🚀 Step 2: Write the Entry Point

`main.py` creates the helper object, builds the session from a dictionary, reads the file and calls the cleaning steps in order. After each step, it prints a few rows and the schema, so we can follow the changes in the console:

```python
from utility.my_helpers import MyHelpers
from pyspark.sql import SparkSession, functions as F

my_helper_obj = MyHelpers()

## get spark session
session_params_dict = {
    "master": "local[*]",
    "appName": "Clean Transactions",
    "hive_support": True,
    "executor_memory": "1500M",
    "executor_cores": "1",
    "executor_instances": "2"
}
spark = my_helper_obj.get_spark_session(session_params_dict)



# read data
read_params_dict = {
    "format": "csv",
    "header": True,
    "sep": ",",
    "inferSchema": True,
    "path": "all_anonymized_2015_11_2017_03.csv"
}

df = my_helper_obj.get_data(spark_session=spark, read_params=read_params_dict)
df.show(n=5, truncate=False)
df.printSchema()

## format dates
df1 = my_helper_obj.format_dates(date_cols=["date_created", "date_last_seen"], input_df=df)
print("format dates")
df1.show(n=5, truncate=False)
df1.printSchema()

## make_nulls_to_unknown
df2 = my_helper_obj.make_nulls_to_unknown(input_df=df1)
print("make_nulls_to_unknown")
df2.show(5)
df2.printSchema()

## trim_str_cols
df3 = my_helper_obj.trim_str_cols(input_df=df2)
print("trim_str_cols")
df3.printSchema()
df3.show(5)

## write_hive
print("write_hive")
my_helper_obj.write_to_hive(df3)

## Check hive
##df4 = spark.sql("select * from test1.cars_cleaned")
##print("check_hive")
##df4.show(5)
spark.stop()
```

`from utility.my_helpers import MyHelpers` works because Python adds the folder of the started script to its search path, and `utility` is a folder next to `main.py`.

## ▶️ Step 3: Run It with spark-submit

With all files in place, one command from the project folder starts the application:

```bash
cd spark_submit_app
spark-submit main.py
```

`spark-submit` starts a driver, runs `main.py` in it, and stops when `spark.stop()` is called. Between the Spark log lines, the console shows the `show()` tables and the schemas of each step. At the end, the folder `results/cars_cleaned` holds the ORC part files and a `_SUCCESS` marker file.

To check the result, read the folder back in a PySpark shell or a notebook:

```python
spark.read.orc("results/cars_cleaned").show(5)
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `spark-submit main.py` without other options uses the settings in the code, in `spark-defaults.conf` and the Spark defaults
- The application runs until the script ends or calls `spark.stop()`
- Relative paths, both for the input and the output, are relative to the folder where we start `spark-submit`

{{< /alert >}}

## ⚠️ Step 4: Three Details to Check Before a Cluster Run

The job works on a laptop. Before we send the same code to a cluster, three details deserve a closer look.

### Detail 1: Spark Silently Accepts Unknown Config Keys

`get_spark_session` adds `spark.` to every dictionary key. That builds the right key for `master`, but not for the others. Spark does not complain about a key it does not know: it stores it and ignores it.

| Dictionary key | Key that the loop sets | What Spark expects | Applied? |
|---|---|---|---|
| `master` | `spark.master` | `spark.master` | ✅ |
| `appName` | `spark.appName` | `spark.app.name`, or `builder.appName()` | ❌ |
| `hive_support` | `spark.hive_support` | `builder.enableHiveSupport()` | ❌ |
| `executor_memory` | `spark.executor_memory` | `spark.executor.memory` | ❌ |
| `executor_cores` | `spark.executor_cores` | `spark.executor.cores` | ❌ |
| `executor_instances` | `spark.executor_instances` | `spark.executor.instances` | ❌ |

So with this dictionary, the application does not get the name "Clean Transactions", and Hive support is not enabled. In local mode, the executor settings do not matter anyway: `local[*]` runs one executor inside the driver process with one thread per core.

To see which settings a running session really has, print them, or open the **Environment** tab of the Spark UI on port 4040:

```python
for key, value in sorted(spark.sparkContext.getConf().getAll()):
    print(key, "=", value)
```

A version of the method that uses the real keys keeps the same idea, a dictionary from the caller:

```python
    def get_spark_session(self, session_params: dict) -> SparkSession:
        builder = SparkSession.builder.appName(session_params["appName"])
        if session_params.get("hive_support"):
            builder = builder.enableHiveSupport()
        for key, value in session_params.get("conf", {}).items():
            builder = builder.config(key, value)
        return builder.getOrCreate()
```

```python
session_params_dict = {
    "appName": "Clean Transactions",
    "hive_support": True,
    "conf": {
        "spark.executor.memory": "1500M",
        "spark.executor.cores": "1",
        "spark.executor.instances": "2"
    }
}
```

The full list of keys is in the [Spark configuration documentation](https://spark.apache.org/docs/latest/configuration.html).

### Detail 2: A Master Set in Code Wins over --master

The new dictionary above has no `master` entry, and that is on purpose. Spark merges settings from three places, and the order is fixed:

| Priority | Where the setting comes from | Example |
|---|---|---|
| 1 (highest) | The code: `SparkConf` or `SparkSession.builder.config()` | `"master": "local[*]"` in `main.py` |
| 2 | Flags and `--conf` options of `spark-submit` | `--master spark://spark-master:7077` |
| 3 (lowest) | `spark-defaults.conf` | Defaults of the installation |

With `"master": "local[*]"` in the code, `spark-submit --master spark://spark-master:7077 main.py` still runs everything locally on the machine where we start the command. The job finishes without an error, but the cluster never sees it.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Keep the master URL and resource settings out of the code. Pass them on the `spark-submit` command or in `spark-defaults.conf`. Then the same `main.py` runs on a laptop, on a standalone cluster, on YARN and on Kubernetes without a code change.

{{< /alert >}}

### Detail 3: Files in a Folder Are Not a Hive Table

`write_to_hive` writes ORC files into a relative folder. On a laptop, that is the project folder. On a cluster, every executor writes its part files to its own local disk, so the result is spread over several machines. Two things change for a cluster run:

- **Input and output need shared storage** that every node can reach: HDFS from the [Hadoop article](../20240509-hadoop-deploy/), or MinIO with an `s3a://` path as in the [deployment article](../20240605-spark-deploy/#step-7-prepare-minio)
- **A Hive table needs Hive support and `saveAsTable`**, if other tools should find the data by name

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

To store the result as the Hive table `test1.cars_cleaned` that the comment in the code talks about, build the session with `enableHiveSupport()` and write with `saveAsTable`:

```python
spark.sql("CREATE DATABASE IF NOT EXISTS test1")
input_df.write.mode("overwrite").format("orc").saveAsTable("test1.cars_cleaned")
```

Then the check at the end of `main.py` works: `spark.sql("select * from test1.cars_cleaned").show(5)`. The [Hive article](../20240601-hive/) explains databases, tables and the metastore in detail.

{{< /alert >}}

## 📦 Step 5: Ship the Helper Module with --py-files

On a laptop, `main.py` finds the `utility` folder because it sits next to the script. On a cluster, other machines may need the module too. The `--py-files` option of `spark-submit` distributes `.py`, `.zip` and `.egg` files with the application and adds them to the Python search path.

### Package the Module

Add an empty `__init__.py`, so `utility` is a regular Python package, and zip the folder:

```bash
cd spark_submit_app
touch utility/__init__.py
zip -r utility.zip utility
```

### Submit to the Standalone Cluster

On the [Docker standalone cluster](../20240605-spark-deploy/#-option-2-standalone-spark-cluster-on-docker), copy the project folder into `spark_client/examples/` on your machine. The compose file mounts that folder at `/opt/examples` in the `spark-client` container, where we start `spark-submit`. The resource values below are the ones from the original dictionary, now passed as real flags:

```bash
docker exec -it spark-client bash
cd /opt/examples/spark_submit_app
spark-submit \
  --master spark://spark-master:7077 \
  --deploy-mode client \
  --name clean-cars \
  --py-files utility.zip \
  --executor-memory 1500M \
  --executor-cores 1 \
  main.py
```

Before this command does what we want, remove `master` from the dictionary in the code, as explained in Detail 2, and point the input and output paths to shared storage, as explained in Detail 3.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- In **client mode**, the driver runs where we start `spark-submit`, so `main.py` imports `utility` from the local folder
- Our helper methods only build DataFrame expressions. Spark turns them into a plan that runs in the JVM on the executors, so the executors never import `utility` for this job.
- `--py-files` becomes required as soon as Python code runs on the executors, for example a Python UDF that calls a helper function, or when the driver itself runs on the cluster in **cluster mode**
- The standalone cluster manager does not support cluster mode for Python applications. For Python in cluster mode, use YARN or Kubernetes. On Kubernetes, we can also bake the files into the container image, as in the [Kubernetes section](../20240605-spark-deploy/#-option-3-spark-on-kubernetes) of the deployment article.

{{< /alert >}}

### Make the Input a Parameter

A fixed file name ties the application to one file. With `argparse`, the caller passes the paths after the script name. Everything after `main.py` goes to the application, not to `spark-submit`:

```python
import argparse

ap = argparse.ArgumentParser()
ap.add_argument("-i", "--input", required=True, help="Input path")
ap.add_argument("-o", "--output", required=True, help="Output path")
args = ap.parse_args()

# later in main.py, use the argument in the read dictionary
read_params_dict = {
    "format": "csv",
    "header": True,
    "sep": ",",
    "inferSchema": True,
    "path": args.input
}
```

```bash
spark-submit --py-files utility.zip main.py \
  --input all_anonymized_2015_11_2017_03.csv \
  --output results/cars_cleaned
```

The `write_to_hive` method then needs a path argument instead of the fixed folder name.

## 📋 spark-submit Options Cheat Sheet

These are the options we used in this series, plus the most common ones for resources. Values come from this article and the [deployment article](../20240605-spark-deploy/); others are marked as examples.

| Option | What it does | Example |
|---|---|---|
| `--master` | Selects the cluster manager | `local[*]`, `spark://spark-master:7077`, `yarn`, `k8s://https://127.0.0.1:6443` |
| `--deploy-mode` | `client`: driver where we run the command; `cluster`: driver on the cluster | `client` |
| `--name` | Application name in the UIs | `pyspark-on-k8s`, `clean-cars` |
| `--py-files` | Ships `.py`, `.zip` or `.egg` files and adds them to the Python path | `utility.zip` |
| `--conf` | Sets any Spark property | `spark.executor.instances=1`, `spark.sql.session.timeZone=UTC` |
| `--executor-memory` | Memory per executor | `1500M` |
| `--executor-cores` | Cores per executor | `1` |
| `--num-executors` | Number of executors, the same as `spark.executor.instances` | `2` (example) |
| `--driver-memory` | Memory of the driver; the setting that counts in local mode | `2g` (example) |
| `--packages` | Downloads Maven dependencies, with their dependencies | `org.postgresql:postgresql:42.3.5` (example) |
| `--jars` | Adds JAR files that we already have | `/opt/jars/my-udfs.jar` (example) |
| `--files` | Copies small files, such as a config file, to each executor | `app.conf` (example) |

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Info:**

`spark-submit --help` prints every option of your Spark version. The official guide [Submitting Applications](https://spark.apache.org/docs/latest/submitting-applications.html) explains the master URLs, the deploy modes and the URL schemes for `--jars` (`file:`, `hdfs:`, `local:`) in detail.

{{< /alert >}}

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Keep one entry point**: `main.py` shows the flow; the helper module holds the logic
2. **Keep the master out of the code**: pass it with `--master` or in `spark-defaults.conf`
3. **Use real Spark keys**: check them in the Environment tab of the Spark UI, because unknown keys are ignored without a warning
4. **Parameterize paths**: input and output paths as arguments, never fixed names inside the code
5. **Use shared storage on a cluster**: HDFS or an S3-compatible store, never local relative paths
6. **Package modules as a zip**: one `--py-files` archive with an `__init__.py` in each package
7. **Make reruns safe**: `mode("overwrite")` or partition-wise overwrites, so a failed run can start again
8. **Fix the session time zone**: `spark.sql.session.timeZone=UTC` keeps timestamps the same on every machine
9. **Test the helpers**: each method takes a DataFrame and returns a DataFrame, so a small test DataFrame is enough to check it

{{< /alert >}}

## 🎯 Summary

We turned a notebook-style cleaning job into a PySpark application:

- ✅ **Split the code**: `main.py` as the entry point, a `MyHelpers` class in the `utility` module for the transformations
- ✅ **Cleaned used car ads**: formatted the dates, replaced nulls, empty strings and the text `None` with `Unknown`, and trimmed all string columns
- ✅ **Ran the job**: one `spark-submit main.py` command, with ORC files as the result
- ✅ **Found three cluster traps**: config keys that Spark ignores, a master in code that overrides `--master`, and a relative output folder that is not a Hive table
- ✅ **Prepared the cluster run**: a zip for `--py-files`, resource flags on the command line, and the input as a parameter

Now that our code runs as an application, the next question is how fast it runs. In the [next article](../20240609-spark-optimization/), we will look at how to optimize Spark applications.

## 📚 Related Articles

- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Clean Up Dirty Data with PySpark](../20240606-spark-cleanup-data/)
- [Spark DataFrame Operations on a Multi-Table Retail Dataset](../20240607-spark-dataframe/)
- [Optimizing Spark Applications](../20240609-spark-optimization/)
- [Hive Setup and Operations](../20240601-hive/)

If you have questions about packaging or submitting Spark applications, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
