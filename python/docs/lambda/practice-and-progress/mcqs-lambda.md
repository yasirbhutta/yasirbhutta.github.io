---
layout: page
title: "Python Lambda Functions MCQ Quiz - Test Your Knowledge with Practice Questions"
description: "Challenge yourself with Python lambda functions multiple-choice questions (MCQs). Practice key concepts like syntax, usage with map/filter, and real-world applications."
keywords: "Python lambda MCQs, lambda function quiz, Python multiple-choice questions, lambda practice test, Python anonymous functions quiz, map filter reduce MCQs, Python functional programming quiz, lambda syntax questions, Python coding test, advanced lambda exercises, Python interview questions, lambda function examples, Python programming quiz, test Python skills, lambda debugging MCQs"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: "lambda"
course: "python"
prev: /python/lambda/practice-and-progress/true-false-lambda
next: /python/lambda/practice-and-progress/find-fix-mistakes-lambda
mini_project: false
---


## Mcqs

### 1. What is the output of the following Python code?

**ID:** `py-lambda-001`

What is the output of the following Python code?

```python
add_ten = lambda x: x + 10
print(add_ten(5))
```

- **A.** 15
- **B.** 10
- **C.** 5
- **D.** 20

<details>
<summary>Show answer</summary>

15

The lambda function adds 10 to the given input. 5 + 10 = 15.
</details>

**Difficulty:** easy

### 2. What is the output of the following Python code?

**ID:** `py-lambda-002`

What is the output of the following Python code?

```python
mul = lambda a, b: a * b
print(mul(2, 4))
```

- **A.** 6
- **B.** 8
- **C.** 4
- **D.** 2

<details>
<summary>Show answer</summary>

8

The lambda function multiplies the two inputs: 2 * 4 = 8.
</details>

**Difficulty:** easy

### 3. What is the output of the following Python code?

**ID:** `py-lambda-003`

What is the output of the following Python code?

```python
is_even = lambda x: x % 2 == 0
print(is_even(6))
```

- **A.** true
- **B.** false
- **C.** None
- **D.** 0

<details>
<summary>Show answer</summary>

true

6 is divisible by 2, so the lambda function returns True.
</details>

**Difficulty:** easy

### 4. What is the output of the following Python code?

**ID:** `py-lambda-004`

What is the output of the following Python code?

```python
(lambda x, y: x + y)(6, 8)
```

- **A.** 14
- **B.** 48
- **C.** 68
- **D.** 86

<details>
<summary>Show answer</summary>

14

The lambda function adds 6 and 8, resulting in 14.
</details>

**Difficulty:** easy

### 5. What is the output of the following Python code?

**ID:** `py-lambda-005`

What is the output of the following Python code?

```python
result = (lambda x, y: x * y)(5, 3)
print(result)
```

- **A.** 15
- **B.** 8
- **C.** 5
- **D.** 3

<details>
<summary>Show answer</summary>

15

The lambda function multiplies 5 and 3, resulting in 15.
</details>

**Difficulty:** easy

### 6. What is the output of the following Python code?

**ID:** `py-lambda-006`

What is the output of the following Python code?

```python
multiply = lambda x, y: x * y
mult = lambda x, y: multiply(x, y)
result = mult(6, 2)
print(result)
```

- **A.** 8
- **B.** 12
- **C.** 6
- **D.** 2

<details>
<summary>Show answer</summary>

12

The first lambda `multiply` multiplies two numbers. The second lambda `mult` calls the first, so 6 * 2 = 12.
</details>

**Difficulty:** hard

## Related Resources

- [Understanding Python Lambda Functions: A Comprehensive Guide](/python/lambda)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.

## Related Articles

- [Python Lambda Function Exercises - Practice Problems with Solutions](/python/lambda/practice-and-progress/exercises-lambda)
- [Python Lambda Fill-in-the-Blank Exercises | Hands-On Practice Problems](/python/lambda/practice-and-progress/fill-blanks-lambda)
- [Python Lambda Debugging Exercises - Find & Fix Mistakes in Lambda Functions](/python/lambda/practice-and-progress/find-fix-mistakes-lambda)
