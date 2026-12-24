---
layout: page
title: "Using pgAdmin and psql: PostgreSQL Tools for Beginners"
description: "Learn the difference between pgAdmin and psql, open pgAdmin’s Query Tool, connect with psql, and run a simple PostgreSQL query."
keywords: pgAdmin tutorial, psql tutorial, PostgreSQL tools, pgAdmin Query Tool, PostgreSQL command line, connect to PostgreSQL, PostgreSQL client tools, run SQL in pgAdmin
---

# Using pgAdmin and psql

PostgreSQL is the database server. **pgAdmin** and **psql** are client tools that connect to a server and let users work with databases.

- **pgAdmin** is a graphical administration and development tool for PostgreSQL.
- **psql** is PostgreSQL’s interactive command-line client.

Both tools can send SQL to a connected PostgreSQL server. The available actions depend on the account’s privileges.

## What you can do in pgAdmin

pgAdmin provides a graphical interface for tasks such as connecting to a server, browsing database objects, running SQL in the Query Tool, and viewing query results. The Query Tool executes SQL and displays result sets and messages. [1]

Common areas include:

- **Object Explorer:** Browse registered servers and their database objects.
- **Query Tool:** Write and execute SQL statements.
- **Data Output:** View rows returned by a query.
- **Messages:** Review execution status and errors.

The exact interface can vary between pgAdmin versions and layouts.

### Example: Understand the Concept — Run a Query in the Query Tool

After connecting to a database in pgAdmin, you can use the Query Tool to ask PostgreSQL for information about the connected server.

```sql
SELECT version();
```

Expected result: one row containing text that describes the connected PostgreSQL server version. The exact text depends on the server. [2]

### Understand the SQL Query: Line-by-Line Explanation

1. `SELECT` asks PostgreSQL to return a result.
2. `version()` returns a text description of the server version.
3. The semicolon ends the SQL statement.
4. In pgAdmin, the result appears in the Query Tool’s output area. The exact label and layout may vary by version.

### Modify the SQL Query: Practice Exercise

1. Run the query and record the version string from your own server.
2. Use the official documentation to find `current_database()` and query the database name.
3. Return the database name and server version together with descriptive column aliases.

## Connect with psql

`psql` connects to a PostgreSQL server and opens an interactive prompt. The role and database in the command must exist, and your connection settings must allow access.

### Example: Understand the Concept — Start a psql Session

This command asks `psql` to connect as the PostgreSQL role `postgres` to the database also named `postgres`. Replace these names with the role and database configured for your installation.

```bash
psql -U postgres -d postgres
```

Expected result: if the server is reachable and authentication succeeds, `psql` opens an interactive session. The prompt and connection messages depend on your installation. [3]

### Understand the Command: Option-by-Option Explanation

1. `psql` starts the PostgreSQL command-line client.
2. `-U postgres` selects the database role named `postgres` for the connection.
3. `-d postgres` selects the database named `postgres`.
4. If authentication requires a password, `psql` may prompt for it according to the server and client configuration. Do not put a password directly in a shared command or script.

### Modify the Command: Practice Exercise

1. Change the role and database names to match a practice database you are allowed to access.
2. Try connecting with a role that does not have access and note the connection error. Do not use a production database for this exercise.
3. Find the `-h` option in the `psql` documentation and add a host name for a PostgreSQL server you are authorized to use.

## pgAdmin and psql compared

| pgAdmin | psql |
|---|---|
| Graphical interface | Command-line interface |
| Includes an object browser and Query Tool | Runs in a terminal or command prompt |
| Useful for visual browsing and interactive query work | Useful for terminal workflows and scripts |
| Requires a connection to a PostgreSQL server for database work | Requires connection details and a reachable PostgreSQL server |

Neither tool is the PostgreSQL server itself. Both are clients that communicate with it.

## Other PostgreSQL tools

| Tool | Common purpose |
|---|---|
| `pg_dump` | Export one database to a SQL script or archive |
| `pg_restore` | Restore a `pg_dump` archive |
| `createdb` | Create a database from the command line |
| `dropdb` | Remove a database from the command line |

Use `dropdb` only when you intend to remove a database and have confirmed that you are connected to the correct environment.

## Practice activity

1. Open pgAdmin and connect to a practice PostgreSQL server.
2. Open the Query Tool for a database you are permitted to use.
3. Run the `SELECT version();` example above and inspect its result.
4. If `psql` is installed, connect to the same practice server with the correct role and database.
5. Compare how each client displays query results.

## Summary

- PostgreSQL is the server; pgAdmin and psql are client tools.
- pgAdmin provides a graphical interface and Query Tool.
- `psql` is an interactive command-line client.
- The role, database, server, and permissions must be correct for a connection to work.

## Related articles

- [Introduction to PostgreSQL](/postgresql/basics/intro-postgresql)
- [Common Database Tasks in PostgreSQL](/postgresql/basics/common-tasks)
- [PostgreSQL Features and Advantages](/postgresql/basics/postgresql-features)
- [Getting Started with psql](/postgresql/psql)

## Official references

[1] pgAdmin Development Team, “Query Tool,” *pgAdmin 4 Documentation*. [Online]. Available: https://www.pgadmin.org/docs/pgadmin4/latest/query_tool.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “System Information Functions and Operators,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/functions-info.html. Accessed: Dec. 24, 2026.

[3] PostgreSQL Global Development Group, “psql,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/app-psql.html. Accessed: Dec. 24, 2026.
