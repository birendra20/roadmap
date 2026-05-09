# Week 8, Day 2 — Testing Hooks & Async Operations

## Key Takeaways

### Testing Custom Hooks with renderHook

```jsx
import { renderHook, act } from '@testing-library/react';

test('useCounter increments', () => {
  const { result } = renderHook(() => useCounter(0));
  
  act(() => {
    result.current.increment();
  });
  
  expect(result.current.count).toBe(1);
});

test('useDebounce delays value', async () => {
  const { result, rerender } = renderHook(
    ({ value, delay }) => useDebounce(value, delay),
    { initialProps: { value: 'hello', delay: 300 } }
  );
  
  expect(result.current).toBe('hello');
  
  rerender({ value: 'world', delay: 300 });
  expect(result.current).toBe('hello'); // Not updated yet
  
  await waitFor(() => {
    expect(result.current).toBe('world'); // Updated after delay
  });
});
```

### Mocking Strategies

| Strategy | Use when |
|----------|----------|
| `jest.mock('./module')` | Replace entire module (API clients) |
| `jest.spyOn(obj, 'method')` | Watch/override specific method |
| MSW (Mock Service Worker) | Intercept network requests (most realistic) |
| `jest.useFakeTimers()` | Test setTimeout/setInterval |

### MSW (Mock Service Worker) — Best Practice

```javascript
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

const server = setupServer(
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'Test User' });
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('useFetch returns data', async () => {
  const { result } = renderHook(() => useFetch('/api/users/1'));
  
  await waitFor(() => {
    expect(result.current.data).toEqual({ id: '1', name: 'Test User' });
    expect(result.current.loading).toBe(false);
  });
});
```

### Testing Timers

```javascript
test('useDebounce waits before updating', () => {
  jest.useFakeTimers();
  const { result, rerender } = renderHook(
    ({ value }) => useDebounce(value, 500),
    { initialProps: { value: 'initial' } }
  );

  rerender({ value: 'updated' });
  expect(result.current).toBe('initial'); // Not yet

  act(() => { jest.advanceTimersByTime(500); });
  expect(result.current).toBe('updated'); // Now!

  jest.useRealTimers();
});
```

## Interview Questions Covered
- How do you test custom hooks?
- What's the difference between jest.mock and MSW?
- How do you test async hooks?
