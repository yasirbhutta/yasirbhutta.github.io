---
layout: page
title: "Python Math Module Review Questions – Key Concepts & Functions Explained"
description: Master Python's math module with these comprehensive review questions covering constants, rounding, trigonometric functions, logarithms, and numerical checks like isfinite(), isinf(), and more. Ideal for coding exams and interviews.
keywords: Python math module, math module review questions, math functions in Python, Python math constants, Python rounding functions, Python trigonometry, Python logarithmic functions, math.sqrt(), math.pow(), math.isinf(), math.isfinite(), Python exam questions, Python interview prep
author: Muhammad Yasir Bhutta
course: python
topic: math-module
show_toc: false
toc: toc/python.html
show_practice_progress: false
show_mini_project: false
prev: /python/docs/math-module/
next: /python/docs/math-module
breadcrumb: 
- title: Math
url: /python/docs/math-module/
---


## Review Questions

### 1. What is the purpose of the `math` module in Python?

**ID:** `py-math-001`

What is the purpose of the `math` module in Python?

<details>
<summary>Show answer</summary>

The `math` module provides access to mathematical functions defined by the C standard.
</details>

**Related resources**

- [Python Math Module](https://yasirbhutta.github.io/python/docs/modules/math.html)

### 2. How do you import the `math` module in Python?

**ID:** `py-math-002`

How do you import the `math` module in Python?

<details>
<summary>Show answer</summary>

You can import the `math` module using `import math`.
</details>

**Related resources**

- [Python Math Module](https://yasirbhutta.github.io/python/docs/modules/math.html)

### 3. What is the difference between `math.floor()` and `math.ceil()`?

**ID:** `py-math-003`

What is the difference between `math.floor()` and `math.ceil()`?

<details>
<summary>Show answer</summary>

`math.floor()` returns the largest integer less than or equal to the number, while `math.ceil()` returns the smallest integer greater than or equal to the number.
</details>

**Related resources**

- [Floor and Ceil Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#rounding)

### 4. What values do `math.pi` and `math.e` represent?

**ID:** `py-math-004`

What values do `math.pi` and `math.e` represent?

<details>
<summary>Show answer</summary>

`math.pi` represents the value of π (approximately 3.14159) and `math.e` represents Euler’s number (approximately 2.71828).
</details>

**Related resources**

- [Constants in Math Module](https://yasirbhutta.github.io/python/docs/modules/math.html#constants)

### 5. What is the output of `print(math.tau)`?

**ID:** `py-math-005`

What is the output of `print(math.tau)`?

<details>
<summary>Show answer</summary>

It prints the value of τ (tau), which is 2π or approximately 6.28318.
</details>

**Related resources**

- [Constants in Math Module](https://yasirbhutta.github.io/python/docs/modules/math.html#constants)

### 6. What does `math.pow(x, y)` return, and how is it different from `x ** y`?

**ID:** `py-math-006`

What does `math.pow(x, y)` return, and how is it different from `x ** y`?

<details>
<summary>Show answer</summary>

`math.pow(x, y)` returns x raised to the power y as a float, while `x ** y` may return an int if both x and y are integers.
</details>

**Related resources**

- [Power and Logarithmic Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#power-logarithmic)

### 7. How do you compute the square root of a number using the `math` module?

**ID:** `py-math-007`

How do you compute the square root of a number using the `math` module?

<details>
<summary>Show answer</summary>

Use `math.sqrt(x)` to compute the square root of x.
</details>

**Related resources**

- [Square Root](https://yasirbhutta.github.io/python/docs/modules/math.html#power-logarithmic)

### 8. What is the difference between `math.log(x)` and `math.log10(x)`?

**ID:** `py-math-008`

What is the difference between `math.log(x)` and `math.log10(x)`?

<details>
<summary>Show answer</summary>

`math.log(x)` returns the natural logarithm (base e) of x, while `math.log10(x)` returns the base-10 logarithm of x.
</details>

**Related resources**

- [Logarithmic Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#power-logarithmic)

### 9. What is the output of `math.exp(2)`?

**ID:** `py-math-009`

What is the output of `math.exp(2)`?

<details>
<summary>Show answer</summary>

It returns e raised to the power 2, approximately 7.389.
</details>

**Related resources**

- [Exponential Function](https://yasirbhutta.github.io/python/docs/modules/math.html#power-logarithmic)

### 10. What is the output of `math.sin(math.pi / 2)`?

**ID:** `py-math-010`

What is the output of `math.sin(math.pi / 2)`?

<details>
<summary>Show answer</summary>

It returns 1.0.
</details>

**Related resources**

- [Trigonometric Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#trigonometric-functions)

### 11. Which function would you use to convert radians to degrees?

**ID:** `py-math-011`

Which function would you use to convert radians to degrees?

<details>
<summary>Show answer</summary>

Use `math.degrees(x)` to convert radians to degrees.
</details>

**Related resources**

- [Angular Conversion](https://yasirbhutta.github.io/python/docs/modules/math.html#angular-conversion)

### 12. How do you convert 180 degrees to radians using the `math` module?

**ID:** `py-math-013`

How do you convert 180 degrees to radians using the `math` module?

<details>
<summary>Show answer</summary>

Use `math.radians(180)`, which returns π radians.
</details>

**Related resources**

- [Angular Conversion](https://yasirbhutta.github.io/python/docs/modules/math.html#angular-conversion)

### 13. What does `math.fabs(x)` do?

**ID:** `py-math-014`

What does `math.fabs(x)` do?

<details>
<summary>Show answer</summary>

It returns the absolute value of x as a float.
</details>

**Related resources**

- [Special Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#special-functions)

### 14. When would you use `math.factorial(x)`?

**ID:** `py-math-015`

When would you use `math.factorial(x)`?

<details>
<summary>Show answer</summary>

When you need the factorial of a non-negative integer x.
</details>

**Related resources**

- [Special Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#special-functions)

### 15. What’s the result of `math.isqrt(10)`?

**ID:** `py-math-016`

What’s the result of `math.isqrt(10)`?

<details>
<summary>Show answer</summary>

It returns the integer square root of 10, which is 3.
</details>

**Related resources**

- [Special Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#special-functions)

### 16. What does `math.isfinite(x)` check for?

**ID:** `py-math-017`

What does `math.isfinite(x)` check for?

<details>
<summary>Show answer</summary>

It checks whether x is neither infinite nor NaN.
</details>

**Related resources**

- [Python Math Module - isinf() vs isfinite() Explained](https://yasirbhutta.github.io/python/docs/math-module/isfinite-vs-isinf.html)

### 17. How is `math.isnan(x)` different from `math.isinf(x)`?

**ID:** `py-math-018`

How is `math.isnan(x)` different from `math.isinf(x)`?

<details>
<summary>Show answer</summary>

`math.isnan(x)` checks if x is NaN, while `math.isinf(x)` checks if x is positive or negative infinity.
</details>

**Related resources**

- [Python Math Module - isinf() vs isfinite() Explained](https://yasirbhutta.github.io/python/docs/math-module/isfinite-vs-isinf.html)

### 18. Write a Python function that returns the ceiling, floor, and rounded value of a float using the `math` module.

**ID:** `py-math-020`

Write a Python function that returns the ceiling, floor, and rounded value of a float using the `math` module.

<details>
<summary>Show answer</summary>

Use `math.ceil(x)`, `math.floor(x)`, and `round(x)` respectively.
</details>

**Related resources**

- [Rounding Functions](https://yasirbhutta.github.io/python/docs/modules/math.html#rounding)

### 19. What will happen if you pass a negative number to `math.sqrt()`? How can you handle it?

**ID:** `py-math-021`

What will happen if you pass a negative number to `math.sqrt()`? How can you handle it?

<details>
<summary>Show answer</summary>

It raises a `ValueError`. You can handle it using a `try-except` block or use the `cmath` module for complex results.
</details>

**Related resources**

- [Square Root Function](https://yasirbhutta.github.io/python/docs/modules/math.html#power-logarithmic)

### 20. Identify and correct the error in the following code: `math.sqrt(-16)`

**ID:** `py-math-022`

Identify and correct the error in the following code: `math.sqrt(-16)`

<details>
<summary>Show answer</summary>

The code raises a `ValueError` because the square root of a negative number is not defined in the real domain. Use `cmath.sqrt(-16)` instead.
</details>

**Related resources**

- [Square Root Function](https://yasirbhutta.github.io/python/docs/modules/math.html#power-logarithmic)
