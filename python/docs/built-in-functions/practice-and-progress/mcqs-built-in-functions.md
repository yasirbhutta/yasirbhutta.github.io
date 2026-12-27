---
layout: page
title: "Python Built-in Functions MCQs – Multiple Choice Questions for Practice and Learning"
description: "Test your understanding of Python built-in functions with these multiple choice questions. Practice using functions like map(), filter(), len(), and more with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners preparing for exams or interviews."
keywords: "Python built-in functions MCQs, Python multiple choice questions, Python functions quiz, map function Python, filter function Python, len function Python,zip functions Python programming MCQs, Python coding practice, beginner Python quiz, Python interview questions"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "built-in-functions"
course: "python"
prev: null
next: null
show_practice_progress: null
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Built-in Functions
url: /python/built-in-functions/
---


## Mcqs

### 1. What does the `map()` function return in Python 3?

**ID:** `mfz-mcq-001`

What does the `map()` function return in Python 3?

- **A.** list
- **B.** tuple
- **C.** iterator
- **D.** dict

<details>
<summary>Show answer</summary>

iterator

`map()` in Python 3 returns a map object which is an iterator.
</details>

**Difficulty:** easy

### 2. Which of the following correctly applies `map()` to square a list of numbers `[1, 2, 3]`?

**ID:** `mfz-mcq-002`

Which of the following correctly applies `map()` to square a list of numbers `[1, 2, 3]`?

- **A.** map(lambda x: x**2, [1,2,3])
- **B.** map(x**2, [1,2,3])
- **C.** map([1,2,3], lambda x: x**2)
- **D.** map(lambda: x**2, [1,2,3])

<details>
<summary>Show answer</summary>

map(lambda x: x**2, [1,2,3])

The correct syntax is `map(function, iterable)`; here the function is `lambda x: x**2`.
</details>

**Difficulty:** medium

### 3. What does the `filter()` function return in Python 3?

**ID:** `mfz-mcq-003`

What does the `filter()` function return in Python 3?

- **A.** list
- **B.** iterator
- **C.** set
- **D.** tuple

<details>
<summary>Show answer</summary>

iterator

`filter()` returns a filter object which is an iterator.
</details>

**Difficulty:** easy

### 4. Which of the following keeps only even numbers from a list using `filter()`?

**ID:** `mfz-mcq-004`

Which of the following keeps only even numbers from a list using `filter()`?

- **A.** filter(lambda x: x%2==0, [1,2,3,4])
- **B.** filter(x%2==0, [1,2,3,4])
- **C.** filter([1,2,3,4], lambda x: x%2==0)
- **D.** filter(lambda: x%2==0, [1,2,3,4])

<details>
<summary>Show answer</summary>

filter(lambda x: x%2==0, [1,2,3,4])

The lambda returns `True` for even numbers; `filter()` keeps only those values."
</details>

**Difficulty:** medium

### 5. What happens if `map()` is used with multiple iterables of different lengths?

**ID:** `mfz-mcq-005`

What happens if `map()` is used with multiple iterables of different lengths?

- **A.** Raises an error
- **B.** Stops at the longest iterable
- **C.** Stops at the shortest iterable
- **D.** Fills missing values with None

<details>
<summary>Show answer</summary>

Stops at the shortest iterable

`map()` stops when the shortest iterable is exhausted.
</details>

**Difficulty:** hard

### 6. What does `list(zip([1,2], [3,4]))` return?

**ID:** `mfz-mcq-006`

What does `list(zip([1,2], [3,4]))` return?

- **A.** [(1,3), (2,4)]
- **B.** [(1,2), (3,4)]
- **C.** [1,2,3,4]
- **D.** {1:3, 2:4}

<details>
<summary>Show answer</summary>

[(1,3), (2,4)]

`zip()` pairs items from both lists by index into tuples.
</details>

**Difficulty:** easy

### 7. Which of the following correctly transposes a matrix using `zip()`?

**ID:** `mfz-mcq-007`

Which of the following correctly transposes a matrix using `zip()`?

- **A.** list(zip(matrix))
- **B.** list(zip(*matrix))
- **C.** zip(matrix)
- **D.** zip(matrix, matrix)

<details>
<summary>Show answer</summary>

list(zip(*matrix))

Unpacking with `*` allows `zip()` to transpose rows into columns."
</details>

**Difficulty:** medium

### 8. Which function can be used with `filter()` to remove all falsy values from a list?

**ID:** `mfz-mcq-008`

Which function can be used with `filter()` to remove all falsy values from a list?

- **A.** bool
- **B.** int
- **C.** str
- **D.** list

<details>
<summary>Show answer</summary>

bool

`filter(bool, iterable)` keeps only truthy values.
</details>

**Difficulty:** medium

### 9. What is the type of object returned by `map()` in Python 3?

**ID:** `mfz-mcq-009`

What is the type of object returned by `map()` in Python 3?

- **A.** list
- **B.** map
- **C.** iterator
- **D.** tuple

<details>
<summary>Show answer</summary>

map

The object is of type `map`, which is an iterator."
</details>

**Difficulty:** easy

### 10. What is the output of `list(filter(None, [0, 1, 2, '', 'hello']))`?

**ID:** `mfz-mcq-010`

What is the output of `list(filter(None, [0, 1, 2, '', 'hello']))`?

- **A.** [0, 1, 2, '', 'hello']
- **B.** [1, 2, 'hello']
- **C.** ['', 'hello']
- **D.** [0, '', 'hello']

<details>
<summary>Show answer</summary>

[1, 2, 'hello']

`filter(None, iterable)` removes all falsy values like `0` and `''`.
</details>

**Difficulty:** hard

### 11. Which of these expressions returns `[(1,4), (2,5)]`?

**ID:** `mfz-mcq-011`

Which of these expressions returns `[(1,4), (2,5)]`?

- **A.** list(zip([1,2,3], [4,5]))
- **B.** list(zip([1,2], [4,5,6]))
- **C.** list(zip([1,2,3], [4,5,6]))
- **D.** list(zip([1,2], [4,5]))

<details>
<summary>Show answer</summary>

list(zip([1,2,3], [4,5]))

`zip()` stops at the shortest iterable, here `[4,5]`.
</details>

**Difficulty:** medium

### 12. What is the result of `list(map(str.upper, ['a','b']))`?

**ID:** `mfz-mcq-012`

What is the result of `list(map(str.upper, ['a','b']))`?

- **A.** ['a','b']
- **B.** ['A','B']
- **C.** ['upper(a)', 'upper(b)']
- **D.** ['a.upper()', 'b.upper()']

<details>
<summary>Show answer</summary>

['A','B']

`map(str.upper, iterable)` applies `str.upper` method to each string.
</details>

**Difficulty:** hard

### 13. Which of these functions can be combined with `map()` to apply multiple functions sequentially?

**ID:** `mfz-mcq-013`

Which of these functions can be combined with `map()` to apply multiple functions sequentially?

- **A.** lambda
- **B.** zip
- **C.** filter
- **D.** reduce

<details>
<summary>Show answer</summary>

lambda

A lambda function can wrap multiple function calls and be passed to `map()`."
</details>

**Difficulty:** medium

### 14. What does `list(zip('abc','123'))` return?

**ID:** `mfz-mcq-014`

What does `list(zip('abc','123'))` return?

- **A.** [('abc','123')]
- **B.** [('a','1'), ('b','2'), ('c','3')]
- **C.** [('a','b','c'), ('1','2','3')]
- **D.** [('abc1'), ('abc2'), ('abc3')]

<details>
<summary>Show answer</summary>

[('a','1'), ('b','2'), ('c','3')]

Each character of the strings is paired by index."
</details>

**Difficulty:** easy

### 15. Which of the following correctly filters words with length greater than 3?

**ID:** `mfz-mcq-015`

Which of the following correctly filters words with length greater than 3?

- **A.** filter(lambda w: len(w)>3, ['a','word','python'])
- **B.** filter(len(w)>3, ['a','word','python'])
- **C.** filter(['a','word','python'], lambda w: len(w)>3)
- **D.** filter(lambda: len(w)>3, ['a','word','python'])

<details>
<summary>Show answer</summary>

filter(lambda w: len(w)>3, ['a','word','python'])

The lambda correctly checks length and `filter()` applies it to each element."
</details>

**Difficulty:** medium

### 16. What is the output of `list(map(lambda x,y: x+y, [1,2,3], [4,5,6,7]))`?

**ID:** `mfz-mcq-016`

What is the output of `list(map(lambda x,y: x+y, [1,2,3], [4,5,6,7]))`?

- **A.** [5,7,9,7]
- **B.** [5,7,9]
- **C.** [1,2,3,4,5,6,7]
- **D.** Error

<details>
<summary>Show answer</summary>

[5,7,9]

`map()` stops at the shortest iterable, producing three results.
</details>

**Difficulty:** hard

### 17. Which statement best describes the relationship between `map()` and `filter()`?

**ID:** `mfz-mcq-017`

Which statement best describes the relationship between `map()` and `filter()`?

- **A.** Both transform data
- **B.** map() transforms, filter() selects
- **C.** filter() transforms, map() selects
- **D.** Both select data

<details>
<summary>Show answer</summary>

map() transforms, filter() selects

`map()` applies a function to every element, while `filter()` only keeps those that satisfy a condition.
</details>

**Difficulty:** medium

### 18. What does `list(map(int, ['1','2','3']))` return?

**ID:** `mfz-mcq-018`

What does `list(map(int, ['1','2','3']))` return?

- **A.** ['1','2','3']
- **B.** [1,2,3]
- **C.** [(1),(2),(3)]
- **D.** Error

<details>
<summary>Show answer</summary>

[1,2,3]

The `int` constructor is applied to each string in the list."
</details>

**Difficulty:** easy

### 19. Which of the following statements about `zip()` is true?

**ID:** `mfz-mcq-019`

Which of the following statements about `zip()` is true?

- **A.** It always returns a list
- **B.** It returns an iterator of tuples
- **C.** It fills shorter iterables with None
- **D.** It can only combine two iterables

<details>
<summary>Show answer</summary>

It returns an iterator of tuples

`zip()` produces an iterator of tuples and works with any number of iterables.
</details>

**Difficulty:** hard

### 20. What is the output of `list(filter(lambda x: x>5, range(10)))`?

**ID:** `mfz-mcq-020`

What is the output of `list(filter(lambda x: x>5, range(10)))`?

- **A.** [5,6,7,8,9]
- **B.** [6,7,8,9]
- **C.** [10]
- **D.** Error

<details>
<summary>Show answer</summary>

[6,7,8,9]

The filter keeps only numbers greater than 5 from the range 0–9."
</details>

**Difficulty:** medium

### 21. What does the built-in function `len()` return when used on a string?

**ID:** `bif-mcq-001`

What does the built-in function `len()` return when used on a string?

- **A.** The number of characters in the string
- **B.** The number of unique characters
- **C.** The ASCII value of the first character
- **D.** The last character of the string

<details>
<summary>Show answer</summary>

The number of characters in the string

`len()` returns the total count of characters in the string.
</details>

**Difficulty:** easy

### 22. Which built-in function can be used to get the largest item from an iterable?

**ID:** `bif-mcq-002`

Which built-in function can be used to get the largest item from an iterable?

- **A.** min()
- **B.** max()
- **C.** sum()
- **D.** sorted()

<details>
<summary>Show answer</summary>

max()

`max()` returns the largest item from an iterable based on natural ordering or a provided key.
</details>

**Difficulty:** medium

### 23. What is the return type of the `type()` function in Python?

**ID:** `bif-mcq-003`

What is the return type of the `type()` function in Python?

- **A.** str
- **B.** int
- **C.** type
- **D.** object

<details>
<summary>Show answer</summary>

type

`type()` returns the type of the given object, which itself is an instance of `type`.
</details>

**Difficulty:** easy

### 24. Which function is used to convert a string into a list of its characters?

**ID:** `bif-mcq-004`

Which function is used to convert a string into a list of its characters?

- **A.** list()
- **B.** tuple()
- **C.** set()
- **D.** str()

<details>
<summary>Show answer</summary>

list()

`list('abc')` results in `['a', 'b', 'c']`.
</details>

**Difficulty:** medium

### 25. What does the `zip()` function return in Python 3?

**ID:** `bif-mcq-005`

What does the `zip()` function return in Python 3?

- **A.** list
- **B.** tuple
- **C.** iterator
- **D.** dict

<details>
<summary>Show answer</summary>

iterator

In Python 3, `zip()` returns an iterator of tuples, unlike Python 2 which returned a list.
</details>

**Difficulty:** hard

### 26. Which built-in function converts an object to its string representation?

**ID:** `bif-mcq-006`

Which built-in function converts an object to its string representation?

- **A.** str()
- **B.** repr()
- **C.** ascii()
- **D.** format()

<details>
<summary>Show answer</summary>

str()

`str()` returns a readable string version of an object, often more user-friendly than `repr()`.
</details>

**Difficulty:** easy

### 27. Which function returns the absolute value of a number?

**ID:** `bif-mcq-007`

Which function returns the absolute value of a number?

- **A.** round()
- **B.** abs()
- **C.** pow()
- **D.** math.fabs()

<details>
<summary>Show answer</summary>

abs()

`abs()` returns the absolute value of integers, floats, or complex numbers.
</details>

**Difficulty:** medium

### 28. What does the `sorted()` function return?

**ID:** `bif-mcq-008`

What does the `sorted()` function return?

- **A.** tuple
- **B.** list
- **C.** iterator
- **D.** dict

<details>
<summary>Show answer</summary>

list

`sorted()` always returns a new list containing the sorted elements.
</details>

**Difficulty:** easy

### 29. Which function can be used to dynamically execute a string as Python code?

**ID:** `bif-mcq-009`

Which function can be used to dynamically execute a string as Python code?

- **A.** eval()
- **B.** exec()
- **C.** compile()
- **D.** globals()

<details>
<summary>Show answer</summary>

exec()

`exec()` executes dynamic Python code, while `eval()` only evaluates expressions.
</details>

**Difficulty:** hard

### 30. Which built-in function combines elements from multiple iterables into tuples?

**ID:** `bif-mcq-010`

Which built-in function combines elements from multiple iterables into tuples?

- **A.** map()
- **B.** zip()
- **C.** filter()
- **D.** reduce()

<details>
<summary>Show answer</summary>

zip()

`zip()` pairs items from multiple iterables into tuples until the shortest iterable is exhausted.
</details>

**Difficulty:** medium

### 31. What does the `any()` function return when all elements of an iterable are `False`?

**ID:** `bif-mcq-011`

What does the `any()` function return when all elements of an iterable are `False`?

- **A.** True
- **B.** False
- **C.** None
- **D.** Error

<details>
<summary>Show answer</summary>

False

`any()` returns `True` if at least one element is truthy; otherwise, it returns `False`.
</details>

**Difficulty:** easy

### 32. Which built-in function applies a function to all items in an iterable and returns an iterator?

**ID:** `bif-mcq-012`

Which built-in function applies a function to all items in an iterable and returns an iterator?

- **A.** filter()
- **B.** map()
- **C.** reduce()
- **D.** zip()

<details>
<summary>Show answer</summary>

map()

`map()` applies the given function to every item in the iterable and returns an iterator.
</details>

**Difficulty:** medium

### 33. Which function can be used to create an iterable of numbers, but is not itself a built-in function?

**ID:** `bif-mcq-013`

Which function can be used to create an iterable of numbers, but is not itself a built-in function?

- **A.** range()
- **B.** xrange()
- **C.** enumerate()
- **D.** count()

<details>
<summary>Show answer</summary>

xrange()

`xrange()` was available in Python 2 but not in Python 3; `range()` in Python 3 behaves like `xrange()`.
</details>

**Difficulty:** hard

### 34. Which built-in function returns the Unicode code point of a character?

**ID:** `bif-mcq-014`

Which built-in function returns the Unicode code point of a character?

- **A.** ord()
- **B.** chr()
- **C.** ascii()
- **D.** bytes()

<details>
<summary>Show answer</summary>

ord()

`ord('A')` returns `65`, the Unicode code point for 'A'.
</details>

**Difficulty:** easy

### 35. What does the `enumerate()` function return?

**ID:** `bif-mcq-015`

What does the `enumerate()` function return?

- **A.** list of tuples
- **B.** iterator of tuples
- **C.** set of tuples
- **D.** dict of tuples

<details>
<summary>Show answer</summary>

iterator of tuples

`enumerate()` returns an iterator of `(index, element)` tuples.
</details>

**Difficulty:** medium

### 36. Which function can be used to find the smallest item in an iterable?

**ID:** `bif-mcq-016`

Which function can be used to find the smallest item in an iterable?

- **A.** max()
- **B.** min()
- **C.** sorted()
- **D.** filter()

<details>
<summary>Show answer</summary>

min()

`min()` returns the smallest element from the iterable.
</details>

**Difficulty:** easy

### 37. Which built-in function returns the memory address of an object?

**ID:** `bif-mcq-017`

Which built-in function returns the memory address of an object?

- **A.** id()
- **B.** hash()
- **C.** repr()
- **D.** globals()

<details>
<summary>Show answer</summary>

id()

`id()` returns the unique identity of an object, which is its memory address in CPython.
</details>

**Difficulty:** hard

### 38. Which function is used to check if an object is an instance of a class?

**ID:** `bif-mcq-018`

Which function is used to check if an object is an instance of a class?

- **A.** issubclass()
- **B.** type()
- **C.** isinstance()
- **D.** callable()

<details>
<summary>Show answer</summary>

isinstance()

`isinstance(obj, Class)` checks whether `obj` is an instance of `Class` or its subclasses.
</details>

**Difficulty:** medium

### 39. Which built-in function converts an integer to binary string?

**ID:** `bif-mcq-019`

Which built-in function converts an integer to binary string?

- **A.** oct()
- **B.** bin()
- **C.** hex()
- **D.** format()

<details>
<summary>Show answer</summary>

bin()

`bin(5)` returns `'0b101'`.
</details>

**Difficulty:** easy

### 40. Which built-in function returns the sum of all elements in an iterable?

**ID:** `bif-mcq-020`

Which built-in function returns the sum of all elements in an iterable?

- **A.** reduce()
- **B.** sum()
- **C.** map()
- **D.** all()

<details>
<summary>Show answer</summary>

sum()

`sum()` returns the arithmetic sum of all numeric elements in an iterable.
</details>

**Difficulty:** medium

## Related Articles

- [Python filter() Function - Complete Guide with Examples & Real-World Uses](/python/built-in-functions/filter)
- [Python Built-in Functions – Complete Guide with Examples, MCQs, and Practice](/python/built-in-functions)
- [Python map() Function Explained – Syntax, Usage & Real-Life Examples](/python/built-in-functions/map)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
