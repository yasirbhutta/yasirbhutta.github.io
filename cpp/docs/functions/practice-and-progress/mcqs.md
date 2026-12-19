---
layout: page
title: "Multiple Choice Questions (MCQs) C++"
description: "Test your understanding of C++ functions, including parameters, arguments, return values, and void functions, with multiple-choice questions."
keywords: C++ functions quiz, C++ function MCQs, C++ parameters and arguments, C++ return values, void functions, C++ programming questions
---

## **Multiple Choice Questions (MCQs)**

**Select the best answer.**

**1. In **`void display(int num)`**, what is **`num`**?**

- A) Argument
- B) Parameter
- C) Return value
- D) Function call

**2. In **`add(10, 20)`**, what are **`10`** and **`20`**?**

- A) Parameters
- B) Arguments
- C) Return types
- D) Function names

**3. Which keyword sends a value back from a function?**

- A) `cout`
- B) `void`
- C) `return`
- D) `int`

**4. Which return type is appropriate for a function returning true or false?**

- A) `int`
- B) `void`
- C) `bool`
- D) `char`

**6. What is the output of **`return 5 + 3`**?**

- A) 5
- B) 3
- C) 8
- D) 53

**7. Which statement is correct about **`cout`**?**

- A) It returns a value to `main()`.
- B) It displays information.
- C) It declares parameters.
- D) It defines a function.

<!-- ### **Basic Concepts of Functions** -->

**8. Which keyword is used when a function does not return any value?**

- A) `int`
- B) `void`
- C) `return`
- D) `float`

**9. What is the main purpose of a function in C++?**

- A) To increase program size
- B) To divide a program into reusable parts
- C) To remove variables
- D) To stop program execution

**10. Which of the following is a valid function declaration?**

- A) `int calculate;`
- B) `function calculate();`
- C) `int calculate();`
- D) `calculate int();`

**11. What is a function call?**

- A) Defining a variable
- B) Executing a function
- C) Declaring a header file
- D) Creating a loop

**12. Which part of a function specifies the type of value it returns?**

- A) Function name
- B) Parameter
- C) Return type
- D) Function body

<!-- ### **Parameters and Arguments** -->


**13. What are the values passed to a function called?**

- A) Parameters
- B) Arguments
- C) Return types
- D) Operators

**14. Which function accepts two integer parameters?**

- A) `void add()`
- B) `void add(int a, int b)`
- C) `int add`
- D) `add(int)`

**15. What happens if a function requires two arguments but is called with only one?**

- A) The program automatically adds zero
- B) The function executes normally
- C) A compilation error occurs
- D) The function returns zero

**16. Which statement correctly calls the function **`display()`**?**

- A) `void display;`
- B) `call display;`
- C) `display();`
- D) `function display();`

<!-- ### **Return Types and Return Statements** -->

**17. Which return type is suitable for a function that returns a decimal value?**

- A) `void`
- B) `double`
- C) `char`
- D) `bool`

**18. What does the **`return`** statement do?**

- A) Repeats a function
- B) Sends a value back to the calling function
- C) Declares a variable
- D) Displays output

**19. What is the output of the following function?**

```cpp
int calculate()
{
    return 10 + 5;
}
```

- A) 10
- B) 5
- C) 15
- D) 105

**20. Which function correctly returns the square of a number?**

- A) `void square(int n) { return n * n; }`
- B) `int square(int n) { return n * n; }`
- C) `int square() { cout << n * n; }`
- D) `square(int n) { return; }`

<!-- ### **Types of Functions** -->

**21. Which function receives no parameters and returns no value?**

- A) `int display(int x)`
- B) `void display()`
- C) `int display()`
- D) `void display(int x)`

**22. Which function receives parameters but does not return a value?**

- A) `void display(int x)`
- B) `int display()`
- C) `void display()`
- D) `int display(int x)`

**23. Which function receives no parameters but returns a value?**

- A) `void getNumber(int x)`
- B) `int getNumber()`
- C) `void getNumber()`
- D) `int getNumber(int x)`

**24. Which function receives parameters and returns a value?**

- A) `void show()`
- B) `int getNumber()`
- C) `void show(int x)`
- D) `int calculate(int x)`

**25. Which of the following functions can return a calculated result to **`main()`**?**

- A) `void display()`
- B) `void show(int x)`
- C) `int calculate(int x)`
- D) `void print(int x)`

<!-- ### **Function Prototypes and Scope** -->

**26. What happens to a local variable when its function finishes execution?**

- A) It becomes global
- B) It remains permanently available
- C) Its lifetime ends
- D) It is automatically returned to `main()`

**27. What is the output of the following program?**

```cpp
#include <iostream>
using namespace std;

int add(int a, int b)
{
    return a + b;
}

int main()
{
    cout << add(4, 6);
    return 0;
}
```

- A) 4
- B) 6
- C) 10
- D) 46

**28. What is function overloading in C++?**

- A) Defining multiple functions with the same name but different parameter lists
- B) Calling a function repeatedly
- C) Defining multiple variables with the same name
- D) Returning multiple values from a function


**29. Which symbol is used to declare a reference parameter in C++?**

- A) `*`
- B) `#`
- C) `&`
- D) `%`

**30. What is recursion in C++?**

- A) A function calling itself
- B) A function calling another program
- C) A variable calling a function
- D) A function without parameters

**Q1. What is the purpose of a function prototype?**

A. To execute a function

B. To inform the compiler about a function

C. To declare a variable

D. To stop program execution

**Q2. Which statement is a valid function prototype?**

A. int add(int a, int b)

B. int add(int, int);

C. add(int, int);

D. void add(int, int)

**Q3. Where is a local variable declared?**

A. Outside all functions

B. Inside a function or block

C. Only in header files

D. Only in main()

**Q4. What is a global variable?**

A. A variable declared inside a loop

B. A variable declared inside a function

C. A variable declared outside all functions

D. A function parameter

**Q5. What is passed in pass by value?**

A. Original variable itself

B. A copy of the argument

C. A global variable

D. A function prototype

**Q6. Which parameter uses pass by reference?**

A. int x

B. float x

C. int &x

D. void x

**Q7. What happens when a pass-by-value parameter is modified?**

A. Original variable always changes

B. Only the parameter copy changes

C. Program stops

D. Function is deleted

**Q8. What happens when a pass-by-reference parameter is modified?**

A. Only a copy changes

B. Original variable changes

C. No variable changes

D. The function returns void

**Q9. What is the output after calling update(a) if a is 10 and update takes int &x and adds 5?**

A. 10

B. 5

C. 15

D. 0

**Q10. Which concept is used to swap original variables inside a function?**

A. Pass by value

B. Pass by reference

C. Function prototype only

D. Local variable only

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

- [Introduction to Functions in C++](/cpp/docs/functions/intro-functions.md)
- [Function Parameters and Return Values in C++](/cpp/docs/functions/function-parameters-return-values.md)
- [Function Prototypes, Variable Scope and Parameter Passing](/cpp/docs/functions/prototypes-scope-parameter-passing.md)
- [Advanced C++ Functions: Default Arguments, Overloading and Recursion](/cpp/docs/functions/default-arguments-overloading-recursion.md)


