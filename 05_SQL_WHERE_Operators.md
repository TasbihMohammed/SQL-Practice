# SQL WHERE Operators

> WHERE Operators.

> Database used: `MyDatabase` (table: `customers`).
> Syntax follows **SQL Server** (T-SQL).

---

## Table of Contents

1. [Overview](#1-overview)
2. [Comparison Operators](#2-comparison-operators)
3. [Logical Operators](#3-logical-operators-and--or--not)
4. [Range Operator: BETWEEN](#4-range-operator-between)
5. [Membership Operators: IN / NOT IN](#5-membership-operators-in--not-in)
6. [Search Operator: LIKE](#6-search-operator-like)
7. [Working with NULL](#7-working-with-null)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)

---

## 1. Overview

The `WHERE` clause filters rows using a **condition**. Operators are what we use to build that condition.

| Category   | Operators                                  | Purpose                                   |
|------------|--------------------------------------------|-------------------------------------------|
| Comparison | `=`  `<>`  `!=`  `>`  `>=`  `<`  `<=`     | Compare a value with another value        |
| Logical    | `AND`  `OR`  `NOT`                         | Combine or reverse conditions             |
| Range      | `BETWEEN`                                  | Check if a value is within a range        |
| Membership | `IN`  `NOT IN`                             | Check if a value exists in a list         |
| Search     | `LIKE`                                     | Search for a pattern in text              |

---

## 2. Comparison Operators

Compare a column with a value and return only the rows where the comparison is **true**.

| Operator | Meaning                  | Example                  | Returns rows where...        |
|:--------:|--------------------------|--------------------------|------------------------------|
| `=`      | Equal to                 | `score = 500`            | score is exactly 500         |
| `!=` or `<>` | Not equal to         | `score != 500`           | score is anything but 500    |
| `>`      | Greater than             | `score > 500`            | score is above 500           |
| `>=`     | Greater than or equal to | `score >= 500`           | score is 500 or above        |
| `<`      | Less than                | `score < 500`            | score is below 500           |
| `<=`     | Less than or equal to    | `score <= 500`           | score is 500 or below        |

**Example: Retrieve customers whose score is exactly 500**

```sql
SELECT * FROM customers WHERE score = 500;
```

**Example: Retrieve customers whose score is not 500**

```sql
SELECT * FROM customers WHERE score != 500;
```

**Example: Retrieve customers whose score is greater than 500**

```sql
SELECT * FROM customers WHERE score > 500;
```

**Example: Retrieve customers whose score is 500 or more**

```sql
SELECT * FROM customers WHERE score >= 500;
```

**Example: Retrieve customers whose score is less than 500**

```sql
SELECT * FROM customers WHERE score < 500;
```

**Example: Retrieve customers whose score is 500 or less**

```sql
SELECT * FROM customers WHERE score <= 500;
```

> **Notes:**
> - `!=` and `<>` do the **same thing**. `<>` is the standard SQL form, `!=` is more familiar from other languages.
> - Text and dates can be compared too, e.g. `country = 'Germany'`. Strings go between single quotes `''`.
> - Rows where the column is `NULL` are **not** returned by any of these comparisons (see [Working with NULL](#7-working-with-null)).

---

## 3. Logical Operators (AND / OR / NOT)

Used to **combine** several conditions or **reverse** one.

| Operator | Rule                                        | Result is TRUE when...                 |
|----------|---------------------------------------------|----------------------------------------|
| `AND`    | **All** conditions must be true             | both sides are true                    |
| `OR`     | **At least one** condition must be true     | one side or both sides are true        |
| `NOT`    | **Reverses** the condition                  | the condition is false                 |

**Truth table for `AND` and `OR`:**

| Condition A | Condition B | `A AND B` | `A OR B` |
|:-----------:|:-----------:|:---------:|:--------:|
| TRUE        | TRUE        | TRUE      | TRUE     |
| TRUE        | FALSE       | FALSE     | TRUE     |
| FALSE       | TRUE        | FALSE     | TRUE     |
| FALSE       | FALSE       | FALSE     | FALSE    |

**Example (AND): Retrieve customers from the USA who have a score greater than 500**

```sql
SELECT * FROM customers WHERE country = 'USA' AND score > 500;
```

**Example (OR): Retrieve customers who are from the USA or have a score greater than 500**

```sql
SELECT * FROM customers WHERE country = 'USA' OR score > 500;
```

**Example (NOT): Retrieve customers whose score is NOT less than 500**

```sql
SELECT * FROM customers WHERE NOT score < 500;
```

> **Notes:**
> - `AND` makes the result **smaller** (more restrictive). `OR` makes it **bigger** (less restrictive).
> - `NOT score < 500` is the same as `score >= 500`.
> - **Priority:** `AND` is evaluated **before** `OR`. When mixing them, use **parentheses** to be clear:
>
> ```sql
> -- Customers from USA or Germany, who also have a score above 500
> SELECT * FROM customers
> WHERE (country = 'USA' OR country = 'Germany') AND score > 500;
> ```
>
> Without the parentheses, SQL would read it as: `country = 'USA'` **OR** (`country = 'Germany'` AND `score > 500`), which gives a different result.

---

## 4. Range Operator: BETWEEN

`BETWEEN` checks if a value is **within a range**. To build a range you need a **lower boundary** and an **upper boundary**.

- Anything **inside** the two boundaries is **TRUE**.
- Anything **outside** the boundaries is **FALSE**.
- The boundaries are **inclusive** (they count as TRUE).

**Syntax:**

```sql
WHERE column BETWEEN lower_value AND upper_value
```

**Example: Retrieve customers whose score is between 100 and 500**

```sql
SELECT * FROM customers WHERE score BETWEEN 100 AND 500;
```

**Same query with explicit comparisons** (this makes it clear that both boundaries are included):

```sql
SELECT * FROM customers WHERE score >= 100 AND score <= 500;
```

> **Notes:**
> - Always write the **lower value first**: `BETWEEN 100 AND 500` works, but `BETWEEN 500 AND 100` returns **no rows**.
> - `BETWEEN` works with numbers, dates, and text.
> - To **exclude** a range, use `NOT BETWEEN`:
>
> ```sql
> SELECT * FROM customers WHERE score NOT BETWEEN 100 AND 500;
> ```

---

## 5. Membership Operators: IN / NOT IN

`IN` checks if a value **exists in a list** of values. `NOT IN` is the opposite.

| Operator | Returns rows where the value is... |
|----------|-------------------------------------|
| `IN`     | **in** the list                     |
| `NOT IN` | **not in** the list                 |

**Syntax:**

```sql
WHERE column IN (value1, value2, value3, ...)
```

**Example: Retrieve customers from Germany or the USA**

```sql
SELECT * FROM customers WHERE country IN ('Germany', 'USA');
```

**Example: Retrieve customers who are NOT from Germany or the USA**

```sql
SELECT * FROM customers WHERE country NOT IN ('Germany', 'USA');
```

> **Tip:** Use `IN` instead of multiple `OR` conditions on the **same column**. It's shorter and easier to read:
>
> ```sql
> -- Long version
> WHERE country = 'Germany' OR country = 'USA'
>
> -- Short version (same result)
> WHERE country IN ('Germany', 'USA')
> ```

> **Warning:** If the list used with `NOT IN` contains a `NULL`, the query returns **no rows**. Be careful when the list comes from a subquery that might contain `NULL`.

---

## 6. Search Operator: LIKE

`LIKE` searches for a **pattern** in text. It uses **wildcards**:

| Wildcard | Meaning                         |
|:--------:|---------------------------------|
| `%`      | **Anything**: zero, one, or many characters |
| `_`      | **Exactly one** character       |

**Example: Retrieve customers whose first name starts with M**

```sql
SELECT * FROM customers WHERE first_name LIKE 'M%';
```

**Example: Retrieve customers whose first name ends with n**

```sql
SELECT * FROM customers WHERE first_name LIKE '%n';
```

**Example: Retrieve customers whose first name contains r anywhere**

```sql
SELECT * FROM customers WHERE first_name LIKE '%r%';
```

**Example: Retrieve customers whose first name has r in the 3rd position**

```sql
SELECT * FROM customers WHERE first_name LIKE '__r%';
```

### Pattern guide

| Pattern  | Meaning                                  | Matches                      | Doesn't match          |
|----------|------------------------------------------|------------------------------|------------------------|
| `'M%'`   | Starts with M                            | Maria, Martin, M             | John, Emma             |
| `'%n'`   | Ends with n                              | John, Ann, n                 | Anna, Maria            |
| `'%r%'`  | Contains r anywhere                      | Maria, Peter, Rory           | John, Anna             |
| `'__r%'` | r is the 3rd character (`_` `_` `r` then anything) | Mark, Mario, Pro | Maria, John        |
| `'M_'`   | M followed by exactly one character      | Mo, Ma                       | Max, M                 |
| `'_a%'`  | 2nd character is a                       | Maria, Karl, Jan             | John, Emma             |

> **Notes:**
> - `%` can match **nothing**, so `'M%'` also matches a name that is just `M`.
> - `_` must match **exactly one** character, so `'__r%'` needs at least 3 characters.
> - To exclude a pattern, use `NOT LIKE`:
>
> ```sql
> SELECT * FROM customers WHERE first_name NOT LIKE 'M%';
> ```
>
> - Whether `LIKE` is **case-sensitive** depends on the database settings (collation). In SQL Server the default is usually case-insensitive, so `'m%'` and `'M%'` give the same result.

---

## 7. Working with NULL

`NULL` means **"no value / unknown"**. It is not equal to anything, not even to another `NULL`, so the normal comparison operators don't work with it.

| Wrong                          | Right                          |
|--------------------------------|--------------------------------|
| `WHERE score = NULL`           | `WHERE score IS NULL`          |
| `WHERE score != NULL`          | `WHERE score IS NOT NULL`      |

**Example: Retrieve customers who have no score**

```sql
SELECT * FROM customers WHERE score IS NULL;
```

**Example: Retrieve customers who have a score**

```sql
SELECT * FROM customers WHERE score IS NOT NULL;
```

> **Important:** `score != 500` does **not** return the rows where `score` is `NULL`. If you want them as well, add:
>
> ```sql
> WHERE score != 500 OR score IS NULL
> ```

---

## 8. Summary Cheat Sheet

| Operator   | Syntax example                                  | What it does                              |
|------------|-------------------------------------------------|-------------------------------------------|
| `=`        | `WHERE score = 500`                             | Equal to                                  |
| `!=` / `<>`| `WHERE score != 500`                            | Not equal to                              |
| `>` `>=`   | `WHERE score > 500`                             | Greater than (or equal)                   |
| `<` `<=`   | `WHERE score < 500`                             | Less than (or equal)                      |
| `AND`      | `WHERE country = 'USA' AND score > 500`         | All conditions must be true               |
| `OR`       | `WHERE country = 'USA' OR score > 500`          | At least one condition must be true       |
| `NOT`      | `WHERE NOT score < 500`                         | Reverses a condition                      |
| `BETWEEN`  | `WHERE score BETWEEN 100 AND 500`               | Within a range (inclusive)                |
| `IN`       | `WHERE country IN ('Germany', 'USA')`           | Value exists in a list                    |
| `NOT IN`   | `WHERE country NOT IN ('Germany', 'USA')`       | Value doesn't exist in a list             |
| `LIKE`     | `WHERE first_name LIKE 'M%'`                    | Matches a text pattern                    |
| `IS NULL`  | `WHERE score IS NULL`                           | Value is empty                            |

**Quick tips:**

1. Use parentheses when mixing `AND` and `OR`.
2. Use `IN` instead of many `OR` conditions on the same column.
3. `BETWEEN` includes both boundaries, lower value first.
4. Use `IS NULL` / `IS NOT NULL`, never `= NULL`.
