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

When you assign a value, Python links the name to an object. An object is a value Python can work with, such as the number `20`, the text `"Amina"`, or a list like `["book", "pen"]`. Each object has a type that tells Python what kind of value it is and what operations it supports. You can later link a name to a different object, or use two names for the same object.[1]

### Example 1: Assigning and Reassigning Names

#### Understand

Assignment uses `=` to bind a name on the left to the result of an expression on the right. Python does not require a separate declaration first. Reassignment binds the same name to a different object; the object's type does not change. This is useful when a program's data changes, such as updating a student's status.

#### Analyze

```python
student_name = "Amina"
student_age = 20
is_enrolled = True

print(student_name)
print(student_age)
print(is_enrolled)

score = 85
score = "absent"
print(score)
print(type(score))
```

- The first three assignments bind names to a string, integer, and Boolean object.
- The first three `print()` calls display each current value.
- `score = 85` binds `score` to an integer object. The next assignment rebinds it to a string object.
- `type(score)` reports the type of the current object, which is `str`.

The values progress from `score = 85` to `score = "absent"`. The final output is:

```text
Amina
20
True
absent
<class 'str'>
```

This is dynamic typing: names can refer to objects of different types at different times. See [Dynamic Typing in Python](/python/variables/dynamic-typing).

#### Modify

Change the student's name and age, then reassign the score to a number representing a percentage. The output changes because those names now refer to different values.

```python
student_name = "Bilal"
student_age = 21
is_enrolled = True

print(student_name)
print(student_age)
print(is_enrolled)

score = 85
score = 92
print(score)
print(type(score))
```

**Output:**

```text
Bilal
21
True
92
<class 'int'>
```

The final `score` is again bound to an integer object, so `type(score)` reports `int`. Experiment by setting `is_enrolled` to `False` and observe which output changes.

## Assigning More Than One Name

### Example 2: Unpacking, Chained Assignment, and Swapping

#### Understand

Python can assign several values in one statement. *Unpacking* distributes items from an iterable across names; the counts must match. *Chained assignment* binds several names to the same right-hand object. Unpacking also lets a program swap two names without a temporary variable. These patterns are useful when reading records, handling function results, or updating two values together.

#### Analyze

```python
first_name, last_name = "Amina", "Khan"
left = right = 0

first_color, second_color = "red", "blue"
first_color, second_color = second_color, first_color

print(first_name, last_name)
print(left, right)
print(first_color, second_color)
```

- The first line unpacks two values into two names.
- The second line evaluates `0` and binds both `left` and `right` to that integer object.
- The next two lines first assign colors, then evaluate the right-hand values before rebinding the names. This swaps their references.
- The print calls display the final values.

The output is:

```text
Amina Khan
0 0
blue red
```

#### Modify

Use a tuple of coordinates as the unpacking source, change the chained starting value, and swap the coordinates:

```python
x, y = (4, 9)
left = right = 5
x, y = y, x

print(x, y)
print(left, right)
```

**Output:**

```text
9 4
5 5
```

Unpacking puts the tuple's two items into `x` and `y`, then the second assignment reverses them. Try unpacking a tuple with three values into only two names; Python raises `ValueError` because the counts do not match.

## Python Identifier Naming Rules

An *identifier* is a name used for a variable, function, class, or other program object. Identifiers are case-sensitive. A valid identifier starts with a letter or underscore, and may continue with letters, digits, or underscores. Python also allows many Unicode letters. Reserved keywords cannot be used as ordinary identifiers.[2]

| Identifier | Valid? | Reason |
| --- | --- | --- |
| `student_name` | Yes | Letters and an underscore are allowed. |
| `_total` | Yes | An identifier may start with an underscore. |
| `item2` | Yes | Digits may follow the first character. |
| `café` | Yes | Many Unicode letters are allowed. |
| `2nd_place` | No | An identifier cannot start with a digit. |
| `student name` | No | Spaces are not allowed. |
| `first-name` | No | A hyphen is an operator, not part of an identifier. |
| `class` | No | `class` is a reserved keyword. |

These are syntax rules. For readability, Python style recommends `snake_case` for variables and functions, such as `total_price` and `student_count`.

### Example 3: Checking Names and Keywords

#### Understand

The string method `isidentifier()` checks whether text has identifier syntax. The `keyword.iskeyword()` function checks whether that identifier is a reserved keyword.[3] Combining the checks is useful when validating a name supplied by a user or generated by a tool. A valid identifier can still be a keyword, so both checks matter.

#### Analyze

```python
import keyword

names = ["student_name", "_total", "item2", "2nd_place", "student name", "class"]

for name in names:
    valid_name = name.isidentifier() and not keyword.iskeyword(name)
    print(f"{name}: {'valid' if valid_name else 'invalid'}")
```

- `import keyword` makes Python's keyword-checking tools available.
- The list stores examples, including valid names, invalid syntax, and a reserved word.
- The `for` loop checks each name in turn.
- `isidentifier()` rejects invalid syntax; `not keyword.iskeyword(name)` rejects reserved words.
- The f-string prints the name and the result of both checks.

The output is:

```text
student_name: valid
_total: valid
item2: valid
2nd_place: invalid
student name: invalid
class: invalid
```

#### Modify

Replace the list with a Unicode identifier and a name that differs only by capitalization. Both Unicode letters and case-sensitive names are allowed:

```python
import keyword

names = ["café", "Age", "age"]

for name in names:
    valid_name = name.isidentifier() and not keyword.iskeyword(name)
    print(f"{name}: {'valid' if valid_name else 'invalid'}")
```

**Output:**

```text
café: valid
Age: valid
age: valid
```

`Age` and `age` are both valid but are different identifiers. Try adding `return` to the list; it will be reported as invalid because it is a keyword. Soft keywords are reserved only in particular syntax contexts and can be checked with `keyword.issoftkeyword()`.

## Inspecting Types and Object Identity

### Example 4: Using `type()` and `id()`

#### Understand

`type()` reports an object's type. `id()` returns an integer identifying that object during its lifetime.[4] Names hold references to objects; assigning one name to another does not automatically make a copy. This distinction matters with mutable data such as lists, because a change through either name is visible through the same list.

#### Analyze

```python
temperature = 22.5
first = ["book", "pen"]
second = first

print(type(temperature))
print(first is second)
print(id(first) == id(second))
```

- `temperature` refers to a floating-point object.
- `first` refers to a list object. `second = first` binds `second` to that same list, rather than creating a new list.
- `type()` reports `float`; `is` checks whether two names refer to the same object.
- The two `id()` results are equal because both calls receive the same object.

The output is:

```text
<class 'float'>
True
True
```

The `id()` value is not a portable memory address. CPython uses an object's memory address as an implementation detail, but other Python implementations need not.[4] Use `==` to compare values and `is` when identity is what you mean to test.

#### Modify

Create a separate list with the same contents. The lists compare equal by value but are different objects:

```python
first = ["book", "pen"]
second = ["book", "pen"]

print(first == second)
print(first is second)
```

**Output:**

```text
True
False
```

The modified code constructs two list objects. `==` compares their contents, while `is` checks identity. Do not compare numeric `id()` values as a substitute for value equality. Experiment by assigning `second = first` and observe how the identity result changes.

## Practical Example: Student Record

### Example 5: Calculating Courses Remaining

#### Understand

A student record can use names to keep related values clear. A calculated variable stores a result derived from other variables. This pattern is useful in student-management software, where a program may calculate remaining courses, balances, or completion progress.

#### Analyze

```python
student_name = "Amina"
course_count = 5
completed_courses = 3
remaining_courses = course_count - completed_courses

print(f"Student: {student_name}")
print(f"Courses remaining: {remaining_courses}")
```

- The first three assignments store the student's name and course counts.
- Python evaluates `course_count - completed_courses` as `5 - 3` and binds `2` to `remaining_courses`.
- The f-strings insert the current values into readable messages.

The output is:

```text
Student: Amina
Courses remaining: 2
```

#### Modify

Update the record to represent a student who has completed four of six courses:

```python
student_name = "Bilal"
course_count = 6
completed_courses = 4
remaining_courses = course_count - completed_courses

print(f"Student: {student_name}")
print(f"Courses remaining: {remaining_courses}")
```

**Output:**

```text
Student: Bilal
Courses remaining: 2
```

Changing the input values changes the calculated result while the calculation itself remains the same. For a challenge, add a `completion_percent` variable and calculate completed courses as a percentage of the total.

## Practice

### Example 6: Rectangle Calculator

#### Understand

The area of a rectangle is length multiplied by width. Its perimeter is twice the sum of its length and width. Named variables make the formulas easier to read and let a program reuse input values.

#### Analyze

```python
length = 10
width = 5

area = length * width
perimeter = 2 * (length + width)

print("Area:", area)
print("Perimeter:", perimeter)
```

- `length` and `width` store the dimensions.
- `length * width` evaluates to `50`; `2 * (length + width)` evaluates to `30`.
- The final statements print each label with its calculated value.

The output is:

```text
Area: 50
Perimeter: 30
```

#### Modify

Change the dimensions to 8 by 3. The formulas stay the same, but their results change:

```python
length = 8
width = 3

area = length * width
perimeter = 2 * (length + width)

print("Area:", area)
print("Perimeter:", perimeter)
```

**Output:**

```text
Area: 24
Perimeter: 22
```

For a further challenge, ask the user for the dimensions with `input()` and convert the answers to numbers before calculating.

### Example 7: Reassignment Changes an Object's Type

#### Understand

This example revisits reassignment and uses `type()` to observe the type of the object currently bound to a name. It helps distinguish a name from the object it refers to.

#### Analyze

```python
value = 10
print(type(value))

value = "ten"
print(type(value))
```

- `value = 10` binds the name to an integer; the first `type()` call reports `int`.
- `value = "ten"` rebinds the name to a string; the second call reports `str`.
- The first integer object is not converted into a string. The name now refers to a different object.

The output is:

```text
<class 'int'>
<class 'str'>
```

#### Modify

Reassign the name to a floating-point value instead. The second type is now `float`:

```python
value = 10
print(type(value))

value = 10.5
print(type(value))
```

**Output:**

```text
<class 'int'>
<class 'float'>
```

The name is rebound from an integer object to a float object. Try a Boolean value as another variation.

## Common Mistakes

- **Using `=` as a comparison:** `score = 10` assigns a value. Use `score == 10` to compare values.
- **Starting a name with a digit:** use `place_2`, not `2nd_place`.
- **Putting spaces or hyphens in names:** use `student_name`, not `student name` or `student-name`.
- **Using a reserved keyword:** choose `class_name` instead of `class`.
- **Assuming assignment copies an object:** `second = first` binds another name to the same object. This is especially important for mutable objects such as lists.
- **Calling `id()` a memory address:** that description is specific to CPython, not a guarantee for every Python implementation.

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
