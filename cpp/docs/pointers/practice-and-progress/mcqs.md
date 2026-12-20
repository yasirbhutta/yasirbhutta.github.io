---
layout: page
title: "C++ Pointers: Multiple-Choice Quiz"
description: "Test your understanding of C++ memory addresses, pointers, dereferencing, functions, arrays, pointer arithmetic, and dynamic memory."
keywords: C++ pointer quiz, pointer MCQs, dereferencing questions, pointer arithmetic C++, dynamic memory quiz
---

## Multiple-Choice Questions

Choose the best answer.

## Variables and Pointer Basics

### 1. What is a variable in a C++ program?

- A. A named memory location used to store data
- B. A command that prints text
- C. A type of loop
- D. A memory address by itself

### 2. Which operator obtains the address of an ordinary object variable?

- A. `*`
- B. `&`
- C. `->`
- D. `++`

### 3. What does a pointer store?

- A. Always the value 0
- B. The name of another variable
- C. A memory address
- D. The size of an object

### 4. Which declaration creates a pointer to an integer?

- A. `int ptr;`
- B. `int* ptr;`
- C. `pointer int ptr;`
- D. `&int ptr;`

### 5. Given `int number = 100; int* ptr = &number;`, what is stored in `ptr`?

- A. The value 100
- B. The address of `number`
- C. The address of `ptr`
- D. The type of `*ptr`

### 6. If `ptr` points to `marks`, what does `*ptr` access?

- A. The address of `marks`
- B. The value at the address stored in `ptr`
- C. The address of `ptr`
- D. The pointer's data type

### 7. Given `int marks = 85; int* ptr = &marks;`, what does `ptr` represent?

- A. The value 85
- B. The address of `marks`
- C. The address of 85 as a literal
- D. The number of bytes in `marks`

### 8. Given `int marks = 85; int* ptr = &marks;`, what does `*ptr = 90;` do?

- A. Changes `marks` to 90
- B. Changes the address of `marks`
- C. Makes `ptr` null
- D. Creates a new variable

### 9. Which declaration initializes an integer pointer as a null pointer?

- A. `int* ptr = nullptr;`
- B. `int* ptr = &nullptr;`
- C. `int* ptr = 0.0;`
- D. `int ptr = nullptr;`

### 10. What must be true before a pointer is safely dereferenced?

- A. It must have been printed
- B. It must point to a valid, live object
- C. Its name must end in `Ptr`
- D. It must contain a large address

### 11. What can happen if a program dereferences a null pointer?

- A. It safely reads zero
- B. It automatically allocates memory
- C. It has undefined behavior
- D. It changes the pointer to a valid address

## Pointers and Functions

### 12. What can a function do when it receives a pointer and writes through it?

- A. Modify the original object
- B. Copy the whole program
- C. Turn the pointer into a reference
- D. Delete the original object automatically

### 13. In `void update(int* value) { *value = 50; }`, what does `*value = 50;` modify when called with an integer's address?

- A. The original integer
- B. The pointer variable's name
- C. The function's return type
- D. The integer's address

## Pointers, Arrays, and Pointer Arithmetic

### 14. In most expressions, what does an array name provide when used as a pointer to its first element?

- A. The value of the last element
- B. The address of the first element
- C. The array's length
- D. A null pointer

### 15. If `int values[3] = {10, 20, 30}; int* ptr = values;`, what does `*ptr` evaluate to?

- A. 3
- B. 10
- C. 20
- D. 30

### 16. For a pointer `ptr` to an array, which expression accesses the element at index `i`?

- A. `*(ptr + i)`
- B. `*ptr + i` only
- C. `&(ptr + i)`
- D. `ptr * i`

### 17. If `ptr` points to an array element, what does `ptr + 1` point to when the next element exists?

- A. One byte after `ptr`
- B. The next element of the pointed-to type
- C. The previous element
- D. The end of the program

### 18. If `ptr` points to the last element of an array, which operation reaches the preceding element?

- A. `ptr - 1`
- B. `ptr + 1`
- C. `ptr * 2`
- D. `ptr / 2`

### 19. What does `++ptr` do when the next array element exists?

- A. Increases the pointed-to integer by one
- B. Advances `ptr` to the next element
- C. Makes `ptr` point to the previous element
- D. Deletes the element

## Pointers to Pointers

### 20. What does a declaration such as `int** p2` mean?

- A. `p2` points to a pointer to an integer
- B. `p2` points to two integers side by side
- C. `p2` is an integer with two values
- D. `p2` is always null

### 21. Given `int number = 10; int* ptr = &number; int** p2 = &ptr;`, what does `**p2` evaluate to?

- A. The address of `number`
- B. The value of `number`
- C. The address of `p2`
- D. The value of `ptr` as an integer

## Memory Safety and Array Expressions

### 22. After releasing dynamically allocated memory, why might a program assign `nullptr` to the pointer?

- A. To prevent it from retaining a stale address
- B. To allocate the same memory again
- C. To make the memory larger
- D. To convert it to an array

### 23. Which pair of expressions accesses the same array element for a valid index `i`?

- A. `arr[i]` and `*(arr + i)`
- B. `arr[i]` and `*(arr - i)`
- C. `arr + i` and `*arr + i`
- D. `&arr[i]` and `arr[i]`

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
