---
layout: page
title: "C++ Pointer Review Questions"
description: "Review C++ pointers with questions about memory addresses, dereferencing, functions, arrays, pointer arithmetic, dynamic memory, and const pointers."
keywords: C++ pointer questions, C++ pointers review, dereferencing, null pointer questions, pointer arithmetic, dynamic memory C++
---

Use these questions to explain pointer concepts in your own words and check your understanding of the lesson.

## Variables, Memory, and Pointer Basics

1. What is a variable, and how is it represented in computer memory?
2. What information does a variable have besides its stored value?
3. What does the address-of operator `&` return when applied to a variable?
4. What is a pointer, and what kind of information does it store?
5. How do you declare a pointer to an integer? Explain each part of the declaration.
6. Why should a pointer's type be compatible with the type of the object it points to?
7. If `int number = 100; int* ptr = &number;`, what does `ptr` contain? Does it contain `100`?

## Dereferencing and Modifying Values

8. What does the dereferencing operator `*` do when it is used with a valid pointer?
9. Explain the difference between `number`, `&number`, `ptr`, and `*ptr` when `ptr` points to `number`.
10. How can you use a pointer to change the value of the variable it points to?
11. If `*ptr = 200;` executes and `ptr` points to `number`, which value changes: `ptr`, `number`, or both? Explain.
12. What is a null pointer, and how can you initialize one in modern C++?
13. Why is dereferencing a null pointer unsafe? What should a program check before dereferencing a pointer?

## Pointers and Functions

14. What is the difference between passing an integer to a function by value and passing its address through a pointer?
15. How can a function use a pointer parameter to modify a variable in the calling function?
16. In a function call such as `update(&score)`, what does `&score` provide to the function?
17. Why should a function check that a pointer parameter is valid before using `*parameter` when the function's contract allows null pointers?

## Pointers, Arrays, and Pointer Arithmetic

18. How are an array and a pointer related when the array name is used in most expressions?
19. If `int values[4] = {5, 10, 15, 20}; int* ptr = values;`, what element does `*ptr` access?
20. How can you access array element `i` using a pointer and pointer arithmetic?
21. What does `ptr + 1` mean when `ptr` points to an element in an integer array? Does it necessarily advance by one byte?
22. What is the difference between `++ptr` and `++(*ptr)`?
23. How could you use a pointer to display an array from its last element to its first?
24. Why must a program avoid accessing an array element outside its valid index range?
25. For a valid array index `i`, why do `values[i]` and `*(values + i)` refer to the same element?

## Pointers to Pointers

26. What does a pointer-to-pointer declaration such as `int** p2` mean?
27. If `p2` points to an integer pointer `ptr`, what does `*p2` represent? What does `**p2` access?
28. Give one situation where a program might use a pointer to a pointer.

## Dynamic Memory and Memory Safety

29. What does the `new` operator do, and what does it return?
30. What is the difference between allocating one integer with `new int` and allocating an integer array with `new int[size]`?
31. Which delete expression matches `new int`, and which matches `new int[size]`?
32. Why should dynamically allocated memory be released when it is no longer needed?
33. Why can assigning `nullptr` after deleting an object help prevent pointer mistakes?
34. Name two common pointer errors from the lesson and describe how to avoid each one.

## Const Pointers and Review Challenge

35. What can and cannot be changed through a pointer declared as `const int* ptr`?
36. What can and cannot be changed through a pointer declared as `int* const ptr`?
37. How does `const int* const ptr` differ from both `const int* ptr` and `int* const ptr`?
38. A dynamically allocated array stores student marks. Describe the steps to allocate it, read and display its values through a pointer, and release its memory correctly.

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
