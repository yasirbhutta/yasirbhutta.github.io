---
layout: page
title: "Python Loop Control – Review Questions & Answers"
description: "Reinforce your understanding of Python loop control with review questions. Practice concepts like break and continue through thoughtful Q&A."
keywords: "Python loop review questions, break continue practice, Python Q&A, loop control statements, Python loop questions, Python revision, programming review questions, Python coding concepts"
author: "Muhammad Yasir Bhutta"
toc: toc/python.html
course: "python"
topic: "loop-control-statements"
prev: /python/lists/practice-and-progress/mini-projects-lists
next: /python/functions
show_practice_progress: true
show_mini_project: null
show_toc: true
breadcrumb: 
- title: loop-control-statements
url: /python/loop-control-statements/
---


## Review Questions

### 1. What are the differences between break, continue, and pass in while loops?

**ID:** `while-review-003`

What are the differences between break, continue, and pass in while loops?

<details>
<summary>Show answer</summary>

- break: Immediately exits the entire loop - continue: Skips the rest of current iteration and jumps to next condition check - pass: Does nothing (placeholder for empty blocks) The else clause executes only if the loop completes normally (no break).
</details>

**Example**

["break: `while True: if condition: break`", "continue: `while x > 0: x -= 1; if x%2: continue; print(x)`", "pass: `while condition: pass  # TODO: implement later`"]

**Related resources**

- [Python Loop Statements](https://docs.python.org/3/tutorial/controlflow.html#more-control-flow-tools)

### 2. What is printed when `mystery_loop()` is called? Explain why the loop terminates early.

**ID:** `while-review-004`

What is printed when `mystery_loop()` is called? Explain why the loop terminates early.

<details>
<summary>Show answer</summary>

The output will be: 5 4 3 Loop ended! The loop terminates early because of the `break` statement when x becomes 2.

The while loop normally would iterate from 5 down to 1, but the `break` statement causes an early exit when x reaches 2. This demonstrates how `break` can be used to terminate a loop before its normal completion condition is met.
</details>

**Example**

[{"code"=>"def mystery_loop():\n    x = 5\n    while x > 0:\n        print(x)\n        x -= 1\n        if x == 2:\n            break\n    print(\"Loop ended!\")\n"}, {"output"=>"5\n4\n3\nLoop ended!\n"}]

**Related resources**

- [Python break statement](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements-and-else-clauses-on-loops)

### 3. What are the loop control statements (break, continue, else) and how do they work?

**ID:** `for-review-003`

What are the loop control statements (break, continue, else) and how do they work?

<details>
<summary>Show answer</summary>

break: Immediately exits the entire loop continue: Skips the current iteration and moves to the next else: Executes after the loop completes normally (only if no break occurred) These statements help customize loop behavior and handle special cases.
</details>

**Example**

["break: `for num in nums: if num == 0: break`", "continue: `for num in nums: if num%2==0: continue`", "else: `for n in range(2,10): ... else: print('All primes checked')`"]

**Related resources**

- [Loop Control Statements](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements-and-else-clauses-on-loops)

## Related Articles

- [Python Loop Control Exercises – Practice with Code](/python/loop-control-statements/practice-and-progress/exercises-loop-control-statements)
- [Python Loop Control – Fill in the Blanks Exercise](/python/loop-control-statements/practice-and-progress/fill-blanks-loop-control-statements)
- [Python Loop Control – Find & Fix Code Errors](/python/loop-control-statements/practice-and-progress/find-fix-mistakes-loop-control-statements)

## References

[1] Python Software Foundation, “Classes,” Python Tutorial. [Online]. Available: <https://docs.python.org/3/tutorial/classes.html>.
