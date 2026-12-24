---
layout: page
title: "Introduction to PostgreSQL: What It Is and How to Start"
description: "Learn what PostgreSQL is, what open source means, and how SQL is used with PostgreSQL. Try beginner-friendly queries and find related lessons."
keywords: introduction to PostgreSQL, PostgreSQL for beginners, what is PostgreSQL, PostgreSQL RDBMS, PostgreSQL SQL, PostgreSQL version query, PostgreSQL license, PostgreSQL tutorial, pgAdmin, psql
---

# Introduction to PostgreSQL

PostgreSQL is an open-source database management system. It stores and manages data, and it supports SQL for defining, retrieving, and changing data. PostgreSQL is commonly described as a relational database management system (RDBMS); the official documentation also describes it as an object-relational DBMS. [1]

## What does open source mean?

Open-source software is released under a license that explains how people may use, study, modify, and distribute it. PostgreSQL is released under the PostgreSQL License, which permits these activities under its stated terms. [2]

## What is SQL?

**SQL** stands for **Structured Query Language**. It is used to work with relational databases. With SQL, you can:

- Create databases and tables.
- Insert, retrieve, update, and delete records.
- Define constraints and relationships.
- Manage permissions.

PostgreSQL implements SQL and also provides PostgreSQL-specific features. Use the PostgreSQL documentation when checking exact syntax and behavior.

## First PostgreSQL queries

You can run SQL after connecting to a PostgreSQL server, for example through pgAdmin’s Query Tool or the `psql` command-line client.

### Example: Check the Server Version

The PostgreSQL `version()` function returns text describing the server version. This query helps you identify the PostgreSQL server your client is connected to. [3]

```sql
SELECT version();
```

Expected result: one row containing a text description of the connected server’s version. The exact text depends on the server.

### Understand the SQL Query: Line-by-Line Explanation

1. `SELECT` asks PostgreSQL to return a result.
2. `version()` calls a PostgreSQL system information function. Its result is text.
3. The semicolon ends the SQL statement.

### Modify the SQL Query: Practice Exercise

1. Run the query using your PostgreSQL connection and write down the version string it returns.
2. Find the `current_database()` function in the PostgreSQL documentation and write a query that shows the connected database name.
3. Return both the database name and server version in one query. Give each result a clear column alias.

### Example: Return a Text Value

A `SELECT` statement can return an expression even when no table is named. Here, PostgreSQL returns a text value. This is a small way to confirm that a query can run and produce a result. [4]

```sql
SELECT 'Hello, PostgreSQL!';
```

Expected result:

| ?column? |
|---|
| Hello, PostgreSQL! |

### Understand the SQL Query: Line-by-Line Explanation

1. `SELECT` begins a query that returns a result.
2. `'Hello, PostgreSQL!'` is a text literal. Single quotes mark a string value in SQL.
3. PostgreSQL gives the result column a default name, `?column?`, because the query does not assign an alias.
4. The semicolon ends the statement.

### Modify the SQL Query: Practice Exercise

1. Change the message so it greets PostgreSQL beginners. Predict the returned text.
2. Add an alias such as `message` to the output column and note how the result heading changes.
3. Write a query that returns two text values with separate, descriptive column aliases.

## Where PostgreSQL is used

PostgreSQL can support many kinds of applications, including:

- Web and mobile applications.
- University and student management systems.
- Banking and financial software.
- E-commerce and business systems.
- Data analysis and reporting tools.
- Geographic information systems, often with the PostGIS extension.

Whether PostgreSQL is suitable depends on the project’s requirements and how the system is designed and operated.

## Summary

- PostgreSQL is an open-source object-relational database management system.
- It stores and manages data and supports SQL.
- The PostgreSQL License allows use, modification, and distribution under its terms.
- `SELECT` can return data from tables or evaluate expressions.
- `version()` returns information about the connected PostgreSQL server.

## Practice questions

1. What is PostgreSQL?
2. What does open source mean, and where can you read PostgreSQL’s license terms?
3. What does SQL stand for?
4. What does `SELECT version();` return?
5. Give two examples of applications that could use PostgreSQL.

## Related articles

- [What Is a Database?](/postgresql/databases/what-db)
- [Database Management Systems](/postgresql/databases/dbms)
- [Relational Database Management Systems](/postgresql/databases/rdbms)
- [PostgreSQL Features](/postgresql/basics/postgresql-features)
- [Getting Started with psql](/postgresql/psql)

## Official references

[1] PostgreSQL Global Development Group, “What Is PostgreSQL?,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/intro-whatis.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “License.” [Online]. Available: https://www.postgresql.org/about/licence/. Accessed: Dec. 24, 2026.

[3] PostgreSQL Global Development Group, “System Information Functions and Operators,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/functions-info.html. Accessed: Dec. 24, 2026.

[4] PostgreSQL Global Development Group, “SELECT,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-select.html. Accessed: Dec. 24, 2026.
