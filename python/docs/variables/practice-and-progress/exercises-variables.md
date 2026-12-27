---
layout: page
title: "Python Variable Exercises | Hands-On Practice & Progress"
description: "Enhance your Python fundamentals with practical variable exercises. Cover declaration, assignment, naming conventions, and debugging with interactive challenges!"
keywords: "python variable exercises, python practice variables, python variable challenges, python variables tutorial, variable assignment practice python, python beginner variable exercises, python coding practice variables, python variables quiz, interactive python variables, python programming variables exercises"
author: Muhammad Yasir Bhutta
course: python
topic: variables
show_toc: false
toc: toc/python.html
show_practice_progress: true
show_mini_project: true
prev: "/python/variables/practice-and-progress/fill-blanks-variables"
next: "/python/variables/practice-and-progress/mcqs-variables"
breadcrumb:
- title: Variables
url: "/python/variables/"
---

## Coding Exercises

Complete these exercises to practise the variables topic. Follow each task's requirements and match the expected output.

### 1. Basic Variable Assignment

**Exercise ID:** `py-ce-var-001`

1. Create a variable called `name` and assign your name to it
2. Create a variable called `age` and assign your age to it
3. Create a variable called `city` and assign your city to it
4. Print all three variables

**Requirements**

- Use proper variable naming conventions
- Include all three variables in one print statement

**Input**

```text
No input required
```

**Expected output**

```text
John 30 New York
```

**Difficulty:** easy

**Further reading:** [Variable Basics](https://www.w3schools.com/python/python_variables.asp)

### 2. Variable Reassignment

**Exercise ID:** `py-ce-var-002`

1. Create variable `favorite_color` with initial color
2. Print initial value
3. Reassign new color
4. Print new value

**Requirements**

- Demonstrate variable reassignment
- Show both before/after states

**Input**

```text
No input required
```

**Expected output**

```text
Blue
Green
```

**Difficulty:** easy

**Further reading:** [Variable Reassignment](https://realpython.com/python-variables/)

### 3. Variable Operations

**Exercise ID:** `py-ce-var-003`

1. Create variables `a=5` and `b=10`
2. Calculate sum, difference, and product
3. Print all results

**Requirements**

- Use separate variables for each operation
- Print formatted output

**Input**

```text
No input required
```

**Expected output**

```text
Sum: 15
Difference: -5
Product: 50
```

**Difficulty:** easy

**Further reading:** [Python Operators](https://www.programiz.com/python-programming/operators)

### 4. String Concatenation

**Exercise ID:** `py-ce-var-004`

1. Create `first_name` and `last_name` variables
2. Combine into `full_name` with space
3. Print result

**Requirements**

- Use string concatenation
- Handle spacing properly

**Input**

```text
No input required
```

**Expected output**

```text
Alice Johnson
```

**Example solution**

```python
first_name = "Alice"
last_name = "Johnson"
full_name = first_name + " " + last_name
print(full_name)
```

**Difficulty:** easy

### 5. Input and Variables

**Exercise ID:** `py-ce-var-005`

1. Get user's name via input()
2. Get user's age via input()
3. Print greeting message

**Requirements**

- Use descriptive input prompts
- Format output string properly

**Input**

```text
Enter your name: Alice
Enter your age: 25
```

**Expected output**

```text
Hello Alice, you are 25 years old.
```

**Example solution**

```python
user_name = input("Enter your name: ")
user_age = input("Enter your age: ")
print("Hello", user_name + ", you are", user_age, "years old.")
```

**Difficulty:** easy

### 6. Circle Area Calculation

**Exercise ID:** `py-ce-var-006`

1. Get radius from user
2. Calculate area (πr²)
3. Print result

**Requirements**

- Use math.pi for π
- Handle decimal inputs

**Input**

```text
Enter radius: 5
```

**Expected output**

```text
Area: 78.53981633974483
```

**Difficulty:** medium

**Further reading:** [View Solution](https://www.youtube.com/watch?v=QoECA8v_2tQ)

### 7. Variable Swapping

**Exercise ID:** `py-ce-var-007`

1. Initialize two variables
2. Swap values without third variable
3. Print before/after

**Requirements**

- Use tuple unpacking method
- No temporary variables allowed

**Input**

```text
No input required
```

**Expected output**

```text
Before: x=5, y=10
After: x=10, y=5
```

**Difficulty:** medium

**Further reading:** [View Solution](https://youtu.be/CVy3A48WXeE)

### 8. Multiple Variable Assignment

**Exercise ID:** `py-ce-var-008`

1. Assign multiple values to multiple variables
2. Demonstrate both single-line and unpacking methods

**Requirements**

- Show at least 3 variables
- Include sequence unpacking example

**Input**

```text
No input required
```

**Expected output**

```text
Single-line: a=1, b=2, c=3
Unpacking: x=10, y=20, z=30
```

**Difficulty:** easy

**Further reading:** [View Solution](https://youtu.be/ur8rkDPzuSU)

## Related Articles

- [Fill-in-the-Blanks Variables in Python | Practice & Progress](/python/variables/practice-and-progress/fill-blanks-variables)
- [Find & Fix Variable Mistakes in Python | Practice & Progress](/python/variables/practice-and-progress/find-fix-mistakes-variables)
- [Python Variables MCQs | Multiple Choice Practice & Progress](/python/variables/practice-and-progress/mcqs-variables)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
