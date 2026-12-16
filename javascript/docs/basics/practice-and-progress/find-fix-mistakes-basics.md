---
layout: page
title: "Find & Fix JavaScript Mistakes: Beginner Practice Exercises"
description: Sharpen your JavaScript skills by identifying and correcting common coding errors with these beginner-friendly practice exercises.
keywords: JavaScript debugging, fix JavaScript errors, beginner JavaScript practice, JavaScript exercises, coding mistakes, JavaScript syntax errors, learn JavaScript basics, JavaScript troubleshooting, JavaScript practice problems, JavaScript error correction
author: Muhammad Yasir Bhutta.
toc: toc/javascript.html
topic: "basics"
course: "javascript"
prev: /javascript/docs/basics/practice-and-progress/true-false-basics.html
next: /javascript/docs/basics/practice-and-progress/exercises-basics.html
---


## Find Fix Mistakes

### 1. Identify and fix the mistake in the following code:

**ID:** `js-fix-bs-001`

Identify and fix the mistake in the following code:

```javascript
<script>
  function greet() {
    alert("Welcome to JavaScript!"
  }
  greet();
</script>
```

**Issue to find:** The closing parenthesis and semicolon are missing from the alert statement.

**Hint:** Check the syntax of the function, especially parentheses and braces.

<details>
<summary>Show answer</summary>

```javascript
<script>
  function greet() {
    alert("Welcome to JavaScript!");
  }
  greet();
</script>
```
</details>

**Difficulty:** easy

### 2. Identify and fix the mistake in the following code:

**ID:** `js-fix-bs-002`

Identify and fix the mistake in the following code:

```javascript
<script>
  var name = prompt("What is your name?")
  alert("Hello, " + name)
</script>
```

**Issue to find:** Missing semicolons at the end of statements.

**Hint:** Always terminate statements with a semicolon in JavaScript.

<details>
<summary>Show answer</summary>

```javascript
<script>
  var name = prompt("What is your name?");
  alert("Hello, " + name);
</script>
```
</details>

**Difficulty:** easy

### 3. Identify and fix the mistake in the following code:

**ID:** `js-fix-bs-003`

Identify and fix the mistake in the following code:

```javascript
<script>
  alert(Welcome to JavaScript);
</script>
```

**Issue to find:** The string is not wrapped in quotation marks.

**Hint:** Text inside alert should be in quotes.

<details>
<summary>Show answer</summary>

```javascript
<script>
  alert("Welcome to JavaScript");
</script>
```
</details>

**Difficulty:** easy

### 4. Identify and fix the mistake in the following code:

**ID:** `js-fix-bs-004`

Identify and fix the mistake in the following code:

```javascript
<script>
  document.getElementById("message").innerHtml = "Hello World!";
</script>
```

**Issue to find:** innerHtml is incorrect; it should be <b>innerHTML</b>.

**Hint:** JavaScript property names are case-sensitive.

<details>
<summary>Show answer</summary>

```javascript
<script>
  document.getElementById("message").innerHTML = "Hello World!";
</script>
```
</details>

**Difficulty:** easy

### 5. Identify and fix the mistake in the following code:

**ID:** `js-fix-bs-005`

Identify and fix the mistake in the following code:

```javascript
<script src="script.js">
  alert("This won't work!");
</script>
```

**Issue to find:** When using the `src` attribute in the script tag, inline code inside it is ignored.

**Hint:** Avoid mixing inline script content when using the `src` attribute.

<details>
<summary>Show answer</summary>

```javascript
<script src="script.js"></script>
<!-- Or remove src and include the code inline -->
<script>
  alert("This won't work!");
</script>
```
</details>

**Difficulty:** easy

## Related Resources

- [Learn JavaScript Basics](https://yasirbhutta.github.io/javascript/docs/basics.html)
