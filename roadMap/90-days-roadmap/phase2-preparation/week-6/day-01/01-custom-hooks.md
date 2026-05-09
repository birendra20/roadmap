# Custom Hooks — Build 6 Production-Quality Hooks

## Why Custom Hooks Matter for Interviews

Custom hooks test:
- Can you extract reusable logic from components?
- Do you understand hook composition (using hooks inside hooks)?
- Do you handle edge cases (cleanup, error states, SSR)?
- Can you design a clean API (what does the consumer need)?

**Rule:** A custom hook is just a function that starts with `use` and calls other hooks inside it. It lets you share LOGIC (not UI) between components.

---

## Hook 1: useDebounce

### Problem It Solves

When a user types in a search box, you don't want to fire an API call on every keystroke. Wait until they STOP typing (e.g., 300ms pause), then fire once.

### How Debouncing Works

```
User types "h"   → start 300ms timer
User types "he"  → CANCEL old timer, start new 300ms timer  
User types "hel" → CANCEL old timer, start new 300ms timer
User stops       → 300ms passes → timer fires → value updates
```

### Implementation

```jsx
function useDebounce(value, delay = 300) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    // Set a timer to update the debounced value after delay
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // Cleanup: cancel the timer if value changes before delay expires
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### Line-by-Line Explanation
- `debouncedValue` starts as the initial value
- Every time `value` changes, the effect runs
- Effect sets a timer — after `delay` ms, update `debouncedValue`
- If `value` changes AGAIN before the timer fires, cleanup cancels the old timer
- Only the LAST timer (after user stops changing value) actually fires
- Consumer gets a value that only updates after the "quiet period"

### Usage

```jsx
function SearchPage() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      fetchSearchResults(debouncedQuery);
    }
  }, [debouncedQuery]); // Only fires when debounced value settles

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

### Interview Tip
If asked "implement debounce," clarify: do they want a utility function (like lodash debounce) or a React hook? The hook version leverages useEffect cleanup for automatic cancellation — much cleaner than managing timers manually.

---

## Hook 2: useFetch

### Problem It Solves

Data fetching is repetitive — loading state, error handling, abort on unmount/dependency change. This hook encapsulates all of it.

### Implementation

```jsx
function useFetch(url, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Don't fetch if no URL
    if (!url) {
      setLoading(false);
      return;
    }

    const controller = new AbortController();
    setLoading(true);
    setError(null);

    async function fetchData() {
      try {
        const response = await fetch(url, {
          ...options,
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }

        const json = await response.json();
        setData(json);
      } catch (err) {
        // Don't set error if request was intentionally aborted
        if (err.name !== 'AbortError') {
          setError(err);
        }
      } finally {
        // Only update loading if not aborted
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchData();

    // Cleanup: abort if url changes or component unmounts
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| AbortController | Prevents race conditions — old request can't overwrite new data |
| Check `AbortError` | Don't show error state for intentional cancellations |
| Check `!controller.signal.aborted` in finally | Don't update state on unmounted component |
| `response.ok` check | fetch doesn't throw on 404/500 — you must check manually |
| URL as only dependency | Options object would cause infinite loop (new ref each render) |

### Usage

```jsx
function UserProfile({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  return <div>{user.name}</div>;
}
```

### Interview Tip
Interviewers love asking about race conditions in data fetching. Always mention AbortController — it shows you understand async cleanup. Also mention that in production you'd likely use React Query/TanStack Query or SWR instead of a custom hook, but understanding the internals is important.

---

## Hook 3: useLocalStorage

### Problem It Solves

Persist state to localStorage so it survives page refreshes. Syncs React state with browser storage.

### Implementation

```jsx
function useLocalStorage(key, initialValue) {
  // Lazy initialization — only read localStorage once (on mount)
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.warn(`Error reading localStorage key "${key}":`, error);
      return initialValue;
    }
  });

  // Update localStorage whenever state changes
  const setValue = useCallback((value) => {
    try {
      // Allow value to be a function (like useState)
      const valueToStore = value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.warn(`Error setting localStorage key "${key}":`, error);
    }
  }, [key, storedValue]);

  return [storedValue, setValue];
}
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| Lazy initialization `useState(() => ...)` | Reads localStorage only once, not on every render |
| try/catch everywhere | localStorage can throw (private browsing, storage full, invalid JSON) |
| Supports functional updates | `setValue(prev => prev + 1)` works like useState |
| JSON.stringify/parse | Stores any serializable value, not just strings |
| useCallback on setValue | Stable reference for consumers who pass it as prop |

### Usage

```jsx
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  
  return (
    <button onClick={() => setTheme(t => t === 'light' ? 'dark' : 'light')}>
      Current: {theme}
    </button>
  );
}
// Value survives page refresh!
```

---

## Hook 4: useOnClickOutside

### Problem It Solves

Close a dropdown/modal/popover when the user clicks outside of it.

### Implementation

```jsx
function useOnClickOutside(ref, handler) {
  useEffect(() => {
    function listener(event) {
      // Do nothing if clicking inside the ref element or its children
      if (!ref.current || ref.current.contains(event.target)) {
        return;
      }
      handler(event);
    }

    document.addEventListener('mousedown', listener);
    document.addEventListener('touchstart', listener);

    return () => {
      document.removeEventListener('mousedown', listener);
      document.removeEventListener('touchstart', listener);
    };
  }, [ref, handler]);
}
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| `mousedown` not `click` | Fires earlier, feels more responsive to user |
| `touchstart` included | Mobile device support |
| `ref.current.contains(event.target)` | Checks if click was inside element OR any of its children |
| Guard `!ref.current` | Ref might not be attached yet (conditional rendering) |

### Usage

```jsx
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  const dropdownRef = useRef(null);

  useOnClickOutside(dropdownRef, () => setIsOpen(false));

  return (
    <div ref={dropdownRef}>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && <div className="menu">Menu content</div>}
    </div>
  );
}
```

### Interview Tip
If asked to build a dropdown in a machine coding round, using `useOnClickOutside` shows you think in reusable abstractions. Mention that you'd also handle Escape key for accessibility.

---

## Hook 5: useMediaQuery

### Problem It Solves

Respond to CSS media queries in JavaScript — show/hide components, change behavior based on screen size.

### Implementation

```jsx
function useMediaQuery(query) {
  const [matches, setMatches] = useState(() => {
    // SSR safety — window doesn't exist on server
    if (typeof window === 'undefined') return false;
    return window.matchMedia(query).matches;
  });

  useEffect(() => {
    if (typeof window === 'undefined') return;

    const mediaQuery = window.matchMedia(query);
    
    // Set initial value (in case it changed between render and effect)
    setMatches(mediaQuery.matches);

    // Listen for changes
    function handler(event) {
      setMatches(event.matches);
    }

    mediaQuery.addEventListener('change', handler);
    return () => mediaQuery.removeEventListener('change', handler);
  }, [query]);

  return matches;
}
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| SSR safety check | `typeof window === 'undefined'` for Next.js/SSR environments |
| `window.matchMedia` API | Browser's native way to evaluate CSS media queries in JS |
| `addEventListener('change')` | Fires when match status changes (e.g., window resized past breakpoint) |
| Lazy initial state | Avoids hydration mismatch by checking on mount |

### Usage

```jsx
function Layout() {
  const isMobile = useMediaQuery('(max-width: 768px)');
  const isTablet = useMediaQuery('(min-width: 769px) and (max-width: 1024px)');
  const prefersDark = useMediaQuery('(prefers-color-scheme: dark)');

  if (isMobile) return <MobileLayout />;
  if (isTablet) return <TabletLayout />;
  return <DesktopLayout />;
}
```

---

## Hook 6: useIntersectionObserver

### Problem It Solves

Detect when an element enters/exits the viewport — for lazy loading images, infinite scroll triggers, or "animate on scroll" effects.

### Implementation

```jsx
function useIntersectionObserver(ref, options = {}) {
  const [entry, setEntry] = useState(null);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        setEntry(entry);
      },
      {
        threshold: 0,        // Trigger as soon as 1px is visible
        rootMargin: '0px',   // No margin around viewport
        ...options,          // Allow overriding
      }
    );

    observer.observe(element);

    return () => observer.disconnect();
  }, [ref, options.threshold, options.rootMargin, options.root]);

  return entry;
}
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| Returns full `IntersectionObserverEntry` | Consumer can check `.isIntersecting`, `.intersectionRatio`, `.boundingClientRect` |
| Configurable options | threshold (how much visible), rootMargin (trigger earlier/later) |
| Cleanup with `disconnect()` | Stops observing on unmount or when ref changes |
| Default threshold: 0 | Triggers as soon as any part of element is visible |

### Usage — Lazy Loading Image

```jsx
function LazyImage({ src, alt }) {
  const imgRef = useRef(null);
  const entry = useIntersectionObserver(imgRef, { rootMargin: '200px' });
  const isVisible = entry?.isIntersecting;

  return (
    <div ref={imgRef}>
      {isVisible ? (
        <img src={src} alt={alt} />
      ) : (
        <div className="placeholder" style={{ height: 200 }} />
      )}
    </div>
  );
}
```

### Usage — Infinite Scroll

```jsx
function InfiniteList({ items, loadMore }) {
  const sentinelRef = useRef(null);
  const entry = useIntersectionObserver(sentinelRef);

  useEffect(() => {
    if (entry?.isIntersecting) {
      loadMore();
    }
  }, [entry?.isIntersecting, loadMore]);

  return (
    <div>
      {items.map(item => <ListItem key={item.id} item={item} />)}
      <div ref={sentinelRef} /> {/* Invisible trigger element at bottom */}
    </div>
  );
}
```

---

## Summary: All 6 Hooks at a Glance

| Hook | Purpose | Key Concept Used |
|------|---------|-----------------|
| useDebounce | Delay value updates until user stops changing | useEffect cleanup (clearTimeout) |
| useFetch | Data fetching with loading/error/abort | AbortController, async in effect |
| useLocalStorage | Persist state to browser storage | Lazy initialization, try/catch |
| useOnClickOutside | Detect clicks outside an element | Document event listeners, ref.contains() |
| useMediaQuery | Respond to CSS breakpoints in JS | window.matchMedia API |
| useIntersectionObserver | Detect element visibility in viewport | IntersectionObserver API |

---

## Interview Q&A

**Q: What is a custom hook?**

**Ideal Answer:**

"A custom hook is a JavaScript function whose name starts with 'use' and that calls other React hooks internally. It lets you extract and reuse stateful logic between components without changing the component hierarchy. Unlike components, custom hooks share LOGIC, not UI — each component using the hook gets its own independent copy of the state."

---

**Q: Build a useDebounce hook.**

**Ideal Answer:**

"I'd use useState to hold the debounced value and useEffect with the raw value as a dependency. Inside the effect, I set a setTimeout to update the debounced value after the delay. The key insight is the cleanup function — it clears the timeout if the value changes before the delay expires. This means only the last value in a rapid sequence actually propagates."

*(Then write the implementation)*

---

**Q: How would you handle race conditions in a useFetch hook?**

**Ideal Answer:**

"I'd use AbortController. Create a new controller in the effect, pass its signal to the fetch call, and abort it in the cleanup function. When the URL dependency changes, the cleanup runs first (aborting the in-flight request), then the new effect fires a fresh request. In the catch block, I check if the error is an AbortError and ignore it — that's an intentional cancellation, not a real error. This guarantees only the response for the latest URL is used."

---

*Back to: [Day 1 Summary](./summary.md)*
