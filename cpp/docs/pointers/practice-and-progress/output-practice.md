---
layout: page
title: "C++ Pointer Output-Prediction Practice"
description: "Trace C++ pointer examples and predict output involving addresses, dereferencing, and updates through pointers."
keywords: C++ pointer output questions, pointer tracing C++, dereference practice, C++ pointer exercises
---

## Instructions

Predict the output of each snippet. The actual address printed by a program can vary, so focus on the value accessed through the pointer.

### Question 1: Dereference a Pointer

```cpp
int value = 12;
int* pointer = &value;
std::cout << *pointer;
```

### Question 2: Update Through a Pointer

```cpp
int value = 5;
int* pointer = &value;
*pointer = 8;
std::cout << value;
```

### Question 3: Pointer Arithmetic

```cpp
int values[3] = {10, 20, 30};
int* pointer = values;
std::cout << *(pointer + 2);
```

<details>
<summary>Show answers</summary>

1. `12`
2. `8`
3. `30`

</details>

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