---
layout: page
title: "C++ Array Output-Prediction Practice"
description: "Practice tracing C++ array programs and predicting their output, including indexing, loops, and simple array updates."
keywords: C++ array output questions, predict C++ output, C++ array indexing practice, C++ loop exercises, array tracing questions
---

## Instructions

Trace each program by hand and write its exact output. Assume the input shown in each question.

## Question 1: Accessing Elements

```cpp
int values[4] = {3, 6, 9, 12};
cout << values[0] << " " << values[3];
```

## Question 2: Updating an Element

```cpp
int values[3] = {2, 4, 6};
values[1] = values[1] + 5;
cout << values[1];
```

## Question 3: Looping Through an Array

```cpp
int values[3] = {1, 2, 3};
for (int i = 0; i < 3; i++) {
    std::cout << values[i] << " ";
}
```

## Question 4: Calculating a Sum

```cpp
int values[4] = {2, 4, 6, 8};
int total = 0;
for (int i = 0; i < 4; i++) {
    total += values[i];
}
std::cout << total;
```

## Question 5: Two-Dimensional Array

```cpp
int grid[2][2] = {{1, 2}, {3, 4}};
std::cout << grid[1][0];
```

<details>
<summary>Show answers</summary>

1. `3 12`
2. `9`
3. `1 2 3 ` (there is a trailing space)
4. `20`
5. `3`

</details>

## 📘 **Related Topics**

- [C++ One-Dimensional Arrays — Syntax & Examples](/cpp/arrays/cpp-arrays)
- [wo-Dimensional Arrays: Declaration, Initialization, and Accessing Elements](/cpp/arrays/two-dimensional-arrays.md)

