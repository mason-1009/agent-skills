# Agent Skills

This is a collection of skills I use for agentic development, chatbots, and other large language model-based systems.

---

## Skills

### OpenCode

These skills are for use with the `opencode` agent harness. They can be adapted to other harnesses (such as the open source Pi, or inferior harnesses such as Claude Code or Codex).

- `explain-code`: Use for explanations of the current codebase.
- `humanize`: Helps to improve the quality and readability of AI-generated text.
- `pen-pr-description`: Makes concise pull request descriptions when invoked.
- `rename-session`: Renames the current `opencode` session to assist in organization.

## My approach to large language models

Large language models can be incredibly useful or incredibly harmful, and it is your choice and responsibility to use them appropriately. Here are some rules of thumb that I use for getting the most out of large language models:

- Avoid generating code you do not understand; AI is wonderful for automating the generation of code you already understand, but you are doing yourself a disservice by generating code you do not understand. Go through the friction of writing code first, and generate it when you can do so blindfolded.
- Do not use AI to sidestep understanding what you are doing. AI is a great tool for learning; use it to explain things.
- Do not generate slop. The code you generate with AI should match or exceed the quality of work you would otherwise do yourself. The same applies to writing.
- Review everything an AI system outputs. Even if code works, it can (and often will) be deficient in more than one way. Understand what your agent is doing, so you can correct it and guide its output. If you find yourself going back and forth with the agent, do the work manually.

## Frequently Asked Questions

### What is a skill?

A skill is basically a reusable prompt. When you get tired of telling the language model the same thing over and over again, you create a skill.

### Why should I use skills?

Skills are nice because they limit the amount of time you spend arguing with a sassy computer program. If you like wasting your time arguing with an entity who cannot think or feel, avoid using skills.

### Should I use *these* skills?

This is up to you. Personally, I encourage you not to use these skills; instead, you should make your own skills. This is a good idea for two reasons:

1. You learn effective prompting techniques.
2. Your skills become your own and you adapt them to suit your own needs.

Feel free to use these skills verbatim, but you should try to make your own.

### Which models should I use?

This is your choice, although I encourage you to use open-weight models along with open-source agent harnesses.

### What makes a good skill?

Language models excel at *in-context learning*; this refers to the ability of language models to adapt efficiently to tasks with explicit examples provided in context.

Ineffective prompts look like barking orders to the model. Avoid doing this.

Effective prompts show the model what good output looks like. Always lean heavily on examples.

For more information on in-context learning, see [this article by IBM on the subject](https://www.ibm.com/think/topics/in-context-learning).
