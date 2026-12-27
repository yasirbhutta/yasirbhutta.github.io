---
layout: page
title: "Python List Comprehension MCQs – Multiple Choice Questions for Practice and Learning"
description: "Test and improve your understanding of Python dictionaries with these multiple choice questions. Practice key concepts like key-value pairs, dictionary methods, and data manipulation with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners."
keywords: "Python dictionaries MCQs, Python dictionary multiple choice questions, Python dictionary quiz, Python dictionary methods, Python key-value pairs, Python programming MCQs, Python dictionary exercises, beginner Python dictionaries, Python coding practice,"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "list-comprehension"
course: "python"
prev: "/python/list-comprehension/"
show_practice_progress: null
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Dictionaries
url: /python/list-comprehension/
---


## Mcqs

### 1. What is the output of this list comprehension?

**ID:** `lc-mcq-001`

What is the output of this list comprehension?

```python
print([x * 2 for x in range(3)])
```

- **A.** [0, 2, 4]
- **B.** [2, 4, 6]
- **C.** [1, 2, 3]
- **D.** [0, 1, 2]

<details>
<summary>Show answer</summary>

[0, 2, 4]

Each number in range(3) is multiplied by 2: [0*2, 1*2, 2*2].
</details>

**Difficulty:** easy

### 2. What does this list comprehension filter?

**ID:** `lc-mcq-002`

What does this list comprehension filter?

```python
numbers = [1, 2, 3, 4, 5]
print([x for x in numbers if x % 2 == 0])
```

- **A.** [1, 3, 5]
- **B.** [2, 4]
- **C.** [2, 3, 4]
- **D.** [1, 2, 3, 4, 5]

<details>
<summary>Show answer</summary>

[2, 4]

It filters only even numbers using the condition `x % 2 == 0`.
</details>

**Difficulty:** medium

### 3. What will the following list comprehension produce?

**ID:** `lc-mcq-003`

What will the following list comprehension produce?

```python
print([char for char in "abc"])
```

- **A.** ['a', 'b', 'c']
- **B.** [97, 98, 99]
- **C.** ['abc']
- **D.** ['a b c']

<details>
<summary>Show answer</summary>

['a', 'b', 'c']

It iterates through each character in the string 'abc'.
</details>

**Difficulty:** easy

### 4. What is the result of this list comprehension?

**ID:** `lc-mcq-004`

What is the result of this list comprehension?

```python
print([x for x in range(10) if x % 3 == 0])
```

- **A.** [3, 6, 9]
- **B.** [0, 3, 6, 9]
- **C.** [1, 4, 7]
- **D.** [0, 2, 4, 6, 8]

<details>
<summary>Show answer</summary>

[0, 3, 6, 9]

It includes numbers divisible by 3 from 0 to 9.
</details>

**Difficulty:** medium

### 5. What is the output of this nested list comprehension?

**ID:** `lc-mcq-005`

What is the output of this nested list comprehension?

```python
print([x*y for x in [1, 2] for y in [10, 100]])
```

- **A.** [10, 100, 20, 200]
- **B.** [10, 20, 100, 200]
- **C.** [1, 2, 10, 100]
- **D.** [1000, 2000]

<details>
<summary>Show answer</summary>

[10, 100, 20, 200]

It evaluates 1*10, 1*100, 2*10, 2*100 in that order.
</details>

**Difficulty:** hard

### 6. What does this comprehension return?

**ID:** `lc-mcq-006`

What does this comprehension return?

```python
print([x.upper() for x in ["a", "b", "c"]])
```

- **A.** ['A', 'B', 'C']
- **B.** ['a', 'b', 'c']
- **C.** ['a.upper()', 'b.upper()', 'c.upper()']
- **D.** [A, B, C]

<details>
<summary>Show answer</summary>

['A', 'B', 'C']

The upper() method is applied to each string.
</details>

**Difficulty:** easy

### 7. What will be the output?

**ID:** `lc-mcq-007`

What will be the output?

```python
print([i for i in range(5) if i not in [1, 3]])
```

- **A.** [0, 1, 2, 3, 4]
- **B.** [0, 2, 4]
- **C.** [1, 3]
- **D.** [2, 4]

<details>
<summary>Show answer</summary>

[0, 2, 4]

It excludes 1 and 3 from the list.
</details>

**Difficulty:** medium

### 8. How many elements will this produce?

**ID:** `lc-mcq-008`

How many elements will this produce?

```python
print([x**2 for x in range(4)])
```

- **A.** 4
- **B.** 3
- **C.** 5
- **D.** 0

<details>
<summary>Show answer</summary>

4

range(4) produces 0, 1, 2, 3 → four elements.
</details>

**Difficulty:** medium

### 9. What is the output?

**ID:** `lc-mcq-009`

What is the output?

```python
print([i for i in range(5) if i % 2])
```

- **A.** [0, 2, 4]
- **B.** [1, 3]
- **C.** [0, 1, 2, 3, 4]
- **D.** [2, 4]

<details>
<summary>Show answer</summary>

[1, 3]

i % 2 is true for odd numbers.
</details>

**Difficulty:** medium

### 10. What will be the result?

**ID:** `lc-mcq-010`

What will be the result?

```python
print([x+y for x in 'ab' for y in '12'])
```

- **A.** ['a1', 'a2', 'b1', 'b2']
- **B.** ['ab12']
- **C.** ['a', 'b', '1', '2']
- **D.** ['a12', 'b12']

<details>
<summary>Show answer</summary>

['a1', 'a2', 'b1', 'b2']

It produces all combinations of characters from both strings.
</details>

**Difficulty:** hard

### 11. Which of the following generates a list of squares of even numbers only?

**ID:** `lc-mcq-011`

Which of the following generates a list of squares of even numbers only?

```python
result = [x**2 for x in range(10) if x % 2 == 0]
print(result)
```

- **A.** [1, 3, 5, 7, 9]
- **B.** [0, 4, 16, 36, 64]
- **C.** [0, 2, 4, 6, 8]
- **D.** [2, 4, 6, 8]

<details>
<summary>Show answer</summary>

[0, 4, 16, 36, 64]

Even numbers from 0 to 9 are squared.
</details>

**Difficulty:** medium

### 12. What will this produce?

**ID:** `lc-mcq-012`

What will this produce?

```python
print([[i, j] for i in range(2) for j in range(2)])
```

- **A.** [[0, 0], [0, 1], [1, 0], [1, 1]]
- **B.** [[0, 0], [1, 1]]
- **C.** [[0, 1], [1, 2]]
- **D.** [[1, 0], [2, 1]]

<details>
<summary>Show answer</summary>

[[0, 0], [0, 1], [1, 0], [1, 1]]

It generates all pairs (i, j) from 0 and 1.
</details>

**Difficulty:** hard

### 13. Which statement is equivalent to list comprehension?

**ID:** `lc-mcq-013`

Which statement is equivalent to list comprehension?

```python
result = []
for x in range(3):
    result.append(x + 1)
```

- **A.** [x + 1 for x in range(3)]
- **B.** [x for x in range(3)]
- **C.** [x * 1 for x in range(3)]
- **D.** [x + 2 for x in range(3)]

<details>
<summary>Show answer</summary>

[x + 1 for x in range(3)]

The for loop appends x+1, which matches this comprehension.
</details>

**Difficulty:** easy

### 14. What is the result of this code?

**ID:** `lc-mcq-014`

What is the result of this code?

```python
print([x for x in range(5) if x])
```

- **A.** [0, 1, 2, 3, 4]
- **B.** [1, 2, 3, 4]
- **C.** [0]
- **D.** [5]

<details>
<summary>Show answer</summary>

[1, 2, 3, 4]

In Python, 0 is considered False in a boolean context.
</details>

**Difficulty:** medium

### 15. What does the following comprehension return?

**ID:** `lc-mcq-015`

What does the following comprehension return?

```python
print([i.lower() for i in "HELLO" if i not in "EO"])
```

- **A.** ['h', 'l', 'l']
- **B.** ['H', 'L', 'L']
- **C.** ['HELLO']
- **D.** ['e', 'o']

<details>
<summary>Show answer</summary>

['h', 'l', 'l']

It skips 'E' and 'O', and converts remaining to lowercase.
</details>

**Difficulty:** hard

## Related Articles

- [Python List Comprehension: Syntax, Examples & Real-World Uses](/python/list-comprehension)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
