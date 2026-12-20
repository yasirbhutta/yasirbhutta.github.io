---
layout: page
title: "C++ Arrays Review Questions"
description: "Review C++ arrays with questions about declarations, initialization, indexing, traversal, array length, and two-dimensional arrays."
keywords: C++ array review questions, C++ array indexing, array initialization, C++ array traversal, two-dimensional arrays
---

Answer in your own words or support your explanation with a short C++ example.

## Array Basics, Declaration, and Initialization

1. What is an array, and what kinds of values can one array store?
2. What does it mean for an array to have a fixed size?
3. In `int scores[5];`, what is the element type and how many elements can the array hold?
4. What is the index of the first element of a C++ array?
5. What are the valid indexes for an array with five elements?
6. What is the difference between declaring an array and initializing it?
7. How can the compiler determine an array's size from its initializer?
8. What can happen if code accesses an array using an invalid index?

## Traversing and Processing One-Dimensional Arrays

9. How can a `for` loop visit every element of a five-element array?
10. Why is `i < length` commonly used as a loop condition for an array?
11. How would you calculate the sum of all values in an integer array?
12. Why should a total or count variable be initialized before a loop uses it?
13. How can a program count the even numbers in an array?
14. How can you find the largest or smallest value in an array?
15. What steps does a linear search follow to find a target value?
16. How can an array be copied into another array in reverse order?
17. Why does assigning one built-in array directly to another with `=` not copy all its elements?
18. What is the basic idea behind bubble sort?

## Finding an Array's Length

19. How does `sizeof(values) / sizeof(values[0])` calculate the number of elements in a built-in array?
20. Why does that `sizeof` formula work only when `values` is still an array in the current scope?
21. When is `std::size(values)` available, and what header is commonly included for it?
22. What is a null-terminated character string?
23. What does `strlen()` count, and does its count include the terminating null character?
24. Why is `strlen()` not a general method for finding the length of an integer array?

## Two-Dimensional Arrays

25. What does a two-dimensional array represent?
26. How do you declare an integer array with three rows and four columns?
27. How many elements are stored in `int table[3][4]`?
28. What do the two indexes in `table[row][column]` identify?
29. How can nested loops visit every element in a two-dimensional array?
30. In a typical nested-loop traversal, which loop controls rows and which controls columns?
31. How would you calculate the sum of each row in a matrix?
32. Give an example of a real-world record that could be stored in a two-dimensional array.

## Related Topics

- [C++ One-Dimensional Arrays](/cpp/arrays/cpp-arrays)
- [Finding the Length of a C++ Array](/cpp/arrays/cpp-array-length)
- [C++ Two-Dimensional Arrays](/cpp/arrays/two-dimensional-arrays)
