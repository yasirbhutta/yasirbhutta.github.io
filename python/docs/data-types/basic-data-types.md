---
layout: page
title: "Python Basic Data Types: Numbers, Strings, Booleans, and Collections"
description: "Learn Python's basic data types with clear examples of numbers, strings, booleans, lists, tuples, dictionaries, sets, and None. See how to inspect and validate values."
keywords: "Python basic data types, Python data types, int float complex, Python string type, Python bool, Python list tuple dict set, type and isinstance"
toc: toc/python.html
---

Python programs work with values such as numbers, text, and collections. Each value has a **type**, which determines what kind of value it is and which operations it supports. In Python, values are objects; variable names refer to objects rather than storing a type themselves. [1], [2]

## Table of Contents

1. [Learning objectives](#learning-objectives)
2. [Common built-in data types](#common-built-in-data-types)
3. [Numeric types](#numeric-types)
4. [Text and Boolean types](#text-and-boolean-types)
5. [Collection types](#collection-types)
6. [The None value](#the-none-value)
7. [Example 1: Inspect a student record](#example-1-inspect-a-student-record)
8. [Example 2: Check a value's type with `isinstance()`](#example-2-check-a-values-type-with-isinstance)
9. [Common mistakes](#common-mistakes)
10. [Practice questions](#practice-questions)
11. [Summary](#summary)
12. [References](#references)
13. [Related articles](#related-articles)

## Learning Objectives

After this lesson, you should be able to:

- Explain what a Python data type describes.
- Recognize common numeric, text, Boolean, and collection types.
- Use `type()` and `isinstance()` to inspect values.
- Choose a suitable type for simple application data.
- Avoid common mistakes involving `bool`, `float`, and `None`.

## Common Built-in Data Types

These are common types available in Python without importing a module. [1]

| Type | What it represents | Example | Mutable? |
| --- | --- | --- | --- |
| `int` | Whole numbers | `25`, `-4` | No |
| `float` | Floating-point numbers | `3.5`, `2e3` | No |
| `complex` | Numbers with real and imaginary parts | `3 + 2j` | No |
| `str` | Text (a sequence of Unicode code points) | `"Python"` | No |
| `bool` | A truth value: `True` or `False` | `is_registered = True` | No |
| `list` | An ordered, changeable sequence | `["CS101", "MTH101"]` | Yes |
| `tuple` | An ordered, unchangeable sequence | `("A", "B+")` | No |
| `dict` | Key-value pairs | `{"name": "Amina"}` | Yes |
| `set` | Unique values, with no indexing by position | `{"Python", "SQL"}` | Yes |
| `NoneType` | The type of the single value `None`, used for “no value” | `advisor = None` | No |

Python also has other built-in types, including `range`, `bytes`, and `frozenset`. The table focuses on types commonly used in beginner programs. A tuple is immutable, but it can contain a mutable object such as a list; in that case, the list can still change. [1], [2]

## Numeric Types

Python has three built-in numeric types. [1]

- **`int`** represents whole numbers, such as `25`, `0`, and `-4`. Python integers can grow beyond a fixed machine-word size; their practical limit is available memory. [1]
- **`float`** represents floating-point numbers, such as `3.5` and `-250.0`. Floating-point arithmetic is approximate, so some decimal fractions cannot be represented exactly. Avoid using `float` when exact decimal arithmetic is essential, such as calculating currency totals. The standard library's `decimal.Decimal` supports decimal arithmetic and is often a better fit for accounting calculations. [3], [5]
- **`complex`** represents a number with real and imaginary parts, such as `3 + 2j`. Python uses `j` for the imaginary unit. Complex numbers are useful in scientific and engineering calculations.

## Text and Boolean Types

### Text: `str`

The `str` type represents text. Write text inside single or double quotation marks. Triple quotes can represent a string that spans multiple lines. Python has no separate character type: a one-character string is still a `str`. Strings are immutable, which means an existing string cannot be changed in place. [1]

### Boolean: `bool`

The `bool` type has two values: `True` and `False`. Boolean values commonly represent the result of a comparison and control `if` statements. In Python, `bool` is a subclass of `int`, so `isinstance(True, int)` is true. Treat a Boolean as a Boolean in application logic instead of relying on its numeric behavior. [1], [4]

## Collection Types

Collections hold multiple values:

- A **list** keeps items in order and can be changed. Use one when items may be added, removed, or updated.
- A **tuple** keeps items in order and cannot be reassigned item by item after creation. Use one for a fixed group of values.
- A **dictionary** stores values under keys. It is useful when values need descriptive labels, such as a student's name and semester.
- A **set** stores unique items and supports membership checks and set operations. It has no position-based indexing, so do not access a set with an index such as `items[0]`.

## The `None` Value

`None` is Python's value for the absence of a value. Its type is `NoneType`. For example, a student record might not have an assigned advisor yet. Check for this value with `advisor is None` or `advisor is not None`.

## Example 1: Inspect a Student's Data Types

### Example: Understand the Concept

A student record uses different types for different information. A name is text, a semester is a whole number, a GPA is a decimal number, and registered courses can be stored in a list. Python's `type()` function lets us inspect the type of each value.

```python
# Store a few details about one student.
student_name = "Amina"
semester = 3
gpa = 3.74
courses = ["CS101", "MTH101"]

print(type(student_name))
print(type(semester))
print(type(gpa))
print(type(courses))
```

Expected output:

```text
str
int
float
list
```

This example demonstrates that each value has a type. Inspecting types can help when learning how data is represented or when finding a type-related programming error.

### Understand the Code: Line-by-Line Explanation

1. `# Store a few details about one student.` is a comment. Python ignores it; it gives the reader a short description.
2. `student_name = "Amina"` creates the name `student_name` and assigns it a string value. Quotation marks show that `Amina` is text.
3. `semester = 3` assigns the whole number `3` to `semester`, so its type is `int`.
4. `gpa = 3.74` assigns a number with a decimal point. Python represents this value with the `float` type.
5. `courses = ["CS101", "MTH101"]` creates a list. Square brackets hold the two course strings.
6. `type(student_name)` asks Python for the type's short name, `str`. The `print()` function displays that name. The next three `print()` statements do the same for `semester`, `gpa`, and `courses`.

Python runs the statements from top to bottom. The four values are assigned first, then their type names are printed in the same order.

### Modify the Code: Practice Exercise

Change the example above to explore more Python types. Do not replace it with an unrelated program.

- **Add a Boolean value:** Create `is_enrolled` and assign `True`. Print its type. The new output line should be `bool`.

## Example 2: Check a Value's Type with `isinstance()`

### Example: Understand the Concept

The built-in `isinstance()` function checks whether a value belongs to a particular type. For example, a program can check whether a student's age is an integer before using it. In Python, `bool` is a subclass of `int`, so `True` also passes a check for `int`. [1], [4]

```python
age = 19
is_enrolled = True

print(isinstance(age, int))
print(isinstance(age, str))
print(isinstance(is_enrolled, bool))
print(isinstance(is_enrolled, int))
```

Expected output:

```text
True
False
True
True
```

The first two checks show that `age` is an integer and is not a string. The next check confirms that `is_enrolled` is a Boolean. The final check is also `True` because `bool` is a subclass of `int`. Type checks like these can help a program understand the values it receives.

### Understand the Code: Line-by-Line Explanation

1. `age = 19` creates the name `age` and assigns it the integer value `19`.
2. `is_enrolled = True` creates another name and assigns it the Boolean value `True`.
3. `isinstance(age, int)` checks whether `age` refers to an integer. The surrounding `print()` displays the result, `True`.
4. `isinstance(age, str)` checks whether the same value is a string. It is not, so Python displays `False`.
5. `isinstance(is_enrolled, bool)` checks whether `is_enrolled` is a Boolean. It is, so Python displays `True`.
6. `isinstance(is_enrolled, int)` checks whether the Boolean value also belongs to the `int` type. It does because `bool` is a subclass of `int`, so the result is `True`.

Python runs the assignments first and then checks each value in order. `isinstance(value, type)` takes the value to check as its first argument and the type to check for as its second argument.

### Modify the Code: Practice Exercise

Make each change in the existing code. Run the program after each change and compare the type checks.

1. **Check a different integer:** Change `age` to `0`. The integer check should still display `True`.
2. **Compare a number and text:** Change `age` to `"19"`. Check it against both `int` and `str`; the first result should be `False` and the second `True`.
3. **Check another data type:** Add a variable containing a list of course names and use `isinstance()` to check whether it is a `list`. The check should display `True`.

Try other values, such as `3.5` and `False`, and predict each result before running the check.

## Common Mistakes

- **Thinking a variable has a permanent type:** A name refers to an object. Reassigning the name can make it refer to an object of another type.
- **Expecting exact decimal arithmetic from `float`:** Floating-point values are approximate. Use an appropriate decimal or integer-based representation when exact currency calculations are required.
- **Treating `bool` as an ordinary integer:** `True` and `False` have integer behavior in some contexts, but application checks should test for Boolean values intentionally.
- **Trying to change a string or tuple in place:** These types are immutable. Create a new value or use a [mutable type](/python/data-types/immutable-mutable-mutable) such as a list when updates are needed.
- **Expecting a set to keep a chosen order:** Sets are for unique membership, not position-based access.
- **Comparing with `None` using `==`:** Prefer `value is None` to test for the `None` singleton.
- **Confusing a type check with conversion:** `type(value)` and `isinstance(value, int)` inspect a value; `int(value)` attempts a conversion. Conversion rules and errors are covered in [Type Casting in Python](/python/data-types/type-casting).


## Summary

- A value's type describes the kind of value and the operations it supports.
- Common types include numbers, `str`, `bool`, lists, tuples, dictionaries, sets, and `NoneType`.
- Lists, dictionaries, and sets are mutable; numbers, strings, tuples, Boolean values, and `None` are immutable.
- `type()` reports a value's type. `isinstance()` checks type membership, including subclasses.
- Use types that reflect the data and rules in your program.

## References

[1] Python Software Foundation, “Built-in Types,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/library/stdtypes.html. [Accessed: Dec. 21, 2026].

[2] Python Software Foundation, “Objects, Values and Types,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/reference/datamodel.html#objects-values-and-types. [Accessed: Dec. 21, 2026].

[3] Python Software Foundation, “Floating-Point Arithmetic: Issues and Limitations,” *Python Tutorial*. [Online]. Available: https://docs.python.org/3/tutorial/floatingpoint.html. [Accessed: Dec. 21, 2026].

[4] Python Software Foundation, “Built-in Functions,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/library/functions.html. [Accessed: Dec. 21, 2026].

[5] Python Software Foundation, “`decimal` — Decimal fixed-point and floating-point arithmetic,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/library/decimal.html. [Accessed: Dec. 21, 2026].

## Related Articles

- [Python Variables: Assignment and Naming Rules](/python/variables/variables-basics)
- [Type Casting in Python](/python/data-types/type-casting)
- [Mutable and Immutable Data Types](/python/data-types/immutable-mutable-mutable)
- [Why Data Types Matter in Python](/python/data-types/why-use-data-types)
