---
layout: page
title: "Find and Fix Mistakes – Python for Loops Debugging Practice"
description: "Improve your Python debugging skills by finding and fixing common errors in for loop code. Practice loop logic, syntax, and indentation with real-world examples."
keywords: "Python for loop debugging, find and fix Python loops, for loop error correction, Python loop mistakes, beginner Python debugging, Python syntax errors, Python loop logic errors, Python for loop practice"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "loops-for"
course: "python"
prev: "/python/loops-for/practice-and-progress/fill-blanks-loops-for"
next: "/python/loops-for/practice-and-progress/find-fix-mistakes-loops-for"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: loops-for
url: /python/loops-for/
---


## Find Fix Mistakes

### 1. Fix the syntax error in this for loop.

**ID:** `for-fix-001`

Fix the syntax error in this for loop.

```python
fruits = ['apple', 'banana', 'cherry']
for fruit in fruits
    print(fruit)
```

**Issue to find:** Missing colon at the end of the for statement.

**Hint:** Check the punctuation at the end of the for statement.

<details>
<summary>Show answer</summary>

```python
fruits = ['apple', 'banana', 'cherry']
for fruit in fruits:
    print(fruit)
```
</details>

**Difficulty:** easy

### 2. Fix the infinite loop in this code.

**ID:** `for-fix-002`

Fix the infinite loop in this code.

```python
numbers = [1, 2, 3]
for i in range(len(numbers)):
    print(numbers[i])
    i += 2
```

**Issue to find:** Manually modifying the loop variable (i) doesn't affect the iteration.

**Hint:** The loop variable in a for loop is automatically updated.

<details>
<summary>Show answer</summary>

```python
numbers = [1, 2, 3]
for i in range(len(numbers)):
    print(numbers[i])
```
</details>

**Difficulty:** easy

### 3. Fix the NameError in this nested loop.

**ID:** `for-fix-004`

Fix the NameError in this nested loop.

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
for row in matrix:
    for element in row:
        total += element
print(total)
```

**Issue to find:** total variable is used but never initialized.

**Hint:** Variables need to be initialized before use.

<details>
<summary>Show answer</summary>

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
total = 0
for row in matrix:
    for element in row:
        total += element
print(total)
```
</details>

**Difficulty:** medium

### 4. Fix the unintended behavior in this loop that modifies a list while iterating.

**ID:** `for-fix-005`

Fix the unintended behavior in this loop that modifies a list while iterating.

```python
numbers = [1, 2, 3, 4, 5]
for num in numbers:
    if num % 2 == 0:
        numbers.remove(num)
print(numbers)
```

**Issue to find:** Modifying a list during iteration can skip elements.

**Hint:** Modifying a list while iterating over it can cause unexpected behavior.

<details>
<summary>Show answer</summary>

```python
numbers = [1, 2, 3, 4, 5]
numbers_copy = numbers.copy()
for num in numbers_copy:
    if num % 2 == 0:
        numbers.remove(num)
print(numbers)
# Better alternative:
# numbers = [num for num in numbers if num % 2 != 0]
# print(numbers)
```
</details>

**Difficulty:** hard

### 5. Fix the off-by-one error in this range-based loop.

**ID:** `for-fix-006`

Fix the off-by-one error in this range-based loop.

```python
for i in range(1, 10, 2):
    print(i)
# Expected to print numbers 1 through 10
```

**Issue to find:** range(1, 10, 2) stops at 9, not 10.

**Hint:** Check the stop parameter of the range function.

<details>
<summary>Show answer</summary>

```python
for i in range(1, 11, 2):
    print(i)
```
</details>

**Difficulty:** medium

## Related Articles

- [Python for Loop Exercises – Practice Iteration with Coding Tasks](/python/loops-for/practice-and-progress/exercises-loops-for)
- [Python for Loops – Fill in the Blanks Exercises for Beginners](/python/loops-for/practice-and-progress/fill-blanks-loops-for)
- [Python for Loops MCQs – Multiple Choice Questions for Practice](/python/loops-for/practice-and-progress/mcqs-loops-for)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
