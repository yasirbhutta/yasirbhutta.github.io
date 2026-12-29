---
layout: page
title: "PostgreSQL Performance Tuning"
description: "Explore factors that slow down PostgreSQL queries and ways to improve database performance."
---
# **PostgreSQL Performance Tuning – Student Notes (CLO-3)**



CLO-3

C3 – Apply



**Course Learning Outcome (CLO-3):** Perform backup, recovery, and performance tuning.

## **1. Introduction to Performance Tuning**

**Performance tuning** is the process of improving database performance by optimizing SQL queries, indexes, memory settings, storage operations, and database configuration.

The main objective is to make database operations faster, reduce resource consumption, and improve overall system efficiency.

For example, consider a university database containing thousands of student records. If a query takes several seconds to retrieve a student's information, performance tuning can help reduce the execution time.

### **1.1 Objectives of Performance Tuning**

1. Reduce SQL query execution time.
2. Improve database response time.
3. Reduce CPU and memory consumption.
4. Optimize disk input/output (I/O) operations.
5. Improve data retrieval and processing.
6. Handle multiple concurrent users efficiently.
7. Identify and resolve database performance bottlenecks.

### **1.2 Areas of PostgreSQL Performance Tuning**

| Area                  | Description                                              |
| --------------------- | -------------------------------------------------------- |
| Query Optimization    | Improve SQL queries for faster execution.                |
| Indexing              | Create appropriate indexes to speed up data retrieval.   |
| Memory Configuration  | Allocate memory efficiently for database operations.     |
| Database Maintenance  | Use VACUUM and ANALYZE to maintain database health.      |
| Connection Management | Manage database connections efficiently.                 |
| Disk I/O Optimization | Reduce unnecessary disk read/write operations.           |
| Monitoring            | Identify slow queries and resource-intensive operations. |

## **2. Understanding Query Performance**

Before optimizing a database, a DBA must identify which queries are consuming more time and resources.

PostgreSQL provides several tools to analyze query performance.

### **2.1 EXPLAIN Command**

The `EXPLAIN` command displays the execution plan PostgreSQL intends to use for an SQL query.

It helps identify:

- Whether PostgreSQL uses a sequential scan or an index scan.
- How tables are accessed.
- Which join methods are selected.
- Estimated query costs.
- Estimated number of rows processed.

**Syntax:**

```
EXPLAIN
SELECT *
FROM students
WHERE registration_no = '2024-CS-101';
```

**Example output:**

```
Seq Scan on students
  (cost=0.00..35.50 rows=1 width=120)
  Filter: (registration_no = '2024-CS-101')
```

**Explanation:**

- `Seq Scan`: PostgreSQL scans the table sequentially.
- `cost`: Estimated startup and total execution cost.
- `rows`: Estimated number of rows returned.
- `width`: Estimated average row size in bytes.
- `Filter`: Condition applied to the records.

### **2.2 EXPLAIN ANALYZE Command**

`EXPLAIN ANALYZE` executes the query and displays the actual execution statistics along with the execution plan.

**Syntax:**

```
EXPLAIN ANALYZE
SELECT *
FROM students
WHERE registration_no = '2024-CS-101';
```

It provides useful information such as:

| Metric         | Description                                    |
| -------------- | ---------------------------------------------- |
| Planning Time  | Time required to generate the execution plan.  |
| Execution Time | Time taken to execute the query.               |
| Actual Rows    | Actual number of rows returned by a plan node. |
| Actual Time    | Actual time spent in a plan node.              |
| Loops          | Number of times a plan node was executed.      |

**Important:** `EXPLAIN ANALYZE` actually executes the SQL statement. Be careful when using it with `INSERT`, `UPDATE`, or `DELETE` because these operations can modify database records.

## **3. Query Optimization**

Query optimization involves rewriting SQL queries to improve execution efficiency.

### **3.1 Avoid SELECT \***

The `SELECT *` statement retrieves all columns from a table, even when only a few columns are required.

**Less efficient approach:**

```
SELECT *
FROM students;
```

**Improved approach:**

```
SELECT student_id, student_name, department
FROM students;
```

**Benefits:**

- Reduces unnecessary data retrieval.
- Reduces network traffic.
- Improves application efficiency.
- Makes queries easier to maintain.

### **3.2 Use WHERE Conditions**

Use appropriate filtering conditions to retrieve only the required records.

```
SELECT student_id, student_name
FROM students
WHERE department = 'Computer Science';
```

This avoids retrieving unnecessary records.

### **3.3 Avoid Unnecessary Subqueries**

Sometimes, a JOIN operation provides a clearer and more efficient alternative to a subquery.

**Example using a JOIN:**

```
SELECT s.student_name, d.department_name
FROM students s
JOIN departments d
    ON s.department_id = d.department_id;
```

PostgreSQL's optimizer may transform different equivalent SQL formulations into similar execution plans, so always compare actual performance rather than assuming one syntax is faster.

## **4. Indexing for Performance Improvement**

### **4.1 What Is an Index?**

An **index** is a database object that helps PostgreSQL locate records quickly without scanning the entire table.

Think of an index in a book. Instead of reading every page to find a topic, you use the index to locate the relevant page.

Similarly, PostgreSQL uses indexes to find records efficiently.

### **4.2 Creating an Index**

Suppose a university database contains a `students` table with thousands of records.

**Without an index:**

```
SELECT *
FROM students
WHERE registration_no = '2024-CS-101';
```

PostgreSQL may perform a sequential scan to find the required record.

**Create an index:**

```
CREATE INDEX idx_students_registration
ON students(registration_no);
```

Execute the query again:

```
EXPLAIN ANALYZE
SELECT *
FROM students
WHERE registration_no = '2024-CS-101';
```

PostgreSQL may now use an index scan instead of a sequential scan.

[COMP 163 - Database Management Systems](https://images.openai.com/static-rsc-4/EWh8Z3uSHgbaTcVFsk9AdOro0zWxtBHvDwy-t7rViNilvrTfH9lbUqTlawYTacxWMw0lg7Scr3RB14wSDYor7QfDKMC2OaAiT_jaLq_O9fGsvuek0u4bdl3QWnCc9LTCX_brpRg81acj857undUwE1x-HupPIHU0ifiTTBz7XYM?purpose=inline)

[se4cps.github.io](https://se4cps.github.io/lab/comp-163/?utm_source=chatgpt.com)

### **4.3 Types of Indexes in PostgreSQL**

PostgreSQL supports several index types.

| Index Type | Purpose                                        | Common Use                                       |
| ---------- | ---------------------------------------------- | ------------------------------------------------ |
| B-Tree     | Supports equality and range comparisons.       | IDs, names, dates, numbers                       |
| Hash       | Supports equality comparisons.                 | Exact-match searches                             |
| GIN        | Supports searching within composite values.    | Arrays, JSONB, full-text search                  |
| GiST       | Supports flexible search strategies.           | Geometric and spatial data                       |
| SP-GiST    | Supports partitioned search structures.        | Spatial and specialized data                     |
| BRIN       | Summarizes ranges of physically stored values. | Very large tables with naturally correlated data |

**Note:** B-Tree is the default index type and is suitable for most common indexing requirements. [1], [2]

### **4.4 Creating Different Indexes**

**1. B-Tree Index**

```
CREATE INDEX idx_students_name
ON students(student_name);
```

**2. Unique Index**

A unique index prevents duplicate values.

```
CREATE UNIQUE INDEX idx_students_email
ON students(email);
```

**3. Composite Index**

A composite index uses multiple columns.

```
CREATE INDEX idx_students_dept_semester
ON students(department_id, semester);
```

It is useful for queries such as:

```
SELECT *
FROM students
WHERE department_id = 10
AND semester = 5;
```

For B-Tree composite indexes, the order of columns matters. The leading (leftmost) column is particularly important. [3]

**4. Partial Index**

A partial index contains entries only for records satisfying a specified condition.

```
CREATE INDEX idx_active_students
ON students(student_id)
WHERE status = 'Active';
```

This can be useful when queries frequently retrieve only active students.

### **4.5 Advantages and Disadvantages of Indexes**

| Advantages                         | Disadvantages                              |
| ---------------------------------- | ------------------------------------------ |
| Faster data retrieval              | Requires additional storage                |
| Improves search performance        | Slows down some INSERT operations          |
| Helps ORDER BY operations          | Requires maintenance                       |
| Improves JOIN performance          | Can slow down UPDATE and DELETE operations |
| Reduces unnecessary table scanning | Too many indexes waste resources           |

**Important:** Creating an index on every column is not a good strategy. Create indexes according to actual query requirements and verify their effectiveness.

## **5. VACUUM and ANALYZE Commands**

PostgreSQL uses a mechanism called Multi-Version Concurrency Control (MVCC). When records are updated or deleted, older row versions can remain in the database until they are no longer needed.

PostgreSQL provides `VACUUM` and `ANALYZE` commands to maintain database efficiency.

### **5.1 VACUUM Command**

The `VACUUM` command reclaims storage occupied by dead row versions so that the space can be reused.

**Syntax:**

```
VACUUM students;
```

**Verbose output:**

```
VACUUM VERBOSE students;
```

**Benefits:**

1. Reclaims space occupied by dead tuples for reuse.
2. Helps prevent unnecessary table growth.
3. Supports efficient database maintenance.
4. Helps prevent transaction ID wraparound.

### **5.2 VACUUM FULL**

`VACUUM FULL` rewrites the entire table to reclaim more space and return it to the operating system.

```
VACUUM FULL students;
```

**Important:** `VACUUM FULL` requires an exclusive lock on the table and can interrupt normal operations. It should not be used as a routine maintenance command.

### **5.3 ANALYZE Command**

The `ANALYZE` command collects statistical information about table data.

PostgreSQL's query planner uses these statistics to select efficient execution plans.

**Syntax:**

```
ANALYZE students;
```

Analyze the entire database:

```
ANALYZE;
```

### **5.4 VACUUM ANALYZE**

This command performs both vacuuming and statistical analysis.

```
VACUUM ANALYZE students;
```

**Difference between VACUUM and ANALYZE**

| Command        | Purpose                                           |
| -------------- | ------------------------------------------------- |
| VACUUM         | Reclaims space occupied by dead tuples for reuse. |
| VACUUM FULL    | Rewrites a table to reclaim disk space.           |
| ANALYZE        | Collects table statistics for query optimization. |
| VACUUM ANALYZE | Performs vacuuming and updates statistics.        |

### **5.5 Autovacuum**

Autovacuum is a PostgreSQL background process that automatically performs VACUUM and ANALYZE operations when necessary.

Check its configuration:

```
SHOW autovacuum;
```

Check whether autovacuum is enabled in the current configuration:

```
SHOW track_counts;
```

**Recommended practice:** Keep autovacuum enabled unless there is a specific, well-understood administrative reason to change it. [4], [5]

## **6. PostgreSQL Memory Configuration**

Memory configuration is another important aspect of database performance tuning.

PostgreSQL provides several configuration parameters that control memory usage.

### **6.1 Important Memory Parameters**

| Parameter            | Purpose                                                                |
| -------------------- | ---------------------------------------------------------------------- |
| shared_buffers       | Memory used for caching database pages.                                |
| work_mem             | Memory available for individual sort and hash operations.              |
| maintenance_work_mem | Memory used by maintenance operations such as VACUUM and CREATE INDEX. |
| effective_cache_size | Planner estimate of memory available for caching data.                 |

### **6.2 Checking Memory Settings**

Use the following SQL commands:

```
SHOW shared_buffers;

SHOW work_mem;

SHOW maintenance_work_mem;

SHOW effective_cache_size;
```

### **6.3 shared_buffers**

`shared_buffers` determines how much memory PostgreSQL uses for shared buffer caching.

```
SHOW shared_buffers;
```

A suitable setting can reduce repeated disk reads.

### **6.4 work_mem**

`work_mem` determines the amount of memory available to each individual sort or hash operation before temporary disk files may be needed.

```
SHOW work_mem;
```

For example, sorting a large dataset may require additional memory.

**Important:** `work_mem` is not a fixed total memory limit per connection. A single query can use multiple sort or hash operations, and multiple sessions can execute queries concurrently. Increasing it excessively can cause memory exhaustion.

### **6.5 maintenance_work_mem**

This parameter controls memory available for maintenance operations.

```
SHOW maintenance_work_mem;
```

It can help improve the performance of operations such as:

- VACUUM
- CREATE INDEX
- ALTER TABLE operations that create foreign keys.

Configuration changes should be based on available system memory, database workload, and concurrent activity. [6]

## **7. Monitoring PostgreSQL Performance**

A Database Administrator should continuously monitor database activity to identify performance problems.

### **7.1 pg_stat_activity**

The `pg_stat_activity` view provides information about currently running database sessions.

```
SELECT
    pid,
    usename,
    datname,
    state,
    query,
    query_start
FROM pg_stat_activity;
```

This helps identify:

- Active queries.
- Idle connections.
- Long-running queries.
- Database users.
- Query execution start times.

### **7.2 Identify Long-Running Queries**

```
SELECT
    pid,
    usename,
    now() - query_start AS duration,
    state,
    query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

This query displays active queries ordered by their execution duration.

### **7.3 pg_stat_user_tables**

This view provides statistics about user tables.

```
SELECT
    relname,
    seq_scan,
    idx_scan,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables;
```

| Column     | Description                   |
| ---------- | ----------------------------- |
| relname    | Table name                    |
| seq_scan   | Number of sequential scans    |
| idx_scan   | Number of index scans         |
| n_live_tup | Estimated number of live rows |
| n_dead_tup | Estimated number of dead rows |

A high number of sequential scans may indicate an opportunity to investigate indexing, but it does not automatically mean that an index is required.

### **7.4 pg_stat_statements**

`pg_stat_statements` is an optional PostgreSQL extension that collects statistics about SQL statements executed by the server.

It helps identify queries that consume significant execution time.

Enable the extension:

```
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Example:

```
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

This displays the ten statements with the highest accumulated execution time.

**Note:** The extension must first be configured through `shared_preload_libraries` and the PostgreSQL server restarted. Creating the extension alone is not sufficient. [7]

## **8. Practical Performance Tuning Example**

In this section, we will perform a basic performance tuning exercise using a university student database.

### **Step 1: Execute a Query Before Creating an Index**

```
EXPLAIN ANALYZE
SELECT *
FROM students
WHERE department_id = 10;
```

Observe the execution plan and execution time.

### **Step 2: Create an Index**

```
CREATE INDEX idx_students_department
ON students(department_id);
```

### **Step 3: Execute the Same Query Again**

```
EXPLAIN ANALYZE
SELECT *
FROM students
WHERE department_id = 10;
```

### **Step 4: Compare the Results**

| Before Indexing           | After Indexing                          |
| ------------------------- | --------------------------------------- |
| May use Sequential Scan   | May use Index Scan or Bitmap Index Scan |
| May read many table pages | May read fewer pages                    |
| Can take more time        | May execute faster                      |

**Important:** PostgreSQL does not always use an index. If a query retrieves a large percentage of table records, a sequential scan may be more efficient. Also, small tables may not benefit from indexing.

### **Step 5: Update Table Statistics**

```
ANALYZE students;
```

This updates the statistics used by the PostgreSQL query planner.

### **Step 6: Check Index Usage**

```
SELECT
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan AS index_scans
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

This query helps identify how frequently indexes are used.

## **9. Step-by-Step Performance Tuning Process**

A DBA should follow a systematic process when optimizing database performance.

## **Performance Tuning Workflow**

1. **Identify the performance problem**

   Determine whether queries, CPU, memory, storage, or connections are causing delays.
2. **Monitor database activity**

   Use `pg_stat_activity` and database statistics.
3. **Analyze SQL queries**

   Use `EXPLAIN` and `EXPLAIN ANALYZE`.
4. **Optimize SQL queries**

   Remove unnecessary operations and retrieve only required data.
5. **Create appropriate indexes**

   Add indexes based on frequently executed queries.
6. **Perform database maintenance**

   Use `VACUUM`, `ANALYZE`, and autovacuum.
7. **Review configuration**

   Evaluate memory, connections, and storage settings.
8. **Measure the results**

   Compare query execution time and resource consumption before and after changes.

## **10. Best Practices for PostgreSQL Performance Tuning**

1. Use `EXPLAIN ANALYZE` to investigate slow queries.
2. Avoid unnecessary use of `SELECT *`.
3. Create indexes on frequently searched columns when appropriate.
4. Avoid creating unnecessary indexes.
5. Keep database statistics updated using `ANALYZE`.
6. Keep autovacuum enabled and monitor its effectiveness.
7. Monitor long-running queries and database connections.
8. Configure memory settings according to available system resources.
9. Regularly monitor disk space and database growth.
10. Test performance changes before applying them to production databases.
11. Compare execution plans and actual execution times after every optimization.
12. Maintain regular database backups before performing major maintenance or configuration changes.

## **11. Common Performance Problems and Their Solutions**

| Problem                       | Possible Solution                                              |
| ----------------------------- | -------------------------------------------------------------- |
| Slow SELECT queries           | Analyze query plans and create suitable indexes.               |
| Excessive sequential scans    | Investigate filtering conditions and indexing requirements.    |
| Slow JOIN operations          | Review join conditions and indexes on relevant columns.        |
| Slow sorting operations       | Review ORDER BY operations and suitable indexes.               |
| Large number of dead tuples   | Check VACUUM and autovacuum activity.                          |
| Outdated table statistics     | Run ANALYZE.                                                   |
| High memory consumption       | Review work_mem and concurrent workload.                       |
| Too many database connections | Implement connection pooling and review connection management. |
| Long-running transactions     | Identify and resolve unnecessary long transactions.            |

## **12. Practical Lab Activities**

**Lab Title:** PostgreSQL Performance Tuning

**Objective:** To identify and improve query performance using PostgreSQL performance tuning techniques.

**Software Required:**

- PostgreSQL
- pgAdmin 4
- Sample database
- SQL Query Tool

**Tasks:**

1. Open the PostgreSQL database in pgAdmin 4.
2. Execute a SELECT query using the `EXPLAIN` command.
3. Execute the same query using `EXPLAIN ANALYZE`.
4. Create an index on a frequently searched column.
5. Execute the query again and compare the execution plans.
6. Run the `VACUUM ANALYZE` command on a table.
7. Check the current memory configuration using `SHOW`.
8. Display active database sessions using `pg_stat_activity`.
9. Identify long-running queries.
10. Write a short report comparing query performance before and after indexing.

**Expected Learning Outcomes:**

After completing this lab, students should be able to:

- Analyze PostgreSQL query execution plans.
- Create and manage database indexes.
- Perform basic database maintenance.
- Monitor database activity.
- Identify common database performance problems.
- Apply basic performance optimization techniques.

## **13. Review Questions**

### **Short Questions**

1. What is database performance tuning?
2. What are the main objectives of performance tuning?
3. What is the purpose of the `EXPLAIN` command?
4. What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?
5. What is an index in PostgreSQL?
6. What is the difference between Sequential Scan and Index Scan?
7. What is the purpose of the `VACUUM` command?
8. What is the difference between `VACUUM` and `ANALYZE`?
9. What is autovacuum?
10. What is the purpose of `shared_buffers`?
11. What information does `pg_stat_activity` provide?
12. Why should unnecessary indexes be avoided?

### **Practical Questions**

1. Write an SQL statement to create an index on the `student_name` column.
2. Write an SQL statement to display the execution plan of a query.
3. Use `EXPLAIN ANALYZE` to measure query execution time.
4. Write an SQL statement to perform `VACUUM ANALYZE` on a table.
5. Write an SQL query to display active database sessions.
6. Write an SQL query to identify long-running queries.
7. Display the current values of `shared_buffers` and `work_mem`.

## **14. Summary**

PostgreSQL performance tuning is an important responsibility of a Database Administrator (DBA). It involves analyzing SQL queries, creating appropriate indexes, maintaining database statistics, optimizing memory configuration, and monitoring database activity.

The most important PostgreSQL performance tuning commands and tools covered in this lesson are:

| Command / Tool      | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| EXPLAIN             | Displays the query execution plan.                         |
| EXPLAIN ANALYZE     | Executes a query and displays actual execution statistics. |
| CREATE INDEX        | Creates an index to improve data retrieval.                |
| VACUUM              | Reclaims space occupied by dead tuples for reuse.          |
| ANALYZE             | Collects statistics for query optimization.                |
| VACUUM ANALYZE      | Performs vacuuming and updates statistics.                 |
| SHOW                | Displays PostgreSQL configuration settings.                |
| pg_stat_activity    | Monitors active database sessions.                         |
| pg_stat_user_tables | Displays table-level statistics.                           |
| pg_stat_statements  | Tracks SQL statement execution statistics.                 |

## **15. References (IEEE Format)**

The following official PostgreSQL documentation is recommended for further reading.

[1] PostgreSQL Global Development Group, “Performance Tips,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/performance-tips.html](https://www.postgresql.org/docs/current/performance-tips.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[2] PostgreSQL Global Development Group, “Indexes,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/indexes.html](https://www.postgresql.org/docs/current/indexes.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[3] PostgreSQL Global Development Group, “Using EXPLAIN,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/using-explain.html](https://www.postgresql.org/docs/current/using-explain.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[4] PostgreSQL Global Development Group, “VACUUM,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/sql-vacuum.html](https://www.postgresql.org/docs/current/sql-vacuum.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[5] PostgreSQL Global Development Group, “Routine Vacuuming,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/routine-vacuuming.html](https://www.postgresql.org/docs/current/routine-vacuuming.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[6] PostgreSQL Global Development Group, “Resource Consumption,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/runtime-config-resource.html](https://www.postgresql.org/docs/current/runtime-config-resource.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[7] PostgreSQL Global Development Group, “pg_stat_statements — Track Statistics of SQL Planning and Execution,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/pgstatstatements.html](https://www.postgresql.org/docs/current/pgstatstatements.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



[8] PostgreSQL Global Development Group, “ANALYZE,” *PostgreSQL Documentation*. [Online]. Available: [https://www.postgresql.org/docs/current/sql-analyze.html](https://www.postgresql.org/docs/current/sql-analyze.html?utm_source=chatgpt.com). [Accessed: Dec. 7, 2026].&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.postgresql.org\&sz=32)

PostgreSQL



**Suggested file name:** `postgresql-performance-tuning.md`

**Suggested lesson URL:** `/postgresql/performance-tuning`

**CLO Mapping:** CLO-3 – Perform backup, recovery and performance tuning.

**Bloom's Taxonomy:** C3 – Apply

These notes cover the performance tuning component of CLO-3, including practical SQL commands, monitoring, indexing, maintenance, and laboratory exercises. Backup and recovery should be covered in separate lessons to complete the full CLO.