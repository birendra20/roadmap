# Hoisting — Common Trap Questions

---

## Trap 1: Function-Scoped `var` Shadowing

```javascript
var x = 1;

function test() {
  console.log(x);  // ?
  var x = 2;
}

test();
```

**Output:** `undefined`

**Why:**

1. **Creation Phase of `test()`** — engine finds `var x = 2`, hoists `x` locally → initialized to `undefined`
2. **Local `x` shadows global `x = 1`** — JS looks up from innermost scope first. Since `test` has its own `x`, it never reaches the global
3. **Execution Phase** — `console.log(x)` runs. Local `x` exists but is still `undefined` (assignment `= 2` hasn't executed yet)

**Key insight:** The mere *presence* of `var x` anywhere in the function creates a local variable that shadows the global — even before the assignment line runs.

**Variations:**
- Remove `var x = 2` entirely → output is `1` (reads global)
- Change to `let x = 2` → `ReferenceError` (TDZ — same shadowing, but no access before declaration)

---

## Trap 2: `var` in a Loop (Classic Closure Bug)

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
```

**Output:** `3, 3, 3`

**Why:**

- `var i` is function-scoped (or global here), not block-scoped
- By the time the `setTimeout` callbacks run, the loop has finished and `i` is `3`
- All three callbacks share the **same** `i`

**Fix with `let`:**

```javascript
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 0, 1, 2 — each iteration gets its own block-scoped `i`
```

---

## Trap 3: Function Declaration vs Expression

```javascript
foo();  // ?
bar();  // ?

function foo() { console.log('foo'); }
var bar = function() { console.log('bar'); };
```

**Output:**
- `foo()` → `'foo'` ✅
- `bar()` → `TypeError: bar is not a function`

**Why:**

- `function foo` — fully hoisted (name + body available immediately)
- `var bar` — only the variable is hoisted as `undefined`. The function body is assigned during execution phase. Calling `undefined()` throws TypeError.

---

## Trap 4: Hoisting Priority — Function vs `var`

```javascript
console.log(foo);  // ?

var foo = 'hello';
function foo() { return 'world'; }

console.log(foo);  // ?
```

**Output:**
- First `console.log` → `[Function: foo]`
- Second `console.log` → `'hello'`

**Why:**

- **Creation Phase:** Function declarations are hoisted first (with body), then `var` declarations. Since `foo` already exists (as a function), the `var foo` declaration is ignored (no re-initialization)
- **Execution Phase:** `foo = 'hello'` assignment overwrites the function

---

## Trap 5: `let`/`const` in Same Scope — TDZ

```javascript
let x = 10;

if (true) {
  console.log(x);  // ?
  let x = 20;
}
```

**Output:** `ReferenceError: Cannot access 'x' before initialization`

**Why:**

- The `let x = 20` inside the block creates a **new** `x` scoped to that block
- This local `x` shadows the outer `x = 10`
- But the local `x` is in the TDZ until its declaration line
- So accessing it before `let x = 20` throws — even though an outer `x` exists

**Key insight:** TDZ shadowing works the same way as `var` shadowing — the local declaration takes priority — but instead of giving `undefined`, it throws.

---

## Trap 6: Hoisting Inside Conditionals

```javascript
console.log(typeof foo);  // ?

if (false) {
  var foo = 'hello';
}

console.log(foo);  // ?
```

**Output:**
- `typeof foo` → `'undefined'` (the string, not an error)
- `foo` → `undefined`

**Why:**

- `var` is hoisted regardless of whether the `if` block executes
- The declaration `var foo` is hoisted to the function/global scope
- But the assignment `= 'hello'` never runs (the condition is `false`)
- So `foo` exists but stays `undefined`

**With `let`:** This wouldn't hoist outside the block at all — `typeof foo` would throw a ReferenceError.

---

## Trap 7: Named Function Expression

```javascript
var foo = function bar() {
  console.log(typeof bar);  // ?
};

foo();
console.log(typeof bar);  // ?
```

**Output:**
- Inside: `'function'`
- Outside: `'undefined'`

**Why:**

- In a named function expression, the name (`bar`) is only accessible **inside** the function body
- Outside, only the variable `foo` references the function
- `bar` is not hoisted to the outer scope

---

## Quick Reference: What Throws What

| Scenario | `var` | `let`/`const` | Function Declaration |
|----------|-------|---------------|---------------------|
| Access before declaration | `undefined` | `ReferenceError` (TDZ) | Works fully |
| Call before declaration (expression) | `TypeError` | `ReferenceError` (TDZ) | N/A |
| Inside `if(false)` block | Hoisted as `undefined` | Not hoisted outside block | Behavior varies by engine |
| Duplicate declaration | Allowed (ignored) | `SyntaxError` | Overwrites previous |

---

*Related: [Execution Context & Hoisting](./01-execution-context-hoisting.md)*
