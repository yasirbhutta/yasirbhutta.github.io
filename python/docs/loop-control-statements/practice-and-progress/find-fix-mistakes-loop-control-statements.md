---
layout: page
title: "Python Loop Control – Find & Fix Code Errors"
description: "Practice debugging Python code with common loop control mistakes. Identify and fix errors using break, continue in realistic scenarios."
keywords: "Python loop debugging, find and fix Python errors, break continue else mistakes, Python loop control errors, Python practice exercises, debug Python code, loop control fix problems, Python loop quiz"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "loop-control-statements"
course: "python"
prev: "/python/loop-control-statements/practice-and-progress/fill-blanks-loop-control-statements"
next: "/python/loop-control-statements/practice-and-progress/find-fix-mistakes-loop-control-statements"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: loop-control-statements
url: /python/loop-control-statements/
---


## Find Fix Mistakes

### 1. Fix the loop that should exit when the user enters 'quit'.

**ID:** `while-fix-006`

Fix the loop that should exit when the user enters 'quit'.

```python
while True:
    user_input = input("Enter something (or 'quit' to exit): ")
    if user_input = 'quit':
        break
```

**Issue to find:** Using assignment operator (=) instead of equality operator (==).

**Hint:** Check the comparison operator in the if statement.

<details>
<summary>Show answer</summary>

```python
while True:
    user_input = input("Enter something (or 'quit' to exit): ")
    if user_input == 'quit':
        break
```
</details>

**Difficulty:** medium

### 2. Fix the logic error in this loop that skips elements.

**ID:** `for-fix-003`

Fix the logic error in this loop that skips elements.

```python
numbers = [10, 20, 30, 40, 50]
for i in range(len(numbers)):
    if i % 2 == 0:
        continue
    print(numbers[i])
```

**Issue to find:** Condition is reversed - prints odd-indexed elements when it should print even-indexed.

**Hint:** The code is printing elements at odd indices, not even ones.

<details>
<summary>Show answer</summary>

```python
numbers = [10, 20, 30, 40, 50]
for i in range(len(numbers)):
    if i % 2 != 0:
        continue
    print(numbers[i])
```
</details>

**Difficulty:** medium

## Related Articles

- [Python Loop Control Exercises – Practice with Code](/python/loop-control-statements/practice-and-progress/exercises-loop-control-statements)
- [Python Loop Control – Fill in the Blanks Exercise](/python/loop-control-statements/practice-and-progress/fill-blanks-loop-control-statements)
- [Python Loop Control MCQs – Break, Continue](/python/loop-control-statements/practice-and-progress/mcqs-loop-control-statements)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
