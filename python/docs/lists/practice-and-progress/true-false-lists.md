---
layout: page
title: "Python Lists True or False Questions – Practice for Beginners"
description: "Test your knowledge of Python lists with true or false practice questions. Strengthen your understanding of list operations, indexing, slicing, and common methods with instant feedback."
keywords: "Python lists true or false, Python list quiz, list operations Python, Python beginner list practice, Python true false quiz, Python list questions and answers, Python MCQs lists, learn Python lists"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "lists"
course: "python"
prev: /python/lists/
next: /python/lists/practice-and-progress/fill-blanks-lists
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Lists
url: /python/lists/
---


## True False

### 1. In Python, lists can contain elements of different data types.

**ID:** `list-tf-001`

In Python, lists can contain elements of different data types.

<details>
<summary>Show answer</summary>

True

Python lists are heterogeneous and can contain any mix of data types (e.g., [1, 'a', True, 3.14]).
</details>

**Difficulty:** easy

### 2. The index -1 in a list refers to the first element.

**ID:** `list-tf-002`

The index -1 in a list refers to the first element.

<details>
<summary>Show answer</summary>

False

Negative indices count from the end, so -1 refers to the last element, -2 refers to the second last, etc.
</details>

**Difficulty:** easy

### 3. The expression `list('hello')` creates a list of individual characters.

**ID:** `list-tf-003`

The expression `list('hello')` creates a list of individual characters.

<details>
<summary>Show answer</summary>

True

When a string is passed to list(), it creates a list where each character becomes a separate element: ['h', 'e', 'l', 'l', 'o'].
</details>

**Difficulty:** medium

### 4. The slice my_list[1:3] includes the element at index 3.

**ID:** `list-tf-004`

The slice my_list[1:3] includes the element at index 3.

<details>
<summary>Show answer</summary>

False

Slicing is inclusive of the start index and exclusive of the end index, so it includes indices 1 and 2 but not 3.
</details>

**Difficulty:** easy

### 5. my_list[:] creates a shallow copy of the original list.

**ID:** `list-tf-005`

my_list[:] creates a shallow copy of the original list.

<details>
<summary>Show answer</summary>

True

Using [:] without start or end indices creates a new list with all elements copied from the original.
</details>

**Difficulty:** medium

### 6. The slice my_list[::2] returns every third element of the list.

**ID:** `list-tf-006`

The slice my_list[::2] returns every third element of the list.

<details>
<summary>Show answer</summary>

False

The step value of 2 returns every second element (elements at even indices), not every third element.
</details>

**Difficulty:** hard

### 7. The append() method can add multiple elements to a list at once.

**ID:** `list-tf-007`

The append() method can add multiple elements to a list at once.

<details>
<summary>Show answer</summary>

False

append() adds a single element to the end of the list. To add multiple elements, use extend() or += operator.
</details>

**Difficulty:** easy

### 8. The sort() method modifies the original list and returns None.

**ID:** `list-tf-008`

The sort() method modifies the original list and returns None.

<details>
<summary>Show answer</summary>

True

sort() sorts the list in place and returns None, unlike sorted() which returns a new sorted list.
</details>

**Difficulty:** medium

### 9. The remove() method removes all occurrences of a value from a list.

**ID:** `list-tf-009`

The remove() method removes all occurrences of a value from a list.

<details>
<summary>Show answer</summary>

False

remove() only removes the first occurrence of the specified value. To remove all occurrences, you need to use a loop or list comprehension.
</details>

**Difficulty:** hard

### 10. Lists in Python are immutable.

**ID:** `list-tf-010`

Lists in Python are immutable.

<details>
<summary>Show answer</summary>

False

Lists are mutable - their elements can be changed after creation, unlike tuples which are immutable.
</details>

**Difficulty:** easy

### 11. The insert() method can add an element at any position in the list.

**ID:** `list-tf-011`

The insert() method can add an element at any position in the list.

<details>
<summary>Show answer</summary>

True

insert(index, element) allows you to add an element at any valid index, including at the beginning or end.
</details>

**Difficulty:** medium

### 12. The clear() method and assigning an empty list [] are identical operations.

**ID:** `list-tf-012`

The clear() method and assigning an empty list [] are identical operations.

<details>
<summary>Show answer</summary>

False

clear() modifies the existing list object, while assigning [] creates a new list object. This affects other references to the list.
</details>

**Difficulty:** hard

## Related Articles

- [Python List Exercises – Practice Questions for Beginners](/python/lists/practice-and-progress/exercises-lists)
- [Python Lists Fill in the Blanks – Practice Exercises for Beginners](/python/lists/practice-and-progress/fill-blanks-lists)
- [Find and Fix Mistakes in Python Lists – Practice Debugging Exercises](/python/lists/practice-and-progress/find-fix-mistakes-lists)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
