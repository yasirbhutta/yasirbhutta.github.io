---
layout: page
title: "Python Data Types MCQs: Test Your Knowledge"
description: "Test your understanding of Python data types, mutability, immutability, assignment, nested values, hashability, and type checking."
keywords: "Python data types MCQs, Python mutability quiz, immutable objects, mutable objects, Python list tuple, hashable dictionary keys"
toc: toc/python.html
course: python
topic: data-types
show_toc: false
show_practice_progress: true
show_mini_project: false
---

## 1. Which built-in type represents a whole number in Python?

- A. `float`
- B. `int`
- C. `str`
- D. `list`

## 2. Which type does the value `"25"` have?

- A. `int`
- B. `float`
- C. `str`
- D. `bool`

## 3. Which built-in collection can be changed after it is created?

- A. `list`
- B. `str`
- C. `tuple`
- D. `int`

## 4. What does `isinstance(3.5, float)` return?

- A. `3.5`
- B. `"float"`
- C. `False`
- D. `True`

## 5. Which statement about a tuple is correct?

- A. A tuple stores only numbers.
- B. A tuple uses key-value pairs.
- C. A tuple is an ordered collection that cannot be changed in place.
- D. A tuple always contains exactly two values.

## 6. Which value represents the absence of a value in Python?

- A. `False`
- B. `None`
- C. `0`
- D. `""`

## 7. What does `isinstance(True, int)` return?

- A. `True`, because `bool` is a subclass of `int`.
- B. `False`, because Boolean values are not numbers.
- C. `"True"`, because the value is converted to text.
- D. A `TypeError`.

## 8. Which collection stores values under keys?

- A. `set`
- B. `tuple`
- C. `dict`
- D. `str`

## 9. Which expression correctly checks whether `advisor` is `None`?

- A. `advisor = None`
- B. `advisor == is None`
- C. `advisor is None`
- D. `type(advisor) = None`

## 10. Which statement about a set is correct?

- A. It stores unique values and does not support position-based indexing.
- B. It keeps every inserted value, including duplicates, at a numeric index.
- C. It stores each value under a separate key.
- D. It cannot be changed after creation.

## Mutable and Immutable Objects

### 11. Which statement describes a mutable object?

- A. Its value can be changed after the object is created.
- B. Its value can never be changed.
- C. It cannot be assigned to a variable.
- D. It must contain only numbers.

### 12. Which built-in type is mutable?

- A. `str`
- B. `int`
- C. `list`
- D. `tuple`

### 13. What happens when this code runs?

```python
credits = 10
credits = 20
print(credits)
```

- A. It prints `10` because integers cannot change.
- B. It prints `20`; the name is rebound to another integer value.
- C. It raises a `TypeError`.
- D. It prints `None`.

### 14. What does this code print?

```python
scores = [72, 85]
other_scores = scores
other_scores.append(91)
print(scores)
```

- A. `[72, 85]`
- B. `[91]`
- C. `[72, 85, 91]`
- D. It raises a `TypeError`.

### 15. After `second = first` when `first` is a list, what does the assignment do?

- A. It creates an independent copy of the list.
- B. It makes both names refer to the same list object.
- C. It converts the list to a tuple.
- D. It makes the list immutable.

### 16. What happens when this code runs?

```python
greeting = "Hello"
greeting[0] = "h"
```

- A. `greeting` becomes `"hello"`.
- B. The first character changes in place.
- C. It raises a `TypeError` because strings are immutable.
- D. It creates an empty string.

### 17. What does `greeting + "!"` do when `greeting` is a string?

- A. Changes the existing string in place.
- B. Produces a new string value.
- C. Changes the variable's type to `list`.
- D. Always raises an error.

### 18. Which statement about a tuple containing a list is correct?

- A. The list cannot be changed because it is inside a tuple.
- B. The tuple item cannot be replaced, but the contained list can be changed.
- C. Both the tuple and list are immutable.
- D. The tuple automatically becomes a list.

### 19. What happens when this code runs?

```python
record = ("Amina", [72, 85])
record[1].append(91)
print(record)
```

- A. It prints `('Amina', [72, 85, 91])`.
- B. It raises a `TypeError` because tuples cannot contain lists.
- C. It prints `('Amina', [72, 85])` because nested values cannot change.
- D. It prints `['Amina', 72, 85, 91]`.

### 20. Which object can be used as a dictionary key?

- A. `[1, 2]`
- B. `{1, 2}`
- C. `{"name": "Amina"}`
- D. `(1, "CS")`

### 21. Why can a list not be used as a dictionary key?

- A. Lists are mutable and unhashable.
- B. Lists can contain only strings.
- C. Dictionary keys must be integers.
- D. Lists are always empty.

### 22. Is every tuple valid as a dictionary key?

- A. Yes, because all tuples are hashable.
- B. No; a tuple containing an unhashable value such as a list is unhashable.
- C. No; tuples can never be dictionary keys.
- D. Yes, but only when the tuple has two items.

### 23. Which statement about sets is correct?

- A. Sets are mutable collections of unique hashable values and do not provide position-based indexing.
- B. Sets preserve duplicate values at numeric indexes.
- C. Sets are immutable after creation.
- D. Sets allow lists as their elements.

### 24. Which statement about `bytearray` is correct?

- A. It is an immutable sequence of text characters.
- B. It is a mutable sequence of integer byte values from 0 through 255.
- C. It stores only floating-point numbers.
- D. It is a dictionary with integer keys.

### 25. Does immutability by itself guarantee that an object or program is thread-safe?

- A. Yes, all immutable values make every operation thread-safe.
- B. No, mutability alone does not determine thread safety.
- C. Yes, but only for strings.
- D. No, immutable objects cannot be shared.

<details>
<summary>Show answers</summary>

11. A  12. C  13. B  14. C  15. B  16. C  17. B  18. B<br>
19. A  20. D  21. A  22. B  23. A  24. B  25. B

</details>

## Related Articles

- [Python Data Types Exercises: Practice with Built-In Types](/python/data-types/practice-and-progress/exercises-data-types)
- [Python Data Types Fill-in-the-Blanks Practice](/python/data-types/practice-and-progress/fill-blanks-data-types)
- [Python Data Types Debugging Exercises: Find and Fix Mistakes](/python/data-types/practice-and-progress/find-fix-mistakes-data-types)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
