# Redux Internals — Build Mini Redux

## Why Build Redux From Scratch?

Common senior-level interview question. Tests:
- Pub/sub pattern understanding
- Immutability and why it matters
- Middleware (function composition)
- Unidirectional data flow

Redux's core is ~100 lines. The concepts are more important than the library.

---

## The Three Principles

1. **Single source of truth** — one store holds all state
2. **State is read-only** — only way to change is dispatching an action
3. **Changes via pure functions** — reducers: `(state, action) → newState`

## The Flow

```mermaid
graph LR
    A[UI] -->|dispatch action| B[Middleware]
    B -->|passes action| C[Reducer]
    C -->|returns new state| D[Store]
    D -->|notifies| E[Subscribers]
    E -->|re-render| A
```

### Explanation:
- **UI** dispatches an action object `{ type: 'INCREMENT' }`
- **Middleware** can intercept, log, or transform the action (optional)
- **Reducer** is a pure function that calculates new state from old state + action
- **Store** holds the new state and notifies all subscribers
- **Subscribers** (React components via useSelector) re-render with new data

---

## Implementation 1: createStore

```javascript
function createStore(reducer, initialState) {
  let state = initialState;
  let listeners = [];

  function getState() {
    return state;
  }

  function dispatch(action) {
    // 1. Calculate new state using the reducer
    state = reducer(state, action);
    // 2. Notify all subscribers that state changed
    listeners.forEach(listener => listener());
    // 3. Return the action (convention)
    return action;
  }

  function subscribe(listener) {
    listeners.push(listener);
    // Return an unsubscribe function
    return function unsubscribe() {
      listeners = listeners.filter(l => l !== listener);
    };
  }

  // Dispatch init action to populate initial state from reducer defaults
  dispatch({ type: '@@INIT' });

  return { getState, dispatch, subscribe };
}
```

### Line-by-Line
- `state` — private variable, only accessible via `getState()`
- `listeners` — array of callbacks waiting for changes
- `dispatch` — runs reducer (pure function) to get new state, notifies everyone
- `subscribe` — adds listener, returns unsubscribe function (cleanup pattern)
- `@@INIT` — triggers reducers with `undefined` state so they return defaults

### Usage

```javascript
function counterReducer(state = { count: 0 }, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { ...state, count: state.count + 1 };
    case 'DECREMENT':
      return { ...state, count: state.count - 1 };
    default:
      return state;
  }
}

const store = createStore(counterReducer);

const unsubscribe = store.subscribe(() => {
  console.log('State changed:', store.getState());
});

store.dispatch({ type: 'INCREMENT' }); // logs: { count: 1 }
store.dispatch({ type: 'INCREMENT' }); // logs: { count: 2 }

unsubscribe();
store.dispatch({ type: 'DECREMENT' }); // no log (unsubscribed)
```

---

## Implementation 2: combineReducers

Merges multiple reducers into one. Each reducer manages its own slice.

```javascript
function combineReducers(reducerMap) {
  return function rootReducer(state = {}, action) {
    const nextState = {};
    let hasChanged = false;

    for (const key in reducerMap) {
      const reducer = reducerMap[key];
      const previousSlice = state[key];
      const nextSlice = reducer(previousSlice, action);

      nextState[key] = nextSlice;
      hasChanged = hasChanged || nextSlice !== previousSlice;
    }

    // Return same reference if nothing changed (optimization)
    return hasChanged ? nextState : state;
  };
}
```

### Usage

```javascript
const rootReducer = combineReducers({
  counter: counterReducer,
  todos: todosReducer,
  user: userReducer,
});

const store = createStore(rootReducer);
// store.getState() → { counter: { count: 0 }, todos: [], user: null }
```

**Key insight:** Each reducer only receives its OWN slice. `counterReducer` never sees `todos` or `user`.

---

## Implementation 3: applyMiddleware

Middleware intercepts actions BEFORE they reach the reducer.

### The Middleware Signature

```javascript
store => next => action => { ... }
```

Three nested functions (currying):
- `store` — access to `getState` and `dispatch`
- `next` — the next middleware in the chain (or the real dispatch)
- `action` — the dispatched action

### Implementation

```javascript
function applyMiddleware(...middlewares) {
  return function(createStore) {
    return function(reducer, initialState) {
      const store = createStore(reducer, initialState);

      const middlewareAPI = {
        getState: store.getState,
        dispatch: (action) => dispatch(action),
      };

      // Give each middleware access to store API
      const chain = middlewares.map(middleware => middleware(middlewareAPI));

      // Compose: each middleware wraps the next
      const dispatch = compose(...chain)(store.dispatch);

      return { ...store, dispatch };
    };
  };
}

function compose(...fns) {
  if (fns.length === 0) return (arg) => arg;
  if (fns.length === 1) return fns[0];
  return fns.reduce((a, b) => (...args) => a(b(...args)));
}
```

---

## Example Middlewares

### Logger (3 lines)

```javascript
const logger = store => next => action => {
  console.log('Dispatching:', action.type);
  const result = next(action);
  console.log('Next state:', store.getState());
  return result;
};
```

### Thunk (3 lines)

```javascript
const thunk = store => next => action => {
  if (typeof action === 'function') {
    return action(store.dispatch, store.getState);
  }
  return next(action);
};
```

### Thunk Usage — Async Actions

```javascript
function fetchUser(userId) {
  return async (dispatch, getState) => {
    dispatch({ type: 'FETCH_USER_START' });
    try {
      const response = await fetch(`/api/users/${userId}`);
      const user = await response.json();
      dispatch({ type: 'FETCH_USER_SUCCESS', payload: user });
    } catch (error) {
      dispatch({ type: 'FETCH_USER_ERROR', payload: error.message });
    }
  };
}

store.dispatch(fetchUser('123'));
```

---

## Why Immutable Updates?

```javascript
// ❌ MUTATION — Redux can't detect the change
case 'ADD_TODO':
  state.todos.push(action.payload); // mutates existing array
  return state; // same reference! === check says "no change"

// ✅ IMMUTABLE — new reference, Redux detects change
case 'ADD_TODO':
  return {
    ...state,
    todos: [...state.todos, action.payload], // new array
  };
```

### Why Immutability Matters

| Reason | Explanation |
|--------|-------------|
| Change detection | Redux uses `===` (reference equality). Same reference = "no change" = no re-render |
| Time-travel debugging | Each state is a snapshot you can jump to |
| Undo/redo | Keep array of previous states |
| Predictability | No hidden mutations, state changes are explicit and traceable |

---

## How React-Redux Connects (useSelector)

```javascript
// Simplified useSelector
function useSelector(selector) {
  const store = useContext(ReduxContext);
  const [, forceRender] = useReducer(c => c + 1, 0);

  const selectedValue = selector(store.getState());
  const prevSelectedRef = useRef(selectedValue);

  useEffect(() => {
    const unsubscribe = store.subscribe(() => {
      const newSelected = selector(store.getState());
      // Only re-render if the SELECTED slice changed
      if (!Object.is(newSelected, prevSelectedRef.current)) {
        prevSelectedRef.current = newSelected;
        forceRender();
      }
    });
    return unsubscribe;
  }, [store, selector]);

  return selectedValue;
}
```

**Key insight:** `useSelector` subscribes to the store but only triggers a re-render if the SELECTED value changed. This is the selector mechanism that Context lacks.

---

## Interview Q&A

**Q: Implement a simplified Redux createStore.**

**Ideal Answer:**

"createStore needs three things: hold state privately, provide dispatch to update state via a reducer, and provide subscribe for listeners.

Dispatch takes an action, passes it to the reducer along with current state, stores the new state, and notifies all subscribers. Subscribe adds a listener and returns an unsubscribe function. getState simply returns the current state.

The key insight is that it's a pub/sub pattern — dispatch publishes state changes, subscribe registers listeners. The reducer is the only way state can change, which makes state transitions predictable and traceable."

*(Then write the implementation)*

---

**Q: Why does Redux require immutable updates?**

**Ideal Answer:**

"Redux and React-Redux use reference equality (===) to detect state changes. If you mutate an object and return the same reference, `prevState === nextState` is true — Redux thinks nothing changed and won't notify subscribers, so the UI won't update.

Immutability also enables time-travel debugging (each state is a preserved snapshot), undo/redo (keep an array of past states), and predictability (you can trace exactly when and how state changed by looking at dispatched actions).

The trade-off is verbosity — spreading nested objects gets tedious. That's why Redux Toolkit uses Immer internally, which lets you write 'mutating' code that actually produces immutable updates under the hood."

---

**Q: How does Redux middleware work?**

**Ideal Answer:**

"Middleware uses function composition to create a chain of interceptors between dispatch and the reducer. Each middleware has the signature `store => next => action => {}`.

When you dispatch an action, it flows through each middleware in order. Each middleware can: inspect the action, modify it, delay it, dispatch additional actions, or pass it to the next middleware via `next(action)`. The last `next` in the chain is the actual store.dispatch that reaches the reducer.

The thunk middleware is a perfect example — it checks if the action is a function instead of an object. If it is, it calls that function with dispatch and getState, enabling async action creators. If it's a regular object, it just calls `next(action)` to pass it along."

---

**Q: What's the difference between Redux's useSelector and React Context?**

**Ideal Answer:**

"The critical difference is granularity. Context re-renders ALL consumers when the value changes — there's no way to subscribe to just a slice. useSelector subscribes to the Redux store but only triggers a re-render if the specific selected value changed (compared with reference equality).

So if you have 50 components consuming a Redux store and only the 'counter' slice changes, only components that select 'counter' re-render. With Context, all 50 would re-render. This is why Context works for low-frequency state (theme, auth) but Redux/Zustand is better for high-frequency state with many consumers."

---

*Back to: [Day 1 Summary](./summary.md)*
