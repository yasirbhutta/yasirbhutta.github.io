---
layout: page
title: "Python Lists Fill in the Blanks – Practice Exercises for Beginners"
description: "Sharpen your Python list skills with fill-in-the-blank exercises. Practice indexing, slicing, list methods, and more to reinforce your understanding of core list operations in Python."
keywords: "Python list fill in the blanks, Python list practice, beginner Python list exercises, Python list operations quiz, list methods Python practice, fill in the blanks Python lists, Python coding exercises, learn Python list manipulation"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "lists"
course: "python"
prev: /python/lists/practice-and-progress/true-false-lists
next: /python/lists/practice-and-progress/mcqs-lists
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: lists
url: /python/lists/
---


## Fill Blanks

### 1. To create a list with elements 1, 2, and 3, we write: ______ = [1, 2, 3]

**ID:** `list-fib-001`

To create a list with elements 1, 2, and 3, we write: ______ = [1, 2, 3]

<details>
<summary>Show answer</summary>

any_valid_variable_name

Lists are created using square brackets, and can be assigned to any valid variable name.
</details>

**Difficulty:** easy

### 2. To access the last element of list `my_list`, we use: my_list[______]

**ID:** `list-fib-002`

To access the last element of list `my_list`, we use: my_list[______]

<details>
<summary>Show answer</summary>

-1

Negative indices count from the end (-1 is last element, -2 is second last, etc.)
</details>

**Difficulty:** easy

### 3. To get every second element from index 1 to 5 in `nums`, we write: nums[______]

**ID:** `list-fib-003`

To get every second element from index 1 to 5 in `nums`, we write: nums[______]

<details>
<summary>Show answer</summary>

1:6:2

The slice start:stop:step gets elements from start to stop-1, stepping by step
</details>

**Difficulty:** medium

### 4. To add an element 5 to the end of `my_list`, we use: my_list.______(5)

**ID:** `list-fib-004`

To add an element 5 to the end of `my_list`, we use: my_list.______(5)

<details>
<summary>Show answer</summary>

append

append() adds a single element to the end of the list
</details>

**Difficulty:** easy

### 5. To reverse a list `items` in-place, we use: items.______()

**ID:** `list-fib-005`

To reverse a list `items` in-place, we use: items.______()

<details>
<summary>Show answer</summary>

reverse

The reverse() method reverses the list elements in their place
</details>

**Difficulty:** medium

### 6. To create a shallow copy of `original_list`, we can use: new_list = ______[:]

**ID:** `list-fib-006`

To create a shallow copy of `original_list`, we can use: new_list = ______[:]

<details>
<summary>Show answer</summary>

original_list

Slicing with [:] creates a new copy of the entire list
</details>

**Difficulty:** hard

### 7. To find the index of first occurrence of 'apple' in `fruits`, we use: fruits.______('apple')

**ID:** `list-fib-007`

To find the index of first occurrence of 'apple' in `fruits`, we use: fruits.______('apple')

<details>
<summary>Show answer</summary>

index

index() returns the position of the first matching element
</details>

**Difficulty:** medium

### 8. To remove all elements from `my_list` while keeping the object, we use: my_list.______()

**ID:** `list-fib-008`

To remove all elements from `my_list` while keeping the object, we use: my_list.______()

<details>
<summary>Show answer</summary>

clear

clear() empties the list while maintaining the list object
</details>

**Difficulty:** hard

## Example-Based Fill in the Blanks

### Example 1: To print 'green' from the list, fill in the blank

**ID:** `list-fib-ex-001`

```python
colors = ['red', 'green', 'blue']
print(colors[______])
```

<details>
<summary>Show answer</summary>

1

List indices start at 0, so 'green' is at position 1
</details>

### Example 2: Fill in the slice to get elements at indices 1 to 3

**ID:** `list-fib-ex-002`

```python
numbers = [1, 2, 3, 4, 5]
subset = numbers[______]  # Gets [2, 3, 4]
```

<details>
<summary>Show answer</summary>

1:4

Slices are start-inclusive and end-exclusive
</details>

### Example 3: Fill in the method call to add 40 to the list

**ID:** `list-fib-ex-003`

```python
data = [10, 20, 30]
data.______(40)
print(data)  # Outputs [10, 20, 30, 40]
```

<details>
<summary>Show answer</summary>

append

append() adds an element to the end of the list
</details>

## Related Articles

- [Python List Exercises – Practice Questions for Beginners](/python/lists/practice-and-progress/exercises-lists)
- [Find and Fix Mistakes in Python Lists – Practice Debugging Exercises](/python/lists/practice-and-progress/find-fix-mistakes-lists)
- [Python Lists MCQs – Multiple Choice Questions for Practice](/python/lists/practice-and-progress/mcqs-lists)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
