---
layout: page
title: "C++ Operator Precedence"
description: "Learn C++ operator precedence with clear examples and simple explanations. Understand how arithmetic, relational, logical, assignment, unary, and increment/decrement operators are evaluated in C++ programs."
keywords: C++ operator precedence, operators in C++, arithmetic operator precedence, assignment operators in C++, relational operators, logical operators, unary operators, increment operator, decrement operator, C++ tutorial, C++ programming examples, beginner C++, precedence rules in C++, expression evaluation in C++, C++ operators explained
---

## 1. What is Operator Precedence?

**Operator precedence** determines how operators are grouped when an expression contains more than one operator. Associativity resolves grouping when operators have the same precedence. These rules do not, in general, specify the order in which operands are evaluated.

### Example

```cpp
int result = 5 + 3 * 2;
```

Multiplication `*` has higher precedence than addition `+`.

So:

```text
5 + (3 * 2)
= 5 + 6
= 11
```

**Answer: 11**

---

## 2. Basic Rule

Remember:

> **Higher-precedence operators bind more tightly when C++ groups an expression.** Parentheses can make the intended grouping explicit.

For example:

```cpp
10 - 4 / 2
```

`/` has higher precedence than `-`.

```text
10 - (4 / 2)
= 10 - 2
= 8
```

---

## 3. Common Operator Precedence in C++

This is a short list of common operator groups, from higher to lower precedence. It is not a complete precedence table.

| Precedence group | Operators | Meaning |
| ---------------- | --------- | ------- |
| Postfix | `x++`, `x--`, `f()`, `a[i]` | Postfix increment/decrement, call, and subscript |
| Unary | `++x`, `--x`, `!x`, `-x`, `*p`, `&x` | Prefix increment/decrement and other unary operations |
| Multiplicative | `*`, `/`, `%` | Multiplication, division, and remainder |
| Additive | `+`, `-` | Addition and subtraction |
| Relational | `<`, `<=`, `>`, `>=` | Relational comparisons |
| Equality | `==`, `!=` | Equality comparisons |
| Logical AND | `&&` | Logical AND |
| Logical OR | `||` | Logical OR |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=` | Assignment |

### Easy way to remember

```text
postfix: x++ x-- f() a[i]
↓
unary: ++x --x !x -x *p &x
↓
* / %
↓
+ -
↓
< <= > >=
↓
== !=
↓
&&
↓
||
↓
=
```

---

## 4. Use Parentheses to Make Grouping Clear

Use parentheses `()` when you want something to be calculated first.

```cpp
int result = (5 + 3) * 2;
```

First:

```text
5 + 3 = 8
```

Then:

```text
8 * 2 = 16
```

**Answer: 16**

Compare:

```cpp
int result = 5 + 3 * 2;
```

Answer:

```text
11
```

But:

```cpp
int result = (5 + 3) * 2;
```

Answer:

```text
16
```

---

## 5. `*`, `/`, and `%`

These operators have the same precedence.

```cpp
int x = 20 / 5 * 2;
```

These operators are left-associative, so the expression is grouped from left to right. This describes grouping, not a general rule for operand evaluation order.

```text
20 / 5 = 4
4 * 2 = 8
```

**Answer: 8**

### Another example

```cpp
int x = 17 % 5 + 2;
```

First `%`:

```text
17 % 5 = 2
```

Then:

```text
2 + 2 = 4
```

**Answer: 4**

---

## 6. `+` and `-`

`+` and `-` have the same precedence and are left-associative, so they are grouped from **left to right**.

```cpp
int x = 10 - 3 + 2;
```

First:

```text
10 - 3 = 7
```

Then:

```text
7 + 2 = 9
```

**Answer: 9**

---

---

# 7. Example: Complete Expression

Consider:

```cpp
int result = 5 + 2 * 3;
```

### Step 1: `*`

```text
2 * 3 = 6
```

### Step 2: `+`

```text
5 + 6 = 11
```

Therefore:

```text
result = 11
```

---

# 8. Example with Parentheses

```cpp
int result = (5 + 2) * 3;
```

### Step 1

```text
5 + 2 = 7
```

### Step 2

```text
7 * 3 = 21
```

Therefore:

```text
result = 21
```

---

# 9. Associativity and Grouping

When operators with the same precedence are left-associative, they are grouped from left to right. This determines the expression's grouping; it does not generally guarantee the order in which operands are evaluated.

Example:

```cpp
int result = 20 / 5 * 2;
```

```text
20 / 5 = 4
4 * 2 = 8
```

So:

```text
Answer = 8
```

Not:

```text
20 / (5 * 2) = 2
```

---

# 10. Best Practice

When an expression becomes difficult to understand, **use parentheses**.

Instead of:

```cpp
int result = a + b * c - d / e;
```

Think of it as:

```cpp
int result = a + (b * c) - (d / e);
```

Parentheses make the order clear and reduce mistakes.

---

## Quick Revision

### Remember these common groups:

**Postfix → Unary → Multiply/Divide/Remainder → Add/Subtract → Relational → Equality → AND → OR → Assignment**

```text
postfix: x++ x-- f() a[i]
unary: ++x --x !x -x *p &x
* / %
+ -
< <= > >=
== !=
&&
||
=
```

### Golden Rule ⭐

> **First check parentheses, then higher-precedence operators, and when operators have equal precedence, follow their associativity (commonly left-to-right for arithmetic operators).**

## Examples

### C++ Example: Operator Prcedence

**Question:** Write a C++ program to demonstrate the concept of operator precedence in C++.

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 5, c = 2;

    // Without parentheses
    int result1 = a + b * c; 
    // Multiplication (*) has higher precedence than addition (+)
    cout << "Result without parentheses (a + b * c): " << result1 << endl;

    // With parentheses
    int result2 = (a + b) * c; 
    // Parentheses change the order of evaluation
    cout << "Result with parentheses ((a + b) * c): " << result2 << endl;

    // Combining multiple operators
    int result3 = a + b - c * 2 / 2;
    // Operator precedence: *, / first, then +, -
    cout << "Result of a + b - c * 2 / 2: " << result3 << endl;

    return 0;
}
```

---

### **Explanation:**

1. **Operator precedence** determines how operators are grouped in an expression.
2. Higher-precedence operators bind more tightly than lower-precedence operators.

   * Example: `*` and `/` have higher precedence than `+` and `-`.
3. Parentheses can be used to make the desired grouping explicit.
4. **Example:**

   * `a + b * c` → multiplication happens first: `5 * 2 = 10`, then `a + 10 = 20`
   * `(a + b) * c` → parentheses first: `10 + 5 = 15`, then `15 * 2 = 30`

---

