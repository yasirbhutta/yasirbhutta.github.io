---
layout: page
title: "Python Data Types Debugging Exercises: Find and Fix Mistakes"
description: "Find and fix beginner Python data type mistakes involving string and number operations, tuples, and sets. Practice reading errors and correcting code."
keywords: "Python data types debugging, find and fix Python mistakes, Python type errors, tuple error exercise, set indexing error, Python beginner debugging"
---

Each snippet contains a data-type mistake. For every problem, identify the issue and change the code so it produces the requested output. The snippets are intentionally incorrect; they are not complete solutions.

## Problem Statement 1: Add a Number from Text

**Task:** Fix the code so it treats the input text as a whole number before doubling it.

```python
age_text = "19"
double_age = age_text * 2
print(double_age)
```

**Expected Output:**

```text
38
```

## Problem Statement 2: Update a Grade Collection

**Task:** Fix the code so the first grade can be changed to `"A"`. Choose a suitable collection type for values that need item-by-item updates.

```python
grades = ("B", "A-")
grades[0] = "A"
print(grades)
```

**Expected Output:**

```text
['A', 'A-']
```

## Problem Statement 3: Check Whether a Course Is Registered

**Task:** Fix the code so it checks whether `"CS101"` is in the set and prints the result. Do not access a set by position.

```python
courses = {"CS101", "MTH101"}
print(courses[0])
```

**Expected Output:**

```text
True
```

## Related Articles

- [Python Data Types Exercises: Practice with Built-In Types](/python/data-types/practice-and-progress/exercises-data-types)
- [Python Data Types Fill-in-the-Blanks Practice](/python/data-types/practice-and-progress/fill-blanks-data-types)
- [Python Data Types MCQs: Test Your Knowledge](/python/data-types/practice-and-progress/mcqs-data-types)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
