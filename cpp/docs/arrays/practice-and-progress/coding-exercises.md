---
layout: page
title: "C++ Array Coding Exercises — Practice Problems and Solutions"
description: "Practice C++ one-dimensional array concepts with coding exercises on sizeof(), even-number filtering, reverse copying, loops, and array element access."
keywords: C++ array coding exercises, C++ array practice problems, one-dimensional array exercises, C++ array examples, sizeof array exercise, copy array elements C++, reverse array C++, even numbers array C++, beginner C++ arrays
---

## Contents

- [C++ One-Dimensional Arrays — Coding Exercises](#cpp-arrays)
  
<a id="cpp-arrays"></a>

# Section 1: `C++ One-Dimensional Arrays`  

## Problem Statement 1: Copying Even Numbers into a Second Array

**Exercise ID:** `ARR-COD-030`

**Solution:** [View Solution](../../solutions/loops/for-solutions.md#loop-cod-030)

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

## Problem Statement 2:  Copying Array Elements in Reverse Order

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

<a id="cpp-2d-arrays"></a>
  
# Section 2: `C++ Two-Dimensional Arrays` 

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

### **Beginner**

**Problem Statement 2: Input and Display a Matrix**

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

### **Intermediate**

**Problem Statement 3: Calculate the Sum of All Elements**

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

**Problem Statement 4: Calculate Row-wise Sum**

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

### **Real-World Application**

**Problem Statement 5: Monthly Sales Record**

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

**Problem Statement 6: Student Marks Management System**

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
  
## 📘 **Related Topics**

- [C++ One-Dimensional Arrays — Syntax & Examples](/cpp/arrays/cpp-arrays)
- [wo-Dimensional Arrays: Declaration, Initialization, and Accessing Elements](/cpp/arrays/two-dimensional-arrays.md)
