# Week 2, Day 4 — Promise Combinators (Implement Each)

## Topics Covered
1. [Promise Combinators — Implement Each](./01-promise-combinators.md)

## Key Takeaways

### The Four Combinators

| Combinator | Succeeds when | Fails when | Best for |
|------------|--------------|-----------|----------|
| `Promise.all` | ALL fulfill | ANY rejects | Dependent operations (all-or-nothing) |
| `Promise.allSettled` | ALWAYS | NEVER | Partial success acceptable |
| `Promise.race` | FIRST to settle | FIRST rejects | Timeout pattern |
| `Promise.any` | FIRST to fulfill | ALL reject | Redundant mirrors |

### Empty Array Behavior (Important!)
- `Promise.all([])` → `[]`
- `Promise.allSettled([])` → `[]`
- `Promise.any([])` → rejects with AggregateError
- `Promise.race([])` → **NEVER SETTLES** (pending forever!)

### Key Implementation Patterns
- Always use `Promise.resolve(p)` to handle non-promise values
- Order preservation: `results[index] = value` (not push)
- Completion tracking: counter variable
- Fail fast: call `reject(err)` on first error (auto-ignores later settlements)
- AggregateError: used by Promise.any when all reject

### Classic Use Cases
- `Promise.race([fetch(url), timeout(5000)])` — timeout pattern
- `Promise.any(servers.map(s => fetch(s)))` — redundancy
- `Promise.allSettled(uploads)` — batch with partial success
- `Promise.all([user, posts, comments])` — page load

## Practice Questions (Answer Later)
- 3 "predict the output" and "which combinator" questions
- 5 "build it" implementations (all 4 combinators + custom `someSome`)
- 5 interview Q&As

## Implementations You Should Memorize
- `myPromiseAll` — counter + fail-fast
- `myPromiseAllSettled` — counter + always resolve, never reject
- `myPromiseRace` — just attach resolve/reject to all (idempotency)
- `myPromiseAny` — opposite of all (first fulfill + AggregateError)
- `myPromiseSome(promises, n)` — custom variant

---

*Previous: [Day 3 — async/await](../day-03/summary.md)*
*Next: [Day 5 — Generators & Iterators](../day-05/summary.md)*
