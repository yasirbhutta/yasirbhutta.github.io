---
layout: page
title: "PostgreSQL Database Concepts and Commands: MCQs"
description: "Check your understanding of databases, DBMS and RDBMS concepts, PostgreSQL tools, and basic database commands with explained multiple-choice questions."
keywords: PostgreSQL database MCQs, database concepts quiz, DBMS questions, RDBMS questions, PostgreSQL practice questions, SQL database quiz
---

# PostgreSQL Database Concepts and Commands: MCQs

Choose one answer for each question. Check the answer key after attempting all questions.

## Multiple-choice questions

**1. What does a DBMS do?**

A. It manages access to and operations on databases.\
B. It replaces all application code.\
C. It is a type of spreadsheet cell.\
D. It stores only image files.

**2. Which statement best describes PostgreSQL?**

A. A spreadsheet application\
B. A relational database management system\
C. A programming language\
D. A web browser

**3. Which SQL command is commonly used to retrieve rows?**

A. `INSERT`\
B. `DELETE`\
C. `SELECT`\
D. `CREATE`

**4. In a relational table, one row usually represents:**

A. One record\
B. One database\
C. One column heading\
D. One SQL statement

**5. In a relational table, a column describes:**

A. A type of information stored for each row\
B. A separate PostgreSQL server\
C. A group of databases\
D. A command-line tool

**6. What is the main purpose of a primary key?**

A. To identify each row uniquely\
B. To sort every query automatically\
C. To rename a database\
D. To store a backup

**7. What can a foreign key do?**

A. Enforce a reference between related rows\
B. Guarantee every value is correct in real life\
C. Connect a user to the internet\
D. Create a new PostgreSQL server

**8. Which tool provides a graphical interface for PostgreSQL?**

A. `psql`\
B. pgAdmin\
C. `pg_dump`\
D. SQL

**9. Which command creates a database named `campus`?**

A. `CREATE campus;`\
B. `DATABASE CREATE campus;`\
C. `CREATE DATABASE campus;`\
D. `ADD DATABASE campus;`

**10. Which statement about `DROP DATABASE` is correct?**

A. It removes the named database and cannot be undone through SQL.\
B. It removes only empty tables.\
C. It always starts a transaction that can be rolled back.\
D. It renames the database.

**11. What must be true when renaming a database with `ALTER DATABASE`?**

A. The session must be connected to the target database.\
B. The current database cannot be the database being renamed.\
C. The new database name must already exist.\
D. The target database must contain a table.

**12. What does `CREATE DATABASE new_db TEMPLATE old_db` do?**

A. Copies the template database on the same PostgreSQL server.\
B. Creates a backup file on another server.\
C. Renames `old_db` to `new_db`.\
D. Copies only the table names.

## Answer key and explanations

1. **A.** A DBMS is software for defining, accessing, and managing databases.
2. **B.** PostgreSQL is a relational DBMS that supports SQL.
3. **C.** `SELECT` retrieves data. `INSERT`, `DELETE`, and `CREATE` perform other operations.
4. **A.** A row holds the values for one record.
5. **A.** Each column has a name and describes one attribute of records in the table.
6. **A.** A primary key uniquely identifies each row and cannot contain `NULL`.
7. **A.** A foreign key can enforce that a value refers to an existing key in a related table.
8. **B.** pgAdmin is a graphical client. `psql` is an interactive command-line client.
9. **C.** The syntax is `CREATE DATABASE database_name;`.
10. **A.** Dropping a database is destructive. PostgreSQL does not provide an undo for it.
11. **B.** Connect to a different database, such as `postgres`, before renaming the target.
12. **A.** Template cloning copies a database within the same PostgreSQL server and requires the source database to have no active connections.

## Related lessons

- [Introduction to Databases and PostgreSQL](/postgresql/databases/intro-to-db)
- [What Is a Database?](/postgresql/databases/what-db)
- [What Is a DBMS?](/postgresql/databases/dbms)
- [What Is an RDBMS?](/postgresql/databases/rdbms)
- [Create a database](/postgresql/databases/create-database)
- [Copy a database](/postgresql/databases/copy-database)
- [Rename a database](/postgresql/databases/rename-database)
- [Drop a database](/postgresql/databases/drop-database)
- [Database review questions](/postgresql/databases/practice-and-progress/review-questions)
