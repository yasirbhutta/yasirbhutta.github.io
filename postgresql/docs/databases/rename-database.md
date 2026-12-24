---
layout: page
title: "How to Rename a Database in PostgreSQL"
description: "Rename a PostgreSQL database with ALTER DATABASE, check the required privileges, and verify the new name safely."
keywords: rename PostgreSQL database, ALTER DATABASE RENAME, PostgreSQL database rename tutorial, rename database pgAdmin
---

## Rename a Database in PostgreSQL

Use `ALTER DATABASE ... RENAME TO` to change a database name. Before renaming, connect to a different database and make sure the target database has no other active connections.

## Requirements

- The role must own the database or be a superuser. A non-superuser owner also needs the `CREATEDB` privilege. [1]
- You cannot rename the database to which your current session is connected.
- Other active sessions can prevent the rename. Close or disconnect clients that use the target database.
- The new name must not already exist.

## Example: Rename `college` to `university`

Connect to another database on the same server, such as `postgres`, and run:

```sql
ALTER DATABASE college
RENAME TO university;
```

Expected result: the rename succeeds. In `psql`, PostgreSQL reports the command tag `ALTER DATABASE`.

### Understand the SQL command

1. `ALTER DATABASE` changes an existing database’s attributes.
2. `college` is the current database name.
3. `RENAME TO` begins the rename operation.
4. `university` is the new name.
5. The semicolon ends the statement.

### Modify the command

1. Rename a database named `school` to `campus`.
2. Write a query that checks whether `campus` exists.
3. Explain why the command must run from a different database connection.

## Verify the new name

```sql
SELECT datname
FROM pg_database
WHERE datname IN ('college', 'university')
ORDER BY datname;
```

After a successful rename, the result contains `university` and no longer contains `college`.

## Rename a database in pgAdmin

The exact menu labels can vary by pgAdmin version.

1. Connect to the PostgreSQL server and select a database other than the one being renamed.
2. In the browser tree, right-click the target database and open **Properties**.
3. Change the name in the General tab and save the change.
4. Refresh the database list and confirm the new name.

## Common errors

| Problem | Cause | What to check |
|---|---|---|
| The target database is currently open | The session is connected to the database being renamed. | Connect to `postgres` or another database first. |
| The database is being accessed by other users | Other sessions are connected to the target. | Ask clients to disconnect, then retry. |
| The new name is already in use | Another database already has that name. | Choose a unique name. |
| Permission denied | The role lacks the required ownership or privilege. | Ask the database owner or administrator to perform the operation. |

## Related lessons

- [Create a database](/postgresql/databases/create-database)
- [Copy a database](/postgresql/databases/copy-database)
- [Drop a database](/postgresql/databases/drop-database)

## Official references

[1] PostgreSQL Global Development Group, “ALTER DATABASE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-alterdatabase.html. Accessed: Dec. 24, 2026.
