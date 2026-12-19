---
layout: page
title: "C++ Pointers Tutorial: Memory, Dereferencing, and Pointer Arithmetic"
description: "Learn C++ pointers, memory addresses, dereferencing, pointer arithmetic, arrays, functions, and dynamic memory with beginner-friendly examples and practice activities."
keywords: C++ pointers, pointers in C++, C++ pointer tutorial, pointer declaration and initialization, memory addresses in C++, dereferencing pointers, pointer arithmetic, pointers and arrays, pointers in functions, dynamic memory allocation in C++, C++ pointer exercises
---

## **Learning Outcomes**

After completing these notes, students will be able to:

- Explain computer memory and memory addresses.
- Declare, initialize, and use pointers.
- Access and modify variables through pointers.
- Pass pointers to functions.
- Work with arrays using pointers.
- Perform pointer arithmetic.
- Understand dynamic memory allocation.

# **1. Understanding Variables and Computer Memory**

## **1.1 What is a Variable?**

A variable is a named memory location used to store data in a computer program.

**Real-world example: Student Record**

Imagine a university maintains a student record:

- Student Name: Ali
- Age: 20
- Marks: 85

In C++, we can store these values in variables.

```cpp
#include <iostream>
using namespace std;

int main()
{
    string name = "Ali";
    int age = 20;
    int marks = 85;

    cout << "Name: " << name << endl;
    cout << "Age: " << age << endl;
    cout << "Marks: " << marks << endl;

    return 0;
}
```

**Understand the Code**

| Statement              | Explanation                         |
| ---------------------- | ----------------------------------- |
| `string name = "Ali";` | Creates a variable to store a name. |
| `int age = 20;`        | Creates an integer variable.        |
| `int marks = 85;`      | Stores student marks.               |
| `cout`                 | Displays the stored values.         |

## **1.2 How Does a Computer Store Variables?**

Every variable occupies a location in computer memory.

Each memory location has an address that identifies where the data is stored.

For understanding, assume:

**Illustrative Memory Representation**

| **Variable** | **Memory Address** | **Stored Value** |
| ------------ | ------------------ | ---------------- |
| age          | **1000**           | 20               |
| marks        | **1004**           | 85               |
| salary       | **1008**           | 50000            |

Addresses are hypothetical. Actual addresses depend on the computer and program execution.

**Important:** A variable has a name, a value, a data type, and a memory address.

## **1.3 Find the Memory Address of a Variable**

C++ provides the address-of operator `&` to get the memory address of a variable.

**Syntax:**

```cpp
&variableName
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 20;

    cout << "Age: " << age << endl;
    cout << "Address: " << &age << endl;

    return 0;
}
```

**Understand the Code**

- `age` displays the value stored in the variable.
- `&age` displays the memory address of the variable.
- The address is generally displayed in hexadecimal notation.

**Expected Output (illustrative):**

```cpp
Age: 20
Address: 0x61ff08
```

## **1.4 Modify the Code**

Start with the following code:

```cpp
int age = 20;

cout << age << endl;
cout << &age << endl;
```

Try these modifications:

1. Create another variable named `marks` and store 85 in it.
2. Display the address of `marks`.
3. Create a variable named `salary` and display its value and address.
4. Change the value of `age` to 25. Observe what happens to its address.

**Remember:** Changing a variable's value does not normally change the identity of its memory location during its lifetime.

# **2. Introduction to Pointers**

## **2.1 What is a Pointer?**

A pointer is a special type of variable that stores the memory address of another variable.

**Real-World Example: House Address**

Imagine a house:

- The house contains people and belongings.
- The house has a unique address.
- A person can locate the house using its address.

Similarly:

- A variable stores a value.
- A variable has a memory address.
- A pointer stores that memory address.

![4.4. Dereferencing A Pointer](https://images.openai.com/static-rsc-4/qgSbg8uGxGElCllJs3EX5_-NCUq40v2TsiT3vFr24EXWuO1I8fJLHMOZpAiJZnNPYFufjLhHtBvveNPYHo7qoA0tY-_pSlplgSMHwcVAzIQzc9Geivi-YYffVjlcCjqT9NW9fo_TlU-khX5bOMdmXSKhoqTcHW6cA5HcD8UnhXA?purpose=inline)

[icarus.cs.weber.edu](https://icarus.cs.weber.edu/~dab/cs1410/textbook/4.Pointers/dereference.html?utm_source=chatgpt.com)

## **2.2 Pointer Declaration**

**Syntax:**

```cpp
dataType* pointerName;
```

Examples:

```cpp
int* ptr;
float* pricePtr;
char* charPtr;
double* salaryPtr;
```

Explanation:

| Part  | Meaning                                    |
| ----- | ------------------------------------------ |
| `int` | Data type of the variable being pointed to |
| `*`   | Declares a pointer                         |
| `ptr` | Name of the pointer                        |

An integer pointer should point to an integer object, a float pointer to a float object, and so on.

## **2.3 Pointer Initialization**

A pointer is initialized by assigning it the address of a compatible variable.

**Syntax:**

```cpp
int number = 100;

int* ptr = &number;
```

Let's understand this example.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number = 100;

    int* ptr = &number;

    cout << "Number: " << number << endl;
    cout << "Address of Number: " << &number << endl;
    cout << "Pointer Value: " << ptr << endl;

    return 0;
}
```

**Understand the Code**

1. `number` is an integer variable containing 100.
2. `&number` obtains the address of `number`.
3. `int* ptr` declares an integer pointer.
4. `ptr = &number` stores the address of `number` in the pointer.
5. `cout << ptr` displays the address stored in the pointer.

**Dry Run**

Assume the following memory addresses:

| Variable | Address | Stored Value |
| -------- | ------- | ------------ |
| `number` | 1000    | 100          |
| `ptr`    | 2000    | 1000         |

Notice that `ptr` contains 1000, not 100.

**How Pointer Initialization Works**

## **2.4 Modify the Code**

Modify the previous program:

1. Change `number` from 100 to 500.
2. Create another integer variable named `marks`.
3. Create a pointer named `marksPtr`.
4. Store the address of `marks` in `marksPtr`.
5. Display both pointer addresses.

**Think:** If `number` is 100 and `ptr` stores its address, does `ptr` contain 100?

# **3. Dereferencing a Pointer**

## **3.1 What is Dereferencing?**

We have learned that a pointer stores the memory address of another variable.

But how can we access the actual value stored at that address?

C++ provides the **dereferencing operator&#x20;**`*` to access the value through a pointer.

**Real-World Example: Finding a Student's Record**

Imagine a university database contains student records. You have the location of a particular student's record. Using that location, you can access the student's information.

Similarly, a pointer stores a variable's address, and dereferencing accesses its value.

## **3.2 Syntax**

```cpp
*pointerName
```

## **3.3 Example: Access a Value Through a Pointer**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks = 85;

    int* ptr = &marks;

    cout << "Marks: " << marks << endl;
    cout << "Address: " << ptr << endl;
    cout << "Value through pointer: " << *ptr << endl;

    return 0;
}
```

**Understand the Code**

| Statement            | Explanation                         |
| -------------------- | ----------------------------------- |
| `int marks = 85;`    | Creates a variable containing 85.   |
| `int* ptr = &marks;` | Stores the address of marks in ptr. |
| `cout << ptr;`       | Displays the address stored in ptr. |
| `cout << *ptr;`      | Displays the value at that address. |

**Output (address is illustrative):**

```
Marks: 85
Address: 0x61ff08
Value through pointer: 85
```

## **3.4 Difference Between ** `ptr` **and** `*ptr`

This is one of the most important concepts in pointers.

| Expression | Meaning                     | Example  |
| ---------- | --------------------------- | -------- |
| `marks`    | Variable value              | 85       |
| `&marks`   | Address of marks            | 0x61ff08 |
| `ptr`      | Address stored in pointer   | 0x61ff08 |
| `*ptr`     | Value at the stored address | 85       |

**Remember:**

- `ptr` gives an address.
- `*ptr` gives the value stored at that address.

## **3.5 Modify the Code**

Start with:

```cpp
int marks = 85;
int* ptr = &marks;

cout << *ptr;
```

Modify the program:

1. Display `marks`, `&marks`, `ptr`, and `*ptr`.
2. Change marks to 90.
3. Display the value using `*ptr`.
4. Create a second variable `age` and a second pointer.
5. Display the values of both variables through their pointers.

**Practice Task:** A student's attendance percentage is stored in a variable. Create a pointer to access and display that percentage.

# **4. Modifying Variables Through Pointers**

## **4.1 Understanding Indirect Modification**

A pointer does not only allow us to read a variable's value. We can also modify the original variable through the pointer.

**Real-World Example: Changing a Student's Marks**

Imagine a teacher has access to a student's record. The teacher can update the marks in that record.

Similarly, if a pointer stores the address of a variable, we can modify its value through that pointer.

## **4.2 Example: Modify Marks Using a Pointer**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks = 70;

    int* ptr = &marks;

    cout << "Before Modification: " << marks << endl;

    *ptr = 95;

    cout << "After Modification: " << marks << endl;

    return 0;
}
```

**Output:**

```
Before Modification: 70
After Modification: 95
```

## **4.3 Understand the Code**

1. `marks` stores 70.
2. `ptr` stores the address of `marks`.
3. `*ptr` accesses the original variable.
4. `*ptr = 95` changes the value stored at that memory location.
5. Therefore, `marks` becomes 95.

**Dry Run**

| Step | Statement            | Value of marks | Value of `*ptr` |
| ---- | -------------------- | -------------- | --------------- |
| 1    | `int marks = 70;`    | 70             | —               |
| 2    | `int* ptr = &marks;` | 70             | 70              |
| 3    | `*ptr = 95;`         | 95             | 95              |
| 4    | `cout << marks;`     | 95             | 95              |

## **4.4 Modify the Code**

Given:

```cpp
int salary = 50000;
int* ptr = &salary;

*ptr = 60000;

cout << salary;
```

Perform these modifications:

1. Change the initial salary to 75000.
2. Change the salary through the pointer to 85000.
3. Increase the salary through the pointer by 5000.
4. Display both the original variable and the value through the pointer.

**Challenge:** Create a variable `temperature = 30`. Use a pointer to increase its value by 5.

# **5. Null Pointers**

## **5.1 What is a Null Pointer?**

A null pointer is a pointer that does not point to a valid object.

C++ provides the keyword `nullptr` to represent a null pointer.

**Real-World Example: Empty Room**

Imagine a room in a university building that has not been assigned to any student.

The room exists, but nobody is currently assigned to it.

Similarly, a pointer initialized with `nullptr` does not point to an object.

## **5.2 Syntax**

```cpp
int* ptr = nullptr;
```

## **5.3 Example**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int* ptr = nullptr;

    if (ptr == nullptr)
    {
        cout << "Pointer is not assigned.";
    }

    return 0;
}
```

**Output:**

```
Pointer is not assigned.
```

## **5.4 Assign a Valid Address**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number = 100;

    int* ptr = nullptr;

    ptr = &number;

    if (ptr != nullptr)
    {
        cout << *ptr;
    }

    return 0;
}
```

**Output:**

```
100
```

**Important:** Never dereference a null pointer. Always ensure that a pointer points to a valid object before accessing it.

## **5.5 Modify the Code**

1. Create a pointer initialized with `nullptr`.
2. Check whether it is null.
3. Create an integer variable.
4. Assign its address to the pointer.
5. Display its value through the pointer.

# **6: Pointers and Functions**

## **6.1 Why Use Pointers with Functions?**

Sometimes we want a function to modify the original variable instead of working with a copy.

Pointers allow us to pass the address of a variable to a function.

**Real-World Example: Updating a Student's Record**

Imagine the examination office has a student's marks record. A staff member receives access to that record and updates the marks.

The change should be reflected in the original record, not just in a temporary copy.

Pointers help us achieve this in C++.

## **6.2 First Understand Pass by Value**

Consider this program:

```cpp
#include <iostream>
using namespace std;

void changeMarks(int marks)
{
    marks = 100;
}

int main()
{
    int marks = 70;

    changeMarks(marks);

    cout << marks;

    return 0;
}
```

**Output:**

```
70
```

Why?

Because the function receives a copy of the original value. Changing the copy does not modify the original variable.

## **6.3 Modify the Program Using Pointers**

```cpp
#include <iostream>
using namespace std;

void changeMarks(int* ptr)
{
    *ptr = 100;
}

int main()
{
    int marks = 70;

    changeMarks(&marks);

    cout << marks;

    return 0;
}
```

**Output:**

```
100
```

## **6.4 Understand the Code Step by Step**

| Step | Operation                    | Explanation                    |
| ---- | ---------------------------- | ------------------------------ |
| 1    | `int marks = 70;`            | Creates original variable.     |
| 2    | `changeMarks(&marks);`       | Sends the address of marks.    |
| 3    | `void changeMarks(int* ptr)` | Function receives the address. |
| 4    | `*ptr = 100;`                | Changes the original value.    |
| 5    | `cout << marks;`             | Displays 100.                  |

## **6.5 Real-World Example: Updating Employee Salary**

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

    increaseSalary(&employeeSalary);

    cout << "Updated Salary: "
         << employeeSalary;

    return 0;
}
```

**Output:**

```
Updated Salary: 60000
```

## **6.6 Modify the Code**

Modify the employee salary program:

1. Change the initial salary to 80000.
2. Increase salary by 15000.
3. Create another function named `deductFee()`.
4. Pass a student's fee balance using a pointer.
5. Deduct 5000 from the original balance.

**Challenge:** Write a function that accepts a pointer to an integer and doubles its value.

# **7: Pointers and Arrays**

## **7.1 Understanding the Relationship**

An array stores multiple values of the same data type in consecutive memory locations.

A pointer can point to the first element of an array and can be used to access its elements.

**Real-World Example: Row of Student Lockers**

Imagine five student lockers arranged in a row.

Each locker has a number:

- Locker 1: Ali
- Locker 2: Ahmed
- Locker 3: Sara
- Locker 4: Ayesha
- Locker 5: Bilal

If you know the location of the first locker, you can move to the next locker in the sequence.

Similarly, array elements are stored in consecutive memory locations, and pointers can navigate between them.

![Reserve Coki Point Beach Chairs & Umbrellas | Virgin Islands US](https://images.openai.com/static-rsc-4/j8H0Zvf39zacunVE7o90CNoLSbUpqUS_M7PKg38Gp5uBpDme90YhEgnUa-eoI72vRjOqaESC-ORpte1SLUtndXlz6t34AtryrUAuvikejdPXfn5bEm7Uie6MkInPkHXkx_Hb8H5WCHvUQMDwSQ1YNvenuuJlXMHXHAH2N6CFZqI?purpose=inline)

[sandyspot.com](https://www.sandyspot.com/coki-point-beach/st-thomas/virgin-islands-us/beach-chair-umbrella-rental)

## **7.2 Array Example**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks[5] = {70, 80, 85, 90, 95};

    cout << marks[0] << endl;
    cout << marks[1] << endl;
    cout << marks[2] << endl;

    return 0;
}
```

**Output:**

```
70
80
85
```

## **7.3 Access Array Elements Using a Pointer**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks[5] = {70, 80, 85, 90, 95};

    int* ptr = marks;

    cout << *ptr << endl;

    return 0;
}
```

**Output:**

```
70
```

Why?

Because the array name `marks` converts to a pointer to its first element in this initialization.

The following statement has the same effect:

```cpp
int* ptr = &marks[0];
```

## **7.4 Access All Array Elements Using a Pointer**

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

**Output:**

```
70
80
85
90
95
```

## **7.5 Understand the Code**

- `int* ptr = marks;` points to the first array element.
- `ptr + 0` points to the first element.
- `ptr + 1` points to the second element.
- `ptr + 2` points to the third element.
- `*(ptr + i)` accesses the value at the calculated position.

## **7.6 Modify the Code**

1. Create an array of five student marks.
2. Display all elements using a pointer.
3. Display only even-indexed elements.
4. Calculate the sum of all marks using a pointer.
5. Find the highest mark using a pointer.
6. Change the value of the third element using a pointer.

**Real-World Practice:** Store the temperatures recorded during five days and calculate their average using a pointer.

# **8. Pointer Arithmetic**

## **8.1 What is Pointer Arithmetic?**

Pointer arithmetic means performing arithmetic operations on pointers to move between memory locations of compatible objects, such as array elements.

**Real-World Example: Moving Between University Offices**

Imagine a university has offices arranged in a sequence:

- Office 1: Admission
- Office 2: Examination
- Office 3: Finance
- Office 4: IT

If you are standing at Office 1, moving one office forward takes you to Office 2.

Similarly, incrementing a pointer moves it to the next element of its pointed-to type when traversing an array.

## **8.2 Pointer Increment**

Consider:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int numbers[4] = {10, 20, 30, 40};

    int* ptr = numbers;

    cout << *ptr << endl;

    ptr++;

    cout << *ptr << endl;

    return 0;
}
```

**Output:**

```
10
20
```

**Understand the Code**

1. `ptr` initially points to `numbers[0]`.
2. `*ptr` displays 10.
3. `ptr++` moves the pointer to the next integer element.
4. `*ptr` now displays 20.

## **8.3 Pointer Increment and Decrement**

| Operation | Meaning                    |
| --------- | -------------------------- |
| `ptr++`   | Move to next element       |
| `ptr--`   | Move to previous element   |
| `ptr + 2` | Move two elements forward  |
| `ptr - 2` | Move two elements backward |

For example, if an integer occupies 4 bytes:

| Pointer position | Illustrative address | Value |
| ---------------- | -------------------- | ----- |
| `ptr`            | 1000                 | 10    |
| `ptr + 1`        | 1004                 | 20    |
| `ptr + 2`        | 1008                 | 30    |
| `ptr + 3`        | 1012                 | 40    |

The actual size of `int` depends on the implementation.

## **8.4 Example: Display Array in Reverse Order**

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

**Output:**

```
50
40
30
20
10
```

## **8.5 Modify the Code**

1. Create an array of six numbers.
2. Start the pointer from the first element.
3. Display all elements using `ptr++`.
4. Start the pointer from the last element.
5. Display all elements in reverse order using `ptr--`.

**Important:** Pointer arithmetic must stay within the same array (or one position past its end). Do not dereference a one-past-the-end pointer.

# **9. Pointers to Pointers**

## **9.1 What is a Pointer to a Pointer?**

A pointer to a pointer is a pointer variable that stores the address of another pointer variable.

**Real-World Example: University Office Directions**

Imagine:

- A student has an office reference.
- The office reference contains the location of another office.
- You use the first reference to find the second reference, and then reach the required location.

Similarly, a pointer to a pointer stores the address of another pointer.

## **9.2 Syntax**

```cpp
int** ptr;
```

- First `*`: Pointer.
- Second `*`: Pointer to a pointer.

## **9.3 Example**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number = 100;

    int* ptr = &number;

    int** ptr2 = &ptr;

    cout << "Number: " << number << endl;
    cout << "Using Pointer: " << *ptr << endl;
    cout << "Using Double Pointer: " << **ptr2 << endl;

    return 0;
}
```

**Output:**

```
Number: 100
Using Pointer: 100
Using Double Pointer: 100
```

## **9.4 Understand the Code**

| Expression | Meaning                                             |
| ---------- | --------------------------------------------------- |
| `number`   | Original value                                      |
| `&number`  | Address of number                                   |
| `ptr`      | Address of number                                   |
| `*ptr`     | Value of number                                     |
| `&ptr`     | Address of pointer ptr                              |
| `ptr2`     | Address of ptr                                      |
| `*ptr2`    | Value stored in ptr, which is the address of number |
| `**ptr2`   | Original value of number                            |

## **9.5 Modify the Code**

1. Change `number` to 500.
2. Display the address of `number`.
3. Display the address of `ptr`.
4. Display `*ptr2`.
5. Change the original value through `**ptr2`.

**Challenge:** Set `**ptr2 = 900` and display `number`.

# **10: Dynamic Memory Allocation**

## **10.1 What is Dynamic Memory Allocation?**

Dynamic memory allocation means allocating memory during program execution rather than deciding the storage size entirely in advance.

C++ provides:

- `new` to allocate memory.
- `delete` to release memory.

**Real-World Example: Booking University Examination Halls**

Imagine a university arranges examinations.

- Sometimes 100 students register.
- Sometimes 500 students register.
- Sometimes 1,000 students register.

The university arranges resources according to actual requirements.

Similarly, dynamic memory allocation allows a program to request memory at runtime.

## **10.2 Allocate Memory Using&#x20;**`new`

**Syntax:**

```cpp
dataType* pointerName = new dataType;
```

Example:

```cpp
int* ptr = new int;
```

This allocates memory for one integer and stores its address in `ptr`.

## **10.3 Example: Dynamic Integer**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int* ptr = new int;

    *ptr = 100;

    cout << "Value: " << *ptr << endl;

    delete ptr;

    ptr = nullptr;

    return 0;
}
```

**Output:**

```
Value: 100
```

**Understand the Code**

1. `new int` requests memory for an integer.
2. The returned address is stored in `ptr`.
3. `*ptr = 100` stores 100 in that allocated memory.
4. `delete ptr` releases the allocated memory.
5. `ptr = nullptr` makes the pointer null after release.

## **10.4 Dynamic Arrays**

Suppose we want to store marks for a number of students, but the number of students is entered by the user.

A dynamic array is useful in this situation.

**Syntax:**

```cpp
int* marks = new int[size];
```

## **10.5 Example: Store Student Marks Dynamically**

```cpp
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

    for (int i = 0; i < size; i++)
    {
        cout << "Enter marks: ";
        cin >> marks[i];
    }

    cout << "\nStudent Marks:\n";

    for (int i = 0; i < size; i++)
    {
        cout << marks[i] << endl;
    }

    delete[] marks;

    marks = nullptr;

    return 0;
}
```

**Sample Output:**

```
Enter number of students: 3

Enter marks: 75
Enter marks: 80
Enter marks: 90

Student Marks:
75
80
90
```

## **10.6 Understand the Code**

| Statement          | Purpose                                              |
| ------------------ | ---------------------------------------------------- |
| `cin >> size;`     | Gets the number of students.                         |
| `new int[size]`    | Allocates an array dynamically.                      |
| `marks[i]`         | Accesses an array element.                           |
| `delete[] marks;`  | Releases the allocated array memory.                 |
| `marks = nullptr;` | Prevents the pointer from retaining a stale address. |

**Important:** Every successful `new` allocation should have a corresponding `delete`, and every `new[]` allocation should have a corresponding `delete[]`.

## **10.7 Modify the Code**

1. Store the marks of five students.
2. Calculate the total marks.
3. Calculate the average marks.
4. Find the highest marks.
5. Find the lowest marks.
6. Display the marks in reverse order.

**Real-World Practice:** Develop a program that accepts the number of employees and dynamically stores their salaries.

# **11. Constant Pointers and Pointers to Constants**

This is an additional topic for students who have understood the previous chapters.

## **11.1 Pointer to Constant**

A pointer to constant does not allow modification of the pointed-to value through that pointer.

```cpp
int number = 100;

const int* ptr = &number;
```

You can read the value:

```cpp
cout << *ptr;
```

But you cannot write:

```cpp
*ptr = 200;  // Error
```

## **11.2 Constant Pointer**

A constant pointer cannot be assigned a different address after initialization, but the pointed-to value can be modified.

```cpp
int number = 100;
int* const ptr = &number;

*ptr = 200;  // Allowed
```

But this is not allowed:

```cpp
int another = 300;
ptr = &another;  // Error
```

## **11.3 Difference**

| Declaration            | Change pointed value? | Change pointer address? |
| ---------------------- | --------------------- | ----------------------- |
| `int* ptr`             | Yes                   | Yes                     |
| `const int* ptr`       | No, through ptr       | Yes                     |
| `int* const ptr`       | Yes                   | No                      |
| `const int* const ptr` | No                    | No                      |

# **12. Complete Practical Tasks**

## **Task: Student Marks Management System Using Pointers**

**Problem Statement**

A university needs a simple program to manage student marks. The program should accept the number of students, dynamically allocate memory, store their marks, calculate the average, and identify the highest marks.

**Requirements**

1. Ask the user to enter the number of students.
2. Dynamically allocate an array for marks.
3. Input marks using a pointer.
4. Display all marks.
5. Calculate the total marks.
6. Calculate average marks.
7. Find the highest marks.
8. Release dynamically allocated memory.

## **Solution**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int size;

    cout << "Enter number of students: ";
    cin >> size;

    if (size <= 0)
    {
        cout << "Invalid number of students.";
        return 0;
    }

    int* marks = new int[size];

    int total = 0;
    int highest;

    for (int i = 0; i < size; i++)
    {
        cout << "Enter marks of student "
             << i + 1 << ": ";

        cin >> *(marks + i);

        total += *(marks + i);
    }

    highest = *marks;

    for (int i = 1; i < size; i++)
    {
        if (*(marks + i) > highest)
        {
            highest = *(marks + i);
        }
    }

    cout << "\nStudent Marks:\n";

    for (int i = 0; i < size; i++)
    {
        cout << *(marks + i) << endl;
    }

    cout << "\nTotal Marks: " << total << endl;

    cout << "Average Marks: "
         << static_cast<double>(total) / size << endl;

    cout << "Highest Marks: " << highest << endl;

    delete[] marks;

    marks = nullptr;

    return 0;
}
```

## **Understand the Program**

The important statement is:

```cpp
cin >> *(marks + i);
```

It means:

- `marks` points to the first array element.
- `marks + i` calculates the address of the element at index `i`.
- `*(marks + i)` accesses that element.
- `cin` stores the entered value at that location.

Notice that:

```cpp
marks[i]
```

and

```cpp
*(marks + i)
```

access the same array element.

## **Modify the Lab**

Try these improvements independently:

1. Find the lowest marks.
2. Count students who scored 50 or above.
3. Display students who scored above the average.
4. Create a function to calculate the average using a pointer.
5. Create a function to find the highest marks using a pointer.

# **Chapter 13: Common Pointer Mistakes**

Beginners frequently make the following mistakes.

| Incorrect Code                               | Problem                    | Correct Code                    |
| -------------------------------------------- | -------------------------- | ------------------------------- |
| `int* ptr; cout << *ptr;`                    | Uninitialized pointer      | Initialize before dereferencing |
| `int* ptr = 100;`                            | Integer used as an address | `int* ptr = &number;`           |
| `int* ptr = nullptr; *ptr = 10;`             | Dereferencing null         | Assign a valid address first    |
| `delete ptr; delete ptr;`                    | Double deletion            | Delete only once                |
| `delete ptr;` for a `new[]` array            | Wrong deallocation         | Use `delete[] ptr;`             |
| Accessing `marks[5]` in a five-element array | Out-of-bounds access       | Use indices 0 to 4              |

**Golden Rule:** Never dereference an uninitialized, null, dangling, or otherwise invalid pointer.

# **14. Quick Revision**

## **Important Pointer Operators**

| Operator | Name          | Purpose                                     |
| -------- | ------------- | ------------------------------------------- |
| `&`      | Address-of    | Gets the address of a variable              |
| `*`      | Dereferencing | Accesses the value through a pointer        |
| `++`     | Increment     | Moves to the next element                   |
| `--`     | Decrement     | Moves to the previous element               |
| `->`     | Member access | Accesses a member through an object pointer |

## **Important Pointer Syntax**

```cpp
// Pointer declaration
int* ptr;

// Pointer initialization
int number = 100;
ptr = &number;

// Access value
cout << *ptr;

// Modify value
*ptr = 200;

// Null pointer
int* p = nullptr;

// Pointer to pointer
int** p2 = &ptr;

// Dynamic memory
int* p3 = new int;

// Release memory
delete p3;

// Dynamic array
int* arr = new int[5];

// Release dynamic array
delete[] arr;
```

## **15. Pointer Practice and Progress**

Practice pointer concepts through quizzes, output tracing, debugging, coding exercises, and review questions.

| Practice Activity | Description |
|---|---|
| [Multiple Choice Questions (MCQs)](/cpp/pointers/practice-and-progress/mcqs) | Test your understanding of pointer declarations, addresses, dereferencing, and pointer arithmetic. |
| [Output Practice](/cpp/pointers/practice-and-progress/output-practice) | Trace pointer code and predict the values it prints. |
| [Find and Fix Mistakes](/cpp/pointers/practice-and-progress/find-fix-mistakes) | Identify and correct common pointer errors, including invalid and uninitialized pointers. |
| [Coding Exercises](/cpp/pointers/practice-and-progress/coding-exercises) | Write C++ programs using pointers, arrays, pointer arithmetic, and dynamic memory. |
| [Review Questions](/cpp/pointers/practice-and-progress/review-questions) | Review key ideas about addresses, dereferencing, null pointers, arrays, and memory management. |


