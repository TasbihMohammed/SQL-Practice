# SQL DML Commands (Data Manipulation Language)

> Database used: `MyDatabase` (tables: `customers`, `people`).
> Syntax follows **SQL Server** (T-SQL).

---

## Table of Contents

1. [What is DML?](#1-what-is-dml)
2. [INSERT – Adding Data](#2-insert--adding-data)
3. [UPDATE – Changing Existing Data](#3-update--changing-existing-data)
4. [DELETE – Removing Rows](#4-delete--removing-rows)
5. [TRUNCATE – Clearing a Whole Table](#5-truncate--clearing-a-whole-table)
6. [DELETE vs. TRUNCATE](#6-delete-vs-truncate)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)

---

## 1. What is DML?

**DML (Data Manipulation Language)** is the group of SQL commands used to **add, change, and remove the data inside tables**.

| Command    | Purpose                                  |
|------------|------------------------------------------|
| `INSERT`   | Add new rows                             |
| `UPDATE`   | Change the data of existing rows         |
| `DELETE`   | Remove rows                              |

> **DDL vs. DML:**
> - **DDL** (`CREATE`, `ALTER`, `DROP`) changes the **structure** of the table.
> - **DML** (`INSERT`, `UPDATE`, `DELETE`) changes the **data** inside the table.

---

## 2. INSERT – Adding Data

`INSERT` adds new rows to a table. There are two ways to do it.

### 2.1 INSERT with manual values

**Syntax:**

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

**Example: Add two new customers to the `customers` table**

```sql
INSERT INTO customers (id, first_name, country, score)
VALUES
    (6, 'Anna', 'USA', NULL),
    (7, 'Sam',  NULL,  100);
```

**Check the result:**

```sql
SELECT * FROM customers;
```

**Rules and notes:**

- **Match the number of columns and values.**
- **Columns and values must be in the same order.**
- Values must match the **data type**, **column count**, and **constraints** of the table.
- The column list is **optional**. If you don't specify columns, SQL expects values for **all** columns.
- You can insert **multiple rows** in one statement (as in the example above).
- Columns not included in the `INSERT` become `NULL` (unless there is a default value or a constraint), so you can only skip **nullable** columns.

> **Tip:** Always list the columns explicitly, for clarity and maintainability. If someone adds a column to the table later, your query will still work.

### 2.2 INSERT using SELECT

Moves data **from one table to another** (from the **source** table to the **target** table). You write a `SELECT` query on the source table and use it to insert into the target table.

**Syntax:**

```sql
INSERT INTO target_table (column1, column2, ...)
SELECT column1, column2, ...
FROM source_table;
```

**Example: Copy customers into the `people` table**

```sql
INSERT INTO people (id, person_name, birth_date, phone)
SELECT
    id,
    first_name,
    NULL,        -- no birth date available in customers
    'unknown'    -- fixed value, because phone is NOT NULL in people
FROM customers;
```

**Check the result:**

```sql
SELECT * FROM people;
```

**Notes:**

- You can put **fixed values** (like `NULL` or `'unknown'`) in the `SELECT` list when the source table doesn't have a matching column.
- The number and data types of the selected columns must match the target columns.
- The `people` table must already exist (created with `CREATE TABLE`), and the inserted `id` values must not violate its primary key.

---

## 3. UPDATE – Changing Existing Data

`UPDATE` changes the data of rows that **already exist**.

**Syntax:**

```sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

> **Warning:** Always use `WHERE`. Without it, **all rows** in the table get updated.

> **Best practice:** Check with `SELECT` (using the same `WHERE`) before running `UPDATE`, to make sure you are updating the right rows.

**Example: Set the score of customer 6 to 0**

```sql
-- Check first
SELECT * FROM customers WHERE id = 6;

-- Then update
UPDATE customers
SET score = 0
WHERE id = 6;
```

**Example: Update multiple columns for customer 7 (score = 0 and country = 'UK')**

```sql
UPDATE customers
SET score = 0,
    country = 'UK'
WHERE id = 7;
```

**Example: Update a subset of customers (everyone with score 0 gets score 10)**

```sql
UPDATE customers
SET score = 10
WHERE score = 0;
```

> **Note:** This one affects **every row** that matches the condition, not just one. That's why checking with `SELECT` first is important.

---

## 4. DELETE – Removing Rows

`DELETE` removes **rows** from a table. The table itself and its structure remain.

**Syntax:**

```sql
DELETE FROM table_name
WHERE condition;
```

> **Warning:** Always use `WHERE`. Without it, **all rows** in the table get deleted.

> **Best practice:** Check with `SELECT` before running `DELETE`, to avoid deleting the wrong data.

**Example: Delete all customers with an id greater than 5**

```sql
-- Check first
SELECT * FROM customers WHERE id > 5;

-- Then delete
DELETE FROM customers
WHERE id > 5;
```

---

## 5. TRUNCATE – Clearing a Whole Table

`TRUNCATE` clears **all rows** from a table at once, without checking conditions row by row. The table structure remains.

**Syntax:**

```sql
TRUNCATE TABLE table_name;
```

**Example: Empty the `people` table**

```sql
TRUNCATE TABLE people;
```

> **Note:** `TRUNCATE TABLE table_name` gives the same result as `DELETE FROM table_name` (no `WHERE`), but `TRUNCATE` is **faster**.

---

## 6. DELETE vs. TRUNCATE

| Feature               | `DELETE`                          | `TRUNCATE`                              |
|-----------------------|-----------------------------------|-----------------------------------------|
| Can use `WHERE`       | Yes                               | **No**, it always clears the whole table |
| Removes               | Selected rows (or all)            | All rows                                |
| Speed                 | Slower on big tables              | **Faster**                              |
| Logging               | Logs each deleted row             | Minimal logging                         |
| Resets identity counter | No                              | Yes (in SQL Server)                     |

> **Which to use?**
> - Need to remove **specific rows** → `DELETE ... WHERE`.
> - Need to **empty the whole table** quickly → `TRUNCATE TABLE`.

---

## 7. Summary Cheat Sheet

| Command | Syntax | What it does |
|---------|--------|--------------|
| **INSERT** (values) | `INSERT INTO t (c1, c2) VALUES (v1, v2);` | Adds new rows manually |
| **INSERT** (select) | `INSERT INTO t (c1, c2) SELECT c1, c2 FROM s;` | Copies rows from another table |
| **UPDATE** | `UPDATE t SET c1 = v1 WHERE condition;` | Changes existing rows |
| **DELETE** | `DELETE FROM t WHERE condition;` | Removes specific rows |
| **TRUNCATE** | `TRUNCATE TABLE t;` | Removes all rows quickly |

**Golden rules:**

1. Always use `WHERE` with `UPDATE` and `DELETE`.
2. Run a `SELECT` with the same `WHERE` first to preview the affected rows.
3. Always list the columns explicitly in `INSERT`.
