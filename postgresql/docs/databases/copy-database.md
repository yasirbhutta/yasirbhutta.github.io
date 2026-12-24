---
layout: page
title: "How to Copy a PostgreSQL Database"
description: "Learn when PostgreSQL template cloning is suitable, the connection and privilege requirements, and how to verify the copied database."
keywords: copy PostgreSQL database, clone PostgreSQL database, CREATE DATABASE TEMPLATE, PostgreSQL template database, database copy tutorial
---

## Copy a PostgreSQL Database with a Template

PostgreSQL can make a copy of a database on the same server by using the source database as a template. This is useful for creating a practice copy when the source is not in use. [1] It is not a general backup or cross-server migration method. For backups and transfers, use PostgreSQL’s dump and restore tools. [2], [3]

## Requirements and limitations

- The source and new databases must be on the same PostgreSQL server.
- No other session can be connected to the source database while PostgreSQL copies it. [1]
- The role must have the `CREATEDB` privilege or be a superuser. If the source is not marked as a template, the role must also own the source database; if it is marked as a template, any role with `CREATEDB` can clone it. [1]
- `CREATE DATABASE` must run outside a transaction block.
- The new database name must not already exist.

Close application and tool connections to the source database before copying. Avoid terminating other users’ sessions unless you are the authorized administrator and have confirmed the impact; session termination can interrupt work.

## Example: Clone the school database

Connect to another database on the same server, such as `postgres`, then run:

```sql
CREATE DATABASE school_copy
WITH TEMPLATE school;
```

Expected result: PostgreSQL creates `school_copy` with the database objects and data copied from `school`. In `psql`, the command tag is `CREATE DATABASE`.

### Understand the SQL command

1. `CREATE DATABASE school_copy` names the new database.
2. `WITH TEMPLATE school` tells PostgreSQL to use `school` as the source.
3. If `OWNER` is omitted, the role issuing the command owns the new database.
4. PostgreSQL needs exclusive access to the source during the copy operation.

Template cloning copies a database within one server. It does not create an independent backup file.

### Modify the command

1. Copy a practice database named `campus` to `campus_test`.
2. Before copying, check that no client is connected to the source database.
3. Try to plan a copy when another session is connected. Explain why closing that session is needed before retrying.

## Verify the copy

After the command succeeds, verify that the destination exists:

```sql
SELECT datname
FROM pg_database
WHERE datname IN ('school', 'school_copy')
ORDER BY datname;
```

Expected result:

| datname |
|---|
| school |
| school_copy |

## When to use backup and restore

Use `pg_dump` and a restore tool such as `pg_restore` when you need a backup file, need to move data between servers, or cannot make a template copy because the source is in use. Follow the official tool documentation and protect backup files because they may contain sensitive data. [2], [3]

## Related lessons

- [Create a database](/postgresql/databases/create-database)
- [Rename a database](/postgresql/databases/rename-database)
- [Drop a database](/postgresql/databases/drop-database)

## Official references

[1] PostgreSQL Global Development Group, “Template Databases,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/manage-ag-templatedbs.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “pg_dump,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/app-pgdump.html. Accessed: Dec. 24, 2026.

[3] PostgreSQL Global Development Group, “pg_restore,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/app-pgrestore.html. Accessed: Dec. 24, 2026.


