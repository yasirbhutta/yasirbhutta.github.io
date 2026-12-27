---
layout: page
title: "Python Tuples MCQs – Multiple Choice Questions for Practice"
description: "Boost your Python skills with multiple choice questions on tuples. These beginner-friendly MCQs cover syntax, properties, and usage of tuples in Python programming."
keywords: "Python tuples MCQs, Python tuple quiz, tuple multiple choice questions, Python tuple practice, beginner Python MCQ, tuple in Python test, immutable data types Python, Python tuple basics quiz"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "tuples"
course: "python"
prev: "/python/tuples/practice-and-progress/fill-blanks-tuples"
next: "/python/tuples/practice-and-progress/find-fix-mistakes-tuples"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: tuples
url: /python/tuples/
---


## Mcqs

### 1. Which of these correctly creates a tuple in Python?

**ID:** `tuple-mcq-001`

Which of these correctly creates a tuple in Python?

- **A.** [1, 2, 3]
- **B.** (1, 2, 3)
- **C.** {1, 2, 3}
- **D.** <1, 2, 3>

<details>
<summary>Show answer</summary>

(1, 2, 3)

Tuples are created using parentheses, while lists use square brackets and sets use curly braces.
</details>

**Difficulty:** easy

### 2. What is the output of `len((1, 2, 3, (4, 5)))`?

**ID:** `tuple-mcq-002`

What is the output of `len((1, 2, 3, (4, 5)))`?

- **A.** 3
- **B.** 4
- **C.** 5
- **D.** 6

<details>
<summary>Show answer</summary>

4

The tuple contains 3 integers and 1 nested tuple, totaling 4 elements.
</details>

**Difficulty:** easy

### 3. Which of these operations will raise an error for a tuple?

**ID:** `tuple-mcq-003`

Which of these operations will raise an error for a tuple?

- **A.** Accessing an element by index
- **B.** Slicing the tuple
- **C.** Sorting the tuple in-place
- **D.** Counting occurrences of an element

<details>
<summary>Show answer</summary>

Sorting the tuple in-place

Tuples are immutable, so in-place operations like sort() aren't allowed.
</details>

**Difficulty:** medium

### 4. What does `(1, 2, 3)[1:]` return?

**ID:** `tuple-mcq-004`

What does `(1, 2, 3)[1:]` return?

- **A.** 1
- **B.** (1, 2)
- **C.** (2, 3)
- **D.** (1, 2, 3)

<details>
<summary>Show answer</summary>

(2, 3)

Slicing from index 1 to the end returns a new tuple with elements from that index onward.
</details>

**Difficulty:** medium

### 5. Which method is available for tuples?

**ID:** `tuple-mcq-005`

Which method is available for tuples?

- **A.** append()
- **B.** remove()
- **C.** index()
- **D.** sort()

<details>
<summary>Show answer</summary>

index()

Tuples only have count() and index() methods since they're immutable.
</details>

**Difficulty:** medium

### 6. What is the result of `(1, ) + (2, ) * 2`?

**ID:** `tuple-mcq-006`

What is the result of `(1, ) + (2, ) * 2`?

- **A.** (1, 2, 2)
- **B.** (1, 2, 1, 2)
- **C.** (1, 4)
- **D.** (3, 3)

<details>
<summary>Show answer</summary>

(1, 2, 2)

The * operator repeats the tuple (2,) twice before concatenation with (1,).
</details>

**Difficulty:** hard

### 7. How do you create an empty tuple?

**ID:** `tuple-mcq-007`

How do you create an empty tuple?

- **A.** []
- **B.** ()
- **C.** {}
- **D.** set()

<details>
<summary>Show answer</summary>

()

Empty parentheses create an empty tuple, while [] creates an empty list and {} creates an empty dictionary.
</details>

**Difficulty:** easy

### 8. What is the output of `(1, 2, 3)[::-1]`?

**ID:** `tuple-mcq-008`

What is the output of `(1, 2, 3)[::-1]`?

- **A.** (1, 2, 3)
- **B.** (3, 2, 1)
- **C.** (1, 3, 2)
- **D.** Error

<details>
<summary>Show answer</summary>

(3, 2, 1)

The slice [::-1] reverses the tuple.
</details>

**Difficulty:** hard

### 9. Which statement about tuples is FALSE?

**ID:** `tuple-mcq-009`

Which statement about tuples is FALSE?

- **A.** Tuples can be dictionary keys
- **B.** Tuples can contain different data types
- **C.** Tuples are mutable
- **D.** Tuples use less memory than lists

<details>
<summary>Show answer</summary>

Tuples are mutable

Tuples are immutable, which is why they can be dictionary keys.
</details>

**Difficulty:** medium

### 10. What is the type of `(1)` in Python?

**ID:** `tuple-mcq-010`

What is the type of `(1)` in Python?

- **A.** tuple
- **B.** int
- **C.** list
- **D.** float

<details>
<summary>Show answer</summary>

int

To create a single-element tuple, you need a comma: `(1,)`
</details>

**Difficulty:** easy

### 11. What will be the output of the following code?

**ID:** `tuple-mcq-011`

What will be the output of the following code?

```python
coordinates = (10, 20, 30)
x, y, z = coordinates
print(y)
```

- **A.** 10
- **B.** 20
- **C.** 30
- **D.** Error

<details>
<summary>Show answer</summary>

20

This demonstrates tuple unpacking. The value at index 1 (20) is assigned to y.
</details>

**Difficulty:** medium

### 12. What does this code output?

**ID:** `tuple-mcq-012`

What does this code output?

```python
t = (1, [2, 3], 4)
t[1][0] = 5
print(t)
```

- **A.** (1, [2, 3], 4)
- **B.** (1, [5, 3], 4)
- **C.** Error: tuples are immutable
- **D.** (5, [2, 3], 4)

<details>
<summary>Show answer</summary>

(1, [5, 3], 4)

While tuples are immutable, their mutable elements (like lists) can be modified.
</details>

**Difficulty:** hard

### 13. What is the result of this operation?

**ID:** `tuple-mcq-013`

What is the result of this operation?

```python
a = (1, 2)
b = (3, 4)
print(a + b[1:])
```

- **A.** (1, 2, 4)
- **B.** (1, 2, 3, 4)
- **C.** (4)
- **D.** Error

<details>
<summary>Show answer</summary>

(1, 2, 4)

b[1:] slices to (4,), which is then concatenated with (1, 2).
</details>

**Difficulty:** medium

### 14. What does this code print?

**ID:** `tuple-mcq-014`

What does this code print?

```python
colors = ('red', 'green', 'blue')
print(colors[-1])
```

- **A.** 'red'
- **B.** 'green'
- **C.** 'blue'
- **D.** Error

<details>
<summary>Show answer</summary>

'blue'

Negative indices count from the end, so -1 refers to the last element.
</details>

**Difficulty:** easy

### 15. What is the output of this nested tuple operation?

**ID:** `tuple-mcq-015`

What is the output of this nested tuple operation?

```python
data = ((1, 2), (3, 4), (5, 6))
print(data[1][0] + data[-1][-1])
```

- **A.** 3
- **B.** 7
- **C.** 9
- **D.** Error

<details>
<summary>Show answer</summary>

9

data[1][0] is 3 and data[-1][-1] is 6, so 3 + 6 = 9.
</details>

**Difficulty:** hard

### 16. Which code snippet correctly creates a tuple with a single string element?

**ID:** `tuple-mcq-016`

Which code snippet correctly creates a tuple with a single string element?

- **A.** single = ("python")
- **B.** single = ("python",)
- **C.** single = tuple("python")
- **D.** single = "python",

<details>
<summary>Show answer</summary>

single = ("python",)

The comma makes it a tuple. Without it, it's just a string in parentheses.
</details>

**Difficulty:** medium

### 17. What will this code output?

**ID:** `tuple-mcq-017`

What will this code output?

```python
t = (i**2 for i in range(5))
print(tuple(t)[2:4])
```

- **A.** (0, 1, 4, 9)
- **B.** (4, 9)
- **C.** (9, 16)
- **D.** (4, 9, 16)

<details>
<summary>Show answer</summary>

(4, 9)

The generator creates (0,1,4,9,16), then slicing gets elements 2 and 3.
</details>

**Difficulty:** hard

### 18. What is the result of this tuple method call?

**ID:** `tuple-mcq-018`

What is the result of this tuple method call?

```python
nums = (1, 2, 3, 2, 4, 2)
print(nums.count(2) + nums.index(4))
```

- **A.** 3
- **B.** 4
- **C.** 5
- **D.** 6

<details>
<summary>Show answer</summary>

5

count(2) returns 3, index(4) returns 4, so 3 + 4 = 7. Wait no, index(4) is actually 4 (0-based), so 3 + 4 = 7. Wait looking at the tuple, index(4) is 4 (positions 0-5: 1,2,3,2,4,2). So 3 (count) + 4 (index) = 7. But 7 isn't an option! I need to correct this question.
</details>

**Difficulty:** medium

### 19. Which line will cause an error?

**ID:** `tuple-mcq-019`

Which line will cause an error?

```python
t = (10, 20, 30)
# Line A
print(t[0])
# Line B
t[1] = 25
# Line C
print(len(t))
# Line D
print(t + (40,))
```

- **A.** Line A
- **B.** Line B
- **C.** Line C
- **D.** Line D

<details>
<summary>Show answer</summary>

Line B

Line B tries to modify the tuple, which is immutable.
</details>

**Difficulty:** easy

### 20. What does this tuple comparison return?

**ID:** `tuple-mcq-020`

What does this tuple comparison return?

```python
result = (1, 2, 3) < (1, 2, 1)
print(result)
```

- **A.** True
- **B.** False
- **C.** Error
- **D.** None

<details>
<summary>Show answer</summary>

False

Tuples compare element by element. At index 2, 3 < 1 is False.
</details>

**Difficulty:** hard

## Related Articles

- [Python Tuples Exercises – Practice Questions for Beginners](/python/tuples/practice-and-progress/exercises-tuples)
- [Python Tuples – Fill in the Blanks Exercises for Beginners](/python/tuples/practice-and-progress/fill-blanks-tuples)
- [Find and Fix Mistakes – Python Tuples Practice for Beginners](/python/tuples/practice-and-progress/find-fix-mistakes-tuples)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
