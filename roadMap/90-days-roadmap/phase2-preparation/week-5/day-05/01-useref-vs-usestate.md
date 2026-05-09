# useRef vs useState

## What is useRef?

### Interview-Ready Definition

useRef is a hook that returns a **mutable object** `{ current: value }` that:

1. **Persists across renders** — same object reference every time the component renders
2. **Does NOT trigger a re-render** when `.current` is mutated
3. Acts as a "box" outside of React's rendering system — React doesn't watch or diff it

```jsx
const myRef = useRef(initialValue);
// myRef = { current: initialValue }

myRef.current = 'new value'; // ✅ Mutates silently — no re-render!
```

### Mental Model

> **useState** = a value that React WATCHES. Change it → React re-renders.
> **useRef** = a box that React IGNORES. Change it → nothing happens visually.

It's like a class instance variable — a place to store mutable data that doesn't affect what's on screen.

---

## Core Difference: useState vs useRef

```jsx
function Demo() {
  const [stateVal, setStateVal] = useState(0);
  const refVal = useRef(0);

  function handleClick() {
    setStateVal(stateVal + 1);  // Triggers re-render
    refVal.current += 1;         // Silent — no re-render
    
    console.log('state:', stateVal);      // OLD value (closure)
    console.log('ref:', refVal.current);  // NEW value immediately!
  }
}
```

| | useState | useRef |
|--|---------|--------|
| Triggers re-render on change? | ✅ Yes | ❌ No |
| Value persists across renders? | ✅ Yes | ✅ Yes |
| Reading gives latest value? | ❌ No (closure from current render) | ✅ Yes (always `.current`) |
| When to read updated value | Next render | Immediately after mutation |
| Stored where? | Hook linked list (React diffs it) | Hook linked list (React ignores it) |

---

## Two Use Cases of useRef

### Use Case 1: Accessing DOM Elements

```jsx
function TextInput() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus(); // Direct DOM node access
  }

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={handleFocus}>Focus Input</button>
    </>
  );
}
```

When you pass a ref to a JSX element's `ref` prop, React sets `ref.current` to the actual DOM node after mounting, and sets it back to `null` on unmount.

### Use Case 2: Storing Mutable Values That Don't Affect Rendering

```jsx
// Timer ID — need to clear it later, but changing it isn't visual
const timerRef = useRef(null);
function start() {
  timerRef.current = setInterval(() => { /* ... */ }, 1000);
}
function stop() {
  clearInterval(timerRef.current);
}

// Tracking mount status — prevent setState after unmount
const isMountedRef = useRef(false);
useEffect(() => {
  isMountedRef.current = true;
  return () => { isMountedRef.current = false; };
}, []);

// Render count (debugging)
const renderCount = useRef(0);
renderCount.current += 1; // Increments silently every render
```

---

## Building `usePrevious` Hook

Classic interview question: "How would you track the previous value of a prop or state?"

```jsx
function usePrevious(value) {
  const ref = useRef();
  
  useEffect(() => {
    ref.current = value;
  });
  
  return ref.current;
}

// Usage:
function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);
  
  return <p>Now: {count}, Before: {prevCount}</p>;
}
```

### How It Works — Step by Step

| Render | `value` | `ref.current` during render | Returns | After effect |
|--------|---------|---------------------------|---------|-------------|
| 1 | 'hello' | undefined | undefined | ref.current = 'hello' |
| 2 | 'world' | 'hello' | 'hello' ✅ | ref.current = 'world' |
| 3 | 'foo' | 'world' | 'world' ✅ | ref.current = 'foo' |

### Why this works:
- During render, `ref.current` still holds the value set by the LAST effect (previous render)
- After render, the effect updates it to the current value
- You always read "one render behind"

### Why useRef and not useState?
Updating the previous value is bookkeeping — it shouldn't trigger ANOTHER re-render. If you used useState, setting the previous value would cause an infinite render loop.

---

## Decision Guide: When to Use Which

**Ask yourself: "Does changing this value need to update what the user sees?"**

- **YES → useState**
- **NO → useRef**

### Specific Scenarios

| Scenario | Use | Why |
|----------|-----|-----|
| Counter displayed on screen | useState | User needs to SEE the change |
| Timer ID for clearInterval | useRef | Changing timer ID doesn't affect UI |
| Input value in a controlled form | useState | UI reflects what user types |
| Reference to a DOM element | useRef | Need to call .focus(), .scrollTo() |
| "Has the user scrolled?" flag | useRef | Used in logic, not displayed |
| Previous value of a prop | useRef | Bookkeeping, shouldn't trigger re-render |
| WebSocket instance | useRef | Persists across renders, not visual |
| Tracking if component is mounted | useRef | Prevents setState after unmount |
| Data fetched from API | useState | Needs to render on screen |
| AbortController for fetch | useRef | Internal mechanism, not displayed |

---

## Common Mistakes

### Mistake 1: Using useRef when you need a re-render

```jsx
// ❌ BAD: UI won't update!
function Counter() {
  const count = useRef(0);
  
  return (
    <div>
      <p>Count: {count.current}</p>
      <button onClick={() => { count.current += 1; }}>Increment</button>
    </div>
  );
}
// Screen shows "Count: 0" forever — React never re-renders
```

### Mistake 2: Using ref.current as a useEffect dependency

```jsx
// ❌ This does NOT work as expected
const myRef = useRef(0);

useEffect(() => {
  console.log(myRef.current);
}, [myRef.current]); // ⚠️ React doesn't track ref mutations!
// This dep never "changes" from React's perspective
// The effect won't re-run when you mutate myRef.current
```

**Why?** React compares dependency arrays between renders. But `myRef` is the same object reference every render, and React doesn't observe `.current` mutations. The dependency array comparison sees no change.

### Mistake 3: Expecting ref changes to be visible in JSX immediately

```jsx
// ❌ Confusing behavior
function App() {
  const ref = useRef(0);
  
  function handleClick() {
    ref.current += 1;
    // The <p> below still shows the old value until something ELSE causes a re-render
  }
  
  return <p>{ref.current}</p>; // Only updates when component re-renders for OTHER reasons
}
```

---

## Interview Q&A

**Q: What's the difference between useRef and useState?**

**Ideal Answer:**

- Both persist values across renders, but they differ in one critical way: `useState` triggers a re-render when updated, `useRef` does not
- **useState** — for values that affect what the user sees — form inputs, counters, fetched data. When you call the setter, React schedules a re-render and the component function runs again with the new value
- **useRef** — for values that DON'T affect the visual output — timer IDs, DOM references, previous values, mutable flags. Mutating `.current` is silent — React doesn't know it happened and won't re-render. Perfect for storing data used in logic or effects but shouldn't trigger UI updates
- The other difference is timing: `useState` gives you the value from the current render's closure (stale until next render), while `useRef.current` always reflects the latest mutation immediately

---

**Q: When would you use useRef over useState?**

**Ideal Answer:**

- Use `useRef` in four main scenarios:
  - **DOM access** — when you need to imperatively call methods like `.focus()`, `.scrollIntoView()`, or measure element dimensions
  - **Storing instance-like values** — timer IDs, WebSocket connections, AbortControllers — things that persist across renders but aren't displayed
  - **Avoiding stale closures** — when a long-lived callback (like setInterval) needs to read the latest value without re-running the effect. Keep a ref synced with state and read from the ref
  - **Tracking without re-rendering** — render counts, mount status, previous values. These are bookkeeping that shouldn't cause additional renders

---

**Q: Implement a `usePrevious` hook.**

**Ideal Answer:**

```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;
  });
  return ref.current;
}
```

- This works because during render, `ref.current` still holds the value from the previous effect run
- After render, the effect updates it to the current value — so you always read one render behind
- Use `useRef` instead of `useState` because updating the previous value is bookkeeping — using useState would trigger an infinite re-render loop

---

*Back to: [Day 5 Summary](./summary.md)*
