---
layout: page
title: "Find and Fix Mistakes – Python Inheritance Practice Questions."
description: "Practice Python OOP inheritance by identifying and fixing common mistakes in code examples."
keywords: "python, oop, inheritance, practice questions, find and fix, error correction"
author: Muhammad Yasir Bhutta.
toc: toc/python.html
topic: "oop-inheritance"
course: "python"
prev: /python/oop-inheritance/practice-and-progress/true-false-oop-inheritance
next: /python/oop-inheritance/practice-and-progress/exercises-oop-inheritance
show_practice_progress: true
show_mini_project: null
show_toc: true
---


## Find Fix Mistakes

### 1. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-001`

Identify and fix the mistake in the following code:

```python
class Father:
    def __init__(self, name):
        name = name

class Child(Father):
    pass

c = Child("Ali")
print(c.name)
```

**Issue to find:** The constructor assigns the parameter to itself instead of using `self.name = name`.

**Hint:** Remember to use `self` when assigning instance variables inside a constructor.

<details>
<summary>Show answer</summary>

```python
class Father:
    def __init__(self, name):
        self.name = name
```
</details>

**Difficulty:** easy

### 2. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-002`

Identify and fix the mistake in the following code:

```python
class Animal:
    def sound():
        print("Some sound")

class Dog(Animal):
    pass

d = Dog()
d.sound()
```

**Issue to find:** Method `sound()` is missing the `self` parameter.

**Hint:** Instance methods need to accept the instance (`self`) as the first argument.

<details>
<summary>Show answer</summary>

```python
class Animal:
    def sound(self):
        print("Some sound")
```
</details>

**Difficulty:** easy

### 3. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-003`

Identify and fix the mistake in the following code:

```python
class Person:
    def __init__(self, name):
        self.name = name

class Student(Person):
    def __init__(self, school):
        self.school = school
```

**Issue to find:** Child constructor does not call the parent constructor, missing initialization of `name`.

**Hint:** When overriding `__init__`, make sure to call the parent class constructor if needed.

<details>
<summary>Show answer</summary>

```python
class Student(Person):
    def __init__(self, name, school):
        super().__init__(name)
        self.school = school
```
</details>

**Difficulty:** easy

### 4. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-004`

Identify and fix the mistake in the following code:

```python
class A:
    def show(self):
        print("Class A")

class B(A):
    def show(self):
        print("Class B")

obj = A()
obj.show()
```

**Issue to find:** Method `show()` in class `B` is overriding `A`'s method without calling it.

**Hint:** Change the code so that an object of `B` calls the `show` method of `A`.

<details>
<summary>Show answer</summary>

```python
class B(A):
    def show(self):
        super().show()
```
</details>

**Difficulty:** easy

### 5. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-005`

Identify and fix the mistake in the following code:

```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

class Car(Vehicle):
    def __init__(self, model):
        self.model = model  # Error: Forgot super().__init__

car = Car("Tesla", "Model S")  # Throws error
```

**Issue to find:** `Car` doesn't call `Vehicle.__init__`, so the parent class `brand` is not initialized.

**Hint:** Add `super().__init__(brand)` in `Car.__init__` to initialize the parent class.

<details>
<summary>Show answer</summary>

```python
class Car(Vehicle):
    def __init__(self, brand, model):
        super().__init__(brand)
        self.model = model
```
</details>

**Difficulty:** easy

### 6. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-006`

Identify and fix the mistake in the following code:

```python
class Parent:
    def show(self):
        print("Parent method")

class Child(Parent):
    def show(self):
        print("Child method")  # Error: Parent method not called

child = Child()
child.show()  # Only shows "Child method"
```

**Issue to find:** Parent method is not called in `Child`'s overridden method.

**Hint:** Add `super().show()` in `Child`'s `show()` method to preserve the parent method.

<details>
<summary>Show answer</summary>

```python
class Child(Parent):
    def show(self):
        super().show()
        print("Child method")
```
</details>

**Difficulty:** easy

### 7. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-007`

Identify and fix the mistake in the following code:

```python
class Parent1:
    def display(self):
        print("Parent1")

class Parent2:
    def display(self):
        print("Parent2")

class Child(Parent1, Parent2):
    pass  # Which display() is called?

obj = Child()
obj.display()  # Outputs "Parent1" - is this intended?
```

**Issue to find:** The method resolution order (MRO) may be confusing when multiple parent classes are involved.

**Hint:** Change inheritance order to `(Parent2, Parent1)` to control which method is called.

<details>
<summary>Show answer</summary>

```python
class Child(Parent2, Parent1):
    pass
```
</details>

**Difficulty:** easy

### 8. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-008`

Identify and fix the mistake in the following code:

```python
class Base:
    def __init__(self):
        self.__secret = 123  # Name mangled

class Derived(Base):
    def get_secret(self):
        return self.__secret  # Error: AttributeError

d = Derived()
print(d.get_secret())
```

**Issue to find:** Derived tries to access `__secret`, which is name-mangled.

**Hint:** You cannot directly access a private attribute from a subclass.

<details>
<summary>Show answer</summary>

```python
class Derived(Base):
    def get_secret(self):
        return self._Base__secret  # Access the mangled name
```
</details>

**Difficulty:** medium

### 9. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-009`

Identify and fix the mistake in the following code:

```python
class Engine:
    def start(self):
        print("Engine started")

class Car(Engine):  # Bad inheritance
    def drive(self):
        self.start()

car = Car()
car.drive()  # Works but poor design
```

**Issue to find:** `Car` class should not inherit from `Engine` as it does not represent an is-a relationship.

**Hint:** Use composition rather than inheritance in this case.

<details>
<summary>Show answer</summary>

```python
class Car:
    def __init__(self):
        self.engine = Engine()

    def drive(self):
        self.engine.start()
```
</details>

**Difficulty:** easy

### 10. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-010`

Identify and fix the mistake in the following code:

```python
class MathOps:
    @staticmethod
    def add(a, b):
        return a + b

class AdvancedMath(MathOps):
    def add(a, b, c):  # Missing @staticmethod
        return a + b + c

result = AdvancedMath.add(1, 2, 3)  # TypeError
```

**Issue to find:** `AdvancedMath.add` should be a static method but the decorator is missing.

**Hint:** Add `@staticmethod` decorator to `add` method in `AdvancedMath`.

<details>
<summary>Show answer</summary>

```python
class AdvancedMath(MathOps):
    @staticmethod
    def add(a, b, c):
        return a + b + c
```
</details>

**Difficulty:** hard

### 11. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-011`

Identify and fix the mistake in the following code:

```python
class A:
    def __init__(self):
        print("A initialized")

class B(A):
    def __init__(self):
        super().__init__()
        print("B initialized")

class C(A):
    def __init__(self):
        super().__init__()
        print("C initialized")

class D(B, C):
    def __init__(self):
        super().__init__()  # Initializes B -> C -> A
        print("D initialized")

d = D()  # Output order might surprise beginners
```

**Issue to find:** The MRO might cause confusion due to multiple inheritance.

**Hint:** Analyze MRO with `print(D.__mro__)`.

<details>
<summary>Show answer</summary>

```python
class D(B, C):
    def __init__(self):
        super().__init__()
        print("D initialized")
```
</details>

**Difficulty:** medium

### 12. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-012`

Identify and fix the mistake in the following code:

```python
class Account:
    @property
    def balance(self):
        return self._balance

class Savings(Account):
    def balance(self):  # Forgot @property
        return self._balance * 1.05  # Broken

sa = Savings()
sa.balance  # Throws AttributeError
```

**Issue to find:** balance becomes a method instead of a property in `Savings`.

**Hint:** Use `@property` decorator in `Savings` to override `balance` method as a property.

<details>
<summary>Show answer</summary>

```python
class Savings(Account):
    @property
    def balance(self):
        return self._balance * 1.05
```
</details>

**Difficulty:** hard

### 13. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-013`

Identify and fix the mistake in the following code:

```python
class Shape:
    def __init__(self, color):
        self.color = color

class Circle(Shape):
    def __init__(self, radius):
        super().__init__()  # Error: Missing color arg
        self.radius = radius

c = Circle("red", 5)  # TypeError
```

**Issue to find:** Circle class does not pass the `color` argument when calling `super().__init__()`.

**Hint:** Pass `color` argument when calling `super().__init__()`.

<details>
<summary>Show answer</summary>

```python
class Circle(Shape):
    def __init__(self, color, radius):
        super().__init__(color)
        self.radius = radius
```
</details>

**Difficulty:** easy

### 14. Identify and fix the mistake in the following code:

**ID:** `py-inh-fix-014`

Identify and fix the mistake in the following code:

```python
name = "BaseClass"

class MyClass(name):  # Error: 'str' is not a class
    pass
```

**Issue to find:** Trying to inherit from a string instead of a class.

**Hint:** You cannot inherit from a non-class type.

<details>
<summary>Show answer</summary>

```python
class MyClass(object):  # Inherit from the base class `object`
    pass
```
</details>

**Difficulty:** easy

## Related Resources

- [Learn Inheritance in Python](/python/oop-inheritance)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.

## Related Articles

- [Python OOP Inheritance Coding Exercises for Beginners](/python/oop-inheritance/practice-and-progress/exercises-oop-inheritance)
- [Fill in the Blanks – Python Inheritance Practice Questions](/python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance)
- [Multiple Choice Questions (MCQs) on Inheritance in Python – OOP Practice](/python/oop-inheritance/practice-and-progress/mcqs-oop-inheritance)
