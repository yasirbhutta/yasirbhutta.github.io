---
layout: page
title: "Find & Fix Variable Mistakes in Python | Practice & Progress"
description: "Sharpen your Python debugging skills with ‘Find & Fix’ exercises for variable mistakes—naming errors, assignment issues, scope bugs—perfect for hands-on learning!."
keywords: "python find fix mistakes variables, python variable debugging, fix variable errors python, python variable mistakes practice, python debugging exercises, python variables find fix, python variable error quiz, python variables bug fix, debug python variables, python coding exercises variables"
author: Muhammad Yasir Bhutta
course: python
topic: variables
show_toc: false
toc: toc/python.html
show_practice_progress: true
show_mini_project: false
prev: /python/variables/practice-and-progress/fill-blanks-variables
next: /python/variables/practice-and-progress/mcqs-variables
breadcrumb: 
- title: Variables
url: /python/variables/
---


## Find Fix Mistakes

### 1. Fix the invalid variable name:

**ID:** `var-fix-001`

Fix the invalid variable name:

```python
global-var = 10
print(global-var)
```

**Issue to find:** Hyphens are interpreted as subtraction operators.

**Hint:** Python variable names cannot contain hyphens.

<details>
<summary>Show answer</summary>

```python
global_var = 10
print(global_var)
```
</details>

**Difficulty:** easy

### 2. Fix the variable assignment error:

**ID:** `var-fix-002`

Fix the variable assignment error:

```python
print(message)
message = "Hello"
```

**Issue to find:** Trying to access `message` before assignment.

**Hint:** Variables must be defined before use.

<details>
<summary>Show answer</summary>

```python
message = "Hello"
print(message)
```
</details>

**Difficulty:** easy

### 3. Fix the type confusion bug:

**ID:** `dyn-fix-001`

Fix the type confusion bug:

```python
price = "10"
total = price * 2
print(total)  # Outputs "1010" (unexpected)
```

**Issue to find:** Dynamic typing allows the operation but produces undesired string concatenation.

**Hint:** Strings and numbers behave differently with `*`.

<details>
<summary>Show answer</summary>

```python
price = 10  # or int("10")
total = price * 2
print(total)  # Outputs 20
```
</details>

**Difficulty:** medium

### 4. Fix the dynamic typing pitfall:

**ID:** `dyn-fix-002`

Fix the dynamic typing pitfall:

```python
def add(a, b):
    return a + b

print(add(5, 3))     # 8
print(add("5", "3")) # "53" (unexpected for numbers)
```

**Issue to find:** Function works differently with strings vs numbers.

**Hint:** The `+` operator has different behaviors per type.

<details>
<summary>Show answer</summary>

```python
def add(a, b):
    return int(a) + int(b)
```
</details>

**Difficulty:** hard

### 5. Fix the None comparison:

**ID:** `none-fix-001`

Fix the None comparison:

```python
result = None
if result == None:  # Works but non-idiomatic
    print("Empty")
```

**Issue to find:** Should use identity comparison (`is`) for `None`.

**Hint:** Python has a dedicated operator for `None` checks.

<details>
<summary>Show answer</summary>

```python
result = None
if result is None:
    print("Empty")
```
</details>

**Difficulty:** easy

### 6. Fix the None-related crash:

**ID:** `none-fix-002`

Fix the None-related crash:

```python
def get_user():
    return None

user = get_user()
print(user.upper())  # AttributeError
```

**Issue to find:** Attempting to call `.upper()` on a `None` value.

**Hint:** Methods can't be called on `None`.

<details>
<summary>Show answer</summary>

```python
def get_user():
    return None

user = get_user()
if user is not None:
    print(user.upper())
else:
    print("No user found")
```
</details>

**Difficulty:** medium

## Related Articles

- [Python Variable Exercises | Hands-On Practice & Progress](/python/variables/practice-and-progress/exercises-variables)
- [Fill-in-the-Blanks Variables in Python | Practice & Progress](/python/variables/practice-and-progress/fill-blanks-variables)
- [Python Variables MCQs | Multiple Choice Practice & Progress](/python/variables/practice-and-progress/mcqs-variables)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
