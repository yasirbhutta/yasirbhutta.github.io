---
layout: page
title: "C++ Functions: Find and Fix Mistakes"
description: "Debug C++ functions involving declarations, parameters, return values, scope, references, default arguments, overloading, and recursion."
keywords: C++ function debugging, fix function errors, function prototype mistakes, C++ recursion errors, parameter errors
---

Find the function-related mistake in each snippet and correct it. Assume `<iostream>` and `<string>` are included and `std::` is used. Each exercise has one intended mistake.

## Function Declarations and Calls

### 1. Call the Function

Make the function execute.

```cpp
void greet()
{
    std::cout << "Hello";
}

greet;
```

### 2. Match the Argument Count

Fix the call to provide the arguments required by the function.

```cpp
int add(int first, int second)
{
    return first + second;
}

std::cout << add(5);
```

### 3. Use a Valid Prototype

Correct the function prototype.

```cpp
int multiply(int, int)
```

### 4. Match the Return Type

Correct the function so it can return the calculated integer.

```cpp
void square(int number)
{
    return number * number;
}
```

## Parameters, Returns, and Scope

### 5. Return the Result Instead of Printing It

Make `getDouble` return the calculated value to its caller.

```cpp
int getDouble(int number)
{
    std::cout << number * 2;
}
```

### 6. Return a Boolean Value

Correct the function's return type so it can return the comparison result.

```cpp
int isPositive(int number)
{
    return number > 0;
}
```

### 7. Use a Variable Within Its Scope

Fix the code so the result can be printed after the function call.

```cpp
void calculate()
{
    int result = 4 + 5;
}

calculate();
std::cout << result;
```

### 8. Preserve the Original with Pass by Value

Change the parameter so `increase` updates `number` in the calling function.

```cpp
void increase(int number)
{
    number += 1;
}

int number = 3;
increase(number);
std::cout << number;
```

### 9. Define a Reference Parameter Correctly

Correct the function so it modifies the caller's variable through a reference.

```cpp
void setValue(int value&)
{
    value = 10;
}
```

## Prototypes and Default Arguments

### 10. Match Declaration and Definition

Make the prototype agree with the function definition.

```cpp
int subtract(int);

int subtract(int first, int second)
{
    return first - second;
}
```

### 11. Place Default Arguments Correctly

Fix the parameter list so the function can be called as `display("Hamza")`.

```cpp
void display(int semester = 1, std::string name)
{
    std::cout << name << " " << semester;
}
```

### 12. Declare the Default Argument Once

Correct the prototype and definition so the default argument is not repeated.

```cpp
int doubleValue(int value = 2);

int doubleValue(int value = 2)
{
    return value * 2;
}
```

## Overloading and Recursion

### 13. Overload with Different Parameters

Make these functions valid overloads.

```cpp
int calculate(int value)
{
    return value;
}

double calculate(int value)
{
    return value * 1.5;
}
```

### 14. Add a Recursive Base Case

Fix the recursive function so it stops when it reaches zero.

```cpp
void countDown(int number)
{
    std::cout << number << " ";
    countDown(number - 1);
}
```

### 15. Return the Recursive Result

Fix the function so it returns the factorial calculation correctly.

```cpp
int factorial(int number)
{
    if (number <= 1)
    {
        return 1;
    }
    number * factorial(number - 1);
}
```

<details>
<summary>Show solutions</summary>

1. Call the function with parentheses: `greet();`.
2. Provide both arguments: `std::cout << add(5, 3);`.
3. End the prototype with a semicolon: `int multiply(int, int);`.
4. Use a matching return type: `int square(int number)`.
5. Return the value: `return number * 2;`.
6. Declare the return type as `bool`: `bool isPositive(int number)`.
7. Return the result and capture it: `int calculate() { return 4 + 5; }` then `int result = calculate();`.
8. Use a reference parameter: `void increase(int& number)`.
9. Put `&` with the parameter type: `void setValue(int& value)`.
10. Make the prototype match the two-parameter definition: `int subtract(int, int);`.
11. Parameters with defaults must come after required parameters: `void display(std::string name, int semester = 1)`.
12. Keep the default in the prototype only: `int doubleValue(int value);` in the definition.
13. Overloads must have different parameter lists. For example, change the second parameter type to `double`:

   ```cpp
   double calculate(double value)
   {
       return value * 1.5;
   }
   ```

14. Add a base case before the recursive call:

   ```cpp
   if (number <= 0) return;
   ```

15. Return the recursive expression: `return number * factorial(number - 1);`.

</details>

## Functions Practice and Progress

| Practice Activity | Description |
|---|---|
| [Multiple Choice Questions (MCQs)](/cpp/functions/practice-and-progress/mcqs) | Check your understanding of function syntax, parameters, scope, references, overloading, and recursion. |
| [Output Practice](/cpp/functions/practice-and-progress/output-practice) | Trace function calls and predict their output. |
| [Find and Fix Mistakes](/cpp/functions/practice-and-progress/find-fix-mistakes) | Identify and correct common function errors. |
| [Coding Exercises](/cpp/functions/practice-and-progress/coding-exercises) | Write programs using function declarations, parameters, returns, references, and recursion. |
| [Review Questions](/cpp/functions/practice-and-progress/review-questions) | Review the main concepts covered in the functions lessons. |

## Related Topics

- [Introduction to Functions in C++](/cpp/functions/intro-functions.md)
- [Function Parameters and Return Values in C++](/cpp/functions/function-parameters-return-values.md)
- [Function Prototypes, Variable Scope and Parameter Passing](/cpp/functions/prototypes-scope-parameter-passing.md)
- [Advanced C++ Functions: Default Arguments, Overloading and Recursion](/cpp/functions/default-arguments-overloading-recursion.md)
