---
layout: page
title: "What Is a Database? Definition, Examples, and Types"
description: "Learn what a database is, how it differs from a DBMS and a spreadsheet, and how relational, document, key-value, and graph databases organize data."
keywords: what is a database, database definition, database examples, database types, database vs DBMS, database vs spreadsheet, relational database, PostgreSQL database, tables rows columns, database for beginners
---

## What Is a Database?

A **database** is an organized collection of data that can be stored, found, and updated. A database is the data itself. A **database management system (DBMS)** is the software people and applications use to create, manage, and access databases.

PostgreSQL, MySQL, and Microsoft SQL Server are examples of database management systems. PostgreSQL is a relational DBMS: it commonly organizes data in tables and can connect records across tables. [1]

## Student database example

A university can use a database to manage student information. A simple student table might look like this:

| student_id | student_name | department | semester |
|---:|---|---|---:|
| 101 | Ali | Computer Science | 2 |
| 102 | Ahmed | Information Technology | 4 |
| 103 | Sara | Mathematics | 1 |
| 104 | Ayesha | English | 3 |

Each **row** holds one student record. Each **column** describes one part of the record. For example, `student_id` identifies the student, and `department` records the student’s program.

A real university database usually contains more than one table. It might keep course information in a `course` table and use an enrollment table to connect students with courses. This avoids repeating every course detail in each student record. A primary key identifies a row; a foreign key can connect a row to a related table. Database constraints can enforce specific rules, such as requiring an identifier to be unique. [2]

With the data organized this way, authorized university staff could find a student by ID, list students in a department, update a record, or prepare a report.

## What a database is used for

A database helps people and applications:

- Store related records in an organized form.
- Search for and retrieve selected information.
- Add, update, or remove records.
- Connect related information, such as students and courses.
- Apply defined rules to reduce certain data-entry errors.
- Share access under permissions configured by the organization.

A database does not guarantee that every fact is true, and access is not automatically secure. Data rules, roles, backups, and operational procedures must be designed and maintained.

## Common database models

The following are common ways to organize data. They are not an exhaustive list.

| Database model | How it organizes data | Example use |
|---|---|---|
| Relational | Tables with rows and columns, with relationships between tables | Student records and course enrollment |
| Document | Records stored as documents, often with nested fields | Product details with varying attributes |
| Key-value | Each value is retrieved using a key | Cached settings or lookup values |
| Graph | Entities are nodes connected by relationships | Social connections or route networks |
| Hierarchical | Records arranged in parent-child levels | Tree-shaped organizational data |

PostgreSQL is a relational database system. It also supports the `json` and `jsonb` data types for storing JSON values in table columns; this feature does not make PostgreSQL a document DBMS. [3]

## Database vs. spreadsheet

A spreadsheet is an application and file format that can store and analyze data. A database is an organized collection of data, usually managed by a DBMS. They can both be useful, and a spreadsheet may be enough for a small, personal task.

| Spreadsheet | Database managed by a DBMS |
|---|---|
| Often convenient for manual entry, calculations, and small analyses | Designed to manage structured collections of records and queries |
| Data is commonly arranged in worksheets and cells | Data may be arranged in related tables or other model-specific structures |
| Can provide validation, sharing, and access controls depending on the tool | Can enforce defined constraints and provide configurable user permissions |
| May become harder to coordinate as related records and workflows grow | Can support structured access by multiple users and applications when configured for it |

Neither choice is automatically correct for every task. Choose based on the amount and structure of data, relationships, number of users, and the controls the work requires.

## Summary

- A database is an organized collection of data.
- A DBMS is software for creating, managing, and accessing databases.
- Relational databases organize data in tables and can represent relationships between records.
- PostgreSQL is a relational DBMS that also supports JSON data types.
- Spreadsheets and databases serve different needs; choose based on the task and required controls.

## Practice questions

1. Define a database in your own words.
2. How is a database different from a DBMS?
3. In the student table, what does one row represent? What does one column represent?
4. Why might a university store courses separately from students?
5. Name four database models and describe how each organizes data.
6. Give one situation where a spreadsheet may be suitable and one where a database may be a better fit.

## Related articles

- [Introduction to Databases and PostgreSQL](/postgresql/databases/intro-to-db)
- [Database Management Systems](/postgresql/databases/dbms)
- [Relational Database Management Systems](/postgresql/databases/rdbms)
- [Introduction to the DVD Rental sample database](/postgresql/dvdrental/dvdrental)

## Official references

[1] PostgreSQL Global Development Group, “Concepts,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/tutorial-concepts.html. Accessed: Dec. 24, 2026.

[2] PostgreSQL Global Development Group, “Constraints,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/ddl-constraints.html. Accessed: Dec. 24, 2026.

[3] PostgreSQL Global Development Group, “JSON Types,” *PostgreSQL Documentation*. [Online]. Available: https://www.postgresql.org/docs/current/datatype-json.html. Accessed: Dec. 24, 2026.
