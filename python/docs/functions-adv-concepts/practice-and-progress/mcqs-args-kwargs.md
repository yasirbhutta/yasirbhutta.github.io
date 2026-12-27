---
layout: page
title: "Python *args and **kwargs MCQs – Multiple Choice Questions for Practice and Learning"
description: "Test your understanding of Python *args and **kwargs with these multiple choice questions. Practice function arguments, flexible parameters, and advanced function concepts with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners."
keywords: "Python *args MCQs, Python **kwargs MCQs, Python function arguments, Python multiple choice questions, Python function quiz, Python flexible parameters, Python programming MCQs, Python advanced functions, beginner Python quiz, Python coding"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "args-kwargs"
course: "python"
prev: null
next: null
show_practice_progress: null
show_mini_project: null
show_toc: true
breadcrumb: 
- title: functions
url: /python/functions/
---


## Mcqs

### 1. What is the type of the variable that collects positional arguments when using `*args` in a Python function?

**ID:** `ak-mcq-001`

What is the type of the variable that collects positional arguments when using `*args` in a Python function?

- **A.** list
- **B.** tuple
- **C.** dict
- **D.** set

<details>
<summary>Show answer</summary>

tuple

`*args` collects all extra positional arguments into a tuple inside the function.
</details>

**Difficulty:** easy

### 2. What does `**kwargs` collect inside a Python function?

**ID:** `ak-mcq-002`

What does `**kwargs` collect inside a Python function?

- **A.** a list of positional arguments
- **B.** a tuple of positional arguments
- **C.** a dictionary of keyword arguments
- **D.** a set of keyword arguments

<details>
<summary>Show answer</summary>

a dictionary of keyword arguments

`**kwargs` collects all extra keyword arguments into a dictionary inside the function.
</details>

**Difficulty:** easy

### 3. Which symbol is used to define `*args` in a Python function?

**ID:** `ak-mcq-003`

Which symbol is used to define `*args` in a Python function?

- **A.** *
- **B.** **
- **C.** &
- **D.** #

<details>
<summary>Show answer</summary>

*

The single asterisk `*` is used to collect positional arguments.
</details>

**Difficulty:** easy

### 4. Which symbol is used to define `**kwargs` in a Python function?

**ID:** `ak-mcq-004`

Which symbol is used to define `**kwargs` in a Python function?

- **A.** *
- **B.** **
- **C.** &
- **D.** ##

<details>
<summary>Show answer</summary>

**

The double asterisk `**` is used to collect keyword arguments into a dictionary.
</details>

**Difficulty:** easy

### 5. What is the output of the following code?

**ID:** `ak-mcq-005`

What is the output of the following code?

```python
def test(*args):
    return args
print(test(1, 2, 3))
```

- **A.** [1, 2, 3]
- **B.** (1, 2, 3)
- **C.** {1: 2, 3: None}
- **D.** Error

<details>
<summary>Show answer</summary>

(1, 2, 3)

`*args` packs the arguments into a tuple, so the output is (1, 2, 3).
</details>

**Difficulty:** medium

### 6. What is the output of the following code?

**ID:** `ak-mcq-006`

What is the output of the following code?

```python
def test(**kwargs):
    return kwargs
print(test(a=1, b=2))
```

- **A.** {'a': 1, 'b': 2}
- **B.** [('a', 1), ('b', 2)]
- **C.** ('a', 'b')
- **D.** Error

<details>
<summary>Show answer</summary>

{'a': 1, 'b': 2}

`**kwargs` collects the keyword arguments into a dictionary.
</details>

**Difficulty:** medium

### 7. Which of the following is TRUE about using both `*args` and `**kwargs` in the same function?

**ID:** `ak-mcq-007`

Which of the following is TRUE about using both `*args` and `**kwargs` in the same function?

- **A.** `*args` must come before `**kwargs`
- **B.** `**kwargs` must come before `*args`
- **C.** Order does not matter
- **D.** They cannot be used together

<details>
<summary>Show answer</summary>

`*args` must come before `**kwargs`

In function definitions, `*args` must appear before `**kwargs`.
</details>

**Difficulty:** medium

### 8. What will the following function print?

**ID:** `ak-mcq-008`

What will the following function print?

```python
def show(*args, **kwargs):
    print(args)
    print(kwargs)
show(1, 2, x=3, y=4)
```

- **A.** (1, 2) and {'x': 3, 'y': 4}
- **B.** [1, 2] and {'x': 3, 'y': 4}
- **C.** (1, 2, 'x', 'y') and {}
- **D.** () and {'1': 2, 'x': 3, 'y': 4}

<details>
<summary>Show answer</summary>

(1, 2) and {'x': 3, 'y': 4}

`*args` captures positional arguments into a tuple, `**kwargs` captures keyword arguments into a dictionary.
</details>

**Difficulty:** medium

### 9. What is the correct order of parameters in a Python function definition when using `*args` and `**kwargs`?

**ID:** `ak-mcq-009`

What is the correct order of parameters in a Python function definition when using `*args` and `**kwargs`?

- **A.** Regular arguments → *args → **kwargs
- **B.** *args → Regular arguments → **kwargs
- **C.** **kwargs → *args → Regular arguments
- **D.** Any order is valid

<details>
<summary>Show answer</summary>

Regular arguments → *args → **kwargs

The correct order is: regular parameters first, then *args, then **kwargs.
</details>

**Difficulty:** medium

### 10. What is the output of the following code?

**ID:** `ak-mcq-010`

What is the output of the following code?

```python
def func(a, *args, **kwargs):
    print(a, args, kwargs)
func(1, 2, 3, x=4, y=5)
```

- **A.** 1 (2, 3) {'x': 4, 'y': 5}
- **B.** 1 [2, 3] {'x': 4, 'y': 5}
- **C.** 1 (2, 3, 'x', 'y') {}
- **D.** 1 () {'a': 1, 'x': 4, 'y': 5}

<details>
<summary>Show answer</summary>

1 (2, 3) {'x': 4, 'y': 5}

`a` takes the first positional argument, `*args` captures the remaining ones, and `**kwargs` captures the keyword arguments.
</details>

**Difficulty:** hard

### 11. Which function definition is valid?

**ID:** `ak-mcq-011`

Which function definition is valid?

- **A.** def func(*args, a, **kwargs): pass
- **B.** def func(a, *args, **kwargs): pass
- **C.** def func(**kwargs, *args, a): pass
- **D.** def func(**kwargs, *args): pass

<details>
<summary>Show answer</summary>

def func(a, *args, **kwargs): pass

The correct order is normal arguments, then *args, then **kwargs.
</details>

**Difficulty:** hard

### 12. What will this code print?

**ID:** `ak-mcq-012`

What will this code print?

```python
def calc(*args):
    return sum(args)
print(calc(1, 2, 3, 4))
```

- **A.** 10
- **B.** (1, 2, 3, 4)
- **C.** Error
- **D.** [1, 2, 3, 4]

<details>
<summary>Show answer</summary>

10

`*args` collects (1,2,3,4) into a tuple, and sum() adds them to return 10.
</details>

**Difficulty:** hard

### 13. What will this code print?

**ID:** `ak-mcq-013`

What will this code print?

```python
def merge_dicts(**kwargs):
    return kwargs
print(merge_dicts(a=1, b=2, c=3))
```

- **A.** {'a': 1, 'b': 2, 'c': 3}
- **B.** ['a', 'b', 'c']
- **C.** (1, 2, 3)
- **D.** Error

<details>
<summary>Show answer</summary>

{'a': 1, 'b': 2, 'c': 3}

`**kwargs` collects keyword arguments into a dictionary.
</details>

**Difficulty:** hard

### 14. What is the output of this code?

**ID:** `ak-mcq-014`

What is the output of this code?

```python
def show_args_kwargs(*args, **kwargs):
    return len(args) + len(kwargs)
print(show_args_kwargs(1,2,3,x=4,y=5))
```

- **A.** 2
- **B.** 3
- **C.** 5
- **D.** Error

<details>
<summary>Show answer</summary>

5

`*args` captures (1,2,3) → length 3, `**kwargs` captures {'x':4,'y':5} → length 2, total = 5.
</details>

**Difficulty:** hard

### 15. What will happen if you pass duplicate keyword arguments to a function with `**kwargs`?

**ID:** `ak-mcq-015`

What will happen if you pass duplicate keyword arguments to a function with `**kwargs`?

```python
def test(**kwargs):
    print(kwargs)
# test(x=1, x=2)
```

- **A.** The last value will overwrite the previous one
- **B.** Both values will be stored
- **C.** Python raises a SyntaxError
- **D.** Python raises a RuntimeError

<details>
<summary>Show answer</summary>

Python raises a SyntaxError

In Python, duplicate keyword arguments are not allowed, and defining them results in a SyntaxError.
</details>

**Difficulty:** hard

## Related Articles

- [*args and **kwargs in Python – Beginner’s Guide with Examples and Coding Tasks](/python/functions-adv-concepts/agrs-kwargs)
- [Advance Function Concepts](/python/functions-adv-concepts)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
