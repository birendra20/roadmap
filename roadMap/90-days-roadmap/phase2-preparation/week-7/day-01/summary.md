# Week 7, Day 1 — Redux Internals (Build Mini Redux)

## Topics Covered
1. [Redux Internals — Build Mini Redux](./01-redux-internals.md)

## What We Built

| Piece | What it does | Lines of code |
|-------|-------------|---------------|
| `createStore` | Holds state, dispatch, subscribe (pub/sub) | ~25 lines |
| `combineReducers` | Splits state into slices, each reducer manages its own | ~15 lines |
| `applyMiddleware` | Composes interceptors between dispatch and reducer | ~20 lines |
| `compose` | Right-to-left function composition utility | ~4 lines |
| Logger middleware | Logs action and next state | 3 lines |
| Thunk middleware | Enables async action creators (functions as actions) | 3 lines |

## Key Takeaways

### Redux Core = Pub/Sub Pattern
- `dispatch` = publish (state changed)
- `subscribe` = register listener
- `reducer` = the ONLY way state can change (pure function)

### Why Immutability
- Redux uses `===` to detect changes
- Same reference = "no change" = no re-render
- Enables time-travel, undo/redo, predictability

### Middleware = Function Composition
- Signature: `store => next => action => { ... }`
- Chain of interceptors between dispatch and reducer
- Thunk: if action is a function, call it with (dispatch, getState)

### useSelector vs Context
- Context: ALL consumers re-render on any change (no selectors)
- useSelector: only re-renders if the SELECTED slice changed

## Interview Questions Covered
- Implement a simplified Redux createStore
- Why does Redux require immutable updates?
- How does Redux middleware work?
- What's the difference between useSelector and Context?
