# Week 1, Day 3 — The `this` Keyword

## Topics Covered
1. [The `this` Keyword — All Rules](./01-this-keyword.md)

## Key Takeaways
- `this` = determined by HOW a function is called, NOT where it's defined
- 4 binding rules (priority order):
  1. `new` binding (highest)
  2. Explicit binding (call/apply/bind)
  3. Implicit binding (obj.method())
  4. Default binding (lowest — global/undefined)
- Arrow functions = lexical `this` (inherit from outer scope, ignore all 4 rules)
- call/apply execute immediately, bind returns new function

## Practice Questions (Answer Later)
- 5 "predict the output" questions
- 2 "build it" implementations (myBind, myCall/myApply polyfills)
- 5 interview Q&As to write in your own words

## Implementation Patterns to Memorize
- `myBind` — returns new function using apply
- `myCall` — attach as method via Symbol, call, delete
- `myApply` — same as myCall but accepts args array

## Common Traps Covered
- Method extracted to variable → loses `this`
- `setTimeout(obj.method)` → loses `this`
- Arrow as method → `this` is outer scope, not object
- forEach callback → default `this` (undefined)

---

*Previous: [Day 2 — Closures](../day-02/summary.md)*
