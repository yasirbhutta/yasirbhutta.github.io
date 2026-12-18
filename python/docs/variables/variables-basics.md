---
layout: page
title: "Python Variables: Assignment, Naming Rules, and Examples"
description: "Learn how Python variables bind names to objects, assign and reassign values, follow identifier rules, and use clear names in practical beginner examples."
keywords: Python variables, Python variable assignment, Python naming rules, Python identifiers, Python keywords, variable reassignment Python, Python beginner tutorial, Python variable examples
toc: toc/python.html
course: python
topic: variables
prev: /python/docs/variables/
next: /python/docs/variables/dynamic-typing.html
breadcrumb: 
- title: Variables
url: /python/docs/variables/
---

## What You Will Learn

After this lesson, you will be able to:

- Explain what a variable name refers to in Python.
- Assign, reassign, and unpack values.
- Choose valid, readable identifiers.
- Check whether a word is a Python keyword.
- Use `type()` and `id()` without confusing object identity with a memory address.

**Prerequisites:** You should be able to run a short Python program and recognize basic values such as integers, strings, and Boolean values.

## How Variables Work

In Python, an assignment binds a name to an object. The name is not a box that permanently contains a value: a name can be rebound to another object, and more than one name can refer to the same object.[1]

```python
student_name = "Amina"
student_age = 20
is_enrolled = True

print(student_name)
print(student_age)
print(is_enrolled)
```

**Output:**

```text
Amina
20
True
```

The assignment operator `=` evaluates the expression on its right and binds the result to the name on its left. It does not mean “is equal to” as it does in a mathematical equation.

Python does not require a separate variable declaration before assignment. The object has a type; a name can later refer to an object of another type. This behavior is part of Python's dynamic typing and is covered in [Dynamic Typing](/python/variables/dynamic-typing).

```python
score = 85        # score refers to an integer object
score = "absent"  # now score refers to a string object

print(score)
print(type(score))
```

**Output:**

```text
absent
<class 'str'>
```

## Assigning More Than One Name

Python supports multiple assignment. In unpacking, the number of values must match the number of target names:

```python
first_name, last_name = "Amina", "Khan"
print(first_name)
print(last_name)
```

You can also bind several names to the same object with chained assignment:

```python
left = right = 0
print(left, right)
```

**Output:**

```text
Amina
Khan
0 0
```

Tuple unpacking makes it possible to swap two names without a temporary variable:

```python
first, second = "red", "blue"
first, second = second, first
print(first, second)
```

**Output:**

```text
blue red
```

## Python Identifier Naming Rules

An identifier is a name used for a variable, function, class, or other program object. Python identifiers are case-sensitive. A valid identifier starts with a letter or underscore, and can continue with letters, digits, and underscores. Python also permits many Unicode letters. A name cannot be a reserved keyword.[2]

| Valid identifier | Why it is valid |
| --- | --- |
| `student_name` | Uses letters and an underscore |
| `_total` | May begin with an underscore |
| `item2` | Digits may appear after the first character |
| `café` | Unicode letters are allowed |

| Invalid identifier | Why it is invalid |
| --- | --- |
| `2nd_place` | Starts with a digit |
| `student name` | Contains a space |
| `first-name` | A hyphen is not allowed in an identifier |
| `class` | `class` is a reserved keyword |

These naming rules describe what Python accepts. For readability, follow the Python style convention of using `snake_case` for variable and function names, such as `total_price` and `student_count`.

### Check Reserved Keywords

Reserved keywords have a defined role in Python syntax, so they cannot be used as ordinary identifiers. Rather than memorizing a fixed count that can change between Python versions, inspect the interpreter you are using with the `keyword` module.[3]

```python
import keyword

print(keyword.iskeyword("class"))
print(keyword.iskeyword("student_name"))
```

**Output:**

```text
True
False
```

Some words are *soft keywords*: they act like keywords only in specific syntax contexts. The `keyword.issoftkeyword()` function can check those separately. Avoid naming variables after syntax words when it could make code harder to understand.

## `type()` and `id()`

Use `type()` to inspect an object's type:

```python
temperature = 22.5
print(type(temperature))
```

**Output:**

```text
<class 'float'>
```

The built-in `id()` function returns an integer identifying an object during that object's lifetime. It is **not generally a portable memory address**; CPython uses the object's memory address as its `id()` implementation detail.[4]

```python
first = ["book", "pen"]
second = first

print(first is second)
print(id(first) == id(second))
```

**Output:**

```text
True
True
```

Here, both names refer to the same list object. Do not rely on two separately created values having the same `id()`, and do not use `id()` to test whether values are equal. Use `==` to compare values and `is` when object identity is what you need to check.

## Practical Example: Student Record

Variables make it possible to calculate and display values from a record:

```python
student_name = "Amina"
course_count = 5
completed_courses = 3
remaining_courses = course_count - completed_courses

print(f"Student: {student_name}")
print(f"Courses remaining: {remaining_courses}")
```

**Output:**

```text
Student: Amina
Courses remaining: 2
```

The same pattern is used in student-management software to keep related information under clear names and calculate values for reports.

## Common Mistakes

- **Using `=` as a comparison:** `score = 10` assigns a value. Use `score == 10` to compare values.
- **Starting a name with a digit:** use `place_2`, not `2nd_place`.
- **Putting spaces or hyphens in names:** use `student_name`, not `student name` or `student-name`.
- **Using a reserved keyword:** choose `class_name` instead of `class`.
- **Assuming assignment copies an object:** `second = first` binds another name to the same object. This is especially important for mutable objects such as lists.
- **Calling `id()` a memory address:** that description is specific to CPython, not a guarantee for every Python implementation.

## Practice

### Task 1: Rectangle Calculator

Given `length = 10` and `width = 5`, calculate and print the rectangle's area and perimeter. Use the formulas `length * width` and `2 * (length + width)`.

<details>
<summary>Show one solution</summary>

```python
length = 10
width = 5

area = length * width
perimeter = 2 * (length + width)

print("Area:", area)
print("Perimeter:", perimeter)
```

Output:

```text
Area: 50
Perimeter: 30
```
</details>

### Task 2: Choose Valid Names

Which of these are valid Python identifiers: `user_name`, `3rd_place`, `return`, `_price`, and `my-var`? Explain why each invalid name fails.

<details>
<summary>Show the answer</summary>

`user_name` and `_price` are valid. `3rd_place` starts with a digit, `return` is a reserved keyword, and `my-var` contains a hyphen.
</details>

### Task 3: Reassignment and Type

Predict the output before running this code:

```python
value = 10
print(type(value))

value = "ten"
print(type(value))
```

The name `value` is rebound to a string object, so the second call reports `str`.

## Summary

- Assignment binds a name to an object; assigning to the name again rebinds it.
- Python does not require a separate declaration for a name before assignment.
- Identifiers cannot start with a digit or be reserved keywords. Use descriptive `snake_case` names for readability.
- `type()` reports an object's type. `id()` reports an identity value, not a portable memory address.

## Related Articles

- [Dynamic Typing in Python](/python/variables/dynamic-typing)
- [None and Constants in Python](/python/variables/none-constant)
- [Python Variable Exercises](/python/variables/practice-and-progress/exercises-variables)

## References

1. Python Software Foundation, “Assignment statements,” *The Python Language Reference*. [Online]. Available: [https://docs.python.org/3/reference/simple_stmts.html#assignment-statements](https://docs.python.org/3/reference/simple_stmts.html#assignment-statements). Accessed: Dec. 18, 2026.
2. Python Software Foundation, “Identifiers and keywords,” *The Python Language Reference*. [Online]. Available: [https://docs.python.org/3/reference/lexical_analysis.html#names-identifiers-and-keywords](https://docs.python.org/3/reference/lexical_analysis.html#names-identifiers-and-keywords). Accessed: Dec. 18, 2026.
3. Python Software Foundation, “`keyword` — Testing for Python keywords,” *Python 3 Library Reference*. [Online]. Available: [https://docs.python.org/3/library/keyword.html](https://docs.python.org/3/library/keyword.html). Accessed: Dec. 18, 2026.
4. Python Software Foundation, “Built-in Functions: `id()`,” *Python 3 Library Reference*. [Online]. Available: [https://docs.python.org/3/library/functions.html#id](https://docs.python.org/3/library/functions.html#id). Accessed: Dec. 18, 2026.
