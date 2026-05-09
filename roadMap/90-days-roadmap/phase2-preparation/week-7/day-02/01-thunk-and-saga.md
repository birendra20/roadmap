# Redux Middleware: Thunk & Saga

## Redux Thunk — Deep Dive

### How Thunk Works (Recap)

```javascript
const thunk = store => next => action => {
  if (typeof action === 'function') {
    return action(store.dispatch, store.getState);
  }
  return next(action);
};
```

Instead of dispatching an object `{ type: 'FETCH' }`, you dispatch a **function** that receives `dispatch` and `getState`. Inside that function, you can do async work and dispatch multiple actions.

### Real-World Thunk Pattern: Data Fetching

```javascript
// Action types
const FETCH_USERS_START = 'users/fetchStart';
const FETCH_USERS_SUCCESS = 'users/fetchSuccess';
const FETCH_USERS_ERROR = 'users/fetchError';

// Thunk action creator
function fetchUsers(page = 1) {
  return async (dispatch, getState) => {
    // Prevent duplicate fetches
    const { loading } = getState().users;
    if (loading) return;

    dispatch({ type: FETCH_USERS_START });

    try {
      const response = await fetch(`/api/users?page=${page}`);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      dispatch({ type: FETCH_USERS_SUCCESS, payload: data });
    } catch (error) {
      dispatch({ type: FETCH_USERS_ERROR, payload: error.message });
    }
  };
}

// Reducer
function usersReducer(state = { data: [], loading: false, error: null }, action) {
  switch (action.type) {
    case FETCH_USERS_START:
      return { ...state, loading: true, error: null };
    case FETCH_USERS_SUCCESS:
      return { ...state, loading: false, data: action.payload };
    case FETCH_USERS_ERROR:
      return { ...state, loading: false, error: action.payload };
    default:
      return state;
  }
}
```

### Thunk Limitations
- No built-in cancellation (need manual AbortController)
- No built-in debouncing
- Complex flows become deeply nested
- Hard to test (need to mock dispatch and API)

---

## Redux Saga — Deep Dive

### What Are Sagas?

Sagas use **generator functions** to handle side effects. A generator can pause (`yield`), wait for something, and resume — making async flows read like synchronous code.

### Key Effects (Saga's API)

| Effect | What it does |
|--------|-------------|
| `call(fn, ...args)` | Calls a function (usually async). Saga waits for it to resolve. |
| `put(action)` | Dispatches an action to the store (like `dispatch`) |
| `select(selector)` | Reads from the store (like `getState`) |
| `takeEvery(type, saga)` | Runs saga for EVERY action of this type (parallel) |
| `takeLatest(type, saga)` | Runs saga for LATEST action only (cancels previous) |
| `delay(ms)` | Pauses for ms milliseconds |
| `race({ ... })` | Runs multiple effects, resolves with first to finish |
| `all([...])` | Runs multiple effects in parallel, waits for all |

### Same Data Fetching — Saga Version

```javascript
import { call, put, takeLatest, select } from 'redux-saga/effects';

// Worker saga — does the actual work
function* fetchUsersSaga(action) {
  // Check if already loading
  const loading = yield select(state => state.users.loading);
  if (loading) return;

  yield put({ type: 'users/fetchStart' });

  try {
    const response = yield call(fetch, `/api/users?page=${action.payload.page}`);
    const data = yield call([response, 'json']);
    yield put({ type: 'users/fetchSuccess', payload: data });
  } catch (error) {
    yield put({ type: 'users/fetchError', payload: error.message });
  }
}

// Watcher saga — listens for actions
function* watchFetchUsers() {
  yield takeLatest('users/fetch', fetchUsersSaga);
  // takeLatest: if user clicks "load" rapidly, only the LAST request completes
}

// Root saga
export default function* rootSaga() {
  yield all([
    watchFetchUsers(),
    // other watchers...
  ]);
}
```

### Why takeLatest is Powerful

```javascript
// User types in search: "r" → "re" → "rea" → "reac" → "react"
// takeLatest automatically CANCELS previous saga when new action arrives
function* searchSaga(action) {
  yield delay(300); // debounce — wait 300ms
  const results = yield call(api.search, action.payload.query);
  yield put({ type: 'search/success', payload: results });
}

function* watchSearch() {
  yield takeLatest('search/query', searchSaga);
  // Only the last search ("react") actually completes
  // Previous ones are cancelled at the yield point
}
```

### Complex Flow: Polling with Cancellation

```javascript
function* pollDataSaga() {
  while (true) {
    const data = yield call(api.fetchLatest);
    yield put({ type: 'data/updated', payload: data });
    yield delay(5000); // Poll every 5 seconds
  }
}

function* watchPolling() {
  while (true) {
    yield take('polling/start');
    // Race: poll until stop action is dispatched
    yield race({
      poll: call(pollDataSaga),
      stop: take('polling/stop'),
    });
  }
}
```

### Testing Sagas (Much Easier Than Thunks)

```javascript
import { call, put } from 'redux-saga/effects';

test('fetchUsersSaga success', () => {
  const gen = fetchUsersSaga({ payload: { page: 1 } });

  // Step through the generator
  expect(gen.next().value).toEqual(put({ type: 'users/fetchStart' }));
  expect(gen.next().value).toEqual(call(fetch, '/api/users?page=1'));

  const mockResponse = { json: () => {} };
  expect(gen.next(mockResponse).value).toEqual(call([mockResponse, 'json']));

  const mockData = [{ id: 1, name: 'Test' }];
  expect(gen.next(mockData).value).toEqual(put({ type: 'users/fetchSuccess', payload: mockData }));
});
```

No mocking needed! You just assert what effects the saga YIELDS — not what actually happens.

---

## Interview Q&A

**Q: What is Redux Thunk?**

**Ideal Answer:**

"Thunk is a middleware that lets you dispatch functions instead of plain action objects. The middleware checks if the dispatched action is a function — if so, it calls it with dispatch and getState as arguments. This enables async action creators where you can dispatch multiple actions over time (start, success, error) while performing async operations like API calls."

---

**Q: When would you use Saga over Thunk?**

**Ideal Answer:**

"I'd use Saga when the async flow is complex — when I need automatic cancellation (takeLatest cancels previous), debouncing, polling with stop/start, or orchestrating multiple dependent async operations. Sagas read like synchronous code thanks to generators, and they're easier to test because you assert on yielded effects rather than mocking APIs.

For simple fetch-and-store patterns, Thunk is sufficient and has a much lower learning curve. In modern React, I'd actually reach for React Query or TanStack Query first, which handles caching, deduplication, and background refetching out of the box — and only use Redux middleware for complex state orchestration that goes beyond data fetching."

---

*Back to: [Day 2 Summary](./summary.md)*
