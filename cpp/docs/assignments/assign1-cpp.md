---
layout: page
title: "Programming Fundamentals | Assignment C++ Arrays"
description: "CS-303 Assignment 1: array output tracing, debugging, searching, sorting, and a student results program."
keywords: CS-303, C++ assignment, arrays, bubble sort, linear search, two-dimensional arrays
---

## Assignment : C++ Arrays

**Due date:** December 24, 2026

### Submission Instructions

- Submit a **hard copy** of your written answers and program work by the due date.
- Write, compile, and run each programming solution using a C++ programming software or IDE.
- Make sure your name, student ID, course, and assignment number appear on the submission.
- Be prepared to explain your code and discuss your approach in class.

## Part A: Predict the Output

For each snippet, write the exact output. Show a short trace of the loop and explain how you got the result.

### Question 1: Calculate an Array Sum

```cpp
int values[4] = {2, 4, 6, 8};
int total = 0;
for (int i = 0; i < 4; i++)
{
    total += values[i];
}
cout << total;
```

### Question 2: Count Even Values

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
cout << count;
```

## Part B: Find and Fix the Mistakes

For each snippet, identify the mistake, write the corrected code, and briefly explain the correction.

### Question 3: Access the First Matrix Element

The goal is to display the first element of the matrix.

{% raw %}
```cpp
int grid[2][3] = {{1, 2, 3}, {4, 5, 6}};
cout << grid[1][1];
```
{% endraw %}

### Question 4: Print Matrix Rows on Separate Lines

The goal is to display each matrix row on its own line.

{% raw %}
```cpp
int grid[2][2] = {{1, 2}, {3, 4}};
for (int row = 0; row < 2; row++)
{
    for (int column = 0; column < 2; column++)
    {
        cout << grid[row][column] << " ";
    }
    cout << " ";
}
```
{% endraw %}

## Part C: Write and Run the Programs

Write each program in your C++ software or IDE. Compile and run it, then include the source code and output in your submission.

### Question 5: Sort an Array Using Bubble Sort

Store the integers `50`, `20`, `40`, `10`, and `30` in an array. Sort them in ascending order with Bubble Sort. Compare adjacent values and swap them when the left value is greater than the right value. Display the sorted array with the label `Sorted Array:`.

**Requirements:**

- Use a one-dimensional integer array.
- Use nested `for` loops to implement Bubble Sort.
- Use a temporary variable to swap values.
- Keep every array access within the valid index range.

**Expected Output:**

```text
Sorted Array: 10 20 30 40 50
```

### Question 6: Search for a Mark

A teacher stores five students' marks in an array: `75`, `80`, `65`, `90`, and `85`. Ask the user for a mark and use a linear search to find it. If it is present, display its zero-based index; otherwise, display `Element not found`.

**Requirements:**

- Use a one-dimensional integer array and a `for` loop.
- Use a `bool` variable to track whether the mark was found.
- Stop searching after the first match.
- Do not access an index outside the array's valid range.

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

### Question 7: Scenario — School Results Dashboard

A school records the marks of six students in four subjects. Create a program that summarizes the results and identifies the highest mark in each subject.

**Tasks:**

1. Store the marks in a two-dimensional integer array with six rows and four columns.
2. Use nested loops to input each student's marks. Accept values from `0` to `100`; prompt again when a value is outside this range.
3. Display the marks in a table with one row per student and one column per subject.
4. Calculate and display each student's total and average.
5. Calculate and display each subject's average across all six students.
6. Find the highest mark in each subject and display the student number who earned it.
7. Use a one-dimensional array to store the per-student totals or averages.
8. If students tie for the highest mark in a subject, display every student who earned it.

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

