---
layout: page
title: "C++ Basics: Find and Fix Mistakes"
description: "Practice debugging beginner C++ code by finding mistakes in declarations, assignment, arithmetic, and output."
keywords: C++ debugging practice, fix C++ errors, C++ beginner exercises, variables and operators C++, C++ syntax practice
---

## Instructions

Find the problem in each snippet, then rewrite the code. Assume the required headers are included.

### Exercise 1: Assignment

Set `score` to 10.

```cpp
int score == 10;
```

### Exercise 2: Variable Type

Store the whole number 25 in `count`.

```cpp
string count = 25;
```

### Exercise 3: Integer Division

Display the result as a decimal number.

```cpp
int first = 5;
int second = 2;
std::cout << first / second;
```

### Exercise 4: Output

Display the value stored in `age`.

```cpp
int age = 20;
std::cout << "age";
```

<details>
<summary>Show solutions</summary>

1. Use `int score = 10;` (`=` assigns a value; `==` compares values).
2. Use `int count = 25;`.
3. Convert at least one operand before division, for example `std::cout << static_cast<double>(first) / second;`.
4. Use `std::cout << age;` to display the variable's value.

</details>
