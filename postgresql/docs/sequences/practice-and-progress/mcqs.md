---
layout: page
title: PostgreSQL Sequence - mcqs
description: Beginner-friendly explanation of why stored procedures are better than using individual SELECT, INSERT, UPDATE, and DELETE statements in PostgreSQL.
keywords: PostgreSQL stored procedures, advantages of stored procedures, PL/pgSQL benefits, dvdrental, SQL procedures
---

**1. What is the primary purpose of a sequence in PostgreSQL?**

A. Store text values
B. Generate numeric values automatically
C. Delete duplicate records
D. Create database backups

**2. Which function generates the next sequence value?**

A. currval()
B. setval()
C. nextval()
D. getval()

**3. What does currval() return?**

A. The next value
B. The latest value generated in the current session
C. The minimum value
D. The maximum value

**4. Which is generally recommended for automatically generated IDs in new PostgreSQL tables?**

A. IDENTITY
B. VARCHAR
C. TEXT
D. BOOLEAN

**5. What happens to a sequence value when a transaction is rolled back?**

A. It is automatically reused
B. It is returned to the sequence
C. It is generally not reused
D. The sequence is deleted