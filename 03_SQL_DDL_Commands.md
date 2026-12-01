# SQL DDL Commands (Data Definition Language)

> Syntax in these notes follows **SQL Server** (T-SQL).

---

## Table of Contents

1. [What is DDL?](#1-what-is-ddl)
2. [Quick Review: Data Types](#2-quick-review-data-types)
3. [CREATE – Creating a Table](#3-create--creating-a-table)
4. [ALTER – Modifying a Table](#4-alter--modifying-a-table)
5. [DROP – Deleting a Table](#5-drop--deleting-a-table)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)

---

## 1. What is DDL?

**DDL (Data Definition Language)** is the group of SQL commands used to define and manage the **structure** of the database (tables, columns, data types, constraints), **not the data inside it**.

| Command  | Purpose                                          |
|----------|--------------------------------------------------|
| `CREATE` | Create a new object (e.g. a table)               |
| `ALTER`  | Change the structure of an existing object      |
| `DROP`   | Delete an object permanently                     |

> **Note:** `SELECT` is used to **read** data. DDL commands are used to **build and change the structure** that holds the data.

---

## 2. Quick Review: Data Types

Every column must have a **data type** that defines what kind of values it can store.

| Data Type      | Stores                                   | Example value          |
|----------------|------------------------------------------|------------------------|
| `INT`          | Whole numbers                            | `25`                   |
| `DECIMAL(p,s)` | Exact decimal numbers                    | `99.50`                |
| `VARCHAR(n)`   | Text up to `n` characters (variable length) | `'Germany'`         |
| `CHAR(n)`      | Text of fixed length `n`                 | `'EG'`                 |
| `DATE`         | A date (year, month, day)                | `'2026-12-01'`         |

> **Note:** `VARCHAR(50)` means the column can hold **up to** 50 characters, not exactly 50.

---

## 3. CREATE – Creating a Table

`CREATE TABLE` creates a new table in the database.

**Syntax:**

```sql
CREATE TABLE table_name (
    column_name  data_type  constraints,
    column_name  data_type  constraints,
    ...
);
```

**Example: Create a `people` table**

```sql
CREATE TABLE people (
    -- column_name  data_type  constraints
    id          INT          NOT NULL,
    person_name VARCHAR(50)  NOT NULL,
    birth_date  DATE,
    phone       VARCHAR(15)  NOT NULL,

    -- Define the primary key: each row is uniquely identified by id (no duplicates, no NULLs)
    CONSTRAINT pk_people PRIMARY KEY (id)
);
```

**Check the new table (it will be empty):**

```sql
SELECT * FROM people;
```

### Breaking down the example

| Part | Meaning |
|------|---------|
| `id INT NOT NULL` | Column `id`, whole numbers, **cannot be empty** |
| `person_name VARCHAR(50) NOT NULL` | Column for text up to 50 characters, **required** |
| `birth_date DATE` | Column for dates. No `NOT NULL`, so it is **optional** (can be `NULL`) |
| `phone VARCHAR(15) NOT NULL` | Text up to 15 characters, **required** |
| `CONSTRAINT pk_people PRIMARY KEY (id)` | Makes `id` the **primary key** |

### Constraints used

- **`NOT NULL`**: the column must always have a value.
- **`PRIMARY KEY`**: uniquely identifies each row. It must be **unique** and **not null**. A table can have only **one** primary key.

> **Note:** Naming the constraint (`pk_people`) is optional, but it makes it easier to modify or drop the constraint later.

> **Tip:** Each column should have a clear name, the right data type, and its constraints defined from the start.

---

## 4. ALTER – Modifying a Table

`ALTER TABLE` changes the structure of a table that **already exists**, without deleting it.

### 4.1 ADD – Add a new column

**Syntax:**

```sql
ALTER TABLE table_name
ADD column_name data_type constraints;
```

**Example: Add an `email` column to `people`**

```sql
ALTER TABLE people
ADD email VARCHAR(50) NOT NULL;
```

> **Notes:**
> - New columns are **appended at the end** of the table by default.
> - If the table **already contains rows**, adding a `NOT NULL` column without a default value will **fail**, because the existing rows would have no value for it. Solutions: allow `NULL`, or provide a default:
>
> ```sql
> ALTER TABLE people
> ADD email VARCHAR(50) NOT NULL DEFAULT 'unknown';
> ```

### 4.2 DROP COLUMN – Remove a column

**Syntax:**

```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```

**Example: Remove the `phone` column from `people`**

```sql
ALTER TABLE people
DROP COLUMN phone;
```

> **Note:** Dropping a column **deletes all the data** stored in it.

### Other things ALTER can do (for later)

| Goal                      | SQL Server syntax                                           |
|---------------------------|-------------------------------------------------------------|
| Change a column's data type | `ALTER TABLE people ALTER COLUMN person_name VARCHAR(100);` |
| Rename a column           | `EXEC sp_rename 'people.person_name', 'full_name', 'COLUMN';` |

---

## 5. DROP – Deleting a Table

`DROP TABLE` deletes the **entire table**: its structure **and** all its data.

**Syntax:**

```sql
DROP TABLE table_name;
```

**Example: Delete the `people` table**

```sql
DROP TABLE people;
```

> **Warning:** `DROP` is **permanent**. There is no undo, so double-check the table name before running it.

### Don't confuse the two "DROP"s

| Command | What it removes |
|---------|-----------------|
| `ALTER TABLE ... DROP COLUMN ...` | One **column** from the table |
| `DROP TABLE ...` | The **whole table** |

---

## 6. Summary Cheat Sheet

| Command | Syntax | What it does |
|---------|--------|--------------|
| **CREATE** | `CREATE TABLE t (col type constraint, ...);` | Creates a new table |
| **ALTER + ADD** | `ALTER TABLE t ADD col type;` | Adds a column at the end of the table |
| **ALTER + DROP COLUMN** | `ALTER TABLE t DROP COLUMN col;` | Removes a column and its data |
| **DROP** | `DROP TABLE t;` | Deletes the whole table permanently |

**Full flow from the lesson:**

```sql
-- 1. Create the table
CREATE TABLE people (
    id          INT          NOT NULL,
    person_name VARCHAR(50)  NOT NULL,
    birth_date  DATE,
    phone       VARCHAR(15)  NOT NULL,
    CONSTRAINT pk_people PRIMARY KEY (id)
);

-- 2. Check it
SELECT * FROM people;

-- 3. Add a column
ALTER TABLE people
ADD email VARCHAR(50) NOT NULL;

-- 4. Remove a column
ALTER TABLE people
DROP COLUMN phone;

-- 5. Delete the table
DROP TABLE people;
```
