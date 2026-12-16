---
layout: page
title: "How to Find the Length of a C++ Array"
description: "Learn how to find the number of elements in a built-in C++ array using sizeof and std::size. See examples and understand why these techniques do not work on array parameters."
keywords: C++ array length, C++ array size, sizeof array C++, std::size C++, built-in arrays, C++ array examples
---

## What is the length of an array?

The **length (or size)** of an array means:

> **How many elements are stored in the array**

Example:

```cpp
int marks[5] = {60, 70, 80, 90, 100};
```

➡ The length of this array is **5** because it has **5 values**.

---

## Method 1: Find a Built-In Array's Length with `sizeof`

This formula works when `array` is a built-in array in the current scope, where its full array type is available. It does not work after an array is passed to a function as a parameter.

### Formula

```cpp
array_length = sizeof(array) / sizeof(array[0]);
```

### Why this works

* `sizeof(array)` → total memory used by the array
* `sizeof(array[0])` → memory used by **one element**
* Dividing gives the **number of elements**

---

### Example 1: Integer Array

```cpp
#include <iostream>
using namespace std;

int main() {
    int numbers[] = {10, 20, 30, 40, 50};

    int length = sizeof(numbers) / sizeof(numbers[0]);

    cout << "Length of array: " << length;

    return 0;
}
```

### Output

```
Length of array: 5
```

---

### Example 2: Character Array

```cpp
#include <iostream>
using namespace std;

int main() {
    char vowels[] = {'a', 'e', 'i', 'o', 'u'};

    int length = sizeof(vowels) / sizeof(vowels[0]);

    cout << "Number of vowels: " << length;

    return 0;
}
```

### Output

```
Number of vowels: 5
```

---

## Method 2: Use `std::size` (C++17 and Later)

The `std::size` function returns the number of elements in a built-in array. Include `<iterator>` and compile as C++17 or later.

```cpp
#include <iostream>
#include <iterator>

int main() {
    int numbers[] = {10, 20, 30, 40, 50};
    std::cout << "Length of array: " << std::size(numbers);
    return 0;
}
```

This also requires the built-in array type to be available. If an array is passed to a function, pass its length separately or use a container such as `std::array` or `std::vector`.

## Method 3: Find the Length of a Null-Terminated Character String

### Using `strlen()` (for strings only)

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char name[] = "Yasir";

    cout << "Length of name: " << strlen(name);

    return 0;
}
```

### Output

```
Length of name: 5
```

🔹 `strlen()` counts characters **excluding** the `'\0'` (null character).

---

## Method 4: Count Elements with a Loop

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {2, 4, 6, 8, 10};
    int count = 0;

    for(int i = 0; i < 5; i++) {
        count++;
    }

    cout << "Array length: " << count;

    return 0;
}
```

⚠️ This works only when you **already know the size**.

---

## Important Note ⚠️

❌ You **cannot** find the length of an array using `sizeof` inside a function when passed as a parameter.

Example (Wrong):

```cpp
void show(int arr[]) {
    cout << sizeof(arr);   // gives size of pointer, not array
}
```

✔ Correct way: pass the size separately.

---

## Summary Table

| Method                            | Used for                                      |
| --------------------------------- | --------------------------------------------- |
| `sizeof(array)/sizeof(array[0])`  | Built-in arrays in the scope where declared   |
| `std::size(array)`                | Built-in arrays in C++17 and later            |
| `strlen()`                        | Null-terminated character strings             |
| Loop counting                     | Cases where the element count is already known |

---

## 📘 **Related Topics**

- [C++ One-Dimensional Arrays — Syntax & Examples](cpp-arrays.md)
