# Modern State Management — Zustand & Jotai

## Zustand — Simple Store with Selectors

### Interview-Ready Definition

Zustand is a lightweight state management library that provides a single store with built-in selectors. Components subscribe to specific slices of state, so they only re-render when their slice changes. No Provider wrapper needed — the store lives outside the React tree.

### Implementation

```javascript
import { create } from 'zustand';

const useStore = create((set, get) => ({
  // State
  count: 0,
  users: [],
  loading: false,

  // Actions (mutate state with set)
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  
  // Async action
  fetchUsers: async () => {
    set({ loading: true });
    try {
      const res = await fetch('/api/users');
      const users = await res.json();
      set({ users, loading: false });
    } catch (err) {
      set({ loading: false });
    }
  },

  // Access other state with get()
  reset: () => {
    const currentUsers = get().users;
    set({ count: 0, users: currentUsers });
  },
}));
```

### Usage with Selectors

```jsx
// ✅ Only re-renders when count changes
function Counter() {
  const count = useStore((state) => state.count);
  const increment = useStore((state) => state.increment);
  return <button onClick={increment}>Count: {count}</button>;
}

// ✅ Only re-renders when users changes
function UserList() {
  const users = useStore((state) => state.users);
  const loading = useStore((state) => state.loading);
  if (loading) return <Spinner />;
  return users.map(u => <div key={u.id}>{u.name}</div>);
}
```

### Zustand Middleware

```javascript
import { create } from 'zustand';
import { persist, devtools } from 'zustand/middleware';
import { immer } from 'zustand/middleware/immer';

const useStore = create(
  devtools(
    persist(
      immer((set) => ({
        todos: [],
        addTodo: (text) => set((state) => {
          state.todos.push({ id: Date.now(), text, done: false }); // Immer allows "mutation"
        }),
        toggleTodo: (id) => set((state) => {
          const todo = state.todos.find(t => t.id === id);
          if (todo) todo.done = !todo.done; // Immer handles immutability
        }),
      })),
      { name: 'todo-storage' } // localStorage key
    )
  )
);
```

### Why Zustand Over Redux

| | Redux | Zustand |
|--|-------|---------|
| Boilerplate | High (actions, reducers, types, selectors) | Minimal (one create call) |
| Provider | Required (`<Provider store={store}>`) | Not needed |
| Async | Needs middleware (thunk/saga) | Built-in (just use async/await) |
| Bundle size | ~7KB + react-redux ~5KB | ~1.5KB |
| DevTools | ✅ | ✅ (via middleware) |
| Selectors | ✅ | ✅ (built-in) |
| Learning curve | High | Low |

---

## Jotai — Atomic State Management

### Interview-Ready Definition

Jotai uses an **atomic** model — each piece of state is an independent "atom." Components subscribe to specific atoms, and only re-render when THAT atom changes. Derived atoms compute values from other atoms automatically (like computed properties in Vue).

### Implementation

```javascript
import { atom, useAtom } from 'jotai';

// Primitive atoms (independent pieces of state)
const countAtom = atom(0);
const nameAtom = atom('Birendra');
const darkModeAtom = atom(false);

// Derived atom (computed from other atoms — read-only)
const doubleCountAtom = atom((get) => get(countAtom) * 2);

// Derived atom (read-write)
const uppercaseNameAtom = atom(
  (get) => get(nameAtom).toUpperCase(),           // getter
  (get, set, newName) => set(nameAtom, newName)   // setter
);

// Async derived atom
const userAtom = atom(async (get) => {
  const id = get(userIdAtom);
  const response = await fetch(`/api/users/${id}`);
  return response.json();
});
```

### Usage

```jsx
function Counter() {
  const [count, setCount] = useAtom(countAtom);
  const [doubleCount] = useAtom(doubleCountAtom); // auto-updates when count changes

  return (
    <div>
      <p>Count: {count}, Double: {doubleCount}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}

function NameDisplay() {
  const [name] = useAtom(nameAtom);
  // Only re-renders when nameAtom changes — NOT when countAtom changes
  return <p>Hello, {name}</p>;
}
```

### When Jotai Shines

- Many independent pieces of state (atoms don't affect each other)
- Fine-grained reactivity (component only subscribes to what it uses)
- Derived/computed state (atoms that depend on other atoms)
- Bottom-up state (state defined close to where it's used, not in a global store)

---

## Comparison: All State Solutions

| | Context | Redux | Zustand | Jotai | React Query |
|--|---------|-------|---------|-------|-------------|
| Model | Provider + value | Single store + reducers | Single store + selectors | Atoms (bottom-up) | Server cache |
| Selectors | ❌ No | ✅ Yes | ✅ Yes | ✅ Per-atom | ✅ Per-query |
| Re-render scope | All consumers | Selected slice | Selected slice | Per-atom | Per-query |
| Async | Manual | Middleware | Built-in | Async atoms | Built-in |
| DevTools | ❌ | ✅ | ✅ | ✅ | ✅ |
| Bundle | 0KB (built-in) | ~12KB | ~1.5KB | ~3KB | ~13KB |
| Best for | Simple, rare changes | Large complex apps | Medium apps | Fine-grained | Server state |

---

## Interview Q&A

**Q: Compare Context, Redux, and Zustand.**

**Ideal Answer:**

"Context is built into React and works well for simple, rarely-changing state like theme or auth. Its limitation is no selector mechanism — all consumers re-render on any change.

Redux provides a single store with selectors, middleware for async, and excellent devtools. But it has significant boilerplate — action types, action creators, reducers, and requires middleware for async operations.

Zustand gives you Redux's benefits (single store, selectors, devtools) with minimal boilerplate. You define state and actions in one `create` call, async is just async/await, no Provider is needed, and it's 1.5KB. I'd choose Zustand for most new projects unless the team already uses Redux or needs Redux's ecosystem (sagas, extensive middleware)."

---

**Q: What is atomic state management (Jotai)?**

**Ideal Answer:**

"Atomic state management means each piece of state is an independent 'atom' — a minimal unit that components can subscribe to individually. Unlike a single store (Redux/Zustand) where you select slices, atoms are defined bottom-up and composed together.

The advantage is fine-grained reactivity: a component using `countAtom` never re-renders when `nameAtom` changes, because they're completely independent subscriptions. Derived atoms automatically recompute when their dependencies change, similar to computed properties.

I'd use Jotai when I have many independent pieces of state that different components need, and I want maximum render efficiency without manually writing selectors."

---

*Back to: [Day 3 Summary](./summary.md)*
