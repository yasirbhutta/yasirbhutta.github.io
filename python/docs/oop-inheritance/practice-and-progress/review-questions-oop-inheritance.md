---
layout: page
title: "Review Questions on Python OOP Inheritance – Test Your Understanding"
description: "Reinforce your Python OOP inheritance knowledge with review questions designed to test your grasp of single, multiple, and multilevel inheritance. Ideal for students and beginners."
keywords: "Python OOP review questions, Python inheritance quiz, object-oriented programming questions, Python class inheritance test, OOP MCQs Python, Python inheritance assessment, beginner Python OOP questions, review Python OOP concepts"
toc: toc/python.html
topic: "oop-inheritance"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance
next: /python/oop-inheritance/practice-and-progress/mcqs-oop-inheritance
---


## Review Questions

### 1. What is inheritance in Python?

**ID:** `py-rq-001`

What is inheritance in Python?

<details>
<summary>Show answer</summary>

Inheritance in Python allows a class (child class) to inherit attributes and methods from another class (parent class), promoting code reusability and creating a hierarchical relationship between classes.
</details>

**Related resources**

- [Learn about Inheritance in Python](/python/oop-inheritance#inheritance)

### 2. How does Python handle method resolution order (MRO) in the case of multiple inheritance?

**ID:** `py-rq-002`

How does Python handle method resolution order (MRO) in the case of multiple inheritance?

<details>
<summary>Show answer</summary>

Python uses the C3 Linearization algorithm to determine the method resolution order (MRO) when multiple inheritance is involved. This ensures that methods are called in a consistent order, from left to right in the class hierarchy.
</details>

**Related resources**

- [Learn about MRO in Python](/python/oop-inheritance#mro)

### 3. What happens if a subclass does not override a method from the parent class?

**ID:** `py-rq-003`

What happens if a subclass does not override a method from the parent class?

<details>
<summary>Show answer</summary>

If a subclass does not override a method, the child class inherits the method from the parent class and can use it as-is without any modification.
</details>

**Related resources**

- [Learn about Method Inheritance in Python](/python/oop-inheritance#method-inheritance)

### 4. Why would you use the super() function in a subclass constructor?

**ID:** `py-rq-004`

Why would you use the super() function in a subclass constructor?

<details>
<summary>Show answer</summary>

The super() function is used in a subclass constructor to call the parent class's constructor (__init__), ensuring that the parent class’s attributes are initialized properly in the child class.
</details>

**Related resources**

- [Learn about super() function in Python](/python/oop-inheritance#super-function)

### 5. Can a child class in Python access private attributes of the parent class?

**ID:** `py-rq-005`

Can a child class in Python access private attributes of the parent class?

<details>
<summary>Show answer</summary>

No, private attributes in Python (those prefixed with __) are name-mangled and are not directly accessible in the child class or outside the parent class.
</details>

**Related resources**

- [Learn about Private Attributes in Python](/python/oop-inheritance#private-attributes)

### 6. What is the difference between method overriding and method overloading in Python?

**ID:** `py-rq-006`

What is the difference between method overriding and method overloading in Python?

<details>
<summary>Show answer</summary>

Method overriding occurs when a subclass provides a specific implementation of a method that is already defined in the parent class. Python does not support method overloading in the traditional sense, but method overloading can be simulated using default or variable-length arguments.
</details>

**Related resources**

- [Learn about Method Overriding in Python](/python/oop-inheritance#method-overriding)

### 7. In the case of a class hierarchy, which of the following will be true about the child class's constructor (__init__ method)?

**ID:** `py-rq-007`

In the case of a class hierarchy, which of the following will be true about the child class's constructor (__init__ method)?

<details>
<summary>Show answer</summary>

The parent class's constructor is not automatically called unless explicitly invoked using super(). If the child class defines its own constructor, it can call super().__init__() to invoke the parent class’s constructor and initialize the inherited attributes.
</details>

**Related resources**

- [Learn about Constructor Inheritance in Python](/python/oop-inheritance#constructor-inheritance)

## Related Articles

- [Python OOP Inheritance Coding Exercises for Beginners](/python/oop-inheritance/practice-and-progress/exercises-oop-inheritance)
- [Fill in the Blanks – Python Inheritance Practice Questions](/python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance)
- [Find and Fix Mistakes – Python Inheritance Practice Questions.](/python/oop-inheritance/practice-and-progress/find-fix-mistakes-oop-inheritance)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
