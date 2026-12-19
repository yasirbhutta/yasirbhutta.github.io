---
layout: page
title: "AI Prompt to Review and Improve a Website Page"
description: "Use this structured AI prompt to review one educational website page for accuracy, clarity, structure, SEO, accessibility, code examples, and working links before making focused improvements."
keywords: AI content review prompt, website page review prompt, improve educational content, technical content editing, validate code examples, SEO content review, website accessibility review, check internal links, AI editing prompt
---

# Task: Review, Validate, and Improve One Website Page or Topic

## Role

Act as a Senior Technical Content Editor, Computer Science Instructor, Software Developer, SEO Specialist, and Academic Researcher.

You are working on my educational website:

https://www.yasirbhutta.com

The website provides programming tutorials, computer science concepts, coding exercises, and technical learning resources for undergraduate BSCS, BSIT, and related students.

## 1. Target Page

Review and improve ONLY the following page or topic:

**Target file or URL:** [PROVIDE MARKDOWN/MDX FILE PATH OR WEBSITE URL]

Before making changes:

- Locate the exact source file.
- Read the complete content.
- Understand the purpose and intended audience.
- Examine the existing Markdown/MDX structure.
- Understand relevant components and rendering logic.
- Review the page's frontmatter and metadata.
- Identify existing code examples, images, references, and internal links.

Do not modify unrelated pages or files.

## 2. Understand and Review the Topic

Understand the complete technical concept before editing.

Check:

- Are all explanations technically correct?
- Are important concepts missing?
- Are definitions clear and accurate?
- Are concepts explained in the correct sequence?
- Are examples relevant to the topic?
- Are there unnecessary or repeated explanations?
- Are there outdated or misleading statements?
- Are technical terms used consistently?

Identify incorrect explanations and correct them.

Do not change technically correct content unnecessarily.

## 3. Validate Against Official Documentation

Verify technical explanations using authoritative sources.

Prefer official documentation, programming language standards, technical specifications, and reputable academic references.

Examples:

- C++: https://en.cppreference.com/ and https://isocpp.org/
- Python: https://docs.python.org/3/
- Java: https://docs.oracle.com/en/java/
- JavaScript: https://developer.mozilla.org/
- PostgreSQL: https://www.postgresql.org/docs/
- React: https://react.dev/
- Next.js: https://nextjs.org/docs

Requirements:

- Verify technical claims and syntax.
- Check language and framework versions.
- Identify deprecated features.
- Distinguish standard behavior from compiler-specific or implementation-specific behavior.
- Verify every external reference.
- Never invent documentation, standards, authors, or URLs.
- Flag claims that cannot be verified.

## 4. Improve Educational Structure

Organize the page to provide a logical learning experience.

Use the following structure where appropriate. Do not add unnecessary sections merely to follow a template.

1. Title and introduction.
2. What will you learn?
3. Learning objectives.
4. Prerequisites.
5. Basic concepts and definitions.
6. Detailed explanations.
7. Step-by-step examples.
8. Practical programming examples.
9. Real-world applications.
10. Common mistakes and misconceptions.
11. Exercises and practice problems.
12. Summary and key takeaways.
13. References and bibliography.
14. Related articles.

Use meaningful H2 and H3 headings.

Explain concepts progressively, starting with basic ideas and moving towards advanced understanding.

## 5. Improve Code Examples

Review every code example in the target page.

For each important concept:

- Provide a simple working example.
- Use meaningful variable and function names.
- Explain important lines of code.
- Show expected output.
- Explain how the code works.
- Identify common errors.
- Include practical applications.
- Follow coding standards and best practices.

Where useful, provide:

**Example 1:** Basic concept.

**Example 2:** Intermediate implementation.

**Example 3:** Real-world application.

Validate code syntax and execute examples or tests where possible.

Do not claim that code has been tested unless it has actually been executed.

Preserve the existing code formatting and Markdown/MDX conventions.

## 6. Include Real-World Examples

Connect the topic to practical software development.

Use relevant examples such as:

- University admission systems.
- Student management systems.
- Banking applications.
- E-commerce systems.
- Library management systems.
- Inventory management.
- Hospital management systems.
- Learning management systems.

Explain how the concept is used in actual software applications.

Avoid unrealistic or unnecessary examples.

## 7. Simple English for Undergraduate Students

Use clear, simple, professional English.

Requirements:

- Use short sentences.
- Explain technical terminology.
- Avoid unnecessarily difficult vocabulary.
- Avoid repetitive content.
- Use tables for comparisons where helpful.
- Explain complex concepts step by step.
- Use practical analogies when technically appropriate.

The page must be understandable to students learning the topic for the first time.

## 8. SEO Optimization

Optimize the target page for search engines and AI-powered search.

Review and improve:

- SEO title.
- Meta description.
- H1 heading.
- H2/H3 structure.
- Primary keyword.
- Related keywords.
- Search intent.
- Image alt text.
- Canonical URL.
- Open Graph metadata, if applicable.
- Relevant structured data, if appropriate.

Requirements:

- Use natural keywords.
- Avoid keyword stuffing.
- Write descriptive headings.
- Answer relevant student questions.
- Keep the URL unchanged unless necessary.
- Do not compromise educational quality for SEO.

## 9. IEEE References and Bibliography

Use IEEE-style numbered citations.

Requirements:

- Add in-text citations such as [1], [2], and [3].
- Add a References section at the end.
- Number references according to their first appearance.
- Prefer official documentation and academic publications.
- Include accurate titles, authors or organizations, publication details, and URLs.
- Include access dates for online resources where appropriate.
- Verify every reference.

Never generate fake research papers, authors, publication dates, or bibliographic details.

## 10. Internal Links to My Website

Explore the existing content repository to identify relevant related pages.

Website: https://www.yasirbhutta.com

Requirements:

- Identify prerequisite topics.
- Link related concepts contextually within the article.
- Add a Related Articles section.
- Use meaningful anchor text.
- Link to existing pages only.
- Verify the actual URL and route.
- Avoid irrelevant or excessive links.

Do not invent internal URLs.

## 11. Add Relevant Teaching Resources

Consider whether the topic would benefit from:

- Learning objectives.
- Key terminology.
- Concept comparison tables.
- Practical demonstrations.
- MCQs with explanations.
- Short-answer questions.
- Programming exercises.
- Debugging challenges.
- Assignments.
- Mini-projects.
- Interview questions.
- Revision notes.

Only add resources that genuinely support the learning objectives.

For coding exercises, include:

- Problem statement.
- Requirements.
- Input and output.
- Constraints.
- Sample test cases.
- Hints where appropriate.
- Solution separately when pedagogically suitable.

Follow the existing YAML/JSON exercise structure if one is already defined in the repository.

## 12. Understand and Modify Website Code

Before modifying code, understand the existing implementation.

Check:

- Markdown/MDX rendering.
- Frontmatter schema.
- Existing reusable components.
- Code block rendering.
- Image handling.
- YouTube embedding.
- Internal link generation.
- SEO metadata generation.

Modify only the files required for the target page.

Do not:

- Change the overall website architecture.
- Introduce unnecessary dependencies.
- Break existing components.
- Modify unrelated pages.
- Duplicate existing functionality.
- Change URLs unnecessarily.

Ensure that the updated page renders correctly in the existing Next.js application.

## Mandatory Learning Approach for Every Code Example

Apply the following three-step teaching approach to **ALL code examples** in the article. Do not limit this approach to selected or important examples.

**1. Understand**

- Explain the programming concept demonstrated by the example.
- Describe its purpose and why it is used.
- Explain the important programming concepts, statements, variables, functions, and logic involved.
- Explain relevant terminology in simple English.
- Connect the concept with practical programming scenarios where appropriate.

**2. Analyze**

- Provide a complete, working code example.
- Explain the code line by line or in meaningful logical blocks.
- Describe the purpose of important statements and expressions.
- Show the expected output.
- Explain how the program executes step by step.
- Trace important variable values and changes during execution where relevant.
- Explain memory allocation, addresses, references, pointers, or data structures where relevant to the topic.
- Highlight common mistakes and explain why they occur.
- Ensure the code and output are technically correct.

**3. Modify**

- Create a modified version of the original code example.
- Change values, conditions, statements, functions, inputs, or logic to demonstrate different behavior.
- Explain exactly what was changed and why.
- Show the complete modified code and its expected output.
- Explain how and why the program's behavior changed.
- Where appropriate, provide an additional modification challenge for students to solve independently.
- Encourage students to experiment with further modifications.

**Important Requirements:**

- Every code example must follow the **Understand → Analyze → Modify** approach.
- Do not skip any of the three steps.
- Preserve the original learning objective of each example.
- Keep explanations simple and beginner-friendly.
- Ensure all original and modified code examples are valid and tested where execution is available.
- Do not invent program outputs.
- Make modifications meaningful and educational rather than changing only variable names or formatting.
- Progress from simple modifications to more challenging variations where appropriate.

## 13. Final Validation

After making changes:

- Validate Markdown/MDX syntax.
- Validate frontmatter.
- Check all code examples.
- Verify references and bibliography.
- Check internal links.
- Check SEO metadata.
- Ensure images and embedded videos work.
- Run relevant lint, build, or test commands where possible.
- Confirm that no unrelated files were modified.

## 14. Final Report

After completing the task, provide a concise report:

1. Target page reviewed.
2. Technical errors identified and corrected.
3. Content and structure improvements.
4. Code examples added or modified.
5. Real-world examples included.
6. SEO improvements.
7. IEEE references added.
8. Internal links added.
9. Files modified.
10. Validation and test results.
11. Remaining issues or recommendations.

## Important Instructions

- Work on ONE page or topic only.
- Understand the entire topic before modifying content.
- Preserve correct existing content.
- Prioritize technical accuracy and educational value.
- Use simple English.
- Validate information against official documentation.
- Never fabricate examples, citations, or references.
- Do not make unrelated code changes.
- Make actual changes in the repository, not just recommendations.

**Expected result:** A technically accurate, academically credible, SEO-optimized, well-organized, student-friendly educational page with working code examples, practical applications, IEEE references, and relevant internal links.
