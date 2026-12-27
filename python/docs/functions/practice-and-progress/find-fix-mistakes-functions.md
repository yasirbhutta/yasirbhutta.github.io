---
layout: page
title: "Python functions Debugging – Find and Fix Mistakes Exercises for Beginners"
description: "Improve your Python skills by finding and fixing common mistakes in functions code. Practice debugging set operations, membership, and manipulation with beginner-friendly exercises and solutions."
keywords: "Python functions debugging, find and fix mistakes Python functions, Python functions exercises, Python set errors, Python set practice, debug Python functions, Python programming exercises, beginner Python functions, Python set"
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
- title: functions
url: /python/functions/
---


## Find Fix Mistakes

### 1. Fix the code so that the function prints "Hello, World!" when called.

**ID:** `func-fix-001`

Fix the code so that the function prints "Hello, World!" when called.

```python
def greet()
    print("Hello, World!")
greet
```

**Issue to find:** Missing colon after function definition and not actually calling the function.

**Hint:** Check the function definition syntax and how it's being called.

<details>
<summary>Show answer</summary>

```python
def greet():
    print("Hello, World!")
greet()
```
</details>

**Difficulty:** easy

### 2. Fix the code so that the function returns the sum of two numbers instead of None.

**ID:** `func-fix-002`

Fix the code so that the function returns the sum of two numbers instead of None.

```python
def add_numbers(a, b):
    total = a + b
result = add_numbers(3, 4)
print(result)
```

**Issue to find:** The function calculates the sum but does not return it.

**Hint:** Make sure the function uses the 'return' statement.

<details>
<summary>Show answer</summary>

```python
def add_numbers(a, b):
    total = a + b
    return total
result = add_numbers(3, 4)
print(result)
```
</details>

**Difficulty:** medium

### 3. Fix the code so that it correctly uses a default parameter for the greeting.

**ID:** `func-fix-003`

Fix the code so that it correctly uses a default parameter for the greeting.

```python
def greet(name = "User"):
    print("Hello, " + name)
greet
```

**Issue to find:** Function is not being called; it's only referenced.

**Hint:** Check the function call — it's missing parentheses.

<details>
<summary>Show answer</summary>

```python
def greet(name="User"):
    print("Hello, " + name)
greet()
```
</details>

**Difficulty:** medium

### 4. Fix the code so that the recursive factorial function works without errors.

**ID:** `func-fix-004`

Fix the code so that the recursive factorial function works without errors.

```python
def factorial(n):
    if n = 1:
        return 1
    else:
        return n * factorial(n - 1)
print(factorial(5))
```

**Issue to find:** Used '=' instead of '==' in the if condition.

**Hint:** Check the conditional statement syntax.

<details>
<summary>Show answer</summary>

```python
def factorial(n):
    if n == 1:
        return 1
    else:
        return n * factorial(n - 1)
print(factorial(5))
```
</details>

**Difficulty:** hard

### 5. Fix the code so that it correctly unpacks keyword arguments.

**ID:** `func-fix-005`

Fix the code so that it correctly unpacks keyword arguments.

```python
def print_info(name, age):
    print(f"Name: {name}, Age: {age}")
info = {"name": "Alice", "age": 25}
print_info(info)
```

**Issue to find:** Passing the dictionary directly instead of unpacking it.

**Hint:** Check how to pass dictionary values to a function.

<details>
<summary>Show answer</summary>

```python
def print_info(name, age):
    print(f"Name: {name}, Age: {age}")
info = {"name": "Alice", "age": 25}
print_info(**info)
```
</details>

**Difficulty:** hard

### 6. Fix the code so that the function takes two parameters and prints their sum.

**ID:** `func-fix-006`

Fix the code so that the function takes two parameters and prints their sum.

```python
def sum_numbers(a b):
    print(a + b)
sum_numbers(3, 4)
```

**Issue to find:** Missing comma between parameters.

**Hint:** Check the parameter list syntax.

<details>
<summary>Show answer</summary>

```python
def sum_numbers(a, b):
    print(a + b)
sum_numbers(3, 4)
```
</details>

**Difficulty:** easy

### 7. Fix the code so that it doesn't throw a NameError.

**ID:** `func-fix-007`

Fix the code so that it doesn't throw a NameError.

```python
def say_hello():
    print(message)
say_hello()
```

**Issue to find:** Variable 'message' is undefined inside the function.

**Hint:** The variable used inside the function must be defined or passed as a parameter.

<details>
<summary>Show answer</summary>

```python
def say_hello():
    message = "Hello!"
    print(message)
say_hello()
```
</details>

**Difficulty:** easy

### 8. Fix the code so that it returns the correct average of a list of numbers.

**ID:** `func-fix-008`

Fix the code so that it returns the correct average of a list of numbers.

```python
def average(nums):
    return sum(nums) / len(num)
print(average([1, 2, 3]))
```

**Issue to find:** Incorrect variable name 'num' instead of 'nums'.

**Hint:** Check the variable name in the division part.

<details>
<summary>Show answer</summary>

```python
def average(nums):
    return sum(nums) / len(nums)
print(average([1, 2, 3]))
```
</details>

**Difficulty:** medium

### 9. Fix the code so that it accepts any number of arguments.

**ID:** `func-fix-009`

Fix the code so that it accepts any number of arguments.

```python
def print_all(args):
    for item in args:
        print(item)
print_all(1, 2, 3)
```

**Issue to find:** Missing '*' in the function parameter for variable-length arguments.

**Hint:** Use the correct syntax for variable-length arguments.

<details>
<summary>Show answer</summary>

```python
def print_all(*args):
    for item in args:
        print(item)
print_all(1, 2, 3)
```
</details>

**Difficulty:** medium

### 10. Fix the code so that it calculates the square of each number in a list.

**ID:** `func-fix-010`

Fix the code so that it calculates the square of each number in a list.

```python
def squares(numbers):
    return [n ** 2 numbers]
print(squares([1, 2, 3]))
```

**Issue to find:** Missing 'for' keyword in the list comprehension.

**Hint:** Check the list comprehension syntax.

<details>
<summary>Show answer</summary>

```python
def squares(numbers):
    return [n ** 2 for n in numbers]
print(squares([1, 2, 3]))
```
</details>

**Difficulty:** medium

### 11. Fix the code so that it doesn't cause a TypeError when using default mutable arguments.

**ID:** `func-fix-011`

Fix the code so that it doesn't cause a TypeError when using default mutable arguments.

```python
def append_item(item, my_list=[]):
    my_list.append(item)
    return my_list
print(append_item(1))
print(append_item(2))
```

**Issue to find:** Using a mutable default argument causes shared state between calls.

**Hint:** Default mutable arguments can cause unexpected behavior.

<details>
<summary>Show answer</summary>

```python
def append_item(item, my_list=None):
    if my_list is None:
        my_list = []
    my_list.append(item)
    return my_list
print(append_item(1))
print(append_item(2))
```
</details>

**Difficulty:** hard

### 12. Fix the code so that it can handle division by zero without crashing.

**ID:** `func-fix-012`

Fix the code so that it can handle division by zero without crashing.

```python
def divide(a, b):
    return a / b
print(divide(5, 0))
```

**Issue to find:** Division by zero raises a ZeroDivisionError.

**Hint:** Use exception handling for division by zero.

<details>
<summary>Show answer</summary>

```python
def divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return "Cannot divide by zero"
print(divide(5, 0))
```
</details>

**Difficulty:** hard

### 13. Fix the code so that the lambda function works correctly for squaring numbers.

**ID:** `func-fix-013`

Fix the code so that the lambda function works correctly for squaring numbers.

```python
square = lambda x: return x ** 2
print(square(4))
```

**Issue to find:** Using 'return' inside a lambda function is invalid.

**Hint:** Lambda functions cannot contain 'return'.

<details>
<summary>Show answer</summary>

```python
square = lambda x: x ** 2
print(square(4))
```
</details>

**Difficulty:** hard

### 14. Fix the code so that the function correctly modifies a global variable.

**ID:** `func-fix-014`

Fix the code so that the function correctly modifies a global variable.

```python
count = 0
def increment():
    count += 1
increment()
print(count)
```

**Issue to find:** Trying to modify a global variable without declaring it global.

**Hint:** Use the 'global' keyword when modifying global variables inside a function.

<details>
<summary>Show answer</summary>

```python
count = 0
def increment():
    global count
    count += 1
increment()
print(count)
```
</details>

**Difficulty:** hard

### 15. Fix the code so that it uses recursion correctly to sum a list.

**ID:** `func-fix-015`

Fix the code so that it uses recursion correctly to sum a list.

```python
def recursive_sum(lst):
    if len(lst) == 0:
        return 0
    return lst[0] + recursive_sum(lst[2:])
print(recursive_sum([1, 2, 3, 4]))
```

**Issue to find:** Using lst[2:] instead of lst[1:], which skips every other element.

**Hint:** Check the slicing — it skips elements incorrectly.

<details>
<summary>Show answer</summary>

```python
def recursive_sum(lst):
    if len(lst) == 0:
        return 0
    return lst[0] + recursive_sum(lst[1:])
print(recursive_sum([1, 2, 3, 4]))
```
</details>

**Difficulty:** hard

## Related Articles

- [Python functions Exercises – Practice Problems and Solutions for Beginners](/python/functions/practice-and-progress/exercises-functions)
- [Fill in the Blanks: Python Functions - Test Your Knowledge](/python/functions/practice-and-progress/fill-blanks-functions)
- [Python Functions MCQs – Multiple Choice Questions for Practice and Learning](/python/functions/practice-and-progress/mcqs-functions)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
