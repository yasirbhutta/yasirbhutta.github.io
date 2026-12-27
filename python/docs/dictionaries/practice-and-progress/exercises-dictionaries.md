---
layout: page
title: "Python Dictionaries Exercises – Practice Problems and Solutions for Beginners"
description: "Sharpen your Python skills with beginner-friendly dictionaries exercises. Practice key-value operations, dictionary methods, and data manipulation with interactive problems and solutions. Perfect for students and developers learning Python dictionaries."
keywords: "Python dictionaries exercises, Python dictionary practice, Python dictionary problems, Python dictionary solutions, learn Python dictionaries, Python key-value pairs, Python dictionary methods, Python programming exercises, beginner Python dictionaries"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: dictionaries
course: python
prev: "/python/dictionaries/practice-and-progress/find-fix-mistakes-dictionaries"
next: "/python/dictionaries/practice-and-progress/mini-projects-dictionaries"
show_practice_progress: true
show_mini_project:
show_toc: true
breadcrumb:
- title: Dictionaries
url: "/python/dictionaries/"
---

## Coding Exercises

Complete these exercises to practise the dictionaries topic. Follow each task's requirements and match the expected output.

### 1. Word Frequency Counter

**Exercise ID:** `py-ce-dict-001`

Write a function that takes a string and returns a dictionary
where keys are words and values are their counts in the string.

**Requirements**

- Convert string to lowercase
- Ignore punctuation
- Return the dictionary sorted alphabetically by keys

**Input**

```text
"Hello hello world! Python is great. Python is fun."
```

**Expected output**

```text
{'fun': 1, 'great': 1, 'hello': 2, 'is': 2, 'python': 2, 'world': 1}
```

**Hint**

Use str.lower(), str.split(), and dictionary get() method with default

**Difficulty:** easy

**Further reading:** [Python Dictionaries Documentation](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)

### 2. Dictionary Merger

**Exercise ID:** `py-ce-dict-002`

Write a function that takes two dictionaries and returns a new dictionary
that combines them. If keys overlap, values from the second dictionary should be kept.

**Requirements**

- Create a new dictionary (don't modify originals)
- Handle overlapping keys
- Use dictionary methods

**Input**

```text
{'a': 1, 'b': 2}, {'b': 3, 'c': 4}
```

**Expected output**

```text
{'a': 1, 'b': 3, 'c': 4}
```

**Hint**

Consider using dictionary copy() and update() methods

**Difficulty:** medium

**Further reading:** [Dictionary update() method](https://docs.python.org/3/library/stdtypes.html#dict.update)

### 3. Invert Dictionary

**Exercise ID:** `py-ce-dict-003`

Write a function that takes a dictionary and returns a new dictionary
where keys and values are swapped. Handle duplicate values by storing
inverted values as lists.

**Requirements**

- Handle duplicate values by creating lists
- Return empty dictionary if input is empty
- Handle non-unique values correctly

**Input**

```text
{'apple': 'fruit', 'banana': 'fruit', 'carrot': 'vegetable'}
```

**Expected output**

```text
{'fruit': ['apple', 'banana'], 'vegetable': ['carrot']}
```

**Hint**

Check if value exists in new dict before adding, handle list creation

**Difficulty:** hard

**Further reading:** [Dictionary Comprehensions](https://www.python.org/dev/peps/pep-0274/)

### 4. Dictionary Filter

**Exercise ID:** `py-ce-dict-004`

Write a function that filters a dictionary based on key-value conditions.
Return a new dictionary with items where the value is greater than the threshold.

**Requirements**

- Take dictionary and threshold as parameters
- Return new dictionary
- Use dictionary comprehension

**Input**

```text
{'a': 5, 'b': 12, 'c': 3, 'd': 8}, 7
```

**Expected output**

```text
{'b': 12, 'd': 8}
```

**Hint**

Dictionary comprehension can include conditional

**Difficulty:** medium

**Further reading:** [Dictionary Comprehensions](https://realpython.com/iterate-through-dictionary-python/#using-comprehensions)

### 5. Nested Dictionary Access

**Exercise ID:** `py-ce-dict-005`

Write a function that safely accesses a value in a nested dictionary
using a list of keys. Return None if any key doesn't exist.

**Requirements**

- Handle arbitrary depth of nesting
- Return None for missing keys at any level
- Use recursion or iterative approach

**Input**

```text
{'a': {'b': {'c': 42}}}, ['a', 'b', 'c']
```

**Expected output**

```text
42
```

**Hint**

Use get() method with default for safe access

**Difficulty:** hard

**Further reading:** [Recursive Dictionary Access](https://realpython.com/python-recursion/)

## Related Articles

- [Python Dictionaries Fill in the Blanks – Interactive Exercises for Beginners](/python/dictionaries/practice-and-progress/fill-blanks-dictionaries)
- [Python Dictionaries Debugging – Find and Fix Mistakes Exercises for Beginners](/python/dictionaries/practice-and-progress/find-fix-mistakes-dictionaries)
- [Python Dictionaries MCQs – Multiple Choice Questions for Practice and Learning](/python/dictionaries/practice-and-progress/mcqs-dictionaries)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
