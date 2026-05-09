# Week 3, Day 5 — Flatten, Pipe, Compose

## Interview-Ready Definition

**Flatten** converts a nested array/object into a flat structure. Array flatten: `[[1, [2]], 3]` → `[1, 2, 3]`. Object flatten: `{a: {b: {c: 1}}}` → `{'a.b.c': 1}`.

**Pipe** composes functions left-to-right: `pipe(f, g, h)(x)` = `h(g(f(x)))`. Data flows through functions in reading order.

**Compose** composes functions right-to-left: `compose(f, g, h)(x)` = `f(g(h(x)))`. Mathematical composition order.

## Implementations

```javascript
// Array Flatten — to any depth
function flatten(arr, depth = Infinity) {
  if (depth === 0) return [...arr];
  
  return arr.reduce((acc, item) => {
    if (Array.isArray(item) && depth > 0) {
      acc.push(...flatten(item, depth - 1));
    } else {
      acc.push(item);
    }
    return acc;
  }, []);
}

// Or iterative (no recursion limit):
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];
  while (stack.length) {
    const item = stack.pop();
    if (Array.isArray(item)) {
      stack.push(...item);
    } else {
      result.unshift(item);
    }
  }
  return result;
}

// Object Flatten: { a: { b: { c: 1 } } } → { 'a.b.c': 1 }
function flattenObject(obj, prefix = '', result = {}) {
  for (const key in obj) {
    const fullKey = prefix ? `${prefix}.${key}` : key;
    
    if (typeof obj[key] === 'object' && obj[key] !== null && !Array.isArray(obj[key])) {
      flattenObject(obj[key], fullKey, result);
    } else {
      result[fullKey] = obj[key];
    }
  }
  return result;
}

// Unflatten: { 'a.b.c': 1 } → { a: { b: { c: 1 } } }
function unflattenObject(obj) {
  const result = {};
  for (const key in obj) {
    const parts = key.split('.');
    let current = result;
    for (let i = 0; i < parts.length - 1; i++) {
      if (!current[parts[i]]) current[parts[i]] = {};
      current = current[parts[i]];
    }
    current[parts[parts.length - 1]] = obj[key];
  }
  return result;
}

// Pipe: left-to-right composition
function pipe(...fns) {
  return function(x) {
    return fns.reduce((acc, fn) => fn(acc), x);
  };
}

// Compose: right-to-left composition
function compose(...fns) {
  return function(x) {
    return fns.reduceRight((acc, fn) => fn(acc), x);
  };
}
```

## Usage

```javascript
// Flatten
flatten([1, [2, [3, [4]]], 5]);        // [1, 2, 3, 4, 5]
flatten([1, [2, [3]]], 1);              // [1, 2, [3]] (depth 1)

// Object flatten
flattenObject({ a: { b: 1 }, c: { d: { e: 2 } } });
// { 'a.b': 1, 'c.d.e': 2 }

// Pipe
const transform = pipe(
  x => x + 1,
  x => x * 2,
  x => `Result: ${x}`
);
transform(5);  // "Result: 12" → (5+1=6, 6*2=12, format)

// Compose (same functions, opposite order)
const transform2 = compose(
  x => `Result: ${x}`,
  x => x * 2,
  x => x + 1
);
transform2(5);  // "Result: 12"
```

## Key Points
- `Array.prototype.flat(depth)` exists natively — but implementing shows understanding
- Object flatten: recursion with prefix accumulation
- Pipe = `reduce` (left-to-right), Compose = `reduceRight` (right-to-left)
- Pipe is more intuitive (reading order), Compose matches math notation
- Redux's `compose` is used for middleware: `compose(a, b, c)(store.dispatch)`

## Practice
- Implement `flatten(arr, depth)` with depth support
- Implement `flattenObject(obj)` and `unflattenObject(obj)`
- Implement `pipe` and `compose`
- Explain the difference between pipe and compose
