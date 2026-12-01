# SQL SELECT Queries

> Notes from the **Data with Baraa** SQL course – Lesson 1: SQL Select Queries.
> Database used: `MyDatabase` (tables: `customers`, `orders`).

---

## Table of Contents

1. [Setup: Choosing the Database](#1-setup-choosing-the-database)
2. [SELECT – All Columns](#2-select--all-columns)
3. [SELECT – Specific Columns](#3-select--specific-columns)
4. [WHERE – Filtering Rows](#4-where--filtering-rows)
5. [ORDER BY – Sorting](#5-order-by--sorting)
6. [GROUP BY – Aggregating](#6-group-by--aggregating)
7. [AS – Aliases](#7-as--aliases)
8. [HAVING – Filtering After Aggregation](#8-having--filtering-after-aggregation)
9. [DISTINCT – Removing Duplicates](#9-distinct--removing-duplicates)
10. [TOP – Limiting Rows](#10-top--limiting-rows)
11. [Query Order](#11-query-order)
12. [Translating a Question into a Query](#12-translating-a-question-into-a-query)
13. [Execution Order vs. Coding Order](#13-execution-order-vs-coding-order)
14. [Types of Filtering in SQL](#14-types-of-filtering-in-sql)

---

## 1. Setup: Choosing the Database

Before running any query, choose the correct database using the `USE` statement.

```sql
USE MyDatabase;
```

> **Tip:** To execute a single query, **select it first** and then run it. Otherwise all queries in the file will run together.

---

## 2. SELECT – All Columns

`*` means **all columns**.

**Example: Retrieve all customer data**

```sql
SELECT * FROM customers;
```

**Example: Retrieve all order data**

```sql
SELECT * FROM orders;
```

---

## 3. SELECT – Specific Columns

Instead of `*`, list only the columns you need, separated by commas.

**Example: Retrieve only the first name, country and score of each customer**

```sql
SELECT first_name, country, score
FROM customers;
```

---

## 4. WHERE – Filtering Rows

`WHERE` filters rows **before** any aggregation happens.

**Example: Retrieve customers whose score is not 0**

```sql
SELECT *
FROM customers
WHERE score != 0;
```

**Example: Retrieve customers from Germany**

```sql
SELECT *
FROM customers
WHERE country = 'Germany';
```

> **Note:** Put string values between single quotes `''`.

---

## 5. ORDER BY – Sorting

Sorts the result by one or more columns.

- `ASC` → ascending (lowest to highest). **This is the default.**
- `DESC` → descending (highest to lowest).

**Example: Sort customers by score, lowest first**

```sql
SELECT *
FROM customers
ORDER BY score ASC;
```

**Example (Nested ORDER BY): Sort customers by country (A→Z), then by score (highest first) inside each country**

```sql
SELECT *
FROM customers
ORDER BY country ASC, score DESC;
```

> **Note:** The order of columns in `ORDER BY` is crucial, because sorting is **sequential** (first column first, then the next one breaks the ties).

---

## 6. GROUP BY – Aggregating

`GROUP BY` combines rows with the same value and **aggregates a column by another column**.

**Rules:**

- Every column in the `SELECT` must be either **aggregated** (`SUM`, `COUNT`, `AVG`, ...) or **included in the `GROUP BY`**.
- The result of `GROUP BY` is determined by the **unique values** of the grouped column(s).

**Example: Find the total score for each country**

```sql
SELECT
    country,                -- category
    SUM(score) AS total_score  -- aggregation
FROM customers
GROUP BY country;
```

**Example: Find the total score and the number of customers for each country**

```sql
SELECT
    country,
    SUM(score)  AS total_scores,
    COUNT(id)   AS num_of_customers
FROM customers
GROUP BY country;
```

---

## 7. AS – Aliases

`AS` gives a **shorthand name (label)** to a column or table in a query.

> **Note:** The alias exists **only in this query**. You are not renaming anything inside the database, and you **cannot** use it in other queries. It is only known for this query and only appears in your results.

(See the `AS total_score` and `AS num_of_customers` in the examples above.)

---

## 8. HAVING – Filtering After Aggregation

`HAVING` filters data **after aggregation**, and it can be used only with `GROUP BY`.

| Clause   | When it filters       | Works on                                   |
|----------|-----------------------|--------------------------------------------|
| `WHERE`  | **Before** aggregation | Columns (e.g. `score`, `country`)          |
| `HAVING` | **After** aggregation  | Aggregate functions (e.g. `AVG(score)`)    |

**Example: Find the average score for each country, considering only customers with a score not equal to 0, and return only countries whose average score is higher than 430**

```sql
SELECT
    country,
    AVG(score) AS avg_score
FROM customers
WHERE score != 0
GROUP BY country
HAVING AVG(score) > 430;
```

---

## 9. DISTINCT – Removing Duplicates

`DISTINCT` removes repeated values, so each value appears **only once**.

**Example: Return the list of unique countries**

```sql
SELECT DISTINCT country
FROM customers;
```

> **Bad habit:** Don't use `DISTINCT` unless it's necessary – it can slow down your query.

---

## 10. TOP – Limiting Rows

`TOP` restricts the **number of rows** returned.

> **Note:** This type of filtering is **not based on a condition**, it is only based on the number of rows.
> `TOP` is SQL Server syntax. In MySQL / PostgreSQL the equivalent is `LIMIT`.

**Example: Retrieve any 3 customers** (don't forget the `*`)

```sql
SELECT TOP 3 *
FROM customers;
```

**Example: Retrieve the top 3 customers with the highest scores**

```sql
SELECT TOP 3 *
FROM customers
ORDER BY score DESC;
```

**Example: Retrieve the 2 customers with the lowest scores**

```sql
SELECT TOP 2 *
FROM customers
ORDER BY score ASC;
```

**Example: Retrieve the 2 most recent orders**

```sql
SELECT TOP 2 *
FROM orders
ORDER BY order_date DESC;
```

---

## 11. Query Order

The order in which the clauses must be **written**:

```text
SELECT
DISTINCT
TOP
FROM
WHERE
GROUP BY
HAVING
ORDER BY
```

---

## 12. Translating a Question into a Query

A quick cheat sheet to convert an English request into SQL:

| In the question...        | In SQL                  |
|---------------------------|-------------------------|
| retrieve                  | `SELECT`                |
| all                       | `*`                     |
| customers (table name)    | `FROM customers`        |
| with a ... / that have ...| `WHERE`                 |
| sort by                   | `ORDER BY`              |
| for each ...              | `GROUP BY`              |
| unique / without duplicates | `DISTINCT`            |
| first N / top N           | `TOP N`                 |

---

## 13. Execution Order vs. Coding Order

The order in which you **write** a query (Coding Order) is different from the order in which SQL **executes** it (Execution Order).

**Example query used to explain the difference:**

```sql
SELECT DISTINCT TOP 2
    col1,
    SUM(col2)
FROM table
WHERE col1 = 10
GROUP BY col1
HAVING SUM(col2) > 30
ORDER BY col1 ASC;
```

| Execution Order | Clause              | What happens                                              |
|:---------------:|---------------------|-----------------------------------------------------------|
| 1               | `FROM`              | Get the data from the table in the database               |
| 2               | `WHERE`             | Filter the rows **before** aggregation                    |
| 3               | `GROUP BY`          | Group the rows and aggregate them (e.g. `SUM`)            |
| 4               | `HAVING`            | Filter the groups **after** aggregation                   |
| 5               | `SELECT DISTINCT`   | Choose the columns, then remove duplicates                |
| 6               | `ORDER BY`          | Sort the result                                           |
| 7               | `TOP`               | Keep only the first N rows of the sorted result           |

> **Why does this matter?**
> Even though `SELECT` is the **first** thing you write, it is executed **fifth**. That's why `WHERE` can't use an aggregate function (aggregation hasn't happened yet) and why `HAVING` can.

---

## 14. Types of Filtering in SQL

SQL has different "filters", and each one works on a different part of the data and at a different stage:

| What you want to filter          | Clause used        | Example                  |
|----------------------------------|--------------------|--------------------------|
| **Columns**                      | `SELECT`           | `SELECT col1, col2`      |
| **Duplicates**                   | `DISTINCT`         | `SELECT DISTINCT col1`   |
| **Result rows** (limit the number)| `TOP`             | `TOP 2`                  |
| **Rows before aggregation**      | `WHERE`            | `WHERE col1 = 10`        |
| **Rows after aggregation**       | `HAVING`           | `HAVING SUM(col2) > 30`  |

**Full example showing all the filters together:**

```sql
SELECT DISTINCT TOP 2       -- filter columns + filter duplicates + filter result rows
    col1,
    SUM(col2)
FROM table
WHERE col1 = 10             -- filter rows BEFORE aggregation
GROUP BY col1
HAVING SUM(col2) > 30       -- filter rows AFTER aggregation
ORDER BY col1 ASC;
```
