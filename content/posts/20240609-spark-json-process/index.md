---
title: "Processing Complex Nested JSON with Spark"
summary: "Turn JSON arrays that are stored as text inside a CSV file into flat Spark tables with from_json and explode, without losing the rows that have an empty list."
description: "Step by step PySpark guide on the TMDB 5000 credits dataset: read a CSV with JSON string columns, set the quote and escape options, define an ArrayType schema, parse with from_json, explode the cast and crew arrays into one row per person, keep movies with empty lists, and check that all 4803 movies are still there."
categories: ["Spark", "Data Engineering"]
tags: ["tutorial", "spark", "pyspark", "json", "from_json", "explode", "nested-data", "schema", "csv"]
date: 2024-06-09
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Processing Complex Nested JSON with Spark

Nested JSON shows up everywhere in data engineering: an API response saved in a database column, an order event with a list of items, or a CSV export where one column holds a whole JSON array. Spark reads such a file without any problem, but a column full of JSON text is not useful yet. We cannot filter on a person's name, count people per department or join on an id while the structure is hidden inside a string.

In the [previous article](../20240609-spark-optimization/), we made Spark jobs faster with better joins, caching and partitioning. In this article, we will take a movie credits file where every row holds the full cast and crew of one movie as JSON text, and turn it into two flat tables: one row per actor and one row per crew member. We will parse the JSON with an explicit schema, explode the arrays, and make sure that no movie gets lost on the way.

## 🎯 What We Will Cover

- **The dataset**: a CSV file with JSON arrays inside two of its columns
- **Reading the CSV**: the quote and escape options that keep the JSON in one column
- **The schema**: `ArrayType` of `StructType` for a list of JSON objects
- **Parsing**: `from_json` turns text into a real array of structs
- **Flattening**: `explode`, and what it does with empty arrays
- **Selecting nested fields**: dot notation and aliases
- **Checking the result**: all 4803 movies must still be there
- **A shorter version**: `explode_outer` and one reusable function

{{< alert icon="circle-info" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A working PySpark setup with Jupyter. If you directly opened this article without setting up your environment, follow the [local setup](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac) in the deployment article first.
- The file `tmdb_5000_credits.csv` from the [TMDB 5000 Movie Dataset on Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)
- Basic DataFrame knowledge: `select`, `withColumn` and `alias`, as used in the [DataFrame operations article](../20240607-spark-dataframe/)

{{< /alert >}}

## 📋 The Dataset

The TMDB 5000 Movie Dataset comes with two files. We use only the credits file. It has one row per movie and four columns:

| Column | Content |
|---|---|
| `movie_id` | The TMDB id of the movie |
| `title` | The movie title |
| `cast` | A JSON array with one object per actor |
| `crew` | A JSON array with one object per crew job |

Let us look at the start of the file:

```bash
head -c 400 tmdb_5000_credits.csv
```

```text
movie_id,title,cast,crew
19995,Avatar,"[{""cast_id"": 242, ""character"": ""Jake Sully"", ""credit_id"": ""5602a8a7c3a3685532001c9a"", ""gender"": 2, ""id"": 65731, ""name"": ""Sam Worthington"", ""order"": 0}, {""cast_id"": 3, ""character"": ""Neytiri"", ""credit_id"": ""52fe48009251416c750ac9cb"", ""gender"": 1, ""id"": 8691, ""name"": ""Zoe Saldana"", ""order"": 1}, {""cast_id"": 25, ""characte
```

Two things are important here:

1. The whole JSON array sits inside one quoted CSV field. The array contains commas, so the CSV reader must respect the quotes, or it will cut the JSON into many columns.
2. Inside the quoted field, every JSON double quote is written twice (`""`). This is the common way to escape a quote in CSV files.

The objects in the two arrays have these keys:

| Array | Keys in each object |
|---|---|
| `cast` | `cast_id`, `character`, `credit_id`, `gender`, `id`, `name`, `order` |
| `crew` | `credit_id`, `department`, `gender`, `id`, `job`, `name` |

The file has 4803 rows, one for each movie. Not every movie has people in both lists: 43 movies have an empty `cast` array (`[]`) and 28 movies have an empty `crew` array. We will come back to these movies in Step 4, because they are the main trap when we flatten this data.

### The Target Tables

We want two flat tables:

- **credits_cast**: `movie_id`, `title`, `cast_id`, `character`, `credit_id`, `gender`, `id`, `name`, with one row per actor in a movie
- **credits_crew**: `movie_id`, `title`, `credit_id`, `department`, `gender`, `id`, `job`, `name`, with one row per crew job in a movie

The rule for both tables: the distinct count of `movie_id` must be 4803. Every movie of the input must still be in the output, also the movies without any actor or crew member.

![From a CSV row with a JSON string to one row per actor](json-explode-flow.png)

## 🚀 Step 1: Read the CSV with the Right Quote and Escape Options

First, we start a SparkSession and read the file. We do not ask Spark to infer the schema, so all four columns arrive as strings. This is what we want for `cast` and `crew`, because we will parse them ourselves.

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import explode, from_json, col, lit, when, size, array
from pyspark.sql.types import ArrayType, StructType, StructField, StringType, IntegerType

# Initialize Spark Session
spark = SparkSession.builder.appName("Extract Cast Data").getOrCreate()

# Path to the CSV file
csv_file_path = "data/tmdb_5000_credits.csv"  # Update this path

# Read CSV file
df = spark.read \
    .option("header", "true") \
    .option("quote", "\"") \
    .option("escape", "\"") \
    .csv(csv_file_path)
```

The `quote` option tells Spark which character starts and ends a quoted field. The double quote is already the default, so this line only makes the intent visible. The `escape` option is the one that matters: by default, Spark expects a backslash before a quote inside a quoted field. This file doubles the quote instead, so we set the escape character to `"`. Then Spark reads `""` as one quote that belongs to the value, and the whole JSON array stays in the `cast` column.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- A CSV field that contains commas must be quoted, and the reader must know the quote character
- Spark's default escape character is a backslash; files that double the quotes need `escape` set to `"`
- Without `inferSchema`, all columns are strings, also `movie_id`. Cast it with `col("movie_id").cast("int")` if you need a number

{{< /alert >}}

## 🧩 Step 2: Define the Schema of the JSON Arrays

Each `cast` value is a list of JSON objects. In Spark types, a list is an `ArrayType` and an object is a `StructType`. So the schema of the whole column is an array of structs, and each `StructField` maps one JSON key to a Spark type:

```python
# Define the schema for the nested JSON in the 'cast' column
cast_schema = ArrayType(StructType([
    StructField("cast_id", IntegerType()),
    StructField("character", StringType()),
    StructField("credit_id", StringType()),
    StructField("gender", IntegerType()),
    StructField("id", IntegerType()),
    StructField("name", StringType()),
]))
```

Look at the keys in the file again: the cast objects also have an `order` key, but our schema does not list it. This is fine. `from_json` reads only the keys that the schema asks for and ignores the rest. A schema is also a filter: we keep only the fields that the target table needs.

The schema for the `crew` column follows the same pattern with the crew keys:

```python
# Define the schema for the nested JSON in the 'crew' column
crew_schema = ArrayType(StructType([
    StructField("credit_id", StringType()),
    StructField("department", StringType()),
    StructField("gender", IntegerType()),
    StructField("id", IntegerType()),
    StructField("job", StringType()),
    StructField("name", StringType()),
]))
```

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

If a JSON structure is large and you do not want to write the schema by hand, let Spark suggest one from a sample value with `schema_of_json`. Use the result as a starting point, then fix the types and remove the fields you do not need:

```python
from pyspark.sql.functions import schema_of_json

sample = df.select("crew").first()[0]
print(spark.range(1).select(schema_of_json(lit(sample))).first()[0])
```

{{< /alert >}}

## 🔍 Step 3: Parse the JSON with from_json

Now we replace the JSON text with a real array of structs. `from_json` takes the column and the schema, and returns a new column of the schema type:

```python
# Parse 'cast' column JSON string into structured format
df = df.withColumn("cast", from_json("cast", cast_schema))

# Replace null 'cast' columns with an empty array
df = df.withColumn("cast", when(col("cast").isNull(), array()).otherwise(col("cast")))
```

After the first line, `cast` is no longer a string. It is an `array<struct<cast_id:int, character:string, ...>>`, and Spark can reach every field inside it.

The second line is a safety net. When `from_json` cannot parse a value, for example because the text is broken or missing, it returns `null` instead of failing the job. We turn every `null` into an empty array, so the next step only has to deal with one case: an array that is empty or not.

## 💥 Step 4: Explode the Array without Losing Movies

`explode` creates one output row for every element of an array. The other columns of the row, here `movie_id` and `title`, are copied to every new row. A movie with 20 actors becomes 20 rows.

There is a catch: when the array is empty, `explode` creates no row at all. The 43 movies with an empty cast list would disappear from the result, and the distinct count of `movie_id` would be lower than 4803.

To keep these movies, we give `explode` an array with one `null` element when the real array is empty:

```python
# Explode 'cast' column; an empty array becomes one row with a null struct
df = df.withColumn(
    "cast",
    explode(
        when(size(col("cast")) > 0, col("cast"))
        .otherwise(
            array(
                lit(None).cast(
                    "struct<cast_id:int,character:string,credit_id:string,gender:int,id:int,name:string>"
                )
            )
        )
    ),
)
```

Read it from the inside out:

1. `size(col("cast")) > 0` checks if the movie has at least one actor.
2. If yes, we explode the real array.
3. If no, we build an array with a single element: `lit(None)` cast to the same struct type as the real elements. The types must match, because both branches of `when` and `otherwise` must return the same type.
4. `explode` then returns one row for this movie, with `null` in every actor field.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `explode` returns one row per array element and no row for an empty or `null` array
- An array with one `null` element keeps the parent row and fills the child fields with `null`
- The struct type string must match the schema of the real elements, field by field

{{< /alert >}}

## 📋 Step 5: Select the Nested Fields as Flat Columns

After the explode, every row has one struct in the `cast` column. Dot notation reaches into the struct, and `alias` gives each field its final column name:

```python
# Select and rename necessary columns
df_final = df.select(
    col("movie_id"),
    col("title"),
    col("cast.cast_id").alias("cast_id"),
    col("cast.character").alias("character"),
    col("cast.credit_id").alias("credit_id"),
    col("cast.gender").alias("gender"),
    col("cast.id").alias("id"),
    col("cast.name").alias("name")
)

# Show the results
df_final.show(truncate=False)

# Check distinct movie_id count again
distinct_movie_id_count = df_final.select("movie_id").distinct().count()
print(f"Distinct movie_id count: {distinct_movie_id_count}")
```

```text
+--------+------+-------+-------------------------+------------------------+------+-------+-------------------+
|movie_id|title |cast_id|character                |credit_id               |gender|id     |name               |
+--------+------+-------+-------------------------+------------------------+------+-------+-------------------+
|19995   |Avatar|242    |Jake Sully               |5602a8a7c3a3685532001c9a|2     |65731  |Sam Worthington    |
|19995   |Avatar|3      |Neytiri                  |52fe48009251416c750ac9cb|1     |8691   |Zoe Saldana        |
|19995   |Avatar|25     |Dr. Grace Augustine      |52fe48009251416c750aca39|1     |10205  |Sigourney Weaver   |
|19995   |Avatar|4      |Col. Quaritch            |52fe48009251416c750ac9cf|2     |32747  |Stephen Lang       |
|19995   |Avatar|5      |Trudy Chacon             |52fe48009251416c750ac9d3|1     |17647  |Michelle Rodriguez |
|19995   |Avatar|8      |Selfridge                |52fe48009251416c750ac9e1|2     |1771   |Giovanni Ribisi    |
|19995   |Avatar|7      |Norm Spellman            |52fe48009251416c750ac9dd|2     |59231  |Joel David Moore   |
|19995   |Avatar|9      |Moat                     |52fe48009251416c750ac9e5|1     |30485  |CCH Pounder        |
...
|19995   |Avatar|38     |Shuttle Crew Chief       |52fe48009251416c750aca73|2     |1019578|Peter Dillon       |
|19995   |Avatar|39     |Tractor Operator / Troupe|52fe48009251416c750aca77|0     |91443  |Kevin Dorman       |
+--------+------+-------+-------------------------+------------------------+------+-------+-------------------+
only showing top 20 rows

Distinct movie_id count: 4803
```

The first rows of Avatar show what we wanted: one row per actor, with the movie columns repeated and every JSON key in its own typed column. The count check prints 4803, so every movie of the input is still in the table, also the movies without any actor.

In TMDB data, `gender` is a code: 1 stands for female, 2 for male and 0 for not set. We keep the code as it is; a lookup table or a `when` expression can turn it into a label later.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

When you want all fields of a struct with their original names, `select("cast.*")` is shorter than one `col(...).alias(...)` per field:

```python
df_final = df.select("movie_id", "title", "cast.*")
```

The explicit version above is still useful when you rename fields or keep only some of them.

{{< /alert >}}

## 👥 Step 6: The Same Steps for the Crew Table

The crew table needs the same five steps with the crew schema and the crew fields. Here is the complete code in one block, ready to run in a second notebook:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import explode, from_json, col, lit, when, size, array
from pyspark.sql.types import ArrayType, StructType, StructField, StringType, IntegerType

# Initialize Spark Session
spark = SparkSession.builder.appName("Extract Crew Data").getOrCreate()

# Define the schema for the nested JSON in the 'crew' column
crew_schema = ArrayType(StructType([
    StructField("credit_id", StringType()),
    StructField("department", StringType()),
    StructField("gender", IntegerType()),
    StructField("id", IntegerType()),
    StructField("job", StringType()),
    StructField("name", StringType()),
]))

# Path to the CSV file
csv_file_path = "data/tmdb_5000_credits.csv"  # Update this path

# Read CSV file
df = spark.read.option("header", "true").option("quote", "\"").option("escape", "\"").csv(csv_file_path)

# Parse 'crew' column JSON string into structured format
df = df.withColumn("crew", from_json("crew", crew_schema))

# Replace null 'crew' columns with an empty array
df = df.withColumn("crew", when(col("crew").isNull(), array()).otherwise(col("crew")))

# Explode 'crew' column; an empty array becomes one row with a null struct
df = df.withColumn(
    "crew",
    explode(
        when(size(col("crew")) > 0, col("crew"))
        .otherwise(
            array(
                lit(None).cast(
                    "struct<credit_id:string,department:string,gender:int,id:int,job:string,name:string>"
                )
            )
        )
    ),
)

# Select and rename necessary columns
df_final = df.select(
    col("movie_id"),
    col("title"),
    col("crew.credit_id").alias("credit_id"),
    col("crew.department").alias("department"),
    col("crew.gender").alias("gender"),
    col("crew.id").alias("id"),
    col("crew.job").alias("job"),
    col("crew.name").alias("name")
)

# Show the results
df_final.show(truncate=False)

# Check distinct movie_id count again
distinct_movie_id_count = df_final.select("movie_id").distinct().count()
print(f"Distinct movie_id count: {distinct_movie_id_count}")
```

When I ran this second notebook, the session of the cast notebook was still open, and the log shows it right away:

```text
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
24/02/08 17:54:34 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
24/02/08 17:54:34 WARN Utils: Service 'SparkUI' could not bind on port 4040. Attempting port 4041.
```

Each SparkSession starts its own web UI. Port 4040 was already taken, so the crew session moved to port 4041. Nothing is wrong, but remember the port when you open the Spark UI, or stop the first session with `spark.stop()` before you start the next one. The `NativeCodeLoader` line is the usual warning of a local Spark without native Hadoop libraries, and we can ignore it.

The result:

```text
+--------+------+------------------------+-----------------+------+----+------------------------+------------------+
|movie_id|title |credit_id               |department       |gender|id  |job                     |name              |
+--------+------+------------------------+-----------------+------+----+------------------------+------------------+
|19995   |Avatar|52fe48009251416c750aca23|Editing          |0     |1721|Editor                  |Stephen E. Rivkin |
|19995   |Avatar|539c47ecc3a36810e3001f87|Art              |2     |496 |Production Design       |Rick Carter       |
|19995   |Avatar|54491c89c3a3680fb4001cf7|Sound            |0     |900 |Sound Designer          |Christopher Boyes |
|19995   |Avatar|54491cb70e0a267480001bd0|Sound            |0     |900 |Supervising Sound Editor|Christopher Boyes |
|19995   |Avatar|539c4a4cc3a36810c9002101|Production       |1     |1262|Casting                 |Mali Finn         |
|19995   |Avatar|5544ee3b925141499f0008fc|Sound            |2     |1729|Original Music Composer |James Horner      |
|19995   |Avatar|52fe48009251416c750ac9c3|Directing        |2     |2710|Director                |James Cameron     |
|19995   |Avatar|52fe48009251416c750ac9d9|Writing          |2     |2710|Writer                  |James Cameron     |
|19995   |Avatar|52fe48009251416c750aca17|Editing          |2     |2710|Editor                  |James Cameron     |
|19995   |Avatar|52fe48009251416c750aca29|Production       |2     |2710|Producer                |James Cameron     |
|19995   |Avatar|52fe48009251416c750aca3f|Writing          |2     |2710|Screenplay              |James Cameron     |
...
|19995   |Avatar|52fe48009251416c750aca57|Costume & Make-Up|1     |8527|Costume Design          |Deborah Lynn Scott|
+--------+------+------------------------+-----------------+------+----+------------------------+------------------+
only showing top 20 rows

Distinct movie_id count: 4803
```

Again, all 4803 movies are in the table. The crew rows also show something about the grain of this table: James Cameron appears five times for Avatar, as Director, Writer, Editor, Producer and Screenplay. His person `id` (2710) is the same in all five rows, but the `credit_id` is different. Christopher Boyes has two rows in the Sound department for the same reason.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

In the crew table, one row is one job of one person in one movie, not one person. Use `credit_id` as the unique key of a row. If you count people per movie, count `distinct id`, or you will count a person once for every job.

{{< /alert >}}

## 📊 Before and After

| | Input CSV | credits_cast | credits_crew |
|---|---|---|---|
| One row is | one movie | one actor in one movie | one job of one person in one movie |
| People data | JSON text in `cast` and `crew` | typed columns | typed columns |
| Unique key of a row | `movie_id` | `credit_id` | `credit_id` |
| Movies without people | in the file | kept, with `null` fields | kept, with `null` fields |
| Distinct `movie_id` | 4803 | 4803 ✅ | 4803 ✅ |

## 🛠️ A Shorter Version with explode_outer

The `when`, `size` and `null` struct construction works, but Spark has a function for exactly this case: `explode_outer`. It behaves like `explode`, but for a `null` or empty array it returns one row with `null` instead of no row. With it, and with `select("cast.*")` from the earlier tip, both tables come from one small function:

```python
from pyspark.sql import DataFrame
from pyspark.sql.functions import col, explode_outer, from_json

def flatten_json_array(df: DataFrame, column: str, schema) -> DataFrame:
    """Parse a JSON array column and return one row per element."""
    return (
        df.withColumn(column, from_json(col(column), schema))
          .withColumn(column, explode_outer(col(column)))
          .select("movie_id", "title", f"{column}.*")
    )

raw_df = spark.read \
    .option("header", "true") \
    .option("escape", "\"") \
    .csv(csv_file_path) \
    .cache()

credits_cast = flatten_json_array(raw_df, "cast", cast_schema)
credits_crew = flatten_json_array(raw_df, "crew", crew_schema)
```

The column order of the result follows the field order of each schema, so it matches the target tables. We read the file once and `cache()` it, because both tables start from the same input. The [optimization article](../20240609-spark-optimization/) explains when caching pays off.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

When you replace working code with a shorter version, run the same checks again before you trust it: the distinct count of `movie_id` must still be 4803 in both tables, and the total row count must be the same as with the long version.

{{< /alert >}}

### Save the Tables

Once the checks pass, write the flat tables to a columnar format, so the next jobs do not have to parse the JSON again:

```python
credits_cast.write.mode("overwrite").parquet("output/credits_cast")
credits_crew.write.mode("overwrite").parquet("output/credits_crew")
```

Parquet can also store nested types. If a later job needs the whole cast list of a movie, you can also save the parsed array without exploding it, and explode only where a flat view is needed. The [DataFrame operations article](../20240607-spark-dataframe/) shows more about writing Parquet files.

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Best Practices for Nested JSON:**

1. **Check the CSV quoting first**: JSON inside CSV needs the right `quote` and `escape` options, or the columns break apart
2. **Write the schema explicitly**: you get stable types, and the schema also filters out keys you do not need
3. **Decide about empty arrays before you explode**: `explode` drops the parent row, `explode_outer` keeps it with `null` values
4. **Count the parent key after every explode**: a distinct count of `movie_id` shows at once if rows got lost
5. **Know the grain of the new table**: here one row is one credit, so `credit_id` is the key, not the person `id`
6. **Read the source once**: cache the input when several tables come from the same file
7. **Store the result in a columnar format**: parse the JSON once, not in every job that reads the data

{{< /alert >}}

## 🎯 Summary

We turned a CSV file with JSON arrays in its columns into two flat, typed tables:

- ✅ **Reading**: the `escape` option keeps a JSON array with doubled quotes in one CSV column
- ✅ **Schema**: an `ArrayType` of `StructType` describes a list of JSON objects, and keys outside the schema are ignored
- ✅ **Parsing**: `from_json` turns the text into an array of structs, and returns `null` for values it cannot parse
- ✅ **Flattening**: `explode` returns one row per element; an array with one `null` struct, or `explode_outer`, keeps the movies with empty lists
- ✅ **Checking**: both tables still have 4803 distinct movies
- ✅ **Grain**: in the crew table, one person can have several rows in one movie, one per job

So far, all our data was at rest in files and databases. In the [next article](../20240609-spark-streaming/), we will move to data in motion and build a Spark Streaming application that reads from Kafka, processes the events and writes them back to Kafka.

## 📚 Related Articles

- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Clean Up Dirty Data with PySpark](../20240606-spark-cleanup-data/)
- [Spark DataFrame Operations on a Multi-Table Retail Dataset](../20240607-spark-dataframe/)
- [Optimizing Spark Applications: Joins, Caching, Partitions and AQE](../20240609-spark-optimization/)
- [Spark Structured Streaming Hands On: From Kafka to Kafka](../20240609-spark-streaming/)

If you have questions about processing nested data with Spark, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
