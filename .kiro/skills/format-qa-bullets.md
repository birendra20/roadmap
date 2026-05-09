---
name: Format QA Bullets
description: Converts long paragraph-style Interview Q&A answers into structured bullet points without deleting any content.
---

# Format Q&A Answers as Bullet Points

When this skill is invoked on a file, reformat all Interview Q&A "Ideal Answer" sections from paragraphs into structured bullet points.

## What to Do

- Convert long paragraph-style "Ideal Answer" blocks into structured bullet points
- Break each concept into its own bullet
- Use nested bullets for sub-points, examples, or lists within a concept
- Bold key terms (e.g., `**Creation Phase**`, `**`var`**`)
- Use `—` (em dash) to separate a term from its explanation on the same bullet
- Keep all original content — do NOT delete, summarize, or rephrase anything

## Structure Pattern

```markdown
**Q: [question]**

**Ideal Answer:**

- [Main point 1]
- [Sub-detail of point 1]:
  - [Item a]
  - [Item b]
- [Main point 2]
  - [Supporting detail]
- [Main point 3]
```

## Rules

- STRICTLY NEVER delete any content — only restructure
- NEVER change wording — keep the original phrasing intact
- Remove surrounding quotes (`"..."`) from the answer text when converting to bullets
- Each distinct idea or sentence becomes its own bullet
- Group related sub-points under their parent with indentation
- If the answer has a "what it is" + "how it works" + "why it matters" flow, preserve that order in the bullets
- Code references stay inline with backticks (e.g., `var`, `let`, `const`)

## Example

**Before (paragraph):**
```markdown
**Ideal Answer:**

"Hoisting is commonly misunderstood as physically moving declarations to the top of the file, but that's not what happens. What actually happens is that during the Creation Phase of an execution context — before any code runs — the JS engine scans for declarations and allocates memory for them. By the time code executes, these declarations are already in memory."
```

**After (bullets):**
```markdown
**Ideal Answer:**

- Hoisting is commonly misunderstood as physically moving declarations to the top — that's NOT what happens
- What actually happens:
  - During the **Creation Phase** of an execution context (before any code runs), the JS engine scans for declarations and allocates memory for them
  - By the time code executes, these declarations are already in memory
```
