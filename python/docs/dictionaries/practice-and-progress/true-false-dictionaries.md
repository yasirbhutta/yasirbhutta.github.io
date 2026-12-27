---
layout: page
title: "Python Dictionaries True/False Questions – Practice and Test Your Knowledge"
description: "Test your understanding of Python dictionaries with these true/false questions. Practice key concepts like key-value pairs, dictionary methods, and data manipulation to strengthen your Python programming skills. Ideal for beginners and students preparing for exams or interviews."
keywords: "Python dictionaries true false questions, Python dictionary quiz, Python dictionaries practice, Python dictionary methods, Python key-value pairs, Python programming exercises, beginner Python dictionaries, Python coding practice, Python interview questions, Python"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "dictionaries"
course: "python"
prev: /python/dictionaries/
next: /python/dictionaries/practice-and-progress/fill-blanks-dictionaries
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Dictionaries
url: /python/dictionaries/
---


## True False

### 1. Dictionary keys must be immutable data types.

**ID:** `dict-tf-001`

Dictionary keys must be immutable data types.

<details>
<summary>Show answer</summary>

True

Dictionary keys must be hashable (immutable) types like strings, numbers, or tuples. This is because Python uses the key's hash value for quick lookups.
</details>

**Difficulty:** easy

### 2. Dictionaries maintain insertion order in all versions of Python.

**ID:** `dict-tf-002`

Dictionaries maintain insertion order in all versions of Python.

<details>
<summary>Show answer</summary>

False

Dictionaries only maintain insertion order in Python 3.7+. In earlier versions, dictionaries were unordered.
</details>

**Difficulty:** easy

### 3. The values in a dictionary can be of any data type.

**ID:** `dict-tf-003`

The values in a dictionary can be of any data type.

<details>
<summary>Show answer</summary>

True

While keys must be immutable, values can be any Python object - lists, dictionaries, functions, etc.
</details>

**Difficulty:** easy

### 4. The get() method raises a KeyError if the key doesn't exist.

**ID:** `dict-tf-004`

The get() method raises a KeyError if the key doesn't exist.

<details>
<summary>Show answer</summary>

False

The get() method returns None (or a specified default) if the key doesn't exist, unlike direct access with square brackets which raises KeyError.
</details>

**Difficulty:** medium

### 5. You can use lists as dictionary keys.

**ID:** `dict-tf-005`

You can use lists as dictionary keys.

<details>
<summary>Show answer</summary>

False

Lists are mutable and cannot be used as dictionary keys. However, you can use tuples as keys since they're immutable.
</details>

**Difficulty:** medium

### 6. The update() method completely replaces the existing dictionary with the new one.

**ID:** `dict-tf-006`

The update() method completely replaces the existing dictionary with the new one.

<details>
<summary>Show answer</summary>

False

update() merges the new dictionary into the existing one, adding new keys and updating values for existing keys.
</details>

**Difficulty:** medium

### 7. Dictionary comprehensions can only be used with numeric keys.

**ID:** `dict-tf-007`

Dictionary comprehensions can only be used with numeric keys.

<details>
<summary>Show answer</summary>

False

Dictionary comprehensions can use any valid key-value pairs, not just numeric keys. For example: {str(x): x**2 for x in range(5)}
</details>

**Difficulty:** hard

### 8. The popitem() method removes a random item in Python versions before 3.7.

**ID:** `dict-tf-008`

The popitem() method removes a random item in Python versions before 3.7.

<details>
<summary>Show answer</summary>

True

Before Python 3.7 (when dictionaries became ordered), popitem() would remove an arbitrary item. Now it removes the last inserted item.
</details>

**Difficulty:** hard

### 9. You can nest dictionaries inside other dictionaries.

**ID:** `dict-tf-009`

You can nest dictionaries inside other dictionaries.

<details>
<summary>Show answer</summary>

True

Dictionaries can contain other dictionaries as values, allowing for complex nested data structures.
</details>

**Difficulty:** easy

### 10. The in operator checks for both keys and values in a dictionary.

**ID:** `dict-tf-010`

The in operator checks for both keys and values in a dictionary.

<details>
<summary>Show answer</summary>

False

The in operator only checks for keys in a dictionary. To check for values, you need to use the values() method (value in my_dict.values()).
</details>

**Difficulty:** medium

## Related Articles

- [Python Dictionaries Exercises – Practice Problems and Solutions for Beginners](/python/dictionaries/practice-and-progress/exercises-dictionaries)
- [Python Dictionaries Fill in the Blanks – Interactive Exercises for Beginners](/python/dictionaries/practice-and-progress/fill-blanks-dictionaries)
- [Python Dictionaries Debugging – Find and Fix Mistakes Exercises for Beginners](/python/dictionaries/practice-and-progress/find-fix-mistakes-dictionaries)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
