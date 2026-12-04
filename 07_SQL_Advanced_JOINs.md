# SQL JOINs – Advanced

> Advanced JOINs (`LEFT ANTI`, `RIGHT ANTI`, `FULL ANTI`, `CROSS`).
> Database used: `MyDatabase` (tables: `customers`, `orders`).
> Syntax follows **SQL Server** (T-SQL).
> Prerequisite: [SQL JOINs – Basics](SQL_JOINs_Basics.md).

---

## Table of Contents

1. [What is an Anti JOIN?](#1-what-is-an-anti-join)
2. [LEFT ANTI JOIN](#2-left-anti-join)
3. [RIGHT ANTI JOIN](#3-right-anti-join)
4. [FULL ANTI JOIN](#4-full-anti-join)
5. [Getting INNER JOIN Results Without INNER JOIN](#5-getting-inner-join-results-without-inner-join)
6. [CROSS JOIN](#6-cross-join)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)

---

## 1. What is an Anti JOIN?

An **Anti JOIN** returns the rows that have **no match** in the other table. It's the opposite of an `INNER JOIN`.

> **Note:** SQL has **no `ANTI JOIN` keyword**. We build it ourselves by combining a normal join (`LEFT`, `RIGHT`, or `FULL`) with a `WHERE ... IS NULL` filter.

**The pattern:**

```text
1. JOIN the two tables  (LEFT / RIGHT / FULL)
2. Rows with no match get NULL in the other table's columns
3. WHERE <key column of the other table> IS NULL  -> keeps only the unmatched rows
```

**Use case:** *Check Existence (Filtering)*. For example, "which customers have never placed an order?"

| Type | Returns | Join + filter used |
|------|---------|--------------------|
| **LEFT ANTI JOIN**  | Rows from the **left** with no match in the right | `LEFT JOIN` + `WHERE right_key IS NULL` |
| **RIGHT ANTI JOIN** | Rows from the **right** with no match in the left | `RIGHT JOIN` + `WHERE left_key IS NULL` |
| **FULL ANTI JOIN**  | Rows with no match on **either** side | `FULL JOIN` + `WHERE left_key IS NULL OR right_key IS NULL` |

---

## 2. LEFT ANTI JOIN

Returns the rows from the **left** table that have **no match** in the right table.

- Table B (right) is only a **lookup / filter**. It's not there to give us data, just to check existence.
- **The order of the tables is important.**

**Example: Retrieve customers who have not placed any orders**

```sql
SELECT *
FROM customers AS c
LEFT JOIN orders AS o
    ON c.id = o.customer_id
WHERE o.customer_id IS NULL;
```

**How it works:**

1. `LEFT JOIN` keeps **all** customers. Those with no orders get `NULL` in the `orders` columns.
2. `WHERE o.customer_id IS NULL` keeps only those customers.

> **Notes:**
> - The `orders` columns in the result will all be `NULL`, because by definition there was no match. That's why anti joins usually select only the columns of the main table (e.g. `c.*`).
> - Check `IS NULL` on the **key column** of the right table (the one used in `ON`), preferably one that can never be `NULL` for real matches.

---

## 3. RIGHT ANTI JOIN

Returns the rows from the **right** table that have **no match** in the left table.

- Table A (left) is only a **lookup / filter**, not for data.
- **The order of the tables is important.**

**Example: Retrieve orders that have no matching customer**

```sql
SELECT *
FROM customers AS c
RIGHT JOIN orders AS o
    ON c.id = o.customer_id
WHERE c.id IS NULL;
```

**Solving the same task using `LEFT JOIN`** (swap the tables):

```sql
SELECT *
FROM orders AS o
LEFT JOIN customers AS c
    ON o.customer_id = c.id
WHERE c.id IS NULL;
```

> **Note:** Just like in the basics, a `RIGHT` join can always be rewritten as a `LEFT` join by swapping the tables. So a **Right Anti Join** is simply a **Left Anti Join** with the tables swapped.

---

## 4. FULL ANTI JOIN

Returns **only the rows that don't match** in either table: the unmatched rows from the left **plus** the unmatched rows from the right.

- **The order of the tables doesn't matter.**

**Example: Find customers without orders AND orders without customers**

```sql
SELECT *
FROM customers AS c
FULL JOIN orders AS o
    ON c.id = o.customer_id
WHERE c.id IS NULL
   OR o.customer_id IS NULL;
```

> **Note:** We use `OR` because a row qualifies if **either** side is missing:
> - `c.id IS NULL` -> the order has no customer (comes from the right only).
> - `o.customer_id IS NULL` -> the customer has no orders (comes from the left only).

---

## 5. Getting INNER JOIN Results Without INNER JOIN

**Task:** Get all customers **who have placed orders**, along with their orders, **without using `INNER JOIN`**.

**Using `INNER JOIN` (the normal way):**

```sql
SELECT *
FROM customers AS c
INNER JOIN orders AS o
    ON c.id = o.customer_id;
```

**Using `LEFT JOIN` + `IS NOT NULL` (same result):**

```sql
SELECT *
FROM customers AS c
LEFT JOIN orders AS o
    ON c.id = o.customer_id
WHERE o.customer_id IS NOT NULL;
```

> **Note:** This is the opposite of the anti join:
> - `IS NULL` -> keeps the rows **without** a match (anti join).
> - `IS NOT NULL` -> keeps only the rows **with** a match (same as `INNER JOIN`).
>
> In real projects use the `INNER JOIN`. It's simpler and clearer. The point here is to understand how joins and `NULL` filters relate to each other.

---

## 6. CROSS JOIN

Combines **every row** from the left table with **every row** from the right table: **all possible combinations** (also called a **Cartesian join**).

- **No `ON` clause**, because there's no matching condition.
- **Total rows = rows in table A x rows in table B**

**Example: Combine every customer with every order**

```sql
SELECT *
FROM customers
CROSS JOIN orders;
```

**Quick example of the row count:**

| Table A rows | Table B rows | Result rows |
|:-----------:|:------------:|:-----------:|
| 5 | 4 | 5 x 4 = **20** |
| 3 | 10 | 3 x 10 = **30** |

> **Note:** This example doesn't make much sense for customers and orders. A real use case for `CROSS JOIN` is generating **all combinations**, for example combining **all colors** with **all products** to get every possible product-color pair.

```sql
-- Real use case (illustrative): every product in every color
SELECT p.product_name, c.color_name
FROM products AS p
CROSS JOIN colors AS c;
```

> **Warning:** On big tables `CROSS JOIN` can produce a **huge** number of rows (1,000 x 1,000 = 1,000,000). Use it only when you really need all combinations.

---

## 7. Summary Cheat Sheet

| JOIN | Returns | Filter | Order matters? |
|------|---------|--------|:--------------:|
| `LEFT ANTI JOIN`  | Left rows with **no** match in right | `LEFT JOIN` + `WHERE right_key IS NULL` | **Yes** |
| `RIGHT ANTI JOIN` | Right rows with **no** match in left | `RIGHT JOIN` + `WHERE left_key IS NULL` | **Yes** |
| `FULL ANTI JOIN`  | Rows with **no** match on either side | `FULL JOIN` + `WHERE left_key IS NULL OR right_key IS NULL` | No |
| `CROSS JOIN`      | **All combinations** of A x B | No `ON` clause | No |

**Golden rules:**

1. There's no `ANTI JOIN` keyword. Build it with a join + `WHERE ... IS NULL`.
2. In an anti join, the lookup table is only used as a **filter**, not as a source of data.
3. `IS NULL` -> rows without a match. `IS NOT NULL` -> rows with a match.
4. A `RIGHT ANTI JOIN` is a `LEFT ANTI JOIN` with the tables swapped.
5. `CROSS JOIN` has no `ON` clause and multiplies the row counts, so be careful with large tables.
