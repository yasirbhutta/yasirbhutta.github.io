---
layout: page
title: "C++ Pointer Coding Exercises"
description: "Practice C++ pointers with beginner, intermediate, and advanced exercises on dereferencing, functions, arrays, pointer arithmetic, and dynamic allocation."
keywords: C++ pointer exercises, C++ pointer programming practice, pointer arithmetic exercises, dynamic memory exercises, beginner C++ projects
---

These exercises are designed to assess understanding rather than memorization.

## Pointer Basics

**Problem Statement 1: Display a Variable's Address**

**Task:** Declare an integer variable named `number` with the value `25`. Display its value and memory address using the address-of operator.

**Expected Output:** The address varies each time the program runs. For example:

```text
Value: 25
Address: 0x7ffd1234
```

**Problem Statement 2: Initialize an Integer Pointer**

**Task:** Declare an integer variable named `number` with the value `40`. Declare an integer pointer and initialize it with the address of `number`. Display the address stored in the pointer.

**Expected Output:** The address is illustrative and will vary:

```text
Pointer address: 0x7ffd1234
```

**Problem Statement 3: Read a Value Through a Pointer**

**Task:** Declare an integer variable named `marks` with the value `85`. Create a pointer to it and display the value by dereferencing the pointer.

**Expected Output:**

```text
Marks: 85
```

**Problem Statement 4: Modify a Variable Through a Pointer**

**Task:** Declare an integer variable named `number` with the value `10`. Create a pointer to it, then use the pointer to change the value to `50`. Display the variable after the change.

**Expected Output:**

```text
Updated number: 50
```

**Problem Statement 5: Create Pointers to Two Variables**

**Task:** Declare two integer variables named `first` and `second`, with values `15` and `30`. Create a pointer for each variable. Display both values by dereferencing their pointers.

**Expected Output:**

```text
First value: 15
Second value: 30
```

## Pointers and Functions

**Problem Statement 6: Swap Two Numbers Using Pointers**

**Task:** Declare two integer variables with values `5` and `9`. Write a function that accepts pointers to both variables and swaps their values. Display the values before and after the swap.

**Expected Output:**

```text
Before swap: 5 9
After swap: 9 5
```

**Problem Statement 7: Modify a Variable in a Function Using a Pointer**

**Task:** Write a function that accepts a pointer to an integer and changes the pointed-to value to `100`. Call the function with a variable initialized to `25`, then display the variable after the function call.

**Expected Output:**

```text
Updated value: 100
```

## Pointers, Arrays, and Pointer Arithmetic

**Problem Statement 8: Display Array Elements Using a Pointer**

**Task:** Create an integer array containing `10`, `20`, `30`, `40`, and `50`. Use a pointer to display every array element, one per line.

**Expected Output:**

```text
10
20
30
40
50
```

**Problem Statement 9: Calculate an Array Sum Using Pointer Arithmetic**

**Task:** Create an integer array containing `2`, `4`, `6`, and `8`. Use pointer arithmetic to calculate and display the sum of its elements.

**Expected Output:**

```text
Sum: 20
```

**Problem Statement 10: Display an Array in Reverse Using a Pointer**

**Task:** Create an integer array containing `1`, `2`, `3`, `4`, and `5`. Use a pointer to display the elements in reverse order, one per line.

**Expected Output:**

```text
5
4
3
2
1
```
## **Pointer Practice and Progress**

Practice pointer concepts through quizzes, output tracing, debugging, coding exercises, and review questions.

| Practice Activity | Description |
|---|---|
| [Multiple Choice Questions (MCQs)](/cpp/pointers/practice-and-progress/mcqs) | Test your understanding of pointer declarations, addresses, dereferencing, and pointer arithmetic. |
| [Output Practice](/cpp/pointers/practice-and-progress/output-practice) | Trace pointer code and predict the values it prints. |
| [Find and Fix Mistakes](/cpp/pointers/practice-and-progress/find-fix-mistakes) | Identify and correct common pointer errors, including invalid and uninitialized pointers. |
| [Coding Exercises](/cpp/pointers/practice-and-progress/coding-exercises) | Write C++ programs using pointers, arrays, pointer arithmetic, and dynamic memory. |
| [Review Questions](/cpp/pointers/practice-and-progress/review-questions) | Review key ideas about addresses, dereferencing, null pointers, arrays, and memory management. |

## 📘 **Related Topics**

- [C++ Pointers Tutorial: Memory, Dereferencing, and Pointer Arithmetic](/cpp/pointers/index.md)
- [Lab: Pointers in C++](/cpp/pointers/pointer-lab1.md)
