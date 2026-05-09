# Week 6, Day 5 — React.lazy, Suspense & Error Boundaries

## Topics Covered
1. [React.lazy, Suspense & Error Boundaries](./01-lazy-suspense-error-boundaries.md)

## Key Takeaways

### The Three Pieces

| Piece | What it does | Handles |
|-------|-------------|---------|
| `React.lazy` | Dynamic import — loads code on demand | Splitting bundles into chunks |
| `<Suspense>` | Shows fallback while async content loads | Loading states (Promise pending) |
| `ErrorBoundary` | Catches render errors in child tree | Errors (Promise rejected, crashes) |

### Code Splitting Strategies

| Strategy | When to use | Example |
|----------|------------|---------|
| Route-based | Always — each page is a chunk | `lazy(() => import('./pages/Dashboard'))` |
| Component-based | Heavy components not always visible | Modals, charts, admin panels |
| Library-based | Large dependencies used in one place | Chart libraries, PDF viewers |

### Suspense Capabilities

| Feature | React Version | What it enables |
|---------|--------------|-----------------|
| Lazy loading | 16.6+ | Code splitting with fallback |
| Data fetching | 18+ | Suspend while data loads |
| Streaming SSR | 18+ | Progressive HTML delivery |
| Selective hydration | 18+ | Prioritize hydrating what user interacts with |

### Error Boundary Rules
- ✅ Catches: render errors, lifecycle errors, constructor errors in children
- ❌ Doesn't catch: event handlers, async code, SSR, errors in itself
- ⚠️ Still requires class component — no hook equivalent exists

### The Pattern (memorize)
```jsx
<ErrorBoundary fallback={<ErrorUI />}>
  <Suspense fallback={<LoadingUI />}>
    <LazyComponent />
  </Suspense>
</ErrorBoundary>
```

## Interview Questions Covered
- What is code splitting and how does React implement it?
- How does Suspense work?
- What is an Error Boundary and why is it a class component?
- How would you handle a failed lazy import?
