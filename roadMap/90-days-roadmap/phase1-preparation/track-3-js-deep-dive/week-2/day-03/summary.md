# Week 2, Day 3 — async/await & Error Handling

## Topics Covered
1. [async/await & Error Handling](./01-async-await-error-handling.md)

## Key Takeaways
- `async` function ALWAYS returns a Promise
- `await` pauses function; code after becomes microtask
- Code BEFORE first await runs synchronously
- `await 42` still creates microtask (wraps in Promise.resolve)
- Use try/catch for async/await (cleaner than .catch)
- Sequential `await` = waste (unless operations depend on each other)
- `Promise.all(array.map(fn))` = parallel (faster for independent ops)
- `forEach` + `await` DOESN'T WAIT — use `for...of` or Promise.all

## Common Bugs Covered
- Forgot `await` (floating promise, silent failure)
- `await` inside `forEach` (doesn't wait, function returns early)
- `return promise` in try/catch (errors escape, use `return await`)
- Sequential when should be parallel (slow, wasteful)
- Parallel when should be sequential (ordering bugs)

## Implementation Patterns
- `retryAsync(fn, maxRetries, baseDelay)` — exponential backoff + jitter
- `mapAsyncWithConcurrency(array, mapper, limit)` — worker pool pattern
- Go-style error tuple: `[err, data]`
- Default value on error fallback

## Practice Questions (Answer Later)
- 6 "predict the output" and "find the bug" questions
- 2 "build it" implementations (retryAsync, mapAsyncWithConcurrency)
- 5 interview Q&As

---

*Previous: [Day 2 — Implement Promise](../day-02/summary.md)*
*Next: [Day 4 — Promise Combinators](../day-04/summary.md)*
