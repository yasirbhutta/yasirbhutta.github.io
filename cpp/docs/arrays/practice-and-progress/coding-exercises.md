---
layout: page
title: "C++ Array Coding Exercises — Practice Problems and Solutions"
description: "Practice C++ one-dimensional and two-dimensional arrays with exercises on indexing, loops, array length, copying, and matrix calculations."
keywords: C++ array coding exercises, one-dimensional array exercises, two-dimensional array exercises, array length, matrix practice, array copying
---

## Contents

- [One-Dimensional Arrays](#cpp-arrays)
- [Two-Dimensional Arrays](#cpp-2d-arrays)
  
<a id="cpp-arrays"></a>

## One-Dimensional Arrays

### Problem Statement 1: Copy Even Numbers into a Second Array

**Exercise ID:** `ARR-COD-030`

**Solution:** [View Solution](/cpp/solutions/loops/for-solutions.md#loop-cod-030)

Write a C++ program that stores 10 integers in the first array. Copy only the even numbers from the first array into a second array.

**Tasks:**

1. Declare and initialize the first array with 10 integers.
2. Calculate the length of the first array using `sizeof()`.
3. Declare a second array to store even numbers.
4. Use a `for` loop to check each element of the first array.
5. Copy only even numbers into the second array.
6. Display the elements of the second array.

**Requirements:**

- Use two separate arrays.
- Use `sizeof()` to calculate the first array's length.
- Use the modulus operator (`%`) to identify even numbers.
- Use a `for` loop to process array elements.
- Use a separate variable to track the number of even numbers copied.
- Display only the even numbers stored in the second array.

### Problem Statement 2: Copy Array Elements in Reverse Order

Write a C++ program that stores 7 integers in the first array and copies all its elements into a second array in reverse order.

**Tasks:**

1. Declare and initialize the first array with 7 integers.
2. Calculate the length of the first array using `sizeof()`.
3. Declare a second array of the same size.
4. Use a `for` loop to access the elements of the first array in reverse order.
5. Copy the elements into the second array.
6. Display the elements of the second array.

**Requirements:**

- Use two separate arrays.
- Use `sizeof()` to calculate the array length.
- Use a `for` loop for copying elements.
- Use the expression `first[arr_size - 1 - i]` to access elements in reverse order.
- Store the reversed elements in the second array.
- Display the second array after copying.

### Problem Statement 3: Sort an Array Using Bubble Sort

Write a C++ program that stores the integers `50`, `20`, `40`, `10`, and `30` in an array. Sort the values in ascending order using Bubble Sort. Compare adjacent elements and swap them when the left element is greater than the right element. Display the sorted array with the label `Sorted Array:`.

**Tasks:**

1. Declare and initialize an integer array with the five values `50`, `20`, `40`, `10`, and `30`.
2. Use an outer loop to make passes through the array.
3. Use an inner loop to compare adjacent elements.
4. Swap adjacent elements when they are out of ascending order.
5. Display all elements after sorting.

**Requirements:**

- Use a one-dimensional integer array.
- Implement Bubble Sort with nested `for` loops.
- Use a temporary variable to swap array elements.
- Avoid comparing beyond the last valid element.
- Display the result in ascending order.

**Expected Output:**

```text
Sorted Array: 10 20 30 40 50
```

### Problem Statement 4: Search for a Mark in an Array

A teacher stores five students' marks in an array: `75`, `80`, `65`, `90`, and `85`. Write a C++ program that asks the user for a mark and uses a linear search to find it. If the mark is found, display its index; otherwise, display `Element not found`.

**Tasks:**

1. Declare and initialize an integer array with the five marks.
2. Ask the user to enter a mark to search for.
3. Use a loop to compare the search value with each array element.
4. If a match is found, display its zero-based index and stop searching.
5. If no match is found after checking the array, display `Element not found`.

**Requirements:**

- Use a one-dimensional integer array and a `for` loop.
- Use a `bool` variable to track whether the mark was found.
- Do not access an index outside the array's valid range.
- Report the first matching index if a value appears more than once.

**Sample Output (mark found):**

```text
Enter marks to search: 90
Element found at index: 3
```

**Sample Output (mark not found):**

```text
Enter marks to search: 70
Element not found
```

<a id="cpp-2d-arrays"></a>
  
## Two-Dimensional Arrays

### Basic Matrix Input and Display

**Problem Statement 3: Display a 3 × 3 Matrix**

Write a C++ program to declare and initialize a 3 × 3 integer array and display all its elements using nested loops.

**Tasks:**

1. Declare a two-dimensional integer array with 3 rows and 3 columns.
2. Initialize the array with nine integer values.
3. Use nested `for` loops to access the array elements.
4. Display all elements in matrix form.

**Requirements:**

- Use a two-dimensional integer array.
- Initialize nine integer values.
- Use nested `for` loops.
- Display the elements in rows and columns.

**Problem Statement 4: Input and Display a Matrix**

Write a C++ program that takes nine integers from the user, stores them in a 3 × 3 matrix, and displays the matrix.

**Tasks:**

1. Declare a two-dimensional integer array with 3 rows and 3 columns.
2. Use nested `for` loops to input nine integers from the user.
3. Store the entered values in the array.
4. Use nested `for` loops to display the array elements.
5. Display the matrix in rows and columns.

**Requirements:**

- Use a two-dimensional integer array.
- Use nested `for` loops for input.
- Use nested `for` loops for output.
- Display the matrix in proper row and column format.

### Matrix Calculations

**Problem Statement 5: Calculate the Sum of All Elements**

Write a C++ program to input a 3 × 3 matrix and calculate the sum of all its elements.

**Tasks:**

1. Declare a two-dimensional integer array with 3 rows and 3 columns.
2. Initialize a variable to store the total sum.
3. Use nested `for` loops to input nine integers.
4. Add each array element to the total sum.
5. Display the sum of all elements.

**Requirements:**

- Use a two-dimensional integer array.
- Use nested `for` loops to input and access elements.
- Use an accumulator variable to calculate the sum.
- Display the total sum.

**Problem Statement 6: Calculate Row-Wise Sums**

Write a C++ program to input a 3 × 4 matrix and calculate the sum of each row separately.

**Tasks:**

1. Declare a two-dimensional integer array with 3 rows and 4 columns.
2. Use nested `for` loops to input 12 integers.
3. Use an outer loop to process each row.
4. Initialize a sum variable for each row.
5. Use an inner loop to calculate the sum of each row.
6. Display the sum of all three rows separately.

**Requirements:**

- Use a two-dimensional integer array with 3 rows and 4 columns.
- Input 12 integers from the user.
- Use nested `for` loops.
- Calculate the sum of each row separately.
- Display the three row-wise sums.

### Real-World Matrix Applications

**Problem Statement 7: Monthly Sales Record**

A shop maintains the sales records of four products for three months.

Write a C++ program to store and display the sales of each product and calculate the total sales.

**Tasks:**

1. Declare a two-dimensional array with 4 rows and 3 columns.
2. Use nested `for` loops to input sales values for four products over three months.
3. Calculate the total sales of each product.
4. Calculate the total sales of all four products.
5. Display the monthly sales records of all products.
6. Display the total sales of each product and the overall sales.

**Requirements:**

- Use a two-dimensional integer array with 4 rows and 3 columns.
- Take sales values from the user.
- Use nested `for` loops for input and processing.
- Calculate the total sales of each product.
- Calculate the total sales for all products.
- Display the results clearly.

**Problem Statement 8: Student Marks Management System**

A teacher wants to maintain the marks of five students in four subjects.

Write a C++ program to input and display student marks and calculate the total and average marks of each student.

**Tasks:**

1. Declare a two-dimensional integer array with 5 rows and 4 columns.
2. Use nested `for` loops to input marks for five students in four subjects.
3. Calculate the total marks of each student.
4. Calculate the average marks of each student.
5. Display the marks of all students.
6. Display the total and average marks of each student.

**Requirements:**

- Use a two-dimensional integer array with 5 rows and 4 columns.
- Take marks from the user.
- Use nested `for` loops for input and processing.
- Calculate the total marks of each student.
- Calculate the average marks of each student.
- Display the results clearly.

### Scenario-Based Assignment: School Results Dashboard

A school records the marks of six students in four subjects. The teacher wants a program that summarizes the class results and identifies the strongest performance in each subject.

**Assignment:** Write a C++ program that stores the marks in a two-dimensional array and displays a results report.

**Tasks:**

1. Declare a two-dimensional integer array for six students and four subjects.
2. Use nested loops to input each student's marks. Accept marks from `0` to `100` and ask again if an entered mark is outside this range.
3. Display the marks in a table, with one row per student and one column per subject.
4. Calculate and display each student's total and average marks.
5. Calculate and display the average mark for each subject across all six students.
6. Find and display the highest mark in each subject and the student number who earned it.
7. Use a one-dimensional array to store the totals or averages for the six students.
8. Use the array's dimensions or element count consistently in loop bounds so no access goes outside the arrays.

**Requirements:**

- Use a two-dimensional array to store the marks.
- Use a one-dimensional array for per-student totals or averages.
- Use nested loops for input and traversing the marks table.
- Initialize every accumulator before using it.
- Use zero-based indexes in array accesses and show student and subject numbers starting from 1 in the report.
- Handle ties for the highest subject mark by displaying every student who earned the top mark.

**Sample Input:**

```text
Student 1: 80 75 90 85
Student 2: 65 70 72 68
Student 3: 92 88 95 90
Student 4: 78 82 80 84
Student 5: 88 91 87 89
Student 6: 70 73 76 71
```

**Expected Output:**

```text
Student 1 | Total: 330 | Average: 82.5
Student 2 | Total: 275 | Average: 68.75
Student 3 | Total: 365 | Average: 91.25
Student 4 | Total: 324 | Average: 81
Student 5 | Total: 355 | Average: 88.75
Student 6 | Total: 290 | Average: 72.5

Subject averages: 78.83 79.83 83.33 81.17
Highest marks: Subject 1 = 92 (Student 3)
               Subject 2 = 91 (Student 5)
               Subject 3 = 95 (Student 3)
               Subject 4 = 90 (Student 3)
```
  
## 📘 **Related Topics**

- [C++ One-Dimensional Arrays — Syntax & Examples](/cpp/arrays/cpp-arrays)
- [wo-Dimensional Arrays: Declaration, Initialization, and Accessing Elements](/cpp/arrays/two-dimensional-arrays.md)
