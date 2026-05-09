# Week 1, Day 2 — Closures

## Topics Covered
1. [Closures (Deep)](./01-closures.md)

## Key Takeaways
- Closure = function + captured references to its lexical environment
- "Backpack" mental model — function packs variable references when created
- Captured variables survive outer function's return (not garbage collected)
- Enable: data privacy, function factories, partial application, module pattern
- Classic bug: `var` in loops shares same binding (fix with `let` or IIFE)

## Practice Questions (Answer Later)
- 4 "predict the output" questions
- 3 "build it" implementations (once, memoize, counter factory)
- 4 interview Q&As to write in your own words

## Implementation Patterns to Memorize
- `once()` — closure with `called` flag
- `memoize()` — closure with cache Map
- `createCounter()` — closure with private `count`
- `usePrevious` pattern — closure holding previous value

## Format
This file is structured as:
1. Concepts (read and understand)
2. Practice questions (try yourself)
3. "My Answers" section at the bottom (verify after trying)

---

*Previous: [Day 1 — Execution Context & Hoisting](../day-01/summary.md)*
