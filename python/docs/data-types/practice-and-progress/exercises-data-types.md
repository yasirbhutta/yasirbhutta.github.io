---
layout: page
title: "Python Data Types Exercises: Practice with Built-In Types"
description: "Practice Python data types with beginner coding exercises on numbers, strings, booleans, collections, None, type(), and isinstance()."
keywords: "Python data types exercises, Python type practice, Python int str bool, Python collections exercise, type isinstance practice"
---

Practice choosing, storing, and checking Python data types. Each task asks you to write a Python program. Do not use functions; they are covered in a later topic.

## Problem Statement 1: Inspect Student Information

**Task:** Write a Python program that stores a student's name, semester number, GPA, and enrolled status in variables. Use `type(value).__name__` to print the type of each value.

**Requirements:**

- Use a string for the name, an integer for the semester, a float for the GPA, and a Boolean for enrollment status.
- Print one type name per line in the same order as the values above.

**Expected Output:**

```text
str
int
float
bool
```

## Problem Statement 2: Check Course Data Types

**Task:** Write a Python program that stores course codes in a list and a fixed pair of letter grades in a tuple. Use `isinstance()` to check each collection's type and print the two results.

**Requirements:**

- Use at least two course codes in the list.
- Use two grade strings in the tuple.
- Print whether the first value is a `list` and the second is a `tuple`.

**Expected Output:**

```text
True
True
```

## Problem Statement 3: Represent an Unassigned Advisor

**Task:** Write a Python program that sets a student's advisor to `None` because no advisor has been assigned. Check the value with `is None` and print the result.

**Requirements:**

- Assign `None` to a variable named `advisor`.
- Use `is None` in the condition.
- Print `No advisor assigned` when the value is `None`.

**Expected Output:**

```text
No advisor assigned
```

## Related Articles

- [Python Data Types Fill-in-the-Blanks Practice](/python/data-types/practice-and-progress/fill-blanks-data-types)
- [Python Data Types Debugging Exercises: Find and Fix Mistakes](/python/data-types/practice-and-progress/find-fix-mistakes-data-types)
- [Python Data Types MCQs: Test Your Knowledge](/python/data-types/practice-and-progress/mcqs-data-types)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
