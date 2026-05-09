# Week 1, Day 1 — Execution Context & Hoisting

## Topics Covered
1. [Execution Context & Hoisting](./01-execution-context-hoisting.md)

## Key Takeaways

### Core Concepts
- **Execution Context** = environment where code runs (GEC + FEC)
- **Call Stack** = manages contexts (push on call, pop on return)
- **Two Phases** = Creation (memory) → Execution (line-by-line)
- **Hoisting** = the behavior resulting from Creation Phase

### Hoisting Cheat Sheet
| Declaration | Hoisted? | Value before declaration |
|-------------|----------|-------------------------|
| `var` | ✅ | `undefined` |
| `let` / `const` | ✅ (in TDZ) | ReferenceError |
| Function declaration | ✅ | Full function (usable) |
| Function expression | Variable only | `undefined` (TypeError if called) |
| Arrow function | Variable only | `undefined` (TypeError if called) |
| Class | ✅ (in TDZ) | ReferenceError |

### The TDZ (Temporal Dead Zone)
- Scope begins → TDZ starts
- Declaration line → TDZ ends
- Accessing during TDZ → ReferenceError
- Prevents bugs where variables are used before definition

## Interview Questions Covered
- What is execution context?
- What is hoisting? Is it moving code to the top?
- What is the Temporal Dead Zone?
- Function declarations vs expressions in hoisting

## Practice Questions Solved
- `console.log(a); var a = 5;` → undefined
- `console.log(b); let b = 5;` → ReferenceError (TDZ)
- `foo(); function foo() {}` → works
- `bar(); var bar = function() {};` → TypeError
- Classic trap with function-scoped var shadowing → undefined
