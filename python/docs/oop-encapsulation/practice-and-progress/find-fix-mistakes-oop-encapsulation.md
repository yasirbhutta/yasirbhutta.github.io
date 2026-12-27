---
layout: page
title: "Fix & Find Mistakes in Python Encapsulation – OOP Debugging Practice"
description: "Sharpen your Python OOP skills by identifying and correcting common encapsulation mistakes. This hands-on debugging exercise covers beginner to advanced scenarios, helping you master access modifiers, properties, and data protection in real-world code."
keywords: "python encapsulation, oop debugging practice, fix and find mistakes python, yasirbhutta, python access modifiers, python properties, python data protection, python classes, python encapsulation errors, python oop exercises, python encapsulation tutorial"
author: Muhammad Yasir Bhutta.
toc: toc/python.html
topic: "oop-encapsulation"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-encapsulation/practice-and-progress/mcqs-oop-encapsulation
next: /python/oop-encapsulation/practice-and-progress/exercises-oop-encapsulation
---


## Find Fix Mistakes

### 1. Identify and fix the encapsulation mistake in the following code:

**ID:** `py-encap-fix-001`

Identify and fix the encapsulation mistake in the following code:

```python
class BankAccount:
    def __init__(self, balance):
        self.balance = balance

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient funds")
        self.balance -= amount
```

**Issue to find:** The balance attribute is directly accessible and modifiable from outside the class.

**Hint:** Direct access to attributes violates encapsulation principles.

<details>
<summary>Show answer</summary>

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance

    def withdraw(self, amount):
        if amount > self._balance:
            print("Insufficient funds")
            return
        self._balance -= amount

    def get_balance(self):
        return self._balance
```
</details>

**Difficulty:** easy

### 2. Fix the encapsulation issue in this temperature class:

**ID:** `py-encap-fix-002`

Fix the encapsulation issue in this temperature class:

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius
```

**Issue to find:** Direct attribute access allows setting invalid temperatures.

**Hint:** Temperature values should have validation to prevent impossible values.

<details>
<summary>Show answer</summary>

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero")
        self._celsius = value
```
</details>

**Difficulty:** easy

### 3. Find and fix the encapsulation problems in this student class:

**ID:** `py-encap-fix-003`

Find and fix the encapsulation problems in this student class:

```python
class Student:
    def __init__(self, name, grades):
        self.name = name
        self.grades = grades
```

**Issue to find:** Direct access to both name and grades violates encapsulation.

**Hint:** Both attributes need protection and grades should have controlled modification.

<details>
<summary>Show answer</summary>

```python
class Student:
    def __init__(self, name, grades):
        self._name = name
        self._grades = list(grades)

    @property
    def name(self):
        return self._name

    def add_grade(self, grade):
        self._grades.append(grade)

    def get_grades(self):
        return tuple(self._grades)
```
</details>

**Difficulty:** medium

### 4. Identify and fix the property implementation mistake:

**ID:** `py-encap-fix-004`

Identify and fix the property implementation mistake:

```python
class Circle:
    def __init__(self, radius):
        self.__radius = radius

    @property
    def radius(self):
        return self.__radius

    @radius.setter
    def radius(self, value):
        self.radius = value
```

**Issue to find:** Using self.radius instead of self.__radius in the setter.

**Hint:** The setter is causing infinite recursion.

<details>
<summary>Show answer</summary>

```python
class Circle:
    def __init__(self, radius):
        self.__radius = radius

    @property
    def radius(self):
        return self.__radius

    @radius.setter
    def radius(self, value):
        if value <= 0:
            raise ValueError("Radius must be positive")
        self.__radius = value
```
</details>

**Difficulty:** medium

### 5. Fix the multiple encapsulation issues in this shopping cart implementation:

**ID:** `py-encap-fix-005`

Fix the multiple encapsulation issues in this shopping cart implementation:

```python
class ShoppingCart:
    def __init__(self):
        self.items = []
        self.total = 0

    def add_item(self, item, price):
        self.items.append((item, price))
        self.total += price
```

**Issue to find:** External code can directly modify items and total, breaking consistency.

**Hint:** Both the items list and total should be protected from direct modification.

<details>
<summary>Show answer</summary>

```python
class ShoppingCart:
    def __init__(self):
        self._items = []
        self._total = 0

    def add_item(self, item, price):
        self._items.append((item, price))
        self._total += price

    def get_items(self):
        return tuple(self._items)

    def get_total(self):
        return self._total

    def remove_item(self, index):
        if 0 <= index < len(self._items):
            item, price = self._items.pop(index)
            self._total -= price
```
</details>

**Difficulty:** hard

## Related Articles

- [Python Encapsulation Exercises – Practice Object-Oriented Programming (OOP)](/python/oop-encapsulation/practice-and-progress/exercises-oop-encapsulation)
- [Python Encapsulation Fill-in-the-Blanks Quiz – Practice OOP Concepts](/python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation)
- [Python Encapsulation MCQs – Test Your OOP Knowledge](/python/oop-encapsulation/practice-and-progress/mcqs-oop-encapsulation)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
