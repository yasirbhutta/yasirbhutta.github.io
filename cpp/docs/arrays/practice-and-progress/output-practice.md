---
layout: page
title: "C++ Arrays Output-Prediction Practice"
description: "Trace C++ array code involving indexing, loops, searching, array length, and two-dimensional arrays."
keywords: C++ array output practice, array tracing questions, C++ array indexing, 2D array output, C++ loop exercises
---

Predict the output of each independent snippet. Assume the required headers are included and `std::` is used.

## One-Dimensional Array Access and Updates

### 1. Access the First and Last Elements

```cpp
int values[4] = {3, 6, 9, 12};
std::cout << values[0] << " " << values[3];
```

### 2. Update an Element

```cpp
int values[3] = {2, 4, 6};
values[1] = values[1] + 5;
std::cout << values[1];
```

### 3. Loop Through an Array

```cpp
int values[3] = {1, 2, 3};
for (int i = 0; i < 3; i++)
{
    std::cout << values[i] << " ";
}
```

### 4. Sum the Elements

```cpp
int values[4] = {2, 4, 6, 8};
int total = 0;
for (int i = 0; i < 4; i++)
{
    total += values[i];
}
std::cout << total;
```

### 5. Count Even Values

```cpp
int values[5] = {2, 7, 4, 9, 6};
int count = 0;
for (int i = 0; i < 5; i++)
{
    if (values[i] % 2 == 0)
    {
        count++;
    }
}
std::cout << count;
```

### 6. Copy an Array in Reverse Order

```cpp
int source[4] = {1, 3, 5, 7};
int reversed[4];
for (int i = 0; i < 4; i++)
{
    reversed[i] = source[3 - i];
}
std::cout << reversed[0] << " " << reversed[3];
```

### 7. Find the Largest Element

```cpp
int values[4] = {8, 3, 12, 5};
int largest = values[0];
for (int i = 1; i < 4; i++)
{
    if (values[i] > largest)
    {
        largest = values[i];
    }
}
std::cout << largest;
```

### 8. Trace a Linear Search

```cpp
int values[5] = {4, 8, 12, 16, 20};
int target = 12;
int index = -1;
for (int i = 0; i < 5; i++)
{
    if (values[i] == target)
    {
        index = i;
        break;
    }
}
std::cout << index;
```

## Array Length

### 9. Calculate the Built-In Array Length

```cpp
int values[] = {11, 22, 33, 44, 55};
int length = sizeof(values) / sizeof(values[0]);
std::cout << length;
```

### 10. Count Elements with a Loop

```cpp
int values[3] = {9, 8, 7};
int count = 0;
for (int value : values)
{
    count++;
}
std::cout << count;
```

## Two-Dimensional Arrays

### 11. Access a Matrix Element

```cpp
int grid[2][2] = { {1, 2}, {3, 4} };
std::cout << grid[1][0];
```

### 12. Display a Matrix with Nested Loops

```cpp
int grid[2][3] = { {1, 2, 3}, {4, 5, 6} };
for (int row = 0; row < 2; row++)
{
    for (int column = 0; column < 3; column++)
    {
        std::cout << grid[row][column] << " ";
    }
    std::cout << std::endl;
}
```

### 13. Sum Each Row

```cpp
int grid[2][3] = { {1, 2, 3}, {4, 5, 6} };
for (int row = 0; row < 2; row++)
{
    int total = 0;
    for (int column = 0; column < 3; column++)
    {
        total += grid[row][column];
    }
    std::cout << total << " ";
}
```

### 14. Find the Number of Matrix Elements

```cpp
int grid[3][4] = {};
std::cout << (sizeof(grid) / sizeof(grid[0][0]));
```

### 15. Update a Matrix Element

```cpp
int marks[2][2] = { {70, 80}, {90, 60} };
marks[0][1] += 5;
std::cout << marks[0][1] << " " << marks[1][0];
```

<details>
<summary>Show answers</summary>

1. `3 12`
2. `9`
3. `1 2 3 ` (with a trailing space)
4. `20`
5. `3`
6. `7 1`
7. `12`
8. `2`
9. `5`
10. `3`
11. `3`
12. `1 2 3 ` then `4 5 6 ` on the next line
13. `6 15 `
14. `12`
15. `85 90`

</details>

## Related Topics

- [C++ One-Dimensional Arrays](/cpp/arrays/cpp-arrays)
- [Finding the Length of a C++ Array](/cpp/arrays/cpp-array-length)
- [C++ Two-Dimensional Arrays](/cpp/arrays/two-dimensional-arrays)
