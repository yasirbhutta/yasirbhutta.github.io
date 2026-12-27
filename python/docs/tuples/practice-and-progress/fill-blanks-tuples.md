---
layout: page
title: "Python Tuples – Fill in the Blanks Exercises for Beginners"
description: "Practice Python tuple concepts with fill-in-the-blank questions designed for beginners. Reinforce syntax, immutability, indexing, and key features of tuples through hands-on exercises."
keywords: "Python tuples fill in the blanks, tuple exercises Python, Python tuple practice questions, beginner Python tuples, tuple syntax Python, Python tuple worksheet, Python tuple indexing, immutable data types Python"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "tuples"
course: "python"
prev: /python/tuples/practice-and-progress/true-false-tuples
next: /python/tuples/practice-and-progress/mcqs-tuples
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: tuples
url: /python/tuples/
---


## Fill Blanks

### 1. Tuples are ______ sequences, meaning they cannot be changed after creation.

**ID:** `tuple-fib-001`

Tuples are ______ sequences, meaning they cannot be changed after creation.

<details>
<summary>Show answer</summary>

immutable

Unlike lists, tuples cannot be modified after creation (no adding, removing, or changing elements).
</details>

**Difficulty:** easy

### 2. To create a tuple with a single element, you must include a ______ after the element: (5,)

**ID:** `tuple-fib-002`

To create a tuple with a single element, you must include a ______ after the element: (5,)

<details>
<summary>Show answer</summary>

comma

The comma distinguishes a single-element tuple from a parenthesized expression.
</details>

**Difficulty:** easy

### 3. The slice tuple[1:4] will return elements at indices ______, ______, and ______.

**ID:** `tuple-fib-003`

The slice tuple[1:4] will return elements at indices ______, ______, and ______.

<details>
<summary>Show answer</summary>

1, 2, 3

Slicing is exclusive of the end index, so it stops before index 4.
</details>

**Difficulty:** medium

### 4. The two built-in tuple methods are ______() and ______().

**ID:** `tuple-fib-004`

The two built-in tuple methods are ______() and ______().

<details>
<summary>Show answer</summary>

count, index

count() returns occurrences of a value, index() returns first occurrence's position.
</details>

**Difficulty:** easy

### 5. To concatenate two tuples, you use the ______ operator: tuple1 + tuple2.

**ID:** `tuple-fib-005`

To concatenate two tuples, you use the ______ operator: tuple1 + tuple2.

<details>
<summary>Show answer</summary>

+

The + operator combines tuples into a new tuple.
</details>

**Difficulty:** medium

### 6. The expression tuple[______] returns the last element of a tuple.

**ID:** `tuple-fib-006`

The expression tuple[______] returns the last element of a tuple.

<details>
<summary>Show answer</summary>

-1

Negative indices count from the end (-1 is last, -2 is second last, etc.).
</details>

**Difficulty:** hard

### 7. To create an empty tuple, you use empty parentheses: ______.

**ID:** `tuple-fib-007`

To create an empty tuple, you use empty parentheses: ______.

<details>
<summary>Show answer</summary>

()

Empty parentheses create an empty tuple, unlike {} which creates a dictionary.
</details>

**Difficulty:** medium

### 8. Tuple unpacking allows assigning tuple elements to variables like: x, y, z = ______.

**ID:** `tuple-fib-008`

Tuple unpacking allows assigning tuple elements to variables like: x, y, z = ______.

<details>
<summary>Show answer</summary>

tuple_name

The number of variables must match the tuple length (or use * for remaining items).
</details>

**Difficulty:** hard

### 9. The ______ function converts a list to a tuple: tuple([1, 2, 3]).

**ID:** `tuple-fib-009`

The ______ function converts a list to a tuple: tuple([1, 2, 3]).

<details>
<summary>Show answer</summary>

tuple()

The tuple() constructor creates tuples from iterables like lists.
</details>

**Difficulty:** easy

### 10. To get every second element of a tuple: tuple[______:______:______].

**ID:** `tuple-fib-010`

To get every second element of a tuple: tuple[______:______:______].

<details>
<summary>Show answer</summary>

0, len(tuple), 2

The slice [start:stop:step] with step=2 selects every other element.
</details>

**Difficulty:** medium

## Related Articles

- [Python Tuples Exercises – Practice Questions for Beginners](/python/tuples/practice-and-progress/exercises-tuples)
- [Find and Fix Mistakes – Python Tuples Practice for Beginners](/python/tuples/practice-and-progress/find-fix-mistakes-tuples)
- [Python Tuples MCQs – Multiple Choice Questions for Practice](/python/tuples/practice-and-progress/mcqs-tuples)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
