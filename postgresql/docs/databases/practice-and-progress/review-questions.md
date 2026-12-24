---
layout: page
title: "PostgreSQL Database Lessons: Review Questions"
description: "Review database fundamentals, relational database concepts, and PostgreSQL create, copy, rename, and drop operations with short-answer questions."
keywords: PostgreSQL database review questions, database fundamentals questions, DBMS review, RDBMS review, PostgreSQL SQL practice, database administration questions
---

# PostgreSQL Database Lessons: Review Questions

Answer these questions in your own words. Use the linked lessons to review a topic when needed.

## Database fundamentals

1. Explain the difference between data and information. Give one example.
2. What is a database, and what kinds of records might a university store in one?
3. How is a DBMS different from a database?
4. What is an RDBMS? Name one example.
5. What are pgAdmin and `psql`, and how are their interfaces different?

## Relational database concepts

6. What do a row and a column represent in a table?
7. What rules does a primary key enforce?
8. How can a foreign key represent a relationship between two tables?
9. How can a database represent a many-to-many relationship between students and courses?
10. Why does a query need `ORDER BY` when a particular result order is required?

## PostgreSQL database operations

11. Write the SQL syntax for creating a database named `campus`.
12. Why should a database creation command be run outside a transaction block?
13. What conditions must be met to clone a database using `TEMPLATE`?
14. Why must you connect to a different database before renaming or dropping a target database?
15. What should you check before running `DROP DATABASE`?
16. What does `IF EXISTS` change when used with `DROP DATABASE`, and what does it not protect against?
17. Why can `DROP DATABASE ... WITH (FORCE)` still fail?

## Related lessons

- [Database concepts and management lessons](/postgresql/databases)
- [Introduction to Databases and PostgreSQL](/postgresql/databases/intro-to-db)
- [Introduction to the DVD Rental sample database](/postgresql/dvdrental/dvdrental)
- [What Is a Database?](/postgresql/databases/what-db)
- [What Is a DBMS?](/postgresql/databases/dbms)
- [What Is an RDBMS?](/postgresql/databases/rdbms)
- [Create a database](/postgresql/databases/create-database)
- [Copy a database](/postgresql/databases/copy-database)
- [Rename a database](/postgresql/databases/rename-database)
- [Drop a database](/postgresql/databases/drop-database)
- [Database multiple-choice questions](/postgresql/databases/practice-and-progress/mcqs)
