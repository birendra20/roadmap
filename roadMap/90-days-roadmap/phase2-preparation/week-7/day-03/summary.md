# Week 7, Day 3 — Modern State Management (Zustand, Jotai)

## Topics Covered
1. [Zustand, Jotai & When to Use What](./01-modern-state.md)

## Key Takeaways

### Zustand
- Single store with selectors — components subscribe to slices
- No Provider needed (store lives outside React tree)
- Minimal API: `create((set, get) => ({ ... }))`
- Built-in middleware: persist, devtools, immer
- Best for: medium complexity, replacing Redux without boilerplate

### Jotai
- Atomic state — each piece of state is an independent atom
- Derived atoms compute from other atoms (like computed properties)
- Fine-grained reactivity — only components using a specific atom re-render
- Best for: many independent pieces of state, fine-grained updates

### When to Use What

| Solution | Best for | Avoid when |
|----------|----------|-----------|
| Context | Theme, auth, locale (rare changes, few consumers) | High-frequency updates, many consumers |
| Zustand | Medium complexity, good perf, replacing Redux | Very simple state (overkill) |
| Jotai | Fine-grained reactivity, many independent atoms | Complex derived state with side effects |
| Redux | Large apps, complex async, time-travel debugging | Small apps (too much boilerplate) |
| React Query | Server state (fetching, caching, sync) | Client-only state |

## Interview Questions Covered
- Compare Context, Redux, Zustand, and Jotai
- When would you choose Zustand over Redux?
- What is atomic state management?
