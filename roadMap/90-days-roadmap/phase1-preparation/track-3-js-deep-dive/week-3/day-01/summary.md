# Week 3, Day 1 — Debounce & Throttle

## Implementations
- `debounce(fn, delay)` — basic, with leading/trailing, with cancel
- `throttle(fn, interval)` — basic, with leading/trailing, with cancel

## Key Difference
- **Debounce:** waits for SILENCE (no calls for X ms) → search input
- **Throttle:** max FREQUENCY (at most once per X ms) → scroll/resize

## What to Memorize (Interview)
```javascript
// Debounce (~5 lines)
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// Throttle (~8 lines)
function throttle(fn, interval) {
  let lastTime = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}
```
