---
layout: page
title: "Python Operators Exercises – Practice Questions with Answers"
description: "Enhance your understanding of Python operators with these practical exercises. Solve questions on arithmetic, logical, and comparison operators to test your skills and boost confidence."
keywords: "Python operators exercises, Python practice questions, operator practice in Python, arithmetic operator exercises, logical operators in Python, Python comparison operator, Python coding exercises, Python beginner practice"
author: Muhammad Yasir Bhutta
course: python
topic: operators
show_toc: false
toc: toc/python.html
show_practice_progress: true
show_mini_project: true
prev: "/python/variables/practice-and-progress/fill-blanks-variables"
next: "/python/variables/practice-and-progress/mcqs-variables"
breadcrumb:
- title: Operators
url: "/python/operators/"
---

## Coding Exercises

Complete these exercises to practise the operators topic. Follow each task's requirements and match the expected output.

### 1. Basic Arithmetic Operations

**Exercise ID:** `py-ce-op-001`

1. Create two variables `a` and `b` with values 15 and 4 respectively
2. Calculate and print:
  - Sum of a and b
  - Difference between a and b
  - Product of a and b
  - Quotient of a divided by b (float division)
  - Remainder of a divided by b
  - a raised to the power of b

**Requirements**

- Use appropriate arithmetic operators for each calculation
- Print all results in one print statement

**Input**

```text
No input required
```

**Expected output**

```text
19 11 60 3.75 3 50625
```

**Difficulty:** easy

**Further reading:** [Python Arithmetic Operators](https://www.w3schools.com/python/python_operators.asp)

### 2. Temperature Conversion

**Exercise ID:** `py-ce-op-002`

Convert 100° Fahrenheit to Celsius using the formula:
C = (F - 32) * (5/9)
1. Create a variable `fahrenheit` with value 100
2. Calculate the celsius equivalent
3. Print the result rounded to 2 decimal places

**Requirements**

- Use proper operator precedence
- Use the round() function for rounding

**Input**

```text
No input required
```

**Expected output**

```text
37.78
```

**Difficulty:** easy

**Further reading:** [Operator Precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence)

### 3. Counter Increment

**Exercise ID:** `py-ce-op-003`

1. Initialize a variable `counter` with value 5
2. Using augmented assignment operators:
  - Add 3 to counter
  - Multiply counter by 2
  - Subtract 4 from counter
  - Divide counter by 2
3. Print the final value

**Requirements**

- Must use augmented assignment operators (+=, *=, -=, /=)
- Perform operations in the specified order

**Input**

```text
No input required
```

**Expected output**

```text
6.0
```

**Difficulty:** easy

### 4. Age Verification

**Exercise ID:** `py-ce-op-004`

1. Create a variable `age` with your age
2. Check and print whether:
  - You're 18 or older
  - Your age is between 13 and 19 (teenager)
  - Your age is exactly 21

**Requirements**

- Use comparison operators (>, <, >=, <=, ==)
- Use logical operators (and, or) where needed
- Print results as booleans

**Input**

```text
No input required
```

**Expected output**

```text
True False False
```

**Difficulty:** medium

### 5. Login System

**Exercise ID:** `py-ce-op-005`

Create a simple login check:
1. Set variables `username` to "admin" and `password` to "12345"
2. Check if either:
  - Both username and password are correct, OR
  - A variable `remember_me` is True
3. Print "Access granted" or "Access denied"

**Requirements**

- Use logical operators (and, or, not)
- Include all conditions in one if statement

**Input**

```text
No input required
```

**Expected output**

```text
Access granted
```

**Difficulty:** medium

### 6. Flag Permissions

**Exercise ID:** `py-ce-op-006`

Implement basic permission checks using bitwise operations:
1. Define permissions as:
  - READ = 0b100
  - WRITE = 0b010
  - EXECUTE = 0b001
2. Create user permission `user_flags = 0b110`
3. Check and print which permissions the user has

**Requirements**

- Use bitwise AND (&) operator for checks
- Print permissions as 'Can read', 'Can write', 'Can execute'

**Input**

```text
No input required
```

**Expected output**

```text
Can read
Can write
```

**Difficulty:** hard

### 7. Expression Evaluation

**Exercise ID:** `py-ce-op-007`

Evaluate the following expression correctly:
5 + 3 * 2 ** 2 / 4 - 1
1. Compute the result manually following operator precedence
2. Verify by making Python compute it
3. Print both your manual result and Python's result

**Requirements**

- Show your manual calculation steps in comments
- Use parentheses to force different evaluation order

**Input**

```text
No input required
```

**Expected output**

```text
Manual: 7.0
Python: 7.0
```

**Difficulty:** hard

## Related Articles

- [How to Use the SUM Function and AutoSum in Excel  Complete Guide](/python/operators/practice-and-progress/fill-blanks-operators)
- [Find and Fix Mistakes in Python Operators – Practice with Solutions](/python/operators/practice-and-progress/find-fix-mistakes-operators)
- [Python Operators MCQs – Practice and Progress for Beginners](/python/operators/practice-and-progress/mcqs-operators)

## References

[1] Python Software Foundation, “Expressions,” Python Language Reference. [Online]. Available: <https://docs.python.org/3/reference/expressions.html>.
