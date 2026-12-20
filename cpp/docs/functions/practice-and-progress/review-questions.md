---
layout: page
title: "C++ Functions Review Questions"
description: "Review C++ functions with questions about declarations, parameters, return values, scope, references, default arguments, overloading, and recursion."
keywords: C++ function review questions, parameters and arguments, return values, function scope, pass by reference, recursion
---

Use these questions to explain function concepts in your own words and review the examples from the lessons.

## Function Basics, Declarations, and Calls

1. What is a function, and why do programs use functions?
2. What is the difference between a function definition and a function call?
3. What are the main parts of a function definition?
4. What happens to program execution when a function is called?
5. What is a function prototype, and when is one needed?
6. How do a declaration, a definition, and a call differ?

## Parameters, Arguments, and Return Values

7. What is a parameter? What is an argument?
8. In `add(4, 7)`, which values are the arguments?
9. Can a function receive more than one parameter? Give an example.
10. What does the `return` statement do?
11. How does returning a value differ from displaying a value with `std::cout`?
12. What is the difference between a `void` function and a function with return type `int`?
13. What are the four common combinations of functions with or without parameters and return values?
14. What return type would suit a function that reports whether a number is positive?

## Scope and Parameter Passing

15. What is variable scope?
16. What is a local variable, and when does its lifetime usually end?
17. What is a global variable, and where can it be accessed?
18. How are scope and lifetime different?
19. What happens to the original argument when a parameter is passed by value and changed inside the function?
20. How does pass by reference let a function change the caller's variable?
21. In a parameter declaration such as `int& number`, what does `&` mean?
22. Why can pass by reference be useful when swapping two variables?

## Default Arguments and Function Overloading

23. What is a default argument, and what happens when the caller leaves that argument out?
24. Where should parameters with default values appear in a parameter list?
25. When a prototype is used, where should a default value be written?
26. What is function overloading?
27. Which changes to a parameter list can distinguish overloaded functions?
28. Why can two functions with the same name and parameters not be overloaded by changing only their return types?

## Recursion

29. What is recursion?
30. What is a base case, and why does a recursive function need one?
31. How should each recursive call move toward its base case?
32. What is the difference between the calls moving deeper and returning back through a recursive function?
33. How can a recursive function calculate the factorial of a positive integer?
34. Give one advantage and one drawback of recursion compared with iteration.
35. What problem can occur if a recursive function does not reach its base case?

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
