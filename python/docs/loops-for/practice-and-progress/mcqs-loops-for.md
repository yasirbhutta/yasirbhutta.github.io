---
layout: page
title: "Python for Loops MCQs – Multiple Choice Questions for Practice"
description: "Test your understanding of Python for loops with multiple choice questions. These beginner-friendly MCQs cover loop syntax, iteration, range, and nested loops in Python."
keywords: "Python for loop MCQs, Python loop quiz, for loop multiple choice questions, Python loop test, beginner Python quiz, Python for loop practice, Python iteration MCQ, Python range questions"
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


## Mcqs

### 1. What is the correct syntax for a basic for loop in Python?

**ID:** `for-mcq-001`

What is the correct syntax for a basic for loop in Python?

- **A.** for i in range(10) { print(i) }
- **B.** for (i = 0; i < 10; i++) { print(i) }
- **C.** for i in range(10): print(i)
- **D.** loop i from 0 to 9: print(i)

<details>
<summary>Show answer</summary>

for i in range(10): print(i)

Python uses the 'for item in iterable:' syntax with indentation for blocks.
</details>

**Difficulty:** easy

### 2. What is the output of the following code snippet?

**ID:** `for-mcq-001`

What is the output of the following code snippet?

```python
for i in range(10):
    if i % 2 == 0:
        print(i)
```

- **A.** 0 1 2 3 4 5 6 7 8 9
- **B.** 0 2 4 6 8
- **C.** 2 4 6 8
- **D.** IndentationError: expected an indented block

<details>
<summary>Show answer</summary>

0 2 4 6 8

The code prints even numbers between 0-9 (inclusive) since i%2==0 checks for even numbers.
</details>

**Difficulty:** easy

### 3. What is the correct syntax for a for loop in Python?

**ID:** `for-mcq-002`

What is the correct syntax for a for loop in Python?

- **A.** for (int i = 0; i < 10; i++):
- **B.** for i in range(10):
- **C.** for i = 0 to 9:
- **D.** for i in 10:

<details>
<summary>Show answer</summary>

for i in range(10):

Python uses 'for item in iterable:' syntax, with range() being the most common way to generate number sequences.
</details>

**Difficulty:** easy

### 4. What will be the output of the following code?

**ID:** `for-mcq-003`

What will be the output of the following code?

```python
for i in range(5):
  print(i * 2)
```

- **A.** 0 1 2 3 4
- **B.** 2 4 6 8 10
- **C.** 10 8 6 4 2
- **D.** 0 2 4 6 8

<details>
<summary>Show answer</summary>

0 2 4 6 8

The loop iterates 0-4 and prints each number multiplied by 2.
</details>

**Difficulty:** easy

### 5. How many times is the print statement executed?

**ID:** `for-mcq-004`

How many times is the print statement executed?

```python
for i in range(3):
    for j in range(2):
        print(f"i = {i}, j = {j}")
```

- **A.** 3 times
- **B.** 5 times
- **C.** 6 times
- **D.** 9 times

<details>
<summary>Show answer</summary>

6 times

Outer loop runs 3 times, inner loop runs 2 times for each outer iteration (3×2=6).
</details>

**Difficulty:** medium

### 6. What will the program output if the number variable is set to 5?

**ID:** `for-mcq-005`

What will the program output if the number variable is set to 5?

```python
number = 5
if number < 0:
    print("Factorial is not defined for negative numbers.")
    result = None
elif number == 0 or number ==1:
    result = 1
else:
    result = 1
    for i in range(2, number + 1):
        result *= i
if result is not None:
    print("Factorial of", number, "is", result)
```

- **A.** Factorial is not defined for negative numbers.
- **B.** Factorial of 5 is 5
- **C.** Factorial of 5 is 120
- **D.** Factorial of 5 is 24

<details>
<summary>Show answer</summary>

Factorial of 5 is 120

The code calculates 5! (5×4×3×2×1=120) using a for loop.
</details>

**Difficulty:** medium

### 7. What is the primary purpose of a for loop in Python?

**ID:** `for-mcq-006`

What is the primary purpose of a for loop in Python?

- **A.** To define a function
- **B.** To iterate over a sequence
- **C.** To create a conditional statement
- **D.** To perform mathematical operations

<details>
<summary>Show answer</summary>

To iterate over a sequence

For loops are designed to iterate over iterables like lists, strings, or range objects.
</details>

**Difficulty:** easy

### 8. What does the range() function do when used in a for loop?

**ID:** `for-mcq-007`

What does the range() function do when used in a for loop?

- **A.** Generates a sequence of numbers
- **B.** Defines a list
- **C.** Calculates the average
- **D.** Determines the length of a string

<details>
<summary>Show answer</summary>

Generates a sequence of numbers

range() generates number sequences without creating the full list in memory.
</details>

**Difficulty:** easy

### 9. How can you create a nested loop in Python?

**ID:** `for-mcq-008`

How can you create a nested loop in Python?

- **A.** by using a loop inside another loop with proper indentation
- **B.** by using a loop inside another loop with parentheses
- **C.** by using a nested keyword before the inner loop
- **D.** by using a colon after the outer loop and before the inner loop

<details>
<summary>Show answer</summary>

by using a loop inside another loop with proper indentation

Python uses indentation to define nested blocks, including loops.
</details>

**Difficulty:** medium

### 10. What does this code accomplish?

**ID:** `for-mcq-009`

What does this code accomplish?

```python
total = 0
for i in range(1, 6):
    total += i
print(total)
```

- **A.** It prints numbers from 1 to 5.
- **B.** It calculates the sum of numbers from 1 to 5.
- **C.** It prints the sum of numbers from 1 to 6.
- **D.** It calculates the sum of numbers from 0 to 5.

<details>
<summary>Show answer</summary>

It calculates the sum of numbers from 1 to 5.

The loop iterates from 1 to 5 (inclusive) and accumulates the sum in 'total'.
</details>

**Difficulty:** medium

### 11. What does the following code print?

**ID:** `for-mcq-010`

What does the following code print?

```python
for x in range(5, 8):
    print(x)
```

- **A.** 5 6 7
- **B.** 5 6 7 8
- **C.** 4 5 6 7
- **D.** 5 6 7 8 9

<details>
<summary>Show answer</summary>

5 6 7

range(5,8) generates numbers from 5 up to but not including 8.
</details>

**Difficulty:** easy

### 12. What does the range(5) function generate?

**ID:** `for-mcq-002`

What does the range(5) function generate?

- **A.** [0, 1, 2, 3, 4, 5]
- **B.** [1, 2, 3, 4, 5]
- **C.** [0, 1, 2, 3, 4]
- **D.** [5, 4, 3, 2, 1, 0]

<details>
<summary>Show answer</summary>

[0, 1, 2, 3, 4]

range(n) generates numbers from 0 to n-1.
</details>

**Difficulty:** easy

### 13. What is the output of the following code?

**ID:** `for-mcq-003`

What is the output of the following code?

```python
for i in range(3):
    print(i)
else:
    print("Done")
```

- **A.** 0
1
2
- **B.** 0
1
2
Done
- **C.** Done
- **D.** 3
Done

<details>
<summary>Show answer</summary>

0
1
2
Done

The else clause executes after the loop completes normally.
</details>

**Difficulty:** medium

### 14. How many times will 'Hello' be printed?

**ID:** `for-mcq-004`

How many times will 'Hello' be printed?

```python
for i in range(2, 8, 2):
    print("Hello")
```

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 6

<details>
<summary>Show answer</summary>

3

range(2, 8, 2) generates 2, 4, 6 - so 3 iterations.
</details>

**Difficulty:** medium

### 15. What is the output of this nested loop?

**ID:** `for-mcq-005`

What is the output of this nested loop?

```python
result = []
for i in range(2):
    for j in range(2):
        result.append((i, j))
print(result)
```

- **A.** [(0, 0), (0, 1)]
- **B.** [(0, 0), (1, 0)]
- **C.** [(0, 0), (0, 1), (1, 0), (1, 1)]
- **D.** [(0, 1), (1, 0)]

<details>
<summary>Show answer</summary>

[(0, 0), (0, 1), (1, 0), (1, 1)]

The nested loop generates all combinations of i and j.
</details>

**Difficulty:** hard

### 16. Which of these is NOT a valid iterable for a for loop?

**ID:** `for-mcq-009`

Which of these is NOT a valid iterable for a for loop?

- **A.** [1, 2, 3]
- **B.** (1, 2, 3)
- **C.** 123
- **D.** range(3)

<details>
<summary>Show answer</summary>

123

Integers are not iterable in Python.
</details>

**Difficulty:** easy

### 17. What does this list comprehension equivalent to?

**ID:** `for-mcq-010`

What does this list comprehension equivalent to?

```python
result = [x**2 for x in range(5)]
```

- **A.** [0, 1, 2, 3, 4]
- **B.** [1, 4, 9, 16, 25]
- **C.** [0, 1, 4, 9, 16]
- **D.** [0, 1, 8, 27, 64]

<details>
<summary>Show answer</summary>

[0, 1, 4, 9, 16]

It squares each number from 0 to 4.
</details>

**Difficulty:** hard

## Related Articles

- [Python for Loop Exercises – Practice Iteration with Coding Tasks](/python/loops-for/practice-and-progress/exercises-loops-for)
- [Python for Loops – Fill in the Blanks Exercises for Beginners](/python/loops-for/practice-and-progress/fill-blanks-loops-for)
- [Find and Fix Mistakes – Python for Loops Debugging Practice](/python/loops-for/practice-and-progress/find-fix-mistakes-loops-for)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
