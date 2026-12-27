---
layout: page
title: "Find and Fix Mistakes in Python Strings – Practice with Common String Errors"
description: "Improve your Python skills by identifying and correcting common string mistakes. Practice string operations, formatting, and debugging techniques with hands-on examples."
keywords: "Python string errors, find and fix string mistakes Python, Python string debugging, common Python string mistakes, string formatting Python, Python practice strings, fix string issues Python, Python string operations exercises"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "strings"
course: "python"
prev: "/python/strings/practice-and-progress/fill-blanks-strings"
next: "/python/strings/practice-and-progress/find-fix-mistakes-strings"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Strings
url: /python/strings/
---


## Find Fix Mistakes

### 1. Fix the incorrect string concatenation:

**ID:** `str-fix-001`

Fix the incorrect string concatenation:

```python
name = "Alice"
age = 25
message = "Hello " + name + ", you are " + age + " years old."
print(message)
```

**Issue to find:** Trying to concatenate strings with integers using the + operator causes a TypeError.

**Hint:** You can't concatenate strings with integers directly in Python. Consider using string formatting.

<details>
<summary>Show answer</summary>

```python
name = "Alice"
age = 25
message = "Hello " + name + ", you are " + str(age) + " years old."
print(message)
# Or using f-strings (Python 3.6+):
# message = f"Hello {name}, you are {age} years old."
```
</details>

**Difficulty:** easy

### 2. Fix the incorrect string formatting:

**ID:** `str-fix-002`

Fix the incorrect string formatting:

```python
item = "book"
price = 19.99
print("%s costs %d" % (item, price))
```

**Issue to find:** Using %d for a floating-point number truncates the decimal places.

**Hint:** The format specifier doesn't match the variable type. %d is for integers.

<details>
<summary>Show answer</summary>

```python
item = "book"
price = 19.99
print("%s costs %.2f" % (item, price))
# Or using f-strings:
# print(f"{item} costs {price:.2f}")
```
</details>

**Difficulty:** easy

### 3. Fix the incorrect string concatenation:

**ID:** `str-fix-001`

Fix the incorrect string concatenation:

```python
first_name = "John"
last_name = "Doe"
full_name = first_name + last_name
print(full_name)
```

**Issue to find:** The names are concatenated without a space, resulting in "JohnDoe".

**Hint:** Missing a space between first and last name.

<details>
<summary>Show answer</summary>

```python
first_name = "John"
last_name = "Doe"
full_name = first_name + " " + last_name
print(full_name)
```
</details>

**Difficulty:** easy

### 4. Fix the code that tries to access a character in a string:

**ID:** `str-fix-002`

Fix the code that tries to access a character in a string:

```python
word = "Python"
first_char = word[0]
last_char = word[6]
print(first_char, last_char)
```

**Issue to find:** Index 6 is out of range for "Python" (valid indices are 0 to 5).

**Hint:** Python strings are zero-indexed, and the last index is len(string) - 1.

<details>
<summary>Show answer</summary>

```python
word = "Python"
first_char = word[0]
last_char = word[-1]  # or word[5]
print(first_char, last_char)
```
</details>

**Difficulty:** easy

### 5. Fix the incorrect string slicing:

**ID:** `str-fix-003`

Fix the incorrect string slicing:

```python
text = "Hello, World!"
substring = text[7:12]
print(substring)
```

**Issue to find:** The slice [7:12] gives "World" but misses the "!".

**Hint:** Check the indices for "World!" in the string.

<details>
<summary>Show answer</summary>

```python
text = "Hello, World!"
substring = text[7:13]  # or text[7:]
print(substring)
```
</details>

**Difficulty:** easy

### 6. Fix the incorrect f-string usage:

**ID:** `str-fix-004`

Fix the incorrect f-string usage:

```python
name = "Alice"
age = 30
print(f"Name: {name}, Age: {age}")
```

**Issue to find:** The output is correct but lacks proper spacing/punctuation.

**Hint:** The f-string syntax is correct, but the output format could be improved.

<details>
<summary>Show answer</summary>

```python
name = "Alice"
age = 30
print(f"Name: {name}, Age: {age}.")  # Added a period for better formatting
```
</details>

**Difficulty:** easy

### 7. Fix the incorrect .format() method usage:

**ID:** `str-fix-005`

Fix the incorrect .format() method usage:

```python
item = "coffee"
price = 2.5
print("The {} costs {}".format(price, item))
```

**Issue to find:** The placeholders and variables are in the wrong order.

**Hint:** The order of arguments in .format() matters.

<details>
<summary>Show answer</summary>

```python
item = "coffee"
price = 2.5
print("The {} costs ${}".format(item, price))
```
</details>

**Difficulty:** easy

### 8. Fix the incorrect %-formatting:

**ID:** `str-fix-006`

Fix the incorrect %-formatting:

```python
x = 10
y = 3
print("Division result: %d" % (x / y))
```

**Issue to find:** Using %d truncates the decimal part of the division.

**Hint:** %d is for integers, but the result is a float.

<details>
<summary>Show answer</summary>

```python
x = 10
y = 3
print("Division result: %.2f" % (x / y))  # Shows 2 decimal places
```
</details>

**Difficulty:** easy

## Related Articles

- [Learn Python String Methods & Formatting with Coding Exercises.](/python/strings/practice-and-progress/exercises-strings)
- [Python Strings Fill in the Blanks – Practice Exercises for Beginners](/python/strings/practice-and-progress/fill-blanks-strings)
- [Learn Python String Methods & Formatting with MCQs.](/python/strings/practice-and-progress/mcqs-strings)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
