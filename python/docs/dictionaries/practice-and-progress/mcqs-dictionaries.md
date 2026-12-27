---
layout: page
title: "Python Dictionaries MCQs – Multiple Choice Questions for Practice and Learning"
description: "Test and improve your understanding of Python dictionaries with these multiple choice questions. Practice key concepts like key-value pairs, dictionary methods, and data manipulation with beginner-friendly MCQs and detailed answers. Ideal for students and Python learners."
keywords: "Python dictionaries MCQs, Python dictionary multiple choice questions, Python dictionary quiz, Python dictionary methods, Python key-value pairs, Python programming MCQs, Python dictionary exercises, beginner Python dictionaries, Python coding practice,"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "dictionaries"
course: "python"
prev: "/python/dictionaries/practice-and-progress/fill-blanks-dictionaries"
next: "/python/dictionaries/practice-and-progress/find-fix-mistakes-dictionaries"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: Dictionaries
url: /python/dictionaries/
---


## Mcqs

### 1. Which of the following correctly creates an empty dictionary in Python?

**ID:** `dict-mcq-001`

Which of the following correctly creates an empty dictionary in Python?

- **A.** my_dict = []
- **B.** my_dict = {}
- **C.** my_dict = set()
- **D.** my_dict = dict[]

<details>
<summary>Show answer</summary>

my_dict = {}

Using {} or dict() creates an empty dictionary. [] creates an empty list.
</details>

**Difficulty:** easy

### 2. Which method would you use to get all keys from a dictionary?

**ID:** `dict-mcq-002`

Which method would you use to get all keys from a dictionary?

- **A.** get()
- **B.** keys()
- **C.** values()
- **D.** items()

<details>
<summary>Show answer</summary>

keys()

The keys() method returns a view of all dictionary keys.
</details>

**Difficulty:** easy

### 3. What will `my_dict.get('key')` return if 'key' does not exist in the dictionary?

**ID:** `dict-mcq-003`

What will `my_dict.get('key')` return if 'key' does not exist in the dictionary?

```python
my_dict = {'a': 1, 'b': 2}
print(my_dict.get('c'))
```

- **A.** 0
- **B.** KeyError
- **C.** None
- **D.** 'c'

<details>
<summary>Show answer</summary>

None

The get() method returns None if the key is not found, instead of raising KeyError.
</details>

**Difficulty:** easy

### 4. Which of these types can NOT be used as a dictionary key?

**ID:** `dict-mcq-004`

Which of these types can NOT be used as a dictionary key?

- **A.** int
- **B.** str
- **C.** tuple
- **D.** list

<details>
<summary>Show answer</summary>

list

Dictionary keys must be immutable and hashable; lists are mutable and unhashable.
</details>

**Difficulty:** easy

### 5. How do you remove a key-value pair from a dictionary by key?

**ID:** `dict-mcq-005`

How do you remove a key-value pair from a dictionary by key?

- **A.** remove()
- **B.** pop()
- **C.** discard()
- **D.** delete()

<details>
<summary>Show answer</summary>

pop()

The pop() method removes the specified key and returns its value.
</details>

**Difficulty:** easy

### 6. Which statement checks if the key 'age' exists in a dictionary called my_dict?

**ID:** `dict-mcq-006`

Which statement checks if the key 'age' exists in a dictionary called my_dict?

- **A.** 'age' in my_dict
- **B.** my_dict.has('age')
- **C.** 'age' exists my_dict
- **D.** 'age' == my_dict

<details>
<summary>Show answer</summary>

'age' in my_dict

Use the 'in' operator to check if a key exists in a dictionary.
</details>

**Difficulty:** easy

### 7. What does the `items()` method return?

**ID:** `dict-mcq-007`

What does the `items()` method return?

- **A.** A list of keys
- **B.** A list of values
- **C.** A view object of key-value pairs
- **D.** The length of the dictionary

<details>
<summary>Show answer</summary>

A view object of key-value pairs

items() returns a view object of (key, value) pairs.
</details>

**Difficulty:** easy

### 8. Which of the following is a correct way to create a set in Python?

**ID:** `sets-mcq-001`

Which of the following is a correct way to create a set in Python?

```python

```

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

### 9. What is the output of the following code?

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

### 10. Which method is used to add an item to a set?

**ID:** `sets-mcq-003`

Which method is used to add an item to a set?

```python

```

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

### 11. What will be the output?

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

### 12. Which method removes an element from a set without raising an error if the element does not exist?

**ID:** `sets-mcq-005`

Which method removes an element from a set without raising an error if the element does not exist?

```python

```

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

### 13. Which of these is true about sets?

**ID:** `sets-mcq-006`

Which of these is true about sets?

```python

```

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

### 14. Which operator is used for set union?

**ID:** `sets-mcq-007`

Which operator is used for set union?

```python

```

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

### 15. What is the output?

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

### 16. Which method removes all items from a set?

**ID:** `sets-mcq-009`

Which method removes all items from a set?

```python

```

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

### 17. Which method can be used to get a copy of a set?

**ID:** `sets-mcq-010`

Which method can be used to get a copy of a set?

```python

```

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

### 18. Which set operation returns elements common to both sets?

**ID:** `sets-mcq-011`

Which set operation returns elements common to both sets?

```python

```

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

### 19. What is the output?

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

### 20. Which operation returns elements that are in either set but not both?

**ID:** `sets-mcq-013`

Which operation returns elements that are in either set but not both?

```python

```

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

### 21. What does the pop() method do on a set?

**ID:** `sets-mcq-014`

What does the pop() method do on a set?

```python

```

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

### 22. What is the output?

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

### 23. What is the result of set([1, 2, 2, 3])?

**ID:** `sets-mcq-016`

What is the result of set([1, 2, 2, 3])?

```python

```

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

### 24. Which set method returns the difference of two sets?

**ID:** `sets-mcq-017`

Which set method returns the difference of two sets?

```python

```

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

### 25. What is the output?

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

### 26. What is the data type of { } in Python?

**ID:** `sets-mcq-019`

What is the data type of { } in Python?

```python

```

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

### 27. Which is a valid way to check if an item exists in a set?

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

## Related Articles

- [Python Dictionaries Exercises – Practice Problems and Solutions for Beginners](/python/dictionaries/practice-and-progress/exercises-dictionaries)
- [Python Dictionaries Fill in the Blanks – Interactive Exercises for Beginners](/python/dictionaries/practice-and-progress/fill-blanks-dictionaries)
- [Python Dictionaries Debugging – Find and Fix Mistakes Exercises for Beginners](/python/dictionaries/practice-and-progress/find-fix-mistakes-dictionaries)

## References

[1] Python Software Foundation, “Data Structures,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/datastructures.html>.
