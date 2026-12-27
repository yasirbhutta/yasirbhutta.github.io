---
layout: page
title: "Python if‑elif‑else MCQs – Multiple Choice Questions for Practice"
description: "Test your Python skills with multiple choice questions on if‑elif‑else statements. Practice conditional logic, syntax, and flow control with beginner-level Python MCQs."
keywords: "Python if elif else MCQs, Python conditionals quiz, Python multiple choice questions, Python control flow MCQs, if else in Python practice, beginner Python quiz, Python decision making questions, Python logic MCQs"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "if-elif-else"
course: "python"
prev: "/python/if-elif-else/practice-and-progress/fill-blanks-if-elif-else"
next: "/python/if-elif-else/practice-and-progress/find-fix-mistakes-if-elif-else"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: if-elif-else
url: /python/if-elif-else/
---


## Mcqs

### 1. What is the syntax for a simple if statement in Python?

**ID:** `if001`

What is the syntax for a simple if statement in Python?

- **A.** if x == 10:
- **B.** for x in range(10):
- **C.** while x < 10:
- **D.** if (x == 10) then:

<details>
<summary>Show answer</summary>

if x == 10:

The correct syntax for a simple if statement in Python uses a colon at the end, like: if condition:
</details>

**Difficulty:** easy

### 2. What is the output of the following code?

**ID:** `if002`

What is the output of the following code?

```python
x = 10
y = 5

if x == y * 2:
    print("True")
else:
    print("False")
```

- **A.** True
- **B.** False
- **C.** Error
- **D.** Nothing

<details>
<summary>Show answer</summary>

True

x is 10 and y*2 is also 10, so the condition is True.
</details>

**Difficulty:** easy

### 3. What is the output of the following code?

**ID:** `if003`

What is the output of the following code?

```python
x = 3
y = 5

if x == 3 and y != 5:
    print("True")
else:
    print("False")
```

- **A.** True
- **B.** False
- **C.** Syntax error
- **D.** Name error

<details>
<summary>Show answer</summary>

False

x == 3 is True, but y != 5 is False, so the entire condition is False.
</details>

**Difficulty:** easy

### 4. What will be the output of the following code?

**ID:** `if004`

What will be the output of the following code?

```python
x = 10
if  5 < x < 15:
    print("x is between 5 and 15")
else:
    print("x is not between 5 and 15")
```

- **A.** x is between 5 and 15
- **B.** x is not between 5 and 15
- **C.** Error
- **D.** No output

<details>
<summary>Show answer</summary>

x is between 5 and 15

Python supports chained comparisons. 5 < x < 15 evaluates to True.
</details>

**Difficulty:** easy

### 5. Which of the following correctly fixes the syntax error in the code below?

**ID:** `if005`

Which of the following correctly fixes the syntax error in the code below?

```python
x = 10
if x == 10
    print("x is 10")
```

- **A.** Remove the comment.
- **B.** Add a colon after `if x == 10`.
- **C.** Add parentheses around `x == 10`.
- **D.** Indent the print statement correctly.

<details>
<summary>Show answer</summary>

Add a colon after `if x == 10`.

Python requires a colon at the end of the if statement line.
</details>

**Difficulty:** easy

## Related Articles

- [Python if‑elif‑else Exercises – Practice Conditional Logic](/python/if-elif-else/practice-and-progress/exercises-if-elif-else)
- [Python if‑elif‑else Fill in the Blanks – Practice Conditional Logic](/python/if-elif-else/practice-and-progress/fill-blanks-if-elif-else)
- [Find and Fix Mistakes – Python if‑elif‑else Practice for Beginners](/python/if-elif-else/practice-and-progress/find-fix-mistakes-if-elif-else)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
