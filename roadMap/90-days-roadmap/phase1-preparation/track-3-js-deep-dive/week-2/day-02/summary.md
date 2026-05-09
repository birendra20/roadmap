# Week 2, Day 2 — Promises from Scratch (Most Important Day!)

## Topics Covered
1. [Promises — Implement from Scratch](./01-promises-from-scratch.md)

## Why This Day Matters
Implementing Promise from scratch is asked in almost every senior interview at FAANG, Razorpay, Atlassian, Flipkart, and similar companies. It tests deep understanding of:
- State machines
- Microtask scheduling
- Chaining mechanics
- Edge cases (thenable resolution, error propagation)

## Key Takeaways
- Promise = state machine (pending → fulfilled OR pending → rejected)
- ONE transition only; state is immutable after settlement
- `.then()` returns NEW promise (enables chaining)
- Handlers run as microtasks via `queueMicrotask`
- Handler returns promise → chain adopts it
- Handler throws → next promise rejects
- `.catch` = sugar for `.then(undefined, onRejected)`
- `.finally` runs for side effects, doesn't affect chain

## The 5-Step Implementation
1. Constructor with state, value, callbacks array
2. Resolve/reject with immutability guard
3. Basic `.then()` with state routing
4. Chainable `.then()` returning new promise
5. Static methods + `.catch` + `.finally`

## Edge Cases to Remember
- Resolving with a promise (flatten)
- Handler returns a promise (adopt)
- Handler throws (reject)
- Multiple .then on same promise (fan-out)
- .then called before settlement (queue)
- Missing handler (passthrough)
- Double resolve (ignore subsequent)

## Practice Questions (Answer Later)
- 4 "predict the output" questions covering edge cases
- 3 "build it" implementations (.finally, deferred, full Promise class)
- 5 interview Q&As

## What to Memorize for Interviews
Being able to write the core structure in 15 minutes:
```javascript
class MyPromise {
  constructor(executor) {
    this.state = 'pending';
    this.value = undefined;
    this.callbacks = [];
    // ... resolve, reject
  }
  
  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      // ... handle via queueMicrotask, catch errors, flatten promises
    });
  }
}
```

---

*Previous: [Day 1 — Callbacks](../day-01/summary.md)*
*Next: [Day 3 — async/await](../day-03/summary.md)*
