---
title: "Clean Up Dirty Data with PySpark"
summary: "Clean a dirty retail transactions CSV with PySpark: remove special characters from text columns, strip currency signs from prices, trim spaces, cast to the right types and compare two cleaning rules with real outputs."
description: "Hands-on PySpark data cleaning with regexp_replace, trim and cast on a dirty store transactions dataset: why the target schema should not be applied at read time, how a strict regex changes multi-word values, and a final pipeline that matches the target schema."
categories: ["Spark", "Data Engineering"]
tags: ["tutorial", "spark", "pyspark", "data-cleaning", "regexp_replace", "dataframe", "schema", "jupyter"]
date: 2024-06-06
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Clean Up Dirty Data with PySpark

Real data is rarely clean. A product ID has a stray symbol at the end, a price comes as `$31` instead of `31`, and the same city appears as `New York(`, `New York!` and `New York ` with a trailing space. If we load such a file as it is, every group by, join and sum gives wrong or empty results. So before any analysis, we need columns with clean values and the right data types.

In the [previous article](../20240605-spark-deploy/), we deployed Spark locally, on Docker and on Kubernetes. In this article, we will use the local setup to clean a dirty store transactions file with PySpark. We will read the CSV, look at what is wrong, clean the text and price columns with `regexp_replace`, trim spaces, compare two cleaning rules on real outputs, and finish with a pipeline that matches a target schema.

## 🎯 What We Will Cover

- **The dataset**: what the dirty columns look like
- **The target schema**: what clean data should look like
- **Reading the CSV**: and why the target schema should not be applied at read time
- **Cleaning text columns**: `regexp_replace` with a character class
- **Cleaning currencies**: strip the currency sign and cast to `float`
- **Trimming**: remove leading and trailing spaces
- **Two cleaning rules compared**: keep spaces, or remove everything that is not a letter or a digit
- **Closing the gaps**: integer IDs, a cast date column and a final pipeline

{{< alert icon="circle-info" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A local Spark setup with Jupyter. I used Apache Spark 3.5.0 from Homebrew, Java 11 and Python 3.12.1 in a conda environment. If you directly opened this article without setting up your environment, follow the [local setup section](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac) of the deployment article first.
- The file `dirty_store_transactions.csv` in the same folder as your notebook
- Basic Python and PySpark DataFrame knowledge

{{< /alert >}}

## 📋 The Dataset

The file holds retail store transactions, one row per product sale. It has a header row and nine columns:

| Column | Meaning | Problem in the raw file |
|---|---|---|
| `STORE_ID` | Store code, for example `YR7220` | None in the rows we look at |
| `STORE_LOCATION` | City of the store | A special character or a space after the name: `New York(`, `New York+`, `New York ` |
| `PRODUCT_CATEGORY` | Category, for example `Electronics` | Should contain only letters |
| `PRODUCT_ID` | Product number | A letter or a symbol at the end: `72619323C`, `52503356^` |
| `MRP` | Maximum retail price | Currency sign: `$31` |
| `CP` | Cost price | Currency sign: `$20.77` |
| `DISCOUNT` | Discount amount | Currency sign: `$1.86` |
| `SP` | Selling price | Currency sign: `$29.14` |
| `Date` | Transaction date | Clean, in `yyyy-MM-dd` format |

Here are the first lines of the raw file:

```bash
head -6 dirty_store_transactions.csv
```

```text
STORE_ID,STORE_LOCATION,PRODUCT_CATEGORY,PRODUCT_ID,MRP,CP,DISCOUNT,SP,Date
YR7220,New York(,Electronics,12254943,$31,$20.77,$1.86,$29.14,2019-11-26
YR7220,New York+,Furniture,72619323C,$15,$9.75,$1.5,$13.5,2019-11-26
YR7220,New York ,Electronics,34161682B,$88,$62.48,$4.4,$83.6,2019-11-26
YR7220,New York!,Kitchen,79411621,$91,$58.24,$3.64,$87.36,2019-11-26
YR7220,New York,Fashion,39520263T,$85,$51,$2.55,$82.45,2019-11-26
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- Five rows already show five different spellings of the same city
- Every price has a `$` sign, so Spark cannot read these columns as numbers
- Some product IDs end with a letter or a symbol, so they are not pure numbers either

{{< /alert >}}

## 🎯 The Target Schema

This is the schema the clean data should have:

```text
root
 |-- STORE_ID: string (nullable = true)
 |-- STORE_LOCATION: string (nullable = true)
 |-- PRODUCT_CATEGORY: string (nullable = true)
 |-- PRODUCT_ID: integer (nullable = true)
 |-- MRP: float (nullable = true)
 |-- CP: float (nullable = true)
 |-- DISCOUNT: float (nullable = true)
 |-- SP: float (nullable = true)
 |-- Date_Casted: date (nullable = true)
```

And this is how a clean row should look:

```text
YR7220,New York,Electronics,12254943,31,20.77,1.86,29.14,2019-11-26
```

Two rules follow from this example:

1. String columns should not include special characters. Note that `New York` keeps its space.
2. Currency columns should not include special characters, and they should be numbers.

## 🚀 Step 1: Start Spark and Read the CSV

Open a new notebook and import what we need:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import regexp_replace, col
from pyspark.sql.types import StringType, FloatType, IntegerType, DateType, StructType, StructField
```

Start a local SparkSession:

```python
spark = SparkSession.builder.appName("DataCleaning").getOrCreate()
```

The startup prints a few `WARN` lines (host name, native Hadoop library, Spark UI port). They are normal, and the [deployment article](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac) explains each of them.

Now read the file with a header and let Spark infer the column types:

```python
df = spark.read.csv("dirty_store_transactions.csv", header=True, inferSchema=True)
```

### Why Not Read with the Target Schema?

It is tempting to write the target schema as a `StructType` and pass it to the reader. I wrote it down in my notebook too:

```python
schema = StructType([
    StructField("STORE_ID", StringType(), True),
    StructField("STORE_LOCATION", StringType(), True),
    StructField("PRODUCT_CATEGORY", StringType(), True),
    StructField("PRODUCT_ID", IntegerType(), True),
    StructField("MRP", FloatType(), True),
    StructField("CP", FloatType(), True),
    StructField("DISCOUNT", FloatType(), True),
    StructField("SP", FloatType(), True),
    StructField("Date_Casted", DateType(), True)
])
```

But the schema only describes the result. The raw values cannot be parsed into it: `$31` is not a valid float and `72619323C` is not a valid integer.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Trap:**

If you pass this schema with `spark.read.schema(schema).csv(...)`, the CSV reader runs in `PERMISSIVE` mode by default and sets every field it cannot parse to `null`. All prices would silently become `null`. Read the dirty columns as they are, clean them, and cast them at the end. Keep the `StructType` as the checklist for the final result.

{{< /alert >}}

## 🧹 Step 2: Clean Text and Currency Columns

[`regexp_replace`](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.regexp_replace.html) replaces every match of a regular expression with a new value. A negated character class such as `[^A-Za-z0-9 ]` matches every character that is **not** a letter, a digit or a space. Replacing those matches with an empty string removes them.

For the price columns, we keep only digits and the decimal point with `[^0-9.]`, then cast the result to `float`:

```python
# Clean string columns: keep letters, digits and spaces
for column in ["STORE_ID", "STORE_LOCATION", "PRODUCT_CATEGORY"]:
    df = df.withColumn(column, regexp_replace(col(column), "[^A-Za-z0-9 ]", ""))

# Clean currency columns: keep digits and the decimal point, then cast
for column in ["MRP", "CP", "DISCOUNT", "SP"]:
    df = df.withColumn(column, regexp_replace(col(column), "[^0-9.]", "").cast(FloatType()))
```

Let us look at the result:

```python
df.show()
```

```text
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
|STORE_ID|STORE_LOCATION|PRODUCT_CATEGORY|PRODUCT_ID| MRP|   CP|DISCOUNT|   SP|      Date|
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
|  YR7220|      New York|     Electronics|  12254943|31.0|20.77|    1.86|29.14|2019-11-26|
|  YR7220|      New York|       Furniture| 72619323C|15.0| 9.75|     1.5| 13.5|2019-11-26|
|  YR7220|     New York |     Electronics| 34161682B|88.0|62.48|     4.4| 83.6|2019-11-26|
|  YR7220|      New York|         Kitchen|  79411621|91.0|58.24|    3.64|87.36|2019-11-26|
|  YR7220|      New York|         Fashion| 39520263T|85.0| 51.0|    2.55|82.45|2019-11-26|
|  YR7220|      New York|         Kitchen|  93809204|37.0|24.05|    0.74|36.26|2019-11-26|
|  YR7220|      New York|       Cosmetics| 86610412D|80.0| 48.8|     6.4| 73.6|2019-11-26|
|  YR7220|      New York|         Kitchen| 52503356^|71.0| 42.6|    5.68|65.32|2019-11-26|
...
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
only showing top 20 rows
```

The prices are now numbers (`$31` became `31.0`), and `New York(` became `New York`. Two problems are still visible:

- The third row shows `New York ` with a trailing space. The space was in the raw value, and our pattern keeps spaces.
- `PRODUCT_ID` still has values like `72619323C` and `52503356^`, because we did not clean this column yet.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

A loop over column names with `withColumn` is short and readable for a handful of columns. For tens of columns, build all expressions first and apply them in one `select`, because every `withColumn` call adds a new projection to the plan.

{{< /alert >}}

## ✂️ Step 3: Trim Leading and Trailing Spaces

[`trim`](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.trim.html) removes spaces at the start and at the end of a string, and it leaves the spaces inside the value alone:

```python
from pyspark.sql.functions import trim

df = df.withColumn("STORE_ID", trim(df["STORE_ID"]))
df = df.withColumn("STORE_LOCATION", trim(df["STORE_LOCATION"]))
df = df.withColumn("PRODUCT_CATEGORY", trim(df["PRODUCT_CATEGORY"]))
```

```python
df.show()
```

```text
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
|STORE_ID|STORE_LOCATION|PRODUCT_CATEGORY|PRODUCT_ID| MRP|   CP|DISCOUNT|   SP|      Date|
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
|  YR7220|      New York|     Electronics|  12254943|31.0|20.77|    1.86|29.14|2019-11-26|
|  YR7220|      New York|       Furniture| 72619323C|15.0| 9.75|     1.5| 13.5|2019-11-26|
|  YR7220|      New York|     Electronics| 34161682B|88.0|62.48|     4.4| 83.6|2019-11-26|
|  YR7220|      New York|         Kitchen|  79411621|91.0|58.24|    3.64|87.36|2019-11-26|
...
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
only showing top 20 rows
```

The third row now shows `New York` without the trailing space. At this point, the three text columns already match the example row: `YR7220`, `New York`, `Electronics`.

## 🔀 Step 4: A Stricter Rule for Text Columns

Next, I tried a stricter rule: remove everything that is not a letter or a digit, spaces included, and apply it to `PRODUCT_ID` as well:

```python
from pyspark.sql.functions import regexp_replace

df = df.withColumn("STORE_ID", regexp_replace("STORE_ID", "[^A-Za-z0-9]", ""))
df = df.withColumn("STORE_LOCATION", regexp_replace("STORE_LOCATION", "[^A-Za-z0-9]", ""))
df = df.withColumn("PRODUCT_CATEGORY", regexp_replace("PRODUCT_CATEGORY", "[^A-Za-z0-9]", ""))
df = df.withColumn("PRODUCT_ID", regexp_replace("PRODUCT_ID", "[^A-Za-z0-9]", ""))
```

```python
df.show()
```

```text
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
|STORE_ID|STORE_LOCATION|PRODUCT_CATEGORY|PRODUCT_ID| MRP|   CP|DISCOUNT|   SP|      Date|
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
|  YR7220|       NewYork|     Electronics|  12254943|31.0|20.77|    1.86|29.14|2019-11-26|
|  YR7220|       NewYork|       Furniture| 72619323C|15.0| 9.75|     1.5| 13.5|2019-11-26|
|  YR7220|       NewYork|     Electronics| 34161682B|88.0|62.48|     4.4| 83.6|2019-11-26|
|  YR7220|       NewYork|         Kitchen|  79411621|91.0|58.24|    3.64|87.36|2019-11-26|
|  YR7220|       NewYork|         Fashion| 39520263T|85.0| 51.0|    2.55|82.45|2019-11-26|
|  YR7220|       NewYork|         Kitchen|  93809204|37.0|24.05|    0.74|36.26|2019-11-26|
|  YR7220|       NewYork|       Cosmetics| 86610412D|80.0| 48.8|     6.4| 73.6|2019-11-26|
|  YR7220|       NewYork|         Kitchen|  52503356|71.0| 42.6|    5.68|65.32|2019-11-26|
...
+--------+--------------+----------------+----------+----+-----+--------+-----+----------+
only showing top 20 rows
```

The symbol in `52503356^` is gone. But this output also shows two new problems:

- `New York` became `NewYork`. The stricter rule changed the meaning of a multi-word value, and it no longer matches the example row.
- `72619323C` keeps its letter, because the pattern allows letters.

Let us check the schema:

```python
df.printSchema()
```

```text
root
 |-- STORE_ID: string (nullable = true)
 |-- STORE_LOCATION: string (nullable = true)
 |-- PRODUCT_CATEGORY: string (nullable = true)
 |-- PRODUCT_ID: string (nullable = true)
 |-- MRP: float (nullable = true)
 |-- CP: float (nullable = true)
 |-- DISCOUNT: float (nullable = true)
 |-- SP: float (nullable = true)
 |-- Date: date (nullable = true)
```

Compared with the target schema, the four price columns are correct. Two differences are left: `PRODUCT_ID` is a `string` instead of an `integer`, and the date column is called `Date` instead of `Date_Casted`. Spark 3.5 inferred the `yyyy-MM-dd` values as `date`, so only the name is different.

## 📊 Before and After, Column by Column

This table puts the two rules side by side, with values taken from the raw file and the outputs above:

| Column | Raw value | Keep spaces + trim | Strict rule | Target |
|---|---|---|---|---|
| `STORE_LOCATION` | `New York(` | `New York` ✅ | `NewYork` ❌ | `New York` |
| `STORE_LOCATION` | `New York ` | `New York` ✅ | `NewYork` ❌ | `New York` |
| `PRODUCT_CATEGORY` | `Electronics` | `Electronics` ✅ | `Electronics` ✅ | `Electronics` |
| `PRODUCT_ID` | `52503356^` | not cleaned ❌ | `52503356` ⚠️ string | `52503356` (integer) |
| `PRODUCT_ID` | `72619323C` | not cleaned ❌ | `72619323C` ❌ | `72619323` (integer) |
| `MRP` | `$31` | `31.0` ✅ | `31.0` ✅ | `31` (float) |
| `Date` | `2019-11-26` | `2019-11-26` ⚠️ name | `2019-11-26` ⚠️ name | `Date_Casted` (date) |

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- Keep the space in the character class for names, then `trim`. This gives `New York`, as the example row expects.
- A stricter pattern is fine for codes, but it joins multi-word values together
- An ID column needs its own rule: if the target is an integer, keep only digits
- Check `printSchema()` against the target schema after every larger step

{{< /alert >}}

## 🛠️ Step 5: Close the Gaps in One Pipeline

With these findings, the final pipeline uses one rule per column type:

- Text columns: keep letters, digits and spaces, then trim
- `PRODUCT_ID`: keep only digits, then cast to `integer`
- Prices: keep digits and the decimal point, then cast to `float`
- Date: cast to `date` and store it as `Date_Casted`

```python
from pyspark.sql import functions as F
from pyspark.sql.types import FloatType, IntegerType, DateType

raw_df = spark.read.csv("dirty_store_transactions.csv", header=True, inferSchema=True)

clean_df = raw_df

for column in ["STORE_ID", "STORE_LOCATION", "PRODUCT_CATEGORY"]:
    clean_df = clean_df.withColumn(
        column, F.trim(F.regexp_replace(F.col(column), "[^A-Za-z0-9 ]", ""))
    )

clean_df = clean_df.withColumn(
    "PRODUCT_ID", F.regexp_replace(F.col("PRODUCT_ID"), "[^0-9]", "").cast(IntegerType())
)

for column in ["MRP", "CP", "DISCOUNT", "SP"]:
    clean_df = clean_df.withColumn(
        column, F.regexp_replace(F.col(column), "[^0-9.]", "").cast(FloatType())
    )

clean_df = clean_df.withColumn("Date_Casted", F.col("Date").cast(DateType())).drop("Date")

clean_df.printSchema()
clean_df.show(5)
```

Compare the `printSchema()` result with the target schema at the top. Then check that the dirty spellings are gone, for example with the distinct locations:

```python
clean_df.select("STORE_LOCATION").distinct().show()
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Removing the trailing letter from `72619323C` assumes the letter is noise. That is the case for the target schema here, which expects an integer ID. In a real project, confirm with the data owner first: a letter may be a valid part of an ID, and then the column must stay a string.

{{< /alert >}}

### Count the Nulls After Casting

A cast that fails returns `null` without an error. A quick null count per column shows whether any value could not be converted:

```python
clean_df.select(
    [F.sum(F.col(c).isNull().cast("int")).alias(c) for c in clean_df.columns]
).show()
```

In a clean result, every column shows `0`. If a price column shows a number above zero, look at the raw values of those rows: they contain a pattern that the regular expression did not expect.

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Look at the raw file first**: a `head` or a `df.show()` tells you more than any assumption
2. **Read dirty columns as they are**: apply the target types with `cast` after cleaning, not in the reader
3. **One rule per column type**: names, codes, IDs and amounts need different patterns
4. **Prefer allow lists**: `[^0-9.]` (keep only what is valid) is safer than a list of characters to remove
5. **Trim after replacing**: removing a symbol can leave a space at the end of a value
6. **Count nulls after every cast**: a failed cast is silent
7. **Keep the target schema in code**: compare `printSchema()` against it in a test or a check step
8. **Do not overwrite the raw data**: write the clean result to a new location so you can rerun the job

{{< /alert >}}

## 🎯 Summary

We cleaned a dirty retail transactions file with PySpark:

- ✅ **Inspected the raw file**: special characters in city names, currency signs in prices and symbols in product IDs
- ✅ **Kept the target schema as a checklist**: and did not apply it at read time, where dirty values would become `null`
- ✅ **Cleaned text and prices**: with `regexp_replace` and `cast(FloatType())`
- ✅ **Trimmed spaces**: so `New York ` became `New York`
- ✅ **Compared two rules**: the strict rule turned `New York` into `NewYork`, so names keep their spaces
- ✅ **Closed the gaps**: digits-only integer IDs, a `Date_Casted` column and a null check after casting

In the [next article](../20240607-spark-dataframe/), we will go further with Spark DataFrame operations on a multi-table retail dataset.

## 📚 Related Articles

- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Spark DataFrame Operations on a Multi-Table Retail Dataset](../20240607-spark-dataframe/)
- [Submitting a PySpark Application with spark-submit](../20240608-spark-submit/)
- [Optimizing Spark Applications: Joins, Caching, Partitions and AQE](../20240609-spark-optimization/)
- [Processing Complex Nested JSON with Spark](../20240609-spark-json-process/)

If you have questions about cleaning data with PySpark, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
