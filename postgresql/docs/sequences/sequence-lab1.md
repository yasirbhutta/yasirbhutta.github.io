---
layout: page
title: "PostgreSQL Sequence Lab: CREATE SEQUENCE and NEXTVAL Practice"
description: Hands-on PostgreSQL sequence lab covering CREATE SEQUENCE, NEXTVAL, CURRVAL, SETVAL, sequence reset, and connecting sequences to table primary keys with practical SQL exercises.
keywords: PostgreSQL sequence lab, CREATE SEQUENCE, NEXTVAL, CURRVAL, SETVAL, sequence reset, table primary key, PostgreSQL practical exercise, pgAdmin 4
---

**Objective:** By completing this lab, students will learn to create sequences, generate values, connect sequences with tables, and use sequence functions.

**Software:** PostgreSQL and pgAdmin 4.

### **Task 1: Create a Sequence**

Create a sequence named `employee_id_seq`.

Requirements:

- Start with 100.
- Increment by 1.

```
CREATE SEQUENCE employee_id_seq
START WITH 100
INCREMENT BY 1;
```

### **Task 2: Generate Five Values**

Write SQL statements to generate five consecutive values.

```
SELECT nextval('employee_id_seq');
SELECT nextval('employee_id_seq');
SELECT nextval('employee_id_seq');
SELECT nextval('employee_id_seq');
SELECT nextval('employee_id_seq');
```

Expected values:

```
100
101
102
103
104
```

### **Task 3: Check the Current Value**

```
SELECT currval('employee_id_seq');
```

Expected output:

```
104
```

### **Task 4: Create an Employee Table**

```
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    employee_name VARCHAR(100),
    designation VARCHAR(100),
    salary NUMERIC(10,2)
);
```

### **Task 5: Insert Employees Using the Sequence**

```
INSERT INTO employees
VALUES (
    nextval('employee_id_seq'),
    'Ali',
    'Lecturer',
    60000
);

INSERT INTO employees
VALUES (
    nextval('employee_id_seq'),
    'Ahmed',
    'Assistant Professor',
    90000
);

INSERT INTO employees
VALUES (
    nextval('employee_id_seq'),
    'Usman',
    'IT Officer',
    70000
);
```

### **Task 6: Display Employee Records**

```
SELECT * FROM employees;
```

Expected IDs will be 105, 106 and 107 because the first five values were already generated in Task 2.

### **Task 7: Change the Sequence Value**

Set the sequence so that the next generated value is 201.

```
SELECT setval('employee_id_seq', 200);
```

Now execute:

```
SELECT nextval('employee_id_seq');
```

Expected output:

```
201
```

### **Task 8: Drop the Sequence**

```
DROP SEQUENCE employee_id_seq;
```

Note: This will fail if a dependent object still uses the sequence. In this lab, the employee table uses it only through explicit SQL statements, so there is no automatic dependency from the table column.

