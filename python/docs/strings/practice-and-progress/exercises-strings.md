---
layout: page
title: "Learn Python String Methods & Formatting with Coding Exercises."
description: "Test your Python skills with Coding Exercises on string methods and formatting. Great for beginners learning Python strings through hands-on practice."
keywords: "python string methods, python string formatting, python coding exercises, python quiz, learn python strings, string methods in python, python string exercises, python for beginners, python string functions, python interview questions."
author: Muhammad Yasir Bhutta
toc: toc/python.html
topic: strings
course: python
prev: "/python/strings/practice-and-progress/find-fix-mistakes-strings"
next: "/python/strings/practice-and-progress/mini-projects-strings"
show_practice_progress: true
show_mini_project:
show_toc: true
breadcrumb:
- title: Strings
url: "/python/strings/"
---

## Coding Exercises

Complete these exercises to practise the strings topic. Follow each task's requirements and match the expected output.

### 1. Replace Second Character Occurrence

**Exercise ID:** `py-ex-str-001`

Write a Python function `replace_second_occurrence(main_string, old_char, new_char)`
- that replaces the second occurrence of `old_char` with `new_char` in `main_string`.
- If `old_char` appears fewer than two times, the string should remain unchanged.

**Requirements**

- Define a function named `replace_second_occurrence` that accepts three arguments:
  - the main string, the character to be replaced (old_char), and the new character (new_char).
- Use `str.find()` or `str.index()` to locate the position of the first occurrence of `old_char`.
- Use string slicing and concatenation to reconstruct the string, ensuring only the second occurrence is replaced.
- Handle cases where the `old_char` does not appear at least twice in the string.

**Input**

```text
# Example 1: Basic replacement
main_string_1 = "hello world"
old_char_1 = "l"
new_char_1 = "X"

# Example 2: Another replacement
main_string_2 = "banana"
old_char_2 = "a"
new_char_2 = "Z"

# Example 3: Character appears only once
main_string_3 = "apple"
old_char_3 = "P" # Case sensitive, no match for 'P'
new_char_3 = "Q"

# Example 4: Character does not exist
main_string_4 = "test"
old_char_4 = "z"
new_char_4 = "Q"
```

**Expected output**

```text
Original: hello world, Old Char: l, New Char: X -> Result: helXo world
Original: banana, Old Char: a, New Char: Z -> Result: banZna
Original: apple, Old Char: P, New Char: Q -> Result: apple
Original: test, Old Char: z, New Char: Q -> Result: test
```

**Difficulty:** medium

**Further reading:** [📺 Watch the solution now!](/python/strings/practice-and-progress/solutions/py-ex-str-001)

### 2. String Information

**Exercise ID:** `py-str-001`

Ask the user for their name and print:
- The name in all uppercase
- The name in all lowercase
- The number of characters in the name

**Requirements**

- Use `input()`, `upper()`, `lower()`, and `len()`

**Input**

```text
name = input("Enter your name: ")
```

**Expected output**

```text
Uppercase: JOHN
Lowercase: john
Length: 4
```

**Difficulty:** easy

### 3. Remove Extra Spaces

**Exercise ID:** `py-str-002`

Given a string with leading and trailing spaces, remove them and print the cleaned sentence.

**Requirements**

- Use the `strip()` method.

**Input**

```text
sentence = "   Python is fun!   "
```

**Expected output**

```text
Cleaned Sentence: Python is fun!
```

**Difficulty:** easy

### 4. String Alignment

**Exercise ID:** `py-str-003`

Align the word "Code" within a 20-character width using different alignments.

**Requirements**

- Use `center()`, `ljust()`, and `rjust()`

**Input**

```text
word = "Code"
```

**Expected output**

```text
Centered :        Code
Left     : Code
Right    :               Code
```

**Difficulty:** easy

### 5. String Slicing

**Exercise ID:** `py-str-004`

Perform slicing on the string "Python Programming":
- Extract and print the first 6 characters
- Extract and print the last 11 characters
- Extract and print characters from index 7 to 17

**Requirements**

- Use slicing syntax with `[]`

**Input**

```text
text = "Python Programming"
```

**Expected output**

```text
First 6 characters: Python
Last 11 characters: Programming
Characters 7 to 17: Programming
```

**Difficulty:** easy

### 6. String Formatting

**Exercise ID:** `py-str-005`

Given name and age variables, print: "My name is Alice and I am 30 years old."

**Requirements**

- Use f-strings or `format()` for string formatting.

**Input**

```text
name = "Alice"
age = 30
```

**Expected output**

```text
My name is Alice and I am 30 years old.
```

**Difficulty:** easy

## Related Articles

- [Python Strings Fill in the Blanks – Practice Exercises for Beginners](/python/strings/practice-and-progress/fill-blanks-strings)
- [Find and Fix Mistakes in Python Strings – Practice with Common String Errors](/python/strings/practice-and-progress/find-fix-mistakes-strings)
- [Learn Python String Methods & Formatting with MCQs.](/python/strings/practice-and-progress/mcqs-strings)

## References

[1] Python Software Foundation, “Built-in Types,” Python Documentation. [Online]. Available: <https://docs.python.org/3/library/stdtypes.html>.
