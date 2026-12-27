---
layout: page
title: "Python Sets MCQs – Multiple Choice Questions for Practice and Learning"
description: "Test and improve your understanding of Python sets with these multiple choice questions. Practice set operations, membership, and manipulation with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners."
keywords: "Python sets MCQs, Python sets multiple choice questions, Python set practice, Python set operations, Python set quiz, Python programming MCQs, Python set membership, Python set manipulation, Python exercises, beginner Python sets"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "sets"
course: "python"
prev: "/python/sets/practice-and-progress/fill-blanks-sets"
next: "/python/sets/practice-and-progress/find-fix-mistakes-sets"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Sets
url: /python/sets/
---


## Mcqs

### 1. Which of the following is a correct way to create a set in Python?

**ID:** `sets-mcq-001`

Which of the following is a correct way to create a set in Python?

- **A.** myset = {}
- **B.** myset = []
- **C.** myset = set()
- **D.** myset = dict()

<details>
<summary>Show answer</summary>

myset = set()

Using set() creates an empty set. Using {} creates an empty dictionary.
</details>

**Difficulty:** easy

### 2. What is the output of the following code?

**ID:** `sets-mcq-002`

What is the output of the following code?

```python
myset = {1, 2, 2, 3}
print(len(myset))
```

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 1

<details>
<summary>Show answer</summary>

3

Sets store only unique elements, so duplicate 2 is ignored.
</details>

**Difficulty:** easy

### 3. Which method is used to add an item to a set?

**ID:** `sets-mcq-003`

Which method is used to add an item to a set?

- **A.** append()
- **B.** add()
- **C.** insert()
- **D.** extend()

<details>
<summary>Show answer</summary>

add()

The add() method adds a single element to a set.
</details>

**Difficulty:** easy

### 4. What will be the output?

**ID:** `sets-mcq-004`

What will be the output?

```python
a = {1, 2, 3}
a.add(2)
print(a)
```

- **A.** {1, 2, 3, 2}
- **B.** {1, 2, 3}
- **C.** {1, 3}
- **D.** {1, 2}

<details>
<summary>Show answer</summary>

{1, 2, 3}

Adding an existing element has no effect because sets contain only unique items.
</details>

**Difficulty:** easy

### 5. Which method removes an element from a set without raising an error if the element does not exist?

**ID:** `sets-mcq-005`

Which method removes an element from a set without raising an error if the element does not exist?

- **A.** remove()
- **B.** discard()
- **C.** pop()
- **D.** clear()

<details>
<summary>Show answer</summary>

discard()

The discard() method does not raise an error if the item is not present.
</details>

**Difficulty:** easy

### 6. Which of these is true about sets?

**ID:** `sets-mcq-006`

Which of these is true about sets?

- **A.** Sets are ordered collections
- **B.** Sets can contain duplicate elements
- **C.** Sets are mutable
- **D.** Sets can contain lists

<details>
<summary>Show answer</summary>

Sets are mutable

You can add and remove elements, but elements must be immutable.
</details>

**Difficulty:** easy

### 7. Which operator is used for set union?

**ID:** `sets-mcq-007`

Which operator is used for set union?

- **A.** +
- **B.** &
- **C.** |
- **D.** -

<details>
<summary>Show answer</summary>

|

The '|' operator returns the union of two sets.
</details>

**Difficulty:** easy

### 8. What is the output?

**ID:** `sets-mcq-008`

What is the output?

```python
a = {1, 2}
b = {2, 3}
print(a | b)
```

- **A.** {1, 2, 3}
- **B.** {2}
- **C.** {1, 3}
- **D.** {1, 2}

<details>
<summary>Show answer</summary>

{1, 2, 3}

Union combines elements from both sets, removing duplicates.
</details>

**Difficulty:** easy

### 9. Which method removes all items from a set?

**ID:** `sets-mcq-009`

Which method removes all items from a set?

- **A.** delete()
- **B.** remove()
- **C.** clear()
- **D.** discard()

<details>
<summary>Show answer</summary>

clear()

clear() empties the set completely.
</details>

**Difficulty:** easy

### 10. Which method can be used to get a copy of a set?

**ID:** `sets-mcq-010`

Which method can be used to get a copy of a set?

- **A.** copy()
- **B.** clone()
- **C.** duplicate()
- **D.** replicate()

<details>
<summary>Show answer</summary>

copy()

copy() returns a shallow copy of the set.
</details>

**Difficulty:** easy

### 11. Which set operation returns elements common to both sets?

**ID:** `sets-mcq-011`

Which set operation returns elements common to both sets?

- **A.** Union
- **B.** Difference
- **C.** Intersection
- **D.** Symmetric Difference

<details>
<summary>Show answer</summary>

Intersection

Intersection returns common elements.
</details>

**Difficulty:** easy

### 12. What is the output?

**ID:** `sets-mcq-012`

What is the output?

```python
a = {1, 2, 3}
b = {3, 4, 5}
print(a & b)
```

- **A.** {1, 2, 3, 4, 5}
- **B.** {3}
- **C.** {1, 2}
- **D.** {}

<details>
<summary>Show answer</summary>

{3}

The '&' operator returns the intersection of the sets.
</details>

**Difficulty:** easy

### 13. Which operation returns elements that are in either set but not both?

**ID:** `sets-mcq-013`

Which operation returns elements that are in either set but not both?

- **A.** Union
- **B.** Intersection
- **C.** Difference
- **D.** Symmetric Difference

<details>
<summary>Show answer</summary>

Symmetric Difference

Symmetric difference excludes common elements.
</details>

**Difficulty:** easy

### 14. What does the pop() method do on a set?

**ID:** `sets-mcq-014`

What does the pop() method do on a set?

- **A.** Removes and returns an arbitrary element
- **B.** Removes a specific element
- **C.** Removes all elements
- **D.** Adds an element

<details>
<summary>Show answer</summary>

Removes and returns an arbitrary element

Sets are unordered; pop() removes any item.
</details>

**Difficulty:** easy

### 15. What is the output?

**ID:** `sets-mcq-015`

What is the output?

```python
myset = {1, 2, 3}
myset.remove(4)
```

- **A.** Removes nothing
- **B.** Raises KeyError
- **C.** Removes 4
- **D.** Adds 4

<details>
<summary>Show answer</summary>

Raises KeyError

remove() raises an error if the element is not found.
</details>

**Difficulty:** easy

### 16. What is the result of set([1, 2, 2, 3])?

**ID:** `sets-mcq-016`

What is the result of set([1, 2, 2, 3])?

- **A.** [1, 2, 2, 3]
- **B.** {1, 2, 2, 3}
- **C.** {1, 2, 3}
- **D.** (1, 2, 3)

<details>
<summary>Show answer</summary>

{1, 2, 3}

The set() constructor removes duplicates.
</details>

**Difficulty:** easy

### 17. Which set method returns the difference of two sets?

**ID:** `sets-mcq-017`

Which set method returns the difference of two sets?

- **A.** intersection()
- **B.** difference()
- **C.** union()
- **D.** symmetric_difference()

<details>
<summary>Show answer</summary>

difference()

difference() returns elements only in the first set.
</details>

**Difficulty:** easy

### 18. What is the output?

**ID:** `sets-mcq-018`

What is the output?

```python
a = {1, 2, 3}
b = {2, 3, 4}
print(a - b)
```

- **A.** {1, 4}
- **B.** {2, 3}
- **C.** {1}
- **D.** {}

<details>
<summary>Show answer</summary>

{1}

Difference returns items in a but not in b.
</details>

**Difficulty:** easy

### 19. What is the data type of { } in Python?

**ID:** `sets-mcq-019`

What is the data type of { } in Python?

- **A.** Set
- **B.** List
- **C.** Tuple
- **D.** Dictionary

<details>
<summary>Show answer</summary>

Dictionary

Empty {} is a dictionary. Use set() for an empty set.
</details>

**Difficulty:** easy

### 20. Which is a valid way to check if an item exists in a set?

**ID:** `sets-mcq-020`

Which is a valid way to check if an item exists in a set?

```python
fruits = {"apple", "banana"}
print("apple" ____ fruits)
```

- **A.** has
- **B.** in
- **C.** exists
- **D.** inside

<details>
<summary>Show answer</summary>

in

Use 'in' to check membership in sets.
</details>

**Difficulty:** easy

### 21. What is the output of the following code snippet?

**ID:** `sets-mcq-001`

What is the output of the following code snippet?

```python
fruits = {"apple", "banana", "cherry"}
fruits.add("apple")
print(len(fruits))
```

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

<details>
<summary>Show answer</summary>

3

Sets only store unique elements, so adding 'apple' again doesn't change the set size.
</details>

**Difficulty:** easy

### 22. Which operation will return the elements present in both sets?

**ID:** `sets-mcq-002`

Which operation will return the elements present in both sets?

```python
set1 = {1, 2, 3}
set2 = {2, 3, 4}
```

- **A.** set1 - set2
- **B.** set1 | set2
- **C.** set1 & set2
- **D.** set1 ^ set2

<details>
<summary>Show answer</summary>

set1 & set2

The & operator performs intersection, returning elements common to both sets.
</details>

**Difficulty:** medium

### 23. What does the symmetric_difference() method return?

**ID:** `sets-mcq-006`

What does the symmetric_difference() method return?

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
```

- **A.** Elements in either set but not in both
- **B.** Elements common to both sets
- **C.** Elements only in the first set
- **D.** All elements from both sets

<details>
<summary>Show answer</summary>

Elements in either set but not in both

symmetric_difference() returns elements that are in exactly one of the sets.
</details>

**Difficulty:** medium

### 24. What is the output of this set comprehension?

**ID:** `sets-mcq-007`

What is the output of this set comprehension?

```python
word = "mississippi"
letters = {x for x in word if word.count(x) > 2}
print(letters)
```

- **A.** {'m', 'i', 's', 's', 'i', 'p', 'p', 'i'}
- **B.** {'i', 's', 'p'}
- **C.** {'i', 's'}
- **D.** {'p'}

<details>
<summary>Show answer</summary>

{'i', 's'}

The comprehension creates a set of unique letters appearing more than twice in the word.
</details>

**Difficulty:** hard

## Related Articles

- [Python Sets Exercises – Practice Problems and Solutions for Beginners](/python/sets/practice-and-progress/exercises-sets)
- [Python Sets Fill in the Blanks – Interactive Exercises for Beginners](/python/sets/practice-and-progress/fill-blanks-sets)
- [Python Sets Debugging – Find and Fix Mistakes Exercises for Beginners](/python/sets/practice-and-progress/find-fix-mistakes-sets)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
