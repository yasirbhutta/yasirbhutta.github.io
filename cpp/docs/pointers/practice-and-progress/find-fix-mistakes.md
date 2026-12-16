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
