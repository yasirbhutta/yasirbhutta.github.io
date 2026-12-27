---
layout: page
title: "Python Mutable vs Immutable Objects: Types and Examples"
description: "Learn how Python mutable and immutable objects behave, how assignment and nested values work, and how lists, dictionaries, sets, strings, and tuples differ."
keywords: "Python mutable vs immutable, mutable objects in Python, immutable objects in Python, Python object mutability, list vs tuple, Python assignment, hashable dictionary keys"
---

## Table of Contents
- [Mutable and immutable objects](#mutable-and-immutable-objects)
- [Common mutable data types](#common-mutable-data-types)
- [Common immutable data types](#common-immutable-data-types)
- [Why mutability matters](#why-mutability-matters)
- [Summary](#summary)
- [References](#references)
- [Related articles](#related-articles)

## Mutable and immutable objects

In Python, a variable name points to an object. An object has a **type**, which tells Python what kind of data it holds and what you can do with it. It also has a **value**, which is the data itself. An object is **mutable** if its value can be changed. An object is **immutable** if its value cannot be changed after it is created [1].

An assignment makes a name point to an object. Assigning a new value to a name changes what the name points to; it does not change the old object. For example, after `number = 20`, the name `number` refers to the value `20`. Python may reuse an object or create another one, so programs should not depend on which happens.

| Feature | Immutable object | Mutable object |
|---|---|---|
| Value after creation | Cannot be changed | Can be changed |
| Typical operation | An operation that produces a different value returns a result; the original value stays unchanged | Some operations change the existing object in place |
| Assignment | A name can be rebound to another object | Multiple names can refer to the same object, so a change through one name is visible through the other |
| Examples | `int`, `float`, `bool`, `str`, `tuple`, `frozenset` | `list`, `dict`, `set`, `bytearray` |

Mutability alone does not guarantee thread safety. Shared mutable state may need synchronization, and immutable values do not make every surrounding operation or object safe for concurrent use.

## Common mutable data types

Lists, dictionaries, sets, and bytearrays support in-place changes. Each example shows the operation, the resulting output, an explanation, and practice tasks.

### List: add an item

#### Example: Understand the Concept

Use a list when a collection needs to grow or change. `append` adds one item to the existing list.

```python
scores = [72, 85, 91]
scores.append(88)
print(scores)
```

Expected output:

```text
[72, 85, 91, 88]
```

#### Understand the Code: Line-by-Line Explanation

1. `scores = ...` creates a list object and binds the name `scores` to it.
2. `scores.append(88)` adds `88` to that list in place. The list's value changes.
3. `print(scores)` displays the list after the change.

### Dictionary: add a key-value pair

#### Example: Understand the Concept

A dictionary stores values under keys. Use one to look up a student's record by a label such as `name` or `credits`.

```python
student = {"name": "Amina", "credits": 15}
student["semester"] = 2
print(student)
```

Expected output:

```text
{'name': 'Amina', 'credits': 15, 'semester': 2}
```

#### Understand the Code: Line-by-Line Explanation

1. The first line creates a dictionary with two string keys and their values.
2. The second line assigns `2` to the key `"semester"`. Since that key was absent, it is added to the same dictionary.
3. `print` displays the current dictionary. In current Python versions, dictionaries preserve insertion order [2].

### Set: add a unique item

#### Example: Understand the Concept

A set stores unique hashable values and is useful when membership and removing duplicates matter. Sets do not promise an order for display [2].

```python
course_codes = {"CS101", "IT102"}
course_codes.add("CS201")
print("CS201" in course_codes)
```

Expected output:

```text
True
```

#### Understand the Code: Line-by-Line Explanation

1. The first line creates a set containing two course codes.
2. `.add("CS201")` inserts the value into the existing set. If it were already present, the set would still contain only one copy.
3. The `in` operator checks membership and produces the Boolean value `True`; `print` displays it.

### Bytearray: change a byte

#### Example: Understand the Concept

`bytearray` is a mutable sequence of integers from 0 through 255. It is useful when byte data needs to be edited. The byte value `72` represents the character `H` in ASCII and UTF-8 [2].

```python
message = bytearray(b"hello")
message[0] = 72
print(message.decode("utf-8"))
```

Expected output:

```text
Hello
```

#### Understand the Code: Line-by-Line Explanation

1. `bytearray(b"hello")` creates a mutable byte sequence from the bytes literal.
2. `message[0] = 72` replaces the byte at index zero. Indexes start at zero, so this changes the first byte from the value for `h` to the value for `H`.
3. `.decode("utf-8")` converts the bytes into text, and `print` displays it.

## Common immutable data types

Integers, floating-point numbers, Boolean values, strings, tuples, and frozensets are immutable. An operation can produce a value that differs from the original, while names can be rebound to refer to other objects.

### Integer: rebind a name

#### Example: Understand the Concept

An integer's value cannot be changed in place. Assignment can bind the same name to a different integer value. The code does not depend on whether the implementation reuses or allocates an object.

```python
credits = 10
print(credits)

credits = 20
print(credits)
```

Expected output:

```text
10
20
```

#### Understand the Code: Line-by-Line Explanation

1. `credits = 10` binds `credits` to the integer value `10`.
2. The first `print` displays the value currently referred to by `credits`.
3. `credits = 20` rebinds the name to the integer value `20`; it does not mutate the integer `10`.
4. The final `print` displays `20`.

### String: create a changed value

#### Example: Understand the Concept

Strings are immutable sequences of characters. Concatenation produces a combined string value; it does not edit the existing string in place.

```python
greeting = "Hello"
updated_greeting = greeting + " students"
print(greeting)
print(updated_greeting)
```

Expected output:

```text
Hello
Hello students
```

#### Understand the Code: Line-by-Line Explanation

1. The first line binds `greeting` to the string `"Hello"`.
2. `+` combines the two string values and binds the result to `updated_greeting`. `greeting` remains unchanged.
3. The first print shows the original value.
4. The second print shows the combined value.

### Tuple: fixed sequence with a nested mutable value

#### Example: Understand the Concept

A tuple's item references cannot be replaced, but an item that refers to a mutable object can still be changed. This distinction is useful when a record's structure should stay fixed while one contained collection can change.

```python
student_record = ("Amina", [72, 85])
student_record[1].append(91)
print(student_record)

try:
    student_record[0] = "Sara"
except TypeError:
    print("The tuple item cannot be reassigned")
```

Expected output:

```text
('Amina', [72, 85, 91])
The tuple item cannot be reassigned
```

#### Understand the Code: Line-by-Line Explanation

1. The tuple contains a string and a list. The tuple itself is immutable, but the list is mutable.
2. Index `1` refers to the list. Calling `append` changes that list object, so its updated contents appear inside the tuple.
3. `print` displays the tuple and the changed nested list.
4. The assignment in the `try` block attempts to replace the item at index `0`. Tuple item assignment raises `TypeError`.
5. The `except` block handles that error and prints a short message.

### Hashable values and dictionary keys

Immutable built-in types such as `int`, `str`, and tuples whose elements are all hashable can be dictionary keys. Immutability alone is not enough: a tuple containing a list is not hashable, because lists are mutable [1][3].

## Why mutability matters

When two names refer to the same mutable object, changing the object through either name is visible through both. This can matter when functions receive lists or dictionaries. For example, a function that appends to a list changes the caller's list. When a function rebinds its local parameter, that alone does not rebind the caller's name.

Choose a mutable type when the data needs in-place updates. Choose an immutable type when a fixed value is useful, such as a string label or a tuple of fixed fields. For dictionary keys, check hashability rather than assuming every immutable object is suitable [3].

## Summary

- A name refers to an object; assignment binds or rebinds a name.
- Mutable objects can change their value in place. Immutable objects cannot.
- Lists, dictionaries, sets, and bytearrays are common mutable types.
- Integers, strings, tuples, and frozensets are common immutable types.
- A tuple can contain a mutable object, and that contained object can still change.
- A dictionary key must be hashable; not every immutable value is hashable.
- Mutability by itself does not determine thread safety.

## Related articles

- [Python basic data types](/python/data-types/basic-data-types)
- [Type hints in Python](/python/data-types/type-hints)
  
## References

[1] Python Software Foundation, “Data model: Objects, values and types,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/reference/datamodel.html#objects-values-and-types. [Accessed: Dec. 22, 2026].

[2] Python Software Foundation, “Built-in Types,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/library/stdtypes.html. [Accessed: Dec. 22, 2026].

[3] Python Software Foundation, “Hashable,” *Python Glossary*. [Online]. Available: https://docs.python.org/3/glossary.html#term-hashable. [Accessed: Dec. 22, 2026].


