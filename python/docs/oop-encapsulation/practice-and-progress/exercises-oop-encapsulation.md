---
layout: page
title: "Python Encapsulation Exercises – Practice Object-Oriented Programming (OOP)"
description: "Learn about Exercises Oop Encapsulation with this comprehensive guide."
keywords: "python encapsulation, oop exercises python, python encapsulation practice, object-oriented programming, python private variables, python classes, python access modifiers, python getter setter, python properties, python coding exercises, python oop examples, yasirbhutta"
meta_description: Practice and improve your understanding of encapsulation in Python with hands-on OOP exercises. These coding tasks cover real-world scenarios involving private variables, access control, getter/setter methods, and class design.
toc: toc/python.html
topic: oop-encapsulation
course: python
show_practice_progress: true
show_mini_project:
show_toc: true
prev: "/python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation"
next: "/python/oop-encapsulation/practice-and-progress/mini-projects-oop-encapsulation"
---

## Coding Exercises

Complete these exercises to practise the oop encapsulation topic. Follow each task's requirements and match the expected output.

### 1. Protected Attributes

**Exercise ID:** `py-ce-001`

Create a `BankAccount` class with a protected `_balance` attribute.
Implement methods to deposit and withdraw money with basic validation.

**Requirements**

- Use single underscore convention for protected attribute
- Prevent negative balance withdrawals
- Include a method to display current balance

**Input**

```text
account = BankAccount(100)
account.deposit(50)
account.withdraw(30)
account.display_balance()
```

**Expected output**

```text
Current balance: 120
```

**Difficulty:** easy

**Further reading:** [Protected Attributes Tutorial](https://example.com/protected-attributes)

### 2. Private Attributes with Getters/Setters

**Exercise ID:** `py-ce-002`

Create a `Person` class with private `__age` attribute.
Implement proper getter and setter methods with age validation.

**Requirements**

- Use double underscores for private attribute
- Setter should reject ages < 0 or > 120
- Getter should return age with "years" suffix

**Input**

```text
person = Person()
person.set_age(25)
print(person.get_age())
person.set_age(150)
```

**Expected output**

```text
25 years
Invalid age!
```

**Difficulty:** easy

**Further reading:** [Private Attributes Guide](https://example.com/private-attributes)

### 3. Property Decorators

**Exercise ID:** `py-ce-003`

Create a `Temperature` class that uses @property to control access to celsius value.
Add validation to prevent temperatures below absolute zero (-273.15°C).

**Requirements**

- Use @property for getter
- Use @temperature.setter for setter
- Raise ValueError for invalid temperatures

**Input**

```text
temp = Temperature()
temp.celsius = 25
print(temp.celsius)
temp.celsius = -300
```

**Expected output**

```text
25
ValueError: Temperature below absolute zero!
```

**Difficulty:** medium

**Further reading:** [Property Decorators Explained](https://example.com/property-decorators)

### 4. Read-Only Property

**Exercise ID:** `py-ce-004`

Create a `Circle` class with private `__radius` and read-only `area` property.
The area should be calculated when accessed but not modifiable directly.

**Requirements**

- Use private attribute for radius
- Implement area as read-only property
- Area calculation: πr² (use math.pi)

**Input**

```text
circle = Circle(5)
print(circle.area)
circle.area = 100
```

**Expected output**

```text
78.53981633974483
AttributeError: can't set attribute
```

**Difficulty:** medium

**Further reading:** [Read-Only Properties](https://example.com/readonly-properties)

### 5. Full Encapsulation Example

**Exercise ID:** `py-ce-005`

Create a `Student` class that fully encapsulates student data:
- Private name (validated to be non-empty)
- Private grades list (with methods to add grades and calculate average)

**Requirements**

- Use double underscore for private attributes
- Implement proper getters/setters
- Add method to calculate grade average
- Prevent direct modification of grades list

**Input**

```text
student = Student("Alice")
student.add_grade(90)
student.add_grade(85)
print(student.get_name())
print(student.get_average())
```

**Expected output**

```text
Alice
87.5
```

**Difficulty:** medium

**Further reading:** [Complete Encapsulation](https://example.com/full-encapsulation)

## Related Articles

- [Python Encapsulation Fill-in-the-Blanks Quiz – Practice OOP Concepts](/python/oop-encapsulation/practice-and-progress/fill-blanks-oop-encapsulation)
- [Fix & Find Mistakes in Python Encapsulation – OOP Debugging Practice](/python/oop-encapsulation/practice-and-progress/find-fix-mistakes-oop-encapsulation)
- [Python Encapsulation MCQs – Test Your OOP Knowledge](/python/oop-encapsulation/practice-and-progress/mcqs-oop-encapsulation)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
