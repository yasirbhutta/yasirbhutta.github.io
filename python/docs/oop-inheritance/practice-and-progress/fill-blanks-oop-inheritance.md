---
layout: page
title: "Fill in the Blanks – Python Inheritance Practice Questions"
description: "Sharpen your understanding of Object-Oriented Programming with these fill-in-the-blank exercises on Python inheritance. Perfect for students, beginners, and interview prep to reinforce key OOP concepts in Python."
keywords: "Python inheritance fill in the blanks, OOP in Python exercises, Python class and object practice, fill in the blanks Python OOP, object oriented programming Python questions, inheritance in Python quiz, Python programming MCQs, Python OOP practice problems, Python inheritance worksheet, learn Python inheritance concepts"
toc: toc/python.html
topic: "oop-inheritance"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance
next: /python/oop-inheritance/practice-and-progress/mcqs-oop-inheritance
---


## Fill Blanks

### 1. In Python, inheritance allows a new class to reuse code from an existing ________ class.

**ID:** `py-inh-002`

In Python, inheritance allows a new class to reuse code from an existing ________ class.

<details>
<summary>Show answer</summary>

parent
</details>

### 2. A class that inherits from another class is called a ________ class.

**ID:** `py-inh-003`

A class that inherits from another class is called a ________ class.

<details>
<summary>Show answer</summary>

child
</details>

### 3. To define a child class that inherits from a parent class, you include the parent class name in ________.

**ID:** `py-inh-004`

To define a child class that inherits from a parent class, you include the parent class name in ________.

<details>
<summary>Show answer</summary>

parentheses
</details>

### 4. The `super()` function is used to call methods from the ________ class.

**ID:** `py-inh-005`

The `super()` function is used to call methods from the ________ class.

<details>
<summary>Show answer</summary>

parent
</details>

### 5. In method overriding, a child class provides its own version of a method that exists in the ________ class.

**ID:** `py-inh-006`

In method overriding, a child class provides its own version of a method that exists in the ________ class.

<details>
<summary>Show answer</summary>

parent
</details>

### 6. When a child class does not override a method, it inherits the method from its ________ class.

**ID:** `py-inh-007`

When a child class does not override a method, it inherits the method from its ________ class.

<details>
<summary>Show answer</summary>

parent
</details>

### 7. In multilevel inheritance, a class inherits from a child class, which in turn inherits from a ________ class.

**ID:** `py-inh-008`

In multilevel inheritance, a class inherits from a child class, which in turn inherits from a ________ class.

<details>
<summary>Show answer</summary>

parent
</details>

## Example-Based Fill in the Blanks

### Example 1: In the above code, the `Student` class ________ from the `Person` class.

**ID:** `py-inh-ex-001`

```python
class Person:
    def __init__(self, name):
        self.name = name

    def introduce(self):
        print(f"Hi, I'm {self.name}")

class Student(Person):
    def study(self):
        print(f"{self.name} is studying.")
```

<details>
<summary>Show answer</summary>

inherits
</details>

### Example 2: The `Car` class uses the `super()` function to call the constructor of the ________ class.

**ID:** `py-inh-ex-002`

```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

    def drive(self):
        print("The vehicle is moving.")

class Car(Vehicle):
    def __init__(self, brand, model):
        super().__init__(brand)
        self.model = model

    def drive(self):
        print(f"The {self.brand} {self.model} is driving.")
```

<details>
<summary>Show answer</summary>

Vehicle
</details>

## Related Resources

- [Learn Inheritance in Python](/python/oop-inheritance)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.

## Related Articles

- [Python OOP Inheritance Coding Exercises for Beginners](/python/oop-inheritance/practice-and-progress/exercises-oop-inheritance)
- [Find and Fix Mistakes – Python Inheritance Practice Questions.](/python/oop-inheritance/practice-and-progress/find-fix-mistakes-oop-inheritance)
- [Multiple Choice Questions (MCQs) on Inheritance in Python – OOP Practice](/python/oop-inheritance/practice-and-progress/mcqs-oop-inheritance)
