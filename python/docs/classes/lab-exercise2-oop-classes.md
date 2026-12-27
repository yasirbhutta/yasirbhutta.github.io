---
layout: page
title: "Python Class and Instance Attributes: Student Class Lab Exercise"
description: "Practice Python classes, constructors, class attributes, and instance attributes by building a student information program. Learn how shared class data differs from per-object data."
keywords: "Python class attributes exercise, Python instance attributes exercise, Student class Python, Python constructor practice, Python OOP lab, class vs instance attributes, Python classes for students"
---

# Problem Statement: Python Class and Instance Attributes

Create a Python program to manage student information using **class attributes** and **instance attributes**.

Define a class named `Student` with the following requirements:

* A **class attribute** named `school_name` with the value `"Ghazi University"`.
* Instance attributes:

  * `name`
  * `roll_no`
  * `marks`

These instance attributes should be initialized using the constructor `__init__()`.

## Tasks

1. Create at least **three student objects** with different data.
2. Display each student's:

   * Name
   * Roll Number
   * Marks
   * School Name
3. Change the class attribute `school_name` to another value and show that the change affects all student objects.
4. Change the `marks` of only one student and demonstrate that other students’ marks remain unchanged.
5. Add a method named `display_info()` to print the complete student information.

## Sample Output

```python
School: Ghazi University
Name: Ali
Roll No: 101
Marks: 85
```

## Learning Objectives

By completing this practical exam, students will be able to:

* Understand the difference between **class attributes** and **instance attributes**
* Use constructors in Python classes
* Create and manage objects
* Access and modify class and instance data

Based on concepts from Python class and instance attributes. ([Learn with Yasir][1])

[1]: /python/classes/classes-objects "Python Attributes: Class Vs. Instance Explained - Learn with Yasir"

## Related Articles

- [Class and Instance Attributes in Python | OOP Basics](/python/classes/classes-objects/class-instance-attribute)
- [Python Classes Tutorial – Create, Use & Master Object-Oriented Programming (OOP)](/python/classes/classes-objects/classes-objects)
- [Python Classes Tutorial – Create, Use & Master Object-Oriented Programming (OOP)](/python/classes/classes-objects/lab-exercise-oop-classes)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
