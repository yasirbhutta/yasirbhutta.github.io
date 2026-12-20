---
layout: page
title: "C++ Function Coding Exercises"
description: "Practice C++ functions with coding exercises on parameters, arguments, return values, and void functions. Solve beginner and intermediate problems involving names, calculations, minimum values, areas, and number checks."
keywords: C++ function exercises, C++ coding exercises, C++ function parameters, C++ arguments, C++ return values, void functions, C++ beginner exercises, C++ programming practice, C++ function problems
---


<a id="functions">\</a>

<!-- # **Section 18: Beginner Exercises** -->

## Function Basics and Return Values

### Problem Statement 1: Display Student Name

**Task:** Write a C++ program using a function named `displayName()` that receives a student's name and displays it.

**Expected Output:**

```
Enter student name: Hamza
Student Name: Hamza
```

### Problem Statement 2: Calculate Cube

**Task:** Write a C++ program using a function named `cube()` that receives an integer and returns its cube.

**Expected Output:**

```
Enter a number: 3
Cube = 27
```

### Problem Statement 3: Calculate Average

**Task:** Write a C++ program using a function named `calculateAverage()` that receives three numbers and returns their average.

**Expected Output:**

```
Enter first number: 10
Enter second number: 20
Enter third number: 30
Average = 20
```

<!-- # **Section 19: Intermediate Exercises** -->

### Problem Statement 4: Find Minimum

**Task:** Write a C++ program using a function named `findMinimum()` that receives two integers and returns the smaller value.

**Expected Output:**

```
Enter first number: 15
Enter second number: 8
Minimum = 8
```

### Problem Statement 5: Calculate Rectangle Area

**Task:** Write a C++ program using a function named `calculateArea()` that receives the length and width of a rectangle and returns its area.

**Expected Output:**

```
Enter length: 10
Enter width: 5
Area = 50
```

### Problem Statement 6: Check Positive, Negative or Zero

**Task:** Write a C++ program using a function named `checkNumber()` that receives an integer and displays whether the number is positive, negative, or zero.

**Expected Output:**

```
Enter a number: -5
The number is Negative.
```

## Function Prototypes, Scope, and Pass by Value

Try these exercises to strengthen your understanding.

### Beginner Level

#### Problem Statement 1: Function Prototype

Write a C++ program that calculates the square of a number using a function prototype.

Tasks:

1. Declare a function named `square()`.
2. Define the function after `main()`.
3. Accept an integer from the user.
4. Return and display its square.

Requirements:

- Use an integer return type.
- Use one integer parameter.
- Use a function prototype.

#### Problem Statement 2: Local and Global Variables

Write a C++ program that demonstrates the use of local and global variables.

Tasks:

1. Declare a global variable named `number`.
2. Create a function named `display()`.
3. Declare a local variable inside `display()`.
4. Display both variables where they are accessible.

Requirements:

- Use one global variable.
- Use one local variable.

#### Problem Statement 3: Pass by Value

Write a function named `increase()` that receives an integer and increases its value by 10.

Tasks:

1. Declare an integer variable in `main()`.
2. Pass it to `increase()`.
3. Modify the parameter inside the function.
4. Display the original variable after the function call.

Requirements:

- Use pass by value.
- Use `void` return type.

## Pass by Reference and Multi-Parameter Functions

### Problem Statement 4: Pass by Reference

Write a function named `increase()` that receives an integer by reference and increases its value by 10.

Tasks:

1. Declare an integer variable in `main()`.
2. Pass it to `increase()`.
3. Modify its value inside the function.
4. Display the updated variable.

Requirements:

- Use pass by reference.
- Use the reference operator `&`.

### Problem Statement 5: Swap Two Numbers

Write a function named `swapNumbers()` that exchanges the values of two integer variables.

Tasks:

1. Input two integers.
2. Pass both variables to the function.
3. Exchange their values.
4. Display the updated values in `main()`.

Requirements:

- Use pass by reference.
- Use a temporary variable.

### Problem Statement 6: Calculate Total Marks

Write a function named `calculateTotal()` that receives marks of three subjects and returns their total.

Tasks:

1. Input marks of three subjects.
2. Pass them to the function.
3. Calculate the total.
4. Display the returned result.

Requirements:

- Use three integer parameters.
- Use an integer return type.
- Declare a function prototype.

## Applying Function Concepts

### Problem Statement 7: Update Student Marks

Write a function named `updateMarks()` that receives marks by reference and increases them by 5.

Tasks:

1. Input student marks.
2. Pass the marks to the function.
3. Update the marks inside the function.
4. Display the updated marks in `main()`.

Requirements:

- Use pass by reference.
- Use a `void` function.

### Problem Statement 8: Compare Pass by Value and Pass by Reference

Develop a program with two separate functions:

- `changeByValue()`
- `changeByReference()`

Tasks:

1. Declare an integer variable in `main()`.
2. Pass it to both functions.
3. Modify the parameter in each function.
4. Display the variable after each function call.
5. Compare the results.

Requirements:

- Use both parameter-passing techniques.
- Explain why the results are different.

## **Functions Practice and Progress**

Practice function declaration, definition, parameters, arguments, and return values.

| Practice Activity | Description |
|---|---|
| [Multiple Choice Questions (MCQs)](/cpp/functions/practice-and-progress/mcqs.md) |Test your understanding of functions.|
| [Output Practice](/cpp/functions/practice-and-progress/output-practice) | Trace function code and predict the values it prints. |
| [Find and Fix Mistakes](/cpp/functions/practice-and-progress/find-fix-mistakes) | Identify and correct common function errors. |
| [Coding Exercises](/cpp/functions/practice-and-progress/coding-exercises.md) | Write programs using functions. |
| [Review Questions](/cpp/functions/practice-and-progress/review-questions.md) | Review Questions |

## 📘 **Related Topics**

- [Introduction to Functions in C++](/cpp/functions/intro-functions.md)
- [Function Parameters and Return Values in C++](/cpp/functions/function-parameters-return-values.md)
- [Function Prototypes, Variable Scope and Parameter Passing](/cpp/functions/prototypes-scope-parameter-passing.md)
- [Advanced C++ Functions: Default Arguments, Overloading and Recursion](/cpp/functions/default-arguments-overloading-recursion.md)
