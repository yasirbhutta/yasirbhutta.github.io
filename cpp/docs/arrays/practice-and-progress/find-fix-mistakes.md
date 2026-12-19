---
layout: page
title: "C++ Array Debugging Exercises: Find and Fix Mistakes"
description: "Practice debugging C++ arrays by fixing indexing, loop-bound, initialization, and array-copying mistakes."
keywords: C++ array debugging, fix C++ array mistakes, array indexing practice, C++ loop boundary, C++ array exercises
---

## Instructions

Each snippet contains a mistake or unsafe assumption. Identify the problem and rewrite the code so it works for the stated task.

### Exercise 1: Array Index

Print the first value in the array.

```cpp
int values[3] = {10, 20, 30};
std::cout << values[3];
```

### Exercise 2: Loop Bound

Display all four elements without reading past the end of the array.

```cpp
int values[4] = {1, 2, 3, 4};
for (int i = 0; i <= 4; i++) {
    std::cout << values[i] << " ";
}
```

### Exercise 3: Initialize the Sum

Calculate the sum of the array elements.

```cpp
int values[3] = {2, 4, 6};
int total;
for (int i = 0; i < 3; i++) {
    total += values[i];
}
```

### Exercise 4: Copy Array Elements

Copy all three values from `source` into `destination`.

```cpp
int source[3] = {5, 10, 15};
int destination[3];
destination = source;
```

<details>
<summary>Show solutions</summary>

1. Use `values[0]` for the first element; valid indexes are `0`, `1`, and `2`.
2. Change the condition to `i < 4`.
3. Initialize with `int total = 0;` before the loop.
4. Copy the elements in a loop, for example: `for (int i = 0; i < 3; i++) destination[i] = source[i];`.

</details>

## 📘 **Related Topics**

- [C++ One-Dimensional Arrays — Syntax & Examples](/cpp/arrays/cpp-arrays)
- [wo-Dimensional Arrays: Declaration, Initialization, and Accessing Elements](/cpp/arrays/two-dimensional-arrays.md)
