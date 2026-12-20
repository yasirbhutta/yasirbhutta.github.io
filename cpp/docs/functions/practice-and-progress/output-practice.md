---
layout: page
title: "C++ Functions Output Practice"
description: "Predict C++ function output involving calls, parameters, return values, scope, references, default arguments, overloading, and recursion."
keywords: C++ function output practice, trace functions, parameters and return values, recursion output, function scope
---

Predict the output of each independent snippet. Assume `<iostream>` is included and `std::` is used.

## Function Calls and Return Values

### 1. Call a Void Function

```cpp
void greet()
{
    std::cout << "Hello";
}

greet();
std::cout << "!";
```

### 2. Pass Arguments to Parameters

```cpp
int add(int first, int second)
{
    return first + second;
}

std::cout << add(4, 7);
```

### 3. Use a Return Value

```cpp
int square(int number)
{
    return number * number;
}

int answer = square(5);
std::cout << answer;
```

### 4. Return Ends the Function

```cpp
int choose()
{
    return 3;
    std::cout << "Later";
}

std::cout << choose();
```

## Scope and Parameter Passing

### 5. Pass by Value

```cpp
void change(int number)
{
    number = 20;
}

int value = 8;
change(value);
std::cout << value;
```

### 6. Pass by Reference

```cpp
void change(int& number)
{
    number = 20;
}

int value = 8;
change(value);
std::cout << value;
```

### 7. Local Variable Scope

```cpp
int value = 10;

void show()
{
    int value = 4;
    std::cout << value << " ";
}

show();
std::cout << value;
```

### 8. Call a Function with a Prototype

```cpp
int doubleValue(int);

int main()
{
    std::cout << doubleValue(6);
}

int doubleValue(int value)
{
    return value * 2;
}
```

## Default Arguments and Overloading

### 9. Use a Default Argument

```cpp
int multiply(int value, int factor = 3)
{
    return value * factor;
}

std::cout << multiply(4) << " " << multiply(4, 2);
```

### 10. Select an Overloaded Function

```cpp
int show(int value)
{
    return value + 1;
}

int show(double value)
{
    return static_cast<int>(value) + 5;
}

std::cout << show(4) << " " << show(4.0);
```

### 11. Overload by Parameter Count

```cpp
int total(int first)
{
    return first;
}

int total(int first, int second)
{
    return first + second;
}

std::cout << total(7) << " " << total(7, 3);
```

## Recursion

### 12. Reach a Base Case

```cpp
void count(int number)
{
    if (number == 0)
    {
        return;
    }

    std::cout << number << " ";
    count(number - 1);
}

count(3);
```

### 13. Return from Recursive Calls

```cpp
int sumTo(int number)
{
    if (number == 1)
    {
        return 1;
    }
    return number + sumTo(number - 1);
}

std::cout << sumTo(4);
```

### 14. Trace Factorial Recursion

```cpp
int factorial(int number)
{
    if (number <= 1)
    {
        return 1;
    }
    return number * factorial(number - 1);
}

std::cout << factorial(4);
```

### 15. Recursive Calls Unwind

```cpp
void display(int number)
{
    if (number == 0)
    {
        return;
    }

    display(number - 1);
    std::cout << number << " ";
}

display(3);
```

<details>
<summary>Show answers</summary>

1. `Hello!`
2. `11`
3. `25`
4. `3` (`"Later"` is unreachable.)
5. `8`
6. `20`
7. `4 10`
8. `12`
9. `12 8`
10. `5 9`
11. `7 10`
12. `3 2 1 `
13. `10`
14. `24`
15. `1 2 3 `

</details>

## Functions Practice and Progress

Use the practice pages to review function concepts, trace code, debug mistakes, and write programs.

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
