# useEffect Deep Dive

## What is useEffect, Really?

### Common Misconception

> ❌ "useEffect is like componentDidMount + componentDidUpdate + componentWillUnmount"

This creates the wrong mental model. It makes you think in terms of **lifecycle events**. React wants you to think in terms of **synchronization**.

### Correct Mental Model

> ✅ useEffect is a way to **synchronize a side effect with your component's state/props**. It says: "After rendering, run this code. If these specific values changed, run it again. When you're done with me, clean up."

### What is a "Side Effect"?

Anything that reaches outside the React rendering world:

| Side Effect | Example |
|------------|---------|
| API calls | `fetch('/api/users')` |
| DOM manipulation | `document.title = 'New Title'` |
| Subscriptions | WebSocket connections, event listeners |
| Timers | `setTimeout`, `setInterval` |
| Logging | `analytics.track('page_view')` |

**Why can't these go in the component body?** Because the component body runs in the Render Phase, which must be pure and may run multiple times (Fiber can restart it). Effects run in the Commit Phase, after the DOM is safely updated.

---

## When Does useEffect Actually Run?

### The Timeline

```mermaid
graph TD
    A[Component function runs<br/>Render Phase] --> B[React updates the DOM<br/>Commit Phase - mutation]
    B --> C[Browser paints the screen<br/>User sees the update]
    C --> D[useEffect runs<br/>Asynchronously, AFTER paint]
```

### Explanation:
- **Component function** — your JSX is calculated (Render Phase)
- **DOM updated** — React applies changes to real DOM
- **Browser paints** — user sees the new UI on screen
- **useEffect fires** — your side effect runs AFTER the user already sees the update

### useEffect vs useLayoutEffect

```mermaid
graph TD
    A[Component function runs] --> B[React updates the DOM]
    B --> C[useLayoutEffect runs<br/>Synchronously, BEFORE paint]
    C --> D[Browser paints the screen]
    D --> E[useEffect runs<br/>Asynchronously, AFTER paint]
```

### Key difference:
- **useEffect** — non-blocking, runs after paint. Use for most side effects (API calls, subscriptions, logging)
- **useLayoutEffect** — blocking, runs before paint. Use ONLY when you need to measure/mutate DOM before user sees it (e.g., tooltip positioning, scroll restoration)

| | useEffect | useLayoutEffect |
|--|-----------|-----------------|
| When it runs | After browser paint | Before browser paint |
| Blocks visual update? | ❌ No | ✅ Yes |
| Use for | API calls, subscriptions, timers | DOM measurements, preventing flicker |
| Performance impact | None (non-blocking) | Can delay paint if slow |

---

## The Dependency Array — Three Behaviors

### 1. No dependency array — runs after EVERY render

```jsx
useEffect(() => {
  console.log('I run after every single render');
  // ⚠️ Usually a bug — rarely what you want
});
```

**When to use:** Almost never. Maybe for debugging or logging every render.

### 2. Empty array `[]` — runs ONCE after first render

```jsx
useEffect(() => {
  console.log('I run once on mount');
  const ws = new WebSocket('wss://api.example.com');
  
  return () => ws.close(); // cleanup on unmount
}, []);
```

**When to use:** One-time setup — subscriptions, event listeners, initial data fetch.

### 3. With dependencies — runs when ANY dependency changes

```jsx
useEffect(() => {
  console.log('I run when count or name changes');
  document.title = `${name} (${count})`;
}, [count, name]);
```

**When to use:** Synchronizing with specific values — refetch when ID changes, update title when state changes.

---

## How React Decides Whether to Re-run

On every render, React compares the current dependency array with the previous one using **`Object.is()`** (strict equality):

```javascript
// React's internal check (simplified)
const prevDeps = [prevCount, prevName];
const nextDeps = [count, name];

const shouldRerun = prevDeps.some((dep, i) => !Object.is(dep, nextDeps[i]));
// If ANY value is different → re-run the effect
// If ALL values are the same → skip
```

### The Object Reference Trap

```jsx
// ❌ BUG: runs every render because {} !== {} (new object reference each time)
function UserProfile({ userId }) {
  const options = { page: 1, limit: 10 }; // NEW object every render!
  
  useEffect(() => {
    fetchUser(userId, options);
  }, [userId, options]); // options is always "different" → infinite loop!
}
```

**Why?** `{ page: 1 }` created in render body is a new object reference every render. `Object.is({page:1}, {page:1})` is `false`.

### Fixes:

```jsx
// Fix 1: Use primitive values directly
useEffect(() => {
  fetchUser(userId, { page, limit });
}, [userId, page, limit]); // primitives — stable comparison

// Fix 2: Memoize the object
const options = useMemo(() => ({ page, limit }), [page, limit]);
useEffect(() => {
  fetchUser(userId, options);
}, [userId, options]); // only changes when page or limit changes

// Fix 3: Move object inside the effect
useEffect(() => {
  const options = { page: 1, limit: 10 };
  fetchUser(userId, options);
}, [userId]); // options doesn't need to be a dependency
```

---

## The Cleanup Function

### Syntax

```jsx
useEffect(() => {
  // SETUP: runs when effect fires
  const subscription = api.subscribe(channel);
  
  // CLEANUP: returned function
  return () => {
    subscription.unsubscribe();
  };
}, [channel]);
```

### When Does Cleanup Run?

| Scenario | What happens |
|----------|-------------|
| **First mount** | Setup runs. No cleanup (nothing to clean up yet). |
| **Dependency changes** | 1. Cleanup of OLD effect runs (with old values) → 2. New setup runs (with new values) |
| **Component unmounts** | Cleanup runs one final time |

### The Exact Order on Re-render

```
1. Component renders with NEW values
2. React updates the DOM
3. Browser paints
4. CLEANUP of PREVIOUS effect runs (with OLD closure values)
5. NEW effect setup runs (with CURRENT closure values)
```

**Important:** Cleanup runs with the values from the PREVIOUS render (its own closure), not the current render's values.

### Example: Channel Subscription

```jsx
// Render 1: channel = "sports"
useEffect(() => {
  api.subscribe("sports");        // subscribes to sports
  return () => api.unsubscribe("sports");  // will unsubscribe from sports
}, ["sports"]);

// Render 2: channel changes to "news"
// Step 1: Cleanup from render 1 runs → api.unsubscribe("sports")
// Step 2: New effect runs → api.subscribe("news")
```

This ensures you're never subscribed to a stale channel.

---

## The Stale Closure Problem

### The Bug

```jsx
function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      console.log('Count is:', count); // ⚠️ Always logs 0!
      setCount(count + 1);             // ⚠️ Always sets to 1!
    }, 1000);
    
    return () => clearInterval(interval);
  }, []); // Empty deps — captures count = 0 FOREVER
}
```

### Why It's Broken — Step by Step

1. Effect runs once on mount (empty deps `[]`)
2. The `setInterval` callback **captures** `count` from that moment → `count = 0`
3. Every second: reads `count` (still 0 in this closure), sets state to `0 + 1 = 1`
4. Component re-renders with `count = 1`, but the effect NEVER re-runs (empty deps)
5. The interval callback still has the OLD closure where `count = 0`

**Result:** count goes 0 → 1 → 1 → 1 → 1... instead of 0 → 1 → 2 → 3 → 4...

### Fix 1: Functional Update (Best for this case)

```jsx
useEffect(() => {
  const interval = setInterval(() => {
    setCount(prev => prev + 1); // ✅ Doesn't read count from closure
  }, 1000);
  return () => clearInterval(interval);
}, []);
```

**Why it works:** `prev => prev + 1` doesn't need `count` from the closure. React passes the latest state as `prev`.

### Fix 2: Add count to deps (Works but wasteful)

```jsx
useEffect(() => {
  const interval = setInterval(() => {
    setCount(count + 1);
  }, 1000);
  return () => clearInterval(interval);
}, [count]); // Re-runs every time count changes
```

**Problem:** Clears and recreates the interval every second. Works, but unnecessary overhead.

### Fix 3: useRef for mutable latest value

```jsx
function Timer() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);
  
  // Keep ref in sync with latest state
  useEffect(() => {
    countRef.current = count;
  }, [count]);
  
  useEffect(() => {
    const interval = setInterval(() => {
      console.log('Count is:', countRef.current); // ✅ Always latest!
      setCount(prev => prev + 1);
    }, 1000);
    return () => clearInterval(interval);
  }, []);
}
```

**Why it works:** `useRef` gives you a mutable `.current` property that persists across renders without triggering re-renders. The interval callback reads `countRef.current` which always points to the latest value.

### When to Use Which Fix

| Fix | Use when |
|-----|----------|
| Functional update `prev => ...` | You only need to UPDATE state based on previous state |
| Add to deps | Effect genuinely needs to re-run when value changes |
| useRef | You need to READ the latest value without re-running the effect |

---

## Common useEffect Patterns

### Data Fetching with Cleanup (Abort)

```jsx
useEffect(() => {
  const controller = new AbortController();
  
  async function fetchData() {
    try {
      const res = await fetch(`/api/user/${userId}`, {
        signal: controller.signal
      });
      const data = await res.json();
      setUser(data);
    } catch (err) {
      if (err.name !== 'AbortError') {
        setError(err);
      }
    }
  }
  
  fetchData();
  
  // Cleanup: abort the request if userId changes or component unmounts
  return () => controller.abort();
}, [userId]);
```

**Why abort?** If `userId` changes quickly (user clicking through a list), you don't want the response from the OLD request to overwrite the new one (race condition).

### Event Listener

```jsx
useEffect(() => {
  function handleResize() {
    setWidth(window.innerWidth);
  }
  
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize);
}, []); // Empty deps — only need to set up once
```

### Debounced Search

```jsx
useEffect(() => {
  const timer = setTimeout(() => {
    if (searchTerm) {
      fetchResults(searchTerm);
    }
  }, 300);
  
  // Cleanup: cancel previous timer if searchTerm changes within 300ms
  return () => clearTimeout(timer);
}, [searchTerm]);
```

**How this achieves debouncing:** Every keystroke triggers a new render → cleanup cancels the previous timer → new timer starts. Only the LAST timer (after 300ms of no typing) actually fires.

---

## Custom Hook: useInterval (Solves Stale Closure Elegantly)

```jsx
function useInterval(callback, delay) {
  const savedCallback = useRef(callback);
  
  // Update ref to latest callback on every render
  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);
  
  // Set up the interval (runs once)
  useEffect(() => {
    if (delay === null) return; // allow pausing
    
    const id = setInterval(() => {
      savedCallback.current(); // Always calls the LATEST callback
    }, delay);
    
    return () => clearInterval(id);
  }, [delay]);
}

// Usage:
function Timer() {
  const [count, setCount] = useState(0);
  
  useInterval(() => {
    setCount(count + 1); // ✅ No stale closure — callback ref is always fresh
  }, 1000);
}
```

**Why this works:** The interval never re-creates (stable delay), but the callback ref always points to the latest function (which has the latest closure values).

---

## Interview Q&A

**Q: Explain useEffect and when it runs.**

**Ideal Answer:**

"useEffect is React's mechanism for synchronizing side effects with component state and props. It runs asynchronously AFTER the browser has painted — meaning the user sees the updated UI before the effect fires. This is intentional so effects don't block visual updates.

The dependency array controls when it re-runs: no array means every render, empty array means once on mount, and specific dependencies mean it re-runs when those values change (compared with Object.is). The cleanup function runs before the next effect execution and on unmount — it receives the values from the previous render's closure, ensuring proper teardown of stale subscriptions or timers."

---

**Q: What is the stale closure problem in useEffect?**

**Ideal Answer:**

"When you use an empty dependency array, the effect runs once and the callback captures the state values from that initial render. If you set up a long-lived operation like setInterval inside that effect, the interval callback forever reads the stale initial values — it never sees updated state because the effect never re-runs to refresh the closure.

The fix depends on what you need: if you're updating state based on previous state, use the functional form `setState(prev => ...)` which doesn't need the closure value. If you need to read the latest value without re-running the effect, store it in a useRef that you keep synced. If the effect genuinely needs to re-run, add the value to the dependency array."

---

**Q: What's the difference between useEffect and useLayoutEffect?**

**Ideal Answer:**

"Both run after the DOM is updated, but at different times relative to the browser paint. useEffect runs asynchronously AFTER the browser paints — it's non-blocking and suitable for most side effects like API calls, subscriptions, and logging.

useLayoutEffect runs synchronously BEFORE the browser paints — it blocks the visual update. Use it only when you need to measure or mutate the DOM before the user sees it, like positioning a tooltip based on element dimensions or preventing a visual flicker. If your effect doesn't need DOM measurements, always prefer useEffect because useLayoutEffect can delay the paint and hurt perceived performance."

---

**Q: How would you handle a race condition in useEffect data fetching?**

**Ideal Answer:**

"When fetching data based on a changing dependency (like a userId), rapid changes can cause race conditions — an older request might resolve after a newer one, overwriting correct data with stale data.

The fix is to use AbortController. Create a controller in the effect, pass its signal to fetch, and abort it in the cleanup function. When the dependency changes, cleanup runs first (aborting the in-flight request), then the new effect fires a fresh request. The aborted request's catch block checks for AbortError and ignores it. This guarantees only the latest request's response is used."

---

*Back to: [Day 4 Summary](./summary.md)*
