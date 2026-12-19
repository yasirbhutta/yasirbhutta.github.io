---
layout: page
title: "C++ Pointers: Find and Fix Mistakes"
description: "Practice debugging pointer code by identifying uninitialized pointers, incorrect dereferencing, and invalid pointer use."
keywords: C++ pointer debugging, fix pointer errors, uninitialized pointer, dereferencing practice, C++ pointer exercises
---

## Instructions

Find the pointer problem in each snippet and correct it. Assume `<iostream>` is included.

### Exercise 1: Initialize the Pointer

Change the code so `pointer` points to `value` before it is dereferenced.

```cpp
int value = 10;
int* pointer;
std::cout << *pointer;
```

### Exercise 2: Use the Address-of Operator

Make `pointer` point to `value`.

```cpp
int value = 10;
int* pointer = value;
```

### Exercise 3: Check Before Dereferencing

Initialize the pointer to a null pointer and make the code avoid dereferencing it while it is null.

```cpp
int* pointer = nullptr;
std::cout << *pointer;
```

<details>
<summary>Show solutions</summary>

1. Initialize it with `int* pointer = &value;` before using `*pointer`.
2. Use `int* pointer = &value;` because a pointer stores the object's address.
3. Check `if (pointer != nullptr)` before dereferencing. In this snippet there is no object for the pointer to access, so simply skip the dereference.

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