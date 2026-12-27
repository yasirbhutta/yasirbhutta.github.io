---
layout: page
title: "Python Sets Exercises – Practice Problems and Solutions for Beginners"
description: "Sharpen your Python skills with beginner-friendly sets exercises. Practice set operations, membership, and manipulation with interactive problems and solutions. Perfect for students and developers learning Python sets."
keywords: "Python sets exercises, Python set practice, Python set operations, Python set problems, Python set solutions, learn Python sets, Python set membership, Python set manipulation, Python programming exercises, beginner Python sets"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: sets
course: python
prev: "/python/sets/practice-and-progress/find-fix-mistakes-sets"
next: "/python/sets/practice-and-progress/mini-projects-sets"
show_practice_progress: true
show_mini_project:
show_toc: true
breadcrumb:
- title: Sets
url: "/python/sets/"
---

## Coding Exercises

Complete these exercises to practise the sets topic. Follow each task's requirements and match the expected output.

### 1. Unique Elements Filter

**Exercise ID:** `py-ce-sets-001`

Write a function that takes a list and returns a new list containing only unique elements using sets.

**Requirements**

- Use a set to remove duplicates
- Return the result as a list
- Preserve original order of first occurrences

**Input**

```text
[3, 1, 2, 2, 4, 3, 5]
```

**Expected output**

```text
[3, 1, 2, 4, 5]
```

**Hint**

Convert to set and back to list, but order won't be preserved. Find another approach.

**Difficulty:** easy

**Further reading:** [Python Sets Documentation](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)

### 2. Common Elements Finder

**Exercise ID:** `py-ce-sets-002`

Write a function that finds common elements between two lists using sets.

**Requirements**

- Return the common elements as a set
- Handle empty lists
- Case sensitive comparison

**Input**

```text
[1, 2, 3, 4]
[3, 4, 5, 6]
```

**Expected output**

```text
{3, 4}
```

**Hint**

Use set intersection operation

**Difficulty:** easy

**Further reading:** [Python Set Operations](https://realpython.com/python-sets/)

### 3. Set Operations Calculator

**Exercise ID:** `py-ce-sets-003`

Create a program that performs union, intersection, and difference operations on two sets.

**Requirements**

- Take two sets as input
- Print all three operations results
- Format output clearly

**Input**

```text
{1, 2, 3}
{3, 4, 5}
```

**Expected output**

```text
Union: {1, 2, 3, 4, 5}
Intersection: {3}
Difference (A-B): {1, 2}
```

**Hint**

Use |, &, and - operators

**Difficulty:** medium

**Further reading:** [Set Operations Video](https://www.youtube.com/watch?v=sBvaPopWOmQ)

### 4. Set Comprehension Challenge

**Exercise ID:** `py-ce-sets-004`

Use set comprehension to create a set of all vowels found in a given string.

**Requirements**

- Use single line set comprehension
- Case insensitive matching
- Return only unique vowels

**Input**

```text
"Hello World! Programming is fun!"
```

**Expected output**

```text
{'e', 'o', 'i', 'u', 'a'}
```

**Hint**

Convert string to lowercase first

**Difficulty:** medium

**Further reading:** [Set Comprehension Tutorial](https://www.datacamp.com/tutorial/python-set-comprehension)

### 5. FrozenSet Dictionary Keys

**Exercise ID:** `py-ce-sets-005`

Create a dictionary where keys are frozensets and values are their string representations.

**Requirements**

- Create at least 3 frozenset keys
- Handle empty frozenset
- Demonstrate dictionary lookup

**Input**

```text
(no input, program creates data)
```

**Expected output**

```text
{frozenset({1, 2}): 'frozenset({1, 2})', frozenset(): 'frozenset()'}
```

**Hint**

Regular sets can't be dictionary keys

**Difficulty:** hard

**Further reading:** [FrozenSet Documentation](https://docs.python.org/3/library/stdtypes.html#frozenset)

### 6. Set Symmetric Difference

**Exercise ID:** `py-ce-sets-006`

Write a function that returns elements present in exactly one of three sets.

**Requirements**

- Handle three input sets
- Use symmetric difference operation
- Return result as sorted list

**Input**

```text
{1, 2, 3, 4}
{3, 4, 5, 6}
{4, 6, 7, 8}
```

**Expected output**

```text
[1, 2, 5, 7, 8]
```

**Hint**

Combine multiple symmetric differences

**Difficulty:** hard

**Further reading:** [Advanced Set Operations](https://www.geeksforgeeks.org/python-set-operations/)

## Related Articles

- [Python Sets Fill in the Blanks – Interactive Exercises for Beginners](/python/sets/practice-and-progress/fill-blanks-sets)
- [Python Sets Debugging – Find and Fix Mistakes Exercises for Beginners](/python/sets/practice-and-progress/find-fix-mistakes-sets)
- [Python Sets MCQs – Multiple Choice Questions for Practice and Learning](/python/sets/practice-and-progress/mcqs-sets)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
