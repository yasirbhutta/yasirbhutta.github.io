---
layout: page
title: "Lab: Pointers in C++"
description: "Learn C++ for loops with beginner-friendly examples, syntax, and practical exercises. Understand counting, repetition, and common loop patterns used in beginner programming."
keywords: C++ for loop, for loop in C++, C++ loops for beginners, C++ tutorial, C++ programming basics, beginner C++ exercises, loop syntax in C++, counting loops in C++, C++ repetition structure, programming fundamentals
---

**Lab Duration:** 2–3 Hours

**Difficulty:** Beginner to Intermediate

**Tools:** Visual Studio Code / Code::Blocks / Dev-C++ / Online C++ Compiler

## **1. Lab Objectives**

After completing this lab, students will be able to:

1. Understand memory addresses and pointers.
2. Declare and initialize pointers.
3. Access variables using dereferencing.
4. Modify variable values through pointers.
5. Pass pointers to functions.
6. Access array elements using pointers.
7. Perform pointer arithmetic.
8. Allocate and release memory dynamically.

## **2. Lab Instructions**

- Complete each task in the given sequence.
- Write and execute every C++ program.
- Understand the code before modifying it.
- Observe the output after each modification.
- Do not copy programs without understanding them.
- Save your programs with appropriate filenames.
- Attempt the challenge tasks independently.

# **Part A: Understanding Variables and Memory Addresses**

## **Task 1: Display Variable Values and Memory Addresses**

**Real-World Scenario:** A university maintains student information, including registration number, age, and marks. Each variable is stored at a memory location.

**Problem Statement:**

Write a C++ program that declares three variables and displays their values and memory addresses.

**Program:**

```cpp

#include <iostream>
using namespace std;

int main()
{
    int registrationNo = 101;
    int age = 20;
    int marks = 85;

    cout << "Registration No: " << registrationNo << endl;
    cout << "Address: " << &registrationNo << endl;

    cout << "\nAge: " << age << endl;
    cout << "Address: " << &age << endl;

    cout << "\nMarks: " << marks << endl;
    cout << "Address: " << &marks << endl;

    return 0;
}

```

**Understand the Code**

| Expression        | Purpose                     |
| ----------------- | --------------------------- |
| `registrationNo`  | Displays the value          |
| `&registrationNo` | Displays the address        |
| `age`             | Displays the age            |
| `&age`            | Displays the address of age |

**Modify the Code:**

1. Add a variable named `semester`.
2. Store the value 4.
3. Display its value and address.
4. Change the marks to 95 and run the program again.

**Observation:** Does the memory address change when you modify the variable's value?

# **Part B: Pointer Declaration and Initialization**

## **Task 2: Declare and Initialize a Pointer**

**Real-World Scenario:** A teacher wants to access a student's marks using the location where the marks are stored.

**Problem Statement:**

Write a program that declares an integer variable, stores its address in a pointer, and displays both the variable's value and the address stored in the pointer.

**Program:**

```cpp

#include <iostream>
using namespace std;

int main()
{
    int marks = 85;

    int* ptr = &marks;

    cout << "Marks: " << marks << endl;

    cout << "Address of marks: "
         << &marks << endl;

    cout << "Pointer value: "
         << ptr << endl;

    return 0;
}

```

**Understand the Code**

- `int marks = 85;` creates an integer variable.
- `int* ptr;` declares an integer pointer.
- `&marks` obtains the address of marks.
- `ptr = &marks;` stores that address in the pointer.

**Modify the Code:**

1. Change marks to 90.
2. Declare another integer variable named `age`.
3. Create a pointer named `agePtr`.
4. Display both pointer values.

**Challenge:** Create three variables for student name, age, and marks. Use appropriate pointers for the numeric variables.

## **Task 3: Access a Variable Through a Pointer**

**Problem Statement:**

Write a program that accesses and displays a variable's value using the dereferencing operator.

```cpp

#include <iostream>
using namespace std;

int main()
{
    int number = 100;

    int* ptr = &number;

    cout << "Variable value: " << number << endl;

    cout << "Pointer address: " << ptr << endl;

    cout << "Value through pointer: "
         << *ptr << endl;

    return 0;
}

```

**Understand the Difference**

| Expression | Result                    |
| ---------- | ------------------------- |
| `number`   | 100                       |
| `&number`  | Address of number         |
| `ptr`      | Address stored in pointer |
| `*ptr`     | 100                       |

**Modify the Code:**

1. Change the value of `number` to 500.
2. Display the value using `*ptr`.
3. Add another variable named `salary`.
4. Declare another pointer and display its value.

# **Part C: Modifying Values Through Pointers**

## **Task 4: Change a Variable's Value Using a Pointer**

**Real-World Scenario:** An examination office updates a student's marks in the university record.

**Problem Statement:**

Write a program that changes the original marks variable through a pointer.

```cpp

#include <iostream>
using namespace std;

int main()
{
    int marks = 70;

    int* ptr = &marks;

    cout << "Before Modification: "
         << marks << endl;

    *ptr = 95;

    cout << "After Modification: "
         << marks << endl;

    return 0;
}

```

**Expected Output:**

```
Before Modification: 70
After Modification: 95
```

**Understand the Code:**

`*ptr = 95;` changes the value stored at the memory address held by `ptr`.

Because `ptr` points to `marks`, the original variable becomes 95.

**Modify the Code:**

1. Start with `salary = 50000`.
2. Use a pointer to increase the salary by 10000.
3. Display the original variable and the pointer value.
4. Increase the salary by another 5000.

# **Part D: Pointer with Functions**

## **Task 5: Modify a Variable Through a Function**

**Real-World Scenario:** The university finance office updates an employee's salary through an authorized record.

**Problem Statement:**

Write a function that receives a pointer to an integer and increases the employee's salary.

```cpp

#include <iostream>
using namespace std;

void increaseSalary(int* salary)
{
    *salary = *salary + 10000;
}

int main()
{
    int employeeSalary = 50000;

    cout << "Old Salary: "
         << employeeSalary << endl;

    increaseSalary(&employeeSalary);

    cout << "Updated Salary: "
         << employeeSalary << endl;

    return 0;
}

```

**Expected Output:**

```
Old Salary: 50000
Updated Salary: 60000
```

**Understand the Code:**

1. `employeeSalary` stores 50000.
2. `&employeeSalary` sends its address to the function.
3. `int* salary` receives the address.
4. `*salary` accesses the original salary.
5. The function increases the original salary.

**Modify the Code:**

1. Change the salary increase to 15000.
2. Create a function named `deductFee()`.
3. Pass a student's fee balance using a pointer.
4. Deduct 5000 from the fee balance.

## **Task 6: Swap Two Numbers Using Pointers**

**Real-World Scenario:** Two students exchange their assigned laboratory workstation numbers.

**Problem Statement:**

Write a function that swaps two integer values using pointers.

```cpp

#include <iostream>
using namespace std;

void swapNumbers(int* a, int* b)
{
    int temp = *a;

    *a = *b;

    *b = temp;
}

int main()
{
    int x = 10;
    int y = 20;

    cout << "Before Swapping:" << endl;
    cout << "X = " << x << endl;
    cout << "Y = " << y << endl;

    swapNumbers(&x, &y);

    cout << "\nAfter Swapping:" << endl;
    cout << "X = " << x << endl;
    cout << "Y = " << y << endl;

    return 0;
}

```

**Expected Output:**

```
Before Swapping:
X = 10
Y = 20

After Swapping:
X = 20
Y = 10
```

**Modify the Code:**

1. Swap two floating-point numbers.
2. Write a function to swap three values in a cyclic order.
3. Create a function that finds the larger of two numbers using pointers.

# **Part E: Pointers and Arrays**

## **Task 7: Display Array Elements Using Pointers**

**Real-World Scenario:** A teacher wants to access the marks of five students stored in an array.

**Problem Statement:**

Write a program that accesses and displays array elements using a pointer.

```cpp

#include <iostream>
using namespace std;

int main()
{
    int marks[5] = {70, 80, 85, 90, 95};

    int* ptr = marks;

    for (int i = 0; i < 5; i++)
    {
        cout << *(ptr + i) << endl;
    }

    return 0;
}

```

**Expected Output:**

```
70
80
85
90
95
```

**Understand the Code:**

- `ptr = marks` points to the first array element.
- `ptr + 0` refers to the first element.
- `ptr + 1` refers to the second element.
- `*(ptr + i)` accesses the value at index `i`.

**Modify the Code:**

1. Change the array values.
2. Display only the first three elements.
3. Display elements at even indices.
4. Calculate the total marks using a pointer.
5. Calculate the average marks using a pointer.

## **Task 8: Display Array Elements in Reverse Order**

**Problem Statement:**

Write a program that displays array elements in reverse order using a pointer.

```cpp

#include <iostream>
using namespace std;

int main()
{
    int numbers[5] = {10, 20, 30, 40, 50};

    int* ptr = &numbers[4];

    for (int i = 0; i < 5; i++)
    {
        cout << *ptr << endl;

        ptr--;
    }

    return 0;
}

```

**Expected Output:**

```
50
40
30
20
10
```

**Modify the Code:**

1. Create an array of 10 integers.
2. Display its elements in reverse order.
3. Calculate the sum of the array elements in reverse order.
4. Find the largest element.

# **Part F: Pointer Arithmetic**

## **Task 9: Demonstrate Pointer Increment and Decrement**

**Real-World Scenario:** A staff member visits university offices in a fixed sequence. Moving forward takes them to the next office, while moving backward takes them to the previous office.

**Problem Statement:**

Write a program that demonstrates pointer increment and decrement.

```cpp

#include <iostream>
using namespace std;

int main()
{
    int numbers[4] = {10, 20, 30, 40};

    int* ptr = numbers;

    cout << "First Element: " << *ptr << endl;

    ptr++;

    cout << "Second Element: " << *ptr << endl;

    ptr++;

    cout << "Third Element: " << *ptr << endl;

    ptr--;

    cout << "Back to Second Element: "
         << *ptr << endl;

    return 0;
}

```

**Expected Output:**

```
First Element: 10
Second Element: 20
Third Element: 30
Back to Second Element: 20
```

**Modify the Code:**

1. Create an array of six integers.
2. Use `ptr++` to display all elements.
3. Use `ptr--` to display them in reverse.
4. Display the address of the pointer's current element at each step.

# **Part G: Null Pointers and Dynamic Memory**

## **Task 10: Working with Null Pointers**

**Problem Statement:**

Write a program that initializes a pointer with `nullptr`, checks its status, and then assigns it a valid address.

```cpp

#include <iostream>
using namespace std;

int main()
{
    int* ptr = nullptr;

    if (ptr == nullptr)
    {
        cout << "Pointer is NULL." << endl;
    }

    int number = 100;

    ptr = &number;

    if (ptr != nullptr)
    {
        cout << "Value: " << *ptr << endl;
    }

    return 0;
}

```

**Expected Output:**

```
Pointer is NULL.
Value: 100
```

**Modify the Code:**

1. Assign a different variable's address to `ptr`.
2. Display its value.
3. Set the pointer to `nullptr` again.
4. Check its status.

## **Task 11: Dynamic Memory Allocation**

**Real-World Scenario:** A university receives student registrations. The number of registered students may vary, so the program should allocate memory according to the actual number of students.

**Problem Statement:**

Write a program that dynamically allocates memory for an integer, stores a value, displays it, and releases the memory.

```

#include <iostream>
using namespace std;

int main()
{
    int* ptr = new int;

    *ptr = 500;

    cout << "Value: " << *ptr << endl;

    delete ptr;

    ptr = nullptr;

    return 0;
}

```

**Understand the Code:**

| Statement       | Purpose                          |
| --------------- | -------------------------------- |
| `new int`       | Allocates memory for an integer. |
| `*ptr = 500`    | Stores 500 in allocated memory.  |
| `delete ptr`    | Releases allocated memory.       |
| `ptr = nullptr` | Resets the pointer.              |

## **Task 12: Dynamic Array of Student Marks**

**Problem Statement:**

Write a program that asks the user for the number of students, dynamically allocates memory, accepts marks, and calculates their average.

```

#include <iostream>
using namespace std;

int main()
{
    int size;

    cout << "Enter number of students: ";
    cin >> size;

    if (size <= 0)
    {
        cout << "Invalid size.";
        return 0;
    }

    int* marks = new int[size];

    int total = 0;

    for (int i = 0; i < size; i++)
    {
        cout << "Enter marks of student "
             << i + 1 << ": ";

        cin >> *(marks + i);

        total += *(marks + i);
    }

    double average =
        static_cast<double>(total) / size;

    cout << "Total Marks: " << total << endl;

    cout << "Average Marks: " << average << endl;

    delete[] marks;

    marks = nullptr;

    return 0;
}

```

**Modify the Code:**

1. Find the highest marks.
2. Find the lowest marks.
3. Count students who scored 50 or above.
4. Display marks in descending order (you may sort the array).
5. Create a function to calculate the average using a pointer.

# **Part H: Final Practical Project**

## **Task 13: Employee Salary Management System**

Final Lab Project

**Real-World Scenario**

A university HR department needs a small program to manage employee salaries. The number of employees is entered at runtime. The program should store salaries dynamically and provide basic salary analysis.

**Problem Statement**

Develop a C++ program using pointers and dynamic memory allocation to:

1. Ask the user to enter the number of employees.
2. Dynamically allocate an array for employee salaries.
3. Input salaries using pointers.
4. Display all salaries.
5. Calculate total salary expenditure.
6. Calculate average salary.
7. Find the highest salary.
8. Find the lowest salary.
9. Release dynamically allocated memory.

**Hints:**

- Use `new int[size]` or `new double[size]`.
- Use a pointer to access array elements.
- Use a loop to calculate total salary.
- Use `delete[]` to release memory.

**Student Submission:** Write the complete program independently.

# **3. Lab Assessment**

## **Practical Checklist**

**Student Progress**

0/8

Display variable addresses

5 marks

Pointer declaration and initialization

5 marks

Dereferencing and modification

10 marks

Pointers with functions and swapping

10 marks

Pointers with arrays

10 marks

Pointer arithmetic

5 marks

Null and dynamic memory

10 marks

Final practical project

15 marks

**Completed assessment**

# **0/70**

## **4. Viva Questions**

1. What is a pointer?
2. Why do we use pointers in C++?
3. What is the difference between `&` and `*`?
4. What is the difference between `ptr` and `*ptr`?
5. How can a pointer modify the original variable?
6. What is a null pointer?
7. What is pointer arithmetic?
8. How are arrays related to pointers?
9. What is the purpose of `new`?
10. What is the difference between `delete` and `delete[]`?
11. What is a pointer to a pointer?
12. What happens if we dereference an uninitialized pointer?

## **5. Lab Submission Requirements**

Students must submit:

- All completed C++ source code files (`.cpp`).
- Screenshots of program outputs.
- Modified versions of the given programs.
- Solutions to the final practical project.
- Answers to the viva questions.

**Suggested file naming convention:**

```
Pointer_Lab/
│
├── Task01_MemoryAddress.cpp
├── Task02_PointerInitialization.cpp
├── Task03_Dereferencing.cpp
├── Task04_Modification.cpp
├── Task05_PointerFunction.cpp
├── Task06_SwapNumbers.cpp
├── Task07_PointerArray.cpp
├── Task08_ReverseArray.cpp
├── Task09_PointerArithmetic.cpp
├── Task10_NullPointer.cpp
├── Task11_DynamicMemory.cpp
├── Task12_DynamicArray.cpp
└── Task13_EmployeeManagement.cpp
```

**Instructor's Note:** Ask students to predict the output before running each program. After they understand the original code, ask them to modify it without looking at the solution. This will help them develop actual programming skills rather than simply memorizing pointer syntax.