---
layout: page
title: "Introduction to Databases and PostgreSQL"
description: "Learn the difference between data and information, understand basic database terms, and run a first query to identify your PostgreSQL server."
keywords: introduction to databases, PostgreSQL for beginners, data and information, database concepts, DBMS, RDBMS, PostgreSQL version query
---

# Introduction to Databases and PostgreSQL

This lesson introduces common database terms and shows how to check which PostgreSQL server is connected to your query tool.

## Learning objectives

After this lesson, you should be able to:

- Explain the difference between data and information.
- Describe why organizations use databases.
- Distinguish a database, a DBMS, an RDBMS, and PostgreSQL.
- Run a query that reports the connected PostgreSQL server version.

## Data and information

**Data** is a set of recorded facts, such as names, dates, or marks. **Information** is data organized or interpreted to answer a question.

| Data | Information |
|---|---|
| 85, 78, 92 | The average mark for these three scores is 85. |

The numbers are data. The calculated average gives them a specific meaning for a reader.

## Why organizations use databases

A university may need to manage student, course, enrollment, fee, and examination records. A database gives applications an organized way to store and retrieve those records. A database management system (DBMS) provides the software used to create and work with databases.

| Term | Meaning |
|---|---|
| Database | An organized collection of data. |
| DBMS | Software used to define, access, and manage databases. |
| RDBMS | A DBMS based on the relational model, commonly using tables and relationships. |
| PostgreSQL | An open-source relational DBMS that supports SQL. |
| pgAdmin | A graphical application for working with PostgreSQL servers. |
| `psql` | PostgreSQL’s interactive command-line client. |

Continue with [What Is a Database?](/postgresql/databases/what-db), [What Is a DBMS?](/postgresql/databases/dbms), and [What Is an RDBMS?](/postgresql/databases/rdbms) for detailed explanations.

## Example: Check the PostgreSQL server version

The `version()` function returns a text description of the PostgreSQL server connected to the current session. It is useful when checking a development environment or reporting which server a query tool reached. The returned text depends on the server installation. [1]

```sql
SELECT version();
```

Expected result: one row containing a text description of the server version. The exact text varies by installation.

### Understand the SQL query

1. `SELECT` asks PostgreSQL to return a result.
2. `version()` calls a built-in information function. The parentheses call the function.
3. The semicolon ends the SQL statement.

The query runs on the server selected by the current connection. It does not create or change a database.

### Modify the query

1. Run the query in pgAdmin’s Query Tool or in a connected `psql` session. Record the version shown by your server.
2. Change the query to call `current_database()` and identify the database used by your current session.
3. Display both values in one query with clear column aliases.

## Summary

- Data consists of recorded facts; information is data organized to answer a question.
- A database stores organized data, while a DBMS is the software used to manage it.
- PostgreSQL is an RDBMS; pgAdmin and `psql` are client tools for connecting to PostgreSQL.
- `version()` reports information about the connected server.

## Related articles

- [Database concepts and management lessons](/postgresql/databases)
- [What Is a Database?](/postgresql/databases/what-db)
- [What Is a DBMS?](/postgresql/databases/dbms)
- [What Is an RDBMS?](/postgresql/databases/rdbms)
- [Introduction to the DVD Rental sample database](/postgresql/dvdrental/dvdrental)

## Official references

[1] PostgreSQL Global Development Group, “System Information Functions and Operators,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/functions-info.html. Accessed: Dec. 24, 2026.
