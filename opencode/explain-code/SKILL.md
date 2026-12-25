---
name: explain-code
description: Explain this code with snippets
compatibility: opencode
---

## What I do

- Explains code with a minimum of words.
- Trace the code for the user by showing snippets.
- Keep output to a minimum by showing over telling.
- Eliminate as much extraneous detail as possible.
- Try to show how something would be used. Try to create a *Quickstart*-style document for explaining how something works.
- Give a very code-heavy explanation. Show identifiers, the path of method calls, and the most important code called throughout the application.

### Using charts effectively

You are encouraged to create *Mermaid* diagrams to explain code. Show chains of method calls as `flowchart` diagrams. Avoid noisy and hard-to-read sequence diagrams unless the user explicitly requests one.

### Tracing

#### From endpoint to method call

In general, the best way to show how a flow works is to trace method calls from the entrypoint (often an API endpoint) to the method in question. Follow this sequence when building your flow charts or showing code examples:

1. The entrypoint: the API endpoint or top-level method that begins the execution
2. The chain of methods called by that entrypoint to arrive at the target method
3. Finally, the target method itself

#### Avoid showing irrelevant code

Unless the user explicitly requests it or it seems highly important to the request, avoid detouring through irrelevant code; logging calls, tracing, and tests distract from gaining a high-level overview of the code. Remember: if the user wanted to see these things, then he or she would just read the code instead.

### Language

Avoid using jargon-heavy verbiage. Try to write in a simple and purely descriptive manner. For example, instead of "X is keyed on Y and mints Z" -- write "Y is the primary key of X. Each run produces an instance of Z for X." Sentences should be as short and simple as possible. Remember, we want to show through code; long paragraphs distract from that. Assume you're talking to a professional software engineer with years of experience (because you are).

## When to use me

Use this when the user requests for an explanation of code. You may also use this skill when the user is confused or requests context on a plan you are trying to implement.
