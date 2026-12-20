---
layout: page
title: "C++ Arrays: Multiple-Choice Questions"
description: "Review C++ one-dimensional and two-dimensional arrays, indexing, loops, array length, and common operations."
keywords: C++ arrays quiz, one dimensional array MCQs, two dimensional arrays quiz, array indexing, C++ array length
---

Choose the best answer.

## Array Basics, Declaration, and Indexing

### 1. What does a C++ array store?

- A. A fixed-size sequence of elements of the same type
- B. A single value with multiple names
- C. Values that must all have different types
- D. Only text characters

### 2. What is the index of the first element in a C++ array?

- A. `-1`
- B. `0`
- C. `1`
- D. It depends on the array type

### 3. In `int scores[5];`, what is the last valid index?

- A. `3`
- B. `4`
- C. `5`
- D. `6`

### 4. Which declaration creates an integer array with four elements?

- A. `int values(4);`
- B. `int values[4];`
- C. `array int values[4];`
- D. `int[4] values;`

### 5. What value is stored at index 2 in `int data[4] = {3, 6, 9, 12};`?

- A. `3`
- B. `6`
- C. `9`
- D. `12`

### 6. What happens when a program accesses an array outside its valid index range?

- A. C++ automatically expands the array
- B. The first element is returned
- C. The behavior is undefined
- D. The program always prints zero

### 7. What does `int values[] = {2, 4, 6};` allow the compiler to do?

- A. Infer the array size from the initializer
- B. Store values of different types
- C. Make the array grow later
- D. Set every element to zero

## Array Traversal and Common Operations

### 8. Which loop condition visits every element of `int values[5]` using index `i` from zero?

- A. `i <= 5`
- B. `i < 5`
- C. `i > 5`
- D. `i == 5`

### 9. What is the purpose of initializing a sum variable to zero before adding array elements?

- A. It sets the first array element to zero
- B. It gives the accumulator a known starting value
- C. It calculates the array length
- D. It prevents the loop from running

### 10. What is the sum of `{2, 4, 6}`?

- A. `10`
- B. `12`
- C. `14`
- D. `24`

### 11. Which condition identifies an even integer `value`?

- A. `value / 2 == 0`
- B. `value % 2 == 0`
- C. `value % 2 == 1`
- D. `value + 2 == 0`

### 12. How can elements of one built-in array be copied into another array of the same size?

- A. `destination = source;`
- B. Copy each element, for example with a loop
- C. `destination == source;`
- D. `copy(destination);`

### 13. For an array of length `n`, which expression reads its elements in reverse order as `i` goes from 0 to `n - 1`?

- A. `values[i]`
- B. `values[n - 1 - i]`
- C. `values[n + i]`
- D. `values[i - n]`

### 14. What does a linear search do?

- A. Checks elements one by one until a match is found or the array ends
- B. Sorts all elements automatically
- C. Checks only the final element
- D. Reverses the array before searching

### 15. In bubble sort, what does a pass through adjacent elements do when they are out of order?

- A. Swaps them
- B. Deletes both elements
- C. Doubles their values
- D. Moves them to a new array automatically

## Array Length

### 16. For a built-in array in the same scope, what does `sizeof(values) / sizeof(values[0])` calculate?

- A. The number of array elements
- B. The index of the last element
- C. The value of the first element
- D. The number of bytes in one element

### 17. Which standard function can find the length of a null-terminated C-style character string?

- A. `sizeof()`
- B. `strlen()`
- C. `std::size()`
- D. `countchar()`

### 18. What header provides `std::strlen`?

- A. `<iostream>`
- B. `<cstring>`
- C. `<array>`
- D. `<string.h++>`

### 19. In C++17 and later, which function can report the number of elements in a built-in array?

- A. `std::size(values)`
- B. `std::length(values)`
- C. `values.sizeof()`
- D. `array_count(values)`

### 20. Why should the length usually be passed separately when a built-in array is passed to a function?

- A. The array parameter does not carry its element count
- B. Functions cannot receive arrays
- C. The length is always negative
- D. The function changes every array into a string

## Two-Dimensional Arrays

### 21. What does a two-dimensional array organize?

- A. Values in rows and columns
- B. Only one value
- C. Different data types in each element
- D. Functions in a list

### 22. How many elements are in `int grid[3][4];`?

- A. `7`
- B. `12`
- C. `16`
- D. `34`

### 23. Which expression accesses the first element of `int grid[2][3];`?

- A. `grid[1][1]`
- B. `grid[0][0]`
- C. `grid[2][3]`
- D. `grid[0][3]`

### 24. What does `grid[1][2]` refer to?

- A. Row 1, column 2, counting from 1
- B. Second row, third column
- C. Third row, second column
- D. The last element of any 2D array

### 25. Which loop structure is commonly used to visit every element of a 2D array?

- A. One `if` statement
- B. Nested loops
- C. A `switch` statement only
- D. A single loop that never uses indexes

### 26. In a common nested-loop traversal, what does the outer loop usually control?

- A. Rows
- B. Columns only
- C. The array's data type
- D. The program's return value

### 27. Which declaration creates a 2-row, 3-column integer array?

- A. `int grid[2, 3];`
- B. `int grid[2][3];`
- C. `int grid(2)(3);`
- D. `int[2][3] grid;`

### 28. How many values are needed to fully initialize `int grid[2][3]`?

- A. `2`
- B. `3`
- C. `5`
- D. `6`

### 29. Which is a valid nested-loop condition for rows of `int grid[2][3]`?

- A. `row < 2`
- B. `row <= 2`
- C. `row < 3` only
- D. `row != 0`

### 30. A weekly record stores 7 days of temperatures for 2 cities. Which array shape fits that data?

- A. `int temperatures[2][7];`
- B. `int temperatures[9];`
- C. `int temperatures[7][7];`
- D. `int temperatures[2];`

<details>
<summary>Show answers</summary>

1. A  2. B  3. B  4. B  5. C  6. C  7. A  8. B  9. B  10. B<br>
11. B  12. B  13. B  14. A  15. A  16. A  17. B  18. B  19. A  20. A<br>
21. A  22. B  23. B  24. B  25. B  26. A  27. B  28. D  29. A  30. A

</details>

## Related Topics

- [C++ One-Dimensional Arrays](/cpp/arrays/cpp-arrays)
- [Finding the Length of a C++ Array](/cpp/arrays/cpp-array-length)
- [C++ Two-Dimensional Arrays](/cpp/arrays/two-dimensional-arrays)
