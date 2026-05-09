# Debounce & Throttle — Implement from Scratch

## Interview-Ready Definition

**Debounce** delays execution of a function until a specified time has passed since the LAST call. If the function is called again before the delay expires, the timer resets. Use case: search input — only fire API call after user stops typing.

**Throttle** ensures a function executes at most once per specified interval, regardless of how many times it's called. Use case: scroll/resize handlers — execute at most once every 100ms even if the event fires 60 times per second.

**Key difference:** Debounce waits for SILENCE (no calls for X ms). Throttle guarantees MAXIMUM FREQUENCY (at most once per X ms). Debounce may never fire if calls keep coming. Throttle always fires at regular intervals during continuous activity.

---

## Debounce Implementation

### Basic Version

```javascript
function debounce(fn, delay) {
  let timer;
  
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}
```

### With Leading & Trailing Options

```javascript
function debounce(fn, delay, { leading = false, trailing = true } = {}) {
  let timer;
  let lastArgs;
  
  return function(...args) {
    const isFirstCall = !timer;
    lastArgs = args;
    
    clearTimeout(timer);
    
    // Leading edge: fire immediately on first call
    if (leading && isFirstCall) {
      fn.apply(this, args);
    }
    
    timer = setTimeout(() => {
      // Trailing edge: fire after delay
      if (trailing && lastArgs) {
        fn.apply(this, lastArgs);
      }
      timer = null;
      lastArgs = null;
    }, delay);
  };
}
```

### With Cancel

```javascript
function debounce(fn, delay) {
  let timer;
  
  function debounced(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  }
  
  debounced.cancel = () => {
    clearTimeout(timer);
    timer = null;
  };
  
  return debounced;
}
```

### Usage

```javascript
const debouncedSearch = debounce((query) => {
  fetch(`/api/search?q=${query}`);
}, 300);

input.addEventListener('input', (e) => {
  debouncedSearch(e.target.value);
});

// Cancel on component unmount
debouncedSearch.cancel();
```

---

## Throttle Implementation

### Basic Version (Leading Edge)

```javascript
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

### With Leading & Trailing

```javascript
function throttle(fn, interval, { leading = true, trailing = true } = {}) {
  let lastTime = 0;
  let timer = null;
  
  return function(...args) {
    const now = Date.now();
    
    // If leading is false, pretend last call was now (skip first)
    if (!leading && lastTime === 0) {
      lastTime = now;
    }
    
    const remaining = interval - (now - lastTime);
    
    if (remaining <= 0) {
      // Enough time passed — execute
      clearTimeout(timer);
      timer = null;
      lastTime = now;
      fn.apply(this, args);
    } else if (trailing && !timer) {
      // Schedule trailing call
      timer = setTimeout(() => {
        lastTime = leading ? Date.now() : 0;
        timer = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}
```

### With Cancel

```javascript
function throttle(fn, interval) {
  let lastTime = 0;
  let timer = null;
  
  function throttled(...args) {
    const now = Date.now();
    const remaining = interval - (now - lastTime);
    
    if (remaining <= 0) {
      clearTimeout(timer);
      timer = null;
      lastTime = now;
      fn.apply(this, args);
    } else if (!timer) {
      timer = setTimeout(() => {
        lastTime = Date.now();
        timer = null;
        fn.apply(this, args);
      }, remaining);
    }
  }
  
  throttled.cancel = () => {
    clearTimeout(timer);
    timer = null;
    lastTime = 0;
  };
  
  return throttled;
}
```

### Usage

```javascript
const throttledScroll = throttle(() => {
  console.log('Scroll position:', window.scrollY);
}, 100);

window.addEventListener('scroll', throttledScroll);
```

---

## Comparison

| | Debounce | Throttle |
|--|---------|----------|
| Fires when | After silence (no calls for X ms) | At most once per X ms |
| During rapid calls | Keeps resetting, may never fire | Fires at regular intervals |
| Use case | Search input, resize end, form validation | Scroll, mousemove, resize during |
| Analogy | Elevator door: resets timer when someone enters | Bus schedule: leaves every 10 min regardless |

### Visual Timeline

```
Events:  ─x─x─x─x─x─────────x─x─x─────
Debounce:─────────────────f───────────f── (fires after silence)
Throttle:─f─────f─────f───f───f─────f─── (fires at intervals)
```

---

## Practice Questions

### Question 1 — Build It

Implement `debounce(fn, delay)` from scratch. Must:
- Delay execution until `delay` ms after last call
- Preserve `this` context
- Pass all arguments through
- Include `.cancel()` method

```javascript
// Your implementation
```

---

### Question 2 — Build It

Implement `throttle(fn, interval)` from scratch. Must:
- Execute at most once per `interval` ms
- Fire on leading edge (first call executes immediately)
- Include trailing edge (last call during interval fires after interval)

```javascript
// Your implementation
```

---

### Question 3

What's the difference between debounce and throttle? Give a real-world example for each.

**Your answer:** _____

---

## My Answers

### Q3 — Difference

"Debounce waits for silence — it delays execution until no new calls come in for X milliseconds. If calls keep coming, it keeps resetting. Use case: search input — only fire the API call after the user stops typing for 300ms.

Throttle guarantees maximum frequency — it executes at most once per X milliseconds, regardless of how many times it's called. Use case: scroll handler — update a progress bar at most once every 100ms even though scroll events fire 60 times per second.

The key difference: during rapid continuous calls, debounce may never fire (keeps resetting), while throttle fires at regular intervals throughout."

---

*Next: [Day 2 — Currying & Partial Application](../day-02/summary.md)*
