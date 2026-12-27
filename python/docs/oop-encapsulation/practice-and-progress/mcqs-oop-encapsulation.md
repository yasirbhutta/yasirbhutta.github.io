---
layout: page
title: "Python Encapsulation MCQs – Test Your OOP Knowledge"
description: "Challenge your understanding of Python's Object-Oriented Programming with these multiple-choice questions on encapsulation. Ideal for beginners, students, and job seekers to reinforce key OOP concepts."
keywords: "python encapsulation, oop in python, python mcqs, encapsulation quiz, python multiple choice questions, learn with yasir, yasirbhutta, python classes, python access modifiers, python getter setter, python name mangling, python oop practice, python encapsulation tutorial"
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: "oop-encapsulation"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation
next: /python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation
---


### 1. What is encapsulation in Python?

- A. Hiding implementation details and showing only essential features
- B. Binding data and methods into a single unit
- C. Creating multiple classes
- D. Executing code automatically

**Answer:** B
**Explanation:** Encapsulation bundles data and methods into a class and restricts direct access. ([Learn with Yasir][1])

---

### 2. Which symbol is used to make a variable private in Python?

- A. `#`
- B. `_`
- C. `__`
- D. `@@`

**Answer:** C

---

### 3. What will happen if you try to access a private variable directly?

```python
class Test:
    def __init__(self):
        self.__x = 10

obj = Test()
print(obj.__x)
```

- A. 10
- B. None
- C. Error
- D. 0

**Answer:** C

---

### 4. Which method is used to access private data?

- A. Constructor
- B. Getter method
- C. Destructor
- D. Static method

**Answer:** B

---

### 5. What is the main purpose of encapsulation?

- A. Increase execution speed
- B. Protect data from unauthorized access
- C. Reduce code length
- D. Create loops

**Answer:** B ([Learn with Yasir][1])

---

### 6. Which of the following is a protected variable?

- A. `name`
- B. `_name`
- C. `__name`
- D. `#name`

**Answer:** B

---

### 7. Identify the correct output:

```python
class A:
    def __init__(self):
        self.__x = 5

    def get_x(self):
        return self.__x

obj = A()
print(obj.get_x())
```

- A. Error
- B. 0
- C. 5
- D. None

**Answer:** C

---

### 8. Encapsulation helps in:

- A. Data hiding
- B. Code reuse
- C. Security
- D. All of the above

**Answer:** D

---

### 9. Which of the following is TRUE about Python encapsulation?

- A. It strictly enforces private access
- B. It uses naming conventions
- C. Private variables are globally accessible
- D. No methods are used

**Answer:** B ([Learn with Yasir][1])

---

### 10. What will be the output?

```python
class Bank:
    def __init__(self):
        self.__balance = 100

    def deposit(self, amt):
        self.__balance += amt

    def get_balance(self):
        return self.__balance

b = Bank()
b.deposit(50)
print(b.get_balance())
```

- A. 100
- B. 150
- C. Error
- D. None

**Answer:** B

---

### 11. Identify the fix for the error

```python
class Student:
    def __init__(self):
        self.__marks = 90

obj = Student()
print(obj.__marks)
```

What is the correct fix?

- A. Change `__marks` to `marks`
- B. Access using `obj._Student__marks`
- C. Remove class
- D. Use `print(__marks)`

**Answer:** B

---

### 12. Fix the getter method issue

```python
class Test:
    def __init__(self):
        self.__x = 10

    def getx():
        return self.__x
```

What is the correction?

- A. Add `self` parameter to `getx()`
- B. Remove constructor
- C. Make variable public
- D. Use static method

**Answer:** A

---

### 13. Identify the problem

```python
class Bank:
    def __init__(self):
        self.__balance = 100

b = Bank()
b.__balance = 200
print(b.__balance)
```

What is the fix to correctly update balance?

- A. Use `b._Bank__balance = 200`
- B. No fix needed
- C. Use `b.balance = 200`
- D. Delete constructor

**Answer:** A

---

### 14. Fix method call

```python
class A:
    def __init__(self):
        self.__x = 5

    def get_x(self):
        return self.__x

obj = A
print(obj.get_x())
```

What is the correction?

- A. Replace `obj = A()`
- B. Remove method
- C. Use static method
- D. Use `__x` directly

**Answer:** A

---

### 15. Identify correct encapsulation practice

```python
class Car:
    def __init__(self):
        self.speed = 100
```

What should be done to encapsulate `speed`?

- A. Change to `__speed`
- B. Leave as is
- C. Remove variable
- D. Make global

**Answer:** A

---

[1]: /python/oop-encapsulation "Encapsulation in Python OOP: A Beginner’s Guide | Learn with Yasir"
[2]: https://www.geeksforgeeks.org/python/data-abstraction-in-python/ "Data Abstraction in Python - GeeksforGeeks"
[3]: https://www.boot.dev/blog/python/python-encapsulation-vs-abstraction/ "Python Encapsulation vs Abstraction: What Matters | Boot.dev"

## Mcqs from Course Data

### 1. What is encapsulation in Python OOP?

**ID:** `encap001`

What is encapsulation in Python OOP?

- **A.** A way to hide internal implementation details and expose only necessary features
- **B.** A method to combine multiple functions into one
- **C.** A technique to make code run faster
- **D.** A way to remove unused variables

<details>
<summary>Show answer</summary>

A way to hide internal implementation details and expose only necessary features

Encapsulation helps in restricting access to certain components and prevents unintended modifications.
</details>

**Difficulty:** easy

### 2. How do you make an attribute private in Python?

**ID:** `encap002`

How do you make an attribute private in Python?

- **A.** By using the `private` keyword
- **B.** By prefixing the attribute name with a single underscore `_`
- **C.** By prefixing the attribute name with double underscores `__`
- **D.** By using the `hidden` keyword

<details>
<summary>Show answer</summary>

By prefixing the attribute name with double underscores `__`

In Python, double underscores `__` make an attribute name-mangled, restricting direct access.
</details>

**Difficulty:** easy

### 3. What is the purpose of getter and setter methods in encapsulation?

**ID:** `encap003`

What is the purpose of getter and setter methods in encapsulation?

- **A.** To directly modify private attributes
- **B.** To control access and modification of private attributes
- **C.** To delete unused variables
- **D.** To improve code execution speed

<details>
<summary>Show answer</summary>

To control access and modification of private attributes

Getters and setters allow controlled access to private attributes, enabling validation or modification checks.
</details>

**Difficulty:** easy

### 4. Which of the following is true about name mangling in Python?

**ID:** `encap004`

Which of the following is true about name mangling in Python?

- **A.** It makes an attribute completely inaccessible
- **B.** It renames the attribute to `_ClassName__attribute`
- **C.** It deletes the attribute after use
- **D.** It is done using the `@mangle` decorator

<details>
<summary>Show answer</summary>

It renames the attribute to `_ClassName__attribute`

Name mangling changes the attribute name to `_ClassName__attribute` to avoid accidental access.
</details>

**Difficulty:** medium

### 5. What is the output of the following code?

**ID:** `encap005`

What is the output of the following code?

```python
class BankAccount:
    def __init__(self):
        self.__balance = 100

    def get_balance(self):
        return self.__balance

acc = BankAccount()
print(acc.__balance)
```

- **A.** 100
- **B.** Error: AttributeError (private attribute access)
- **C.** None
- **D.** 0

<details>
<summary>Show answer</summary>

Error: AttributeError (private attribute access)

Double underscores make `__balance` private, so direct access outside the class raises an error.
</details>

**Difficulty:** easy

### 6. What is the correct way to access a private attribute from outside its class?

**ID:** `encap006`

What is the correct way to access a private attribute from outside its class?

- **A.** By using the `public` keyword
- **B.** By calling `object._attribute`
- **C.** By using a getter method
- **D.** By using `object.__attribute`

<details>
<summary>Show answer</summary>

By using a getter method

The safest way is to use a getter method (e.g., `get_balance()`) instead of direct access.
</details>

**Difficulty:** easy

### 7. Which keyword is used to define a read-only property in Python?

**ID:** `encap007`

Which keyword is used to define a read-only property in Python?

- **A.** `@readonly`
- **B.** `@property`
- **C.** `@getter`
- **D.** `@final`

<details>
<summary>Show answer</summary>

`@property`

The `@property` decorator allows defining a method as a read-only attribute.
</details>

**Difficulty:** medium

### 8. What is the purpose of the single underscore `_` before a variable name?

**ID:** `encap008`

What is the purpose of the single underscore `_` before a variable name?

- **A.** It makes the variable private
- **B.** It indicates that the variable is for internal use (convention)
- **C.** It makes the variable global
- **D.** It prevents the variable from being modified

<details>
<summary>Show answer</summary>

It indicates that the variable is for internal use (convention).

A single underscore is a naming convention to suggest that a variable is for internal use (not enforced by Python). It should be accessed only within the class or its subclasses.
</details>

**Difficulty:** easy

### 9. What is the output of the following code?

**ID:** `encap009`

What is the output of the following code?

```python
class Student:
    def __init__(self):
        self.__name = "Alice"

s = Student()
print(s.__name)
```

- **A.** Alice
- **B.** None
- **C.** Error: AttributeError (private attribute access)
- **D.** '' (empty string)

<details>
<summary>Show answer</summary>

Error: AttributeError (private attribute access)

Private attributes (prefixed with `__`) cannot be accessed directly outside the class.
</details>

**Difficulty:** easy

### 10. What is the output of the following code?

**ID:** `encap010`

What is the output of the following code?

```python
class Student:
    def __init__(self):
        self.__name = "Alice"

    def get_name(self):
        return self.__name

s = Student()
print(s.get_name())
```

- **A.** Alice
- **B.** Error: Method not defined
- **C.** None
- **D.** '' (empty string)

<details>
<summary>Show answer</summary>

Alice

The `get_name()` method provides controlled access to the private `__name` attribute.
</details>

**Difficulty:** easy

### 11. What is the output of the following code?

**ID:** `encap011`

What is the output of the following code?

```python
class Temperature:
    def __init__(self):
        self.__celsius = 30

    def get_fahrenheit(self):
        return (self.__celsius * 9/5) + 32

t = Temperature()
print(t.get_fahrenheit())
```

- **A.** 30
- **B.** 86
- **C.** Error: AttributeError
- **D.** None

<details>
<summary>Show answer</summary>

86

The private `__celsius` is used internally to compute Fahrenheit (30°C = 86°F).
</details>

**Difficulty:** easy

### 12. What is the output of the following code?

**ID:** `encap012`

What is the output of the following code?

```python
class Account:
    def __init__(self):
        self.__balance = 0

    def deposit(self, amount):
        self.__balance += amount

    def withdraw(self, amount):
        if amount <= self.__balance:
            self.__balance -= amount
        else:
            print("Insufficient funds!")

    def get_balance(self):
        return self.__balance

acc = Account()
acc.deposit(100)
acc.withdraw(30)
print(acc.get_balance())
```

- **A.** 0
- **B.** 70
- **C.** 100
- **D.** Error

<details>
<summary>Show answer</summary>

70

The private `__balance` is modified only via methods (`deposit()` and `withdraw()`).
</details>

**Difficulty:** medium

### 13. What is the output of the following code?

**ID:** `encap013`

What is the output of the following code?

```python
class Person:
    def __init__(self):
        self.__age = 25

    @property
    def age(self):
        return self.__age

    @age.setter
    def age(self, value):
        if value > 0:
            self.__age = value
        else:
            print("Invalid age!")

p = Person()
p.age = -5
print(p.age)
```

- **A.** -5
- **B.** 25
- **C.** 0
- **D.** Invalid age!

<details>
<summary>Show answer</summary>

25

The setter rejects negative values, so `__age` remains unchanged (25).
</details>

**Difficulty:** medium

### 14. What is the output of the following code?

**ID:** `encap014`

What is the output of the following code?

```python
class Car:
    def __init__(self):
        self.__speed = 0

    def accelerate(self):
        self.__speed += 10

    def brake(self):
        self.__speed = max(0, self.__speed - 10)

    def get_speed(self):
        return self.__speed

c = Car()
c.accelerate()  # Typo in method name
print(c.get_speed())
```

- **A.** 0
- **B.** 10
- **C.** Error: AttributeError
- **D.** Error: Method not found

<details>
<summary>Show answer</summary>

Error: Method not found

The typo `accelerate()` → `accelerate()` causes an `AttributeError`.
</details>

**Difficulty:** medium

### 15. What is the output of the following code?

**ID:** `encap015`

What is the output of the following code?

```python
class Secret:
    def __init__(self):
        self.__key = "1234"

    def _get_key(self):
        return self.__key[::-1]  # Reversed

s = Secret()
print(s._get_key())
```

- **A.** 1234
- **B.** 4321
- **C.** Error: Private method access
- **D.** None

<details>
<summary>Show answer</summary>

4321

Single underscore `_get_key()` is
</details>

**Difficulty:** hard

## Related Articles

- [Python Encapsulation Exercises – Practice Object-Oriented Programming (OOP)](/python/oop-encapsulation/practice-and-progress/exercises-oop-encapsulation)
- [Python Encapsulation Fill-in-the-Blanks Quiz – Practice OOP Concepts](/python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation)
- [Fix & Find Mistakes in Python Encapsulation – OOP Debugging Practice](/python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
