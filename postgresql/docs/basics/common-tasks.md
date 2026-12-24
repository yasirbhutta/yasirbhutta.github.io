---
layout: page
title: "Common PostgreSQL Tasks: Create, Query, Update, and Delete"
description: "Learn common PostgreSQL tasks in order: create a database and table, insert and query rows, then update and delete selected data."
keywords: common PostgreSQL tasks, CREATE DATABASE, CREATE TABLE, INSERT INTO, SELECT query, UPDATE PostgreSQL, DELETE PostgreSQL, SQL CRUD examples, PostgreSQL tutorial for beginners
---

PostgreSQL tasks are performed with SQL statements in a connected database. This lesson follows a simple workflow: create a database, create a table, add and read rows, then change or remove selected rows.

Use a practice server and database for these exercises. The `students` table is sample data; do not run practice changes against important or production data.

## 1. Create a database

`CREATE DATABASE` creates a database on the PostgreSQL server. You need permission to create databases, and the statement cannot run inside a transaction block. [1]

### 1.1 Create the practice database

Choose a name that is not already in use on your server:

```sql
CREATE DATABASE university;
```

A success message from the client confirms that the database was created. Connect to `university` in your SQL client before creating the table in the next section. In `psql`, you can connect with `\connect university`.

## 2. Create a table and add sample rows

A table stores rows under named columns. Each column has a data type, and constraints enforce rules such as requiring a value or preventing duplicate identifiers. [2] `INSERT` adds rows to a table. [3]

### 2.1 Define the `students` table

Run this statement after connecting to `university`:

```sql
CREATE TABLE students (
    student_id integer PRIMARY KEY,
    student_name text NOT NULL,
    age integer CHECK (age >= 0)
);
```

The primary key uniquely identifies each student and cannot be `NULL`. The `NOT NULL` constraint requires a name, and the `CHECK` constraint rejects negative ages. [7]

### 2.2 Insert two rows

```sql
INSERT INTO students (student_id, student_name, age)
VALUES
    (101, 'Ali', 20),
    (102, 'Sara', 19);
```

The column list makes the destination of each value explicit. Text values use single quotes. Run this once in a new practice database; running it again will fail because the primary key values already exist.

## 3. Retrieve and verify data

`SELECT` retrieves rows and columns. Use `WHERE` to filter rows and `ORDER BY` when you need a predictable display order. [4]

### 3.1 Display the sample rows

```sql
SELECT student_id, student_name, age
FROM students
ORDER BY student_id;
```

Expected result:

| student_id | student_name | age |
|---:|---|---:|
| 101 | Ali | 20 |
| 102 | Sara | 19 |

The query names the columns to return, reads from `students`, and sorts by ID in ascending order.

## 4. Update a selected row

`UPDATE` changes existing rows. Its `WHERE` clause selects which rows to change; without that clause, every row in the table is updated. [5]

### 4.1 Change and check one student's age

This example assumes the sample rows from section 2 are present:

```sql
UPDATE students
SET age = 21
WHERE student_id = 101
RETURNING student_id, student_name, age;
```

`RETURNING` displays the row changed by the statement, so you can verify the result immediately:

| student_id | student_name | age |
|---:|---|---:|
| 101 | Ali | 21 |

The condition targets only student 101. Before running an update on real data, use a `SELECT` with the same condition to inspect which rows it will affect.

## 5. Delete a selected row

`DELETE` removes rows from a table. Without a `WHERE` clause, it removes every row. [6]

### 5.1 Remove one student and verify the remaining count

This example assumes student 102 still exists:

```sql
DELETE FROM students
WHERE student_id = 102
RETURNING student_id, student_name, age;
```

The returned row confirms which student was removed. Check the remaining count with:

```sql
SELECT count(*) AS remaining_students
FROM students;
```

The count is `1` if the table started with only the two sample rows and no other changes were made. As with `UPDATE`, inspect the matching rows with `SELECT` before deleting data.

## 6. Other common PostgreSQL commands

| Task | Command |
|---|---|
| Create a database | `CREATE DATABASE` |
| Remove a database | `DROP DATABASE` |
| Create a table | `CREATE TABLE` |
| Add rows | `INSERT INTO` |
| Retrieve rows | `SELECT` |
| Change rows | `UPDATE` |
| Remove rows | `DELETE` |
| Change a table definition | `ALTER TABLE` |
| Create a view | `CREATE VIEW` |
| Create an index | `CREATE INDEX` |

Commands such as `DROP DATABASE` and `DELETE` can remove data. Confirm the connected database and target before running them.

## 7. Summary

- Create a database with `CREATE DATABASE`, then connect to it before creating tables.
- Define table columns, data types, and constraints with `CREATE TABLE`.
- Add rows with `INSERT` and retrieve them with `SELECT`.
- Use a carefully checked `WHERE` clause to target rows with `UPDATE` and `DELETE`.
- Use `RETURNING` to inspect rows affected by an `INSERT`, `UPDATE`, or `DELETE` statement.

## 8. Practice questions

1. Which command creates a database, and when can it not run?
2. What does the `PRIMARY KEY` constraint guarantee for `student_id`?
3. What does the `CHECK (age >= 0)` constraint prevent?
4. What happens if an `UPDATE` or `DELETE` statement has no `WHERE` clause?
5. How can `RETURNING` help you verify an update or delete?

## 9. Related articles

- [Introduction to PostgreSQL](/postgresql/basics/intro-postgresql)
- [PostgreSQL Features and Advantages](/postgresql/basics/postgresql-features)
- [Using pgAdmin and psql](/postgresql/basics/pgadmin-tools)
- [Create a Database in PostgreSQL](/postgresql/databases/create-database)

## 10. Official references

[1] PostgreSQL Global Development Group, “CREATE DATABASE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-createdatabase.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “CREATE TABLE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-createtable.html. Accessed: Dec. 24, 2026.

[3] PostgreSQL Global Development Group, “INSERT,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-insert.html. Accessed: Dec. 24, 2026.

[4] PostgreSQL Global Development Group, “SELECT,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-select.html. Accessed: Dec. 24, 2026.

[5] PostgreSQL Global Development Group, “UPDATE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-update.html. Accessed: Dec. 24, 2026.

[6] PostgreSQL Global Development Group, “DELETE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-delete.html. Accessed: Dec. 24, 2026.

[7] PostgreSQL Global Development Group, “Constraints,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/ddl-constraints.html. Accessed: Dec. 24, 2026.
