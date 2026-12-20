---
layout: page
title: "C++ Pointer Output-Prediction Practice"
description: "Trace C++ pointer examples and predict output involving addresses, dereferencing, functions, arrays, pointer arithmetic, and dynamic memory."
keywords: C++ pointer output questions, pointer tracing C++, dereference practice, C++ pointer exercises
---

## Instructions

Predict the output of each snippet. Assume `<iostream>` is included and `std::` is used. The snippets are independent. Actual memory addresses can vary, so focus on the values printed.

## Pointer Basics

### 1. Dereference a Pointer

```cpp
int value = 12;
int* pointer = &value;
std::cout << *pointer;
```

### 2. Update Through a Pointer

```cpp
int value = 5;
int* pointer = &value;
*pointer = 8;
std::cout << value;
```

### 3. Print the Pointer and Pointed-to Value

```cpp
int value = 21;
int* pointer = &value;
std::cout << *pointer << std::endl;
std::cout << (pointer == &value);
```

## Pointers and Functions

### 4. Change a Value in a Function

```cpp
void increase(int* number)
{
    *number += 3;
}

int value = 7;
increase(&value);
std::cout << value;
```

### 5. Pass by Value Does Not Change the Original

```cpp
void setToZero(int number)
{
    number = 0;
}

int value = 9;
setToZero(value);
std::cout << value;
```

## Pointers, Arrays, and Pointer Arithmetic

### 6. Access an Array Element Through a Pointer

```cpp
int values[3] = {10, 20, 30};
int* pointer = values;
std::cout << *(pointer + 1);
```

### 7. Move a Pointer Through an Array

```cpp
int values[3] = {4, 8, 12};
int* pointer = values;
++pointer;
std::cout << *pointer;
```

### 8. Print an Array Using Pointer Arithmetic

```cpp
int values[4] = {2, 4, 6, 8};
int* pointer = values;

for (int i = 0; i < 4; i++)
{
    std::cout << *(pointer + i) << " ";
}
```

### 9. Print an Array in Reverse

```cpp
int values[3] = {5, 10, 15};
int* pointer = &values[2];

for (int i = 0; i < 3; i++)
{
    std::cout << *pointer << " ";
    --pointer;
}
```

## Indirect and Null Pointers

### 10. Dereference a Pointer to a Pointer

```cpp
int value = 14;
int* pointer = &value;
int** pointerToPointer = &pointer;
std::cout << **pointerToPointer;
```

### 11. Check a Null Pointer

```cpp
int* pointer = nullptr;

if (pointer == nullptr)
{
    std::cout << "No value";
}
else
{
    std::cout << *pointer;
}
```

## Dynamic Memory

### 12. Read a Dynamically Allocated Integer

```cpp
int* pointer = new int(35);
std::cout << *pointer;
delete pointer;
```

### 13. Sum a Dynamically Allocated Array

```cpp
int* values = new int[3]{3, 6, 9};
int total = 0;

for (int i = 0; i < 3; i++)
{
    total += *(values + i);
}

std::cout << total;
delete[] values;
```

## Const Pointers

### 14. Read Through a Pointer to Constant

```cpp
int value = 18;
const int* pointer = &value;
std::cout << *pointer;
```

### 15. Modify a Value Through a Constant Pointer

```cpp
int value = 11;
int* const pointer = &value;
*pointer = 16;
std::cout << value;
```

<details>
<summary>Show answers</summary>

1. `12`
2. `8`
3. `21`, then `1` on the next line (`pointer == &value` is true).
4. `10`
5. `9`
6. `20`
7. `8`
8. `2 4 6 8 `
9. `15 10 5 `
10. `14`
11. `No value`
12. `35`
13. `18`
14. `18`
15. `16`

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
