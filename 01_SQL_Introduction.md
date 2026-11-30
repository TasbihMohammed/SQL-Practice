# 01 - Intro to SQL
---

## Table of Contents

1. [Why Do We Need a Database?](#1-why-do-we-need-a-database)
2. [What Is SQL?](#2-what-is-sql)
3. [DBMS & SQL Server](#3-dbms--sql-server)
4. [Types of Databases](#4-types-of-databases)
5. [Database Structure](#5-database-structure)
6. [Inside a Table](#6-inside-a-table)
7. [Data Types](#7-data-types)
8. [How Tables Are Stored](#8-how-tables-are-stored)
9. [Types of SQL Commands](#9-types-of-sql-commands)
10. [Why Learn SQL?](#10-why-learn-sql)
11. [Quick Summary](#11-quick-summary)

---

## 1. Why Do We Need a Database?

**The problem:** In many companies, data is scattered across lots of files (Excel, TXT, notebooks...), and each person keeps their own copy.

- Data is spread across many places.
- A simple question like **"What is the total spending?"** means digging through many files.
- With **30M rows** of data, Excel simply can't handle it.

**The solution:** Put all the data (Customers, Products, Sales, ...) into one **Database**:

- One central place for the data.
- Handles huge tables (Big Tables).
- Secure.
- We ask it questions using **SQL**.

---

## 2. What Is SQL?

**SQL = Structured Query Language**

It is the language we use to talk to a database: we send a question (a *query*) and the database sends back the result.

> Example: "Total spending?" → written as a SQL query → the database returns the answer in seconds, even with 30M rows.

---

## 3. DBMS & SQL Server

**The pieces:**

| Part | Role |
|---|---|
| **Server** | A machine (often in the cloud) running **24/7** that hosts the database. |
| **Database** | Where the data (tables) is stored. |
| **DBMS** (Database Management System) | The middleman: it receives SQL from users and talks to the database. |

**Who sends SQL to the DBMS?**

- People (users) directly.
- Applications (Apps).
- BI tools like **Power BI**.

```
Users / Apps / Power BI  --SQL-->  DBMS  <---->  Database  (inside a Server running 24/7)
```

**Key idea:** Users do **not** talk to the database directly. Everything goes through the DBMS.

---

## 4. Types of Databases

| Type | Examples |
|---|---|
| **Relational** (related tables) | Microsoft SQL Server, MySQL, PostgreSQL |
| **Key-Value** | Redis, Amazon DynamoDB |
| **Column-Based** | Apache Cassandra, Amazon Redshift |
| **Document** | MongoDB |
| **Graph** | Neo4j |

> This course focuses on **Relational databases**, which are the ones that use SQL (the course uses **Microsoft SQL Server**).

---

## 5. Database Structure

From the biggest level to the smallest:

```
Server
 └── Database      (e.g., Sales, HR)
      └── Schema   (e.g., Orders, Customers)
           └── Table   (e.g., Items, Purchase)
```

- A **Server** can hold multiple **Databases** (e.g., Sales and HR).
- A **Database** can hold multiple **Schemas** (they group and organize tables, e.g., Orders and Customers).
- A **Schema** holds **Tables**.

---

## 6. Inside a Table

Example from the video:

| Id | Name | Score | Birthdate |
|---|---|---|---|
| 1 | Maria | 350 | 1988-01-15 |
| 2 | John | 900 | 2000-02-10 |
| 3 | Peter | 0 | 1990-03-20 |

| Term | Meaning |
|---|---|
| **Table** | The whole grid |
| **Column** | A vertical field (Id, Name, Score, Birthdate) |
| **Row** | One record (e.g., all of John's data) |
| **Value / Cell** | A single piece of data (e.g., John's Score = 900) |
| **Primary Key** 🔑 | A column (here `Id`) that uniquely identifies each row. No two rows share the same value. |

---

## 7. Data Types

Every column must have a **data type**:

| Category | Type | Examples |
|---|---|---|
| **Numeric** | `INT` | `1`, `2`, `30` |
| | `DECIMAL` | `3.14`, `100.50` |
| **Text / String** | `CHAR` | `'Maria'`, `'E5A6'` |
| | `VARCHAR` | `'Maria'`, `'E5A6'` |
| **Date & Time** | `DATE` | `'2025-10-30'` |
| | `TIME` | `'09:30:00'` |

> Note: Text and dates are written inside single quotes `' '`; numbers are not.

---

## 8. How Tables Are Stored

- A database is really just **database files** stored on the server's **disk**.
- The DBMS reads those files and presents them to us as a **table** (columns, rows, cells).
- So the table we see is an organized view of the data inside the files.

```
Disk  →  Database Files  ⇄  Table (Columns / Rows / Cell)
```

---

## 9. Types of SQL Commands

| Type | Full Name | What It Does | Commands |
|---|---|---|---|
| **DDL** | Data Definition Language | Defines and changes the **structure** of the database and tables | `CREATE` · `ALTER` · `DROP` |
| **DML** | Data Manipulation Language | Changes the **data** inside tables | `INSERT` · `UPDATE` · `DELETE` |
| **DQL** | Data Query Language | Reads / queries the data | `SELECT` |

**Easy way to remember:**

- **DDL** = build or modify the **table** (the structure).
- **DML** = add, edit, or remove **rows** (the data). Apps use this a lot (e.g., when someone places an order → `INSERT`).
- **DQL** = ask a question and get a result (`SELECT`). This is what analysts use the most.

---

## 10. Why Learn SQL?

1. **Talk to Data:** Communicate directly with a company's data from many sources.
2. **High Demand:** Needed in many roles: Software Developer, Data Analyst, Data Engineer, Data Scientist.
3. **Industry Standard:** Used across many tools: Power BI, Tableau, Kafka, Spark, Azure Synapse.

---

## 11. Quick Summary

- A **database** is a central, secure place to store large amounts of data, and **SQL** is the language we use to talk to it.
- We interact with the database through a **DBMS** running on a **server**.
- **Relational** databases (SQL Server, MySQL, PostgreSQL) are the ones that use SQL.
- Structure: **Server → Database → Schema → Table**.
- A table has **columns** and **rows**, and each table has a **Primary Key**.
- Main data types: `INT`, `DECIMAL`, `CHAR`, `VARCHAR`, `DATE`, `TIME`.
- SQL command types: **DDL** (`CREATE`/`ALTER`/`DROP`) · **DML** (`INSERT`/`UPDATE`/`DELETE`) · **DQL** (`SELECT`).

### Quick Review Questions

1. What is the difference between a database and a DBMS?
2. Put in order: Table, Server, Schema, Database.
3. What is the difference between `INSERT` and `CREATE`?
4. What is the purpose of a Primary Key?

### Answers

1. **Database vs. DBMS:** A database is where the data is stored (the tables, saved as files on disk). A DBMS is the software that manages the database: it receives SQL from users, apps, and tools like Power BI, talks to the database, and returns the results.

2. **Order (biggest to smallest):** Server → Database → Schema → Table

3. **`INSERT` vs. `CREATE`:** `CREATE` (DDL) builds a new structure, such as a table or database. `INSERT` (DML) adds new rows of data into a table that already exists.

4. **Primary Key:** It uniquely identifies each row in a table (no duplicates, no empty values), so every record can be found and referenced without confusion.
