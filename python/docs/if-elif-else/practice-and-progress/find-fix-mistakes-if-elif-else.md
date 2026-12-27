---
layout: page
title: "Find and Fix Mistakes – Python if‑elif‑else Practice for Beginners"
description: "Sharpen your Python debugging skills by identifying and correcting common mistakes in if‑elif‑else statements. Perfect for beginners practicing logic errors and syntax fixes."
keywords: "Python if elif else debugging, Python conditional statement errors, find and fix Python code, Python syntax practice, Python logic error exercises, beginner Python debugging, if else statement fix Python"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
topic: "if-elif-else"
course: "python"
prev: "/python/if-elif-else/practice-and-progress/fill-blanks-if-elif-else"
next: "/python/if-elif-else/practice-and-progress/find-fix-mistakes-if-elif-else"
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: if-elif-else
url: /python/if-elif-else/
---


## Find Fix Mistakes

### 1. Fix the logical mistake in if-elif structure.

**ID:** `if-fix-001`

Fix the logical mistake in if-elif structure.

```python
x = 7

if x > 5:
    print("x is greater than 5")
elif x > 0:
    print("x is positive")
```

**Issue to find:** The second condition won't run because the first is already true.

**Hint:**  `elif` is only checked if the `if` condition fails.

<details>
<summary>Show answer</summary>

```python
x = 7

if x > 5:
    print("x is greater than 5")
if x > 0:
    print("x is positive")
```
</details>

**Difficulty:** easy

### 2. Fix the infinite loop caused by a missing update in a while loop.

**ID:** `if-fix-002`

Fix the infinite loop caused by a missing update in a while loop.

```python
n = 10

while n > 0:
    print(n)
```

**Issue to find:** Missing update to `n` causes an infinite loop.

**Hint:** The loop condition never changes.

<details>
<summary>Show answer</summary>

```python
n = 10

while n > 0:
    print(n)
    n -= 1
```
</details>

**Difficulty:** medium

### 3. Fix the misuse of `continue` in a while loop that leads to an infinite loop.

**ID:** `if-fix-003`

Fix the misuse of `continue` in a while loop that leads to an infinite loop.

```python
i = 0

while i < 5:
    if i == 2:
        continue
    print(i)
    i += 1
```

**Issue to find:** `i` is never incremented when `i == 2`, causing infinite loop.

**Hint:** Ensure the counter increments even when `continue` is used.

<details>
<summary>Show answer</summary>

```python
i = 0

while i < 5:
    if i == 2:
        i += 1
        continue
    print(i)
    i += 1
```
</details>

**Difficulty:** medium

### 4. Simplify and correct the final condition in if-elif chain.

**ID:** `if-fix-004`

Simplify and correct the final condition in if-elif chain.

```python
score = 75

if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
elif score >= 60:
    print("D")
elif score < 70:
    print("F")
```

**Issue to find:** The last condition is redundant.

**Hint:** Use `else` to catch all remaining cases.

<details>
<summary>Show answer</summary>

```python
score = 75

if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
elif score >= 60:
    print("D")
else:
    print("F")
```
</details>

**Difficulty:** easy

### 5. Identify and fix the syntax error caused by a missing colon.

**ID:** `if-fix-005`

Identify and fix the syntax error caused by a missing colon.

```python
if x > 5  # Missing colon here
  print("X is greater than 5")
```

**Issue to find:** Syntax error due to missing colon.

**Hint:** All `if` statements must end with a colon.

<details>
<summary>Show answer</summary>

```python
if x > 5:
    print("X is greater than 5")
```
</details>

**Difficulty:** easy

### 6. Fix the indentation error in the following loop.

**ID:** `if-fix-006`

Fix the indentation error in the following loop.

```python
for i in range(0, 11):
if i % 2 == 0:
    print(i)
```

**Issue to find:** Improper indentation of `if` statement.

**Hint:** `if` needs to be part of the `for` loop body.

<details>
<summary>Show answer</summary>

```python
for i in range(0, 11):
    if i % 2 == 0:
        print(i)
```
</details>

**Difficulty:** easy

### 7. Add the missing colon in the if statement.

**ID:** `if-fix-007`

Add the missing colon in the if statement.

```python
x = 10

if x > 5
    print("x is greater than 5")
```

**Issue to find:** Syntax error due to missing colon.

**Hint:** A colon is required after the condition.

<details>
<summary>Show answer</summary>

```python
x = 10

if x > 5:
    print("x is greater than 5")
```
</details>

**Difficulty:** easy

### 8. Fix the incorrect indentation in the else block.

**ID:** `if-fix-008`

Fix the incorrect indentation in the else block.

```python
y = -3

if y > 0:
    print("y is positive")
    print("This is always printed")
else:
print("y is not positive")
```

**Issue to find:** `else` block is not indented.

**Hint:** Align all code blocks correctly under their headers.

<details>
<summary>Show answer</summary>

```python
y = -3

if y > 0:
    print("y is positive")
    print("This is always printed")
else:
    print("y is not positive")
```
</details>

**Difficulty:** easy

### 9. Fix the loop condition that causes the while loop to never execute.

**ID:** `if-fix-009`

Fix the loop condition that causes the while loop to never execute.

```python
count = 10

while count > 10:
    print("This will never print")
    count -= 1
```

**Issue to find:** Initial condition is false, loop never runs.

**Hint:** Change the condition so the loop runs at least once.

<details>
<summary>Show answer</summary>

```python
count = 10

while count >= 0:
    print("Count:", count)
    count -= 1
```
</details>

**Difficulty:** easy

### 10. Fix the incorrect use of step in `range`.

**ID:** `if-fix-010`

Fix the incorrect use of step in `range`.

```python
for i in range(1, 10, -1):
    print(i)
```

**Issue to find:** Loop never runs due to range direction mismatch.

**Hint:** A negative step requires the start value to be greater than the stop value.

<details>
<summary>Show answer</summary>

```python
for i in range(10, 0, -1):
    print(i)
```
</details>

**Difficulty:** medium

### 11. Fix the incorrect usage of the `else` block in the loop.

**ID:** `if-fix-011`

Fix the incorrect usage of the `else` block in the loop.

```python
for i in range(5):
    if i == 2:
        break
    else:
        print(i)
```

**Issue to find:** The `else` block is misleading inside the loop.

**Hint:** The `else` here is tied to `if`, not the `for` loop.

<details>
<summary>Show answer</summary>

```python
for i in range(5):
    if i == 2:
        break
    print(i)
else:
    print("Loop completed without a break")
```
</details>

**Difficulty:** medium

### 12. Handle the correct exception for division by zero.

**ID:** `if-fix-012`

Handle the correct exception for division by zero.

```python
try:
    print(5 / 0)
except TypeError:
    print("A TypeError occurred")
```

**Issue to find:** Catching the wrong exception type.

**Hint:** Understand what kind of error is raised by dividing by zero.

<details>
<summary>Show answer</summary>

```python
try:
    print(5 / 0)
except ZeroDivisionError:
    print("You can't divide by zero!")
```
</details>

**Difficulty:** medium

### 13. Remove the unreachable print statement after a `continue`.

**ID:** `if-fix-013`

Remove the unreachable print statement after a `continue`.

```python
for i in range(5):
    if i == 3:
        continue
        print("This will never be printed")
    print(i)
```

**Issue to find:** Unreachable code after `continue`.

**Hint:** Code after `continue` is never executed.

<details>
<summary>Show answer</summary>

```python
for i in range(5):
    if i == 3:
        continue
    print(i)
```
</details>

**Difficulty:** medium

### 14. Refactor the logic to better reflect specific numeric ranges.

**ID:** `if-fix-014`

Refactor the logic to better reflect specific numeric ranges.

```python
z = 20

if z > 30:
    print("z is greater than 30")
elif z > 10:
    print("z is greater than 10")
else:
    print("z is less than 10")
```

**Issue to find:** Ranges are too broad and overlap logically.

**Hint:** Add more precise conditions if needed.

<details>
<summary>Show answer</summary>

```python
z = 20

if z > 30:
    print("z is greater than 30")
elif z > 20:
    print("z is greater than 20 but less than 30")
elif z > 10:
    print("z is greater than 10")
else:
    print("z is less than or equal to 10")
```
</details>

**Difficulty:** medium

### 15. What will happen when you use `break` incorrectly with a `for-else` loop?

**ID:** `if-fix-015`

What will happen when you use `break` incorrectly with a `for-else` loop?

```python
for i in range(5):
    print(i)
else:
    break
```

**Issue to find:** `break` is used in an invalid position.

**Hint:** `break` cannot be used outside of a loop body.

<details>
<summary>Show answer</summary>

```python
# Cannot use `break` directly in an `else` clause of a loop
for i in range(5):
    print(i)
# Removed invalid `break`
```
</details>

**Difficulty:** easy

### 16. Understand how `pass` works and fix the unintended print behavior.

**ID:** `if-fix-016`

Understand how `pass` works and fix the unintended print behavior.

```python
for i in range(5):
    if i == 2:
        pass
        print("This should not print")
    print(i)
```

**Issue to find:** Misconception about how `pass` affects control flow.

**Hint:** `pass` does nothing; code after it still runs.

<details>
<summary>Show answer</summary>

```python
for i in range(5):
    if i == 2:
        pass
    print(i)
```
</details>

**Difficulty:** medium

### 17. Rearrange exception handling to use `finally` correctly.

**ID:** `if-fix-017`

Rearrange exception handling to use `finally` correctly.

```python
try:
    result = 10 / 0
finally:
    print("This will run no matter what.")
except ZeroDivisionError:
    print("You can't divide by zero!")
```

**Issue to find:** Misplaced `finally` block causes syntax error.

**Hint:** `finally` must follow the `except` block.

<details>
<summary>Show answer</summary>

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("You can't divide by zero!")
finally:
    print("This will run no matter what.")
```
</details>

**Difficulty:** medium

## Related Articles

- [Python if‑elif‑else Exercises – Practice Conditional Logic](/python/if-elif-else/practice-and-progress/exercises-if-elif-else)
- [Python if‑elif‑else Fill in the Blanks – Practice Conditional Logic](/python/if-elif-else/practice-and-progress/fill-blanks-if-elif-else)
- [Python if‑elif‑else MCQs – Multiple Choice Questions for Practice](/python/if-elif-else/practice-and-progress/mcqs-if-elif-else)

## References

[1] Python Software Foundation, “More Control Flow Tools,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/controlflow.html>.
