---
layout: page
title: "Common PostgreSQL Tasks: Create, Query, Update, and Delete"
description: "Practice common PostgreSQL tasks: create a database and table, insert and retrieve rows, update records safely, and delete selected data."
keywords: common PostgreSQL tasks, CREATE DATABASE, CREATE TABLE, INSERT INTO, SELECT query, UPDATE PostgreSQL, DELETE PostgreSQL, SQL CRUD examples, PostgreSQL tutorial for beginners
---

# Common Database Tasks in PostgreSQL

PostgreSQL users perform database tasks with SQL and command-line tools. This lesson introduces creating a database, defining a table, inserting and retrieving rows, updating data, and deleting a row.

Use a practice server and database for these exercises. The sample `students` table below is a teaching example. Do not run practice changes against important or production data.

## Create a database

`CREATE DATABASE` creates a database on the connected PostgreSQL server. You need permission to create databases. PostgreSQL does not allow `CREATE DATABASE` to run inside a transaction block. [1]

### Example: Understand the Concept

This statement creates a database named `university`. Use a name that is not already taken on your server.

```sql
CREATE DATABASE university;
```

Expected result: a database named `university` is available on the server. The exact success message depends on the client.

### Understand the SQL Query: Line-by-Line Explanation

1. `CREATE DATABASE` is the PostgreSQL command that requests a new database.
2. `university` is the name chosen for that database.
3. The semicolon ends the statement.
4. The command must be run while connected to another database, and it cannot be run inside an explicit transaction block.

### Modify the SQL Query: Practice Exercise

1. Choose a different name for a practice database and create it if that name is available.
2. Check the PostgreSQL documentation for identifier naming rules and choose a valid name.
3. Try running the statement again with the same name. Observe why the server reports that the database already exists.

## Create a table, insert rows, and retrieve data

A table has named columns with data types. Constraints can require values or enforce rules. `INSERT` adds rows, and `SELECT` retrieves them.

### Example: Understand the Concept

The following statements create a small student table, insert two rows, and display the stored records.

```sql
CREATE TABLE students (
    student_id integer PRIMARY KEY,
    student_name text NOT NULL,
    age integer CHECK (age >= 0)
);

INSERT INTO students (student_id, student_name, age)
VALUES
    (101, 'Ali', 20),
    (102, 'Sara', 19);

SELECT student_id, student_name, age
FROM students
ORDER BY student_id;
```

Expected result:

| student_id | student_name | age |
|---:|---|---:|
| 101 | Ali | 20 |
| 102 | Sara | 19 |

Run this example in a database where a table named `students` does not already exist.

### Understand the SQL Query: Line-by-Line Explanation

1. `CREATE TABLE students` defines a table named `students`.
2. `student_id integer PRIMARY KEY` defines an integer column that uniquely identifies each row and cannot be `NULL`.
3. `student_name text NOT NULL` defines a text column that must have a value.
4. `age integer CHECK (age >= 0)` defines an integer column and rejects values below zero.
5. `INSERT INTO students (...)` names the destination table and the columns receiving values.
6. The two parenthesized rows after `VALUES` provide the values to insert. Text values use single quotes.
7. `SELECT` names the columns to return. `FROM students` identifies the source table.
8. `ORDER BY student_id` requests ascending order by ID, making the displayed order explicit.

### Modify the SQL Query: Practice Exercise

1. Add a `department` text column to a fresh version of the table and include a department for each inserted student.
2. Add a third student with a unique ID and a nonnegative age.
3. Try inserting a duplicate ID or a negative age in a practice table. Identify which constraint rejects each value.

## Update a selected row

`UPDATE` changes values in existing rows. A `WHERE` clause limits which rows are changed. Without `WHERE`, every row in the table is updated.

### Example: Understand the Concept

Assuming the `students` table from the previous example exists, this statement changes the age for student 101 and then checks the resulting row.

```sql
UPDATE students
SET age = 21
WHERE student_id = 101;

SELECT student_id, student_name, age
FROM students
WHERE student_id = 101;
```

Expected result:

| student_id | student_name | age |
|---:|---|---:|
| 101 | Ali | 21 |

### Understand the SQL Query: Line-by-Line Explanation

1. `UPDATE students` selects the table whose rows may change.
2. `SET age = 21` assigns the new age value.
3. `WHERE student_id = 101` restricts the update to the row with that ID.
4. The following `SELECT` retrieves that row so you can check the result.

### Modify the SQL Query: Practice Exercise

1. Update Sara’s age by matching her student ID.
2. Change the query to update a student’s name and age together.
3. Before changing a row, write a `SELECT` query with the same `WHERE` condition to preview which row matches.

## Delete a selected row

`DELETE` removes rows from a table. Always inspect the condition before running a delete. Without a `WHERE` clause, the command removes every row from the table.

### Example: Understand the Concept

Assuming the sample `students` table exists, this statement removes student 102 and then counts the remaining rows.

```sql
DELETE FROM students
WHERE student_id = 102;

SELECT count(*) AS remaining_students
FROM students;
```

Expected result: one row with `remaining_students` equal to `1` if the table contained only the two sample rows and no earlier changes.

### Understand the SQL Query: Line-by-Line Explanation

1. `DELETE FROM students` identifies the table from which rows may be removed.
2. `WHERE student_id = 102` limits the deletion to the matching student.
3. `SELECT count(*)` counts the rows remaining in the table.
4. `AS remaining_students` gives the count column a descriptive name.

### Modify the SQL Query: Practice Exercise

1. Before deleting, write a `SELECT` query with the same condition and confirm which row it returns.
2. Change the ID condition to target a different student in your practice table.
3. Predict what happens if you omit `WHERE`; do not run that version on a database containing data you need.

## Common PostgreSQL commands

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

These commands have different effects. Read each command’s documentation and confirm the target database before using commands that remove or change data.

## Summary

- `CREATE DATABASE` creates a database and cannot run inside a transaction block.
- `CREATE TABLE` defines columns, data types, and constraints.
- `INSERT` adds rows and `SELECT` retrieves them.
- `UPDATE` and `DELETE` should use a carefully checked `WHERE` condition when targeting specific rows.
- Practice with disposable data and verify results after changes.

## Practice questions

1. Which command creates a database?
2. What does a primary key do in the sample table?
3. What is the purpose of the `WHERE` clause in `UPDATE` and `DELETE`?
4. What happens to an `UPDATE` or `DELETE` statement when it has no `WHERE` clause?
5. Why should you use a practice database for destructive commands?

## Related articles

- [Introduction to PostgreSQL](/postgresql/basics/intro-postgresql)
- [PostgreSQL Features and Advantages](/postgresql/basics/postgresql-features)
- [Using pgAdmin and psql](/postgresql/basics/pgadmin-tools)
- [Create a Database in PostgreSQL](/postgresql/databases/create-database)

## Official references

[1] PostgreSQL Global Development Group, “CREATE DATABASE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-createdatabase.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “CREATE TABLE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-createtable.html. Accessed: Dec. 24, 2026.

[3] PostgreSQL Global Development Group, “INSERT,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-insert.html. Accessed: Dec. 24, 2026.

[4] PostgreSQL Global Development Group, “SELECT,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-select.html. Accessed: Dec. 24, 2026.

[5] PostgreSQL Global Development Group, “UPDATE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-update.html. Accessed: Dec. 24, 2026.

[6] PostgreSQL Global Development Group, “DELETE,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/sql-delete.html. Accessed: Dec. 24, 2026.

[7] PostgreSQL Global Development Group, “Constraints,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/ddl-constraints.html. Accessed: Dec. 24, 2026.
