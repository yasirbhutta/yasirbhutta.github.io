---
layout: page
title: "Python While Loops: MCQs for Practice"
description: "Sharpen your Python while loop skills with multiple-choice questions covering beginner, intermediate, and advanced concepts. Practice loop syntax, iteration, break, continue, and the else clause."
keywords: "Python, while loops, MCQs, multiple choice questions, Python practice, programming quizzes, Python exercises, loops, control flow, break statement, continue statement, else in loops"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "loops-while"
course: "python"
prev: "/python/loops-while/practice-and-progress/fill-blanks-loops-while"
next: "/python/loops-while/practice-and-progress/find-fix-mistakes-loops-while"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: loops-while
url: /python/loops-while/
---


## Mcqs

### 1. What is the correct syntax for a basic while loop in Python?

**ID:** `while-mcq-001`

What is the correct syntax for a basic while loop in Python?

- **A.** while (condition) { code }
- **B.** while condition: code
- **C.** while condition { code }
- **D.** while condition then code

<details>
<summary>Show answer</summary>

while condition: code

Python uses the 'while condition:' syntax with indentation for blocks, not curly braces.
</details>

**Difficulty:** easy

### 2. What is the correct syntax for a basic while loop in Python?

**ID:** `while-mcq-001`

What is the correct syntax for a basic while loop in Python?

- **A.** while (condition) { code }
- **B.** while condition: code
- **C.** while condition { code }
- **D.** while condition then code

<details>
<summary>Show answer</summary>

while condition: code

Python uses the 'while condition:' syntax with indentation for blocks, not curly braces.
</details>

**Difficulty:** easy

### 3. What is the output of the following code snippet?

**ID:** `while-mcq-002`

What is the output of the following code snippet?

```python
i = 1
while i < 10:
    print(i)
    i += 2
```

- **A.** 1 2 3 4 5 6 7 8 9
- **B.** 1 3 5 7 9
- **C.** 0
- **D.** IndentationError: expected an indented block

<details>
<summary>Show answer</summary>

1 3 5 7 9

The loop starts at 1 and increments by 2 each iteration, printing odd numbers until i reaches 9.
</details>

**Difficulty:** easy

### 4. What is the output of the following code snippet?

**ID:** `while-mcq-003`

What is the output of the following code snippet?

```python
i = 0
while i < 5:
    print(i)
    i += 1
else:
    print("Done")
```

- **A.** 0 1 2 3 4 Done
- **B.** 0 1 2 3 Done
- **C.** SyntaxError: invalid syntax
- **D.** IndentationError: expected an indented block

<details>
<summary>Show answer</summary>

0 1 2 3 4 Done

The loop prints 0-4, then the else clause executes after normal loop completion.
</details>

**Difficulty:** easy

### 5. What is the output of the following code?

**ID:** `while-mcq-004`

What is the output of the following code?

```python
x = 10
while x > 0:
    print(x)
    x -= 2
```

- **A.** 9 7 5 3 1
- **B.** 10 8 6 4 2
- **C.** 10 9 8 7 6
- **D.** The code will run indefinitely.

<details>
<summary>Show answer</summary>

10 8 6 4 2

The loop starts at 10 and decrements by 2 each iteration, stopping when x reaches 0.
</details>

**Difficulty:** medium

### 6. What is the output of the following code?

**ID:** `while-mcq-005`

What is the output of the following code?

```python
count = 0
while count < 3:
    print(count)
    count += 1
```

- **A.** 0 1 2
- **B.** 0 1
- **C.** 1 2 3
- **D.** The code will run indefinitely.

<details>
<summary>Show answer</summary>

0 1 2

The loop prints count values from 0 up to (but not including) 3.
</details>

**Difficulty:** easy

### 7. What is the output of this while loop?

**ID:** `while-mcq-002`

What is the output of this while loop?

```python
x = 3
while x > 0:
    print(x)
    x -= 1
```

- **A.** 3 2 1
- **B.** 3 2 1 0
- **C.** 2 1 0
- **D.** Infinite loop

<details>
<summary>Show answer</summary>

3 2 1

The loop prints x then decrements it, stopping when x is no longer greater than 0.
</details>

**Difficulty:** easy

### 8. How can you prevent an infinite loop?

**ID:** `while-mcq-003`

How can you prevent an infinite loop?

- **A.** By ensuring the loop condition eventually becomes False
- **B.** By using a for loop instead
- **C.** By adding a sleep statement
- **D.** All of the above

<details>
<summary>Show answer</summary>

By ensuring the loop condition eventually becomes False

The essential way to prevent infinite loops is to make sure the condition will eventually evaluate to False.
</details>

**Difficulty:** medium

### 9. What is the purpose of the 'else' clause in a while loop?

**ID:** `while-mcq-005`

What is the purpose of the 'else' clause in a while loop?

- **A.** It executes if the loop condition is False
- **B.** It executes if the loop completes normally (without break)
- **C.** It executes after every iteration
- **D.** Python doesn't support else with while loops

<details>
<summary>Show answer</summary>

It executes if the loop completes normally (without break)

The else clause executes after the loop finishes normally, but not if break was called.
</details>

**Difficulty:** medium

### 10. Which scenario is best suited for a while loop rather than a for loop?

**ID:** `while-mcq-007`

Which scenario is best suited for a while loop rather than a for loop?

- **A.** When you know the exact number of iterations needed
- **B.** When you need to iterate until a certain condition is met
- **C.** When you need to iterate through a list
- **D.** When you need the fastest possible loop

<details>
<summary>Show answer</summary>

When you need to iterate until a certain condition is met

While loops are ideal when the number of iterations isn't known beforehand but depends on a condition.
</details>

**Difficulty:** hard

### 11. What will happen if the condition in a while loop starts as False?

**ID:** `while-mcq-008`

What will happen if the condition in a while loop starts as False?

- **A.** The loop will execute once
- **B.** The loop will never execute
- **C.** It will cause a syntax error
- **D.** The loop will run indefinitely

<details>
<summary>Show answer</summary>

The loop will never execute

If the condition is False initially, the loop body is skipped entirely.
</details>

**Difficulty:** easy

## Related Articles

- [Python While Loop Exercises: Practice & Master Loops](/python/loops-while/practice-and-progress/exercises-loops-while)
- [Python While Loops: Fill in the Blanks Exercises](/python/loops-while/practice-and-progress/fill-blanks-loops-while)
- [Python While Loops: Find & Fix Mistakes | Debugging Practice](/python/loops-while/practice-and-progress/find-fix-mistakes-loops-while)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
