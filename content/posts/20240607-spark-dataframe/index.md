---
title: "Spark DataFrame Operations on a Multi-Table Retail Dataset"
summary: "Answer seven business questions on a six-table retail dataset with PySpark DataFrames: distinct counts, joins, filters, group by and sum, date functions, Parquet output and a wide table written to PostgreSQL over JDBC."
description: "Hands-on PySpark DataFrame operations on the retail_db sample: count and distinct, multi-table joins, filtering canceled orders, aggregations with groupBy and sum, year, month and day of week, Turkish month and day names, writing Parquet files and writing a denormalized table to PostgreSQL with the JDBC driver."
categories: ["Spark", "Data Engineering", "PostgreSQL"]
tags: ["tutorial", "spark", "pyspark", "dataframe", "join", "aggregation", "parquet", "jdbc", "postgresql"]
date: 2024-06-07
lastmod: 2026-12-06
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Spark DataFrame Operations on a Multi-Table Retail Dataset

A sales manager rarely asks about one table. The questions sound simple: how many orders do we have, which products lose us the most money through cancellations, which month sold the most. But the answers sit in several tables: invoice lines in one file, order status in another, product names in a third. To answer them, we need to count, join, filter, group and sum, and then store the result where other teams can use it.

In the [previous article](../20240606-spark-cleanup-data/), we cleaned a single dirty CSV file with PySpark. In this article, we will work with six related tables of a retail dataset and answer seven business questions with the Spark DataFrame API. We will count rows and distinct values, join tables, filter canceled orders, aggregate sales, work with dates, write the results as Parquet files, and finally build one wide table and write it to PostgreSQL over JDBC.

## 🎯 What We Will Cover

- **The dataset**: six CSV files and the keys that connect them
- **The seven questions**: which DataFrame operations answer which question
- **Counting**: `count()`, `distinct()` and a quick check with shell tools
- **Joins and aggregations**: the most canceled products and categories by sales amount
- **Writing Parquet**: storing a result on the local disk
- **Date functions**: `year`, `month` and `dayofweek`, with month and day names in Turkish
- **JDBC**: a denormalized table written to PostgreSQL

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Prerequisites:**

- A local Spark setup with Jupyter. I used Apache Spark 3.5.0 from Homebrew and JupyterLab 4.0.10. If you directly opened this article without setting up your environment, follow the [local setup section](../20240605-spark-deploy/#-option-1-local-spark-on-a-mac) of the deployment article first.
- The six CSV files of the retail_db sample (with a header row) in a folder named `retail_db` next to your notebook
- For the last step, a PostgreSQL server on `localhost:5432`. I used the PostgreSQL app for macOS and [DBeaver](https://dbeaver.io/) as the SQL client.
- Basic SQL knowledge: joins and `GROUP BY` work the same way in the DataFrame API

{{< /alert >}}

## 📋 The Dataset

The data is the classic retail_db sample: a sports equipment store with orders, invoice lines, customers and a product catalog. It comes as six CSV files, one per table:

| File | One row per | Key columns | Connects to |
|---|---|---|---|
| `order_items.csv` | Invoice line | `orderItemOrderId`, `orderItemProductId` | orders, products |
| `orders.csv` | Order | `orderId`, `orderCustomerId` | customers |
| `customers.csv` | Customer | `customerId` | |
| `products.csv` | Product | `productId`, `productCategoryId` | categories |
| `categories.csv` | Category | `categoryId`, `categoryDepartmentId` | departments |
| `departments.csv` | Department | `departmentId` | |

The order status (for example `COMPLETE`, `CLOSED`, `PENDING_PAYMENT` or `CANCELED`) lives in `orders.csv`, and the money lives in `order_items.csv`. So almost every question needs at least one join.

![Retail_db table relations: order_items joins orders on orderId and products on productId, orders joins customers on customerId, products joins categories on categoryId, and categories joins departments on departmentId with a left join because department 8 is missing](retail-db-table-relations.png)

## 🧭 The Seven Questions

Here are the business questions and the DataFrame operations that answer them:

| # | Business question | DataFrame operations |
|---|---|---|
| 1 | How many distinct orders appear in `order_items`? | `select`, `distinct`, `count` |
| 2 | How many rows do `orders` and `order_items` have? | `count` |
| 3 | Which products have the highest canceled sales amount? Write them as Parquet. | `join`, `filter`, `groupBy`, `agg(sum)`, `orderBy`, `write.parquet` |
| 4 | Which categories have the highest canceled sales amount? Write them as Parquet. | the joins of question 3 plus one more `join`, then the same aggregation |
| 5 | In which month of which year were the total sales highest? Give the month name in Turkish. | `year`, `month`, `join`, `groupBy`, `orderBy`, `first` |
| 6 | On which day of the week were the total sales highest? Give the day name in Turkish. | `dayofweek`, `groupBy`, a lookup `join`, `orderBy` |
| 7 | Build the widest possible table from all six tables and write it to PostgreSQL. | inner and left `join`, `write.format("jdbc")` |

## 🚀 Step 1: Load the Six Tables

We start a SparkSession and read each CSV file into its own DataFrame. With `header=True`, Spark takes the column names from the first row, and with `inferSchema=True`, it scans the data to find integer, double and timestamp columns.

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import regexp_replace, col, sum
from pyspark.sql.types import StringType, FloatType, IntegerType, DateType, StructType, StructField

spark = SparkSession.builder.appName("Order").getOrCreate()

df_categories = spark.read.csv("retail_db/categories.csv", header=True, inferSchema=True)
df_customers = spark.read.csv("retail_db/customers.csv", header=True, inferSchema=True)
df_departments = spark.read.csv("retail_db/departments.csv", header=True, inferSchema=True)
df_order_items = spark.read.csv("retail_db/order_items.csv", header=True, inferSchema=True)
df_orders = spark.read.csv("retail_db/orders.csv", header=True, inferSchema=True)
df_products = spark.read.csv("retail_db/products.csv", header=True, inferSchema=True)
```

Let us look at the tables. `show()` prints the first 20 rows; I trimmed the longer outputs to five rows.

```python
df_order_items.show()
```

```text
+-------------+----------------+------------------+-----------------+-----------------+---------------------+
|orderItemName|orderItemOrderId|orderItemProductId|orderItemQuantity|orderItemSubTotal|orderItemProductPrice|
+-------------+----------------+------------------+-----------------+-----------------+---------------------+
|            1|               1|               957|                1|           299.98|               299.98|
|            2|               2|              1073|                1|           199.99|               199.99|
|            3|               2|               502|                5|            250.0|                 50.0|
|            4|               2|               403|                1|           129.99|               129.99|
|            5|               4|               897|                2|            49.98|                24.99|
...
```

Order 2 has three invoice lines. `orderItemSubTotal` is the quantity times the product price, so line 3 (5 items at 50.0) has a subtotal of 250.0. This is the column we will sum for sales amounts.

```python
df_orders.show()
```

```text
+-------+-------------------+---------------+---------------+
|orderId|          orderDate|orderCustomerId|    orderStatus|
+-------+-------------------+---------------+---------------+
|      1|2013-07-25 00:00:00|          11599|         CLOSED|
|      2|2013-07-25 00:00:00|            256|PENDING_PAYMENT|
|      3|2013-07-25 00:00:00|          12111|       COMPLETE|
|      4|2013-07-25 00:00:00|           8827|         CLOSED|
|      5|2013-07-25 00:00:00|          11318|       COMPLETE|
...
```

`orderDate` was inferred as a timestamp, which we will need for the month and day questions.

```python
df_products.show()
```

```text
+---------+-----------------+--------------------+------------------+------------+--------------------+
|productId|productCategoryId|         productName|productDescription|productPrice|        productImage|
+---------+-----------------+--------------------+------------------+------------+--------------------+
|        1|                2|Quest Q64 10 FT. ...|              NULL|       59.98|http://images.acm...|
|        2|                2|Under Armour Men'...|              NULL|      129.99|http://images.acm...|
|        3|                2|Under Armour Men'...|              NULL|       89.99|http://images.acm...|
|        4|                2|Under Armour Men'...|              NULL|       89.99|http://images.acm...|
|        5|                2|Riddell Youth Rev...|              NULL|      199.99|http://images.acm...|
...
```

```python
df_categories.show()
```

```text
+----------+--------------------+-------------------+
|categoryId|categoryDepartmentId|       categoryName|
+----------+--------------------+-------------------+
|         1|                   2|           Football|
|         2|                   2|             Soccer|
|         3|                   2|Baseball & Softball|
|         4|                   2|         Basketball|
|         5|                   2|           Lacrosse|
...
```

```python
df_departments.show()
```

```text
+------------+--------------+
|departmentId|departmentName|
+------------+--------------+
|           2|       Fitness|
|           3|      Footwear|
|           4|       Apparel|
|           5|          Golf|
|           6|      Outdoors|
|           7|      Fan Shop|
+------------+--------------+
```

The departments table has only six rows, with ids 2 to 7. Keep this in mind for the last question. The customers table has names and addresses; the email and password columns are already masked as `XXXXXXXXX` in the data.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

`df.toPandas()` prints a wide table more nicely in Jupyter, but it needs pandas in the Python that runs the notebook kernel. If the import fails, find that Python with `import sys; print(sys.executable)` and install pandas with it, for example `<that-python> -m pip install pandas`. Then restart JupyterLab. Only use `toPandas()` on small results: it pulls all rows to the driver.

{{< /alert >}}

## 🔢 Step 2: Count Rows and Distinct Orders

### Question 1: Distinct Orders in order_items

One order can have many invoice lines, so the number of rows in `order_items` is not the number of orders. We select the order id column, remove duplicates with `distinct()` and count:

```python
distinct_order_count = df_order_items.select('orderItemOrderId').distinct().count()
print("Number of distinct orderItemOrderId: ", distinct_order_count)
```

```text
Number of distinct orderItemOrderId:  57431
```

### Question 2: Row Counts of orders and order_items

```python
# Counting the number of rows in the orders DataFrame
orders_count = df_orders.count()
print("Number of rows in orders: ", orders_count)

# Counting the number of rows in the order_items DataFrame
order_items_count = df_order_items.count()
print("Number of rows in order_items: ", order_items_count)
```

```text
Number of rows in orders:  68883
Number of rows in order_items:  172198
```

### Check the Numbers with Shell Tools

When a number matters, I like to check it a second way. The same counts come from the raw files with `awk`, `sort`, `uniq` and `wc`, run inside the `retail_db` folder:

```bash
awk -F, 'NR > 1 {print $2}' order_items.csv | sort | uniq | wc -l
```

```text
   57431
```

```bash
wc -l order_items.csv orders.csv
```

```text
  172199 order_items.csv
   68884 orders.csv
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `wc -l` counts the header line too, so each file shows one line more than the DataFrame count
- `awk 'NR > 1'` skips the header before counting distinct values
- Put the two answers side by side: there are 68883 orders but only 57431 distinct order ids in `order_items`. So 11452 orders have no invoice lines at all. This matters when we decide which side of a join to keep.

{{< /alert >}}

## 🔗 Step 3: The Most Canceled Products by Sales Amount

The canceled status is in `orders`, the amount is in `order_items` and the product name is in `products`. So we join the three tables, keep only the canceled orders, group by product name and sum the subtotals:

```python
# Joining df_order_items with df_orders
join_orders = df_order_items.join(df_orders, df_order_items.orderItemOrderId == df_orders.orderId)

# Joining the result with df_products
join_products = join_orders.join(df_products, join_orders.orderItemProductId == df_products.productId)

# Filtering for 'canceled' orders
canceled_orders = join_products.filter(col("orderStatus") == "CANCELED")

# Group by product name and summing the order item subtotal
product_sales = canceled_orders.groupBy("productName").agg(sum("orderItemSubTotal").alias("totalSales"))

# Sorting by total sales in descending order
most_canceled_products = product_sales.orderBy(col("totalSales").desc())

# Showing the result
most_canceled_products.show()

# Writing the result to local disk in Parquet format
most_canceled_products.write.parquet("results/most_canceled_products.parquet")
```

```text
+--------------------+------------------+
|         productName|        totalSales|
+--------------------+------------------+
|Field & Stream Sp...| 134393.2799999998|
|Perfect Fitness P...| 85785.70000000004|
|Nike Men's Free 5...| 80691.92999999995|
|Diamondback Women...|  80094.6600000002|
|Pelican Sunstream...| 66196.68999999993|
|Nike Men's Dri-FI...|           65750.0|
|Nike Men's CJ Eli...|60705.329999999914|
|O'Brien Men's Neo...| 58126.73999999995|
|Under Armour Girl...| 26153.45999999997|
|LIJA Women's Eyel...|            2145.0|
|adidas Youth Germ...|            1890.0|
|Bushnell Pro X7 J...|           1799.97|
|adidas Men's F10 ...|           1499.75|
|Nike Men's Deutsc...|            1110.0|
|Under Armour Wome...| 989.4600000000002|
|Columbia Men's PF...|             870.0|
|Under Armour Men'...| 854.8100000000001|
|Titleist Pro V1x ...|            831.84|
|Team Golf Texas L...| 799.6800000000001|
|Garmin Approach S...|            749.97|
+--------------------+------------------+
only showing top 20 rows
```

The top product, the Field & Stream Sportsman 16 Gun Fire Safe, has canceled orders worth about 134,393. The status value is spelled `CANCELED` with one L in this dataset: a filter with a different spelling returns an empty result without any error.

Spark writes Parquet as a folder, not as one file. Inside the folder, we find one part file per partition of the DataFrame and an empty `_SUCCESS` marker:

```bash
ls -ltr results/most_canceled_products.parquet
```

```text
total 8
-rw-r--r--@ 1 nacisimsek  staff  3506 Jan 17 09:07 part-00000-dc52826a-0177-4991-b405-f5b4d6fc81c7-c000.snappy.parquet
-rw-r--r--@ 1 nacisimsek  staff     0 Jan 17 09:07 _SUCCESS
```

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- A join with `df_a.key == df_b.key` keeps both key columns in the result (`orderItemOrderId` and `orderId`)
- The default join type is `inner`: rows without a match on the other side are dropped
- Spark compresses Parquet with Snappy by default, as the `.snappy.parquet` file name shows
- `_SUCCESS` tells the next job that the write finished completely
- Running the same `write.parquet` again fails because the folder exists. Use `.mode("overwrite")` when a rerun should replace the result.

{{< /alert >}}

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

Values like `134393.2799999998` come from adding many `double` numbers: binary floating point cannot store most decimal fractions exactly. For a report, round the sum, or cast it to a decimal type before you write it:

```python
from pyspark.sql.functions import round as spark_round

product_sales_rounded = product_sales.withColumn("totalSales", spark_round("totalSales", 2))
```

{{< /alert >}}

We filter after the joins here, which reads naturally. You do not lose speed with this order: Spark's optimizer moves the filter on `orderStatus` below the join, so only canceled orders take part in it. You can see this in the physical plan with `canceled_orders.explain()`. We will look at execution plans in more detail in the [optimization article](../20240609-spark-optimization/).

## 🗂️ Step 4: The Most Canceled Categories by Sales Amount

The category name is one more join away. We reuse `join_products` from the previous step, add the categories and repeat the same filter, group and sort:

```python
# Join the result with df_categories
category_join = join_products.join(df_categories, join_products.productCategoryId == df_categories.categoryId)

# Filter for canceled orders
canceled_orders = category_join.filter(col("orderStatus") == "CANCELED")

# Group by category name and sum the order item subtotal
category_sales = canceled_orders.groupBy("categoryName").agg(sum("orderItemSubTotal").alias("totalSales"))

# Sorting by total sales in descending order
most_canceled_categories = category_sales.orderBy(col("totalSales").desc())

# Show the result
most_canceled_categories.show()

# Writing the result to local disk in Parquet format
most_canceled_categories.write.parquet("results/most_canceled_categories.parquet")
```

```text
+--------------------+------------------+
|        categoryName|        totalSales|
+--------------------+------------------+
|             Fishing| 134393.2799999998|
|              Cleats| 85785.70000000004|
|    Cardio Equipment| 81351.92999999996|
|    Camping & Hiking|  80094.6600000002|
|        Water Sports| 66196.68999999993|
|     Women's Apparel|           65750.0|
|      Men's Footwear|60705.329999999914|
|Indoor/Outdoor Games| 58126.73999999995|
|       Shop By Sport|27423.439999999973|
|         Electronics| 5685.499999999995|
|    Kids' Golf Clubs|           4448.65|
|      Girls' Apparel|           4029.83|
|          Golf Shoes|            2953.0|
|         Accessories|           2698.92|
|          Golf Balls|2283.7000000000003|
| Baseball & Softball|           2164.56|
|         Golf Gloves|           2054.38|
|        Boxing & MMA|1824.3700000000003|
|            Trade-In|1809.3600000000004|
|              Hockey|           1072.99|
+--------------------+------------------+
only showing top 20 rows
```

```bash
ls -ltr results/most_canceled_categories.parquet
```

```text
total 8
-rw-r--r--@ 1 nacisimsek  staff  1438 Jan 17 09:07 part-00000-a6d438ee-eb4c-4a64-913f-c834bbcb9f41-c000.snappy.parquet
-rw-r--r--@ 1 nacisimsek  staff     0 Jan 17 09:07 _SUCCESS
```

Compare the two results. Fishing shows exactly the same amount as the top product (134393.28), so the canceled Fishing sales most likely come from that one product. Cardio Equipment (81351.93) and Electronics (5685.50) do not match any product in the list above, although a single product with such a total would rank in its top 20. So these categories combine several products. The category view sums all products of a category, and it can tell a different story than the product view.

## 📅 Step 5: The Month with the Highest Sales

For time questions, we add new columns with `withColumn`. `year()` and `month()` extract the parts of the `orderDate` timestamp. Then we join with the invoice lines, group by year and month and take the first row after sorting:

```python
from pyspark.sql.functions import month, year, sum
from pyspark.sql.types import IntegerType

# Assuming orderDate is in a standard datetime format
df_orders_with_month_year = df_orders.withColumn("year", year("orderDate")).withColumn("month", month("orderDate"))

# Joining with order_items to get the sales data
df_joined = df_orders_with_month_year.join(df_order_items, df_orders.orderId == df_order_items.orderItemOrderId)

# Grouping by year and month, and summing the sales
sales_by_month_year = df_joined.groupBy("year", "month").agg(sum("orderItemSubTotal").alias("totalSales"))

# Finding the month and year with the highest total sales
highest_sales_month_year = sales_by_month_year.orderBy(col("totalSales").desc()).first()

print(f"The month with the highest total sales is {highest_sales_month_year['month']} of year {highest_sales_month_year['year']}")
```

```text
The month with the highest total sales is 11 of year 2013
```

`first()` is an action: it returns a `Row` object to the driver, and we read its fields like a dictionary. The answer is November 2013.

The report should show the month name in Turkish. There is only one value to translate, so a plain Python dictionary on the driver is enough:

```python
# Extract year and month from the Row object
year = highest_sales_month_year['year']
month = highest_sales_month_year['month']

# Define the Python function for Turkish month names
def month_number_to_turkish(month_num):
    months_turkish = {
        1: "Ocak", 2: "Şubat", 3: "Mart",
        4: "Nisan", 5: "Mayıs", 6: "Haziran",
        7: "Temmuz", 8: "Ağustos", 9: "Eylül",
        10: "Ekim", 11: "Kasım", 12: "Aralık"
    }
    return months_turkish.get(month_num, "")

# Apply the function to convert month number to Turkish name
month_turkish = month_number_to_turkish(month)

# Print the result
print(f"The month with the highest total sales is {month_turkish} of year {year}")
```

```text
The month with the highest total sales is Kasım of year 2013
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Trap:**

Look at the names in the cell above. `year = ...` and `month = ...` replace the `year()` and `month()` functions we imported from `pyspark.sql.functions`. Any later cell that calls `year("orderDate")` now fails with a `TypeError`, because `year` is an integer. The same happens with `from pyspark.sql.functions import sum`: it hides the built-in Python `sum`. The safe habit is `from pyspark.sql import functions as F` and then `F.year`, `F.month` and `F.sum`. The next step uses this style.

{{< /alert >}}

## 📆 Step 6: The Day of the Week with the Highest Sales

`dayofweek()` returns a number from 1 to 7, where 1 is Sunday and 7 is Saturday. To show Turkish names for all seven days, a small lookup DataFrame works better than a Python function: we can join it like any other table, and the names stay next to the numbers in the result.

```python
from pyspark.sql import functions as F

turkish_days = spark.createDataFrame(
    [(1, "Pazar"), (2, "Pazartesi"), (3, "Salı"), (4, "Çarşamba"),
     (5, "Perşembe"), (6, "Cuma"), (7, "Cumartesi")],
    ["dayOfWeek", "dayName"],
)

sales_by_day = (
    df_orders.join(df_order_items, df_orders.orderId == df_order_items.orderItemOrderId)
    .withColumn("dayOfWeek", F.dayofweek("orderDate"))
    .groupBy("dayOfWeek")
    .agg(F.sum("orderItemSubTotal").alias("totalSales"))
    .join(F.broadcast(turkish_days), "dayOfWeek")
    .orderBy(F.col("totalSales").desc())
)

sales_by_day.show()
```

The first row of the result is the answer to question 6.

{{< alert icon="edit" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Key Points:**

- `dayofweek()` starts the week on Sunday (1), not Monday
- `join(other, "dayOfWeek")` with a column name keeps only one `dayOfWeek` column in the result
- `F.broadcast()` sends the seven-row lookup table to every executor, so the big side does not need a shuffle for this join
- For English names, `F.date_format("orderDate", "EEEE")` returns the full day name without a lookup table

{{< /alert >}}

## 🐘 Step 7: Build the Wide Table and Write It to PostgreSQL

The last question asks for the largest possible table from all six tables, written to a table named `retail_all` in a PostgreSQL database named `test1`. A wide, denormalized table like this is handy for BI tools and ad hoc SQL: analysts can filter on any column without writing joins.

### Create the Target Database

Create the database once, with `psql` or in the SQL editor of DBeaver:

```bash
psql -h localhost -p 5432 -c "CREATE DATABASE test1;"
```

### Add the PostgreSQL JDBC Driver to Spark

Spark talks to PostgreSQL through the PostgreSQL JDBC driver, and the Homebrew Spark does not include it. The simplest way is to let Spark download it when the session starts. I use version 42.3.5 here, the same driver that the Docker image of the [standalone cluster](../20240605-spark-deploy/) copies into `/opt/spark/jars`:

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("RetailAll")
    .config("spark.jars.packages", "org.postgresql:postgresql:42.3.5")
    .getOrCreate()
)
```

{{< alert icon="triangle-exclamation" cardColor="#ffd874" iconColor="#0f172a" textColor="#0f172a" >}}

**Important:**

`spark.jars.packages` is only read when the JVM starts. If a SparkSession already runs in your notebook, `getOrCreate()` returns it and the new setting has no effect. Restart the kernel first, then create the session and read the six CSV files again as in Step 1.

{{< /alert >}}

### Join All Six Tables

The target table has 30 columns, all columns of the six tables in this order:

```text
root
 |-- orderItemName: integer (nullable = true)
 |-- orderItemOrderId: integer (nullable = true)
 |-- orderItemProductId: integer (nullable = true)
 |-- orderItemQuantity: integer (nullable = true)
 |-- orderItemSubTotal: double (nullable = true)
 |-- orderItemProductPrice: double (nullable = true)
 |-- orderId: integer (nullable = true)
 |-- orderDate: timestamp (nullable = true)
 |-- orderCustomerId: integer (nullable = true)
 |-- orderStatus: string (nullable = true)
 |-- customerId: integer (nullable = true)
 |-- customerFName: string (nullable = true)
 |-- customerLName: string (nullable = true)
 |-- customerEmail: string (nullable = true)
 |-- customerPassword: string (nullable = true)
 |-- customerStreet: string (nullable = true)
 |-- customerCity: string (nullable = true)
 |-- customerState: string (nullable = true)
 |-- customerZipcode: integer (nullable = true)
 |-- productId: integer (nullable = true)
 |-- productCategoryId: integer (nullable = true)
 |-- productName: string (nullable = true)
 |-- productDescription: string (nullable = true)
 |-- productPrice: double (nullable = true)
 |-- productImage: string (nullable = true)
 |-- categoryId: integer (nullable = true)
 |-- categoryDepartmentId: integer (nullable = true)
 |-- categoryName: string (nullable = true)
 |-- departmentId: integer (nullable = true)
 |-- departmentName: string (nullable = true)
```

The invoice line is the most detailed level, so we start from `order_items` and add the other tables around it. The join type is the important decision:

- `order_items` to `orders` and `orders` to `customers`: inner joins. Every invoice line belongs to an order, and every order to a customer.
- `products`, `categories` and `departments`: left joins. The `categories` table also uses a department id 8, but the departments table stops at id 7, as we saw in Step 1. You can list the department ids of the categories with `df_categories.select("categoryDepartmentId").distinct().orderBy("categoryDepartmentId").show()`. An inner join would silently drop every row whose category points to the missing department. A left join keeps the row and fills the department columns with `NULL`.

In this dataset, none of the ordered products belong to those categories, so an inner join would return the same rows today. The left join keeps the table correct on the day such a product is sold.

```python
retail_all = (
    df_order_items
    .join(df_orders, df_order_items.orderItemOrderId == df_orders.orderId)
    .join(df_customers, df_orders.orderCustomerId == df_customers.customerId)
    .join(df_products, df_order_items.orderItemProductId == df_products.productId, "left")
    .join(df_categories, df_products.productCategoryId == df_categories.categoryId, "left")
    .join(df_departments, df_categories.categoryDepartmentId == df_departments.departmentId, "left")
)

retail_all.printSchema()
print(len(retail_all.columns))
```

Compare the printed schema with the target schema above. Because we start from `order_items`, the 11452 orders without invoice lines from Step 2 are not in this table. If the business also wants those orders, start from `df_orders` and left join `df_order_items` instead.

### Write to PostgreSQL over JDBC

The DataFrame writer with the `jdbc` format creates the table and inserts the rows in parallel, one connection per partition:

```python
jdbc_url = "jdbc:postgresql://localhost:5432/test1"

(
    retail_all.write
    .format("jdbc")
    .mode("overwrite")
    .option("driver", "org.postgresql.Driver")
    .option("url", jdbc_url)
    .option("dbtable", "retail_all")
    .option("user", "<db-user>")
    .option("password", "<db-password>")
    .save()
)
```

### Read It Back

A quick check reads the table back through the same driver:

```python
df_check = (
    spark.read
    .format("jdbc")
    .option("driver", "org.postgresql.Driver")
    .option("url", jdbc_url)
    .option("dbtable", "retail_all")
    .option("user", "<db-user>")
    .option("password", "<db-password>")
    .load()
)

print(df_check.count())
```

The count should match the 172198 rows of `order_items` from Step 2, because the inner joins only add columns: in this dataset, every invoice line finds its order and customer.

{{< alert icon="lightbulb" cardColor="#ffb3fd" iconColor="#0f172a" textColor="#0f172a" >}}

**Tip:**

Spark creates the PostgreSQL columns with quoted names, so the camelCase names keep their case. In `psql` or DBeaver, put the column names in double quotes, otherwise PostgreSQL looks for lowercase names:

```sql
SELECT "orderStatus", COUNT(*)
FROM retail_all
GROUP BY "orderStatus";
```

{{< /alert >}}

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}

**Info:**

Never keep database passwords in a notebook that you share or commit. Read them from an environment variable, for example `os.environ["PGPASSWORD"]`, or from a secret store.

{{< /alert >}}

## ✅ Best Practices

{{< alert icon="lightbulb" cardColor="#e0f7fa" iconColor="#0f172a" textColor="#0f172a" >}}

**Production Best Practices:**

1. **Import functions as a module**: `from pyspark.sql import functions as F` avoids hiding Python built-ins like `sum`, `round` and `max`
2. **Know your grain**: count rows and distinct keys before you join, so you know what one row means
3. **Choose the join type on purpose**: inner joins drop rows without a match; check for orphan keys and use left joins where a lookup may be missing
4. **Check a key number twice**: a shell count, a SQL query or a second DataFrame path catches silent mistakes
5. **Check filter values in the data**: `df.select("orderStatus").distinct().show()` before you filter on a string
6. **Round money only at the end**: sum the raw values, round or cast to decimal in the final result
7. **Use `mode("overwrite")` for reruns**: otherwise the second run fails on an existing path or table
8. **Broadcast small lookup tables**: a few rows next to millions should not cause a shuffle
9. **Keep credentials out of code**: environment variables or a secret store

{{< /alert >}}

## 🎯 Summary

We answered seven business questions on a six-table retail dataset with the PySpark DataFrame API:

- ✅ **Counted rows and distinct orders**: 68883 orders, 172198 invoice lines and 57431 distinct orders with lines, checked again with shell tools
- ✅ **Joined, filtered and aggregated**: the most canceled products and categories by sales amount
- ✅ **Wrote Parquet**: and saw the part files and the `_SUCCESS` marker
- ✅ **Worked with dates**: November 2013 had the highest sales, with Turkish month and day names
- ✅ **Avoided a naming trap**: Python variables that hide Spark functions
- ✅ **Built a wide table**: inner joins for orders and customers, left joins for the product catalog, written to PostgreSQL over JDBC

So far, we ran all our code in a notebook. In the [next article](../20240608-spark-submit/), we will package Spark code as an application with a helper module and submit it with `spark-submit`.

## 📚 Related Articles

- [Deploy a Spark Cluster: Local, Docker and Kubernetes](../20240605-spark-deploy/)
- [Clean Up Dirty Data with PySpark](../20240606-spark-cleanup-data/)
- [Submitting a PySpark Application with spark-submit](../20240608-spark-submit/)
- [Optimizing Spark Applications: Joins, Caching, Partitions and AQE](../20240609-spark-optimization/)
- [Processing Complex Nested JSON with Spark](../20240609-spark-json-process/)

If you have questions about Spark DataFrames or joins, reach out to me on [LinkedIn](https://www.linkedin.com/in/nacisimsek/).
