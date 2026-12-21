---
layout: page
title: "Python Data Types Mini Projects for Beginners"
description: "Apply Python data types in two beginner mini projects: a student profile and a course registration summary using basic values and collections."
keywords: "Python data types mini projects, Python beginner project, student record Python exercise, Python collections project, Python data type practice"
---

Use these projects to combine Python values and collections. Complete each task with the types and concepts introduced in the data-types lessons. Do not use functions.

## Problem Statement 1: Student Profile

**Task:** Create a small student profile using variables and a dictionary, then display the values and their type names.

**Requirements:**

- Store a student's name as a string, semester as an integer, GPA as a float, and enrollment status as a Boolean.
- Store the information in a dictionary with clear keys.
- Print each key, value, and type name using `type(value).__name__`.
- Set the advisor field to `None` to represent an unassigned advisor.

**Expected Output:**

```text
name: Amina (str)
semester: 3 (int)
gpa: 3.74 (float)
is_enrolled: True (bool)
advisor: None (NoneType)
```

## Problem Statement 2: Course Registration Summary

**Task:** Store a student's registered course codes in a list and their completed grades in a tuple. Display the collections and use `isinstance()` to check their types.

**Requirements:**

- Include at least three course codes in the list and two grades in the tuple.
- Print each collection's short type name.
- Check whether the course collection is a `list` and the grades collection is a `tuple`.
- Print `True` for each successful type check.

**Expected Output:**

```text
courses: list
grades: tuple
True
True
```
