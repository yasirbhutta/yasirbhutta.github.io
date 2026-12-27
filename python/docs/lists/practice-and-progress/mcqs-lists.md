---
layout: page
title: "Python Lists MCQs – Multiple Choice Questions for Practice"
description: "Practice Python lists with multiple choice questions (MCQs). Test your knowledge on list creation, indexing, slicing, and common list methods with beginner-friendly questions and answers."
keywords: "Python list MCQs, multiple choice questions Python lists, Python list quiz, list operations Python MCQs, Python list methods questions, beginner Python list test, practice Python lists, Python programming MCQs"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "lists"
course: "python"
prev: "/python/lists/practice-and-progress/fill-blanks-lists"
next: "/python/lists/practice-and-progress/find-fix-mistakes-lists"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: lists
url: /python/lists/
---


## Mcqs

### 1. What is the correct way to create an empty list in Python?

**ID:** `list001`

What is the correct way to create an empty list in Python?

- **A.** []
- **B.** list()
- **C.** Both of the above
- **D.** None of the above

<details>
<summary>Show answer</summary>

Both of the above

Both [] and list() can be used to create an empty list in Python.
</details>

**Difficulty:** easy

### 2. What will be the output of the following code?

**ID:** `list002`

What will be the output of the following code?

```python
my_list = ['a', 'b', 'c']
print(my_list[1])
```

- **A.** 'a'
- **B.** 'b'
- **C.** 'c'
- **D.** Error

<details>
<summary>Show answer</summary>

'b'

List indices start at 0, so index 1 refers to the second element 'b'.
</details>

**Difficulty:** easy

### 3. What does the following code return?

**ID:** `list003`

What does the following code return?

```python
nums = [0, 1, 2, 3, 4, 5]
print(nums[1:4])
```

- **A.** [0, 1, 2, 3]
- **B.** [1, 2, 3]
- **C.** [1, 2, 3, 4]
- **D.** [0, 1, 2]

<details>
<summary>Show answer</summary>

[1, 2, 3]

Slicing is inclusive of the start index and exclusive of the end index.
</details>

**Difficulty:** medium

### 4. What is the output of the following code?

**ID:** `list004`

What is the output of the following code?

```python
numbers = [1, 2, 3, 4]
print(numbers[::-1])
```

- **A.** [1, 2, 3, 4]
- **B.** [4, 3, 2, 1]
- **C.** [4]
- **D.** Error

<details>
<summary>Show answer</summary>

[4, 3, 2, 1]

The [::-1] slice creates a reversed copy of the list.
</details>

**Difficulty:** hard

### 5. Which method adds an element to the end of a list?

**ID:** `list005`

Which method adds an element to the end of a list?

- **A.** append()
- **B.** add()
- **C.** insert()
- **D.** extend()

<details>
<summary>Show answer</summary>

append()

The append() method adds a single element to the end of the list.
</details>

**Difficulty:** easy

### 6. What is the difference between list.pop() and list.remove()?

**ID:** `list006`

What is the difference between list.pop() and list.remove()?

- **A.** pop() removes by index, remove() removes by value
- **B.** pop() removes by value, remove() removes by index
- **C.** Both remove by index
- **D.** Both remove by value

<details>
<summary>Show answer</summary>

pop() removes by index, remove() removes by value

pop() removes and returns an item at the given index (last by default), while remove() deletes the first occurrence of the specified value.
</details>

**Difficulty:** medium

### 7. What will be the value of `a` after executing this code?

**ID:** `list007`

What will be the value of `a` after executing this code?

```python
a = [1, 2]
b = [3, 4]
a.extend(b)
print(a)
```

- **A.** [1, 2, 3, 4]
- **B.** [1, 2, [3, 4]]
- **C.** [3, 4, 1, 2]
- **D.** [1, 3, 2, 4]

<details>
<summary>Show answer</summary>

[1, 2, 3, 4]

extend() adds all elements of an iterable to the end of the list, flattening them.
</details>

**Difficulty:** hard

## Related Articles

- [Python List Exercises – Practice Questions for Beginners](/python/lists/practice-and-progress/exercises-lists)
- [Python Lists Fill in the Blanks – Practice Exercises for Beginners](/python/lists/practice-and-progress/fill-blanks-lists)
- [Find and Fix Mistakes in Python Lists – Practice Debugging Exercises](/python/lists/practice-and-progress/find-fix-mistakes-lists)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
