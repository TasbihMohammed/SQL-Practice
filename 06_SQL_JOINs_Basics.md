# SQL JOINs – Basics

> SQL JOINs (basics: `INNER`, `LEFT`, `RIGHT`, `FULL`).
> Database used: `MyDatabase` (tables: `customers`, `orders`).
> Syntax follows **SQL Server** (T-SQL).

---

## Table of Contents

1. [Combining Tables: Set Operators vs. JOINs](#1-combining-tables-set-operators-vs-joins)
2. [When to Use SQL JOINs](#2-when-to-use-sql-joins)
3. [JOIN Types Overview](#3-join-types-overview)
4. [No JOIN](#4-no-join)
5. [INNER JOIN](#5-inner-join)
6. [LEFT JOIN](#6-left-join)
7. [RIGHT JOIN](#7-right-join)
8. [FULL JOIN](#8-full-join)
9. [Which JOIN for Which Task?](#9-which-join-for-which-task)
10. [Summary Cheat Sheet](#10-summary-cheat-sheet)

---

## 1. Combining Tables: Set Operators vs. JOINs

Given two tables, **Table A (left)** and **Table B (right)**, there are two ways to combine them:

| | **Set Operators** | **JOINs** |
|---|---|---|
| Combine by | **Rows** (stack tables on top of each other, vertically) | **Columns** (put tables side by side, horizontally) |
| Requirement | Both tables must have the **same columns** | A **key column** that connects the two tables |
| Types | `UNION`, `UNION ALL`, `EXCEPT` (`MINUS`), `INTERSECT` | `INNER`, `FULL`, `LEFT`, `RIGHT` |
| Result | Same number of columns, **more rows** | **More columns**, rows depend on the matches |

> **Note:** This lesson covers **JOINs**. Set operators come later in the course.

**In the mind map:**

```text
                       Combine tables?
                      /               \
                  ROWS                 COLUMNS
                    |                     |
             SET OPERATORS             JOINS
        (same columns required)    (key column required)
          |                              |
    UNION, UNION ALL,            INNER, FULL,
    EXCEPT (MINUS), INTERSECT    LEFT, RIGHT
```

---

## 2. When to Use SQL JOINs

There are **3 main reasons** to join tables:

### 2.1 Recombine Data ("Big Picture")

You have several tables that are related to each other, and you need the **full picture** in one result. You join the main table with the other tables to get all the columns in one place.

- Typical joins: `INNER`, `LEFT`, `FULL`

### 2.2 Data Enrichment ("Extra Info")

You have a **master table** and you want to add **extra information** from another table (a few extra columns). The master table keeps **all** its rows, and the extra info is added next to them when it exists.

- Typical join: `LEFT`

### 2.3 Check Existence ("Filtering")

You want to **filter** rows of one table based on whether they **exist (or don't exist)** in another table. You join the tables just to check, then filter the rows.

- Typical joins: `INNER`, `LEFT` + `WHERE`, `FULL` + `WHERE`

| Use case | Idea | Typical JOIN |
|----------|------|--------------|
| **Recombine Data** | See the big picture in one table | `INNER` / `LEFT` / `FULL` |
| **Data Enrichment** | Add extra columns to a main table | `LEFT` |
| **Check Existence** | Filter rows by their existence in another table | `INNER` / `LEFT + WHERE` / `FULL + WHERE` |

---

## 3. JOIN Types Overview

### Basics (this lesson)

| Type | What it returns | Diagram idea |
|------|-----------------|--------------|
| **No JOIN** | Each table separately, no combining | A and B, separate |
| **INNER JOIN** | Only the **matching** rows from both tables | Only the **overlap** |
| **LEFT JOIN** | **All** rows from the left + only matching rows from the right | All of A (including the overlap) |
| **RIGHT JOIN** | **All** rows from the right + only matching rows from the left | All of B (including the overlap) |
| **FULL JOIN** | **All** rows from both tables | All of A and all of B |

### Advanced (later in the course)

| Type | What it returns |
|------|-----------------|
| **LEFT ANTI JOIN** | Rows from the left that have **no match** in the right |
| **RIGHT ANTI JOIN** | Rows from the right that have **no match** in the left |
| **FULL ANTI JOIN** | Rows that have **no match** on either side (everything except the overlap) |
| **CROSS JOIN** | **Every row** of A combined with **every row** of B (all possible combinations) |

---

## 4. No JOIN

Returns the data from the tables **without combining them**. Use it when you just need two separate results.

**Example: Retrieve all customers and all orders as two separate results**

```sql
SELECT * FROM customers;
SELECT * FROM orders;
```

---

## 5. INNER JOIN

Returns **only the matching rows** from both tables (only the **common** data).

**Syntax:**

```sql
SELECT columns
FROM table_a AS a
INNER JOIN table_b AS b
    ON a.key_column = b.key_column;
```

**Example: Retrieve each customer together with their orders (only customers who have placed orders)**

```sql
SELECT
    c.id,
    c.first_name,
    o.order_id,
    o.sales
FROM customers AS c
INNER JOIN orders AS o
    ON c.id = o.customer_id;
```

**Notes:**

- **The order of the tables doesn't matter** in an `INNER JOIN`. You get the same result if you swap them.
- Rows without a match in the other table are **dropped** (customers with no orders and orders with no customer don't appear).

### Column ambiguity and aliases

- If both tables have a column with the **same name**, SQL doesn't know which one you mean and gives an error. To avoid this, add the **table name (or alias) before the column**: `c.id`, `o.order_id`.
- `AS` gives each table a short **alias** (`customers AS c`), so the query is shorter and easier to read.
- It's good practice to use the prefix for **all** columns in a join query, even when there's no conflict.

### How the `ON` clause works

`ON` defines **how the tables are matched**: SQL compares the key column in table A with the key column in table B, and combines the rows where they are **equal**.

```sql
ON c.id = o.customer_id   -- customers.id  <->  orders.customer_id
```

---

## 6. LEFT JOIN

Returns **all rows from the left table** and **only the matching rows from the right table**.

- The **left** table is the **primary source** of data: we get **all** its rows, everything.
- The **right** table is the **secondary** table: we get **additional data**, only where there's a match.
- Where there's **no match** in the right table, its columns are filled with **`NULL`**.
- **The order of the tables is important.**

**Example: Retrieve all customers with their orders, including customers who haven't ordered anything**

```sql
SELECT
    c.id,
    c.first_name,
    o.order_id,
    o.sales
FROM customers AS c
LEFT JOIN orders AS o
    ON c.id = o.customer_id;
```

> **Note:** A customer with no orders still appears, but `order_id` and `sales` will be `NULL` for them.

> **Remember:** The "left" table is the one written **after `FROM`** (before the `JOIN` keyword). The "right" table is the one written **after `JOIN`**.

---

## 7. RIGHT JOIN

Returns **all rows from the right table** and **only the matching rows from the left table**. It's the mirror image of `LEFT JOIN`.

**Example: Retrieve all orders with their customer data, including orders with no matching customer**

```sql
SELECT
    c.id,
    c.first_name,
    o.order_id,
    o.sales
FROM customers AS c
RIGHT JOIN orders AS o
    ON c.id = o.customer_id;
```

**The same task using `LEFT JOIN`** (just swap the tables):

```sql
SELECT
    c.id,
    c.first_name,
    o.order_id,
    o.sales
FROM orders AS o
LEFT JOIN customers AS c
    ON o.customer_id = c.id;
```

> **Note:** Any `RIGHT JOIN` can be rewritten as a `LEFT JOIN` by **swapping the order of the tables**. Because of that, most people use `LEFT JOIN` only, since it's easier to read: the main table always comes first.

---

## 8. FULL JOIN

Returns **all rows from both tables**, matching them where possible.

- Rows that match are combined into one row.
- Rows with no match on the other side still appear, with `NULL` in the other table's columns.
- **The order of the tables doesn't matter** in a `FULL JOIN`.

**Example: Retrieve all customers and all orders, whether or not they match**

```sql
SELECT
    c.id,
    c.first_name,
    o.order_id,
    o.sales
FROM orders AS o
FULL JOIN customers AS c
    ON o.customer_id = c.id;
```

---

## 9. Which JOIN for Which Task?

| Task | Use | Why |
|------|-----|-----|
| Only the data that exists in **both** tables | `INNER JOIN` | Returns only matches |
| Keep **all rows of the main table**, add info from another | `LEFT JOIN` | Left table is the primary source |
| Keep **all rows from both** tables | `FULL JOIN` | Nothing is dropped |
| Find rows that **exist / don't exist** in another table | `INNER`, or `LEFT` / `FULL` + `WHERE` | Join, then filter on `NULL` or non-`NULL` |

**Order of tables:**

| JOIN | Does the order matter? |
|------|:----------------------:|
| `INNER JOIN` | No |
| `FULL JOIN`  | No |
| `LEFT JOIN`  | **Yes** |
| `RIGHT JOIN` | **Yes** |

---

## 10. Summary Cheat Sheet

| JOIN | Returns | Unmatched rows | Order matters? |
|------|---------|----------------|:--------------:|
| `INNER JOIN` | Only matching rows | Dropped from both sides | No |
| `LEFT JOIN`  | All rows from left + matches from right | Left kept, right columns = `NULL` | **Yes** |
| `RIGHT JOIN` | All rows from right + matches from left | Right kept, left columns = `NULL` | **Yes** |
| `FULL JOIN`  | All rows from both | Kept from both sides, missing side = `NULL` | No |

**Golden rules:**

1. Joins combine tables by **columns**, using a **key column** in the `ON` clause.
2. Prefix columns with the **table alias** (`c.id`) to avoid ambiguity.
3. Use `LEFT JOIN` when one table is your **main** table and the other only adds extra info.
4. A `RIGHT JOIN` is just a `LEFT JOIN` with the tables swapped.
