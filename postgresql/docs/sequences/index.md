---
layout: page
title: "PostgreSQL Sequences: CREATE, NEXTVAL, CURRVAL, and SETVAL"
description: Learn how PostgreSQL sequences generate unique numeric values, including creating sequences and using NEXTVAL, CURRVAL, SETVAL, LASTVAL, and sequence options.
keywords: PostgreSQL sequence, CREATE SEQUENCE, NEXTVAL, CURRVAL, SETVAL, LASTVAL, serial, identity, auto increment, dvdrental
---

## **1. What is a Sequence in PostgreSQL?**

A **Sequence** in PostgreSQL is a database object that automatically generates a series of numeric values, usually in ascending or descending order.

It is commonly used to generate unique ID numbers for table records.

For example, when we insert new students into a university database, we may want PostgreSQL to generate their IDs automatically.

Instead of manually entering:

| Student ID | Student Name |
| ---------- | ------------ |
| 1          | Ali          |
| 2          | Ahmed        |
| 3          | Usman        |
| 4          | Ayesha       |

We can use a sequence to generate these numbers automatically.

**Simple definition:**

A sequence is an object in PostgreSQL that generates numeric values automatically, typically for primary keys.

## **2. Why Do We Use Sequences?**

Consider a student table with thousands of records.

If we manually assign student IDs, we may face problems:

- Duplicate IDs.
- Incorrect numbering.
- Extra work when inserting new records.
- Difficulty maintaining unique identifiers.

A sequence solves these problems.

**Main uses:**

1. Automatically generate unique IDs.
2. Avoid manually entering numeric identifiers.
3. Generate numbers for student IDs, employee IDs, order IDs, etc.
4. Support automatic numbering when inserting records.
5. Allow multiple database operations to obtain values from the same sequence safely.

## **3. How Does a Sequence Work?**

Suppose we create a sequence starting from 1.

Every time we request its next value, PostgreSQL generates the next number.

![Sequence working process](/images/content/postgresql/sequence-working-process.png)

## **4. Syntax to Create a Sequence**

**Basic syntax:**

```sql
CREATE SEQUENCE sequence_name
START WITH start_value
INCREMENT BY increment_value
MINVALUE minimum_value
MAXVALUE maximum_value
CACHE cache_value;
```

**Explanation of parameters:**

| Parameter       | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| `sequence_name` | Name of the sequence                                     |
| `START WITH`    | First generated value                                    |
| `INCREMENT BY`  | Difference between consecutive values                    |
| `MINVALUE`      | Minimum allowed value                                    |
| `MAXVALUE`      | Maximum allowed value                                    |
| `CACHE`         | Number of sequence values preallocated for faster access |

You do not need to specify every parameter. PostgreSQL provides defaults for optional settings.

## 3. Create a Sequence

Use the `CREATE SEQUENCE` command.

Syntax:

```sql
CREATE SEQUENCE sequence_name;
```

Example:

```sql
CREATE SEQUENCE student_id_seq;
```

This creates a sequence named `student_id_seq`.

By default, a sequence starts at 1 and increases by 1.

## 4. Generate Values Using NEXTVAL

The `NEXTVAL()` function generates the next value from a sequence.

Example:

```sql
SELECT NEXTVAL('student_id_seq');
```

Expected result:

```
 nextval
---------
       1
```

Execute the same command again:

```sql
SELECT NEXTVAL('student_id_seq');
```

Expected result:

```
 nextval
---------
       2
```

Execute it again:

```sql
SELECT NEXTVAL('student_id_seq');
```

Expected result:

```
 nextval
---------
       3
```

Each call generates a new sequence value.

Remember: `NEXTVAL()` advances the sequence. It does not simply read the current value.

## 5. Get the Current Sequence Value Using CURRVAL

The `CURRVAL()` function returns the most recently generated value of a sequence in the current database session.

Example:

```sql
SELECT CURRVAL('student_id_seq');
```

If the last value generated in the current session was 3, the result will be:

```
 currval
---------
       3
```

Important: You must call `NEXTVAL()` at least once for that sequence in the current session before using `CURRVAL()`.

## 6. Create a Sequence with Custom Settings

We can specify the starting value and increment when creating a sequence.

Syntax:

```sql
CREATE SEQUENCE sequence_name
START WITH starting_value
INCREMENT BY increment_value;
```

Example:

```sql
CREATE SEQUENCE student_id_seq2
START WITH 100
INCREMENT BY 5;
```

Generate values:

```sql
SELECT NEXTVAL('student_id_seq2');
```

Expected values from successive calls:

| Call | Generated Value |
| ---- | --------------- |
| 1    | 100             |
| 2    | 105             |
| 3    | 110             |
| 4    | 115             |
| 5    | 120             |

## 6. Create a Sequence with Minimum and Maximum Values

We can also specify the minimum and maximum values.

```sql
CREATE SEQUENCE invoice_seq
START WITH 1
INCREMENT BY 1
MINVALUE 1
MAXVALUE 1000;
```

This sequence generates numbers from 1 to 1000.

After reaching the maximum value, PostgreSQL reports an error when another value is requested, because cycling is disabled by default.

## **7. Important Sequence Functions**

PostgreSQL provides three important sequence functions.

| Function    | Purpose                                                             |
| ----------- | ------------------------------------------------------------------- |
| `nextval()` | Generates the next value                                            |
| `currval()` | Returns the latest value obtained by this session from the sequence |
| `setval()`  | Sets the current sequence value                                     |

### **A. nextval()**

Generates the next number.

```sql
SELECT nextval('student_id_seq');
```

### **B. currval()**

Returns the most recently generated value in the current session.

```sql
SELECT currval('student_id_seq');
```

Note: You must call `nextval()` first in the current session.

### **C. setval()**

Changes the sequence value.

```sql
SELECT setval('student_id_seq', 100);
```

The next call to `nextval()` will return 101.

## **8. Connecting a Sequence with a Table**

Now let's understand the real-world use of sequences.

### **Step 1: Create a Student Table**

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    student_name VARCHAR(100),
    department VARCHAR(100)
);
```

### **Step 2: Create a Sequence**

```sql
CREATE SEQUENCE student_id_seq
START WITH 1
INCREMENT BY 1;
```

### **Step 3: Insert Data Using the Sequence**

```sql
INSERT INTO students
VALUES (
    nextval('student_id_seq'),
    'Ali',
    'Computer Science'
);
```

Insert another student:

```sql
INSERT INTO students
VALUES (
    nextval('student_id_seq'),
    'Ahmed',
    'Information Technology'
);
```

### **Step 4: Display Records**

```sql
SELECT * FROM students;
```

Expected output:

| student_id | student_name | department             |
| ---------- | ------------ | ---------------------- |
| 1          | Ali          | Computer Science       |
| 2          | Ahmed        | Information Technology |

Notice that we did not manually enter the student IDs. PostgreSQL generated them using the sequence.

## **9. Better Approach: SERIAL and IDENTITY**

PostgreSQL also provides simpler ways to generate automatic IDs.

Instead of creating a sequence separately, we can use `SERIAL` or `IDENTITY`.

**Method 1: SERIAL**

```sql
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    student_name VARCHAR(100),
    department VARCHAR(100)
);
```

PostgreSQL automatically creates and uses a sequence behind the scenes.

**Method 2: GENERATED AS IDENTITY**

PostgreSQL also supports identity columns, which provide a standard SQL approach to automatic number generation. This is the modern, SQL-standard approach and is generally preferred for new tables.

There are two identity options.

### A. GENERATED ALWAYS AS IDENTITY

```sql
CREATE TABLE teachers (
    teacher_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    teacher_name VARCHAR(100)
);
```

Insert records:

```sql
INSERT INTO teachers (teacher_name)
VALUES ('Muhammad Ali');
```

PostgreSQL automatically generates the `teacher_id`.

With `GENERATED ALWAYS`, PostgreSQL normally does not allow manually supplying an ID unless `OVERRIDING SYSTEM VALUE` is specified.

### B. GENERATED BY DEFAULT AS IDENTITY

```sql
CREATE TABLE courses (
    course_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    course_name VARCHAR(100)
);
```

Insert a record without specifying the ID:

```sql
INSERT INTO courses (course_name)
VALUES ('Database Systems');
```

We can also manually supply an ID:

```sql
INSERT INTO courses (course_id, course_name)
VALUES (100, 'Programming Fundamentals');
```

Difference:

| ALWAYS                                 | BY DEFAULT                     |
| -------------------------------------- | ------------------------------ |
| Automatically generates values         | Automatically generates values |
| Normally rejects manually supplied IDs | Allows manually supplied IDs   |
| Can override using special SQL syntax  | Manual value takes precedence  |

## 10. SERIAL vs. IDENTITY vs. SEQUENCE

| Feature                                  | SEQUENCE                    | SERIAL           | IDENTITY        |
| ---------------------------------------- | --------------------------- | ---------------- | --------------- |
| Type                                     | Independent database object | Column shorthand | Column property |
| Automatic value generation               | Requires configuration      | Yes              | Yes             |
| Can be used with tables                  | Yes                         | Yes              | Yes             |
| Requires a separate sequence declaration | Yes, if created manually    | No               | No              |
| Standard SQL approach                    | No                          | No               | Yes             |

Teaching tip: For beginners, first explain Sequence, then demonstrate `SERIAL`, and finally introduce `IDENTITY`.

## 11. Alter a Sequence

We can modify an existing sequence using `ALTER SEQUENCE`.

For example:

```sql
ALTER SEQUENCE student_id_seq
INCREMENT BY 2;
```

Now the sequence increases by 2 instead of 1.

We can also restart a sequence:

```sql
ALTER SEQUENCE student_id_seq
RESTART WITH 100;
```

The next call to `NEXTVAL()` will generate 100.

Caution: Restarting a sequence that is being used by an existing table can generate duplicate IDs if the new values overlap with existing records.

## 12. Delete a Sequence

Use `DROP SEQUENCE` to delete a sequence.

```sql
DROP SEQUENCE student_id_seq;
```

To avoid an error if the sequence does not exist:

```sql
DROP SEQUENCE IF EXISTS student_id_seq;
```


## **13. Important Points About Sequences**

1. A sequence is a separate database object.
2. A sequence does not automatically guarantee gap-free numbering.
3. If a transaction is rolled back, its generated sequence number is not returned.
4. Sequences can be shared by multiple tables.
5. Sequence values are generated safely when multiple users insert records concurrently.
6. Deleting a record does not automatically reuse its ID.

**Example of a gap:**

Suppose PostgreSQL generates:

`1, 2, 3, 4, 5`

If record number 3 is deleted, the remaining IDs will be:

`1, 2, 4, 5`

PostgreSQL does not automatically reuse 3.

## **14. Quick Revision**

| Command           | Purpose                        |
| ----------------- | ------------------------------ |
| `CREATE SEQUENCE` | Create a sequence              |
| `nextval()`       | Generate next value            |
| `currval()`       | Get latest session value       |
| `setval()`        | Set sequence value             |
| `DROP SEQUENCE`   | Delete a sequence              |
| `SERIAL`          | Automatically generate IDs     |
| `IDENTITY`        | Modern automatic ID generation |

**The most important concept to remember:**

A sequence is like an automatic number generator. PostgreSQL uses it to generate values such as student IDs, employee IDs, and order IDs without requiring users to enter them manually.

