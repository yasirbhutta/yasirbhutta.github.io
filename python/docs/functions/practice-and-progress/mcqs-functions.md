---
layout: page
title: "Python Functions MCQs – Multiple Choice Questions for Practice and Learning"
description: "Test and improve your understanding of Python functions with these multiple choice questions. Practice function definitions, parameters, arguments, return statements, and more with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners."
keywords: "Python functions MCQs, Python function multiple choice questions, Python function quiz, Python function practice, Python programming MCQs, Python function parameters, Python function arguments, Python return statement, Python"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "functions"
course: "python"
prev: "/python/functions/practice-and-progress/fill-blanks-functions"
next: "/python/functions/practice-and-progress/find-fix-mistakes-functions"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Functions
url: /python/functions/
---


## Mcqs

### 1. What is the output of the following code?

**ID:** `func-mcq-001`

What is the output of the following code?

```python
def myfunction(val):
    return val % 4 == 0
print(myfunction(13) or myfunction(8))
```

- **A.** 0
- **B.** 13
- **C.** False
- **D.** True
- **E.** 3.5

<details>
<summary>Show answer</summary>

True

myfunction(13) returns False, myfunction(8) returns True, and False or True evaluates to True.
</details>

**Difficulty:** medium

### 2. What is the output of the following code?

**ID:** `func-mcq-002`

What is the output of the following code?

```python
def greet(name="User"):
    return "Hello, " + name
print(greet("Ahmad"))
```

- **A.** Hello, User
- **B.** Hello, Ahmad
- **C.** Hello
- **D.** Error

<details>
<summary>Show answer</summary>

Hello, Ahmad

The function is called with 'Ahmad', overriding the default value 'User'.
</details>

**Difficulty:** easy

### 3. What is the output of the following code?

**ID:** `func-mcq-003`

What is the output of the following code?

```python
def my_function():
    pass
print(my_function())
```

- **A.** None
- **B.** 0
- **C.** True
- **D.** Error

<details>
<summary>Show answer</summary>

None

Functions without a return statement return None by default.
</details>

**Difficulty:** easy

### 4. What is the output of the following code?

**ID:** `func-mcq-004`

What is the output of the following code?

```python
def my_func(a, b=2, c=3):
    return a + b + c
print(my_func(5, c=4))
```

- **A.** 11
- **B.** 12
- **C.** 10
- **D.** Error

<details>
<summary>Show answer</summary>

11

a=5, b=2 (default), c=4 (passed), so 5+2+4=11.
</details>

**Difficulty:** easy

### 5. Which of the following function calls is invalid for this function definition?

**ID:** `func-mcq-005`

Which of the following function calls is invalid for this function definition?

```python
def my_func(a, b, c=3):
    return a + b + c
```

- **A.** my_func(1, 2)
- **B.** my_func(1, 2, 4)
- **C.** my_func(a=1, b=2, c=5)
- **D.** my_func(1, c=4, b=2, 5)

<details>
<summary>Show answer</summary>

my_func(1, c=4, b=2, 5)

Positional arguments cannot follow keyword arguments.
</details>

**Difficulty:** medium

### 6. What is the output of the following code?

**ID:** `func-mcq-006`

What is the output of the following code?

```python
def change_value(x):
    x = 10

num = 5
change_value(num)
print(num)
```

- **A.** 5
- **B.** 10
- **C.** Error
- **D.** None

<details>
<summary>Show answer</summary>

5

Integers are immutable; changing x inside the function doesn't affect the original variable.
</details>

**Difficulty:** easy

### 7. What is the output of the following code?

**ID:** `func-mcq-007`

What is the output of the following code?

```python
def greet(name: str) -> str:
    return "Hello, " + name + "!"
result = greet(5)
print(result)
```

- **A.** Hello, 5!
- **B.** TypeError
- **C.** None
- **D.** Hello, !

<details>
<summary>Show answer</summary>

Hello, 5!

Type hints are not enforced at runtime by default; 5 is converted to a string.
</details>

**Difficulty:** medium

### 8. What will be the output of this code?

**ID:** `func-mcq-008`

What will be the output of this code?

```python
def func(x, y=2):
    return x * y
print(func(3))
```

- **A.** 2
- **B.** 6
- **C.** 3
- **D.** Error

<details>
<summary>Show answer</summary>

6

x=3, y=2 (default), so result is 3*2=6.
</details>

**Difficulty:** easy

### 9. What is the main purpose of a function in Python?

**ID:** `func-mcq-009`

What is the main purpose of a function in Python?

- **A.** To group a set of related code into a single unit
- **B.** To create a new type of data
- **C.** To write a program in a single line
- **D.** To change the value of global variables

<details>
<summary>Show answer</summary>

To group a set of related code into a single unit

Functions help in organizing code and improving reusability.
</details>

**Difficulty:** easy

### 10. What is the purpose of the return statement in a function in Python?

**ID:** `func-mcq-010`

What is the purpose of the return statement in a function in Python?

- **A.** To print the output of the function
- **B.** To exit the function and return a value
- **C.** To execute the function without returning anything
- **D.** To stop the function and start a new one

<details>
<summary>Show answer</summary>

To exit the function and return a value

The return statement ends function execution and optionally passes a value back.
</details>

**Difficulty:** easy

### 11. What is the correct way to define a function in Python?

**ID:** `func-mcq-011`

What is the correct way to define a function in Python?

- **A.** function my_function():
- **B.** def my_function():
- **C.** define my_function():
- **D.** my_function() {

<details>
<summary>Show answer</summary>

def my_function():

Functions are defined using the def keyword in Python.
</details>

**Difficulty:** easy

### 12. What happens if you don't include a return statement in a function?

**ID:** `func-mcq-012`

What happens if you don't include a return statement in a function?

- **A.** The function will return None.
- **B.** The function will cause an error.
- **C.** The function will return 0.
- **D.** The function will return the last variable used.

<details>
<summary>Show answer</summary>

The function will return None.

Functions return None by default if no return statement is provided.
</details>

**Difficulty:** easy

## Related Articles

- [Python functions Exercises – Practice Problems and Solutions for Beginners](/python/functions/practice-and-progress/exercises-functions)
- [Fill in the Blanks: Python Functions - Test Your Knowledge](/python/functions/practice-and-progress/fill-blanks-functions)
- [Python functions Debugging – Find and Fix Mistakes Exercises for Beginners](/python/functions/practice-and-progress/find-fix-mistakes-functions)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
