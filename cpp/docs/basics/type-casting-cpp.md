---
layout: page
title: "C++ Type Conversion: Implicit and Explicit Casting"
description: "Learn how C++ converts values implicitly and explicitly, with examples of numeric and character conversions and their limitations."
keywords: C++ type conversion, C++ type casting, implicit conversion in C++, explicit conversion in C++, static_cast, numeric conversion, char conversion, C++ data types, beginner C++ tutorial
---

## 1. What is Type Conversion?

**Type conversion** means converting a value from one data type to another data type.

For example:

```cpp
int num = 10;
double result = num;
```

Here, the `int` value `10` is converted to `double`.

C++ supports two common types of conversion:

1. **Implicit Type Conversion**
2. **Explicit Type Conversion**

---

# 2. Implicit Type Conversion

**Implicit type conversion** occurs automatically. The programmer does not need to write any casting instruction.

### Example

```cpp
int num = 10;
double result = num;

cout << result;
```

Output:

```text
10
```

C++ automatically converts `int` to `double`.

### Common Implicit Conversions

| From    | To       | Example       |
| ------- | -------- | ------------- |
| `char`  | `int`    | `'A' → 65` on ASCII-compatible systems |
| `char`  | `float`  | Character's numeric code converted to `float` |
| `char`  | `double` | Character's numeric code converted to `double` |
| `bool`  | `int`    | `true → 1`    |
| `bool`  | `float`  | `true → 1.0`  |
| `bool`  | `double` | `true → 1.0`  |
| `int`   | `float`  | `10 → 10.0`   |
| `int`   | `double` | `10 → 10.0`   |
| `float` | `double` | `10.5 → 10.5` |
| `int`   | `char`   | `65 → 'A'`*   |

### Important: `float → double`

`float → double` is normally an **implicit conversion**.

```cpp
float num = 12.5f;
double result = num;
```

C++ automatically performs the conversion.

---

# 3. `char` to `int`

When a `char` is converted to an `int`, the result is its numeric value in the implementation's execution character set. On ASCII-compatible systems, the code for `'A'` is 65; C++ does not require every implementation to use ASCII.

```cpp
char ch = 'A';
int num = ch;

cout << num;
```

Output:

```text
65
```

On ASCII-compatible systems:

```text
'A' = 65
'B' = 66
'C' = 67
```

---

# 4. `int` to `char`

An integer can also be converted to a character.

```cpp
int num = 65;
char ch = num;

cout << ch;
```

Output:

```text
A
```

On ASCII-compatible systems, `65` represents `A`. The numeric value associated with a character depends on the execution character set.

### Important Point

`int → char` **can be an implicit conversion**.

The converted value is meaningful only if it corresponds to a character in the implementation's execution character set. Avoid conversions that lose information or produce a value that cannot be represented.

For ASCII-compatible systems:

```text
65–90   → A–Z
97–122  → a–z
48–57   → 0–9
```

For example:

```cpp
int num = 65;
char ch = num;
```

produces:

```text
A
```

But an arbitrary value such as `500` should not be expected to produce a meaningful standard ASCII character.

---

# 5. Explicit Type Conversion

**Explicit type conversion** means that the programmer manually tells C++ to convert a value from one data type to another.

### Basic Syntax

Use a named C++ cast such as `static_cast` for explicit conversions. C-style casts such as `(int)value` also exist, but can perform several kinds of conversions and are harder to review.

The syntax for `static_cast` is:

```cpp
static_cast<data_type>(value)
```

### Example

```cpp
double num = 10.75;

int result = static_cast<int>(num);

cout << result;
```

Output:

```text
10
```

The programmer explicitly converts `double` to `int`.

---

# 6. Why Do We Need Explicit Conversion?

Explicit conversion is especially useful when converting from a type that can contain more information to a type that can contain less information.

For example:

```cpp
double num = 25.75;
int result = static_cast<int>(num);
```

The result is:

```text
25
```

The decimal part `.75` is removed.

This is called **loss of information**.

---

# 7. Common Explicit Conversions

| From     | To      | Example         |
| -------- | ------- | --------------- |
| `double` | `int`   | `10.75 → 10`    |
| `float`  | `int`   | `10.75 → 10`    |
| `double` | `float` | `10.75 → 10.75` |
| `int`    | `char`  | `65 → 'A'` on ASCII-compatible systems |
| `int`    | `bool`  | `5 → true`      |

---

# 8. Explicit `int → char`

Although `int → char` can happen implicitly, we can also perform it explicitly.

```cpp
int num = 65;

char ch = static_cast<char>(num);

cout << ch;
```

Output:

```text
A
```

Here, `static_cast<char>` tells C++:

> Convert this integer value to `char`.

---

# 9. Explicit `double → int`

```cpp
double num = 15.89;

int result = static_cast<int>(num);

cout << result;
```

Output:

```text
15
```

The fractional part is discarded, which truncates toward zero. For example, converting `-3.9` to `int` produces `-3`, not `-4`.

---

# 10. Explicit `float → int`

```cpp
float num = 12.75f;

int result = static_cast<int>(num);

cout << result;
```

Output:

```text
12
```

---

# 11. Explicit `double → float`

```cpp
double num = 25.75;

float result = static_cast<float>(num);

cout << result;
```

Here, the programmer explicitly requests conversion from `double` to `float`.

---

# 12. `bool` Conversion

A `bool` has two values:

```text
true  → 1
false → 0
```

### `bool → int`

```cpp
bool status = true;

int result = status;

cout << result;
```

Output:

```text
1
```

This can happen implicitly.

### `int → bool`

```cpp
int num = 5;

bool result = num;

cout << result;
```

Output:

```text
1
```

In a Boolean context:

```text
0       → false
non-zero → true
```

---

# 13. Implicit vs Explicit Conversion

| Feature                                  | Implicit          | Explicit          |
| ---------------------------------------- | ----------------- | ----------------- |
| Who performs conversion?                 | C++ automatically | Programmer        |
| Casting instruction required?            | No                | Yes               |
| Example                                  | `double d = num;` | `int n = static_cast<int>(d);` |
| Programmer controls conversion?          | No                | Yes               |
| Useful for avoiding unwanted conversion? | Limited           | Yes               |

---

# 14. Important Examples

### Example 1: Implicit

```cpp
int num = 10;
double result = num;
```

C++ automatically converts:

```text
int → double
```

---

### Example 2: Explicit

```cpp
double num = 10.75;
int result = static_cast<int>(num);
```

The programmer manually converts:

```text
double → int
```

Result:

```text
10
```

---

### Example 3: Character and ASCII

```cpp
char ch = 'A';
int num = ch;
```

Result:

```text
65
```

This is an implicit conversion.

---

### Example 4: Integer and Character

```cpp
int num = 65;
char ch = static_cast<char>(num);
```

Result:

```text
A
```

This can also be an implicit conversion because C++ allows the numeric-to-character conversion.

---

## Example 5: Explicit Type Casting in Arithmetic

Explicit type casting can be used to convert a value to another data type before an arithmetic operation.

Consider the following expression:

```cpp
cout << 5 / 2;
```

Here, both `5` and `2` are integers (`int`).

Therefore, C++ performs **integer division**:

```text
5 / 2 = 2
```

### Using Explicit Type Casting

We can explicitly convert `5` from `int` to `float`:

```cpp
cout << static_cast<float>(5) / 2;
```

Here:

```cpp
static_cast<float>(5)
```

means:

> Convert the integer value `5` to a `float`.

The expression is now treated as:

```text
5.0 / 2
```

Since one value is a `float`, C++ performs **floating-point division**.

```text
5.0 / 2 = 2.5
```

### Output

```text
2.5
```

### Compare the Two Expressions

```cpp
cout << 5 / 2;
cout << static_cast<float>(5) / 2;
```

**Results:**

```text
5 / 2          → 2
static_cast<float>(5) / 2  → 2.5
```

### Key Point

> **Explicit type casting allows us to control the data type used in an expression.**

In this example, `static_cast<float>` changes integer division into floating-point division.

### Another Example

```cpp
int a = 5;
int b = 2;

cout << static_cast<float>(a) / b;
```

Output:

```text
2.5
```

Here, only `a` is explicitly converted to `float`. Because one operand is a `float`, the division produces a floating-point result.


# 15. Easy Conversion Pattern

A useful pattern to remember is:

```text
char → int → float → double
```

These conversions generally move toward types capable of representing a wider range or more precision.

The reverse direction can require explicit conversion and may cause information loss:

```text
double → float → int
```

For example:

```text
10.75 double
    ↓
10 float
    ↓
10 int
```

When converting a floating-point value to an integer, the fractional part is discarded.

---

# 16. Key Points to Remember

1. **Implicit conversion** is performed automatically by C++.
2. **Explicit conversion** is performed manually by the programmer.
3. `float → double` is normally **implicit**.
4. `char → int` can be implicit and gives the character's numeric value in the execution character set.
5. `int → char` can also be implicit.
6. `65 → 'A'` on ASCII-compatible systems; C++ does not require ASCII.
7. `double → int` can lose the decimal/fractional part.
8. `0 → false` and a non-zero value → `true`.
9. A conversion can be possible **both implicitly and explicitly**.
10. The main difference is **who performs the conversion: C++ or the programmer**.

## Quick Revision

```text
IMPLICIT
C++ does the conversion automatically.

Example:
int num = 10;
double d = num;


EXPLICIT
Programmer tells C++ to perform the conversion.

Example:
double d = 10.75;
int num = static_cast<int>(d);
```
