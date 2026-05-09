# Week 5, Day 6 — useMemo & useCallback

## Topics Covered
1. [useMemo & useCallback — When They Actually Help](./01-usememo-usecallback.md)

## Key Takeaways
- `useMemo` = memoize a computed VALUE; `useCallback` = memoize a FUNCTION reference
- `useCallback(fn, deps)` is literally `useMemo(() => fn, deps)` — syntactic sugar
- **Three valid use cases:**
  1. Expensive computation (> 1ms — sorting large arrays, complex math)
  2. Stable props for `React.memo` wrapped children (prevents unnecessary re-renders)
  3. Stable reference for useEffect dependencies (prevents infinite loops)
- **If none of these apply → don't memoize** (adds overhead for zero benefit)
- The trio: `React.memo` on child + `useCallback` on function props + `useMemo` on object props
- Remove any one piece and the optimization breaks
- **Anti-patterns:** memoizing cheap calculations, useCallback without React.memo on child, wrapping everything "just in case"
- **Always profile first** — React DevTools Profiler shows what's actually slow

## Decision Rule
> "Is the computation expensive? Is it passed to a React.memo child? Is it a useEffect dep?"
> If NO to all three → don't memoize.

## Interview Questions Covered
- What's the difference between useMemo and useCallback?
- When should you NOT use useMemo/useCallback?
- How do useMemo, useCallback, and React.memo work together?
- How would you decide whether to add memoization to a component?
