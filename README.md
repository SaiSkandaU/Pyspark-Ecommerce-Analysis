# E-Commerce Sales Analysis with PySpark

A beginner-friendly PySpark project that demonstrates core Spark concepts using a small e-commerce orders dataset: creating a Spark session, building a DataFrame, and running aggregations to calculate total sales per city.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Setup](#setup)
- [Code Walkthrough](#code-walkthrough)
- [Output](#output)
- [Project Structure](#project-structure)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Overview

This project shows the basic PySpark workflow used in real-world e-commerce analytics:

1. Initialize a `SparkSession`
2. Create a DataFrame from order records
3. Perform a `groupBy` aggregation to compute city-wise sales
4. Stop the Spark session to release resources

It is designed to run in **Google Colab** with no local installation required.

## Tech Stack

| Component    | Technology                |
|--------------|---------------------------|
| Language     | Python 3                  |
| Framework    | Apache Spark (PySpark 4.0.5) |
| Environment  | Google Colab (Jupyter Notebook) |
| Execution    | Spark local mode (`local[*]`) |

## Dataset

A small sample dataset defined directly in the notebook (no external files needed):

| order_id | customer | city       | amount |
|----------|----------|------------|--------|
| 101      | Arun     | Chennai    | 2500   |
| 102      | Bala     | Coimbatore | 1800   |
| 103      | Arun     | Chennai    | 3000   |
| 104      | David    | Bengaluru  | 4500   |
| 105      | Bala     | Coimbatore | 2200   |

**Columns**

- `order_id`: unique order identifier
- `customer`: customer name
- `city`: city where the order was placed
- `amount`: order value

## Setup

### Option 1: Google Colab (recommended)

1. Open the notebook in Google Colab.
2. If PySpark is not already available, run:
   ```python
   !pip install pyspark
   ```
3. Run all cells in order.

### Option 2: Local machine

```bash
pip install pyspark jupyter
jupyter notebook
```

> Requires Java 17 or later, which is needed by Spark 4.x.

## Code Walkthrough

### 1. Start a Spark session

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("EcommerceSpark Application")
    .master("local[*]")
    .getOrCreate()
)
print(spark.version)
```

`local[*]` runs Spark on all available CPU cores of the machine.

### 2. Create the orders DataFrame

```python
orders = [
    (101, "Arun", "Chennai", 2500),
    (102, "Bala", "Coimbatore", 1800),
    (103, "Arun", "Chennai", 3000),
    (104, "David", "Bengaluru", 4500),
    (105, "Bala", "Coimbatore", 2200),
]
columns = ["order_id", "customer", "city", "amount"]

orders_df = spark.createDataFrame(orders, columns)
orders_df.show()
```

### 3. Calculate total sales per city

```python
from pyspark.sql.functions import sum

city_sales = (
    orders_df
    .groupBy("city")
    .agg(sum("amount").alias("total_sales"))
)
city_sales.show()
```

### 4. Stop the session

```python
spark.stop()
```

## Output

**Orders DataFrame**

```
+--------+--------+----------+------+
|order_id|customer|      city|amount|
+--------+--------+----------+------+
|     101|    Arun|   Chennai|  2500|
|     102|    Bala|Coimbatore|  1800|
|     103|    Arun|   Chennai|  3000|
|     104|   David| Bengaluru|  4500|
|     105|    Bala|Coimbatore|  2200|
+--------+--------+----------+------+
```

**Total sales by city**

```
+----------+-----------+
|      city|total_sales|
+----------+-----------+
|   Chennai|       5500|
|Coimbatore|       4000|
| Bengaluru|       4500|
+----------+-----------+
```

**Insight:** Chennai generates the highest total sales (5,500), followed by Bengaluru (4,500) and Coimbatore (4,000).

## Project Structure

```
pyspark-ecommerce-analysis/
├── ecommerce_analysis.ipynb   # Main notebook
└── README.md
```

## Future Enhancements

- Load orders from a CSV or Parquet file instead of in-memory data
- Add customer-wise sales and average order value
- Rank cities or customers using window functions
- Use Spark SQL (`createOrReplaceTempView`) for queries
-
