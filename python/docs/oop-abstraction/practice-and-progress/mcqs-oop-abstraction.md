---
layout: page
title: "Python abstraction MCQs – Test Your OOP Knowledge"
description: "Challenge your understanding of Python's Object-Oriented Programming with these multiple-choice questions on abstraction. Ideal for beginners, students, and job seekers to reinforce key OOP concepts."
keywords: "python abstraction, oop in python, python mcqs, abstraction quiz, python multiple choice questions, learn with yasir, yasirbhutta, python classes, python access modifiers, python getter setter, python name mangling, python oop practice, python abstraction tutorial"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: "oop-abstraction"
course: "python"
prev: /python/oop-abstraction/practice-and-progress/fill-blanks-oop-abstraction
next: /python/oop-abstraction/practice-and-progress/find-fix-mistakes-oop-abstraction
---


## More ...

### 1. What is abstraction in Python?

A. Hiding unnecessary details and showing only essential features
B. Combining variables
C. Using loops
D. Creating objects

**Answer:** A ([GeeksforGeeks][2])

---

### 2. Which module is used for abstraction in Python?

A. math
B. sys
C. abc
D. os

**Answer:** C

---

### 3. What is an Abstract Base Class (ABC)?

A. A class with no methods
B. A class that cannot be instantiated directly
C. A normal class
D. A private class

**Answer:** B ([GeeksforGeeks][2])

---

### 4. Which decorator is used for abstract methods?

A. @staticmethod
B. @classmethod
C. @abstractmethod
D. @property

**Answer:** C

---

### 5. Identify the output:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def area(self):
        return 100

obj = Circle()
print(obj.area())
```

A. Error
B. 0
C. 100
D. None

**Answer:** C

---

### 6. What is the main benefit of abstraction?

A. Faster execution
B. Simplicity by hiding complexity
C. More memory usage
D. Redundant code

**Answer:** B ([GeeksforGeeks][2])

---

### 7. Which statement is TRUE about abstraction?

A. Shows internal logic
B. Hides implementation details
C. Removes methods
D. Only works with loops

**Answer:** B

---

### 8. What will happen if a subclass does not implement abstract methods?

A. Runs successfully
B. Gives warning
C. Raises error
D. Returns None

**Answer:** C

---

### 9. Which real-life example best represents abstraction?

A. Writing code
B. ATM machine interface
C. Variable declaration
D. Loop execution

**Answer:** B

---

### 10. Encapsulation vs Abstraction — which is correct?

A. Both are same
B. Encapsulation hides data, abstraction hides implementation
C. Encapsulation shows details
D. Abstraction exposes everything

**Answer:** B ([Boot.dev][3])

### 16. Fix missing import

```python
class Shape(ABC):
    def area(self):
        pass
```

What is missing?

A. `from abc import ABC`
B. `import math`
C. `import sys`
D. Nothing

**Answer:** A

---

### 17. Fix abstract method declaration

```python
from abc import ABC

class Shape(ABC):
    def area(self):
        pass
```

What is the correction?

A. Add `@abstractmethod`
B. Remove class
C. Add constructor
D. Use static method

**Answer:** A

---

### 18. Identify error in subclass

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    pass

obj = Circle()
```

What is the fix?

A. Implement `area()` in `Circle`
B. Remove ABC
C. Add constructor
D. Use private method

**Answer:** A

---

### 19. Fix incorrect decorator usage

```python
from abc import ABC, abstractmethod

class A(ABC):
    @abstract
    def show(self):
        pass
```

What is the correction?

A. Replace `@abstract` with `@abstractmethod`
B. Remove decorator
C. Add constructor
D. Use `@staticmethod`

**Answer:** A

### 20. Fix instantiation issue

```python
from abc import ABC, abstractmethod

class Test(ABC):
    @abstractmethod
    def show(self):
        pass

obj = Test()
```

What is the fix?

A. Create subclass and implement method
B. Remove ABC
C. Add variable
D. Use static method

**Answer:** A

# 🔥 Mixed Concept (Encapsulation + Abstraction)

### 21. Fix access issue

```python
class A:
    def __init__(self):
        self.__x = 10

class B(A):
    def show(self):
        print(self.__x)
```

What is the fix?

A. Use `self._A__x`
B. Make variable global
C. Remove class
D. Use static method

**Answer:** A

---

### 22. Fix abstract + encapsulation

```python
from abc import ABC, abstractmethod

class Bank(ABC):
    def __init__(self):
        self.__balance = 100

    @abstractmethod
    def get_balance(self):
        pass

class ATM(Bank):
    pass

obj = ATM()
```

What is the fix?

A. Implement `get_balance()` in ATM
B. Remove constructor
C. Make variable public
D. Delete abstract method

**Answer:** A

---

[1]: /python/oop-encapsulation "Encapsulation in Python OOP: A Beginner’s Guide | Learn with Yasir"
[2]: https://www.geeksforgeeks.org/python/data-abstraction-in-python/ "Data Abstraction in Python - GeeksforGeeks"
[3]: https://www.boot.dev/blog/python/python-encapsulation-vs-abstraction/ "Python Encapsulation vs Abstraction: What Matters | Boot.dev"

## Mcqs from Course Data

### 1. What is the primary purpose of abstraction in OOP?

**ID:** `abs001`

What is the primary purpose of abstraction in OOP?

- **A.** To hide implementation details and show only essential features
- **B.** To allow multiple inheritance in Python
- **C.** To enforce strict type checking
- **D.** To optimize code performance

<details>
<summary>Show answer</summary>

To hide implementation details and show only essential features

Abstraction focuses on exposing only necessary features while hiding complex implementation details.
</details>

**Difficulty:** easy

### 2. How is abstraction typically achieved in Python?

**ID:** `abs002`

How is abstraction typically achieved in Python?

- **A.** Using private methods with `__` prefix
- **B.** Using abstract base classes (ABC) and `@abstractmethod`
- **C.** Through function decorators only
- **D.** By overloading operators

<details>
<summary>Show answer</summary>

Using abstract base classes (ABC) and `@abstractmethod`

Python uses the `abc` module and `@abstractmethod` decorator to enforce abstraction by requiring subclasses to implement specific methods.
</details>

**Difficulty:** medium

### 3. What will happen if a subclass doesn't implement an abstract method?

**ID:** `abs003`

What will happen if a subclass doesn't implement an abstract method?

```python
from abc import ABC, abstractmethod
class Animal(ABC):
    @abstractmethod
    def sound(self):
        pass

class Dog(Animal):
    pass
obj = Dog()
```

- **A.** The code will run without errors
- **B.** TypeError at class definition
- **C.** TypeError at instantiation
- **D.** The method will inherit the parent's implementation

<details>
<summary>Show answer</summary>

TypeError at instantiation

Python raises a `TypeError` when you try to instantiate a subclass that doesn't implement all abstract methods.
</details>

**Difficulty:** easy

### 4. Which module is required to create abstract classes in Python?

**ID:** `abs004`

Which module is required to create abstract classes in Python?

- **A.** `abstract`
- **B.** `abc`
- **C.** `oop`
- **D.** `abstractmethod` only (no module needed)

<details>
<summary>Show answer</summary>

`abc`

The `abc` module provides the `ABC` metaclass and `@abstractmethod` decorator for creating abstract classes.
</details>

**Difficulty:** medium

### 5. What is the output of the following code?

**ID:** `abs005`

What is the output of the following code?

```python
from abc import ABC, abstractmethod
class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Square(Shape):
    def __init__(self, side):
        self.side = side
    def area(self):
        return self.side ** 2

s = Square(4)
print(s.area())
```

- **A.** 0
- **B.** 16
- **C.** TypeError (Shape cannot be instantiated)
- **D.** Error (Square doesn't implement `area()`)

<details>
<summary>Show answer</summary>

16

Since `Square` properly implements the abstract `area()` method, it can be instantiated, and the calculation works correctly.
</details>

**Difficulty:** hard

### 6. Which of the following is TRUE about abstraction in Python?

**ID:** `abs006`

Which of the following is TRUE about abstraction in Python?

- **A.** Abstract methods can have implementations in the parent class
- **B.** A class with at least one abstract method can be instantiated
- **C.** Abstract classes must inherit from `object`
- **D.** Abstract methods can be declared without the `abc` module

<details>
<summary>Show answer</summary>

Abstract methods can have implementations in the parent class

Abstract methods in Python can have implementations, but subclasses must still override them. The `@abstractmethod` decorator marks them as requiring override.
</details>

**Difficulty:** medium

### 7. What does the `@abstractmethod` decorator do?

**ID:** `abs007`

What does the `@abstractmethod` decorator do?

- **A.** Prevents a method from being called
- **B.** Marks a method as requiring implementation in subclasses
- **C.** Makes a method private
- **D.** Optimizes method execution speed

<details>
<summary>Show answer</summary>

Marks a method as requiring implementation in subclasses

The `@abstractmethod` decorator enforces that concrete subclasses must implement the decorated method.
</details>

**Difficulty:** easy

### 8. What is abstraction in object-oriented programming?

**ID:** `abst001`

What is abstraction in object-oriented programming?

- **A.** Hiding the internal implementation and showing only the necessary features
- **B.** Creating private variables
- **C.** Restricting access using access modifiers
- **D.** Writing multiple methods with the same name

<details>
<summary>Show answer</summary>

Hiding the internal implementation and showing only the necessary features

Abstraction is the concept of hiding complex implementation details and showing only the essential features to the user.
</details>

**Difficulty:** easy

### 9. Which module in Python provides the base class for creating abstract classes?

**ID:** `abst002`

Which module in Python provides the base class for creating abstract classes?

- **A.** abc
- **B.** abstract
- **C.** base
- **D.** oop

<details>
<summary>Show answer</summary>

abc

The `abc` module in Python provides infrastructure for defining Abstract Base Classes.
</details>

**Difficulty:** medium

### 10. What is the output of the following code?

**ID:** `abst003`

What is the output of the following code?

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def area(self):
        return 3.14 * 4 * 4

c = Circle()
print(c.area())
```

- **A.** 50.24
- **B.** Error: Can't instantiate abstract class
- **C.** None
- **D.** 8

<details>
<summary>Show answer</summary>

50.24

Since the `Circle` class implements the abstract method `area`, it can be instantiated and will return the calculated area.
</details>

**Difficulty:** medium

### 11. What will happen if you try to instantiate an abstract class with an unimplemented abstract method?

**ID:** `abst004`

What will happen if you try to instantiate an abstract class with an unimplemented abstract method?

- **A.** It will raise a TypeError
- **B.** It will return None
- **C.** It will call the method with default implementation
- **D.** It will execute without any error

<details>
<summary>Show answer</summary>

It will raise a TypeError

Python will raise a `TypeError` if you attempt to instantiate an abstract class that has unimplemented abstract methods.
</details>

**Difficulty:** easy

### 12. Why do we use abstract base classes in Python?

**ID:** `abst005`

Why do we use abstract base classes in Python?

- **A.** To enforce certain methods in subclasses
- **B.** To allow direct instantiation
- **C.** To reduce memory usage
- **D.** To avoid using constructors

<details>
<summary>Show answer</summary>

To enforce certain methods in subclasses

Abstract base classes are used to define a common interface and enforce that derived classes implement specific methods.
</details>

**Difficulty:** medium

### 13. What is the output of this code?

**ID:** `abs008`

What is the output of this code?

```python
from abc import ABC, abstractmethod
class Database(ABC):
    @abstractmethod
    def connect(self):
        print("Default connection logic")

class MySQL(Database):
    def connect(self):
        super().connect()
        print("MySQL connection")

db = MySQL()
db.connect()
```

- **A.** `MySQL connection`
- **B.** `Default connection logic` followed by `MySQL connection`
- **C.** TypeError (cannot instantiate abstract class)
- **D.** Error: `super()` misuse

<details>
<summary>Show answer</summary>

`Default connection logic` followed by `MySQL connection`

Abstract methods CAN have implementations in Python. The subclass invokes the parent's implementation via `super()`.
</details>

**Difficulty:** medium

### 14. Why does this code fail?

**ID:** `abs009`

Why does this code fail?

```python
from abc import ABC, abstractmethod
class Logger(ABC):
    @abstractmethod
    def log(self, message):
        pass

    @abstractmethod
    def close(self):
        pass

class FileLogger(Logger):
    def log(self, message):
        print(f"Log: {message}")

logger = FileLogger()  # Error occurs here
```

- **A.** Missing `close()` implementation in `FileLogger`
- **B.** Abstract methods cannot have parameters like `message`
- **C.** `FileLogger` must inherit from `object` first
- **D.** `@abstractmethod` cannot be used twice

<details>
<summary>Show answer</summary>

Missing `close()` implementation in `FileLogger`

Subclasses must implement ALL abstract methods. Here, `close()` is missing.
</details>

**Difficulty:** hard

### 15. What does this code demonstrate about abstraction?

**ID:** `abs010`

What does this code demonstrate about abstraction?

```python
from abc import ABC, abstractmethod
class PaymentGateway(ABC):
    @abstractmethod
    def process_payment(self, amount):
        pass

    def receipt(self, amount):
        print(f"Receipt for ${amount}")

class PayPal(PaymentGateway):
    def process_payment(self, amount):
        print(f"Processing ${amount} via PayPal")

payment = PayPal()
payment.process_payment(100)
payment.receipt(100)
```

- **A.** Abstract classes can have both abstract and concrete methods
- **B.** `receipt()` must also be abstract
- **C.** Subclasses cannot use parent's concrete methods
- **D.** Abstract methods must return a value

<details>
<summary>Show answer</summary>

Abstract classes can have both abstract and concrete methods

The `receipt()` method is fully implemented in the abstract class and shared by all subclasses.
</details>

**Difficulty:** medium

### 16. What is the key problem in this design?

**ID:** `abs011`

What is the key problem in this design?

```python
from abc import ABC, abstractmethod
class Vehicle(ABC):
    @abstractmethod
    def start_engine(self):
        pass

    @abstractmethod
    def stop_engine(self):
        pass

class Bicycle(Vehicle):
    def start_engine(self):
        raise NotImplementedError("Bicycles have no engine!")

    def stop_engine(self):
        raise NotImplementedError("Bicycles have no engine!")
```

- **A.** Violates Liskov Substitution Principle (Bicycle isn't a valid Vehicle)
- **B.** `NotImplementedError` should be replaced with `pass`
- **C.** Abstract methods cannot raise exceptions
- **D.** Missing `@abstractmethod` decorator in `Bicycle`

<details>
<summary>Show answer</summary>

Violates Liskov Substitution Principle (Bicycle isn't a valid Vehicle)

Forcing `Bicycle` to implement engine methods indicates a flawed abstraction hierarchy.
</details>

**Difficulty:** hard

### 17. What is the purpose of `ABC.register()` here?

**ID:** `abs012`

What is the purpose of `ABC.register()` here?

```python
from abc import ABC
class Duck:
    def quack(self):
        print("Quack!")

class Bird(ABC):
    @classmethod
    def __subclasshook__(cls, subclass):
        return hasattr(subclass, 'quack')

Bird.register(Duck)
duck = Duck()
print(isinstance(duck, Bird))  # Output: True
```

- **A.** Ensures `Duck` implements all abstract methods of `Bird`
- **B.** Dynamically registers `Duck` as a virtual subclass of `Bird`
- **C.** Prevents `Duck` from being instantiated
- **D.** Creates a strict inheritance relationship

<details>
<summary>Show answer</summary>

Dynamically registers `Duck` as a virtual subclass of `Bird`

`register()` allows non-inheriting classes to be treated as subclasses if they meet the interface (duck typing).
</details>

**Difficulty:** easy

### 18. What makes this code a proper abstraction?

**ID:** `abs013`

What makes this code a proper abstraction?

```python
from abc import ABC, abstractmethod
class DataExporter(ABC):
    @abstractmethod
    def export(self, data):
        pass

    def validate(self, data):
        return isinstance(data, list)

class CSVExporter(DataExporter):
    def export(self, data):
        if self.validate(data):
            print(f"Exporting {len(data)} rows to CSV")
        else:
            raise ValueError("Invalid data format")

exporter = CSVExporter()
exporter.export([1, 2, 3])
```

- **A.** It hides validation logic inside the abstract class
- **B.** It forces subclasses to implement `export()` but shares `validate()`
- **C.** It uses `ABC` to prevent instantiation
- **D.** All of the above

<details>
<summary>Show answer</summary>

All of the above

This demonstrates encapsulation (validation hiding), method enforcement (`export()`), and reusable shared logic (`validate()`).
</details>

**Difficulty:** medium

## Related Articles

- [Python abstraction Exercises – Practice Object-Oriented Programming (OOP)](/python/oop-abstraction/practice-and-progress/exercises-oop-abstraction)
- [Python Abstraction: Fill-in-the-Blank Practice](/python/oop-abstraction/practice-and-progress/fill-blanks-oop-abstraction)
- [Python Abstraction Exercises: Find and Fix Mistakes](/python/oop-abstraction/practice-and-progress/find-fix-mistakes-oop-abstraction)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
