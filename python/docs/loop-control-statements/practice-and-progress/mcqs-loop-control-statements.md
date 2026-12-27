---
layout: page
title: "Python Loop Control MCQs – Break, Continue"
description: "Sharpen your Python skills with multiple-choice questions on loop control statements. Practice break, continue, and else with real coding scenarios."
keywords: "Python MCQs loop control, break continue else quiz, Python loop MCQs, Python loop control questions, programming MCQs, Python quiz for beginners, loop control multiple choice, Python coding test"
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


## Mcqs

### 1. What is the output of the following code snippet?

**ID:** `for-mcq-001`

What is the output of the following code snippet?

```python
for i in range(5):
    if i == 3:
        continue
    print(i)
```

- **A.** 0 1 2 3
- **B.** 0 1 2 4
- **C.** SyntaxError: invalid syntax
- **D.** IndentationError: expected an indented block

<details>
<summary>Show answer</summary>

0 1 2 4

The continue statement skips iteration when i==3, so 3 is not printed.
</details>

**Difficulty:** easy

### 2. What is the output of the following code snippet?

**ID:** `for-mcq-002`

What is the output of the following code snippet?

```python
for i in range(5):
    if i == 3:
        break
    print(i)
```

- **A.** 0 1 2
- **B.** 0 1 2 3
- **C.** 1 2 3
- **D.** 0 1 2 3 4

<details>
<summary>Show answer</summary>

0 1 2

The break statement exits the loop completely when i==3.
</details>

**Difficulty:** easy

### 3. What is the output of the following code?

**ID:** `while-mcq-003`

What is the output of the following code?

```python
i = 0
while i < 5:
    i += 1
    if i == 3:
        break
    print(i)
else:
    print("Loop completed")
```

- **A.** 1 2
- **B.** 1 2 Loop completed
- **C.** 1 2 3
- **D.** 1 2 3 Loop completed

<details>
<summary>Show answer</summary>

1 2

The break exits the loop before completion, so the else clause doesn't execute.
</details>

**Difficulty:** medium

### 4. What does the 'break' statement do in a while loop?

**ID:** `while-mcq-004`

What does the 'break' statement do in a while loop?

- **A.** Pauses the loop for 1 second
- **B.** Skips to the next iteration
- **C.** Exits the loop immediately
- **D.** Restarts the loop

<details>
<summary>Show answer</summary>

Exits the loop immediately

The break statement exits the entire loop structure regardless of the loop condition.
</details>

**Difficulty:** medium

### 5. What does the 'break' statement do in a while loop?

**ID:** `while-mcq-004`

What does the 'break' statement do in a while loop?

- **A.** Pauses the loop for 1 second
- **B.** Skips to the next iteration
- **C.** Exits the loop immediately
- **D.** Restarts the loop

<details>
<summary>Show answer</summary>

Exits the loop immediately

The break statement exits the entire loop structure regardless of the loop condition.
</details>

**Difficulty:** medium

### 6. What will this code output?

**ID:** `while-mcq-006`

What will this code output?

```python
x = 5
while x > 0:
    x -= 1
    if x == 2:
        continue
    print(x, end=' ')
```

- **A.** 4 3 2 1 0
- **B.** 4 3 1 0
- **C.** 5 4 3 2 1
- **D.** 4 3 1 0 -1

<details>
<summary>Show answer</summary>

4 3 1 0

The continue skips printing when x is 2, and the loop stops when x reaches 0.
</details>

**Difficulty:** hard

### 7. What is the value of x after this loop?

**ID:** `for-mcq-008`

What is the value of x after this loop?

```python
x = 0
for i in range(5):
    if i % 2 == 0:
        continue
    x += i
```

- **A.** 0
- **B.** 4
- **C.** 6
- **D.** 10

<details>
<summary>Show answer</summary>

4

Only odd numbers (1 and 3) are added to x (1+3=4).
</details>

**Difficulty:** hard

### 8. What does this loop print?

**ID:** `for-mcq-007`

What does this loop print?

```python
for char in "Python":
    if char == 'h':
        break
    print(char, end='')
```

- **A.** Python
- **B.** Pyt
- **C.** Pyth
- **D.** Pytho

<details>
<summary>Show answer</summary>

Pyt

The loop breaks when it encounters 'h'.
</details>

**Difficulty:** medium

### 9. Which statement immediately exits a for loop?

**ID:** `for-mcq-006`

Which statement immediately exits a for loop?

- **A.** stop
- **B.** exit
- **C.** break
- **D.** return

<details>
<summary>Show answer</summary>

break

The break statement exits the nearest enclosing loop.
</details>

**Difficulty:** medium

## Related Articles

- [Python Loop Control Exercises – Practice with Code](/python/loop-control-statements/practice-and-progress/exercises-loop-control-statements)
- [Python Loop Control – Fill in the Blanks Exercise](/python/loop-control-statements/practice-and-progress/fill-blanks-loop-control-statements)
- [Python Loop Control – Find & Fix Code Errors](/python/loop-control-statements/practice-and-progress/find-fix-mistakes-loop-control-statements)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
