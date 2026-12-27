---
layout: page
title: "Multiple Choice Questions (MCQs) on Inheritance in Python – OOP Practice"
description: "Boost your Python skills with these MCQs on Object-Oriented Programming and Inheritance. Ideal for beginners, students, and job seekers to test and strengthen their understanding of Python OOP concepts."
keywords: "Python inheritance MCQs, OOP MCQ Python, multiple choice questions Python inheritance, Python class and object quiz, object oriented programming Python MCQs, Python OOP practice test, Python inheritance quiz questions, Python interview questions OOP, Python MCQ with answers, inheritance concepts in Python"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: "oop-inheritance"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-inheritance/practice-and-progress/true-false-oop-inheritance
next: /python/oop-inheritance/practice-and-progress/find-fix-mistakes-oop-inheritance
---


## Mcqs

### 1. What is the output of the following code?

**ID:** `inh001`

What is the output of the following code?

```python
class Animal:
    def speak(self):
        print("Animal speaks")

class Dog(Animal):
    pass

d = Dog()
d.speak()
```

- **A.** Animal speaks
- **B.** Dog speaks
- **C.** Error: **speak()** not defined
- **D.** Nothing

<details>
<summary>Show answer</summary>

Animal speaks

Dog inherits the `speak()` method from Animal.
</details>

**Difficulty:** easy

### 2. What is the output of the following Python code?

**ID:** `py-inh-002`

What is the output of the following Python code?

```python
class Parent:
    def greet(self):
        print("Hello from Parent")

class Child(Parent):
    def greet(self):
        print("Hello from Child")
        Parent.greet(self)
        super().greet()

obj = Child()
obj.greet()
```

- **A.** Hello from Child
Hello from Parent
Hello from Parent
- **B.** Hello from Parent
Hello from Child
Hello from Parent
- **C.** Hello from Child
Hello from Child
Hello from Parent
- **D.** Hello from Parent
Hello from Parent
Hello from Child

<details>
<summary>Show answer</summary>

Hello from Child
Hello from Parent
Hello from Parent

The `Child.greet()` method prints "Hello from Child", then explicitly calls `Parent.greet(self)` and `super().greet()`, both of which call the `Parent` class's `greet()` method, resulting in "Hello from Parent" printed twice.
</details>

**Difficulty:** medium

### 3. What is the main purpose of inheritance in Python?

**ID:** `py-inh-001`

What is the main purpose of inheritance in Python?

- **A.** To create multiple objects of a class
- **B.** To reuse code and extend functionality
- **C.** To define private methods in a class
- **D.** To create a new programming paradigm

<details>
<summary>Show answer</summary>

To reuse code and extend functionality

Inheritance allows code reuse and method overriding in child classes.
</details>

**Difficulty:** easy

### 4. Which of the following is the correct syntax for inheritance in Python?

**ID:** `py002`

Which of the following is the correct syntax for inheritance in Python?

- **A.** class Child inherits Parent:
- **B.** class Child(Parent):
- **C.** class Parent -> Child:
- **D.** class Parent(Child):

<details>
<summary>Show answer</summary>

class Child(Parent):

In Python, a child class is defined using the syntax `class Child(Parent):`, where `Child` inherits from `Parent`.
</details>

**Difficulty:** easy

### 5. What is the output of the following code?

**ID:** `inh002`

What is the output of the following code?

```python
class Parent:
    def __init__(self):
        print("Parent constructor")

class Child(Parent):
    def __init__(self):
        print("Child constructor")

c = Child()
```

- **A.** Parent constructor
- **B.** Child constructor
- **C.** Parent constructor Child constructor
- **D.** Error

<details>
<summary>Show answer</summary>

Child constructor

The `Child` constructor overrides the `Parent` constructor.
</details>

**Difficulty:** easy

### 6. What is the output of the following code?

**ID:** `inh003`

What is the output of the following code?

```python
class Parent:
    def show(self):
        print("Parent")

class Child(Parent):
    def show(self):
        print("Child")

obj = Child()
obj.show()
```

- **A.** Parent
- **B.** Child
- **C.** Parent Child
- **D.** Error

<details>
<summary>Show answer</summary>

Child
</details>

**Difficulty:** medium

### 7. What is the primary purpose of inheritance in Python?

**ID:** `py-inh-001`

What is the primary purpose of inheritance in Python?

- **A.** To improve memory efficiency
- **B.** To hide implementation details
- **C.** To enable code reusability
- **D.** To reduce program complexity

<details>
<summary>Show answer</summary>

To enable code reusability

Inheritance helps avoid code duplication by allowing child classes to reuse methods and properties of parent classes.
</details>

**Difficulty:** easy

### 8. Which syntax correctly defines a class `Child` inheriting from `Parent`?

**ID:** `py-inh-002`

Which syntax correctly defines a class `Child` inheriting from `Parent`?

- **A.** {"class Child extends Parent"=>nil}
- **B.** {"class Child(Parent)"=>nil}
- **C.** {"class Child inherits Parent"=>nil}
- **D.** {"class Child"=>"Parent"}

<details>
<summary>Show answer</summary>

class Child(Parent):

In Python, inheritance is denoted by placing the parent class name in parentheses after the child class name.
</details>

**Difficulty:** easy

### 9. What is the output of the following code?

**ID:** `py-inh-003`

What is the output of the following code?

```python
class Parent:
    def greet(self):
        print("Hello from Parent!")

class Child(Parent):
    def greet(self):
        print("Hello from Child!")

obj = Child()
obj.greet()
```

- **A.** Hello from Parent!
- **B.** Hello from Child!
- **C.** Error
- **D.** No output

<details>
<summary>Show answer</summary>

Hello from Child!

The `greet` method is overridden in the `Child` class, so that version is called.
</details>

**Difficulty:** medium

### 10. What does the `super()` function do?

**ID:** `py-inh-004`

What does the `super()` function do?

- **A.** Returns the base class instance
- **B.** Calls a method from a sibling class
- **C.** Calls a method from the parent class
- **D.** Creates a new subclass

<details>
<summary>Show answer</summary>

Calls a method from the parent class

`super()` is used to call methods from the parent class, especially in method overrides
</details>

**Difficulty:** medium

### 11. Which type of inheritance is NOT supported in Python?

**ID:** `py-inh-005`

Which type of inheritance is NOT supported in Python?

- **A.** Single
- **B.** Multiple
- **C.** Cascading
- **D.** Multilevel

<details>
<summary>Show answer</summary>

Cascading

Python supports single, multiple, and multilevel inheritance, but "cascading" is not a recognized inheritance type.
</details>

**Difficulty:** hard

### 12. In multiple inheritance, the method resolution order (MRO) follows:

**ID:** `py-inh-006`

In multiple inheritance, the method resolution order (MRO) follows:

- **A.** Depth-first search
- **B.** Breadth-first search
- **C.** C3 linearization
- **D.** Random order

<details>
<summary>Show answer</summary>

C3 linearization

Python uses C3 linearization to determine the order in which classes are searched when executing a method.
</details>

**Difficulty:** medium

### 13. How do you explicitly call a parent class method from a child class?

**ID:** `py-inh-007`

How do you explicitly call a parent class method from a child class?

- **A.** Parent.method(self)
- **B.** self.parent_method()
- **C.** super().method()
- **D.** Both A and C

<details>
<summary>Show answer</summary>

Both A and C

You can call a parent method using either `Parent.method(self)` or `super().method()`.
</details>

**Difficulty:** hard

### 14. Which statement about private members (e.g., `__var`) in inheritance is true?

**ID:** `py-inh-008`

Which statement about private members (e.g., `__var`) in inheritance is true?

- **A.** They are directly accessible in subclasses
- **B.** They are inaccessible due to name mangling
- **C.** They can be accessed using `super()`
- **D.** They are inherited without name mangling

<details>
<summary>Show answer</summary>

They are inaccessible due to name mangling

Private members with double underscores are name-mangled and not directly accessible from subclasses.
</details>

**Difficulty:** hard

### 15. What does `isinstance(child_obj, Parent)` return?

**ID:** `py-inh-009`

What does `isinstance(child_obj, Parent)` return?

- **A.** true
- **B.** false
- **C.** TypeError
- **D.** None

<details>
<summary>Show answer</summary>

true

If `child_obj` is an instance of a class derived from `Parent`, `isinstance` will return `True`.
</details>

**Difficulty:** medium

### 16. Hybrid inheritance refers to:

**ID:** `py-inh-010`

Hybrid inheritance refers to:

- **A.** Combining multiple types of inheritance
- **B.** Inheriting from two parent classes
- **C.** Overriding all parent methods
- **D.** Using interfaces only

<details>
<summary>Show answer</summary>

Combining multiple types of inheritance

Hybrid inheritance is a combination of more than one type of inheritance, like multiple and multilevel.
</details>

**Difficulty:** hard

## Related Resources

- [Learn Inheritance in Python](/python/oop-inheritance)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.

## Related Articles

- [Python OOP Inheritance Coding Exercises for Beginners](/python/oop-inheritance/practice-and-progress/exercises-oop-inheritance)
- [Fill in the Blanks – Python Inheritance Practice Questions](/python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance)
- [Find and Fix Mistakes – Python Inheritance Practice Questions.](/python/oop-inheritance/practice-and-progress/find-fix-mistakes-oop-inheritance)
