# Week 7, Day 2 — Redux Middleware: Thunk & Saga

## Topics Covered
1. [Thunk & Saga Deep Dive](./01-thunk-and-saga.md)

## Key Takeaways

### Thunk
- Dispatch functions instead of objects for async actions
- Implementation: 3 lines — if action is function, call it with (dispatch, getState)
- Pattern: dispatch START → await API → dispatch SUCCESS or ERROR
- Best for: simple async (fetch data, submit form)

### Saga
- Uses generator functions for complex async flows
- Key effects: `takeEvery`, `takeLatest`, `put`, `call`, `select`
- `takeLatest` auto-cancels previous — perfect for search/typeahead
- Best for: complex flows (cancellation, debouncing, polling, race conditions)

### When to Use Which

| Scenario | Thunk | Saga |
|----------|-------|------|
| Simple API call | ✅ | Overkill |
| Cancel previous request | Manual (AbortController) | ✅ `takeLatest` |
| Debounce | Manual | ✅ `debounce` effect |
| Polling | Manual setInterval | ✅ `while(true)` + `delay` |
| Complex orchestration | Gets messy | ✅ Clean with generators |
| Learning curve | Low | High |
| Testing | Mock dispatch | Call effect assertions |
| Bundle size | Tiny (~1KB) | Larger (~14KB) |

## Interview Questions Covered
- What is Redux Thunk and how does it work?
- What are Redux Sagas and when would you use them over Thunk?
- Implement a data fetching flow with loading/error states
