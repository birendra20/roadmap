# async/await & Error Handling

## Interview-Ready Definition

**`async`/`await`** is syntactic sugar over Promises that lets you write asynchronous code with a synchronous appearance. An `async` function always returns a Promise — whatever value you `return` becomes the resolved value, and any thrown error becomes a rejection. The `await` keyword pauses execution of an async function until a Promise settles, then returns its resolved value (or throws its rejection).

Under the hood, `await` is implemented using **microtasks** — when you hit an `await`, the function is suspended, and the code after `await` becomes a microtask that runs when the awaited promise resolves. This means async functions run synchronously until the first `await`, then the rest becomes async.

For error handling, async/await integrates with standard `try`/`catch` blocks instead of `.catch()` methods, making error handling feel more natural. The most common bug is **forgetting `await`** — without it, you get a Promise instead of the resolved value, and errors become unhandled rejections instead of caught exceptions. The second most common issue is **misusing parallel vs sequential** execution with `await` in loops.

---

## Why This Matters

async/await is used in EVERY modern React/Node codebase. Interviews test whether you understand:
- How it actually works (sugar over promises)
- Sequential vs parallel patterns
- Error handling subtleties
- The "forgot await" bug
- How it interacts with the event loop

---

## How async/await Works Under the Hood

### The Equivalence

```javascript
// async/await version
async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`);
  const data = await response.json();
  return data;
}

// Equivalent promise version
function fetchUser(id) {
  return fetch(`/api/users/${id}`).then(response => {
    return response.json().then(data => {
      return data;
    });
  });
}
```

**The transformation:**
- `async function` → function that returns a Promise
- `await expr` → `.then(result => { rest of function })`
- `return value` → resolve the Promise with value
- `throw error` → reject the Promise with error

### Key Fact: async Functions ALWAYS Return a Promise

```javascript
async function foo() {
  return 42;
}

foo();  // Promise<42> — NOT 42!
foo().then(v => console.log(v));  // 42

// Even if you throw:
async function bar() {
  throw new Error('oops');
}

bar();  // Promise<rejected>
bar().catch(err => console.log(err.message));  // "oops"
```

### How `await` Really Works

```javascript
async function demo() {
  console.log('A');
  await somePromise;        // pause here
  console.log('B');         // this line becomes a microtask
}
```

When the JS engine hits `await`:
1. It evaluates the expression after `await`
2. If it's a Promise, it **suspends** the function
3. The rest of the function becomes a microtask that runs when the Promise settles
4. The async function immediately returns a Promise (still pending)
5. When the awaited Promise resolves, the paused function resumes (as a microtask)

**Critical insight:** The code BEFORE the first `await` runs SYNCHRONOUSLY. Only code AFTER `await` is async.

```javascript
async function demo() {
  console.log('1');           // sync
  console.log('2');           // sync
  await Promise.resolve();    // pause
  console.log('3');           // microtask
}

console.log('A');
demo();
console.log('B');

// Output: A, 1, 2, B, 3
// Because: A, then demo() runs sync up to await (1, 2), then B, then microtask (3)
```

---

## await Non-Promise Values

```javascript
async function test() {
  const a = await 42;           // not a Promise
  const b = await 'hello';       // not a Promise
  const c = await { x: 1 };      // not a Promise
}
```

What happens: `await x` is equivalent to `await Promise.resolve(x)`. Non-promise values get wrapped in a resolved promise. This still creates a microtask boundary!

**Implication:**

```javascript
async function test() {
  console.log('1');
  await 42;  // YES, this still pauses! Creates microtask.
  console.log('2');
}

console.log('A');
test();
console.log('B');

// Output: A, 1, B, 2
// NOT: A, 1, 2, B
```

---

## Error Handling — try/catch

### Basic Pattern

```javascript
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    const data = await response.json();
    return data;
  } catch (err) {
    console.error('Failed:', err);
    throw err;  // re-throw if caller should handle it too
  }
}
```

### try/catch vs .catch()

| | try/catch | .catch() |
|--|-----------|----------|
| Syntax | Synchronous-looking | Promise chain |
| Scope | Can wrap multiple awaits | Catches one promise (or chain) |
| Nested errors | All caught in one block | Need nested .catch or .then |
| Returns | Exception-based | Value-based (error param) |

```javascript
// try/catch — single block for multiple operations
async function fn() {
  try {
    const a = await step1();
    const b = await step2(a);
    const c = await step3(b);
    return c;
  } catch (err) {
    // Catches errors from ANY step
    handleError(err);
  }
}

// .catch() — single .catch at end of chain
function fn() {
  return step1()
    .then(a => step2(a))
    .then(b => step3(b))
    .catch(err => {
      // Catches errors from ANY step
      handleError(err);
    });
}
```

Both work — async/await is usually cleaner for complex flows.

### Common Error Handling Patterns

**Pattern 1: Catch and Re-throw with Context**

```javascript
async function loadUser(id) {
  try {
    return await api.getUser(id);
  } catch (err) {
    throw new Error(`Failed to load user ${id}: ${err.message}`);
  }
}
```

**Pattern 2: Default Value on Error**

```javascript
async function getUserOrGuest(id) {
  try {
    return await api.getUser(id);
  } catch {
    return { name: 'Guest' };  // fallback
  }
}
```

**Pattern 3: Handle Specific Error Types**

```javascript
async function fetchData() {
  try {
    return await api.fetch();
  } catch (err) {
    if (err instanceof NetworkError) {
      return retryWithBackoff();
    } else if (err instanceof AuthError) {
      redirectToLogin();
    } else {
      throw err;  // unknown error, propagate
    }
  }
}
```

**Pattern 4: Go-Style Error Returning (No Throw)**

```javascript
async function safeAsync(promise) {
  try {
    const data = await promise;
    return [null, data];
  } catch (err) {
    return [err, null];
  }
}

// Usage:
const [err, user] = await safeAsync(api.getUser(id));
if (err) {
  handleError(err);
  return;
}
// use user
```

---

## Sequential vs Parallel Execution

### The Trap: Accidentally Sequential

```javascript
// ❌ SLOW — runs sequentially (each waits for previous)
async function loadAll() {
  const user = await fetchUser();        // 1s
  const posts = await fetchPosts();       // 1s
  const comments = await fetchComments(); // 1s
  // Total: 3 seconds
  return { user, posts, comments };
}
```

Each `await` blocks the function. If the operations are INDEPENDENT, this is wasteful.

### The Fix: Promise.all for Parallel

```javascript
// ✅ FAST — runs in parallel
async function loadAll() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(),
    fetchPosts(),
    fetchComments()
  ]);
  // Total: 1 second (limited by slowest)
  return { user, posts, comments };
}
```

**Rule:** Use sequential `await` only when operations DEPEND on each other. Otherwise, fire in parallel with Promise.all.

### Dependent Operations Must Be Sequential

```javascript
// ✅ Correct — second needs data from first
async function loadUserPosts() {
  const user = await fetchUser();              // need user.id first
  const posts = await fetchPosts(user.id);      // uses user.id
  return { user, posts };
}
```

### The Loop Trap

```javascript
// ❌ SEQUENTIAL (slow) — await inside for loop
async function loadAllUsers(ids) {
  const users = [];
  for (const id of ids) {
    users.push(await fetchUser(id));  // each waits for previous
  }
  return users;
  // Total: N seconds for N users
}

// ✅ PARALLEL (fast) — map + Promise.all
async function loadAllUsers(ids) {
  const promises = ids.map(id => fetchUser(id));
  return await Promise.all(promises);
  // Total: 1 second (limited by slowest)
}

// ✅ PARALLEL with concurrency limit (prevents overwhelming server)
async function loadAllUsers(ids) {
  const results = [];
  const BATCH_SIZE = 5;
  for (let i = 0; i < ids.length; i += BATCH_SIZE) {
    const batch = ids.slice(i, i + BATCH_SIZE);
    const batchResults = await Promise.all(batch.map(fetchUser));
    results.push(...batchResults);
  }
  return results;
}
```

### The "Fire and Forget" Pattern

```javascript
// If you don't need the result:
async function trackEvent(event) {
  // Don't await — let it happen in background
  analytics.track(event);  // returns promise, but we ignore it
}

// Caveat: unhandled rejections! Use .catch for safety:
async function trackEvent(event) {
  analytics.track(event).catch(err => console.warn(err));
}
```

---

## The "Forgot await" Bug

### The Classic Mistake

```javascript
async function saveUser(user) {
  const valid = await validate(user);
  if (!valid) return false;
  
  db.save(user);  // ❌ FORGOT await!
  return true;
}

// Consequences:
// 1. db.save() fires, but function returns before it completes
// 2. If db.save() rejects, it's an UNHANDLED promise rejection
// 3. Caller thinks save succeeded, but it might have failed
```

### How to Prevent

1. **Use TypeScript** — catches unawaited promises with `@typescript-eslint/no-floating-promises`
2. **ESLint** — `require-await`, `no-return-await` rules
3. **Manual review** — whenever you see a function returning a Promise, ask "should I await?"

### The Opposite: Unnecessary await in return

```javascript
// ❌ Subtle anti-pattern
async function fetchUser(id) {
  return await api.getUser(id);  // unnecessary await
}

// ✅ Cleaner — return the promise directly
async function fetchUser(id) {
  return api.getUser(id);  // async function auto-wraps this in a promise
}
```

However, `return await` IS correct inside a try/catch:

```javascript
// ✅ Correct — await inside try to catch errors
async function fetchUser(id) {
  try {
    return await api.getUser(id);  // await here so catch catches errors
  } catch (err) {
    console.error(err);
    return null;
  }
}

// ❌ WITHOUT await, errors aren't caught by try/catch
async function fetchUser(id) {
  try {
    return api.getUser(id);  // returns the promise; errors escape try
  } catch (err) {
    console.error(err);     // never runs on rejection
    return null;
  }
}
```

---

## Top-Level await (Modern JS)

In modern JS modules, you can use `await` at the top level:

```javascript
// In an ES module (.mjs or "type": "module")
const data = await fetch('/api/config').then(r => r.json());

export const config = data;
```

This works because ES modules are inherently async. In CommonJS or regular scripts, you still need to wrap in an async function.

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" at the bottom.**

---

### Question 1 — Output Order

```javascript
async function fn1() {
  console.log('1');
  await fn2();
  console.log('2');
}

async function fn2() {
  console.log('3');
}

fn1();
console.log('4');
```

**Your answer:** _____

---

### Question 2 — Output Order

```javascript
async function test() {
  console.log('1');
  await 42;  // non-promise
  console.log('2');
}

console.log('A');
test();
console.log('B');
```

**Your answer:** _____

---

### Question 3 — Sequential or Parallel?

Both of these load 3 users. Which is faster and why?

```javascript
// Version A
async function loadA(ids) {
  const users = [];
  for (const id of ids) {
    users.push(await fetchUser(id));
  }
  return users;
}

// Version B
async function loadB(ids) {
  return Promise.all(ids.map(id => fetchUser(id)));
}
```

**Your answer:** _____

---

### Question 4 — Error Handling

What happens? Why?

```javascript
async function fn() {
  try {
    return fetch('/api');  // ← note: no await
  } catch (err) {
    console.log('caught:', err);
    return null;
  }
}

// If fetch rejects, what happens?
fn().catch(err => console.log('outer:', err));
```

**Your answer:** _____

---

### Question 5 — The Timing Question

```javascript
async function foo() {
  console.log('A');
}

foo();
console.log('B');
Promise.resolve().then(() => console.log('C'));
console.log('D');
```

**Your answer:** _____

---

### Question 6 — Forgot await

Find the bug(s):

```javascript
async function processOrders(orders) {
  const processed = [];
  
  orders.forEach(order => {
    const result = await validateOrder(order);
    if (result.ok) {
      processed.push(result);
    }
  });
  
  return processed;
}
```

**What's wrong?** _____

**How to fix?** _____

---

### Question 7 — Build It

Implement a function `retryAsync` that retries an async operation up to N times with exponential backoff:

```javascript
async function retryAsync(fn, maxRetries = 3, baseDelay = 1000) {
  // Your implementation
}

// Usage:
retryAsync(() => fetch('/api/data').then(r => r.json()), 3, 500)
  .then(data => console.log(data))
  .catch(err => console.log('All retries failed:', err));
```

Requirements:
- Retry up to maxRetries times on failure
- Wait `baseDelay * 2^attempt` ms between attempts (1s, 2s, 4s...)
- Throw the last error if all retries fail
- Add small random jitter to prevent thundering herd

**Your implementation:**

```javascript

```

---

### Question 8 — Build It

Implement `mapAsyncWithConcurrency` — maps an array with an async function, but limits concurrency to avoid overwhelming the server:

```javascript
async function mapAsyncWithConcurrency(array, mapper, concurrency = 3) {
  // Your implementation
}

// Usage:
const urls = [url1, url2, ..., url100];
const results = await mapAsyncWithConcurrency(urls, fetchJson, 5);
// Fetches 5 at a time until all 100 are done
```

Requirements:
- Run up to `concurrency` tasks at once
- Preserve input order in results
- If any task fails, reject entire thing (like Promise.all)
- Continue scheduling more tasks as ones complete

**Your implementation:**

```javascript

```

---

## Interview Q&A (Write Your Own Answers)

### Q1: How does async/await work under the hood?

**Your answer:**

_____

---

### Q2: When should you use sequential await vs Promise.all?

**Your answer:**

_____

---

### Q3: What's the difference between try/catch and .catch()?

**Your answer:**

_____

---

### Q4: What happens if you `throw` inside an async function?

**Your answer:**

_____

---

### Q5: Why does `await 42` (non-promise value) still create a microtask boundary?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answer: `1, 3, 4, 2`

```
- fn1() called
- "1" logs (sync part of fn1)
- fn2() called (sync part of fn2 runs)
- "3" logs
- fn2 returns (resolved promise with undefined)
- fn1 hits await → pauses, rest becomes microtask
- Main continues: "4" logs

Drain microtasks:
- fn1 resumes: "2" logs
```

### Question 2 — Answer: `A, 1, B, 2`

```
- "A" logs
- test() called
- "1" logs (sync part of test)
- await 42 → 42 is wrapped in Promise.resolve(42) → test pauses
- Rest of test queued as microtask
- Main continues: "B" logs

Drain microtasks:
- test resumes: "2" logs
```

**Key insight:** Even `await <non-promise>` creates a microtask boundary. The engine wraps it in Promise.resolve.

### Question 3 — Answer: Version B is faster

**Version A (sequential):** Each `await` blocks the loop iteration. If each fetch takes 1s and there are 3 users, total time is ~3s.

**Version B (parallel):** All 3 fetches fire simultaneously via `.map`. `Promise.all` waits for all to complete. Total time is ~1s (bounded by slowest fetch).

**When to use A:** When operations are sequential by nature (e.g., each result feeds into the next).

**When to use B:** When operations are independent (like this case).

**Hybrid approach** (concurrency limit) for very large arrays to avoid overwhelming the server.

### Question 4 — Answer: Rejection escapes try/catch

**What happens:**
- `fetch('/api')` returns a Promise
- Without `await`, the Promise is RETURNED (not awaited)
- If that promise rejects, the rejection "flows through" the return
- try/catch has ALREADY completed (the function returned)
- The rejection becomes the rejection of `fn()`'s promise
- The outer `.catch` catches it: `"outer: ..."`

**The inner catch NEVER runs** because the error didn't happen INSIDE the try block — it happened asynchronously after the function returned.

**Fix:** Use `return await fetch('/api')` to make the rejection happen inside the try.

### Question 5 — Answer: `A, B, D, C`

```
- foo() called
- "A" logs (sync part of foo)
- foo returns (implicit Promise.resolve(undefined))
- No await inside foo, but the async function ITSELF creates a microtask boundary
- Actually... does it?

Let me re-think:
- foo() runs synchronously, "A" logs
- foo returns resolved promise, no .then attached so nothing queued
- "B" logs
- Promise.resolve().then queues microtask (logs C)
- "D" logs

Drain microtasks:
- "C" logs
```

**Actually the answer is `A, B, D, C`.**

An async function without await just runs sync and returns a resolved promise. No microtask is queued unless you await something or attach .then.

### Question 6 — The Bug

**Problem:** `await` inside `forEach` callback — but `forEach` callback is NOT async!

```javascript
orders.forEach(order => {  // ❌ regular function
  const result = await validateOrder(order);  // SyntaxError!
```

Even if you make the callback async:

```javascript
orders.forEach(async order => {
  const result = await validateOrder(order);
  if (result.ok) processed.push(result);
});

return processed;  // ❌ Returns EMPTY — forEach doesn't wait for async callbacks!
```

`forEach` fires all callbacks in parallel without waiting. The function returns before ANY validation completes.

**Fix:**

```javascript
// Sequential
async function processOrders(orders) {
  const processed = [];
  for (const order of orders) {
    const result = await validateOrder(order);
    if (result.ok) processed.push(result);
  }
  return processed;
}

// Or parallel
async function processOrders(orders) {
  const results = await Promise.all(orders.map(validateOrder));
  return results.filter(r => r.ok);
}
```

**Key lesson:** `forEach` is not async-aware. Use `for...of` for sequential or `Promise.all(map)` for parallel.

### Question 7 — `retryAsync` Implementation

```javascript
async function retryAsync(fn, maxRetries = 3, baseDelay = 1000) {
  let lastError;
  
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();  // success — return result
    } catch (err) {
      lastError = err;
      
      if (attempt === maxRetries) {
        throw err;  // last attempt — propagate error
      }
      
      // Calculate delay with exponential backoff + jitter
      const exponentialDelay = baseDelay * Math.pow(2, attempt);
      const jitter = Math.random() * 200;  // 0-200ms random
      const delay = exponentialDelay + jitter;
      
      console.log(`Attempt ${attempt + 1} failed. Retrying in ${delay}ms...`);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  
  throw lastError;  // shouldn't reach here, but TypeScript-safe
}
```

**Key points:**
- Try up to `maxRetries + 1` times (initial + retries)
- Exponential backoff: `baseDelay * 2^attempt` grows as 1s, 2s, 4s, 8s...
- Jitter prevents all clients from retrying simultaneously (thundering herd)
- Throws last error if all attempts fail

### Question 8 — `mapAsyncWithConcurrency` Implementation

```javascript
async function mapAsyncWithConcurrency(array, mapper, concurrency = 3) {
  const results = new Array(array.length);
  let currentIndex = 0;
  
  async function worker() {
    while (currentIndex < array.length) {
      const index = currentIndex++;  // claim this index
      results[index] = await mapper(array[index], index);
    }
  }
  
  // Start `concurrency` workers
  const workers = Array.from({ length: Math.min(concurrency, array.length) }, () => worker());
  
  await Promise.all(workers);
  
  return results;
}
```

**How it works:**
- Each worker runs in a loop, claiming the next index
- Multiple workers run concurrently, limited to `concurrency`
- When a worker finishes its task, it picks up the next one
- All workers run in parallel, throughput = `concurrency`
- Final `Promise.all` waits for all workers to complete
- `results[index]` preserves order

**Simpler alternative with `p-limit`-style semaphore:**

Libraries like `p-limit` provide this pattern out of the box.

---

## Interview Q&A — My Model Answers

### Q1: How does async/await work under the hood?

**Ideal Answer:**

- async/await is syntactic sugar over Promises
- An `async` function is transformed into a function that returns a Promise — whatever you `return` becomes the resolved value, and any thrown error becomes a rejection
- The `await` keyword pauses execution of the async function until a Promise settles
- Under the hood, JavaScript suspends the function at the await point, converts the rest of the function body into a microtask, and when the awaited promise resolves, schedules that microtask to run
- Importantly, the code BEFORE the first `await` runs synchronously when the async function is called — only the code AFTER `await` becomes async
- Even `await` with a non-promise value (like `await 42`) creates a microtask boundary because the engine wraps non-promises in `Promise.resolve()`
- This means async/await doesn't actually make code wait in the sense of blocking — it lets you write async code that LOOKS synchronous while maintaining proper non-blocking behavior

### Q2: Sequential await vs Promise.all?

**Ideal Answer:**

- Use sequential `await` only when operations DEPEND on each other — when step 2 needs the result of step 1
- Otherwise, always prefer `Promise.all` for parallel execution
- A common mistake is writing `const a = await fetchA(); const b = await fetchB();` when fetchA and fetchB are independent — this runs them sequentially, taking 2x the time
- The correct pattern is `const [a, b] = await Promise.all([fetchA(), fetchB()]);` which runs them in parallel
- For very large arrays where firing all requests at once would overwhelm the server, use a concurrency-limited approach — either manually with workers, or with a library like p-limit
- NEVER use `await` inside `forEach` because forEach doesn't handle async callbacks — for sequential loops, use `for...of`; for parallel, use `Promise.all(array.map(asyncFn))`

### Q3: try/catch vs .catch()?

**Ideal Answer:**

- They achieve the same goal — handling promise rejections — but differ in syntax and ergonomics
- **try/catch** — works with async/await and feels synchronous. One try block can cover multiple awaits, making error handling linear and easy to read. Also lets you use normal control flow like early returns
- **.catch()** — chains onto a promise and catches rejections from anywhere earlier in the chain. It's more functional and works with raw promises (no async function required)
- For async/await code, try/catch is usually cleaner — especially for complex flows with multiple branches
- For simple chains or when mixing with other promise combinators, `.catch()` can be more concise
- One gotcha: if you `return promise` instead of `return await promise` inside a try block, rejections from that promise escape the try/catch because the function returns before they happen — always `return await` inside try blocks for error handling to work

### Q4: What happens when you throw in async?

**Ideal Answer:**

- Throwing inside an async function REJECTS the promise returned by that function
- The thrown value becomes the rejection reason
- So `async function foo() { throw new Error('oops'); }` is equivalent to `function foo() { return Promise.reject(new Error('oops')); }`
- Two implications:
  - You can catch async function errors with either try/catch (when using await) or `.catch()` (when using the promise directly)
  - Unhandled thrown errors in async functions become unhandled promise rejections — modern JS engines warn about these, and Node.js eventually treats them as process-crashing errors
- This is why top-level async code should always have error handling — either wrap the call in try/catch, attach .catch(), or the code can silently fail with just a console warning

### Q5: Why does await 42 create a microtask?

**Ideal Answer:**

- Because `await` always wraps its operand in `Promise.resolve()`, even for non-promise values
- So `await 42` is effectively `await Promise.resolve(42)`
- This behavior exists to make `await` predictable — the code after await ALWAYS runs asynchronously as a microtask, regardless of whether the awaited value was a promise, a primitive, or something else
- If `await 42` ran synchronously (just assigned 42 to the variable), it would create inconsistent behavior — code would sometimes run sync, sometimes async, depending on what was awaited
- By always creating a microtask boundary, the language guarantees predictable timing: everything after await is async
- This is an important consideration for performance — unnecessary awaits add microtask overhead
- The anti-pattern `return await nonAsyncValue()` adds an unnecessary microtask without benefit

---

## Key Takeaways

- `async` function ALWAYS returns a Promise
- `await` pauses function; code after becomes microtask
- Code BEFORE first await runs synchronously
- `await` on non-promise wraps in `Promise.resolve()` (still async!)
- Use try/catch for async/await error handling
- `return await` inside try to catch rejections; `return` outside
- Sequential await = independent ops running one at a time (wasteful)
- `Promise.all(array.map(fn))` = parallel (use this most of the time)
- `forEach` + `await` DOESN'T WAIT — use `for...of` or Promise.all
- Forgot await = floating promise = unhandled rejection risk

---

*Previous: [Day 2 — Implement Promise](../day-02/summary.md)*
*Next: [Day 4 — Promise Combinators](../day-04/summary.md)*
