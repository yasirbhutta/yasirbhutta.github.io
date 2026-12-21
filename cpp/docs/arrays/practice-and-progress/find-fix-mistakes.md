---
layout: page
title: "C++ Arrays: Find and Fix Mistakes"
description: "Debug C++ array code involving declarations, indexes, loops, copying, array length, and two-dimensional arrays."
keywords: C++ array debugging, fix array mistakes, C++ array indexing, array loop boundary, two-dimensional array debugging
---

Find the array-related mistake in each snippet and correct it. Assume `<iostream>` is included and `std::` is used. Each exercise contains one intended mistake.

## Array Declaration, Initialization, and Indexing

### 1. Access the First Element

Correct the index so the first value is displayed.

```cpp
int values[3] = {10, 20, 30};
std::cout << values[3];
```

### 2. Declare an Array with the Correct Syntax

Fix the declaration so it creates an array of five integers.

```cpp
int values(5);
```

### 3. Initialize Every Element

Correct the initializer so the array contains all three stated values.

```cpp
int values[2] = {4, 8, 12};
```

### 4. Use a Valid Index

Fix the access so it displays the final element of this array.

```cpp
int values[4] = {2, 4, 6, 8};
std::cout << values[4];
```

## Loops and Array Operations

### 5. Fix the Loop Boundary

Display all four elements without accessing beyond the array.

```cpp
int values[4] = {1, 2, 3, 4};
for (int i = 0; i <= 4; i++)
{
    std::cout << values[i] << " ";
}
```

### 6. Initialize the Accumulator

Calculate the sum using a valid starting value.

```cpp
int values[3] = {2, 4, 6};
int total;
for (int i = 0; i < 3; i++)
{
    total += values[i];
}
```

### 7. Copy Array Elements

Copy every element from `source` to `destination`.

```cpp
int source[3] = {5, 10, 15};
int destination[3];
destination = source;
```

### 8. Copy Elements in Reverse Order

Fill `reversed` so its values are in the reverse order of `values`.

```cpp
int values[3] = {2, 4, 6};
int reversed[3];
for (int i = 0; i < 3; i++)
{
    reversed[i] = values[i];
}
```

### 9. Calculate the Number of Elements

Correct the expression to calculate the number of elements in this built-in array.

```cpp
int values[5] = {1, 2, 3, 4, 5};
int length = sizeof(values[0]) / sizeof(values);
```

## Two-Dimensional Arrays

### 10. Declare a Matrix Correctly

Declare an integer array with two rows and three columns.

```cpp
int grid[2, 3];
```

### 11. Access a Matrix Element

Correct the indexes to access the first element.

{% raw %}

```cpp
int grid[2][3] = {{1, 2, 3}, {4, 5, 6}};
std::cout << grid[1][1];
```
{% endraw %}

### 12. Set the Row Loop Bound

Update the outer loop so every row of this matrix is visited without going out of range.

```cpp
int grid[2][3] = {};
for (int row = 0; row <= 2; row++)
{
    for (int column = 0; column < 3; column++)
    {
        std::cout << grid[row][column] << " ";
    }
}
```

### 13. Set the Column Loop Bound

Update the inner loop so every column of this matrix is visited safely.

```cpp
int grid[2][3] = {};
for (int row = 0; row < 2; row++)
{
    for (int column = 0; column <= 3; column++)
    {
        std::cout << grid[row][column] << " ";
    }
}
```

### 14. Reset the Row Sum

Make `rowTotal` contain the sum for the current row only.

{% raw %}
```cpp
int grid[2][2] = {{1, 2}, {3, 4}};
int rowTotal = 0;
for (int row = 0; row < 2; row++)
{
    for (int column = 0; column < 2; column++)
    {
        rowTotal += grid[row][column];
    }
    std::cout << rowTotal << " ";
}
```
{% endraw %}

### 15. Print Rows on Separate Lines

Fix the output statement so each matrix row appears on its own line.

{% raw %}
```cpp
int grid[2][2] = {{1, 2}, {3, 4}};
for (int row = 0; row < 2; row++)
{
    for (int column = 0; column < 2; column++)
    {
        std::cout << grid[row][column] << " ";
    }
    std::cout << " ";
}
```
{% endraw %}
<details>
<summary>Show solutions</summary>

1. Use index zero: `std::cout << values[0];`.
2. Use square brackets: `int values[5];`.
3. Declare space for three elements: `int values[3] = {4, 8, 12};`.
4. The last valid index is 3: `std::cout << values[3];`.
5. Use `i < 4` as the loop condition.
6. Initialize the sum: `int total = 0;`.
7. Copy elements in a loop: `for (int i = 0; i < 3; i++) destination[i] = source[i];`.
8. Use the reverse index: `reversed[i] = values[2 - i];`.
9. Divide total array size by one element's size: `sizeof(values) / sizeof(values[0])`.
10. Use two pairs of brackets: `int grid[2][3];`.
11. Use row 0 and column 0: `std::cout << grid[0][0];`.
12. Use `row < 2` for the two-row array.
13. Use `column < 3` for the three-column array.
14. Reset `rowTotal` at the start of each outer loop iteration: place `rowTotal = 0;` inside the row loop before the inner loop.
15. Print a newline after each row: `std::cout << std::endl;`.

</details>

## Related Topics

- [C++ One-Dimensional Arrays](/cpp/arrays/cpp-arrays)
- [Finding the Length of a C++ Array](/cpp/arrays/cpp-array-length)
- [C++ Two-Dimensional Arrays](/cpp/arrays/two-dimensional-arrays)
