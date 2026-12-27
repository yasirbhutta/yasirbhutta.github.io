---
layout: page
title: "Python if‑elif‑else Exercises – Practice Conditional Logic"
description: "Practice Python if‑elif‑else statements with beginner-friendly exercises. Strengthen your understanding of conditional logic, syntax, and control flow with hands-on coding problems."
keywords: "Python if elif else exercises, Python conditional logic practice, if else statements Python, beginner Python exercises, Python control flow practice, Python decision making problems, Python conditionals coding tasks"
---

# Python If-Elif-Else Exercises

Practice conditional logic with these Python exercises.

## 1. FizzBuzz

**ID:** `py-ce-cond-001`

Write a program that prints the numbers from 1 to n.
- For multiples of both 3 and 5, print "FizzBuzz".
- For multiples of 3 only, print "Fizz" instead of the number.
- For multiples of 5 only, print "Buzz" instead of the number.
Check the multiple-of-both condition before checking the individual multiples.


### Requirements
- Use if-elif-else structure
- Handle numbers from 1 to n inclusive

### Input
```text
15
```

### Expected output
```text
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz

```

**Difficulty:** easy

---

## 2. Check Positive, Negative, or Zero

**ID:** `py-ce-cond-002`

Write a program to check if a number is positive, negative, or zero.


### Requirements
- Use if-elif-else structure
- Handle all three cases

### Input
```text
-5
```

### Expected output
```text
Negative
```

**Difficulty:** easy

---

## 3. Even or Odd

**ID:** `py-ce-cond-003`

Write a program to check if a number is even or odd.


### Requirements
- Use if-else structure
- Handle both cases

### Input
```text
7
```

### Expected output
```text
Odd
```

**Difficulty:** easy

---

## 4. Largest of Three Numbers

**ID:** `py-ce-cond-004`

Write a program to find the largest of three numbers.


### Requirements
- Use if-elif-else structure
- Handle all possible cases

### Input
```text
5
9
2

```

### Expected output
```text
9
```

**Difficulty:** easy

---

## 5. Grade Assignment

**ID:** `py-ce-cond-005`

Write a program to assign grades based on the score:
- A (90-100)
- B (80-89)
- C (70-79)
- D (60-69)
- F (<60)


### Requirements
- Use if-elif-else structure
- Handle edge cases

### Input
```text
85
```

### Expected output
```text
B
```

**Difficulty:** easy

---

## 6. Leap Year Check

**ID:** `py-ce-cond-006`

Write a program to check if a year is a leap year or not.
A leap year is divisible by 4, but not by 100 unless also divisible by 400.


### Requirements
- Use nested if-elif-else structure
- Handle all leap year conditions

### Input
```text
2020
```

### Expected output
```text
Leap year
```

**Difficulty:** medium

---

## 7. Age Group Classification

**ID:** `py-ce-cond-007`

Write a program to classify age into:
- Child (0-12)
- Teenager (13-19)
- Adult (20-64)
- Senior (65+)


### Requirements
- Use if-elif-else structure
- Handle all age ranges

### Input
```text
25
```

### Expected output
```text
Adult
```

**Difficulty:** easy

---

## 8. Temperature Description

**ID:** `py-ce-cond-008`

Write a program to describe the temperature:
- Hot (>30°C)
- Warm (20-30°C)
- Cold (<20°C)


### Requirements
- Use if-elif-else structure
- Handle all temperature ranges

### Input
```text
25.5
```

### Expected output
```text
Warm
```

**Difficulty:** easy

---

## 9. Voter Eligibility

**ID:** `py-ce-cond-009`

Write a program to check if a person is eligible to vote (18+ years).


### Requirements
- Use if-else structure
- Handle edge case (exactly 18)

### Input
```text
17
```

### Expected output
```text
Not eligible
```

**Difficulty:** easy

---

## 10. Password Strength Checker

**ID:** `py-ce-cond-010`

Write a program to check the strength of a password:
- Weak (length <6)
- Medium (6-10 characters)
- Strong (>10 characters)


### Requirements
- Use if-elif-else structure
- Check only length for simplicity

### Input
```text
password123
```

### Expected output
```text
Strong
```

**Difficulty:** easy

---

## 11. Simple Calculator

**ID:** `py-ce-cond-011`

Write a simple calculator program. Read the first number, the second number, and then the operator. Perform:
- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)


### Requirements
- Use if-elif-else structure
- Handle division by zero

### Input
```text
5
2
/

```

### Expected output
```text
2.5
```

**Difficulty:** medium

---

## 12. BMI Calculator

**ID:** `py-ce-cond-012`

Read height in metres followed by weight in kilograms. Calculate BMI as weight divided by height squared, then categorize it as:
- Underweight (<18.5)
- Normal (18.5-24.9)
- Overweight (25-29.9)
- Obese (30+)


### Requirements
- Use if-elif-else structure
- Calculate BMI as weight(kg)/height(m)^2

### Input
```text
1.75
70

```

### Expected output
```text
Normal
```

**Difficulty:** medium

---

## 13. Triangle Type Checker

**ID:** `py-ce-cond-013`

Write a program to check the type of a triangle:
- Equilateral (all sides equal)
- Isosceles (two sides equal)
- Scalene (all sides different)


### Requirements
- Use if-elif-else structure
- First validate if sides can form a triangle

### Input
```text
5
5
5

```

### Expected output
```text
Equilateral
```

**Difficulty:** medium

---

## 14. Day of the Week

**ID:** `py-ce-cond-014`

Write a program to print the day of the week based on a number (1-7).


### Requirements
- Use if-elif-else structure
- Handle invalid inputs

### Input
```text
3
```

### Expected output
```text
Wednesday
```

**Difficulty:** easy

---

## 15. Month Days

**ID:** `py-ce-cond-015`

Write a program to print the number of days in a given month (1-12).
Assume February has 28 days (ignore leap years).


### Requirements
- Use if-elif-else structure
- Handle invalid inputs

### Input
```text
4
```

### Expected output
```text
30
```

**Difficulty:** medium

---

## 16. Discount Calculator

**ID:** `py-ce-cond-016`

Write a program to calculate the discount on a product:
- 10% if price >=1000
- 5% if price >=500
- No discount otherwise
Check the higher price threshold first.


### Requirements
- Use if-elif-else structure
- Calculate final price after discount

### Input
```text
750
```

### Expected output
```text
712.5
```

**Difficulty:** easy

---

## 17. Character Checker

**ID:** `py-ce-cond-017`

Write a program to check if a character is a vowel or consonant.


### Requirements
- Use if-elif-else structure
- Handle both uppercase and lowercase

### Input
```text
E
```

### Expected output
```text
Vowel
```

**Difficulty:** easy

---

## 18. Valid Triangle Checker

**ID:** `py-ce-cond-018`

Write a program to check if three given lengths can form a triangle.
(Sum of any two sides must be greater than the third)


### Requirements
- Use if-else structure with logical operators
- Check all three conditions

### Input
```text
3
4
5

```

### Expected output
```text
Valid triangle
```

**Difficulty:** easy

---

## 19. Multiples of Five

**ID:** `py-ce-cond-019`

Write a program to check if a number is a multiple of five.


### Requirements
- Use if-else structure
- Handle both cases

### Input
```text
25
```

### Expected output
```text
Multiple of five
```

**Difficulty:** easy

---

## 20. Alphabet Case Checker

**ID:** `py-ce-cond-020`

Write a program to check if an alphabet is uppercase or lowercase.


### Requirements
- Use if-else structure
- Handle non-alphabet inputs

### Input
```text
H
```

### Expected output
```text
Uppercase
```

**Difficulty:** easy

---

## 21. Basic Grade Classifier

**ID:** `py-ce-cond-021`

Write a program that:
1. Takes a numerical score as input (0-100)
2. Prints the grade based on:
   - A (90-100)
   - B (80-89)
   - C (70-79)
   - D (60-69)
   - F (<60)


### Requirements
- Use if-elif-else structure
- Handle edge cases (scores exactly at boundaries)

### Input
```text
85
```

### Expected output
```text
Grade: B
```

**Difficulty:** easy

### Further reading
[Python if statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements)

---

## 22. Number Properties Checker

**ID:** `py-ce-cond-022`

Write a program that:
1. Takes a number as input
2. Prints whether the number is:
   - Positive, negative or zero
   - Even or odd (zero is even)


### Requirements
- Use nested if statements
- Handle zero separately for sign and parity

### Input
```text
-7
```

### Expected output
```text
Negative
Odd

```

**Difficulty:** easy

### Further reading
[Python nested if](https://www.w3schools.com/python/python_conditions.asp)

---

## 23. Login System Simulator

**ID:** `py-ce-cond-023`

Create a simple login system that:
1. Takes username and password as input
2. Checks:
   - If username is "admin" and password is "12345", print "Access granted"
   - If username is correct but password wrong, print "Wrong password"
   - If username doesn't exist, print "User not found"


### Requirements
- Use if-elif-else with multiple conditions
- Use string comparison

### Input
```text
admin
12345

```

### Expected output
```text
Access granted
```

**Difficulty:** medium

### Further reading
[Python logical operators](https://docs.python.org/3/library/stdtypes.html#boolean-operations-and-or-not)

---

## 24. Leap Year Calculator

**ID:** `py-ce-cond-024`

Write a program that:
1. Takes a year as input
2. Determines if it's a leap year (print "Leap year" or "Not a leap year")
   - Rules:
     - Divisible by 4 → leap year
     - Except if divisible by 100 → not leap year
     - Unless also divisible by 400 → leap year


### Requirements
- Use nested if statements
- Handle all leap year conditions

### Input
```text
2000
```

### Expected output
```text
Leap year
```

**Difficulty:** medium

### Further reading
[Python condition precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence)

---

## 25. Shopping Discount Calculator

**ID:** `py-ce-cond-025`

Create a program that:
1. Takes total purchase amount as input
2. Applies discounts:
   - 5% if amount ≥ 1000
   - 10% if amount ≥ 5000
   - 15% if amount ≥ 10000
3. Prints final amount after discount


### Requirements
- Use if-elif-else structure
- Calculate discount mathematically

### Input
```text
7500
```

### Expected output
```text
6750.0
```

**Difficulty:** medium

### Further reading
[Python math operations](https://docs.python.org/3/tutorial/introduction.html#numbers)

---

## 26. Triangle Type Checker

**ID:** `py-ce-cond-026`

Write a program that:
1. Takes three side lengths (a, b, c) as input
2. Determines if they form:
   - Equilateral triangle (all sides equal)
   - Isosceles triangle (exactly two sides equal)
   - Scalene triangle (no sides equal)
   - Not a triangle (sum of any two sides ≤ third side)


### Requirements
- Use nested if statements
- Check triangle validity first

### Input
```text
5
5
8

```

### Expected output
```text
Isosceles triangle
```

**Difficulty:** hard

### Further reading
[Python comparison operators](https://docs.python.org/3/library/stdtypes.html#comparisons)

## Related Articles

- [Python if, elif, and else statements](/python/if-elif-else/if-elif-else)
- [Nested conditions in Python](/python/if-elif-else/nested-conditions)
- [Truthy and falsy values in Python](/python/if-elif-else/truthy-falsy-values)
- [Python operators and expressions](/python/operators)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
