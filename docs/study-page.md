# Study page

Use Study page to understand a codebase or prepare for an oral exam or project defense. It builds one scroll-driven HTML page that follows the data through the code: where each value lives, how it is represented, where it is passed and what the API and hardware do with it.

```text
Use $study-page to explain my assignment for the oral exam. Cover every constant in the main file.
```

For installation and updates, use the [shared guide](installing.md). The skill's entry point is [study-page/SKILL.md](../study-page/SKILL.md).

## What the page contains

The walkthrough is always there: a sticky panel with the real source files, where each scroll step highlights a line range and explains it. The other sections are chosen per project, for example:

| Section | Purpose |
| --- | --- |
| The statement, line by line | Each requirement quoted from the assignment, linked to the code and the walkthrough. |
| Diagrams and traces | Generated SVGs and the actual numbers of one value at every stage. |
| Likely questions | Exam questions with precise answers. |
| Live changes | Edits an examiner may ask for, each built and run on a scratch copy, with screenshots. |
| Self test | Flip cards for quick recall. |

The explanations stay technical: real terms, defined where they first appear, and no analogies. Visual design comes from [Personal UI](personal-ui.md), which the skill requires. Worked examples are in [examples.md](../study-page/references/examples.md). Build mechanics are in [build.md](../study-page/references/build.md).
