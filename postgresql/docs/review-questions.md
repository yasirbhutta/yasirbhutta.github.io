---
layout: page
title: "PostgreSQL Administration Review Questions"
description: "Test your understanding of PostgreSQL roles, login permissions and access privileges."
---


## Administrations

### Roles and Privileges

#### 🟢 Basic Questions

1. What is a role in PostgreSQL? 
2. What is the benefit of using group roles? 
3. Differentiate between
   - LOGIN role
   - NOLOGIN role
4. What is the purpose of the GRANT command in PostgreSQL? 
5. What is the purpose of the REVOKE command in PostgreSQL?
6. What is the difference between GRANT and REVOKE? 
7. What does GRANT SELECT ON table TO role do?

#### 🟡 Conceptual Questions

8. What does WITH GRANT OPTION mean? 
9.  Write a SQL command to give SELECT permission on table students to role teacher. 

#### 🔵 SQL Practice Questions

10. Write a command to give all privileges on a table to a role admin_role. 
11. How do you grant CONNECT privilege on a database to a role?

#### 🔴 Scenario-Based Questions

12. In a university system, how will you give teachers permission to view and update student records? 
13. Why is it dangerous to use GRANT ALL PRIVILEGES in production systems?