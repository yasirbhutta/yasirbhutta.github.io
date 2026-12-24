---
layout: page
title: "How to Create a Database in PostgreSQL"
description: "Learn how to create a PostgreSQL database with SQL or pgAdmin, check the required privilege, and verify that the new database exists."
keywords: create database PostgreSQL, CREATE DATABASE command, PostgreSQL database tutorial, create database with pgAdmin, verify PostgreSQL database
---

## Create a Database in PostgreSQL

A PostgreSQL database is a named container for database objects such as schemas and tables. Creating a database does not create tables or insert records.

## Before you start

- Connect to the PostgreSQL server using a role that is a superuser or has the `CREATEDB` privilege. [1]
- Run `CREATE DATABASE` as a standalone command. PostgreSQL does not allow it inside a transaction block. [1]
- Choose a name that is not already used on the server.

## Syntax

```sql
CREATE DATABASE database_name;
```

## Example: Create a university database

This command asks PostgreSQL to create a new database named `university`.

```sql
CREATE DATABASE university;
```

Expected result: the database is created. In `psql`, PostgreSQL reports the command tag `CREATE DATABASE`. Other clients show success in their own message area.

### Understand the SQL command

1. `CREATE` tells PostgreSQL to create a database object.
2. `DATABASE` identifies the kind of object.
3. `university` is the new database name. Database names must be unique in the server.
4. The semicolon ends the SQL statement.

The command creates the database on the connected server. It does not automatically switch the current connection to the new database.

### Modify the command

1. Change the name to `campus` and create that database.
2. Try a name that already exists and note the message from your client.
3. Create one database through pgAdmin and compare the result with running the SQL command.

## Create a database in pgAdmin

The exact labels can vary slightly by pgAdmin version.

1. Connect to the PostgreSQL server.
2. In the browser tree, right-click **Databases** and choose **Create > Database**.
3. Enter a database name, such as `university`.
4. Select the owner if required, then save.
5. Refresh the database list and confirm the new entry.

## Verify that the database exists

Use this query in a connection to the same PostgreSQL server:

```sql
SELECT datname
FROM pg_database
WHERE datname = 'university';
```

Expected result:

| datname |
|---|
| university |

`pg_database` is a system catalog that includes one row for each database in the server. The `WHERE` condition selects the database just created. [2]

## Common mistakes

| Mistake | Why it fails | Correction |
|---|---|---|
| `CREATE university;` | The statement is missing the `DATABASE` keyword. | Use `CREATE DATABASE university;`. |
| Reusing an existing database name | Database names must be unique on the server. | Choose a different name or verify the existing database first. |
| Running the command inside a transaction block | PostgreSQL does not allow this command in a transaction block. | Execute it as a standalone statement. |
| Expecting tables to appear automatically | Database creation creates the database, not its application tables. | Connect to it and create the required schema and tables separately. |

## Practice

1. Create databases named `school` and `library` using SQL.
2. Create a database named `college` with pgAdmin.
3. Use the verification query to check each database. Modify the `WHERE` value between runs.

## Related lessons

- [Database concepts and management lessons](/postgresql/databases)
- [Copy a database](/postgresql/databases/copy-database)
- [Rename a database](/postgresql/databases/rename-database)
- [Drop a database](/postgresql/databases/drop-database)

## Official references

[1] PostgreSQL Global Development Group, “CREATE DATABASE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-createdatabase.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “pg_database,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/catalog-pg-database.html. Accessed: Dec. 24, 2026.
