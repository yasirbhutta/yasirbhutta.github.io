---
layout: page
title: "Two-Dimensional Arrays: Declaration, Initialization, and Accessing Elements"
description: "Learn two-dimensional arrays in C++. Understand rows and columns, array declaration, initialization, accessing elements, and nested loops through beginner-friendly examples and real-world programming exercises."
keywords: C++ two-dimensional arrays, 2D arrays in C++, two-dimensional array declaration, array initialization C++, accessing array elements, nested loops in C++, 2D array examples, C++ programming for beginners, matrix in C++
---

## **Learning Objectives**

After completing this lesson, students will be able to:

1. Understand the concept of two-dimensional arrays.
2. Identify rows and columns in an array.
3. Declare and initialize a two-dimensional array.
4. Access and display individual array elements.
5. Use nested loops to process array elements.
6. Modify programs to solve real-world problems.

## **1. Introduction to Two-Dimensional Arrays**

In C++, a **two-dimensional array (2D array)** is a collection of elements of the same data type arranged in rows and columns.

It is useful when we need to store data in a table format.

For example:

- Student marks in different subjects.
- Monthly sales of different products.
- Temperature records for different cities.
- Seats in a classroom.
- Student attendance records.

### **Real-Life Example: Student Marks**

Suppose a teacher wants to store the marks of 3 students in 4 subjects.

Instead of declaring 12 separate variables, we can use a two-dimensional array.

[Learn Slicing in 2D Arrays | Indexing and Slicing](https://images.openai.com/static-rsc-4/6MMuqjQjhTi84-NxXl2FZSNHpYw4J-S1VhQyc6pXzGwBBuekj3KdYzYU80hsP-_pKHdysMFYZUWuHs9CcAPIBYPJkPQSuIu1GLS6uWssKcPddVljhYPf4lhB4c3yprCqG292k9HY7723e2mKZLJSoqQfKUqtWbNHwN3BNP0AalU?purpose=inline)

| Student   | English | Maths | Computer | Physics |
| --------- | ------- | ----- | -------- | ------- |
| Student 1 | 75      | 80    | 85       | 90      |
| Student 2 | 65      | 70    | 75       | 80      |
| Student 3 | 85      | 90    | 95       | 88      |

Here:

- Rows represent students.
- Columns represent subjects.
- Each cell contains one student's marks in a particular subject.

**Remember:** A two-dimensional array is like a table containing rows and columns.

## **2. Structure of a Two-Dimensional Array**

Consider the following array:

```cpp
int marks[3][4];
```

This array contains:

- 3 rows.
- 4 columns.
- 12 total elements.

**Total Elements = Rows × Columns**

\\[ 3 \times 4 = 12 \\]

### Understanding Array Indexes

In C++, array indexing starts from **0**, not 1. Each element in a two-dimensional array is identified by two indexes:

- **First index:** Represents the row number.
- **Second index:** Represents the column number.

Consider the following two-dimensional array:

```cpp
int marks[3][4] = {
    {75, 80, 85, 90},
    {65, 70, 75, 80},
    {85, 90, 95, 88}
};

**Important:** The first index represents the row, and the second index represents the column.

## **3. Declaration of a Two-Dimensional Array**

To declare a two-dimensional array, use the following syntax:

```cpp
dataType arrayName[rows][columns];
```

**Example:**

```cpp
int marks[3][4];
```

Understanding the code:

| Part    | Meaning           |
| ------- | ----------------- |
| `int`   | Data type         |
| `marks` | Array name        |
| `[3]`   | Number of rows    |
| `[4]`   | Number of columns |

This declaration creates an integer array with 3 rows and 4 columns.

Other examples:

```cpp
float temperature[7][2];

char seats[5][6];

double sales[12][4];
```

## **4. Initialization of a Two-Dimensional Array**

Initialization means assigning values to an array when it is declared.

**Example:**

```cpp
int marks[3][4] = {
    {75, 80, 85, 90},
    {65, 70, 75, 80},
    {85, 90, 95, 88}
};
```

Understanding the code:

- The first set of braces `{75, 80, 85, 90}` represents the first row.
- The second set represents the second row.
- The third set represents the third row.
- Each row contains four elements.

### **Another Way to Initialize**

We can also initialize the array without separate row braces:

```cpp
int marks[3][4] = {
    75, 80, 85, 90,
    65, 70, 75, 80,
    85, 90, 95, 88
};
```

C++ fills the array row by row.

## **5. Accessing Elements of a Two-Dimensional Array**

We can access an individual element using its row and column indexes.

**Syntax:**

```cpp
arrayName[rowIndex][columnIndex];
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks[3][4] = {
        {75, 80, 85, 90},
        {65, 70, 75, 80},
        {85, 90, 95, 88}
    };

    cout << marks[0][0] << endl;
    cout << marks[1][2] << endl;
    cout << marks[2][3] << endl;

    return 0;
}
```

### **Understand the Code**

| Statement     | Output | Explanation              |
| ------------- | ------ | ------------------------ |
| `marks[0][0]` | 75     | First row, first column  |
| `marks[1][2]` | 75     | Second row, third column |
| `marks[2][3]` | 88     | Third row, fourth column |

**Program Output:**

```cpp
75
75
88
```

### **Modify the Code – Practice 1**

Try making the following changes:

1. Display the value at `marks[0][2]`.
2. Display the value at `marks[1][3]`.
3. Display the value at `marks[2][0]`.
4. Change the value of `marks[0][0]` from `75` to `95`.
5. Display the updated value.

## **6. Displaying All Elements Using Nested Loops**

A nested loop means placing one loop inside another loop.

To display all elements of a two-dimensional array:

- The outer loop controls the rows.
- The inner loop controls the columns.

### **Example: Display Student Marks**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks[3][4] = {
        {75, 80, 85, 90},
        {65, 70, 75, 80},
        {85, 90, 95, 88}
    };

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 4; j++)
        {
            cout << marks[i][j] << " ";
        }

        cout << endl;
    }

    return 0;
}
```

### **Understanding the Code**

**Outer Loop:**

```cpp
for (int i = 0; i < 3; i++)
```

- `i` represents the row index.
- The loop runs three times.
- It processes rows 0, 1, and 2.

**Inner Loop:**

```cpp
for (int j = 0; j < 4; j++)
```

- `j` represents the column index.
- The loop runs four times for each row.
- It accesses all columns of the current row.

**Display Statement:**

```cpp
cout << marks[i][j] << " ";
```

This statement displays the element at the current row and column.

```cpp
cout << endl;
```

Moves the cursor to the next line after displaying one complete row.

### **Program Output**

```cpp
75 80 85 90
65 70 75 80
85 90 95 88
```

### **Dry Run**

Consider the first row:

| i (Row) | j (Column) | Element | Output |
| ------- | ---------- | ------- | ------ |
| 0       | 0          | 75      | 75     |
| 0       | 1          | 80      | 80     |
| 0       | 2          | 85      | 85     |
| 0       | 3          | 90      | 90     |

After completing four columns, the inner loop stops and the outer loop moves to the next row.

**Remember:** The inner loop completes all its iterations before the outer loop moves to the next iteration.

## **7. Taking Input from the User**

So far, we have initialized array values in the program. Now, let's learn how to take values from the user.

### **Example: Input and Display Marks**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks[3][4];

    // Input marks
    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 4; j++)
        {
            cout << "Enter marks: ";
            cin >> marks[i][j];
        }
    }

    // Display marks
    cout << "\nStudent Marks:\n";

    for (int i = 0; i < 3; i++)
    {
        for (int j = 0; j < 4; j++)
        {
            cout << marks[i][j] << " ";
        }

        cout << endl;
    }

    return 0;
}
```

### **Understanding the Code**

**Step 1: Declare the array**

```cpp
int marks[3][4];
```

Creates an array with 3 rows and 4 columns.

**Step 2: Take input**

```cpp
cin >> marks[i][j];
```

Stores the entered value at the current row and column.

**Step 3: Display input values**

```cpp
cout << marks[i][j] << " ";
```

Displays the stored values.

### **Sample Input**

```cpp
Enter marks: 75
Enter marks: 80
Enter marks: 85
Enter marks: 90
Enter marks: 65
Enter marks: 70
Enter marks: 75
Enter marks: 80
Enter marks: 85
Enter marks: 90
Enter marks: 95
Enter marks: 88
```

### **Sample Output**

```cpp
Student Marks:

75 80 85 90
65 70 75 80
85 90 95 88
```

## **8. Real-World Example: Weekly Temperature Records**

Suppose a weather department wants to record the morning and evening temperatures of three cities for one day.

We can use a two-dimensional array to store this information.

[Exercices - 01-Nombres Relatifs](https://images.openai.com/static-rsc-4/kU-MxVoI65E-LUU1LDcit8F08HZH6CqnhnTV4kNAFS9fv8M9ngnqO6WQGUR2nYwhTR_I0PUJ936DaZRh_Qc05jEAlFsw-muRajfcfOtxtPwRIL4-tlztJjJnErPDR--QA84GDpRTYsH2P5RVSdYMcNFqBBsTpa8t4FYgIjEFFoI?purpose=inline)

[monsieur-garcia.prof](https://monsieur-garcia.prof/Divers/Archives/2024-2025/Cinqui%C3%A8me/01-Nombres_Relatifs/Exercices)

### **Program: Store and Display Temperature**

```cpp
#include <iostream>
using namespace std;

int main()
{
    float temperature[3][2];

    // Input temperatures
    for (int i = 0; i < 3; i++)
    {
        cout << "Enter temperatures for City "
             << i + 1 << endl;

        for (int j = 0; j < 2; j++)
        {
            if (j == 0)
                cout << "Morning: ";
            else
                cout << "Evening: ";

            cin >> temperature[i][j];
        }
    }

    // Display temperatures
    cout << "\nTemperature Report\n";

    for (int i = 0; i < 3; i++)
    {
        cout << "City " << i + 1 << ": ";

        for (int j = 0; j < 2; j++)
        {
            cout << temperature[i][j] << " ";
        }

        cout << endl;
    }

    return 0;
}
```

### **Understanding the Code**

```cpp
float temperature[3][2];
```

Creates an array with 3 rows and 2 columns.

- Rows represent three cities.
- Column 0 represents morning temperature.
- Column 1 represents evening temperature.

```cpp
if (j == 0)
    cout << "Morning: ";
else
    cout << "Evening: ";
```

This condition displays the appropriate label according to the column index.

**Sample Input:**

```cpp
City 1: 25 35
City 2: 28 38
City 3: 22 32
```

**Sample Output:**

```cpp
Temperature Report

City 1: 25 35
City 2: 28 38
City 3: 22 32
```

### **Modify the Code – Practice 2**

Make the following modifications:

1. Change the number of cities from 3 to 5.
2. Add a third column for night temperature.
3. Display morning, evening, and night temperatures.
4. Calculate and display the average temperature of each city.

## **9. Real-World Example: Student Attendance Record**

A university wants to maintain the attendance record of five students for four days.

We can represent this information using a two-dimensional array.

- Rows represent students.
- Columns represent days.
- `1` represents Present.
- `0` represents Absent.

### **Program: Student Attendance**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int attendance[5][4] = {
        {1, 1, 0, 1},
        {1, 0, 1, 1},
        {1, 1, 1, 1},
        {0, 1, 1, 0},
        {1, 1, 0, 1}
    };

    for (int i = 0; i < 5; i++)
    {
        cout << "Student " << i + 1 << ": ";

        for (int j = 0; j < 4; j++)
        {
            if (attendance[i][j] == 1)
                cout << "P ";
            else
                cout << "A ";
        }

        cout << endl;
    }

    return 0;
}
```

**Program Output:**

```cpp
Student 1: P P A P
Student 2: P A P P
Student 3: P P P P
Student 4: A P P A
Student 5: P P A P
```

### **Understanding the Code**

```cpp
if (attendance[i][j] == 1)
```

Checks whether the student is present.

```cpp
cout << "P ";
```

Displays P for Present.

```cpp
cout << "A ";
```

Displays A for Absent.

### **Modify the Code – Practice 3**

1. Take attendance input from the user instead of initializing values.
2. Change the number of students to 10.
3. Change the number of days to 5.
4. Count and display the total present days for each student.
5. Display the total number of absences for each student.

## **10. Important Points to Remember**

| Concept        | Explanation                         |
| -------------- | ----------------------------------- |
| 2D Array       | Stores elements in rows and columns |
| Declaration    | `int arr[3][4];`                    |
| Initialization | Assigning values during declaration |
| Row Index      | Identifies the row                  |
| Column Index   | Identifies the column               |
| First Index    | Starts from 0                       |
| Nested Loops   | Used to process rows and columns    |
| Total Elements | Rows × Columns                      |

**Important:** Always use valid row and column indexes. For an array declared as `int arr[3][4]`, valid row indexes are 0–2 and valid column indexes are 0–3.

## **11. Programming Exercises**

Try these exercises to improve your understanding and programming skills.

Beginner

**Exercise 1: Display a 3 × 3 Matrix**

Write a C++ program to declare and initialize a 3 × 3 integer array. Display all elements using nested loops.

**Requirements:**

- Declare a two-dimensional array.
- Initialize nine integer values.
- Display the elements in matrix form.

  Beginner

  **Exercise 2: Input and Display a Matrix**

Write a program that takes nine integers from the user and displays them in a 3 × 3 matrix.

**Requirements:**

- Use nested loops for input.
- Use nested loops for output.
- Display the matrix in rows and columns.

  Intermediate

  **Exercise 3: Calculate the Sum of All Elements**

Write a program to input a 3 × 3 matrix and calculate the sum of all its elements.

**Requirements:**

- Declare and input a 3 × 3 array.
- Use nested loops to access elements.
- Calculate the total sum.
- Display the result.

  Intermediate

  **Exercise 4: Calculate Row-wise Sum**

Write a program to input a 3 × 4 matrix and calculate the sum of each row separately.

**Requirements:**

- Input 12 integers.
- Calculate the sum of each row.
- Display the sum of all three rows.

  Real-World Application

  **Exercise 5: Monthly Sales Record**

A shop maintains the sales records of four products for three months.

Write a program to store and display the sales of each product.

**Requirements:**

- Use a 2D array with four rows and three columns.
- Take sales values from the user.
- Calculate the total sales of each product.
- Calculate the total sales for all products.

  Real-World Application

  **Exercise 6: Student Marks Management System**

A teacher wants to maintain the marks of five students in four subjects.

Write a program to input and display student marks.

**Requirements:**

- Use a 2D array with five rows and four columns.
- Take marks from the user.
- Calculate the total marks of each student.
- Calculate the average marks of each student.
- Display the results.

## **12. Quick Knowledge Check**

**Test your understanding**

0 / 5 answered

**Q1. What does a two-dimensional array store?**

A. Only one value

B. Values in rows and columns

C. Different data types in one element

D. Only characters

Check answer

**Q2. What is the first element of int arr[3][4]?**

A. arr[1][1]

B. arr[0][1]

C. arr[0][0]

D. arr[3][4]

Check answer

**Q3. How many elements are present in int arr[3][4]?**

A. 7

B. 12

C. 16

D. 9

Check answer

**Q4. Which loop controls the rows in the usual nested-loop approach?**

A. Inner loop

B. Outer loop

C. Both always control columns

D. Neither

Check answer

**Q5. What does arr[1][2] represent?**

A. First row, second column

B. Second row, third column

C. Third row, second column

D. Second row, second column

Check answer

Reset knowledge check

## **13. Lesson Summary**

In this lesson, we learned:

- What two-dimensional arrays are and why they are useful.
- How to declare and initialize 2D arrays.
- How to access individual elements using row and column indexes.
- How to use nested loops to input and display array elements.
- How to solve real-world problems using 2D arrays.

### **References and Bibliography**

- [1] cppreference.com, “Arrays,” *C++ Reference*. [Online]. Available: [https://en.cppreference.com/w/cpp/language/array](https://en.cppreference.com/w/cpp/language/array). [Accessed: Nov. 29, 2026].

- [2] Microsoft, “Arrays (C++),” *Microsoft Learn*. [Online]. Available: [https://learn.microsoft.com/en-us/cpp/cpp/arrays-cpp](https://learn.microsoft.com/en-us/cpp/cpp/arrays-cpp). [Accessed: Nov. 29, 2026].


