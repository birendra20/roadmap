# Callbacks & Callback Hell

## Interview-Ready Definition

A **callback** is a function passed as an argument to another function, to be "called back" (executed) at a later time — usually when some async operation completes or an event occurs. Callbacks are JavaScript's original mechanism for handling asynchronous operations, before Promises and async/await existed.

**Callback hell** (also called the "pyramid of doom") is the problem that arises when multiple async operations depend on each other — nested callbacks create deeply indented, hard-to-read code that's difficult to maintain and error-prone. This pattern was the primary motivation for introducing Promises in ES6.

The **error-first callback pattern** (popularized by Node.js) is a convention where the first argument passed to a callback is an error object (or null if no error), and subsequent arguments are the result. This standardizes error handling across async code.

---

## Why This Matters

Understanding callbacks is foundational. Promises and async/await were built to SOLVE callback problems. If you don't understand the problems, you can't appreciate why Promises exist or explain the trade-offs in an interview.

---

## What is a Callback?

### The Basic Pattern

```javascript
// A function that takes another function as a parameter
function doSomething(callback) {
  // Do some work...
  callback();  // "Call back" the passed function
}

function onComplete() {
  console.log('Done!');
}

doSomething(onComplete);  // "Done!"
```

### Synchronous vs Asynchronous Callbacks

**Synchronous callback** — executed immediately:

```javascript
[1, 2, 3].map(n => n * 2);      // The arrow fn is a sync callback
[1, 2, 3].forEach(n => console.log(n));
```

**Asynchronous callback** — executed later (after I/O, timer, event):

```javascript
setTimeout(() => console.log('later'), 1000);  // fires after 1s
document.getElementById('btn').addEventListener('click', () => {...});
fs.readFile('file.txt', (err, data) => {...});
```

---

## Why Callbacks Were Needed

JavaScript is single-threaded. Without async handling, a slow operation would freeze the entire page:

```javascript
// ❌ Imagine if this were sync (it's not, but imagine):
const data = readFileFromDisk('huge-file.txt');  // blocks for 2 seconds
render();  // UI frozen for 2 seconds
```

Callbacks let you say: "Start this work, don't block, and call me back when done":

```javascript
// ✅ Non-blocking async
readFileFromDisk('huge-file.txt', (err, data) => {
  render(data);
});
// Code continues immediately — UI stays responsive
```

---

## Error-First Callback Pattern (Node.js Convention)

The first argument is ALWAYS the error (or `null` if no error):

```javascript
fs.readFile('file.txt', (err, data) => {
  if (err) {
    console.error('Failed:', err);
    return;  // important: don't continue on error
  }
  console.log('Got data:', data);
});
```

### Why This Convention?

- **Forces you to think about errors** — you see `err` right there
- **Standardized** — every Node API follows this
- **Explicit** — errors aren't silent; you must handle them

### Writing Your Own Error-First Callback

```javascript
function divide(a, b, callback) {
  if (b === 0) {
    callback(new Error('Cannot divide by zero'));
    return;
  }
  callback(null, a / b);  // first arg null = no error
}

divide(10, 2, (err, result) => {
  if (err) return console.error(err);
  console.log(result);  // 5
});

divide(10, 0, (err, result) => {
  if (err) return console.error(err.message);  // "Cannot divide by zero"
  console.log(result);
});
```

---

## Callback Hell (The Pyramid of Doom)

The core problem: async operations that depend on each other create deeply nested callbacks.

### Example: Sequential Async Operations

```javascript
// Login → Get user → Get posts → Get comments
login(username, password, (err, user) => {
  if (err) return handleError(err);
  
  getUser(user.id, (err, profile) => {
    if (err) return handleError(err);
    
    getPosts(profile.id, (err, posts) => {
      if (err) return handleError(err);
      
      getComments(posts[0].id, (err, comments) => {
        if (err) return handleError(err);
        
        // Finally! But look at this nesting...
        render({ user, profile, posts, comments });
      });
    });
  });
});
```

### Problems with Callback Hell

| Problem | Consequence |
|---------|-------------|
| Deep nesting | Hard to read, scroll horizontally |
| Duplicated error handling | Every level needs `if (err)` check |
| Hard to refactor | Extract a step? Complex rewiring |
| Hard to handle parallel ops | `Promise.all` vs manual counting |
| Inversion of control | You give control to the callback caller, who might call it multiple times, never, or throw |
| Hard to debug | Stack traces get messy across async boundaries |

### The "Inversion of Control" Problem (Important!)

When you pass a callback to a library, you're trusting them to:
1. Call it (they might forget)
2. Call it only once (they might call multiple times)
3. Call it with the right arguments
4. Call it at the right time
5. Not throw if the callback throws

```javascript
// A buggy library:
processData(data, (err, result) => {
  console.log('done');
});

// processData might:
// - Call callback twice (double execution of "done" logic)
// - Never call it (your code hangs)
// - Call it with wrong arguments
// - Not catch exceptions inside your callback
```

**Promises fix this** by providing a controlled, guaranteed resolution.

---

## How to Flatten Callback Hell (Before Promises)

### Technique 1: Named Functions

```javascript
function handleLogin(err, user) {
  if (err) return handleError(err);
  getUser(user.id, handleUser);
}

function handleUser(err, profile) {
  if (err) return handleError(err);
  getPosts(profile.id, handlePosts);
}

function handlePosts(err, posts) {
  if (err) return handleError(err);
  getComments(posts[0].id, handleComments);
}

function handleComments(err, comments) {
  if (err) return handleError(err);
  render({ comments });
}

login(username, password, handleLogin);
```

Flatter, but now logic is scattered across 4 functions.

### Technique 2: Modularize

Break each step into its own module. Still messy for sharing data between steps.

### Technique 3: Control-Flow Libraries (Legacy)

Libraries like `async.js` provided utilities:

```javascript
async.waterfall([
  cb => login(username, password, cb),
  (user, cb) => getUser(user.id, cb),
  (profile, cb) => getPosts(profile.id, cb),
  (posts, cb) => getComments(posts[0].id, cb),
], (err, result) => {
  if (err) return handleError(err);
  render(result);
});
```

Better, but still third-party.

### The Real Fix: Promises

```javascript
// Clean, chainable, readable
login(username, password)
  .then(user => getUser(user.id))
  .then(profile => getPosts(profile.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => render({ comments }))
  .catch(handleError);
```

One `.catch()` handles errors at any level. Flat chain. Easy to refactor.

---

## Converting Callbacks to Promises (Promisify)

Node.js has `util.promisify`, but understanding how to do it manually is useful:

```javascript
// Callback-based
function readFile(path, callback) {
  fs.readFile(path, 'utf-8', callback);
}

// Promise-based version
function readFilePromise(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, 'utf-8', (err, data) => {
      if (err) reject(err);
      else resolve(data);
    });
  });
}

// Usage
readFilePromise('file.txt')
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

### Generic `promisify` Function

```javascript
function promisify(fn) {
  return function(...args) {
    return new Promise((resolve, reject) => {
      fn(...args, (err, result) => {
        if (err) reject(err);
        else resolve(result);
      });
    });
  };
}

// Usage
const readFilePromise = promisify(fs.readFile);
readFilePromise('file.txt', 'utf-8').then(data => console.log(data));
```

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" at the bottom.**

---

### Question 1

Rewrite this callback-based code using promises (assume the functions have promise versions):

```javascript
loginUser(username, password, (err, user) => {
  if (err) return showError(err);
  loadProfile(user.id, (err, profile) => {
    if (err) return showError(err);
    loadDashboard(profile, (err, data) => {
      if (err) return showError(err);
      render(data);
    });
  });
});
```

**Your promise-based version:**

```javascript

```

---

### Question 2

Implement a `promisify` function that converts any error-first callback style function to a promise-returning function:

```javascript
function promisify(fn) {
  // Your implementation
}

// Test with a dummy function
function delayedDouble(n, callback) {
  setTimeout(() => {
    if (n < 0) callback(new Error('Negative not allowed'));
    else callback(null, n * 2);
  }, 100);
}

const doublePromise = promisify(delayedDouble);

doublePromise(5).then(v => console.log(v));      // 10
doublePromise(-1).catch(err => console.log(err.message));  // "Negative not allowed"
```

**Your implementation:**

```javascript

```

---

### Question 3

What's the output of this code? Why?

```javascript
function asyncOp(value, callback) {
  if (value > 0) callback(null, value * 2);
}

let counter = 0;
asyncOp(5, (err, result) => {
  counter++;
  console.log(counter, result);
});

asyncOp(-1, (err, result) => {
  counter++;
  console.log(counter, result);
});

console.log('final counter:', counter);
```

**Your answer:** _____

**What's the bug in `asyncOp`?** _____

---

### Question 4

Convert this callback-based sequential code to use `Promise.all` (assume promise versions exist):

```javascript
// Sequential — slow (each waits for previous)
getUser(1, (err, u1) => {
  getUser(2, (err, u2) => {
    getUser(3, (err, u3) => {
      console.log([u1, u2, u3]);
    });
  });
});
```

**Your Promise.all version (parallel — fast):**

```javascript

```

---

### Question 5 — Build It

Implement a `runInSequence` function that takes an array of async functions (callback-style) and runs them one after another, passing the result of each to the next:

```javascript
function runInSequence(tasks, finalCallback) {
  // tasks is an array of functions like: (input, callback) => {...}
  // Your implementation
}

// Usage:
runInSequence([
  (input, cb) => cb(null, input + 1),       // takes nothing, returns 1
  (input, cb) => cb(null, input * 2),       // takes 1, returns 2
  (input, cb) => cb(null, input + 10),      // takes 2, returns 12
], (err, result) => {
  console.log(result);  // 12
});
```

Hint: Start with a "seed" value (can be undefined) and reduce through the tasks.

**Your implementation:**

```javascript

```

---

### Question 6 — Build It

Implement a `runInParallel` function that runs multiple callbacks concurrently and calls the final callback with ALL results:

```javascript
function runInParallel(tasks, finalCallback) {
  // tasks is an array of functions like: (callback) => {...}
  // callback(err, result)
  // Your implementation
}

// Usage:
runInParallel([
  cb => setTimeout(() => cb(null, 'a'), 100),
  cb => setTimeout(() => cb(null, 'b'), 50),
  cb => setTimeout(() => cb(null, 'c'), 150),
], (err, results) => {
  console.log(results);  // ['a', 'b', 'c'] — in ORIGINAL order, not completion order
});
```

Key points:
- Results should be in the same order as tasks, NOT completion order
- Call finalCallback only once (when all complete or first error)
- Handle errors (if ANY task errors, call finalCallback with the error)

**Your implementation:**

```javascript

```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is a callback?

**Your answer:**

_____

---

### Q2: What is callback hell and why is it problematic?

**Your answer:**

_____

---

### Q3: What is the error-first callback pattern?

**Your answer:**

_____

---

### Q4: How do Promises solve callback problems?

**Your answer:**

_____

---

### Q5: What is "inversion of control" in the context of callbacks?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Promise Version

```javascript
loginUser(username, password)
  .then(user => loadProfile(user.id))
  .then(profile => loadDashboard(profile))
  .then(data => render(data))
  .catch(showError);
```

Or with async/await (even cleaner):

```javascript
async function load() {
  try {
    const user = await loginUser(username, password);
    const profile = await loadProfile(user.id);
    const data = await loadDashboard(profile);
    render(data);
  } catch (err) {
    showError(err);
  }
}
```

**Benefits of promise version:**
- Flat structure (no pyramid)
- ONE error handler (`.catch`) for all steps
- Easier to add/remove steps
- Easier to parallelize parts

### Question 2 — `promisify` Implementation

```javascript
function promisify(fn) {
  return function(...args) {
    return new Promise((resolve, reject) => {
      fn.call(this, ...args, (err, result) => {
        if (err) reject(err);
        else resolve(result);
      });
    });
  };
}
```

**Key details:**
- Returns a new function (factory pattern)
- `...args` collects all arguments EXCEPT the callback
- Append our own callback as the last argument to the original fn
- Use `fn.call(this, ...)` to preserve `this` context
- Resolve on success, reject on error

### Question 3 — Answer: `final counter: 0, 1 10`

**Why:**
1. Sync code runs first. `asyncOp(5, cb)` is called with `value > 0`, so callback runs SYNCHRONOUSLY (no async boundary). `counter = 1`, logs `1 10`.
2. `asyncOp(-1, cb)` is called with `value < 0`. The function doesn't call callback at all (no else branch). Silent failure.
3. `console.log('final counter:', counter)` logs `final counter: 1`.

Wait, but `asyncOp(5)` callback runs BEFORE `console.log('final counter')`? Yes! Because this callback is SYNCHRONOUS — the function calls it immediately.

**Actual output:**
```
1 10
final counter: 1
```

**Bugs in `asyncOp`:**
1. **Not consistently async** — sometimes calls callback synchronously, sometimes not at all. This is a classic Zalgo/unsafe callback pattern. You don't know if your callback runs sync or async.
2. **Silently ignores negative values** — callback is never called when `value <= 0`. The caller hangs forever.
3. **No error handling** — if `value` is 0, no callback is called, no error reported.

**Fix:**
```javascript
function asyncOp(value, callback) {
  setTimeout(() => {  // always async
    if (value > 0) callback(null, value * 2);
    else callback(new Error('Value must be positive'));
  }, 0);
}
```

This is why Promises are better — they GUARANTEE async execution and guaranteed single resolution.

### Question 4 — `Promise.all` Version

```javascript
Promise.all([
  getUser(1),
  getUser(2),
  getUser(3)
]).then(users => {
  console.log(users);  // [u1, u2, u3]
}).catch(err => {
  console.error(err);
});
```

**Benefits:**
- All 3 requests fire in PARALLEL (not sequential)
- Much faster if requests can be independent
- Single error handler
- Results in the same order as input

### Question 5 — `runInSequence` Implementation

```javascript
function runInSequence(tasks, finalCallback) {
  let index = 0;
  
  function next(err, result) {
    if (err) return finalCallback(err);
    if (index === tasks.length) return finalCallback(null, result);
    
    const task = tasks[index++];
    task(result, next);  // recursively continue
  }
  
  next(null, undefined);  // start with no error, no input
}
```

**How it works:**
- Maintain an index into tasks array
- `next` is the callback passed to each task
- On each callback, check if done; if not, run next task with previous result
- Recursion (actually iteration via CPS) progresses through the chain

### Question 6 — `runInParallel` Implementation

```javascript
function runInParallel(tasks, finalCallback) {
  const results = new Array(tasks.length);
  let completed = 0;
  let hasErrored = false;
  
  if (tasks.length === 0) {
    return finalCallback(null, []);
  }
  
  tasks.forEach((task, index) => {
    task((err, result) => {
      if (hasErrored) return;  // already errored, ignore
      
      if (err) {
        hasErrored = true;
        return finalCallback(err);
      }
      
      results[index] = result;  // place in correct position
      completed++;
      
      if (completed === tasks.length) {
        finalCallback(null, results);
      }
    });
  });
}
```

**Key design choices:**
- `results` array preserves ORDER (by index), not completion order
- `completed` counter tracks how many are done
- `hasErrored` flag prevents calling finalCallback twice
- Tasks fire concurrently (parallel, not sequential)
- Edge case: empty tasks array

This is essentially how `Promise.all` works internally!

---

## Interview Q&A — My Model Answers

### Q1: What is a callback?

**Ideal Answer:**

- A callback is a function passed as an argument to another function, intended to be executed — 'called back' — at some later point, typically when an async operation completes or an event occurs
- They're JavaScript's original mechanism for async programming, before Promises existed
- Callbacks come in two forms:
  - **Synchronous** — like `.map` or `.forEach` — called immediately in the same execution
  - **Asynchronous** — like setTimeout callbacks, event listeners, or Node.js I/O callbacks — called later when some operation finishes
- The most common pattern in Node.js is the **error-first callback**, where the first parameter is an error object (or null) and subsequent parameters are the result

### Q2: What is callback hell?

**Ideal Answer:**

- Callback hell — also called the **pyramid of doom** — is the code pattern that emerges when async operations depend on each other and must be chained
- Each async call requires nesting inside the previous callback, creating deeply indented code that grows rightward on the screen
- The problems are practical:
  - Duplicated error handling at every level
  - Difficulty refactoring individual steps
  - Hard to parallelize
  - Messy stack traces when debugging
- There's also **inversion of control** — you hand control to the function accepting your callback, trusting it to call back exactly once with correct arguments. A buggy library could call your callback twice, never, or with wrong data
- Promises solve this by providing a flat chainable syntax with one `.catch()` for all errors, and by guaranteeing the callback is called exactly once at exactly the right time
- Async/await makes it even cleaner by letting you write async code that LOOKS synchronous

### Q3: Error-first callback pattern?

**Ideal Answer:**

- It's a Node.js convention where the first argument passed to a callback is an error object (or null if no error), and subsequent arguments contain the result
- The pattern looks like `(err, result) => {...}`
- The value is that it forces explicit error handling — every callback starts with `if (err)` because the error parameter is right there in the signature
- Every Node I/O API follows this — fs.readFile, http.get, database drivers — so once you learn the pattern, it applies everywhere
- The main downside is that you can forget to handle the error (silent failures), and it's still subject to the inversion of control problems inherent to callbacks
- This is why the Node ecosystem has largely shifted to promise-based APIs (`fs.promises`, `util.promisify`)

### Q4: How do Promises solve callback problems?

**Ideal Answer:**

- Promises solve several callback problems:
  - **Flat chaining** — `.then().then().then()` instead of nested callbacks. No more pyramid of doom
  - **Unified error handling** — one `.catch()` at the end handles errors from any step. With callbacks, each level needed its own `if (err)`
  - **Guaranteed resolution** — a promise resolves or rejects exactly ONCE. With raw callbacks, you're trusting the caller to invoke your callback exactly once
  - **Synchronous-like composition** — values flow through `.then` like a return statement chain. With callbacks, passing data between steps requires explicit plumbing
  - **Combinators** — Promise.all, Promise.race, Promise.allSettled for parallel operations. Manual coordination was required with callbacks
  - **Integration with async/await** — promises enable the async/await syntax, which makes async code read like synchronous code
- Essentially, promises give you a first-class async value type instead of passing functions around

### Q5: What is inversion of control?

**Ideal Answer:**

- When you pass a callback to a function, you're giving that function control over when, how, and whether your code runs
- You're trusting the other function to:
  - Actually call your callback (it might forget)
  - Call it only ONCE (it might call multiple times, causing side effects to repeat)
  - Call it with correct arguments
  - Handle errors in your callback (if your callback throws, the library might crash or silently swallow the error)
  - Not delay it indefinitely
- A buggy library could violate any of these assumptions, leading to bugs that are hard to track down
- You've inverted control of your own code to external code
- Promises restore control because the promise object is a first-class value YOU own
  - The library can only resolve or reject it once — subsequent calls are ignored
  - If you chain `.then` and an error is thrown, it propagates down predictably
  - You're no longer at the mercy of the library's callback discipline

---

## Key Takeaways

- Callbacks: functions passed to other functions, called later
- Error-first pattern: `(err, result) => {...}` — Node convention
- Callback hell = pyramid of doom (deep nesting, duplicated errors)
- Inversion of control = trusting caller to invoke callback correctly
- Promises fix: flat chains, one .catch, guaranteed single resolution
- `promisify` converts callback-based APIs to promise-based
- Sequential vs parallel: `.then` chain vs `Promise.all`

---

*Next: [Day 2 — Implement Promise from Scratch](../day-02/summary.md)*
