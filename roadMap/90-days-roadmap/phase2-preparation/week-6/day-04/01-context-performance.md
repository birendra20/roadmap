# Context API — Performance Pitfalls & Solutions

## The Fundamental Problem

### Interview-Ready Definition

When a Context Provider's `value` changes, **ALL components that consume that context re-render** — even if they only use a tiny part of the value that didn't change. Context has no selector mechanism — you subscribe to the entire value, and any change triggers all consumers.

---

## The Problem Demonstrated

```jsx
// ❌ ONE BIG CONTEXT — performance disaster
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);
  const [sidebarOpen, setSidebarOpen] = useState(true);

  const value = {
    user, setUser,
    theme, setTheme,
    notifications, setNotifications,
    sidebarOpen, setSidebarOpen,
  };

  return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
}
```

**What happens when `sidebarOpen` changes:**

1. Provider re-renders → creates a NEW `value` object (new reference)
2. React sees the context value changed (reference comparison)
3. **EVERY consumer** re-renders — even components that only use `theme` or `user`
4. A component showing the user's avatar re-renders because the sidebar toggled 🤦

---

## Why Does This Happen?

### Reason 1: Reference Equality

```jsx
// Every render creates a NEW object — even if values inside are the same
const value = { user, theme, notifications }; // new {} every render
// Object.is(prevValue, nextValue) → false → all consumers re-render
```

### Reason 2: No Selector Mechanism

Unlike Redux's `useSelector` where you can say "only re-render if THIS slice changes," Context is all-or-nothing. You subscribe to the entire value.

---

## Solution 1: Split Contexts (Most Important)

Separate **frequently-changing state** from **rarely-changing state**:

```jsx
// ✅ SPLIT into focused contexts
const AuthContext = createContext();         // Changes: on login/logout (rare)
const ThemeContext = createContext();        // Changes: on theme toggle (rare)
const SidebarContext = createContext();      // Changes: on toggle (frequent)
const NotificationContext = createContext(); // Changes: on new notification (frequent)

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(() => ({ user, setUser }), [user]);
  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const value = useMemo(() => ({ theme, setTheme }), [theme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

function SidebarProvider({ children }) {
  const [isOpen, setIsOpen] = useState(true);
  const value = useMemo(() => ({ isOpen, setIsOpen }), [isOpen]);
  return <SidebarContext.Provider value={value}>{children}</SidebarContext.Provider>;
}

// Compose them
function AppProviders({ children }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <SidebarProvider>
          {children}
        </SidebarProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}
```

**Result:** When sidebar toggles, ONLY components consuming `SidebarContext` re-render. Auth and Theme consumers are untouched.

**Rule of thumb:** If two pieces of state change at different frequencies or are used by different components, they belong in separate contexts.

---

## Solution 2: Memoize the Context Value

```jsx
// ❌ BUG: value is a new object every render of the Provider
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// ✅ FIX: useMemo — value only changes when theme actually changes
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const value = useMemo(() => ({ theme, setTheme }), [theme]);
  
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

**Why this helps:** If `ThemeProvider` re-renders for some reason (parent re-rendered), but `theme` didn't change, `useMemo` returns the same object reference → Context sees no change → consumers don't re-render.

---

## Solution 3: Separate State from Dispatch

Split into **two contexts** — one for reading, one for updating:

```jsx
const CountStateContext = createContext();    // The value (changes)
const CountDispatchContext = createContext(); // The updater (stable)

function CountProvider({ children }) {
  const [count, setCount] = useState(0);

  return (
    <CountStateContext.Provider value={count}>
      <CountDispatchContext.Provider value={setCount}>
        {children}
      </CountDispatchContext.Provider>
    </CountStateContext.Provider>
  );
}

// Custom hooks
function useCountState() {
  const context = useContext(CountStateContext);
  if (context === undefined) throw new Error('useCountState must be within CountProvider');
  return context;
}

function useCountDispatch() {
  const context = useContext(CountDispatchContext);
  if (context === undefined) throw new Error('useCountDispatch must be within CountProvider');
  return context;
}
```

**The payoff:**

```jsx
// ONLY dispatches — never reads state
// Will NEVER re-render when count changes ✅
function IncrementButton() {
  const setCount = useCountDispatch();
  return <button onClick={() => setCount(c => c + 1)}>+1</button>;
}

// Reads state — re-renders when count changes (expected)
function CountDisplay() {
  const count = useCountState();
  return <p>Count: {count}</p>;
}
```

Without splitting: `IncrementButton` re-renders every time count changes (even though it doesn't display count). With splitting: it only subscribes to dispatch context, which never changes.

---

## Solution 4: React.memo on Consumer Components

```jsx
const UserAvatar = React.memo(function UserAvatar() {
  const { user } = useContext(AuthContext);
  return <img src={user.avatar} alt={user.name} />;
});
```

**Important caveat:** `React.memo` does NOT prevent re-renders caused by context changes. It only prevents re-renders caused by parent re-rendering with same props. If the context value changes, the consumer WILL re-render regardless of React.memo.

| Cause of re-render | React.memo helps? |
|-------------------|-------------------|
| Parent re-renders with same props | ✅ Yes — skips re-render |
| Context value changes | ❌ No — always re-renders |

---

## Solution 5: When to Use External State Libraries

| Scenario | Context | Zustand/Jotai/Redux |
|----------|---------|---------------------|
| Theme, auth, locale (rarely changes) | ✅ Perfect | Overkill |
| Form state (every keystroke) | ❌ Too many re-renders | ✅ Better |
| Real-time data (WebSocket) | ❌ Too many re-renders | ✅ Better |
| Large state with many consumers | ❌ No selectors | ✅ Has selectors |
| Simple shared state (2-3 values) | ✅ Fine | Overkill |

### Zustand — Built-in Selectors

```jsx
import { create } from 'zustand';

const useStore = create((set) => ({
  user: null,
  theme: 'light',
  notifications: [],
  sidebarOpen: true,
  setTheme: (theme) => set({ theme }),
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
}));

// ONLY re-renders when theme changes — not sidebar, not notifications
function ThemeToggle() {
  const theme = useStore((state) => state.theme);
  const setTheme = useStore((state) => state.setTheme);
  return <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>{theme}</button>;
}
```

**The key difference:** Zustand/Redux let you subscribe to a SLICE of state. Context forces you to subscribe to the entire value.

---

## The Anti-Pattern: One Giant Context

```jsx
// ❌ THE WORST PATTERN
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [cart, setCart] = useState([]);
  const [notifications, setNotifications] = useState([]);
  const [modal, setModal] = useState(null);
  const [sidebar, setSidebar] = useState(true);
  const [searchQuery, setSearchQuery] = useState('');
  // ... 20 more pieces of state

  return (
    <AppContext.Provider value={{ /* everything */ }}>
      {children}
    </AppContext.Provider>
  );
}
```

**Why it's terrible:**
- Typing ONE character in search → ALL 50+ consumers re-render
- Adding item to cart → ALL consumers re-render
- Opening a modal → ALL consumers re-render
- Impossible to optimize without rewriting

---

## Performance Checklist

1. ✅ **Split contexts** by change frequency and consumer groups
2. ✅ **useMemo** the provider value to prevent unnecessary reference changes
3. ✅ **Separate state from dispatch** so updater-only components don't re-render
4. ✅ **React.memo** on consumers to prevent parent-caused re-renders (not context-caused)
5. ✅ **Use external libraries** (Zustand/Jotai) when you need selectors or high-frequency updates
6. ❌ **Never** put everything in one giant context

---

## Interview Q&A

**Q: What's the performance problem with React Context?**

**Ideal Answer:**

- Context has no selector mechanism
- When a Provider's value changes, ALL components consuming that context re-render — even if they only use a small part of the value that didn't change
- This is because Context uses **reference equality** to detect changes, and typically the value is a new object on every render
- Example: if you have user, theme, and sidebar state in one context, toggling the sidebar re-renders every component that reads user or theme — completely unnecessary work
- Solutions:
  - Split contexts by change frequency
  - Memoize the provider value with `useMemo`
  - Separate state from dispatch into two contexts
  - For high-frequency updates, use a library like Zustand that supports selectors

---

**Q: How would you structure Context in a large application?**

**Ideal Answer:**

- Split by domain and change frequency — Auth context (rarely changes), Theme context (rarely changes), and then domain-specific contexts scoped to feature areas — not one global context
- For each context:
  - Memoize the value with `useMemo`
  - Consider separating state from dispatch if some consumers only need to update without reading
  - Wrap the context in a custom hook with error handling for better DX
- For state that changes frequently — like form inputs, real-time data, or anything updating on every keystroke — skip Context entirely and use Zustand or Jotai, which have built-in selectors that prevent unnecessary re-renders

---

**Q: When would you choose Zustand over Context?**

**Ideal Answer:**

- Choose Zustand when:
  - State updates frequently (every keystroke, real-time data) and you need fine-grained subscriptions
  - Many components consume different slices of the same state — Zustand's selectors prevent unnecessary re-renders
  - You need state that persists outside the React tree (middleware for localStorage, devtools)
  - The state logic is complex enough that splitting into 5+ contexts would be unwieldy
- Stick with Context for simple, rarely-changing state like theme, auth, and locale — where the re-render cost is negligible and adding a library is overkill

---

*Back to: [Day 4 Summary](./summary.md)*
