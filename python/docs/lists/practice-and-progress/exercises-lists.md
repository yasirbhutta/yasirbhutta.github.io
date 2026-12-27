---
layout: page
title: "Python List Exercises – Practice Questions for Beginners"
description: "Practice Python list concepts with beginner-friendly exercises. Strengthen your understanding of list creation, indexing, slicing, and manipulation with hands-on coding problems and solutions."
keywords: "Python list exercises, Python list practice questions, list manipulation Python, beginner Python list problems, Python list coding exercises, list slicing Python, Python list indexing practice, hands-on Python list practice"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: lists
course: python
prev: "/python/lists/practice-and-progress/find-fix-mistakes-lists"
next: "/python/lists/practice-and-progress/mini-projects-lists"
show_practice_progress: true
show_mini_project:
show_toc: true
breadcrumb:
- title: lists
url: "/python/lists/"
---

## Coding Exercises

Complete these exercises to practise the lists topic. Follow each task's requirements and match the expected output.

### 1. List Creation and Indexing

**Exercise ID:** `py-ce-list-001`

1. Create a list called `fruits` with these elements: 'apple', 'banana', 'cherry', 'date'
2. Print the first and last elements using indexing
3. Print every alternate fruit starting from the second one

**Requirements**

- Use positive and negative indexing
- Use slicing for alternate elements

**Input**

```text
No input required
```

**Expected output**

```text
First: apple
Last: date
Alternate: ['banana', 'date']
```

**Difficulty:** easy

**Further reading:** [Python Lists](https://docs.python.org/3/tutorial/introduction.html#lists)

### 2. List Slicing Operations

**Exercise ID:** `py-ce-list-002`

Given the list: numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
1. Create a new list with first 5 numbers
2. Create a new list with last 3 numbers
3. Create a new list with even-indexed numbers
4. Create a reversed version of the list

**Requirements**

- Use slicing operations only
- Don't use any loop constructs

**Input**

```text
No input required
```

**Expected output**

```text
First 5: [0, 1, 2, 3, 4]
Last 3: [7, 8, 9]
Even indexed: [0, 2, 4, 6, 8]
Reversed: [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

**Difficulty:** medium

**Further reading:** [Python List Slicing](https://www.geeksforgeeks.org/python-list-slicing/)

### 3. List Methods Practice

**Exercise ID:** `py-ce-list-003`

Start with an empty list called `inventory`
1. Add items: 'sword', 'shield', 'potion' (in this order)
2. Insert 'helmet' at the beginning
3. Remove 'shield' from the list
4. Sort the items alphabetically
5. Count how many 'potion' items exist

**Requirements**

- Use appropriate list methods for each operation
- Print the list after each step

**Input**

```text
No input required
```

**Expected output**

```text
After adding: ['sword', 'shield', 'potion']
After inserting: ['helmet', 'sword', 'shield', 'potion']
After removing: ['helmet', 'sword', 'potion']
After sorting: ['helmet', 'potion', 'sword']
Potion count: 1
```

**Difficulty:** medium

**Further reading:** [Python List Methods](https://www.w3schools.com/python/python_ref_list.asp)

### 4. Combined List Operations

**Exercise ID:** `py-ce-list-004`

Given two lists:
list1 = [1, 2, 3, 4, 5]
list2 = [10, 20, 30, 40, 50]

1. Create a new list containing elements from both lists
2. Replace the middle three elements (2,3,4) with [99, 100]
3. Remove the last two elements
4. Double each remaining element

**Requirements**

- Don't modify the original lists
- Use list concatenation, slicing, and comprehension

**Input**

```text
No input required
```

**Expected output**

```text
Final list: [2, 200, 10, 20, 30, 40, 50]
```

**Difficulty:** hard

**Further reading:** [Python List Operations](https://realpython.com/python-lists-tuples/)

## Related Articles

- [Python Lists Fill in the Blanks – Practice Exercises for Beginners](/python/lists/practice-and-progress/fill-blanks-lists)
- [Find and Fix Mistakes in Python Lists – Practice Debugging Exercises](/python/lists/practice-and-progress/find-fix-mistakes-lists)
- [Python Lists MCQs – Multiple Choice Questions for Practice](/python/lists/practice-and-progress/mcqs-lists)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
