---
layout: page
title: "Python for Loops – True or False Questions for Quick Practice"
description: "Test your knowledge of Python for loops with true or false questions. A fast and effective way for beginners to reinforce concepts like syntax, iteration, and loop behavior."
keywords: "Python for loop true false, Python loop quiz, for loop quick practice, beginner Python questions, Python syntax quiz, Python iteration check, Python true or false test, loop understanding Python"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "loops-for"
course: "python"
prev: /python/loops-for/
next: /python/loops-for/practice-and-progress/fill-blanks-loops-for
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: loops-for
url: /python/loops-for/
---


## True False

### 1. A for loop in Python requires parentheses around its condition.

**ID:** `for-tf-001`

A for loop in Python requires parentheses around its condition.

<details>
<summary>Show answer</summary>

False

Python for loops use the syntax `for item in iterable:` without parentheses. Parentheses are used in some other languages but not in Python's for loops.
</details>

**Difficulty:** easy

### 2. The range() function includes both the start and stop values in its sequence.

**ID:** `for-tf-002`

The range() function includes both the start and stop values in its sequence.

<details>
<summary>Show answer</summary>

False

range(start, stop) generates numbers from start (inclusive) to stop (exclusive). For example, range(1, 5) produces 1, 2, 3, 4.
</details>

**Difficulty:** easy

### 3. The else clause in a for loop executes only if the loop completes without encountering a break statement.

**ID:** `for-tf-003`

The else clause in a for loop executes only if the loop completes without encountering a break statement.

<details>
<summary>Show answer</summary>

True

The else clause in Python's for loops is unique and executes only when the loop exhausts the iterable (for loop) or the condition becomes false (while loop) without hitting a break statement.
</details>

**Difficulty:** medium

### 4. You can modify the list you're iterating over within a for loop without consequences.

**ID:** `for-tf-004`

You can modify the list you're iterating over within a for loop without consequences.

<details>
<summary>Show answer</summary>

False

Modifying a list while iterating over it can lead to unexpected behavior, including skipped elements or infinite loops. It's generally safer to iterate over a copy of the list if modifications are needed.
</details>

**Difficulty:** easy

### 5. A for loop in Python can only iterate over numerical ranges created by the range() function.

**ID:** `for-tf-006`

A for loop in Python can only iterate over numerical ranges created by the range() function.

<details>
<summary>Show answer</summary>

False

Python for loops can iterate over any iterable, including lists, tuples, strings, dictionaries, sets, and custom iterable objects - not just numerical ranges.
</details>

**Difficulty:** hard

### 6. In a nested for loop, a break statement in the inner loop will exit both the inner and outer loops.

**ID:** `for-tf-007`

In a nested for loop, a break statement in the inner loop will exit both the inner and outer loops.

<details>
<summary>Show answer</summary>

False

A break statement only exits the innermost loop it's contained in. To exit multiple loops, you would need additional logic or flags.
</details>

**Difficulty:** medium

### 7. The loop variable in a for loop maintains its value after the loop completes.

**ID:** `for-tf-008`

The loop variable in a for loop maintains its value after the loop completes.

<details>
<summary>Show answer</summary>

True

The loop variable remains in scope after the loop finishes and retains its last assigned value from the loop.
</details>

**Difficulty:** easy

### 8. You can use a for loop to iterate over the key-value pairs of a dictionary using the items() method.

**ID:** `for-tf-009`

You can use a for loop to iterate over the key-value pairs of a dictionary using the items() method.

<details>
<summary>Show answer</summary>

True

dict.items() returns an iterable view of (key, value) pairs, allowing you to iterate over both simultaneously: `for k, v in my_dict.items():`
</details>

**Difficulty:** medium

### 9. List comprehensions are just syntactic sugar for equivalent for loops.

**ID:** `for-tf-010`

List comprehensions are just syntactic sugar for equivalent for loops.

<details>
<summary>Show answer</summary>

True

List comprehensions are indeed a more concise way to write certain for loops that build lists, and they compile to similar bytecode as the equivalent explicit for loop implementation.
</details>

**Difficulty:** hard

## Related Articles

- [Python for Loop Exercises – Practice Iteration with Coding Tasks](/python/loops-for/practice-and-progress/exercises-loops-for)
- [Python for Loops – Fill in the Blanks Exercises for Beginners](/python/loops-for/practice-and-progress/fill-blanks-loops-for)
- [Find and Fix Mistakes – Python for Loops Debugging Practice](/python/loops-for/practice-and-progress/find-fix-mistakes-loops-for)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
