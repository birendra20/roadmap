# Promise Combinators — Implement Each

## Interview-Ready Definition

**Promise combinators** are static methods on the `Promise` class that take multiple promises and return a single promise representing their combined result. JavaScript provides four main combinators, each with different semantics around success, failure, and timing:

- **`Promise.all(promises)`** — Waits for ALL to fulfill. Returns an array of results. **Fails fast**: if any promise rejects, the combined promise rejects immediately with that error.
- **`Promise.allSettled(promises)`** — Waits for ALL to settle (fulfilled OR rejected). Returns an array of objects `{status, value}` or `{status, reason}`. Never rejects.
- **`Promise.race(promises)`** — Waits for the FIRST to settle (either fulfill or reject). Whichever happens first wins — whether success or failure.
- **`Promise.any(promises)`** — Waits for the FIRST to fulfill. Ignores rejections unless ALL reject, in which case it rejects with an `AggregateError`.

Implementing these from scratch is a classic senior interview question. It tests your understanding of promise state, async coordination, and array-based async patterns. You're expected to handle edge cases like empty arrays, mixed promise/non-promise values, and preserving input order in results.

---

## Why This Matters

Combinators are asked together as a pair: "Implement Promise from scratch" → "Now implement Promise.all." Being able to build all four cleanly demonstrates depth.

---

## Quick Comparison Table

| Combinator | Succeeds when | Fails when | Returns |
|------------|--------------|-----------|---------|
| `Promise.all` | ALL fulfill | ANY rejects | Array of fulfilled values |
| `Promise.allSettled` | ALWAYS | NEVER | Array of `{status, value/reason}` |
| `Promise.race` | FIRST settles (any) | FIRST settles (reject) | First settled value or reason |
| `Promise.any` | ANY fulfills | ALL reject | First fulfilled value OR AggregateError |

---

## Promise.all — Fail Fast

### Behavior

```javascript
Promise.all([
  Promise.resolve(1),
  Promise.resolve(2),
  Promise.resolve(3)
]).then(values => console.log(values));  // [1, 2, 3]

Promise.all([
  Promise.resolve(1),
  Promise.reject('fail'),
  Promise.resolve(3)
]).then(
  values => console.log(values),     // not called
  err => console.log(err)             // 'fail' (fail-fast!)
);
```

### Implementation

```javascript
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completedCount = 0;
    
    // Edge case: empty array
    if (promises.length === 0) {
      return resolve([]);
    }
    
    promises.forEach((promise, index) => {
      // Wrap non-promise values with Promise.resolve
      Promise.resolve(promise)
        .then(value => {
          results[index] = value;  // preserve order via index
          completedCount++;
          
          // All done? Resolve with results
          if (completedCount === promises.length) {
            resolve(results);
          }
        })
        .catch(err => {
          reject(err);  // fail fast on first rejection
        });
    });
  });
}
```

### Key Design Points

| Feature | How |
|---------|-----|
| Order preservation | `results[index] = value` (not push) |
| Non-promise values | `Promise.resolve(promise)` wraps them |
| Empty array | Resolve immediately with `[]` |
| Fail fast | `reject(err)` on first error |
| Subsequent rejections | Ignored (promise already rejected) |

### Test

```javascript
myPromiseAll([
  Promise.resolve(1),
  2,                             // non-promise value
  new Promise(r => setTimeout(() => r(3), 100))
]).then(console.log);  // [1, 2, 3]

myPromiseAll([
  Promise.resolve(1),
  Promise.reject('oops'),
  Promise.resolve(3)
]).catch(console.log);  // 'oops'
```

---

## Promise.allSettled — Always Resolves

### Behavior

```javascript
Promise.allSettled([
  Promise.resolve(1),
  Promise.reject('fail'),
  Promise.resolve(3)
]).then(results => console.log(results));
// [
//   { status: 'fulfilled', value: 1 },
//   { status: 'rejected', reason: 'fail' },
//   { status: 'fulfilled', value: 3 }
// ]
```

### Implementation

```javascript
function myPromiseAllSettled(promises) {
  return new Promise((resolve) => {
    const results = [];
    let completedCount = 0;
    
    // Edge case: empty array
    if (promises.length === 0) {
      return resolve([]);
    }
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(value => {
          results[index] = { status: 'fulfilled', value };
        })
        .catch(reason => {
          results[index] = { status: 'rejected', reason };
        })
        .finally(() => {
          completedCount++;
          if (completedCount === promises.length) {
            resolve(results);
          }
        });
    });
  });
}
```

### Key Design Points

- **Never rejects** — even if all promises fail, returns array of rejected results
- Use `.finally()` to increment counter regardless of outcome
- Each result is `{status, value}` OR `{status, reason}`
- Useful when you want ALL results, even if some fail (e.g., batch uploads)

### When to Use Promise.allSettled

```javascript
// Use allSettled when partial failure is acceptable
const userIds = [1, 2, 3, 4, 5];
const results = await Promise.allSettled(
  userIds.map(id => fetchUser(id))
);

const successes = results
  .filter(r => r.status === 'fulfilled')
  .map(r => r.value);

const failures = results
  .filter(r => r.status === 'rejected')
  .map(r => r.reason);

console.log(`Loaded ${successes.length}, failed ${failures.length}`);
```

---

## Promise.race — First to Settle Wins

### Behavior

```javascript
Promise.race([
  new Promise(r => setTimeout(() => r('slow'), 1000)),
  new Promise(r => setTimeout(() => r('fast'), 100))
]).then(console.log);  // 'fast'

Promise.race([
  new Promise((_, r) => setTimeout(() => r('error'), 50)),
  new Promise(r => setTimeout(() => r('success'), 100))
]).catch(console.log);  // 'error' (rejection came first)
```

### Implementation

```javascript
function myPromiseRace(promises) {
  return new Promise((resolve, reject) => {
    // Edge case: empty array — never settles!
    if (promises.length === 0) return;
    
    promises.forEach(promise => {
      // First to settle wins — resolve/reject are idempotent
      Promise.resolve(promise).then(resolve, reject);
    });
  });
}
```

### Why So Short?

Promises can only settle ONCE. After the first `resolve()` or `reject()` call, subsequent calls are ignored. So we can just attach the same resolve/reject handlers to all promises — whichever fires first wins.

### Classic Use Case: Timeout Pattern

```javascript
function withTimeout(promise, ms) {
  const timeoutPromise = new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), ms)
  );
  
  return Promise.race([promise, timeoutPromise]);
}

// Usage
withTimeout(fetch('/api/slow'), 5000)
  .then(response => response.json())
  .catch(err => console.log(err.message));  // "Timeout" if > 5s
```

### Edge Case: Empty Array

`Promise.race([])` NEVER SETTLES. It's an unresolved promise forever. This is technically correct per spec (nothing to race), but can cause hangs. Defensive code might want to reject:

```javascript
function myPromiseRace(promises) {
  if (promises.length === 0) {
    return Promise.reject(new Error('Empty array'));
  }
  return new Promise((resolve, reject) => {
    promises.forEach(p => Promise.resolve(p).then(resolve, reject));
  });
}
```

---

## Promise.any — First to Fulfill Wins

### Behavior

```javascript
Promise.any([
  Promise.reject('err1'),
  Promise.resolve('success'),
  Promise.reject('err2')
]).then(console.log);  // 'success' (first fulfilled, rejections ignored)

Promise.any([
  Promise.reject('err1'),
  Promise.reject('err2'),
  Promise.reject('err3')
]).catch(err => {
  console.log(err instanceof AggregateError);  // true
  console.log(err.errors);  // ['err1', 'err2', 'err3']
});
```

### Implementation

```javascript
function myPromiseAny(promises) {
  return new Promise((resolve, reject) => {
    const errors = [];
    let rejectedCount = 0;
    
    if (promises.length === 0) {
      return reject(new AggregateError([], 'All promises were rejected'));
    }
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(value => {
          resolve(value);  // first fulfilled wins
        })
        .catch(err => {
          errors[index] = err;
          rejectedCount++;
          
          // All rejected? Reject with AggregateError
          if (rejectedCount === promises.length) {
            reject(new AggregateError(errors, 'All promises were rejected'));
          }
        });
    });
  });
}
```

### Key Design Points

- Opposite of `Promise.all`: rejects only if ALL fail
- First fulfillment wins (ignores later fulfillments and earlier rejections)
- Uses `AggregateError` (ES2021) which groups multiple errors
- Preserves error order by `index`

### Use Case: Racing Servers for Redundancy

```javascript
// Try multiple API mirrors, use whichever responds first
const servers = ['https://api1.com', 'https://api2.com', 'https://api3.com'];

const fastestResponse = await Promise.any(
  servers.map(server => fetch(server + '/data'))
);
// Uses fastest server, ignores failures of others
```

---

## Summary of All Four

```javascript
// ALL succeed? Get array of results. Fail fast on error.
Promise.all([p1, p2, p3])        // [v1, v2, v3] | first error

// ALL settle? Get array of results (with status).
Promise.allSettled([p1, p2, p3]) // [{status,value}|{status,reason}, ...]

// FIRST settle? Winner decides (success or failure).
Promise.race([p1, p2, p3])       // first value | first error

// FIRST succeed? Get winner. All failed? AggregateError.
Promise.any([p1, p2, p3])        // first value | AggregateError(all errors)
```

### Decision Tree

```
Need ALL to succeed?
├── Yes, fail fast on ANY error → Promise.all
└── No, I want all outcomes → Promise.allSettled

Need FIRST to settle?
├── Any outcome (success or failure) → Promise.race
└── Must be success → Promise.any
```

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" at the bottom.**

---

### Question 1

```javascript
const p1 = new Promise(r => setTimeout(() => r(1), 100));
const p2 = new Promise((_, r) => setTimeout(() => r('err'), 50));
const p3 = new Promise(r => setTimeout(() => r(3), 200));

Promise.all([p1, p2, p3])
  .then(v => console.log('all:', v))
  .catch(e => console.log('all caught:', e));

Promise.allSettled([p1, p2, p3])
  .then(results => console.log('settled:', results.map(r => r.status)));

Promise.race([p1, p2, p3])
  .then(v => console.log('race:', v))
  .catch(e => console.log('race caught:', e));

Promise.any([p1, p2, p3])
  .then(v => console.log('any:', v))
  .catch(e => console.log('any caught:', e.errors));
```

**Your expected outputs (approximate order):**

- all: _____
- settled: _____
- race: _____
- any: _____

---

### Question 2

What does this output?

```javascript
Promise.all([])
  .then(v => console.log('all empty:', v));

Promise.allSettled([])
  .then(v => console.log('allSettled empty:', v));

Promise.any([])
  .catch(e => console.log('any empty:', e.message));

// Promise.race([]) — what happens?
Promise.race([])
  .then(v => console.log('race empty:', v))
  .catch(e => console.log('race empty caught:', e));
```

**Your answer:** _____

---

### Question 3 — Which Combinator?

For each scenario, which combinator would you use?

1. **Scenario:** Upload 10 files; return only successful URLs; don't fail if some uploads fail.
   Combinator: _____

2. **Scenario:** Load critical page data (user, settings, posts). If ANY fails, show error page.
   Combinator: _____

3. **Scenario:** Fetch from 3 API mirrors; use first successful response.
   Combinator: _____

4. **Scenario:** Add 5-second timeout to a fetch request.
   Combinator: _____ (with what pattern?)

5. **Scenario:** Wait for user to click OR for a 30-second timer (whichever comes first).
   Combinator: _____

---

### Question 4 — Build It

Implement `myPromiseAll` from scratch.

```javascript
function myPromiseAll(promises) {
  // Your implementation
}

// Tests
myPromiseAll([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .then(v => console.log(v));  // [1, 2, 3]

myPromiseAll([Promise.resolve(1), Promise.reject('fail')])
  .catch(e => console.log(e));  // 'fail'

myPromiseAll([])
  .then(v => console.log(v));  // []

// Should handle non-promise values too
myPromiseAll([1, 2, Promise.resolve(3)])
  .then(v => console.log(v));  // [1, 2, 3]
```

**Your implementation:**

```javascript

```

---

### Question 5 — Build It

Implement `myPromiseAllSettled` from scratch.

```javascript
function myPromiseAllSettled(promises) {
  // Your implementation
}

// Test
myPromiseAllSettled([
  Promise.resolve(1),
  Promise.reject('err'),
  Promise.resolve(3)
]).then(r => console.log(r));
// [
//   { status: 'fulfilled', value: 1 },
//   { status: 'rejected', reason: 'err' },
//   { status: 'fulfilled', value: 3 }
// ]
```

**Your implementation:**

```javascript

```

---

### Question 6 — Build It

Implement `myPromiseRace` AND a `withTimeout` utility using it.

```javascript
function myPromiseRace(promises) {
  // Your implementation
}

function withTimeout(promise, ms) {
  // Your implementation using myPromiseRace
}

// Test
withTimeout(
  new Promise(r => setTimeout(() => r('slow'), 2000)),
  1000
).catch(e => console.log(e.message));  // "Timeout"

withTimeout(
  new Promise(r => setTimeout(() => r('fast'), 100)),
  1000
).then(v => console.log(v));  // "fast"
```

**Your implementation:**

```javascript

```

---

### Question 7 — Build It

Implement `myPromiseAny` from scratch.

```javascript
function myPromiseAny(promises) {
  // Your implementation
}

// Tests
myPromiseAny([
  Promise.reject('err1'),
  Promise.resolve('success'),
  Promise.reject('err2')
]).then(v => console.log(v));  // 'success'

myPromiseAny([
  Promise.reject('err1'),
  Promise.reject('err2')
]).catch(e => console.log(e.errors));  // ['err1', 'err2']
```

**Your implementation:**

```javascript

```

---

### Question 8 — Advanced

Implement a custom combinator `myPromiseSome(promises, n)` that resolves when AT LEAST `n` promises fulfill. Returns array of first `n` values in completion order. Rejects if fewer than `n` can succeed (too many failures).

```javascript
function myPromiseSome(promises, n) {
  // Your implementation
}

// Example
myPromiseSome([
  Promise.resolve(1),
  Promise.reject('err'),
  Promise.resolve(3),
  Promise.resolve(4),
  Promise.reject('err2')
], 2).then(v => console.log(v));  // [1, 3] (first 2 fulfilled)

myPromiseSome([
  Promise.reject('err1'),
  Promise.reject('err2'),
  Promise.reject('err3')
], 2).catch(e => console.log(e.message));  // "Not enough promises fulfilled"
```

**Your implementation:**

```javascript

```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What's the difference between Promise.all and Promise.allSettled?

**Your answer:**

_____

---

### Q2: How would you implement a timeout for a fetch request?

**Your answer:**

_____

---

### Q3: When would you use Promise.any over Promise.race?

**Your answer:**

_____

---

### Q4: What happens if you pass an empty array to each combinator?

**Your answer:**

_____

---

### Q5: What's AggregateError and when is it used?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answers

Given: p1 (resolves 1 at 100ms), p2 (rejects 'err' at 50ms), p3 (resolves 3 at 200ms)

- **all caught: err** — p2 rejects first, fail-fast
- **settled: ['fulfilled', 'rejected', 'fulfilled']** — waits for all, records status
- **race caught: err** — p2 settles first (rejected)
- **any: 1** — p1 is the first to FULFILL (p2 rejects first but any ignores rejections)

### Question 2 — Empty Array Behavior

- `Promise.all([])` → **resolves immediately with `[]`**
- `Promise.allSettled([])` → **resolves immediately with `[]`**
- `Promise.any([])` → **rejects immediately with AggregateError**: "All promises were rejected"
- `Promise.race([])` → **NEVER SETTLES** (stays pending forever) — the only one with this behavior

### Question 3 — Scenario Answers

1. **10 uploads, return only successful** → `Promise.allSettled` (filter for fulfilled)
2. **Critical data, fail if any fails** → `Promise.all` (fail fast)
3. **API mirror race, first success** → `Promise.any` (ignores failures until all fail)
4. **5-second timeout** → `Promise.race` with a reject-after-ms promise
5. **Click OR 30s timer** → `Promise.race` (first event wins, success or "timeout")

### Question 4 — `myPromiseAll` Implementation

```javascript
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;
    
    if (promises.length === 0) return resolve([]);
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(value => {
          results[index] = value;
          completed++;
          if (completed === promises.length) {
            resolve(results);
          }
        })
        .catch(reject);  // fail fast
    });
  });
}
```

### Question 5 — `myPromiseAllSettled` Implementation

```javascript
function myPromiseAllSettled(promises) {
  return new Promise((resolve) => {
    const results = [];
    let completed = 0;
    
    if (promises.length === 0) return resolve([]);
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(value => {
          results[index] = { status: 'fulfilled', value };
        })
        .catch(reason => {
          results[index] = { status: 'rejected', reason };
        })
        .finally(() => {
          completed++;
          if (completed === promises.length) {
            resolve(results);
          }
        });
    });
  });
}
```

### Question 6 — `myPromiseRace` + `withTimeout`

```javascript
function myPromiseRace(promises) {
  return new Promise((resolve, reject) => {
    promises.forEach(p => {
      Promise.resolve(p).then(resolve, reject);
    });
  });
}

function withTimeout(promise, ms) {
  const timeoutPromise = new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), ms)
  );
  return myPromiseRace([promise, timeoutPromise]);
}
```

### Question 7 — `myPromiseAny` Implementation

```javascript
function myPromiseAny(promises) {
  return new Promise((resolve, reject) => {
    const errors = [];
    let rejectedCount = 0;
    
    if (promises.length === 0) {
      return reject(new AggregateError([], 'All promises were rejected'));
    }
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(resolve)  // first fulfilled wins
        .catch(err => {
          errors[index] = err;
          rejectedCount++;
          if (rejectedCount === promises.length) {
            reject(new AggregateError(errors, 'All promises were rejected'));
          }
        });
    });
  });
}
```

### Question 8 — `myPromiseSome` Implementation

```javascript
function myPromiseSome(promises, n) {
  return new Promise((resolve, reject) => {
    const results = [];
    let fulfilled = 0;
    let rejected = 0;
    const total = promises.length;
    
    // Edge cases
    if (n <= 0) return resolve([]);
    if (n > total) {
      return reject(new Error('n is greater than total promises'));
    }
    
    promises.forEach((promise) => {
      Promise.resolve(promise)
        .then(value => {
          if (fulfilled < n) {
            results.push(value);  // completion order
            fulfilled++;
            if (fulfilled === n) {
              resolve(results);
            }
          }
        })
        .catch(() => {
          rejected++;
          // Can we still reach n fulfillments?
          if (total - rejected < n) {
            reject(new Error('Not enough promises fulfilled'));
          }
        });
    });
  });
}
```

**Key points:**
- Collect first `n` fulfilled values
- Track fulfilled and rejected counts
- If remaining promises can't reach `n`, reject early
- Preserves completion order (not input order) in results

---

## Interview Q&A — My Model Answers

### Q1: Promise.all vs Promise.allSettled?

**Ideal Answer:**

- Both wait for multiple promises, but they differ in failure behavior
- **`Promise.all`** — FAIL-FAST. The moment ANY promise rejects, the combined promise rejects with that error. You get an array of values only if ALL succeed. Useful when operations are interdependent — if one fails, the whole thing should fail (like loading critical page data)
- **`Promise.allSettled`** — waits for ALL promises to settle regardless of outcome. It NEVER rejects. Returns an array of result objects: `{status: 'fulfilled', value}` for successes and `{status: 'rejected', reason}` for failures. Useful when partial success is acceptable — like uploading multiple files where you want to know which succeeded and which failed
- Use `all` for atomic operations (all-or-nothing). Use `allSettled` when you want to collect all results, both successes and failures

### Q2: How would you implement a fetch timeout?

**Ideal Answer:**

- The classic pattern is `Promise.race` with a timeout promise:

```javascript
function fetchWithTimeout(url, ms) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), ms)
  );
  return Promise.race([fetch(url), timeout]);
}
```

- Whichever settles first wins — if the fetch completes before `ms`, you get the response; if not, the timeout rejects
- A more robust modern approach uses `AbortController` to actually cancel the underlying request:

```javascript
function fetchWithTimeout(url, ms) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), ms);
  
  return fetch(url, { signal: controller.signal })
    .finally(() => clearTimeout(timeoutId));
}
```

- This is better because `Promise.race` doesn't actually cancel the fetch — the request continues in the background, wasting resources
- `AbortController` actually terminates the network request
- Modern browsers also support `AbortSignal.timeout(ms)` which simplifies this further

### Q3: Promise.any vs Promise.race?

**Ideal Answer:**

- They both take the FIRST settled promise, but with opposite interpretations of 'first'
- **`Promise.race`** — takes the first to SETTLE — whether that's a fulfillment or rejection. If the fastest promise rejects, race rejects with that error. Use race when you want the first outcome, regardless of success or failure (like timeouts)
- **`Promise.any`** — takes the first to FULFILL. Rejections are ignored unless ALL promises reject. Use any when you want the first SUCCESS and are willing to keep trying until one succeeds — like racing redundant API mirrors where you want the fastest successful response
- If all promises reject in `Promise.any`, it rejects with an `AggregateError` containing all the individual errors

### Q4: Empty array behavior?

**Ideal Answer:**

- Each combinator has specific behavior for empty arrays:
  - `Promise.all([])` — resolves immediately with `[]` — trivially all succeeded
  - `Promise.allSettled([])` — resolves immediately with `[]` — no promises to settle
  - `Promise.any([])` — rejects immediately with `AggregateError` because 'all of zero' means nothing fulfilled
  - `Promise.race([])` — NEVER SETTLES — it stays pending forever because there's nothing to race
- The `Promise.race([])` case is a subtle gotcha — it's technically correct per spec (no winner possible if no contestants), but can cause hangs in production
- Defensive code often checks for empty input before calling race

### Q5: What's AggregateError?

**Ideal Answer:**

- `AggregateError` is a built-in error type introduced in ES2021
- It's designed to represent MULTIPLE errors grouped into one
- Used primarily by `Promise.any` when ALL promises reject — instead of throwing just one error, it throws an AggregateError with an `errors` property containing all individual rejection reasons

```javascript
Promise.any([Promise.reject('a'), Promise.reject('b')])
  .catch(err => {
    err instanceof AggregateError;  // true
    err.errors;  // ['a', 'b']
    err.message; // 'All promises were rejected'
  });
```

- You can also construct it manually: `new AggregateError([err1, err2], 'Multiple errors')`
- Useful in your own code when you need to report multiple simultaneous failures, like batch operations where several items failed

---

## Key Takeaways

| Combinator | Semantic |
|-----------|----------|
| `Promise.all` | All succeed → array of values, fail fast |
| `Promise.allSettled` | Everything settles → array of {status,value/reason} |
| `Promise.race` | First to settle → first value or error |
| `Promise.any` | First to succeed → first value or AggregateError |

**Implementation patterns:**
- All use `Promise.resolve(p)` to handle non-promise values
- Order-preserving: `results[index] = value`
- Counter for completion tracking
- Edge cases: empty array behavior varies

**Real-world uses:**
- `Promise.all` — batch dependent operations
- `Promise.allSettled` — partial success acceptable
- `Promise.race` — timeout pattern
- `Promise.any` — redundant server mirrors

---

*Previous: [Day 3 — async/await](../day-03/summary.md)*
*Next: [Day 5 — Generators & Iterators](../day-05/summary.md)*
