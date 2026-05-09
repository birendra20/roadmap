# Week 3, Day 2 — Currying & Partial Application

## Interview-Ready Definition

**Currying** transforms a function with multiple arguments `f(a, b, c)` into a chain of unary functions `f(a)(b)(c)`. Each call returns a new function that accepts the next argument, until all arguments are collected and the original function executes.

**Partial application** fixes some arguments of a function, returning a new function that takes the remaining arguments. Unlike currying (which always produces unary functions), partial application can fix any number of arguments at once.

## Implementations

```javascript
// Curry — supports both f(a)(b)(c) AND f(a, b)(c) AND f(a, b, c)
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function(...moreArgs) {
      return curried.apply(this, [...args, ...moreArgs]);
    };
  };
}

// Partial — fix some args, return function for rest
function partial(fn, ...preset) {
  return function(...later) {
    return fn.apply(this, [...preset, ...later]);
  };
}

// Infinite curry: sum(1)(2)(3)...() — call with no args to get result
function sum(a) {
  return function next(b) {
    if (b === undefined) return a;
    return sum(a + b);
  };
}
// sum(1)(2)(3)() → 6
```

## Key Points
- `fn.length` = number of declared parameters (how curry knows when to execute)
- Curry supports flexible arity: `f(1)(2)(3)` AND `f(1, 2)(3)` AND `f(1, 2, 3)`
- Partial is simpler — just prepend fixed args
- Infinite curry uses termination signal (empty call or `.valueOf()`)

## Practice
- Implement `curry(fn)` from scratch
- Implement `sum(1)(2)(3)...()`
- Implement `partial(fn, ...args)`
