---
layout: page
title: "True vs False in Python Variables | Practice & Progress Guide"
description: "Master Python boolean variables with hands‑on exercises! Learn how to use True and False, explore type() and id(), and test your understanding with self‑grading practice questions."
keywords: "python true false variables, boolean variables python, python practice true false, type() id() python boolean, python beginners practice, true and false in python, python boolean exercises, python variable quiz, python variable practice, python boolean logic"
author: Muhammad Yasir Bhutta
course: python
topic: variables
show_toc: false
toc: toc/python.html
show_practice_progress: false
show_mini_project: false
prev: /python/variables/
next: /python/variables/practice-and-progress/mcqs-variables
breadcrumb: 
- title: Variables
url: /python/variables/
---


## True False

### 1. Variable names in Python are case-sensitive.

**ID:** `var-tf-001`

Variable names in Python are case-sensitive.

<details>
<summary>Show answer</summary>

True

Python treats uppercase and lowercase letters as distinct (e.g., `myVar` and `myvar` are different variables).
</details>

**Difficulty:** easy

### 2. In Python, variables must be declared with a specific data type before they can be used.

**ID:** `var-tf-002`

In Python, variables must be declared with a specific data type before they can be used.

<details>
<summary>Show answer</summary>

False

Python uses dynamic typing - variables are created when first assigned a value, without explicit type declaration.
</details>

**Difficulty:** easy

### 3. The statement `x = 5` both creates the variable x and assigns it the value 5.

**ID:** `var-tf-003`

The statement `x = 5` both creates the variable x and assigns it the value 5.

<details>
<summary>Show answer</summary>

True

In Python, assignment to a new variable name automatically creates that variable.
</details>

**Difficulty:** easy

### 4. Python variable names can start with a number.

**ID:** `var-tf-001`

Python variable names can start with a number.

<details>
<summary>Show answer</summary>

False

Variable names must start with a letter (a-z, A-Z) or underscore (_).
</details>

**Difficulty:** easy

### 5. `x = y = 5` is a valid way to assign the same value to multiple variables.

**ID:** `var-tf-002`

`x = y = 5` is a valid way to assign the same value to multiple variables.

<details>
<summary>Show answer</summary>

True

Python allows chained assignments in a single line.
</details>

**Difficulty:** easy

### 6. Variables must be explicitly deleted using `del` to free memory.

**ID:** `var-tf-003`

Variables must be explicitly deleted using `del` to free memory.

<details>
<summary>Show answer</summary>

False

Python's garbage collector automatically handles memory management.
</details>

**Difficulty:** easy

### 7. Python is a statically typed language.

**ID:** `var-tf-004`

Python is a statically typed language.

<details>
<summary>Show answer</summary>

False

Python is dynamically typed - variable types are checked at runtime.
</details>

**Difficulty:** medium

### 8. A variable can hold an integer first, then a string later in the same program.

**ID:** `var-tf-005`

A variable can hold an integer first, then a string later in the same program.

<details>
<summary>Show answer</summary>

True

Dynamic typing allows variables to change types during execution.
</details>

**Difficulty:** medium

### 9. `type()` function returns the current type of a variable.

**ID:** `var-tf-006`

`type()` function returns the current type of a variable.

<details>
<summary>Show answer</summary>

True

`type(x)` shows the type of object `x` currently references.
</details>

**Difficulty:** medium

### 10. `None` is the same as `False` in Python.

**ID:** `var-tf-007`

`None` is the same as `False` in Python.

<details>
<summary>Show answer</summary>

False

`None` is a distinct object representing 'no value', while `False` is a boolean.
</details>

**Difficulty:** easy

### 11. A function without a `return` statement returns `None`.

**ID:** `var-tf-008`

A function without a `return` statement returns `None`.

<details>
<summary>Show answer</summary>

True

Python functions implicitly return `None` if no return statement exists.
</details>

**Difficulty:** medium

### 12. `None` occupies zero bytes in memory.

**ID:** `var-tf-009`

`None` occupies zero bytes in memory.

<details>
<summary>Show answer</summary>

False

`None` is a singleton object that does occupy memory (like any Python object).
</details>

**Difficulty:** hard

### 13. `x = None` is equivalent to not defining `x` at all.

**ID:** `var-tf-010`

`x = None` is equivalent to not defining `x` at all.

<details>
<summary>Show answer</summary>

False

`x = None` creates a variable bound to the `None` object, while an undefined variable raises a `NameError`.
</details>

**Difficulty:** medium

### 14. In Python, `a = b` creates a copy of `b`'s value.

**ID:** `var-tf-011`

In Python, `a = b` creates a copy of `b`'s value.

<details>
<summary>Show answer</summary>

False

Assignment creates a new reference to the same object (aliasing), not a copy.
</details>

**Difficulty:** medium

### 15. `None` can be used as a dictionary key.

**ID:** `var-tf-012`

`None` can be used as a dictionary key.

<details>
<summary>Show answer</summary>

True

`None` is hashable and can be used as a key, unlike mutable objects.
</details>

**Difficulty:** hard

## Related Articles

- [Python Variable Exercises | Hands-On Practice & Progress](/python/variables/practice-and-progress/exercises-variables)
- [Fill-in-the-Blanks Variables in Python | Practice & Progress](/python/variables/practice-and-progress/fill-blanks-variables)
- [Find & Fix Variable Mistakes in Python | Practice & Progress](/python/variables/practice-and-progress/find-fix-mistakes-variables)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
