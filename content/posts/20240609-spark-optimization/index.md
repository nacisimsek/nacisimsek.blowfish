---
title: "Optimizing Spark Applications: Joins, Caching, Partitions and AQE"
summary: "Practical Spark tuning with explain plans and sample timings: where settings come from, resources and parallelism, cache and persist, broadcast hash join versus sort merge join, bucketing, partitioning, spark.sql.shuffle.partitions and Adaptive Query Execution."
description: "Learn how to make PySpark applications faster: configuration precedence, executor memory and dynamic allocation, partitions and tasks, cache and persist with storage levels, broadcast hash join and shuffle sort merge join in explain plans, bucketed and partitioned Hive tables, spark.sql.shuffle.partitions and Adaptive Query Execution, with a symptom to fix table."
categories: ["Spark", "Data Engineering", "Performance"]
tags: ["tutorial", "spark", "pyspark", "optimization", "performance", "joins", "broadcast-join", "bucketing", "partitioning", "shuffle", "aqe", "cache"]
date: 2024-06-09
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Optimizing Spark Applications: Joins, Caching, Partitions and AQE

A Spark job that works is not yet a Spark job that works well. The same query can finish in a few seconds or run for minutes, and the code is often not the reason. The reason is how much data Spark moves over the network, how often it computes the same DataFrame again, and how the data is laid out on disk. Most slow jobs have one of a few causes: a shuffle that was not needed, a DataFrame that is computed again for every action, or too many or too few partitions.

In the [previous article](../20240608-spark-submit/), we packaged a cleaning job as an application and ran it with `spark-submit`. In this article, we will look at the main tools to make Spark applications faster. We will read explain plans to see what Spark really does with a query, and we will compare sample timings before and after each change.

## 🎯 What We Will Cover

- **Settings**: the three places where Spark settings come from, and which one wins
- **Resources**: executor memory, dynamic allocation and shuffle buffers
- **Parallelism**: how partitions, tasks and cores relate
- **Cache and persist**: keep a reused DataFrame instead of computing it again
- **Join strategies**: broadcast hash join versus shuffle sort merge join in the explain plan
- **Bucketing**: pay the shuffle once at write time
- **Partitioning**: `repartition`, `coalesce` and `partitionBy`
- **Shuffle partitions**: tuning `spark.sql.shuffle.partitions`
- **Adaptive Query Execution**: let Spark fix the plan at runtime
- **A symptom to fix table**: what to try for which problem

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A working Spark setup. If you directly opened this article without setting up your environment, follow the [deployment article](../20240605-spark-deploy/) first (local Spark 3.5.0 or the Spark 3.4.1 standalone cluster on Docker).
- For the bucketing and partitioning examples: Spark with Hive support, because bucketed tables need a metastore. The [Hadoop cluster](../20240509-hadoop-deploy/) with [Hive](../20240601-hive/) from the earlier articles works, together with the [short note on YARN](../20240605-spark-deploy/#-a-short-note-on-yarn) in the deployment article.
- The retail_db tables `orders`, `order_items` and `products` from the [DataFrame operations article](../20240607-spark-dataframe/)
- Basic DataFrame knowledge: `join`, `groupBy`, `agg`

{{< /alert >}}

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

The timings in this article come from one run each, on a small single-node YARN and HDFS setup (and a `local[2]` session for the cache examples). They show the direction of a change, not a benchmark. Run the same code on your own data and compare the stages in the Spark UI.

{{< /alert >}}

## ⚙️ Step 1: Know Where Your Settings Come From

Before we tune anything, we need to know where a setting is read from. Spark accepts properties from three places:

1. **Files in `$SPARK_HOME/conf`**: `spark-defaults.conf` for properties, `spark-env.sh` for environment variables per machine, and `log4j2.properties` for logging. Spark ships them as `.template` files: copy a template without the `.template` suffix, and Spark reads it.
2. **Flags of `spark-submit`**: `--conf key=value` or the short flags such as `--executor-memory`.
3. **The application code**: `SparkSession.builder.config(...)` before the session starts, or `spark.conf.set(...)` at runtime.

On the command line it looks like this:

```bash
spark-submit \
  --conf spark.sql.shuffle.partitions=5 \
  --conf spark.executor.memory=2g \
  main.py
```

And in the code like this:

```python
from pyspark.sql import SparkSession

spark = (SparkSession.builder
         .master("local[*]")
         .appName("SparkConfig")
         .config("spark.sql.shuffle.partitions", 5)
         .config("spark.driver.memory", "2g")
         .getOrCreate())
```

When the same key appears in more than one place, the [Spark configuration documentation](https://spark.apache.org/docs/latest/configuration.html) defines the order: properties set in the code win, then the `spark-submit` flags, then `spark-defaults.conf`. We saw this order in action in the [spark-submit article](../20240608-spark-submit/), where a master URL in the code silently won over `--master`.

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Not every setting can change after the application has started. Most `spark.sql.*` settings, such as `spark.sql.shuffle.partitions`, can change at runtime with `spark.conf.set()`. Memory and core settings are read when the JVMs start. For example, the documentation says that in client mode `spark.driver.memory` must not be set in the code, because the driver JVM is already running at that point: use `--driver-memory` or `spark-defaults.conf` instead. `spark.conf.isModifiable("spark.sql.shuffle.partitions")` tells you if a key can change at runtime.

{{< /alert >}}

To see which values a running application really uses, open the **Environment** tab of the Spark UI on port 4040, or print the configuration as shown in the [spark-submit article](../20240608-spark-submit/#detail-1-spark-silently-accepts-unknown-config-keys).

### Quiet the Logs

A tuning session produces a lot of output, and `INFO` lines hide the numbers we want to see. Spark 3.3 and later use Log4j 2. Copy the template and change the root level from `info` to `warn`:

```bash
cd $SPARK_HOME/conf
cp log4j2.properties.template log4j2.properties
sed -i 's/^rootLogger.level = info/rootLogger.level = warn/' log4j2.properties
```

On macOS, use `sed -i ''` instead of `sed -i`. For one session only, `spark.sparkContext.setLogLevel("WARN")` does the same, as the startup message of every PySpark session suggests.

## 🧰 Step 2: Size the Resources

Spark settings that decide whether a big job finishes at all touch three components: the driver, the executors and the shuffle service on the executors.

### Executor Memory

Inside each executor, one region of the heap is shared by **execution memory** (shuffles, joins, sorts and aggregations) and **storage memory** (cached DataFrames). Two settings control it:

| Setting | Default | What it controls |
|---|---|---|
| `spark.memory.fraction` | `0.6` | Share of the heap (minus 300 MB reserved) for execution and storage together |
| `spark.memory.storageFraction` | `0.5` | Part of that region where cached data is safe from eviction |

Execution and storage can borrow from each other, so the defaults work for many jobs. A job that does heavy joins and aggregations but caches little can give execution more room. The bucketing examples later in this article use such a session:

```python
spark = (SparkSession.builder
         .master("yarn")
         .appName("Spark Bucketing")
         .enableHiveSupport()
         .config("spark.sql.shuffle.partitions", 4)
         .config("spark.serializer", "org.apache.spark.serializer.KryoSerializer")
         .config("spark.memory.fraction", "0.8")
         .config("spark.memory.storageFraction", "0.1")
         .getOrCreate())
```

- `spark.memory.fraction=0.8` gives execution and storage more of the heap
- `spark.memory.storageFraction=0.1` protects only a small part for cached data, so joins and sorts can use almost all of it
- The Kryo serializer is faster and more compact than the default Java serializer for data that Spark serializes, for example shuffled RDD records
- `spark.sql.shuffle.partitions=4` matches the small single-node test cluster (more about this setting in Step 8)

### Dynamic Resource Allocation

With dynamic allocation, Spark asks the cluster manager for more executors when tasks wait, and gives idle executors back. In `spark-defaults.conf` it can look like this:

```properties
spark.dynamicAllocation.enabled                  true
spark.dynamicAllocation.minExecutors             2
spark.dynamicAllocation.schedulerBacklogTimeout  1m
spark.dynamicAllocation.maxExecutors             20
spark.dynamicAllocation.executorIdleTimeout      2min
```

| Setting | Default | Value above | Meaning |
|---|---|---|---|
| `spark.dynamicAllocation.enabled` | `false` | `true` | Turn the feature on |
| `spark.dynamicAllocation.minExecutors` | `0` | `2` | Never go below this number |
| `spark.dynamicAllocation.maxExecutors` | `infinity` | `20` | Never go above this number |
| `spark.dynamicAllocation.schedulerBacklogTimeout` | `1s` | `1m` | How long tasks wait before Spark asks for more executors |
| `spark.dynamicAllocation.executorIdleTimeout` | `60s` | `2min` | How long an executor stays idle before Spark removes it |

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- Dynamic allocation changes the **number** of executors, never their size. Memory and cores per executor stay as configured.
- Removing executors must not lose shuffle files. Spark needs either shuffle tracking (`spark.dynamicAllocation.shuffleTracking.enabled`, `true` by default in Spark 3.5) or the external shuffle service.

{{< /alert >}}

### Shuffle Buffers

A shuffle writes data to local disk on one side and reads it over the network on the other side. Bigger buffers mean fewer, larger disk writes. A `spark-defaults.conf` for a shuffle-heavy cluster could contain these lines:

```properties
spark.driver.memory                         512m
spark.shuffle.file.buffer                   1m
spark.shuffle.unsafe.file.output.buffer     1m
spark.io.compression.lz4.blockSize          512k
spark.shuffle.service.index.cache.size      200m
spark.shuffle.registration.timeout          12000ms
spark.shuffle.registration.maxAttempts      5
```

| Setting | Default | Value above | What it changes |
|---|---|---|---|
| `spark.shuffle.file.buffer` | `32k` | `1m` | In-memory buffer of each shuffle output stream, so fewer disk writes |
| `spark.shuffle.unsafe.file.output.buffer` | `32k` | `1m` | The same for the file writer of the unsafe shuffle path |
| `spark.io.compression.lz4.blockSize` | `32k` | `512k` | LZ4 block size: bigger blocks can make the shuffle files smaller |
| `spark.shuffle.service.index.cache.size` | `100m` | `200m` | Memory for shuffle index files in the external shuffle service |
| `spark.shuffle.registration.timeout` | `5000` ms | `12000ms` | How long an executor waits to register with the shuffle service |
| `spark.shuffle.registration.maxAttempts` | `3` | `5` | How often it tries before it fails |

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

These values follow the shuffle advice in the book *Learning Spark* (O'Reilly, 2020). Change one setting at a time and compare the **Shuffle Write** and **Shuffle Read** columns of the stage in the Spark UI before you keep it.

{{< /alert >}}

## 🧩 Step 3: Understand Partitions, Tasks and Cores

The partition is the unit of parallelism in Spark. Each stage runs one **task** per partition, and one executor core runs one task at a time. So the number of partitions decides how much work can run in parallel, and the number of cores decides how much does run in parallel.

Partitions are created in three moments:

- **When Spark reads files**: input splits of at most `spark.sql.files.maxPartitionBytes` (default `128MB`) become partitions.
- **When we ask for it**: `repartition(n)` or `repartition("column")`.
- **When Spark shuffles**: a `groupBy`, a join or an `orderBy` writes its result into `spark.sql.shuffle.partitions` partitions (default `200`).

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Info:**

In the [Kubernetes run of the deployment article](../20240605-spark-deploy/#-option-3-spark-on-kubernetes), the application created a DataFrame of 1,000,000 rows with `spark.range()` and ran with `spark.executor.instances=1`. With one executor, all tasks of a stage share the cores of that single pod. More executors or more cores add task slots; more partitions add tasks. Both sides must fit together.

{{< /alert >}}

### Repartition and Coalesce

`repartition()` changes the number of partitions with a **full shuffle**: every row can move to another executor. It can increase or decrease the number, and it can distribute by a column:

```python
repart_df = df.repartition(8)
# Distribute by a column, for example in a transactions DataFrame
by_country = transactions.repartition("country")
print(repart_df.rdd.getNumPartitions())
```

`coalesce()` can only **decrease** the number of partitions, and it avoids a full shuffle: it merges existing partitions on the executors where they already are.

```python
df_two_part = df.coalesce(2)
```

| | `repartition(n)` | `coalesce(n)` |
|---|---|---|
| Increase partitions | ✅ | ❌ |
| Decrease partitions | ✅ | ✅ |
| Full shuffle | ✅ (expensive) | ❌ |
| Even partition sizes | ✅ | ⚠️ can be uneven |
| Typical use | Before a heavy step that needs more parallelism, or to distribute by a key | Before a write, to get fewer output files |

## 💾 Step 4: Cache and Persist Reused DataFrames

Spark is lazy: every action runs the whole lineage again, from the source to the result. If a DataFrame is used by several actions, Spark computes it several times. `cache()` and `persist()` keep the computed partitions after the first action, so the next actions read them instead.

The two methods do the same thing. `cache()` uses the default storage level (`MEMORY_AND_DISK` for DataFrames, which PySpark 3.x names `MEMORY_AND_DISK_DESER`, and `MEMORY_ONLY` for RDDs), and `persist()` lets us choose the level.

### cache()

Let us build a DataFrame with ten million rows and count it twice in a `local[2]` session:

```python
import datetime as dt
from pyspark.sql import functions as F

df = spark.range(1 * 10000000).toDF("id").withColumn("square", F.col("id") * F.col("id"))

start = dt.datetime.now()
df.cache()
df.count()  # The first action fills the cache
stop = dt.datetime.now()
print((stop - start).total_seconds())
```

```text
11.970594
```

```python
start = dt.datetime.now()
df.count()  # Served from the cache
stop = dt.datetime.now()
print((stop - start).total_seconds())
```

```text
0.472341
```

The first count computed the DataFrame and filled the cache in about 12 seconds. The second count read the cached partitions and took less than half a second. `cache()` itself does nothing: the cache is filled by the **first action** after it.

### persist() with a Storage Level

For a DataFrame with twenty million rows, we keep the cache on disk only:

```python
from pyspark.storagelevel import StorageLevel

df2 = spark.range(1 * 20000000).toDF("id").withColumn("square", F.col("id") * F.col("id"))
df2.persist(StorageLevel.DISK_ONLY)

start = dt.datetime.now()
df2.count()  # Materialize the cache on disk
stop = dt.datetime.now()
print((stop - start).total_seconds())
```

```text
18.233475
```

```python
start = dt.datetime.now()
df2.count()  # Read from the disk cache
stop = dt.datetime.now()
print((stop - start).total_seconds())
```

```text
0.871334
```

The **Storage** tab of the Spark UI now shows both DataFrames: `df` in memory and `df2` on disk. When we no longer need them, we free the space:

```python
df2.unpersist()
df.unpersist()
```

| Storage level | Where the data lives | When to use it |
|---|---|---|
| `MEMORY_ONLY` | Memory; partitions that do not fit are computed again when needed | Small, hot data that fits in memory |
| `MEMORY_AND_DISK` | Memory first, the rest on local disk (default of `cache()` for DataFrames, `MEMORY_AND_DISK_DESER` in PySpark) | The safe default for DataFrames |
| `DISK_ONLY` | Local disk only | Large intermediate results that are expensive to compute |
| `OFF_HEAP` | Off-heap memory (needs off-heap memory enabled) | Fewer garbage collection pauses for large caches |
| `..._2` variants | The same, with a copy on a second node | Faster recovery when an executor is lost |

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- Cache only what more than one action uses; a cache used once only costs memory
- Cache after the expensive steps (filters, joins), not the raw input
- The cache is filled by the first action, not by `cache()` itself
- Call `unpersist()` when you are done, so storage memory is free for execution again

{{< /alert >}}

## 🔀 Step 5: Choose the Right Join Strategy

Joins are where most data movement happens. Spark has five physical join strategies:

1. **Broadcast hash join (BHJ)**: copy the small side to every executor
2. **Shuffle hash join (SHJ)**: shuffle both sides by key, build a hash table from the smaller side per partition
3. **Shuffle sort merge join (SMJ)**: shuffle both sides by key, sort them, then merge
4. **Broadcast nested loop join (BNLJ)**: compare every row with every row of a broadcast side
5. **Cartesian product**: every row with every row, without a broadcast

For equi-joins (a join condition with `==`), Spark picks between the first three. The two we meet most often look like this:

![Broadcast hash join: one copy of the small table goes to each executor, and the big table partitions stay in place. Sort merge join: both tables are shuffled by the join key into key groups, then each group is sorted and merged](join-strategies.png)

### Broadcast Hash Join

If one side of the join is smaller than `spark.sql.autoBroadcastJoinThreshold` (default `10MB`), Spark sends a full copy of it to every executor. Each executor then joins its own partitions of the big side locally, so the big side is **never shuffled**. This is the fastest join Spark has, as long as the small side fits in the memory of the driver and the executors.

Let us join the invoice lines of the retail dataset with the product table. `order_items` has 172198 rows and `products` has 1345 rows:

```python
order_items = spark.read.format("csv") \
    .option("header", True) \
    .option("inferSchema", True) \
    .option("sep", ",") \
    .load("retail_db/order_items.csv")

products = spark.read.format("csv") \
    .option("header", True) \
    .option("inferSchema", True) \
    .option("sep", ",") \
    .load("retail_db/products.csv")

bcast_join_df = order_items.join(products,
                                 order_items.orderItemProductId == products.productId)
bcast_join_df.explain()
```

```text
== Physical Plan ==
*(2) BroadcastHashJoin [orderItemProductId#18], [productId#61], Inner, BuildRight, false
:- *(2) Filter isnotnull(orderItemProductId#18)
:  +- FileScan csv [orderItemName#16,orderItemOrderId#17,orderItemProductId#18,...] ...
+- BroadcastExchange HashedRelationBroadcastMode(List(cast(input[0, int, false] as bigint)),false), [id=#152]
   +- *(1) Filter isnotnull(productId#61)
      +- FileScan csv [productId#61,productCategoryId#62,productName#63,...] ...
```

We read the plan from the bottom up:

- `BroadcastExchange` collects the filtered `products` table and sends it to all executors
- `BroadcastHashJoin ... BuildRight` builds a hash table from the right side (`products`) and probes it with each row of `order_items`
- There is **no** `Exchange hashpartitioning` above the `order_items` scan: the big side stays where it is

Why did Spark choose a broadcast? `explain("cost")` shows the size estimates of the optimized logical plan. The modes of `explain()` are `simple`, `extended`, `codegen`, `cost` and `formatted`.

```python
bcast_join_df.explain("cost")
```

```text
== Optimized Logical Plan ==
Join Inner, (orderItemProductId#18 = productId#61), Statistics(sizeInBytes=877.7 GiB)
:- Filter isnotnull(orderItemProductId#18), Statistics(sizeInBytes=5.2 MiB)
:  +- Relation[orderItemName#16,orderItemOrderId#17,...] csv, Statistics(sizeInBytes=5.2 MiB)
+- Filter isnotnull(productId#61), Statistics(sizeInBytes=170.2 KiB)
   +- Relation[productId#61,productCategoryId#62,...] csv, Statistics(sizeInBytes=170.2 KiB)
...
```

The product table is estimated at 170.2 KiB, far below the 10 MB threshold, so it is broadcast. The 877.7 GiB estimate for the join result looks strange: without table statistics, Spark only makes a rough upper guess for a join. What matters for the strategy is the size of each side.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

Three ways to control the broadcast:

- Raise the threshold if the executors have memory to spare, for example to 100 MB: `spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 100 * 1024 * 1024)`
- Force a broadcast for one join with a hint: `order_items.join(F.broadcast(products), ...)`, as we did with the day names in the [DataFrame operations article](../20240607-spark-dataframe/)
- Turn automatic broadcasts off with `-1`, as we do in the next step

{{< /alert >}}

### Shuffle Hash Join

When no side is small enough to broadcast, both sides are shuffled by the join key, so that rows with the same key land in the same partition. In a shuffle hash join, each task then builds a hash table from its part of the smaller side and probes it with the bigger side. It needs no sort, but the hash table of each partition must fit in memory. Spark prefers the sort merge join by default; the hint `.hint("shuffle_hash")` asks for a shuffle hash join.

### Shuffle Sort Merge Join

The sort merge join is the default for two big tables. It shuffles both sides by the join key, sorts each partition, then walks through both sorted sides at the same time and merges matching rows. Sorted data can spill to disk, so this join works even when the partitions do not fit in memory.

To see it with our small test tables, we switch the automatic broadcast off and join `orders` with `order_items`:

```python
# Disable broadcast hash join
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)
spark.conf.get("spark.sql.autoBroadcastJoinThreshold")
```

```text
'-1'
```

```python
orders = spark.read.format("csv") \
    .option("header", True) \
    .option("inferSchema", True) \
    .option("sep", ",") \
    .load("retail_db/orders.csv")

ssmerge_join_df = orders.join(order_items,
                              orders.orderId == order_items.orderItemOrderId)
ssmerge_join_df.explain()
```

```text
== Physical Plan ==
*(5) SortMergeJoin [orderId#50], [orderItemOrderId#17], Inner
:- *(2) Sort [orderId#50 ASC NULLS FIRST], false, 0
:  +- Exchange hashpartitioning(orderId#50, 200), ENSURE_REQUIREMENTS, [id=#79]
:     +- *(1) Filter isnotnull(orderId#50)
:        +- FileScan csv [orderId#50,orderDate#51,orderCustomerId#52,orderStatus#53] ...
+- *(4) Sort [orderItemOrderId#17 ASC NULLS FIRST], false, 0
   +- Exchange hashpartitioning(orderItemOrderId#17, 200), ENSURE_REQUIREMENTS, [id=#87]
      +- *(3) Filter isnotnull(orderItemOrderId#17)
         +- FileScan csv [orderItemName#16,orderItemOrderId#17,orderItemProductId#18,...] ...
```

Now each side has an `Exchange hashpartitioning(..., 200)`, which is the shuffle, and a `Sort` on the join key before the `SortMergeJoin`. The `200` is the default value of `spark.sql.shuffle.partitions`. Every `Exchange` in a plan is a candidate for tuning.

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Info:**

The plans in this article were printed with Adaptive Query Execution switched off. With AQE on, which is the default since Spark 3.2, the plan starts with an `AdaptiveSparkPlan` node and the join operators sit inside it. After the query has run, the final plan can differ from the first one, because AQE may change the join strategy (see Step 9).

{{< /alert >}}

### Nested Loop Joins

Joins without an equality condition (for example `a.value < b.limit`) and cross joins cannot use hashing or sorting. Spark then compares every row of one side with every row of the other: a broadcast nested loop join if one side can be broadcast, a Cartesian product otherwise. Both grow with the product of the two row counts, so keep them for small inputs.

| Strategy | Shuffle | Sort | Memory need | Typical case |
|---|---|---|---|---|
| Broadcast hash join | ❌ | ❌ | Small side in every executor | Fact table with a small dimension table |
| Shuffle hash join | ✅ | ❌ | Hash table per partition | Big tables, one clearly smaller |
| Sort merge join | ✅ | ✅ | Low, can spill | Two big tables (default) |
| Broadcast nested loop join | ❌ | ❌ | Small side in every executor | Non-equi join with a small side |
| Cartesian product | ✅ | ❌ | High | Cross joins on small data only |

## 🪣 Step 6: Bucket Tables That You Join Again and Again

A sort merge join shuffles both sides every time the query runs. If the same two big tables are joined on the same key again and again, we can pay the shuffle once: **bucketing** writes the data already hash-distributed by the join key into a fixed number of files (buckets) per table. When both tables have the same number of buckets on the join key, Spark can join bucket 1 with bucket 1, bucket 2 with bucket 2, and so on, without an `Exchange`.

Bucketing is on by default:

```python
spark.conf.get("spark.sql.sources.bucketing.enabled")
```

```text
'true'
```

### The Test Data

For this test, we use a supermarket sales dataset with one row per receipt line (columns such as `LOGICALREF`, `ITEMNAME`, `CITY`, `REGION`, `BRANCH` and `LINENETTOTAL`). It comes in two sizes: a smaller gzip CSV file `market1mil.csv.gz` and a bigger Parquet folder `market5mil_parquet`; the names suggest about one and five million rows. Both files are on HDFS, and we use the YARN session with Hive support from Step 2.

```python
from pyspark.sql import functions as F
from pyspark.sql.types import IntegerType

market1mil = spark.read.format("csv") \
    .option("header", True) \
    .option("inferSchema", True) \
    .option("sep", ";") \
    .load("/user/spark/datasets/market1mil.csv.gz") \
    .orderBy(F.rand()).withColumn("LOGICALREF", F.col("LOGICALREF").cast(IntegerType()))

market5mil = spark.read.format("parquet") \
    .load("/user/spark/datasets/market5mil_parquet") \
    .orderBy(F.rand())
```

`orderBy(F.rand())` mixes the rows, so that the test does not profit from an order that may already exist in the files.

### Join Without Buckets

We switch the broadcast off and join on `LOGICALREF`:

```python
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)

# join and drop the repeated columns
joined_df = market1mil.join(market5mil, "LOGICALREF") \
    .drop(*market1mil.columns)

import time
start_time = time.time()

joined_df.limit(5).toPandas()

print("--- %s seconds ----" % (time.time() - start_time))
```

```text
--- 16.879558801651 seconds ----
```

Both tables have the same columns, so dropping by name removes every column, and Spark only needs to read the join key from both sides. That keeps the test focused on the join itself. The plan shows the shuffle on both sides:

```python
joined_df.explain("cost")
```

```text
...
== Physical Plan ==
*(5) Project
+- *(5) SortMergeJoin [LOGICALREF#95], [LOGICALREF#152], Inner
   :- *(2) Sort [LOGICALREF#95 ASC NULLS FIRST], false, 0
   :  +- Exchange hashpartitioning(LOGICALREF#95, 4), ENSURE_REQUIREMENTS, [id=#174]
   :     +- *(1) Project [cast(LOGICALREF#38 as int) AS LOGICALREF#95]
   :        +- *(1) Filter isnotnull(cast(LOGICALREF#38 as int))
   :           +- FileScan csv [LOGICALREF#38] ...
   +- *(4) Sort [LOGICALREF#152 ASC NULLS FIRST], false, 0
      +- Exchange hashpartitioning(LOGICALREF#152, 4), ENSURE_REQUIREMENTS, [id=#183]
         +- *(3) Filter isnotnull(LOGICALREF#152)
...
```

This time the `Exchange` has 4 partitions, because the session sets `spark.sql.shuffle.partitions` to 4.

### Write Bucketed Tables

`bucketBy()` only works with `saveAsTable()`, because the bucket layout is stored in the metastore. We write both datasets with 8 buckets on the join key:

```python
start_time = time.time()

market1mil.orderBy(F.asc("LOGICALREF")) \
    .write.format("parquet") \
    .mode("overwrite") \
    .bucketBy(8, "LOGICALREF") \
    .saveAsTable("market1mil_tbl")

print("--- %s seconds ----" % (time.time() - start_time))
```

```text
--- 99.7611038684845 seconds ----
```

The same code for `market5mil` into `market5mil_tbl` took longer:

```text
--- 197.21966433525085 seconds ----
```

```python
spark.sql("show tables").show()
```

```text
+--------+---------------+-----------+
|database|      tableName|isTemporary|
+--------+---------------+-----------+
...
| default| market1mil_tbl|      false|
| default| market5mil_tbl|      false|
...
+--------+---------------+-----------+
```

### Join the Bucketed Tables

After a restart of the Spark session, we read the two tables and run the same join:

```python
market1mil_tbl = spark.sql("select * from market1mil_tbl")
market5mil_tbl = spark.sql("select * from market5mil_tbl")

joined_df2 = market1mil_tbl.join(market5mil_tbl, "LOGICALREF") \
    .drop(*market1mil_tbl.columns)

start_time = time.time()

joined_df2.limit(5).toPandas()

print("--- %s seconds ----" % (time.time() - start_time))
```

```text
--- 2.2843732833862305 seconds ----
```

```python
joined_df2.explain("cost")
```

```text
...
== Physical Plan ==
*(3) Project
+- *(3) SortMergeJoin [LOGICALREF#381], [LOGICALREF#437], Inner
   :- *(1) Sort [LOGICALREF#381 ASC NULLS FIRST], false, 0
   :  +- *(1) Filter isnotnull(LOGICALREF#381)
   :     +- *(1) ColumnarToRow
   :        +- FileScan parquet default.market1mil_tbl[LOGICALREF#381] Batched: true, ..., SelectedBucketsCount: 8 out of 8
   +- *(2) Sort [LOGICALREF#437 ASC NULLS FIRST], false, 0
      +- *(2) Filter isnotnull(LOGICALREF#437)
         +- *(2) ColumnarToRow
            +- FileScan parquet default.market5mil_tbl[LOGICALREF#437] Batched: true, ..., SelectedBucketsCount: 8 out of 8
```

The `Exchange` nodes are gone. Both scans report `SelectedBucketsCount: 8 out of 8`, and the sort merge join reads matching buckets directly. The `Sort` steps are still in the plan, but the shuffle, the most expensive part, is not.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- In this run, the join went from about 16.9 seconds to about 2.3 seconds. Part of the gain comes from reading Parquet instead of a gzip CSV file for the small side; the plan shows the part that comes from bucketing: no `Exchange`.
- The shuffle did not disappear, it moved to write time: about 100 and 197 seconds for the two tables. Bucketing pays off when the tables are written once and joined many times.
- Both tables need the same bucket column and the same number of buckets to skip the shuffle.

{{< /alert >}}

## 🗂️ Step 7: Partition the Data on Disk

`partitionBy()` on write creates one folder per value of a column. A query that filters on that column then reads only the matching folders; this is called **partition pruning**. The same idea exists in Hive, as we saw in the [Hive partitioning and bucketing article](../20240601-hive-partitioning/).

We can combine both techniques: partition the bigger Parquet dataset by `REGION` (few values, often used in filters) and bucket each partition by `CITY`:

```python
start_time = time.time()

market5.orderBy("CITY") \
    .write.format("parquet") \
    .partitionBy("REGION") \
    .bucketBy(8, "CITY") \
    .mode("overwrite") \
    .saveAsTable("market5_pby_region")

print("----- %s secs -----" % (time.time() - start_time))
```

```text
----- 291.32809805870056 secs -----
```

Here, `market5` is the bigger Parquet dataset, read from the same folder as `market5mil` above. On HDFS, the table now has one folder per region:

```bash
hdfs dfs -ls /user/hive/warehouse/market5_pby_region
```

```text
Found 8 items
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=Akdeniz
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=Doğu Anadolu
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=Ege
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=Güneydoğu Anadolu
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=Karadeniz
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=Marmara
drwxr-xr-x   - train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/REGION=İç Anadolu
-rw-r--r--   1 train hive          0 2022-09-24 22:40 /user/hive/warehouse/market5_pby_region/_SUCCESS
```

Seven region folders and a `_SUCCESS` marker. A filter on one region now reads one folder only. To check, look for `PartitionFilters` in the plan:

```python
spark.table("market5_pby_region").filter(F.col("REGION") == "Ege").explain()
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

Choose a partition column with **few distinct values** that queries often filter on: a date, a region, a country. A column with many values, such as a customer ID, creates thousands of folders with tiny files, and that makes both the write and the reads slower. To control the number of files per folder, `repartition()` by the partition column before the write.

{{< /alert >}}

## 🔢 Step 8: Tune spark.sql.shuffle.partitions

Every shuffle writes its output into `spark.sql.shuffle.partitions` partitions. The default is 200, whatever the size of the data:

```python
spark.conf.get("spark.sql.shuffle.partitions")
```

```text
'200'
```

- **Too few partitions**: each partition is big, tasks need a lot of memory, data spills to disk and garbage collection pauses grow
- **Too many partitions**: each partition is tiny, and the time to schedule thousands of short tasks and to write many small shuffle files is larger than the work itself

For small data, a good start is a value close to the total number of executor cores, or lower. For large data, use more partitions, so that each task gets a part that fits comfortably in its memory. Then compare the stage times in the Spark UI.

Let us test a typical shuffle query on the bigger Parquet dataset: total sales per city and branch, top 20. This session runs on YARN with Hive support and default settings otherwise, and `market5` is read with `orderBy(F.rand())` as before:

```python
spark.conf.set("spark.sql.shuffle.partitions", 8)

import time
start_time = time.time()

market5.groupBy("CITY", "BRANCH").agg(F.sum(F.col("LINENETTOTAL")).alias("Total")) \
    .orderBy(F.desc("Total")) \
    .limit(20) \
    .toPandas()

print("----- %s secs -----" % (time.time() - start_time))
```

```text
----- 19.872991800308228 secs -----
```

We run the same block again after each settings change. The results are in the table of Step 9, together with the AQE runs.

## 🧠 Step 9: Let Adaptive Query Execution Fix the Plan

A fixed number of shuffle partitions is a guess made before the query runs. **Adaptive Query Execution (AQE)** uses the real statistics of each finished shuffle to re-plan the rest of the query at runtime. It has three main features:

- **Coalescing post-shuffle partitions**: many small shuffle partitions are merged into fewer partitions of a target size (`spark.sql.adaptive.advisoryPartitionSizeInBytes`, default 64 MB). We can set a generous `spark.sql.shuffle.partitions` and let AQE reduce it.
- **Converting a sort merge join into a broadcast join**: if one side turns out to be small after a filter, Spark switches to a broadcast at runtime.
- **Skew join optimization**: a partition that is much bigger than the others is split into smaller tasks, so one slow task no longer holds the whole stage.

AQE is enabled by default since Spark 3.2.0, so on the Spark 3.4.1 and 3.5.0 setups from the [deployment article](../20240605-spark-deploy/) it is already on. The test cluster in this article ran an older default where it was off:

```python
spark.conf.get("spark.sql.adaptive.enabled")
```

```text
'false'
```

```python
spark.conf.set("spark.sql.adaptive.enabled", True)
spark.conf.get("spark.sql.adaptive.enabled")
```

```text
'true'
```

Then we ran the same group-by block as in Step 8, with AQE on and off. The table collects all runs of that query from two sessions: session 1 for the shuffle partitions test of Step 8, session 2 for the AQE test:

| Session | Input | `spark.sql.shuffle.partitions` | AQE | Time (s, rounded) |
|---|---|---|---|---|
| 1 | Parquet dataset, rows mixed with `orderBy(F.rand())` | 8 | off | 19.9 |
| 1 | Parquet dataset, rows mixed with `orderBy(F.rand())` | 200 (default) | off | 31.7 |
| 1 | Table partitioned by `REGION`, bucketed by `CITY` | 8 | off | 5.1 |
| 2 | Parquet dataset, rows mixed with `orderBy(F.rand())` | 200 (default) | on | 23.1 |
| 2 | Parquet dataset, rows mixed with `orderBy(F.rand())` | 200 (default) | off | 31.8 |
| 2 | Table partitioned by `REGION`, bucketed by `CITY` | 8 | on | 5.5 |

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- In session 1, with the same input, 8 shuffle partitions were faster than the default 200 on this small cluster (19.9 versus 31.7 seconds)
- In session 2, with 200 partitions, switching AQE on brought the time from 31.8 to 23.1 seconds without any other change. AQE can merge the many small shuffle partitions at runtime, which is the most likely reason
- The table rows are much faster, but they are not a fair comparison: the raw dataset is read with `orderBy(F.rand())`, which adds one more full shuffle to every raw run. The table is also already bucketed by `CITY`, one of the grouping columns. Check with `explain()` which `Exchange` nodes remain in your version.
- When the plan is already good, AQE has little left to fix: the two table runs are close (5.1 and 5.5 seconds)

{{< /alert >}}

The main AQE settings, with their defaults in Spark 3.5:

```properties
spark.sql.adaptive.enabled                         true
spark.sql.adaptive.coalescePartitions.enabled      true
spark.sql.adaptive.skewJoin.enabled                true
spark.sql.adaptive.advisoryPartitionSizeInBytes    64MB
```

The full list is in the [Spark SQL performance tuning guide](https://spark.apache.org/docs/latest/sql-performance-tuning.html).

## 📊 Symptom, Technique and Effect

When a job is slow, start in the Spark UI: find the slowest stage, then look at its shuffle size, spill and task times. This table maps what you see to what you can try:

| Symptom | Technique or setting | What it changes |
|---|---|---|
| A small lookup table joined to a big table causes a shuffle | Broadcast join: `autoBroadcastJoinThreshold` or `F.broadcast()` | The big table stays in place; only the small table moves |
| The same big tables are joined on the same key in many jobs | `bucketBy()` with the same number of buckets on both sides | The shuffle happens once at write time, not in every join |
| Queries always filter on one column, such as a date or region | `partitionBy()` on write | Only the matching folders are read |
| Many tiny tasks after a `groupBy` or a join | Lower `spark.sql.shuffle.partitions`, or AQE partition coalescing | Fewer, bigger shuffle partitions |
| Few huge tasks, spill to disk, long garbage collection | More shuffle partitions, or `repartition()` | Smaller partitions per task |
| One task runs much longer than the others in a join | AQE skew join optimization | The big partition is split into several tasks |
| A DataFrame used by several actions is computed again each time | `cache()` or `persist()` | Computed once, then read from memory or disk |
| Too many small output files | `coalesce()` before the write | Fewer files without a full shuffle |
| Executors sit idle, or tasks wait for executors | Dynamic allocation | The number of executors follows the load |
| Shuffle-heavy stages with many small disk writes | Bigger shuffle buffers in `spark-defaults.conf` | Fewer, larger writes |

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Measure first**: find the slowest stage in the Spark UI before you change a setting
2. **Change one thing at a time**: otherwise you cannot tell which change helped
3. **Read the plan**: every `Exchange` is a shuffle, and every shuffle is a candidate for tuning
4. **Keep AQE on**: it is the default since Spark 3.2 and fixes many partition problems by itself
5. **Broadcast small dimension tables**: and keep an eye on driver and executor memory when you raise the threshold
6. **Bucket only stable, often joined tables**: the write gets slower, so the joins must pay it back
7. **Partition by low-cardinality filter columns**: dates and regions, never IDs
8. **Cache with a purpose**: only DataFrames that several actions reuse, and `unpersist()` them afterwards
9. **Set memory at startup**: driver and executor memory belong in `spark-submit` flags or `spark-defaults.conf`, not in `spark.conf.set()`
10. **Prefer columnar formats**: Parquet and ORC let Spark read only the columns and row groups a query needs

{{< /alert >}}

## 🎯 Summary

We looked at the main levers to make Spark applications faster:

- ✅ **Settings**: code wins over `spark-submit` flags, and flags win over `spark-defaults.conf`; memory is fixed at startup
- ✅ **Resources**: memory fractions, dynamic allocation and shuffle buffers
- ✅ **Parallelism**: one task per partition, one core per task; `repartition()` shuffles, `coalesce()` does not
- ✅ **Cache and persist**: in the sample run, the second count of a cached DataFrame took 0.47 instead of 11.97 seconds
- ✅ **Joins**: a broadcast hash join keeps the big side in place; a sort merge join shuffles and sorts both sides
- ✅ **Bucketing**: the `Exchange` disappeared from the join plan, at the price of a slower write
- ✅ **Partitioning**: one folder per region, so filters read only what they need
- ✅ **Shuffle partitions and AQE**: fewer shuffle partitions and AQE both cut the time of the same group-by query on our small cluster

So far, our input data had flat columns. Real data often arrives as JSON with nested objects and arrays. In the [next article](../20240609-spark-json-process/), we will process a complex nested JSON file with Spark.

## 📚 Related Articles

- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Spark DataFrame Operations on a Multi-Table Retail Dataset](../20240607-spark-dataframe/)
- [Submitting a PySpark Application with spark-submit](../20240608-spark-submit/)
- [Processing Complex Nested JSON File with Spark](../20240609-spark-json-process/)
- [Hive Partitioning and Bucketing](../20240601-hive-partitioning/)

If you have questions about tuning your Spark jobs, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
