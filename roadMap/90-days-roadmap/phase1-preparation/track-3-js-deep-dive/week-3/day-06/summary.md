# Week 3, Day 6 — Implement bind, call, apply

## Interview-Ready Definition

**`call`**, **`apply`**, and **`bind`** are methods on `Function.prototype` that let you explicitly set the `this` context when calling a function. `call` and `apply` invoke the function immediately (differing only in how arguments are passed — individually vs array). `bind` returns a NEW function with `this` permanently locked.

Implementing these polyfills is a classic interview question that tests understanding of `this` binding, the Symbol trick for temporary method attachment, and closure-based function factories.

## Implementations

```javascript
// myCall — invoke immediately with individual args
Function.prototype.myCall = function(context, ...args) {
  context = context ?? globalThis;  // handle null/undefined
  
  // Trick: temporarily attach function as a method on context
  const sym = Symbol();       // unique key — no collision
  context[sym] = this;        // `this` here = the function myCall was called on
  const result = context[sym](...args);  // call as method → `this` inside = context
  delete context[sym];        // clean up
  return result;
};

// myApply — invoke immediately with args array
Function.prototype.myApply = function(context, argsArray = []) {
  context = context ?? globalThis;
  const sym = Symbol();
  context[sym] = this;
  const result = context[sym](...argsArray);
  delete context[sym];
  return result;
};

// myBind — return new function with locked `this`
Function.prototype.myBind = function(context, ...boundArgs) {
  const fn = this;  // the original function
  
  return function(...newArgs) {
    return fn.apply(context, [...boundArgs, ...newArgs]);
  };
};

// Production myBind (handles `new` correctly)
Function.prototype.myBind = function(context, ...boundArgs) {
  const fn = this;
  
  function bound(...newArgs) {
    // If called with `new`, ignore bound context
    const isNew = this instanceof bound;
    return fn.apply(
      isNew ? this : context,
      [...boundArgs, ...newArgs]
    );
  }
  
  // Maintain prototype chain for `new`
  bound.prototype = Object.create(fn.prototype);
  return bound;
};
```

## The Symbol Trick Explained

```javascript
// Why we use Symbol for myCall:
context[sym] = this;        // Attach function as method
context[sym](...args);      // Call as method → implicit binding → this = context
delete context[sym];        // Remove — no side effects

// Why Symbol (not a string key)?
// A string like '__temp__' might collide with existing properties
// Symbol() is guaranteed unique — zero collision risk
```

## Key Points
- `call` vs `apply`: only difference is args format (individual vs array)
- `bind` returns a new function (doesn't execute)
- `bind` supports partial application: `fn.bind(ctx, arg1)(arg2)`
- Production `bind` must handle `new` (ignore bound context when used as constructor)
- The Symbol trick: attach function as method → implicit binding gives correct `this`
- `context ?? globalThis` handles null/undefined (default to global)

## Quick Reference

| Method | Executes? | Args format | Returns |
|--------|-----------|-------------|---------|
| `call` | ✅ Now | Individual: `fn.call(ctx, a, b)` | Function result |
| `apply` | ✅ Now | Array: `fn.apply(ctx, [a, b])` | Function result |
| `bind` | ❌ Later | Individual: `fn.bind(ctx, a)` | New bound function |

## Practice
- Implement `myCall` from scratch
- Implement `myApply` from scratch
- Implement `myBind` from scratch (basic + handles `new`)
- Explain the Symbol trick
- Explain why `bind` needs to handle `new`
