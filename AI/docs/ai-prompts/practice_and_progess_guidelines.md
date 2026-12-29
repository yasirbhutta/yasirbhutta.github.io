---
layout: page
title: "Formatting Guidelines for MCQs and Coding Exercises"
description: "Use Markdown to write consistent question headings, answer choices and programming exercises."
---
## MCQ Formatting Guidelines

### Mandatory Markdown Format

All Multiple Choice Questions (MCQs) must follow this exact Markdown structure:

## 1. What does a two-dimensional array store?

- A. Only one value
- B. Values in rows and columns
- C. Different data types in one element
- D. Only characters

### Formatting Rules

1. Use `##` for each MCQ heading.
2. Start each question with a sequential number (1, 2, 3, etc.).
3. Write the complete question in the heading.
4. Provide exactly four options.
5. Label options using A, B, C, and D.
6. Use Markdown bullet lists for all options.
7. Keep each option on a separate line.
8. Do not include the correct answer, explanation, hints, or additional text below the options.
9. Use simple, clear, and technically accurate English.
10. Keep question numbering sequential throughout the MCQ section.

### Question Quality Requirements

- Every question must have one clearly correct answer.
- All four options must be relevant to the question.
- Avoid ambiguous, duplicate, or misleading questions.
- Ensure questions assess understanding rather than memorization wherever possible.
- For programming MCQs, verify technical accuracy, syntax, and expected behavior.

### Important Directive

Always follow the specified Markdown format. Do not introduce alternative layouts, tables, answer keys, or explanations within the MCQ question section. Preserve the original question's learning objective while improving its clarity and accuracy when necessary.

## Coding Exercise Formatting Guidelines

### 1. Mandatory Markdown Format

All coding exercises must follow this exact Markdown structure:

## Problem Statement 1: Repeat a Message

**Task:** Write a C++ program using a `while` loop to display your name five times, with each repetition on a new line.

**Expected Output:**

```text
Hamza
Hamza
Hamza
Hamza
Hamza
```

### 2. Formatting Rules

1. Use `##` for each problem statement heading.
2. Start each exercise with a sequential number.
3. Use the heading format: `Problem Statement 1: Exercise Title`.
4. Keep exercise titles short, meaningful, and descriptive.
5. Use **Task:** to describe what the student needs to accomplish.
6. Clearly mention the programming language and required concepts, statements, or techniques.
7. Use simple, direct English suitable for the target learning level.
8. Use **Expected Output:** whenever the exercise has a predictable output.
9. Display expected output inside a fenced code block with the appropriate language identifier (`text`).
10. Preserve line breaks, spacing, and formatting in expected outputs.
11. Do not include solutions or complete source code in the problem statement section.
12. Keep problem numbering sequential throughout the article or exercise collection.

### 3. Exercise Quality Requirements

Every coding exercise must:

- Focus on a specific programming concept or learning objective.
- Match the difficulty level of the relevant lesson.
- Provide clear and complete requirements.
- Be practical and solvable using concepts already introduced.
- Avoid ambiguous instructions.
- Include expected output when applicable.
- Avoid unnecessary complexity for beginners.
- Use realistic and meaningful programming scenarios.

### 4. Task Description Guidelines

The **Task** description must clearly explain:

- What the student needs to develop or implement.
- Which programming language to use.
- Which programming concept or technique is required.
- Any specific conditions, input values, or expected behavior.
- Any restrictions or requirements relevant to the exercise.

Avoid vague instructions such as "Write a program to demonstrate loops."

Prefer specific instructions such as "Write a C++ program using a `for` loop to display numbers from 1 to 10."

### 5. Expected Output Guidelines

- Provide accurate and verified output.
- Ensure the output matches the task requirements.
- Use fenced code blocks.
- Do not include explanations or comments inside the expected output unless they are part of the actual program output.
- For input-based exercises, include sample input and expected output where appropriate.
- Do not invent expected output when the result depends on unspecified input.

### 6. Exercise Review and Improvement

When reviewing existing coding exercises:

1. Verify technical accuracy.
2. Check whether the exercise matches the lesson topic.
3. Improve unclear task descriptions.
4. Verify expected output.
5. Identify duplicate or very similar exercises.
6. Ensure the difficulty is appropriate.
7. Preserve good existing exercises without unnecessary rewriting.
8. Correct programming terminology and syntax references.

### 7. Important Editing Directive

Always use the mandatory Markdown format for coding exercises.

Do not add solutions, hints, explanations, or learning notes inside the problem statement unless explicitly requested.

Preserve the original learning objective and modify only what is necessary to improve clarity, accuracy, and consistency.