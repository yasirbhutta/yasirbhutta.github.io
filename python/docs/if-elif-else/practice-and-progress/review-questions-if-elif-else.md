---
layout: page
title: "Python if‑elif‑else Review Questions – Test Your Understanding"
description: "Review your knowledge of Python if‑elif‑else conditional statements with structured questions. Great for beginners preparing for exams, quizzes, or coding interviews."
keywords: "Python if elif else review questions, Python conditional statements practice, Python if else Q&A, Python logic review, beginner Python conditionals test, Python control flow questions, Python if elif else examples"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
course: "python"
topic: "if-elif-else"
prev: /python/lists/practice-and-progress/mini-projects-lists
next: /python/functions
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: if-elif-else
url: /python/if-elif-else/
---


## Review Questions

### 1. This code incorrectly classifies some leap years (e.g., 2000). Identify the flaw and fix the logic.

**ID:** `cond-review-001`

This code incorrectly classifies some leap years (e.g., 2000). Identify the flaw and fix the logic.

```python
def is_leap_year(year):
  if year % 4 == 0:
    return True
  elif year % 100 == 0:
    return False
  elif year % 400 == 0:
    return True
  else:
    return False
```

**Related resources**

- []()

### 2. What is the purpose of the 'if' statement in Python?

**ID:** `cond-review-001`

What is the purpose of the 'if' statement in Python?

<details>
<summary>Show answer</summary>

The 'if' statement is used for conditional execution. It evaluates a condition and executes its block of code only if the condition is True.
</details>

**Example**

["Basic if: `if x > 0: print('Positive')`", "With variable: `if logged_in: print('Welcome')`"]

**Related resources**

- [Python if Statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements)

### 3. When should you use 'elif' instead of separate 'if' statements?

**ID:** `cond-review-002`

When should you use 'elif' instead of separate 'if' statements?

<details>
<summary>Show answer</summary>

'elif' should be used when checking multiple exclusive conditions where only one block should execute. Separate 'if' statements check independently and multiple blocks could execute.
</details>

**Example**

["Good (exclusive): `if grade >= 90: ... elif grade >= 80: ...`", "Bad (non-exclusive): `if x > 0: ... if x < 10: ...` (both could run)"]

**Related resources**

- [Python if-elif-else](https://www.w3schools.com/python/python_conditions.asp)

### 4. What is the purpose of the 'else' clause in conditionals?

**ID:** `cond-review-003`

What is the purpose of the 'else' clause in conditionals?

<details>
<summary>Show answer</summary>

The 'else' clause provides a default block of code that executes when all preceding 'if' and 'elif' conditions evaluate to False.
</details>

**Example**

["Basic else: `if x > 0: ... else: print('Not positive')`", "After elif: `if x > 0: ... elif x < 0: ... else: print('Zero')`"]

**Related resources**

- [Python else Clause](https://realpython.com/python-conditional-statements/)

### 5. What is a nested conditional and when would you use one?

**ID:** `cond-review-004`

What is a nested conditional and when would you use one?

<details>
<summary>Show answer</summary>

A nested conditional is an 'if' statement inside another 'if' statement. It's used when you need to check additional conditions only after a primary condition is met.
</details>

**Example**

["Basic nesting: `if x > 0: if x % 2 == 0: print('Positive even')`", "Login system: `if user_exists: if password_correct: ...`"]

**Related resources**

- [Python Nested If](https://www.programiz.com/python-programming/nested-if)

### 6. How does Python determine which block to execute in an if-elif-else chain?

**ID:** `cond-review-005`

How does Python determine which block to execute in an if-elif-else chain?

<details>
<summary>Show answer</summary>

Python evaluates conditions from top to bottom. It executes the first block where the condition is True, skips all remaining conditions, and executes the 'else' block only if all conditions were False.
</details>

**Example**

["Order matters: `if x > 10: ... elif x > 5: ...` (second won't run if x=12)", "Only one executes: `if True: ... elif True: ...` (second never reached)"]

**Related resources**

- [Conditional Execution Flow](https://docs.python.org/3/reference/compound_stmts.html#if)

### 7. What are some common mistakes beginners make with Python conditionals?

**ID:** `cond-review-006`

What are some common mistakes beginners make with Python conditionals?

<details>
<summary>Show answer</summary>

Common mistakes include:
1. Forgetting colons after conditions
2. Using assignment (=) instead of comparison (==)
3. Incorrect indentation of blocks
4. Over-nesting conditionals unnecessarily
5. Not covering all possible cases
</details>

**Example**

["Syntax error: `if x > 0 print('Positive')` (missing colon)", "Logical error: `if x = 5: ...` (assignment not comparison)"]

**Related resources**

- [Common Python Mistakes](https://realpython.com/python-common-mistakes/)

### 8. How can you test multiple conditions in a single 'if' statement?

**ID:** `cond-review-007`

How can you test multiple conditions in a single 'if' statement?

<details>
<summary>Show answer</summary>

Use logical operators: 'and' (both true), 'or' (either true), 'not' (inverse). Parentheses can group conditions for clarity and proper evaluation order.
</details>

**Example**

["AND: `if x > 0 and x < 10: ...`", "OR: `if x == 'yes' or x == 'y': ...`", "Combined: `if (x > 0 or y > 0) and not z: ...`"]

**Related resources**

- [Python Boolean Operations](https://docs.python.org/3/library/stdtypes.html#boolean-operations-and-or-not)

## Related Articles

- [Python if‑elif‑else Exercises – Practice Conditional Logic](/python/if-elif-else/practice-and-progress/exercises-if-elif-else)
- [Python if‑elif‑else Fill in the Blanks – Practice Conditional Logic](/python/if-elif-else/practice-and-progress/fill-blanks-if-elif-else)
- [Find and Fix Mistakes – Python if‑elif‑else Practice for Beginners](/python/if-elif-else/practice-and-progress/find-fix-mistakes-if-elif-else)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
