---
layout: page
title: "Python Local and Global Variables MCQs – Multiple Choice Questions for Practice"
description: "Test your understanding of local and global variables in Python with these multiple choice questions. Practice concepts like variable scope, usage, and common mistakes with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners."
keywords: "Python local and global variables MCQs, Python variable scope quiz, Python multiple choice questions, Python local-global practice, Python programming MCQs, Python variable usage, Python scope questions, beginner Python quiz, Python coding practice, Python interview"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "local-global"
course: "python"
prev: "/python/local-global/practice-and-progress/fill-blanks-local-global"
next: "/python/local-global/practice-and-progress/find-fix-mistakes-local-global"
show_practice_progress: null
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Local and Global Variables
url: /python/local-global/
---


## Mcqs

### 1. What is the output of the following code?

**ID:** `var-mcq-001`

What is the output of the following code?

```python
x = 10
def my_function():
    x = 5
    return x
print(my_function(), x)
```

- **A.** (5, 10)
- **B.** (10, 10)
- **C.** (5, 5)
- **D.** (10, 5)

<details>
<summary>Show answer</summary>

(5, 10)

Inside the function, a local variable x shadows the global variable. So my_function() returns 5 and the global x remains 10.
</details>

**Difficulty:** medium

### 2. What is printed by the following code?

**ID:** `var-mcq-002`

What is printed by the following code?

```python
x = 15
def foo():
    global x
    x = x + 5
foo()
print(x)
```

- **A.** 15
- **B.** 5
- **C.** 20
- **D.** 10

<details>
<summary>Show answer</summary>

20

The global keyword allows the function to modify the global variable x. x becomes 20.
</details>

**Difficulty:** medium

### 3. Which keyword allows you to modify a global variable inside a function in Python?

**ID:** `var-mcq-003`

Which keyword allows you to modify a global variable inside a function in Python?

- **A.** local
- **B.** global
- **C.** static
- **D.** constant

<details>
<summary>Show answer</summary>

global

The global keyword makes the variable refer to the global scope.
</details>

**Difficulty:** easy

### 4. What will be the value of y after the code is executed?

**ID:** `var-mcq-004`

What will be the value of y after the code is executed?

```python
Y_CONSTANT = 50
def change():
    y = 10
    return y
y = change()
print(y)
```

- **A.** 50
- **B.** 10
- **C.** 60
- **D.** 0

<details>
<summary>Show answer</summary>

10

The constant Y_CONSTANT remains 50 and is not used in change(). y gets the local value 10 returned from change().
</details>

**Difficulty:** medium

### 5. What is the output of the following code?

**ID:** `var-mcq-005`

What is the output of the following code?

```python
PI = 3.14
def area(radius):
  return PI * radius * radius
PI = 3
print(area(2))
```

- **A.** 12.56
- **B.** 9
- **C.** 6
- **D.** 4

<details>
<summary>Show answer</summary>

12.56

area() uses the value 3 for PI when executing, even though PI is conventionally a constant.
</details>

**Difficulty:** medium

### 6. What is a local variable in Python?

**ID:** `var-mcq-006`

What is a local variable in Python?

- **A.** A variable defined outside any function
- **B.** A variable defined inside a function
- **C.** A variable with uppercase letters
- **D.** A built-in Python variable

<details>
<summary>Show answer</summary>

A variable defined inside a function

Local variables are declared inside functions and only exist while the function runs.
</details>

**Difficulty:** easy

### 7. Which of the following is considered a constant in Python by convention?

**ID:** `var-mcq-007`

Which of the following is considered a constant in Python by convention?

- **A.** pi
- **B.** radius
- **C.** PI
- **D.** var_name

<details>
<summary>Show answer</summary>

PI

Variables written in uppercase are treated as constants by convention in Python.
</details>

**Difficulty:** easy

### 8. What will be printed?

**ID:** `var-mcq-008`

What will be printed?

```python
count = 5
def show():
    count = 3
    print(count)
show()
print(count)
```

- **A.** 3 5
- **B.** 5 3
- **C.** 3 3
- **D.** 5 5

<details>
<summary>Show answer</summary>

3 5

The function defines a new local variable count=3; the global count remains 5.
</details>

**Difficulty:** medium

### 9. What is the output of the code?

**ID:** `var-mcq-009`

What is the output of the code?

```python
A = 7
def test():
    return A * 2
print(test())
```

- **A.** 7
- **B.** 14
- **C.** 0
- **D.** TypeError

<details>
<summary>Show answer</summary>

14

A is global and can be used inside the function for computing the result.
</details>

**Difficulty:** medium

### 10. What happens if you try to assign a value to a global variable inside a function without using the 'global' keyword?

**ID:** `var-mcq-010`

What happens if you try to assign a value to a global variable inside a function without using the 'global' keyword?

```python
x = 1
def func():
    x = x + 1
    return x
print(func())
```

- **A.** 2
- **B.** 1
- **C.** UnboundLocalError
- **D.** True

<details>
<summary>Show answer</summary>

UnboundLocalError

Python treats x as a local variable inside the function and raises an UnboundLocalError.
</details>

**Difficulty:** medium

### 11. Where can a global variable be accessed?

**ID:** `var-mcq-011`

Where can a global variable be accessed?

- **A.** Inside any function
- **B.** Outside any function
- **C.** Both inside and outside functions
- **D.** Only inside a class

<details>
<summary>Show answer</summary>

Both inside and outside functions

Global variables are accessible throughout the program.
</details>

**Difficulty:** easy

### 12. What will the following code print?

**ID:** `var-mcq-012`

What will the following code print?

```python
MAX_SIZE = 100
def reset():
    global MAX_SIZE
    MAX_SIZE = 50
reset()
print(MAX_SIZE)
```

- **A.** 100
- **B.** 0
- **C.** 50
- **D.** None

<details>
<summary>Show answer</summary>

50

Using global inside the function modifies the global constant MAX_SIZE.
</details>

**Difficulty:** medium

### 13. In Python, constants are:

**ID:** `var-mcq-013`

In Python, constants are:

- **A.** Enforced by the interpreter
- **B.** Declared using const keyword
- **C.** Only a naming convention
- **D.** Not allowed in Python

<details>
<summary>Show answer</summary>

Only a naming convention

Python does not enforce constants; they are written in uppercase by convention.
</details>

**Difficulty:** medium

### 14. What is the output?

**ID:** `var-mcq-014`

What is the output?

```python
def example():
    a = 6
    def inner():
        nonlocal a
        a += 2
        return a
    return inner()
print(example())
```

- **A.** 6
- **B.** 8
- **C.** 4
- **D.** Error

<details>
<summary>Show answer</summary>

8

nonlocal is used to modify the variable from the parent function scope.
</details>

**Difficulty:** medium

### 15. What does the 'nonlocal' keyword do?

**ID:** `var-mcq-015`

What does the 'nonlocal' keyword do?

- **A.** Defines a global variable
- **B.** Defines a local variable
- **C.** Refers to a variable in an outer function
- **D.** Creates a constant

<details>
<summary>Show answer</summary>

Refers to a variable in an outer function

The nonlocal keyword refers to variables in the nearest enclosing scope that is not global.
</details>

**Difficulty:** medium

### 16. What will be printed?

**ID:** `var-mcq-016`

What will be printed?

```python
RATE = 5
def calc(val):
    return val + RATE
print(calc(10))
```

- **A.** 15
- **B.** 10
- **C.** 5
- **D.** 0

<details>
<summary>Show answer</summary>

15

RATE is treated as a constant and is available inside the function.
</details>

**Difficulty:** medium

### 17. A global variable is defined:

**ID:** `var-mcq-017`

A global variable is defined:

- **A.** Inside the body of a function
- **B.** Inside a loop
- **C.** At the top level of a module
- **D.** Only inside classes

<details>
<summary>Show answer</summary>

At the top level of a module

A variable declared outside all functions is global.
</details>

**Difficulty:** easy

### 18. What is the result of executing the following code?

**ID:** `var-mcq-018`

What is the result of executing the following code?

```python
x = 2
def add():
    return x + 3
x = 7
print(add())
```

- **A.** 5
- **B.** 10
- **C.** 2
- **D.** 3

<details>
<summary>Show answer</summary>

10

The value of x used is the updated global value 7.
</details>

**Difficulty:** medium

### 19. What will be the value of z after the code runs?

**ID:** `var-mcq-019`

What will be the value of z after the code runs?

```python
z = 4
def test():
    z = 6
    return z
test()
print(z)
```

- **A.** 4
- **B.** 6
- **C.** 10
- **D.** 0

<details>
<summary>Show answer</summary>

4

z inside the function is local and does not affect the global z.
</details>

**Difficulty:** medium

### 20. Which of the following will correctly update the global variable 'count'?

**ID:** `var-mcq-020`

Which of the following will correctly update the global variable 'count'?

```python
count = 5
def update():
    # fill the blank
    count = count + 1
update()
print(count)
```

- **A.** global count
- **B.** local count
- **C.** nonlocal count
- **D.** static count

<details>
<summary>Show answer</summary>

global count

Using the global keyword is required to update the global variable inside the function.
</details>

**Difficulty:** medium

## Related Articles

- [Local and Global Variables in Python: Explained with Examples and Tasks | Python for Beginners](/python/local-global)

## References

[1] Python Software Foundation, “The Python Tutorial,” Python Documentation. [Online]. Available: <https://docs.python.org/3/tutorial/>.
