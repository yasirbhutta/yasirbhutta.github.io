---
layout: page
title: "Python Operators MCQs – Practice and Progress for Beginners"
description: "Test your understanding of Python operators with these beginner-friendly MCQs. Practice key concepts like arithmetic, comparison, logical, bitwise, and assignment operators with instant answers and explanations."
keywords: "python operators mcqs, python operator questions, practice python mcqs, python mcqs for beginners, python quiz operators, multiple choice questions python, arithmetic operator mcqs, logical operator mcqs, bitwise operator mcqs, python mcq practice, test python skills"
author: Muhammad Yasir Bhutta
course: python
topic: operators
show_toc: false
toc: toc/python.html
show_practice_progress: true
show_mini_project: false
prev: /python/variables/practice-and-progress/true-false-variables
next: /python/variables/practice-and-progress/find-fix-mistakes-variables
breadcrumb: 
- title: Operators
url: /python/operators/
---


## Mcqs

### 1. What is the output of `print(7 / 2)`?

**ID:** `arith004`

What is the output of `print(7 / 2)`?

```python
print(7 / 2)
```

- **A.** 3
- **B.** 3.5
- **C.** 3.0
- **D.** 4

<details>
<summary>Show answer</summary>

3.5

True division (/) always returns a float in Python 3.
</details>

**Difficulty:** easy

### 2. What does `2 ** 3 ** 2` evaluate to?

**ID:** `arith005`

What does `2 ** 3 ** 2` evaluate to?

```python
2 ** 3 ** 2
```

- **A.** 64
- **B.** 512
- **C.** 12
- **D.** SyntaxError

<details>
<summary>Show answer</summary>

512

Exponentiation is right-associative: evaluates as 2 ** (3 ** 2) = 2^9 = 512.
</details>

**Difficulty:** hard

### 3. What is the result of `10 // 3 * 2`?

**ID:** `arith006`

What is the result of `10 // 3 * 2`?

```python
10 // 3 * 2
```

- **A.** 6
- **B.** 6.666
- **C.** 4
- **D.** 7

<details>
<summary>Show answer</summary>

6

Floor division (//) happens first (10//3=3), then multiplication (3*2=6).
</details>

**Difficulty:** medium

### 4. What does `print(5 == 5.0)` output?

**ID:** `comp002`

What does `print(5 == 5.0)` output?

```python
print(5 == 5.0)
```

- **A.** True
- **B.** False
- **C.** TypeError
- **D.** None

<details>
<summary>Show answer</summary>

True

Python considers numeric values equal regardless of type (int vs float).
</details>

**Difficulty:** easy

### 5. What is the output of `print(3 != '3')`?

**ID:** `comp003`

What is the output of `print(3 != '3')`?

```python
print(3 != '3')
```

- **A.** True
- **B.** False
- **C.** TypeError
- **D.** None

<details>
<summary>Show answer</summary>

True

Different types (int vs str) are not equal in Python.
</details>

**Difficulty:** easy

### 6. What does `print(10 <= 5 or 3 > 2)` return?

**ID:** `comp004`

What does `print(10 <= 5 or 3 > 2)` return?

```python
print(10 <= 5 or 3 > 2)
```

- **A.** True
- **B.** False
- **C.** SyntaxError
- **D.** None

<details>
<summary>Show answer</summary>

True

The second condition (3 > 2) is True, making the entire OR expression True.
</details>

**Difficulty:** medium

### 7. What is the output of `print(not (True and False))`?

**ID:** `log002`

What is the output of `print(not (True and False))`?

```python
print(not (True and False))
```

- **A.** True
- **B.** False
- **C.** None
- **D.** Error

<details>
<summary>Show answer</summary>

True

Inner expression (True and False) evaluates to False, then NOT False becomes True.
</details>

**Difficulty:** medium

### 8. What does `print(False or not True and True)` evaluate to?

**ID:** `log003`

What does `print(False or not True and True)` evaluate to?

```python
print(False or not True and True)
```

- **A.** True
- **B.** False
- **C.** None
- **D.** Error

<details>
<summary>Show answer</summary>

False

Operator precedence: NOT first (not True=False), then AND (False and True=False), then OR (False or False=False).
</details>

**Difficulty:** hard

### 9. What is the value of `x` after `x = 5; x **= 3`?

**ID:** `assign002`

What is the value of `x` after `x = 5; x **= 3`?

```python
x = 5
x **= 3
```

- **A.** 8
- **B.** 15
- **C.** 125
- **D.** Error

<details>
<summary>Show answer</summary>

125

Exponentiation assignment: x = x ** 3 → 5^3 = 125.
</details>

**Difficulty:** easy

### 10. What does `x = 10; x %= 3; print(x)` output?

**ID:** `assign003`

What does `x = 10; x %= 3; print(x)` output?

```python
x = 10
x %= 3
print(x)
```

- **A.** 1
- **B.** 3
- **C.** 0
- **D.** 10

<details>
<summary>Show answer</summary>

1

Modulus assignment: x = x % 3 → remainder of 10/3 is 1.
</details>

**Difficulty:** easy

### 11. What is the output of `print(5 is 5.0)`?

**ID:** `identity001`

What is the output of `print(5 is 5.0)`?

```python
print(5 is 5.0)
```

- **A.** True
- **B.** False
- **C.** Error

<details>
<summary>Show answer</summary>

False

Different memory objects despite equal value (int vs float).
</details>

**Difficulty:** medium

### 12. What does `a = [1, 2]; b = a; print(a is b)` return?

**ID:** `identity002`

What does `a = [1, 2]; b = a; print(a is b)` return?

```python
a = [1, 2]
b = a
print(a is b)
```

- **A.** True
- **B.** False
- **C.** None

<details>
<summary>Show answer</summary>

True

b references the same list object as a (same memory location).
</details>

**Difficulty:** medium

### 13. What does `print('ell' in 'hello')` output?

**ID:** `memb002`

What does `print('ell' in 'hello')` output?

```python
print('ell' in 'hello')
```

- **A.** True
- **B.** False
- **C.** Error

<details>
<summary>Show answer</summary>

True

Membership operator checks for substring presence.
</details>

**Difficulty:** easy

### 14. What is the result of `print(3 not in [1, 2, 4])`?

**ID:** `memb003`

What is the result of `print(3 not in [1, 2, 4])`?

```python
print(3 not in [1, 2, 4])
```

- **A.** True
- **B.** False
- **C.** Error

<details>
<summary>Show answer</summary>

True

3 is not present in the list, so 'not in' returns True.
</details>

**Difficulty:** easy

### 15. What is the output of `print(5 & 3)`?

**ID:** `bit001`

What is the output of `print(5 & 3)`?

```python
print(5 & 3)
```

- **A.** 7
- **B.** 1
- **C.** 0
- **D.** 15

<details>
<summary>Show answer</summary>

1

Bitwise AND: 0101 (5) & 0011 (3) = 0001 (1).
</details>

**Difficulty:** hard

### 16. What does `print(10 << 2)` return?

**ID:** `bit002`

What does `print(10 << 2)` return?

```python
print(10 << 2)
```

- **A.** 20
- **B.** 40
- **C.** 5
- **D.** 12

<details>
<summary>Show answer</summary>

40

Left shift: 10 * 2^2 = 40 (binary 1010 shifted left becomes 101000).
</details>

**Difficulty:** medium

### 17. What is the result of `print(2 + 3 * 4 ** 2)`?

**ID:** `prec001`

What is the result of `print(2 + 3 * 4 ** 2)`?

```python
print(2 + 3 * 4 ** 2)
```

- **A.** 80
- **B.** 50
- **C.** 20
- **D.** 98

<details>
<summary>Show answer</summary>

50

Order: exponentiation (4**2=16), then multiplication (3*16=48), then addition (2+48=50).
</details>

**Difficulty:** hard

### 18. What does `print((2 + 3) * 4 ** 2)` output?

**ID:** `prec002`

What does `print((2 + 3) * 4 ** 2)` output?

```python
print((2 + 3) * 4 ** 2)
```

- **A.** 80
- **B.** 100
- **C.** 400
- **D.** 144

<details>
<summary>Show answer</summary>

80

Parentheses first (2+3=5), then exponent (4^2=16), then multiplication (5*16=80).
</details>

**Difficulty:** medium

### 19. What is the output of `print(True + False + 10)`?

**ID:** `tricky001`

What is the output of `print(True + False + 10)`?

```python
print(True + False + 10)
```

- **A.** 11
- **B.** 10
- **C.** True
- **D.** Error

<details>
<summary>Show answer</summary>

11

Boolean values are subclass of int (True=1, False=0), so 1 + 0 + 10 = 11.
</details>

**Difficulty:** medium

### 20. What does `print(10 < 9 < 8)` return?

**ID:** `tricky002`

What does `print(10 < 9 < 8)` return?

```python
print(10 < 9 < 8)
```

- **A.** True
- **B.** False
- **C.** Error

<details>
<summary>Show answer</summary>

False

Chained comparison: equivalent to (10 < 9) and (9 < 8), both False.
</details>

**Difficulty:** medium

### 21. What is the output of the following Python code?

**ID:** `arith001`

What is the output of the following Python code?

```python
x = 10
y = 5
x = x + y
y = x - y
x = x - y
print(x, y)
```

- **A.** 5 0
- **B.** 5 -5
- **C.** 10 5
- **D.** 5 10

<details>
<summary>Show answer</summary>

5 10

This code swaps the values of x and y without using a temporary variable.
</details>

**Difficulty:** easy

### 22. What is the output of the following expression?

**ID:** `arith002`

What is the output of the following expression?

```python
2 ** 3 + 4 // 2 - 1
```

- **A.** 8
- **B.** 9
- **C.** 10
- **D.** 11

<details>
<summary>Show answer</summary>

9

The expression evaluates as (8) + (2) - 1 = 9 due to operator precedence.
</details>

**Difficulty:** medium

### 23. What is the output of the following expression?

**ID:** `arith003`

What is the output of the following expression?

```python
x = 10
y = 5
print(x % y)
```

- **A.** 2
- **B.** 5
- **C.** 0
- **D.** 1

<details>
<summary>Show answer</summary>

0

The modulus operator returns the remainder of 10 divided by 5, which is 0.
</details>

**Difficulty:** easy

### 24. What is the output of the following Python code?

**ID:** `comp001`

What is the output of the following Python code?

```python
x = 5
y = 10
result = x > 3 or y < 5
print(result)
```

- **A.** True
- **B.** False
- **C.** SyntaxError
- **D.** None of these

<details>
<summary>Show answer</summary>

True

The expression evaluates to True because x > 3 is True (even though y < 5 is False).
</details>

**Difficulty:** easy

### 25. What is the difference between 'and' and 'or' operators in Python?

**ID:** `log001`

What is the difference between 'and' and 'or' operators in Python?

- **A.** and returns True if both operands are True and or returns True if either operand is True
- **B.** and returns True if either operand is True and or returns True if both operands are True
- **C.** and returns False if both operands are False and or returns False if either operand is False
- **D.** both A and C are correct

<details>
<summary>Show answer</summary>

both A and C are correct

The 'and' operator requires both conditions to be True, while 'or' requires at least one to be True.
</details>

**Difficulty:** medium

### 26. What is the output of x = 10; x //= 3?

**ID:** `assign001`

What is the output of x = 10; x //= 3?

```python
x = 10; x //= 3
```

- **A.** 3
- **B.** 3.33
- **C.** 3.5
- **D.** 4

<details>
<summary>Show answer</summary>

3

The floor division operator // returns the largest integer less than or equal to the division result.
</details>

**Difficulty:** easy

### 27. What is the output of the following Python code?

**ID:** `memb001`

What is the output of the following Python code?

```python
num = 4
result = num in [1, 3, 4]
print(result)
```

- **A.** True
- **B.** False
- **C.** None
- **D.** Error

<details>
<summary>Show answer</summary>

True

The 'in' operator checks for membership and returns True since 4 is in the list.
</details>

**Difficulty:** easy

## Related Articles

- [Python Operators Exercises – Practice Questions with Answers](/python/operators/practice-and-progress/exercises-operators)
- [How to Use the SUM Function and AutoSum in Excel  Complete Guide](/python/operators/practice-and-progress/fill-blanks-operators)
- [Find and Fix Mistakes in Python Operators – Practice with Solutions](/python/operators/practice-and-progress/find-fix-mistakes-operators)

## References

[1] Python Software Foundation, “Expressions,” Python Language Reference. [Online]. Available: <https://docs.python.org/3/reference/expressions.html>.
