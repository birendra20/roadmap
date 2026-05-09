# Week 3, Day 3 — Deep Clone & Deep Equal

## Interview-Ready Definition

**Deep clone** creates a completely independent copy of an object — including all nested objects, arrays, dates, maps, sets, and other complex types. Changes to the clone don't affect the original (unlike shallow copy with spread `{...obj}` which only copies one level deep).

**Deep equal** compares two values recursively — checking that all nested properties are equal by value, not by reference. `{a: {b: 1}} === {a: {b: 1}}` is `false` (different references), but `deepEqual({a: {b: 1}}, {a: {b: 1}})` is `true`.

## Implementations

```javascript
// Deep Clone — handles objects, arrays, Date, RegExp, Map, Set, circular refs
function deepClone(obj, seen = new WeakMap()) {
  // Primitives and null
  if (obj === null || typeof obj !== 'object') return obj;
  
  // Circular reference detection
  if (seen.has(obj)) return seen.get(obj);
  
  // Special types
  if (obj instanceof Date) return new Date(obj.getTime());
  if (obj instanceof RegExp) return new RegExp(obj.source, obj.flags);
  if (obj instanceof Map) {
    const map = new Map();
    seen.set(obj, map);
    obj.forEach((val, key) => map.set(deepClone(key, seen), deepClone(val, seen)));
    return map;
  }
  if (obj instanceof Set) {
    const set = new Set();
    seen.set(obj, set);
    obj.forEach(val => set.add(deepClone(val, seen)));
    return set;
  }
  
  // Arrays and plain objects
  const clone = Array.isArray(obj) ? [] : {};
  seen.set(obj, clone);
  
  for (const key of Object.keys(obj)) {
    clone[key] = deepClone(obj[key], seen);
  }
  
  return clone;
}

// Deep Equal
function deepEqual(a, b) {
  // Same reference or both primitives with same value
  if (a === b) return true;
  
  // Null/undefined check
  if (a == null || b == null) return false;
  
  // Type check
  if (typeof a !== typeof b) return false;
  
  // Date comparison
  if (a instanceof Date && b instanceof Date) {
    return a.getTime() === b.getTime();
  }
  
  // Array/Object
  if (typeof a === 'object') {
    const keysA = Object.keys(a);
    const keysB = Object.keys(b);
    
    if (keysA.length !== keysB.length) return false;
    
    return keysA.every(key => deepEqual(a[key], b[key]));
  }
  
  return false;
}
```

## Key Points
- **WeakMap** for circular reference detection (prevents infinite recursion)
- Handle special types: Date, RegExp, Map, Set (not just plain objects)
- `structuredClone()` is the modern native alternative (but doesn't clone functions)
- Deep equal: check key count first (fast fail), then recurse
- `JSON.parse(JSON.stringify(obj))` is a quick hack but loses: functions, undefined, Date, RegExp, Map, Set, circular refs

## Practice
- Implement `deepClone` handling circular references
- Implement `deepEqual` for nested objects/arrays
- Explain why `JSON.parse(JSON.stringify())` is insufficient
