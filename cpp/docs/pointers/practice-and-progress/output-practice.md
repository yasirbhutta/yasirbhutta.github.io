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
