---
layout: page
title: "C++ Pointers: Find and Fix Mistakes"
description: "Practice debugging C++ pointer code involving initialization, dereferencing, functions, arrays, pointer arithmetic, and dynamic memory."
keywords: C++ pointer debugging, fix pointer errors, uninitialized pointer, dereferencing practice, C++ pointer exercises
---

## Instructions

Find the pointer problem in each snippet and correct it. Assume `<iostream>` is included. Each snippet contains one pointer-related mistake.

## Pointer Initialization and Dereferencing

### 1. Initialize the Pointer

Change the code so `pointer` points to `value` before it is dereferenced.

```cpp
int value = 10;
int* pointer;
std::cout << *pointer;
```

### 2. Use the Address-of Operator

Make `pointer` point to `value`.

```cpp
int value = 10;
int* pointer = value;
```

### 3. Check Before Dereferencing

Keep the pointer null and avoid dereferencing it while it is null.

```cpp
int* pointer = nullptr;
std::cout << *pointer;
```

### 4. Modify the Pointed-to Value

Change the code so it updates `score` to `90` through `pointer`.

```cpp
int score = 75;
int* pointer = &score;
pointer = 90;
```

## Pointers and Functions

### 5. Pass an Address to a Function

Correct the call so `setToZero` can update `number` through its pointer parameter.

```cpp
void setToZero(int* value)
{
    *value = 0;
}

int number = 8;
setToZero(number);
```

## Pointers, Arrays, and Pointer Arithmetic

### 6. Point to the First Array Element

Initialize `pointer` so it points to the first element of `values`.

```cpp
int values[3] = {10, 20, 30};
int* pointer = &values;
std::cout << *pointer;
```

### 7. Access an Array Element

Correct the expression so it displays the element at index `1`.

```cpp
int values[3] = {10, 20, 30};
int* pointer = values;
std::cout << *(pointer + 3);
```

### 8. Advance to the Next Element

Correct the code so `pointer` advances to the next array element and displays it.

```cpp
int values[3] = {10, 20, 30};
int* pointer = values;
pointer + 1;
std::cout << *pointer;
```

### 9. Traverse the Array

Fix the loop so it displays all three array elements using the pointer.

```cpp
int values[3] = {10, 20, 30};
int* pointer = values;

for (int i = 0; i <= 3; i++)
{
    std::cout << *(pointer + i) << std::endl;
}
```

### 10. Point to the Previous Element

Correct the pointer operation so it points to the preceding element, which contains `20`.

```cpp
int values[3] = {10, 20, 30};
int* pointer = &values[2];
pointer + 1;
std::cout << *pointer;
```
## Pointers to Pointers

### 11. Initialize a Pointer to a Pointer

Correct the initialization so `pointerToPointer` stores the address of `pointer`.

```cpp
int value = 12;
int* pointer = &value;
int** pointerToPointer = pointer;
std::cout << **pointerToPointer;
```

## Dynamic Memory

### 12. Allocate One Integer Dynamically

Fix the code so it writes `25` to the dynamically allocated integer and displays it.

```cpp
int* pointer = new int;
pointer = 25;
std::cout << *pointer << std::endl;
delete pointer;
```

### 13. Release a Dynamic Array

Correct the deallocation to match the array allocation.

```cpp
int* values = new int[3];
values[0] = 10;
values[1] = 20;
values[2] = 30;
delete values;
```

## Const Pointers

### 14. Read Through a Pointer to Constant

Keep the pointed-to value constant through `pointer` and fix the invalid statement.

```cpp
int value = 10;
const int* pointer = &value;
*pointer = 20;
```

### 15. Keep a Constant Pointer's Address Fixed

Correct the code so `pointer` continues pointing to `first` and updates its value to `30`.

```cpp
int first = 10;
int second = 20;
int* const pointer = &first;
pointer = &second;
*pointer = 30;
```

<details>
<summary>Show solutions</summary>

1. Initialize the pointer before dereferencing it: `int* pointer = &value;`.
2. Store the variable's address: `int* pointer = &value;`.
3. Check for null before dereferencing. Since this pointer has no valid object assigned, skip the dereference:

   ```cpp
   if (pointer != nullptr)
   {
       std::cout << *pointer;
   }
   ```

4. Dereference the pointer to modify `score`: `*pointer = 90;`.
5. Pass the variable's address: `setToZero(&number);`.
6. Use the array name, which points to its first element here: `int* pointer = values;`.
7. Use offset `1` to access index 1: `std::cout << *(pointer + 1);`.
8. Assign the incremented pointer: `pointer = pointer + 1;` (or `++pointer;`).
9. Stop before the array size to keep indices in bounds: `i < 3`.
10. Decrement the pointer: `pointer - 1;` alone does not update it. Use `--pointer;`.
11. Store the address of the pointer: `int** pointerToPointer = &pointer;`.
12. Dereference the pointer when assigning a value: `*pointer = 25;`.
13. Use array deallocation: `delete[] values;`.
14. A pointer to constant cannot modify the pointed-to value. Remove the assignment through the pointer, or use a regular `int*` if modification is intended. For example:

   ```cpp
   std::cout << *pointer;
   ```

15. A constant pointer cannot be reassigned. Remove `pointer = &second;`; then `*pointer = 30;` updates `first`.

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
