---
layout: page
title: "Python Encapsulation Fill-in-the-Blanks Quiz – Practice OOP Concepts"
description: "Enhance your Python OOP skills with this fill-in-the-blanks quiz on encapsulation. Ideal for students, beginners, and those preparing for interviews. Learn with Yasir Bhutta and reinforce your understanding of access modifiers, getter/setter methods, and more."
keywords: "python encapsulation, fill in the blanks python quiz, python oop practice, learn with yasir, yasirbhutta, python getter setter, python access modifiers, python name mangling, python classes, python encapsulation quiz, python oop exercises, python encapsulation tutorial, python interview preparation"
toc: toc/python.html
topic: "oop-encapsulation"
course: "python"
show_practice_progress: true
show_mini_project: null
show_toc: true
prev: /python/oop-encapsulation/practice-and-progress/true-false-oop-encapsulation
next: /python/oop-encapsulation/practice-and-progress/mcqs-oop-encapsulation
---


## Fill Blanks

### 1. In Python, using a single underscore prefix (e.g., `_variable`) indicates a ________ variable by convention.

**ID:** `py-encap-001`

In Python, using a single underscore prefix (e.g., `_variable`) indicates a ________ variable by convention.

<details>
<summary>Show answer</summary>

protected

A single underscore suggests the variable is for internal use, but Python doesn't enforce this restriction.
</details>

**Difficulty:** easy

### 2. Double underscore prefix (e.g., `__variable`) triggers name ________ in Python.

**ID:** `py-encap-002`

Double underscore prefix (e.g., `__variable`) triggers name ________ in Python.

<details>
<summary>Show answer</summary>

mangling

Name mangling changes the variable name to `_ClassName__variable` to avoid naming conflicts in subclasses.
</details>

**Difficulty:** easy

### 3. The `@property` decorator allows you to define a ________ method to control attribute access.

**ID:** `py-encap-003`

The `@property` decorator allows you to define a ________ method to control attribute access.

<details>
<summary>Show answer</summary>

getter

The `@property` decorator creates a getter method that's called when accessing the attribute.
</details>

**Difficulty:** medium

### 4. To create a setter for a property named 'age', you would use the `@________.setter` decorator.

**ID:** `py-encap-004`

To create a setter for a property named 'age', you would use the `@________.setter` decorator.

<details>
<summary>Show answer</summary>

age

The setter decorator must match the property name (e.g., `@age.setter` for a property named 'age').
</details>

**Difficulty:** medium

### 5. Encapsulation helps ________ the internal state of objects from direct external access.

**ID:** `py-encap-005`

Encapsulation helps ________ the internal state of objects from direct external access.

<details>
<summary>Show answer</summary>

protect

Encapsulation prevents direct access to an object's internal state, requiring controlled access through methods.
</details>

**Difficulty:** easy

### 6. The Python built-in function ________ can check if an object has a particular attribute.

**ID:** `py-encap-006`

The Python built-in function ________ can check if an object has a particular attribute.

<details>
<summary>Show answer</summary>

hasattr()

`hasattr(obj, 'attribute')` returns True if the object has the specified attribute.
</details>

**Difficulty:** medium

### 7. To access a name-mangled variable `__var` from class `Person` outside the class, you would use `_Person________`.

**ID:** `py-encap-007`

To access a name-mangled variable `__var` from class `Person` outside the class, you would use `_Person________`.

<details>
<summary>Show answer</summary>

__var

Name-mangled variables can be accessed externally using `_ClassName__variablename` format.
</details>

**Difficulty:** hard

### 8. A ________ method is used to modify the value of a private attribute with validation.

**ID:** `py-encap-008`

A ________ method is used to modify the value of a private attribute with validation.

<details>
<summary>Show answer</summary>

setter

Setter methods allow controlled modification of private attributes with validation logic.
</details>

**Difficulty:** easy

### 9. The ________ decorator allows you to define read-only properties in Python.

**ID:** `py-encap-009`

The ________ decorator allows you to define read-only properties in Python.

<details>
<summary>Show answer</summary>

@property

Using `@property` without a setter creates a read-only attribute.
</details>

**Difficulty:** medium

### 10. Encapsulation is one of the four OOP principles, along with inheritance, polymorphism, and ________.

**ID:** `py-encap-010`

Encapsulation is one of the four OOP principles, along with inheritance, polymorphism, and ________.

<details>
<summary>Show answer</summary>

abstraction

The four main OOP principles are encapsulation, abstraction, inheritance, and polymorphism.
</details>

**Difficulty:** hard

## Example-Based Fill in the Blanks

### Example 1: The underscore prefix in `_balance` indicates this is a ________ variable.

**ID:** `py-encap-ex-001`

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance

    def get_balance(self):
        return self._balance
```

<details>
<summary>Show answer</summary>

protected

A single underscore is a naming convention indicating protected (internal-use) members.
</details>

### Example 2: The `@property` decorator allows ________ access to the private `__celsius` attribute.

**ID:** `py-encap-ex-002`

```python
class Temperature:
    def __init__(self):
        self.__celsius = 0

    @property
    def celsius(self):
        return self.__celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature too low")
        self.__celsius = value
```

<details>
<summary>Show answer</summary>

controlled

Properties provide controlled access to private attributes with validation logic.
</details>

### Example 3: This example demonstrates encapsulation by using ________ to access private attributes.

**ID:** `py-encap-ex-003`

```python
class Student:
    def __init__(self, name):
        self.__name = name

    def get_name(self):
        return self.__name

    def set_name(self, new_name):
        if len(new_name) < 2:
            raise ValueError("Name too short")
        self.__name = new_name
```

<details>
<summary>Show answer</summary>

getter/setter methods

Getter/setter methods enforce validation while hiding implementation details.
</details>

### Example 4: The double underscores in `__password` trigger name ________.

**ID:** `py-encap-ex-004`

```python
class SecretVault:
    def __init__(self):
        self.__password = "12345"

vault = SecretVault()
# This will print the mangled name
print(dir(vault))
```

<details>
<summary>Show answer</summary>

mangling

Name mangling changes the attribute name to `_SecretVault__password`.
</details>

### Example 5: This property makes the `imei` attribute ________.

**ID:** `py-encap-ex-005`

```python
class Smartphone:
    def __init__(self):
        self.__imei = "1234567890"

    @property
    def imei(self):
        return "ACCESS DENIED"
```

<details>
<summary>Show answer</summary>

read-only

By not providing a setter, the property becomes read-only.
</details>

### Example 6: Both the `_salary` attribute and `_calculate_bonus` method use the ________ convention.

**ID:** `py-encap-ex-006`

```python
class Employee:
    def __init__(self, salary):
        self._salary = salary

    def _calculate_bonus(self):
        return self._salary * 0.1
```

<details>
<summary>Show answer</summary>

protected

Single underscore prefix indicates protected members (internal API).
</details>

### Example 7: The `__health` attribute is ________ from direct external access.

**ID:** `py-encap-ex-007`

```python
class GameCharacter:
    def __init__(self):
        self.__health = 100

    def take_damage(self, amount):
        self.__health = max(0, self.__health - amount)
```

<details>
<summary>Show answer</summary>

hidden

Double underscore prefix makes it harder to access directly (name mangling).
</details>

## Related Articles

- [Python Encapsulation Exercises – Practice Object-Oriented Programming (OOP)](/python/oop-encapsulation/practice-and-progress/exercises-oop-encapsulation)
- [Fix & Find Mistakes in Python Encapsulation – OOP Debugging Practice](/python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation)
- [Python Encapsulation MCQs – Test Your OOP Knowledge](/python/oop-encapsulation/practice-and-progress/mcqs-oop-encapsulation)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
