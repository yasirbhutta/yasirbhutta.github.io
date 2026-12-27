---
layout: page
title: "Python OOP Inheritance Coding Exercises for Beginners"
description: "Practice OOP Inheritance Coding with focused Python questions and exercises. Review key concepts, test your understanding, and build confidence through hands-on tasks."
keywords: "Python OOP exercises, Python inheritance practice, OOP coding problems, Python class inheritance exercises, Python beginner OOP tasks, multiple inheritance Python examples, object-oriented programming challenges, Python coding practice"
meta_description: Practice Python OOP inheritance with hands-on coding exercises. Solve problems on single, multiple, multilevel, and hierarchical inheritance to strengthen your object-oriented programming skills.
toc: toc/python.html
topic: oop-inheritance
course: python
prev: "/python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance"
next: "/python/oop-inheritance/practice-and-progress/mcqs-oop-inheritance"
show_practice_progress: true
show_mini_project:
show_toc: true
breadcrumb:
- title: Functions
url: "/ms-excel/docs/functions.html"
---

<!-- ## 🧪 Practice Time!

### 📝 Exercise 1:
Create a class `Employee` with a method `work()`.  
Create a class `Manager` that inherits from `Employee` and adds a method `manage()`.

### 📝 Exercise 2:
Create a class `Teacher` that inherits from `Person`.  
Override the `introduce()` method to say:  
`"Hello, I'm Mr./Ms. [name] and I teach students."`

### 📝 Exercise 3:
In the `Teacher` class, use `super()` inside `introduce()` so it also prints the original greeting.

Exercise 1: Create a Vehicle class and a Car class that inherits from it. Add a method to the Car class to display the car's brand.

Exercise 2: Override a method in the Car class to display a custom message.
 -->

## Coding Exercises

### 1. Basic Inheritance

**Exercise ID:** `py-ce-001`

Create a `Vehicle` class with attributes like `brand` and `year`. Then, create a `Car` class that inherits from `Vehicle` and adds an additional attribute `model`.

**Requirements**

- Define a method in the `Vehicle` class that prints basic vehicle details.
- Override this method in the `Car` class to print additional details (e.g., model).

**Input**

```text
car = Car("Toyota", 2022, "Corolla")
car.display_info()
```

**Expected output**

```text
Brand: Toyota, Year: 2022
Model: Corolla
```

**Difficulty:** easy

**Further reading:** [View Solution](https://example.com/solution/py-ce-001)

### 2. Method Overriding

**Exercise ID:** `py-ce-002`

Create a `Person` class with a method `greet()`. Then, create a `Student` class that inherits from `Person` and overrides the `greet()` method to display a custom greeting message.

**Requirements**

- The `Person` class should have a `name` attribute.
- The `Student` class should override the `greet()` method to say "Hello, I am [name], a student".

**Input**

```text
student = Student("Alice")
student.greet()
```

**Expected output**

```text
Hello, I am Alice, a student.
```

**Difficulty:** easy

**Further reading:** [View Solution](https://example.com/solution/py-ce-002)

### 3. Using `super()` in Inheritance

**Exercise ID:** `py-ce-003`

Create a `Shape` class with a method `area()` that returns `None`. Then, create a `Rectangle` class that inherits from `Shape` and calculates the area of the rectangle using the length and width. Use `super()` to call the `Shape` constructor.

**Requirements**

- The `Rectangle` class should accept `length` and `width` as arguments.
- The `area()` method in `Rectangle` should calculate and print the area of the rectangle.

**Input**

```text
rectangle = Rectangle(5, 3)
print(f"Area of rectangle: {rectangle.area()}")
```

**Expected output**

```text
Area of rectangle: 15
```

**Difficulty:** easy

**Further reading:** [View Solution](https://example.com/solution/py-ce-003)

### 4. Multilevel Inheritance

**Exercise ID:** `py-ce-004`

Create a class `Animal` with a method `sound()`. Then, create a `Dog` class that inherits from `Animal` and overrides the `sound()` method. Afterward, create a `Puppy` class that inherits from `Dog` and adds a new method `play()`.

**Requirements**

- The `sound()` method should print a generic animal sound in the `Animal` class.
- The `Puppy` class should print a playful message in the `play()` method.

**Input**

```text
puppy = Puppy()
puppy.sound()  # Inherited from Dog
puppy.play()   # Specific to Puppy
```

**Expected output**

```text
Bark!
Puppy is playing!
```

**Difficulty:** easy

**Further reading:** [View Solution](https://example.com/solution/py-ce-004)

### 5. Hierarchical Inheritance

**Exercise ID:** `py-ce-005`

Create a `Person` class with a method `info()` to display basic information. Then, create two classes `Employee` and `Student` that inherit from `Person` and override the `info()` method to show their specific details.

**Requirements**

- The `Employee` class should display "Employee [name], [age], [position]".
- The `Student` class should display "Student [name], [age], [major]".

**Input**

```text
emp = Employee("John", 30, "Software Engineer")
emp.info()

stu = Student("Jane", 20, "Computer Science")
stu.info()
```

**Expected output**

```text
Employee John, Age: 30, Position: Software Engineer
Student Jane, Age: 20, Major: Computer Science
```

**Difficulty:** easy

**Further reading:** [View Solution](https://example.com/solution/py-ce-005)

### 6. Dynamic Method Resolution Order (MRO)

**Exercise ID:** `py-ce-006`

Create a `Bird` class, a `FlyingBird` class, and a `Penguin` class. The `Penguin` class should inherit from `Bird` and override the `fly()` method to indicate that penguins can't fly.

**Requirements**

- Use the `super()` function to call methods from the `Bird` class, demonstrating method resolution order (MRO).

**Input**

```text
bird = Bird()
bird.fly()

flying_bird = FlyingBird()
flying_bird.fly()

penguin = Penguin()
penguin.fly()
```

**Expected output**

```text
Bird is flying.
Flying bird is soaring high.
Penguins cannot fly.
```

**Difficulty:** easy

**Further reading:** [View Solution](https://example.com/solution/py-ce-006)

## Related Articles

- [Fill in the Blanks – Python Inheritance Practice Questions](/python/oop-inheritance/practice-and-progress/fill-blanks-oop-inheritance)
- [Find and Fix Mistakes – Python Inheritance Practice Questions.](/python/oop-inheritance/practice-and-progress/find-fix-mistakes-oop-inheritance)
- [Multiple Choice Questions (MCQs) on Inheritance in Python – OOP Practice](/python/oop-inheritance/practice-and-progress/mcqs-oop-inheritance)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
