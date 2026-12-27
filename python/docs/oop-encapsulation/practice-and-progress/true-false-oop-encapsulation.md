---
layout: page
title: "Encapsulation in Python – True or False Questions with Answers"
description: "Test your understanding of Object-Oriented Programming (OOP) in Python with these carefully crafted True or False questions on encapsulation. Great for beginners and intermediate learners to reinforce OOP concepts."
keywords: "Python encapsulation, OOP in Python, True or False questions, Python quiz, encapsulation practice, object-oriented programming, Python classes, Python properties, name mangling, getter setter Python, learn with yasir, yasirbhutta, python tutorials for beginners"
toc: toc/python.html
topic: "oop-encapsulation"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-encapsulation/
next: /python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation
---


## True False

### 1. In Python, encapsulation is achieved only by using private variables (names starting with `__`).

**ID:** `py-tf-011`

In Python, encapsulation is achieved only by using private variables (names starting with `__`).

<details>
<summary>Show answer</summary>

False

Encapsulation can also be achieved using protected variables (`_`) and getter/setter methods, not just strict private variables.
</details>

**Difficulty:** easy

### 2. A class attribute marked with a single underscore (e.g., `_variable`) is treated as private and cannot be accessed outside the class.

**ID:** `py-tf-012`

A class attribute marked with a single underscore (e.g., `_variable`) is treated as private and cannot be accessed outside the class.

<details>
<summary>Show answer</summary>

False

A single underscore is a convention for "protected" members, but Python does not enforce access restrictions—it’s still accessible.
</details>

**Difficulty:** easy

### 3. Name mangling (e.g., `__variable`) in Python makes an attribute completely inaccessible from outside the class.

**ID:** `py-tf-013`

Name mangling (e.g., `__variable`) in Python makes an attribute completely inaccessible from outside the class.

<details>
<summary>Show answer</summary>

False

Name mangling (`__var`) makes it harder to access, but it can still be accessed using `_ClassName__var`.
</details>

**Difficulty:** medium

### 4. Getter and setter methods are necessary in Python to enforce encapsulation.

**ID:** `py-tf-014`

Getter and setter methods are necessary in Python to enforce encapsulation.

<details>
<summary>Show answer</summary>

False

Python properties (`@property`) can be used to control access without explicit getter/setter methods.
</details>

**Difficulty:** medium

### 5. Encapsulation helps prevent accidental modification of internal class data.

**ID:** `py-tf-015`

Encapsulation helps prevent accidental modification of internal class data.

<details>
<summary>Show answer</summary>

True

Encapsulation restricts direct access to data, reducing unintended changes.
</details>

**Difficulty:** easy

### 6. In Python, all attributes are public by default unless explicitly marked private.

**ID:** `py-tf-016`

In Python, all attributes are public by default unless explicitly marked private.

<details>
<summary>Show answer</summary>

True

Python does not enforce strict private members; privacy is convention-based (`_` and `__`).
</details>

**Difficulty:** easy

### 7. A class that exposes all its attributes directly (without getters/setters) violates encapsulation.

**ID:** `py-tf-017`

A class that exposes all its attributes directly (without getters/setters) violates encapsulation.

<details>
<summary>Show answer</summary>

True

Encapsulation is about controlling access to data, and exposing all attributes breaks this principle.
</details>

**Difficulty:** medium

### 8. The `@property` decorator in Python helps maintain encapsulation by allowing controlled attribute access.

**ID:** `py-tf-018`

The `@property` decorator in Python helps maintain encapsulation by allowing controlled attribute access.

<details>
<summary>Show answer</summary>

True

`@property` lets you add logic when getting/setting attributes while keeping the interface clean.
</details>

**Difficulty:** medium

### 9. A subclass cannot access the private attributes (with `__`) of its parent class.

**ID:** `py-tf-019`

A subclass cannot access the private attributes (with `__`) of its parent class.

<details>
<summary>Show answer</summary>

True

Due to name mangling, a subclass cannot directly access `__var` from a parent, but it can via `_ParentClass__var`.
</details>

**Difficulty:** hard

### 10. Encapsulation is only useful for security purposes.

**ID:** `py-tf-020`

Encapsulation is only useful for security purposes.

<details>
<summary>Show answer</summary>

False

Encapsulation also improves maintainability, reduces bugs, and helps in modular design—not just security.
</details>

**Difficulty:** easy

## Related Articles

- [Python Encapsulation Exercises – Practice Object-Oriented Programming (OOP)](/python/oop-encapsulation/practice-and-progress/exercises-oop-encapsulation)
- [Python Encapsulation Fill-in-the-Blanks Quiz – Practice OOP Concepts](/python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation)
- [Fix & Find Mistakes in Python Encapsulation – OOP Debugging Practice](/python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
