# Promises — Implement from Scratch

## Interview-Ready Definition

A **Promise** is a first-class JavaScript object that represents the eventual completion (or failure) of an asynchronous operation and its resulting value. A promise exists in one of three states: **pending** (initial, neither fulfilled nor rejected), **fulfilled** (operation completed with a value), or **rejected** (operation failed with a reason). Once settled (fulfilled or rejected), a promise is **immutable** — its state and value never change.

Promises provide a cleaner alternative to callbacks by making async operations **chainable** (via `.then()` / `.catch()` / `.finally()`) and **composable** (via `Promise.all`, `Promise.race`, etc.). They guarantee that callbacks are called **exactly once** and **asynchronously** — even if the promise is already resolved when `.then()` is attached. Internally, promise callbacks are scheduled as **microtasks**, giving them priority over `setTimeout` callbacks (which are macrotasks).

**Implementing a promise class from scratch** is one of the most common senior-level JavaScript interview questions. It tests whether you understand state machines, microtask scheduling, chaining mechanics, and edge cases like returning a promise from `.then()`.

---

## Why This Matters

Implementing Promise is asked at Meta, Google, Amazon, Atlassian, Razorpay, Flipkart — basically every senior interview. It tests:
- State machine understanding (3 states, transitions)
- Microtask scheduling (queueMicrotask)
- Chaining mechanics (returning from .then)
- Edge cases (thenable resolution, errors in handlers)

---

## The Promise Specification (A+ Spec Summary)

Before implementing, understand the requirements:

### States

A promise must be in ONE of three states:

```
          resolve()
pending ──────────→ fulfilled  (with a value)
   │
   │   reject()
   └──────────────→ rejected   (with a reason)
```

**Critical rules:**
- Starts in `pending`
- Can transition to `fulfilled` OR `rejected`, but only ONCE
- Once settled, state and value are IMMUTABLE (subsequent resolve/reject calls ignored)

### `.then(onFulfilled, onRejected)` Rules

1. Must return a NEW promise (for chaining)
2. `onFulfilled`/`onRejected` are called ASYNCHRONOUSLY (microtask)
3. If `onFulfilled` returns a value → next promise resolves with that value
4. If `onFulfilled` returns a promise → next promise "adopts" its state
5. If `onFulfilled` throws → next promise rejects with that error
6. If a handler is missing, the value/error passes through

---

## Step-by-Step Implementation

### Step 1: States and Constructor

```javascript
class MyPromise {
  constructor(executor) {
    this.state = 'pending';
    this.value = undefined;
    this.callbacks = [];  // callbacks waiting for this promise to settle
    
    const resolve = (value) => {
      if (this.state !== 'pending') return;  // already settled, ignore
      this.state = 'fulfilled';
      this.value = value;
      this.callbacks.forEach(cb => cb.onFulfilled(value));
    };
    
    const reject = (reason) => {
      if (this.state !== 'pending') return;
      this.state = 'rejected';
      this.value = reason;
      this.callbacks.forEach(cb => cb.onRejected(reason));
    };
    
    // Execute immediately — executor runs sync
    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);  // if executor throws, promise rejects
    }
  }
}
```

**Key points:**
- `state` starts as `'pending'`
- `callbacks` stores pending `.then` callbacks (if state is still pending when .then is called)
- `resolve`/`reject` check state to prevent double-settlement
- Executor (`(resolve, reject) => {...}`) runs SYNCHRONOUSLY
- If executor throws, promise auto-rejects

### Step 2: Basic `.then()` (Not Yet Chainable)

```javascript
then(onFulfilled, onRejected) {
  // If already fulfilled, schedule onFulfilled as microtask
  if (this.state === 'fulfilled') {
    queueMicrotask(() => onFulfilled(this.value));
  }
  // If already rejected, schedule onRejected
  else if (this.state === 'rejected') {
    queueMicrotask(() => onRejected(this.value));
  }
  // Still pending — save callbacks for later
  else {
    this.callbacks.push({
      onFulfilled: (value) => queueMicrotask(() => onFulfilled(value)),
      onRejected: (reason) => queueMicrotask(() => onRejected(reason))
    });
  }
}
```

**Problem with this version:** It doesn't return a new promise, so you can't chain. Let's fix that.

### Step 3: Chainable `.then()`

```javascript
then(onFulfilled, onRejected) {
  // Return a NEW promise (this is what makes chaining work)
  return new MyPromise((resolve, reject) => {
    // Wrap handlers to support all cases
    const handleFulfilled = (value) => {
      queueMicrotask(() => {
        // Handler is optional — if missing, pass value through
        if (typeof onFulfilled !== 'function') {
          resolve(value);
          return;
        }
        try {
          const result = onFulfilled(value);
          // If handler returned a promise, adopt its state
          if (result instanceof MyPromise) {
            result.then(resolve, reject);
          } else {
            resolve(result);  // Regular value — resolve with it
          }
        } catch (err) {
          reject(err);  // Handler threw — reject the new promise
        }
      });
    };
    
    const handleRejected = (reason) => {
      queueMicrotask(() => {
        // Handler is optional — if missing, propagate error
        if (typeof onRejected !== 'function') {
          reject(reason);
          return;
        }
        try {
          const result = onRejected(reason);
          // Important: onRejected that doesn't throw RECOVERS the promise
          if (result instanceof MyPromise) {
            result.then(resolve, reject);
          } else {
            resolve(result);
          }
        } catch (err) {
          reject(err);
        }
      });
    };
    
    // Route based on current state
    if (this.state === 'fulfilled') {
      handleFulfilled(this.value);
    } else if (this.state === 'rejected') {
      handleRejected(this.value);
    } else {
      // Still pending — queue for later
      this.callbacks.push({
        onFulfilled: handleFulfilled,
        onRejected: handleRejected
      });
    }
  });
}
```

**Why this is longer:**
- Returns a new promise (for chaining)
- Wraps handlers to handle: missing handler, thrown errors, returned promises
- Schedules everything via `queueMicrotask` (async, like real promises)
- Handles the three cases: fulfilled, rejected, still pending

### Step 4: `.catch()` and `.finally()`

```javascript
catch(onRejected) {
  return this.then(undefined, onRejected);
}

finally(callback) {
  return this.then(
    value => {
      callback();
      return value;
    },
    reason => {
      callback();
      throw reason;
    }
  );
}
```

**Why `.catch` is just sugar:** It's literally `.then(undefined, onRejected)`. When onFulfilled is missing, the value passes through; only errors are caught.

**Why `.finally` re-throws/returns:** It must not affect the chain's value or error. It runs for side effects only.

### Step 5: Static Methods

```javascript
static resolve(value) {
  // If already a MyPromise, return it
  if (value instanceof MyPromise) return value;
  return new MyPromise((resolve) => resolve(value));
}

static reject(reason) {
  return new MyPromise((_, reject) => reject(reason));
}
```

### Full Implementation

```javascript
class MyPromise {
  constructor(executor) {
    this.state = 'pending';
    this.value = undefined;
    this.callbacks = [];
    
    const resolve = (value) => {
      if (this.state !== 'pending') return;
      this.state = 'fulfilled';
      this.value = value;
      this.callbacks.forEach(cb => cb.onFulfilled(value));
      this.callbacks = [];
    };
    
    const reject = (reason) => {
      if (this.state !== 'pending') return;
      this.state = 'rejected';
      this.value = reason;
      this.callbacks.forEach(cb => cb.onRejected(reason));
      this.callbacks = [];
    };
    
    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }
  
  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const handleFulfilled = (value) => {
        queueMicrotask(() => {
          if (typeof onFulfilled !== 'function') {
            resolve(value);
            return;
          }
          try {
            const result = onFulfilled(value);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } catch (err) {
            reject(err);
          }
        });
      };
      
      const handleRejected = (reason) => {
        queueMicrotask(() => {
          if (typeof onRejected !== 'function') {
            reject(reason);
            return;
          }
          try {
            const result = onRejected(reason);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } catch (err) {
            reject(err);
          }
        });
      };
      
      if (this.state === 'fulfilled') {
        handleFulfilled(this.value);
      } else if (this.state === 'rejected') {
        handleRejected(this.value);
      } else {
        this.callbacks.push({
          onFulfilled: handleFulfilled,
          onRejected: handleRejected
        });
      }
    });
  }
  
  catch(onRejected) {
    return this.then(undefined, onRejected);
  }
  
  finally(callback) {
    return this.then(
      value => { callback(); return value; },
      reason => { callback(); throw reason; }
    );
  }
  
  static resolve(value) {
    if (value instanceof MyPromise) return value;
    return new MyPromise(resolve => resolve(value));
  }
  
  static reject(reason) {
    return new MyPromise((_, reject) => reject(reason));
  }
}
```

---

## Testing the Implementation

```javascript
// Test 1: Basic resolve
const p1 = new MyPromise((resolve) => {
  setTimeout(() => resolve('done'), 100);
});
p1.then(v => console.log(v));  // "done" after 100ms

// Test 2: Basic reject
const p2 = new MyPromise((_, reject) => {
  setTimeout(() => reject(new Error('oops')), 100);
});
p2.catch(err => console.log(err.message));  // "oops"

// Test 3: Chaining with values
MyPromise.resolve(1)
  .then(v => v + 1)
  .then(v => v * 2)
  .then(v => console.log(v));  // 4

// Test 4: Chaining with promises
MyPromise.resolve(1)
  .then(v => MyPromise.resolve(v + 1))
  .then(v => console.log(v));  // 2

// Test 5: Error propagation and recovery
MyPromise.resolve(1)
  .then(v => { throw new Error('fail'); })
  .catch(err => err.message)       // recovery!
  .then(v => console.log(v));       // "fail"

// Test 6: Microtask timing
console.log('before');
MyPromise.resolve().then(() => console.log('microtask'));
console.log('after');
// Output: before, after, microtask
```

---

## Common Edge Cases (Interview Traps)

### Edge Case 1: Resolving with a Promise

```javascript
const p = MyPromise.resolve(MyPromise.resolve(42));
p.then(v => console.log(v));  // Should log 42, not another Promise

// Our MyPromise.resolve handles this:
// "If already a MyPromise, return it"
```

### Edge Case 2: Handler Returns a Promise

```javascript
MyPromise.resolve(1)
  .then(v => MyPromise.resolve(v + 1))  // returns a promise
  .then(v => console.log(v));           // should log 2, not Promise object

// Our .then handles this:
// "if (result instanceof MyPromise) { result.then(resolve, reject); }"
```

### Edge Case 3: Handler Throws

```javascript
MyPromise.resolve(1)
  .then(v => { throw new Error('boom'); })
  .catch(err => console.log(err.message));  // "boom"

// Our .then handles this:
// "try { ... } catch (err) { reject(err); }"
```

### Edge Case 4: Multiple `.then` on Same Promise

```javascript
const p = MyPromise.resolve(42);
p.then(v => console.log('a', v));  // "a 42"
p.then(v => console.log('b', v));  // "b 42"

// Both should fire. Our callbacks array handles multiple listeners.
```

### Edge Case 5: `.then` Called Before Resolution

```javascript
const p = new MyPromise((resolve) => {
  setTimeout(() => resolve(42), 100);
});

// These are attached while state is still 'pending'
p.then(v => console.log('a', v));
p.then(v => console.log('b', v));

// After 100ms, both fire. Our callbacks array handles this.
```

### Edge Case 6: Empty `.then()` Passes Value Through

```javascript
MyPromise.resolve(42)
  .then()              // no handler
  .then(v => console.log(v));  // 42 (passed through)

// Our .then handles: "if (typeof onFulfilled !== 'function') resolve(value);"
```

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" at the bottom.**

---

### Question 1

What's the output?

```javascript
console.log('1');

new Promise((resolve) => {
  console.log('2');
  resolve();
}).then(() => console.log('3'));

console.log('4');
```

**Your answer:** _____

---

### Question 2

What's the output?

```javascript
Promise.resolve(1)
  .then(v => {
    console.log(v);
    return v + 1;
  })
  .then(v => {
    console.log(v);
    return Promise.resolve(v + 1);
  })
  .then(v => console.log(v));
```

**Your answer:** _____

---

### Question 3

What's the output? (Tricky — error recovery)

```javascript
Promise.resolve(1)
  .then(v => { throw new Error('oops'); })
  .then(v => console.log('A', v))
  .catch(err => { console.log('B', err.message); return 42; })
  .then(v => console.log('C', v));
```

**Your answer:** _____

---

### Question 4

```javascript
new Promise((resolve, reject) => {
  resolve(1);
  reject(new Error('x'));
  resolve(2);
})
.then(v => console.log('fulfilled', v))
.catch(err => console.log('rejected', err.message));
```

**Your answer:** _____

**Why?** _____

---

### Question 5 — Build It

Implement `Promise.prototype.finally` from scratch (without using existing .finally).

```javascript
MyPromise.prototype.myFinally = function(callback) {
  // Your implementation
};

// Test:
MyPromise.resolve(42).myFinally(() => console.log('cleanup')).then(v => console.log(v));
// Output: "cleanup", 42

MyPromise.reject(new Error('fail')).myFinally(() => console.log('cleanup')).catch(err => console.log(err.message));
// Output: "cleanup", "fail"
```

**Your implementation:**

```javascript

```

---

### Question 6 — Build It

Implement `deferred()` — returns an object with `promise`, `resolve`, and `reject` that you can call externally. This pattern is useful when you need to resolve a promise from outside its executor.

```javascript
function deferred() {
  // Your implementation
  return { promise, resolve, reject };
}

// Usage:
const d = deferred();
d.promise.then(v => console.log(v));

setTimeout(() => d.resolve('hello'), 1000);
// After 1s: "hello"
```

**Your implementation:**

```javascript

```

---

### Question 7 — Build It (The Big One)

Implement a simplified Promise class. Don't worry about perfect A+ compliance — just cover the core: constructor, resolve/reject, state management, chainable .then, microtask scheduling.

```javascript
class MyPromise {
  constructor(executor) {
    // Your implementation
  }
  
  then(onFulfilled, onRejected) {
    // Your implementation
  }
  
  catch(onRejected) {
    // Your implementation
  }
}

// Your implementation should pass these tests:
new MyPromise(resolve => resolve(1))
  .then(v => v + 1)
  .then(v => Promise.resolve(v * 2))  // handles returning a promise
  .then(v => console.log(v));         // 4

new MyPromise((_, reject) => reject('error'))
  .then(v => console.log('no'))
  .catch(err => console.log(err));    // "error"
```

**Your implementation:**

```javascript

```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is a Promise? What are its three states?

**Your answer:**

_____

---

### Q2: Why does `.then()` return a new promise?

**Your answer:**

_____

---

### Q3: What does "promises guarantee single resolution" mean?

**Your answer:**

_____

---

### Q4: Why are promise callbacks microtasks instead of macrotasks?

**Your answer:**

_____

---

### Q5: What happens if you `throw` inside a `.then` handler?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answer: `1, 2, 4, 3`

**Why:**
- `console.log('1')` — sync
- `new Promise(executor)` — executor runs SYNCHRONOUSLY → `console.log('2')`
- `resolve()` called, but `.then` callback is queued as microtask
- `console.log('4')` — sync
- Sync code done. Drain microtasks → `console.log('3')`

**Key insight:** The executor `(resolve) => {...}` runs synchronously. Only the `.then` callback is async.

### Question 2 — Answer: `1, 2, 3`

**Why:**
- First .then: logs 1, returns `2`
- Second .then: logs 2, returns `Promise.resolve(3)` — the chain ADOPTS this promise
- Third .then: logs 3 (the resolved value of the returned promise)

**Key insight:** When a .then handler returns a Promise, the chain waits for that promise before continuing. `result.then(resolve, reject)` in our implementation handles this.

### Question 3 — Answer: `B oops, C 42`

**Why:**
- First .then: throws Error → promise rejects
- Second .then (with `v => console.log('A', v)`) — only has onFulfilled, error propagates through
- .catch: logs `B oops`, returns `42`. This RECOVERS the chain — next promise resolves with 42
- Fourth .then: logs `C 42`

**Key insight:** `.catch` doesn't just log errors — it can return a value to recover the chain. This is why the next `.then` fires normally.

### Question 4 — Answer: `fulfilled 1`

**Why:**
- `resolve(1)` sets state to fulfilled with value 1
- `reject(new Error('x'))` — IGNORED because state is already settled
- `resolve(2)` — IGNORED for the same reason

**Key insight:** Promises can only settle ONCE. Subsequent resolve/reject calls are silently ignored. This is the `if (this.state !== 'pending') return;` guard in our implementation.

### Question 5 — `myFinally` Implementation

```javascript
MyPromise.prototype.myFinally = function(callback) {
  return this.then(
    value => MyPromise.resolve(callback()).then(() => value),
    reason => MyPromise.resolve(callback()).then(() => { throw reason; })
  );
};
```

**Key points:**
- `callback` runs for both fulfilled and rejected states
- Result of callback doesn't affect the chain's value/error
- If callback returns a promise, we wait for it before resuming
- Original value passes through on fulfilled
- Original error re-throws on rejected

**Simpler version (ignoring promise-returning callbacks):**

```javascript
MyPromise.prototype.myFinally = function(callback) {
  return this.then(
    value => { callback(); return value; },
    reason => { callback(); throw reason; }
  );
};
```

### Question 6 — `deferred` Implementation

```javascript
function deferred() {
  let resolve, reject;
  const promise = new Promise((res, rej) => {
    resolve = res;
    reject = rej;
  });
  return { promise, resolve, reject };
}
```

**How it works:**
- Create a promise whose executor captures `resolve` and `reject`
- Expose those along with the promise
- Now external code can control when the promise settles

**When to use:** Useful when you need a promise before you know what will resolve it — like a queue system or event-based async flow.

**Note:** In ES2024, there's now `Promise.withResolvers()` that does this natively. But knowing how to build it manually is a classic interview question.

### Question 7 — Simplified `MyPromise`

```javascript
class MyPromise {
  constructor(executor) {
    this.state = 'pending';
    this.value = undefined;
    this.callbacks = [];
    
    const resolve = (value) => {
      if (this.state !== 'pending') return;
      this.state = 'fulfilled';
      this.value = value;
      this.callbacks.forEach(cb => cb.onFulfilled(value));
    };
    
    const reject = (reason) => {
      if (this.state !== 'pending') return;
      this.state = 'rejected';
      this.value = reason;
      this.callbacks.forEach(cb => cb.onRejected(reason));
    };
    
    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }
  
  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const handle = (state, value) => {
        queueMicrotask(() => {
          const handler = state === 'fulfilled' ? onFulfilled : onRejected;
          
          if (typeof handler !== 'function') {
            state === 'fulfilled' ? resolve(value) : reject(value);
            return;
          }
          
          try {
            const result = handler(value);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } catch (err) {
            reject(err);
          }
        });
      };
      
      if (this.state === 'fulfilled') {
        handle('fulfilled', this.value);
      } else if (this.state === 'rejected') {
        handle('rejected', this.value);
      } else {
        this.callbacks.push({
          onFulfilled: v => handle('fulfilled', v),
          onRejected: r => handle('rejected', r)
        });
      }
    });
  }
  
  catch(onRejected) {
    return this.then(undefined, onRejected);
  }
}
```

**How to explain this in an interview:**

1. "I start with three states — pending, fulfilled, rejected."
2. "The constructor takes an executor, runs it synchronously, and gives it resolve/reject functions."
3. "resolve/reject transition state once (idempotent) and fire queued callbacks."
4. "`.then` returns a new promise to enable chaining. The handlers run as microtasks."
5. "If a handler returns a promise, I chain it. If it throws, I reject the new promise."
6. "If the promise is still pending when .then is called, I queue the callbacks for later."

---

## Interview Q&A — My Model Answers

### Q1: What is a Promise?

**Ideal Answer:**

- A Promise is a JavaScript object representing the eventual completion or failure of an asynchronous operation
- It has three states: **pending** (initial), **fulfilled** (resolved with a value), and **rejected** (failed with a reason)
- Once a promise settles — either fulfilled or rejected — its state and value become immutable
- Subsequent resolve or reject calls are silently ignored
- This immutability is what gives promises their reliability guarantees over callbacks: you're guaranteed exactly one resolution
- Promises are chainable through `.then()`, `.catch()`, and `.finally()`, and composable through static methods like Promise.all, Promise.race, and Promise.allSettled
- Under the hood, promise callbacks are scheduled as **microtasks**, which gives them higher priority than setTimeout callbacks

### Q2: Why does `.then()` return a new promise?

**Ideal Answer:**

- Returning a new promise from `.then()` is what enables chaining
- Without this, you'd have to call `.then()` on the original promise every time, losing the ability to transform values through a pipeline
- By returning a new promise, `.then` creates a chain where each step's output becomes the next step's input:
  - If a `.then` handler returns a value — the new promise resolves with that value
  - If it returns a promise — the new promise adopts that promise's state (the chain waits for the nested promise)
  - If the handler throws — the new promise rejects with that error, which is why you can catch errors at the end of a long chain with a single `.catch`
- This design also allows error recovery: a `.catch` that returns a value (instead of re-throwing) recovers the chain, making subsequent `.then` handlers fire normally

### Q3: What does "guaranteed single resolution" mean?

**Ideal Answer:**

- It means once a promise transitions from pending to fulfilled or rejected, it stays in that state forever
- Any subsequent calls to resolve or reject are silently ignored
- The value (or reason) captured at the moment of settlement is immutable
- This is a critical guarantee that callbacks don't provide. With callbacks, the function calling back might:
  - Invoke your callback multiple times (causing side effects to repeat)
  - Never call it (causing hangs)
  - Call it with different data at different times
- Promises eliminate this entire class of bugs by enforcing state machine rules internally
- In implementation, this is enforced by a check at the top of resolve and reject: `if (this.state !== 'pending') return;` — once state changes, these functions become no-ops

### Q4: Why are promise callbacks microtasks?

**Ideal Answer:**

- Promise callbacks are microtasks because promises are used for internal language mechanics — async/await, the JavaScript module system, and many core APIs rely on them
- Microtasks drain completely before any macrotask runs, which means:
  - Chained `.then()` calls have predictable, fast execution — they don't get interleaved with setTimeouts or user events
  - Code after `await` runs before any DOM events or timers that might be pending
  - The event loop feels more synchronous for async code
- If promises were macrotasks, a long chain of `.then()` calls would be interrupted by every setTimeout or click event, making timing unpredictable
- By being microtasks, they finish as a batch before yielding to the event loop
- In implementation, `queueMicrotask()` is used to schedule callbacks — this ensures they fire after the current sync code but before any macrotasks

### Q5: What happens if you throw inside a `.then` handler?

**Ideal Answer:**

- Throwing inside a `.then` handler rejects the NEXT promise in the chain with that error
- This is what allows chains to have a single `.catch` at the end — errors from any step propagate down until caught
- Internally, `.then` wraps the handler call in a try/catch. If the handler throws, it rejects the new promise with the caught error instead of resolving
- That rejection then propagates through subsequent `.then` calls (which skip onFulfilled handlers) until it hits a `.catch` or an onRejected handler
- Important notes:
  - This only works for SYNCHRONOUS throws inside the handler
  - If the handler starts an async operation that later fails, you'd need to explicitly reject or throw from within that async code
  - If you throw inside an unhandled chain with no `.catch`, it becomes an unhandled promise rejection, which modern engines warn about and can even terminate the process in Node.js

---

## Key Takeaways

- Promise = state machine with 3 states: pending, fulfilled, rejected
- Transitions are one-way: pending → fulfilled OR pending → rejected
- Once settled, state is immutable (guaranteed single resolution)
- `.then` returns a NEW promise (enables chaining)
- Handlers run as microtasks (not macrotasks)
- Returning a promise from `.then` → chain adopts that promise
- Throwing in handler → rejects next promise
- `.catch` is sugar for `.then(undefined, onRejected)`
- `.finally` runs callback but doesn't change value/error

---

*Previous: [Day 1 — Callbacks](../day-01/summary.md)*
*Next: [Day 3 — async/await & Error Handling](../day-03/summary.md)*
