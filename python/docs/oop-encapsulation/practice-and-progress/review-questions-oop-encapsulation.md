---
layout: page
title: "Review Questions on Python Encapsulation – Test Your OOP Understanding"
description: "Reinforce your understanding of encapsulation in Python with these structured review questions. Ideal for students and self-learners to assess their grasp of object-oriented concepts like access control, private variables, and class design."
keywords: "python encapsulation, review questions python, oop review questions, python encapsulation quiz, python oop practice, object-oriented programming, python private attributes, python access modifiers, python classes, python exam preparation, yasirbhutta"
toc: toc/python.html
topic: "oop-encapsulation"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-encapsulation/practice-and-progress/mini-projects-oop-encapsulation
next: /python/oop-abstraction/
---


## Review Questions

### 1. What is the main purpose of encapsulation in Python?

**ID:** `py-encap-001`

What is the main purpose of encapsulation in Python?

<details>
<summary>Show answer</summary>

To protect an object's internal state from direct external access and modification.
</details>

**Related resources**

- [Python Encapsulation](https://www.geeksforgeeks.org/encapsulation-in-python/)

### 2. What does a single underscore prefix (e.g., `_variable`) indicate in Python?

**ID:** `py-encap-002`

What does a single underscore prefix (e.g., `_variable`) indicate in Python?

<details>
<summary>Show answer</summary>

It indicates a protected variable that should only be accessed within the class or its subclasses (convention only).
</details>

**Related resources**

- [Python Naming Conventions](https://peps.python.org/pep-0008/#method-names-and-instance-variables)

### 3. What is name mangling in Python?

**ID:** `py-encap-003`

What is name mangling in Python?

<details>
<summary>Show answer</summary>

When Python changes a variable name (e.g., `__var` becomes `_ClassName__var`) to make it harder to access outside its class.
</details>

**Related resources**

- [Python Name Mangling](https://www.tutorialsteacher.com/python/name-mangling-in-python)

### 4. What is the purpose of getter and setter methods?

**ID:** `py-encap-004`

What is the purpose of getter and setter methods?

<details>
<summary>Show answer</summary>

To control access to private attributes and add validation logic when getting/setting values.
</details>

**Related resources**

- [Python Getters and Setters](https://www.programiz.com/python-programming/property)

### 5. What does the `@property` decorator do?

**ID:** `py-encap-005`

What does the `@property` decorator do?

<details>
<summary>Show answer</summary>

It allows you to define methods that can be accessed like attributes while maintaining control over the access.
</details>

**Related resources**

- [Python @property](https://realpython.com/python-property/)

### 6. How do you make a read-only property in Python?

**ID:** `py-encap-006`

How do you make a read-only property in Python?

<details>
<summary>Show answer</summary>

By using the `@property` decorator without defining a setter method.
</details>

**Related resources**

- [Python Read-Only Properties](https://www.pythontutorial.net/python-oop)

## Related Articles

- [Python Encapsulation Exercises – Practice Object-Oriented Programming (OOP)](/python/oop-encapsulation/practice-and-progress/exercises-oop-encapsulation)
- [Python Encapsulation Fill-in-the-Blanks Quiz – Practice OOP Concepts](/python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation)
- [Fix & Find Mistakes in Python Encapsulation – OOP Debugging Practice](/python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
