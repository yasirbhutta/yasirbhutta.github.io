---
layout: page
title: "Python While Loop Exercises: Practice & Master Loops"
description: "harpen your Python skills with interactive while loop exercises. Ideal for students and developers, these practice problems help you master iterative programming concepts."
keywords: "python while loop exercises, python loop practice, while loop examples, python programming exercises, learn python loops, iterative programming, python for beginners, coding challenges python, python practice problems, yasir bhutta python"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: loops-while
course: python
prev: "/python/loops-while/practice-and-progress/find-fix-mistakes-loops-while"
next: "/python/loops-while/practice-and-progress/mini-projects-loops-while"
show_practice_progress: true
show_mini_project:
show_toc: true
breadcrumb:
- title: While Loop
url: "/python/loops-while/"
---

## Coding Exercises

Complete these exercises to practise the loops while topic. Follow each task's requirements and match the expected output.

### 1. Print Numbers from 1 to 10

**Exercise ID:** `py-ce-while-001`

Write a `while` loop to print numbers from 1 to 10.

**Requirements**

- Use a while loop
- Print numbers 1 through 10 inclusive

**Input**

```text

```

**Expected output**

```text
1 2 3 4 5 6 7 8 9 10
```

**Hint**

Initialize counter before loop, increment it inside loop

**Difficulty:** easy

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 2. Sum of First N Natural Numbers

**Exercise ID:** `py-ce-while-002`

Write a program that asks the user for a number `n` and calculates the sum of numbers from 1 to `n` using a `while` loop.

**Requirements**

- Use while loop
- Handle user input
- Calculate correct sum

**Input**

```text
5
```

**Expected output**

```text
15
```

**Hint**

Initialize sum to 0 before loop, add each number in sequence

**Difficulty:** easy

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 3. Multiplication Table

**Exercise ID:** `py-ce-while-003`

Write a program to print the multiplication table of a given number using a `while` loop.

**Requirements**

- Use while loop
- Print table up to 10
- Format as 'num x i = result'

**Input**

```text
5
```

**Expected output**

```text
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

**Hint**

Loop from 1 to 10, multiply input number by counter

**Difficulty:** easy

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 4. Reverse a Number

**Exercise ID:** `py-ce-while-004`

Ask the user to enter a number and print its reverse using a `while` loop.

**Requirements**

- Use while loop
- Handle multi-digit numbers
- Properly reverse digits

**Input**

```text
1234
```

**Expected output**

```text
4321
```

**Hint**

Use modulo and integer division to extract digits

**Difficulty:** medium

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 5. Count Digits in a Number

**Exercise ID:** `py-ce-while-005`

Write a program to count the number of digits in a given number using a `while` loop.

**Requirements**

- Use while loop
- Handle all positive integers
- Count digits correctly

**Input**

```text
12345
```

**Expected output**

```text
5
```

**Hint**

Remove one digit at a time using integer division

**Difficulty:** easy

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 6. Factorial Calculation

**Exercise ID:** `py-ce-while-006`

Create a program to calculate the factorial of a given number using a `while` loop.

**Requirements**

- Use while loop
- Handle 0 and 1 cases
- Calculate correct factorial

**Input**

```text
5
```

**Expected output**

```text
120
```

**Hint**

Multiply numbers from 1 to n sequentially

**Difficulty:** hard

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 7. Print Even Numbers

**Exercise ID:** `py-ce-while-007`

Write a program to print even numbers between 1 and 20 using a `while` loop.

**Requirements**

- Use while loop
- Print only even numbers
- Include 20 if even

**Input**

```text

```

**Expected output**

```text
2 4 6 8 10 12 14 16 18 20
```

**Hint**

Check remainder when divided by 2

**Difficulty:** easy

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 8. Sum Numbers Until Zero Input

**Exercise ID:** `py-ce-while-011`

Write a Python program that continuously prompts the user to enter numbers.
The program should calculate and display the sum of all entered numbers.
The input process should terminate when the user enters the number `0`.

**Requirements**

- Use a `while` loop to repeatedly take input.
- The loop must terminate when the user enters `0`.
- Initialize a sum variable to accumulate the numbers.
- Convert user input to an integer before performing calculations.
- Print the final sum after the loop finishes.

**Input**

```text
5
7
8
2
0
```

**Expected output**

```text
Sum of the numbers: 22
```

**Hint**

Initialize your sum to 0. Get the first number outside the loop. The `while` loop condition should check if the number is not 0. Inside the loop, add the number to the sum, then get the next number.

**Difficulty:** easy

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=xvg69k1Fldc)

### 9. Sum of Digits

**Exercise ID:** `py-ce-while-009`

Write a program to calculate the sum of digits of a given number using a `while` loop.

**Requirements**

- Use while loop
- Handle multi-digit numbers
- Calculate correct sum

**Input**

```text
123
```

**Expected output**

```text
6
```

**Hint**

Extract last digit using modulo, remove it using division

**Difficulty:** medium

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=33n-lb1Ujp4)

### 10. Count Occurrence of a Specific Digit

**Exercise ID:** `py-ce-while-010`

Write a program to count occurrences of a specific digit in a number using Python.

**Requirements**

- Use while loop
- Handle string or numeric input
- Count all occurrences

**Input**

```text
122333
2
```

**Expected output**

```text
2
```

**Hint**

Convert number to string or use modulo operations

**Difficulty:** medium

**Further reading:** [📺 Watch the solution now!](https://www.youtube.com/watch?v=MXWbTdvSBVs)

### 11. Age and Exercise Input Validation

**Exercise ID:** `py-ce-wl-001`

Create a program that:
1. Validates age input (must be positive number)
2. Gets user's name
3. Validates exercise preference (only accepts Y/N)
4. Prints all collected information

**Requirements**

- Use `while True` loops for input validation
- For age: reject non-numeric and non-positive values
- For exercise preference: accept only Y or N (case insensitive)
- Display formatted output with name and age
- Handle all edge cases (empty input, wrong types, etc.)

**Input**

```text
(Program should handle console input interactively)
Example test sequence:
Enter your age: abc
Enter your age: -5
Enter your age: 25
Enter your name: Alice
Do you like to exercise? (Y/N): maybe
Do you like to exercise? (Y/N): N
```

**Expected output**

```text
Your name is Alice and you are 25 years old.

Nice
```

**Difficulty:** easy

**Further reading:** [View Solution](/python/loops-while/solutions/py-ce-wl-001)

## Related Articles

- [Python While Loops: Fill in the Blanks Exercises](/python/loops-while/practice-and-progress/fill-blanks-loops-while)
- [Python While Loops: Find & Fix Mistakes | Debugging Practice](/python/loops-while/practice-and-progress/find-fix-mistakes-loops-while)
- [Python While Loops: MCQs for Practice](/python/loops-while/practice-and-progress/mcqs-loops-while)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
