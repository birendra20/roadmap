# React Testing Library — Complete Guide

## Philosophy: Test Behavior, Not Implementation

### The Core Principle

> "The more your tests resemble the way your software is used, the more confidence they give you." — Kent C. Dodds

**What this means in practice:**
- Don't test internal state values
- Don't test component method calls
- Don't test implementation details (which hook is used, how state is structured)
- DO test what the user sees and interacts with

**If you refactor internals but behavior stays the same → tests should still pass.**

---

## Query Priority — Why It Matters

Queries are how you find elements in the rendered output. The priority reflects accessibility:

| Priority | Query | Use when |
|----------|-------|----------|
| 1 (best) | `getByRole` | Almost always — matches how screen readers see the page |
| 2 | `getByLabelText` | Form inputs with labels |
| 3 | `getByPlaceholderText` | Input without visible label (not ideal) |
| 4 | `getByText` | Non-interactive elements (headings, paragraphs) |
| 5 | `getByDisplayValue` | Input with current value |
| 6 (last resort) | `getByTestId` | When nothing else works (dynamic content) |

### Why getByRole First?

```jsx
// ❌ Fragile — breaks if text changes
screen.getByText('Submit');

// ❌ Implementation detail — breaks if you change the test ID
screen.getByTestId('submit-btn');

// ✅ Accessible and resilient — finds by ROLE + accessible name
screen.getByRole('button', { name: /submit/i });
// Works regardless of: CSS class, test ID, exact text casing
// Also verifies the element IS actually a button (accessibility!)
```

### Common Roles

| Role | Elements |
|------|----------|
| `button` | `<button>`, `<input type="submit">` |
| `textbox` | `<input type="text">`, `<textarea>` |
| `checkbox` | `<input type="checkbox">` |
| `link` | `<a href="...">` |
| `heading` | `<h1>`-`<h6>` |
| `list` | `<ul>`, `<ol>` |
| `listitem` | `<li>` |
| `dialog` | `<dialog>`, `[role="dialog"]` |
| `tab` | `[role="tab"]` |
| `alert` | `[role="alert"]` |

---

## The Three Query Variants

| Variant | Returns | Throws? | Use for |
|---------|---------|---------|---------|
| `getBy...` | Element | ✅ Yes (if not found) | Element SHOULD exist |
| `queryBy...` | Element or `null` | ❌ No | Asserting element does NOT exist |
| `findBy...` | Promise\<Element\> | ✅ Yes (after timeout) | Async — element will APPEAR |

```jsx
// Element exists right now
const button = screen.getByRole('button', { name: /submit/i });

// Element should NOT exist
expect(screen.queryByText(/error/i)).not.toBeInTheDocument();

// Element will appear after async operation
const data = await screen.findByText(/user name/i);
```

---

## userEvent vs fireEvent

```jsx
import userEvent from '@testing-library/user-event';

// ❌ fireEvent — dispatches a single DOM event (low-level)
fireEvent.click(button);
fireEvent.change(input, { target: { value: 'hello' } });

// ✅ userEvent — simulates REAL user behavior (high-level)
const user = userEvent.setup();
await user.click(button);      // Includes: pointerdown, mousedown, pointerup, mouseup, click
await user.type(input, 'hello'); // Types one character at a time, fires all keyboard events
await user.tab();               // Moves focus like real Tab key
await user.keyboard('{Enter}'); // Presses Enter
await user.hover(element);      // Triggers mouseenter, mouseover
```

**Why userEvent is better:**
- Fires ALL events a real user would trigger (not just one)
- Catches bugs that fireEvent misses (e.g., disabled button still clickable with fireEvent)
- Tests keyboard interactions naturally
- More realistic = more confidence

---

## Complete Testing Examples

### Example 1: Counter Component

```jsx
function Counter({ initialCount = 0 }) {
  const [count, setCount] = useState(initialCount);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <button onClick={() => setCount(c => c - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

describe('Counter', () => {
  test('renders with initial count', () => {
    render(<Counter initialCount={5} />);
    expect(screen.getByText('Count: 5')).toBeInTheDocument();
  });

  test('increments on click', async () => {
    const user = userEvent.setup();
    render(<Counter />);
    
    await user.click(screen.getByRole('button', { name: /increment/i }));
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });

  test('decrements on click', async () => {
    const user = userEvent.setup();
    render(<Counter initialCount={5} />);
    
    await user.click(screen.getByRole('button', { name: /decrement/i }));
    expect(screen.getByText('Count: 4')).toBeInTheDocument();
  });

  test('resets to zero', async () => {
    const user = userEvent.setup();
    render(<Counter initialCount={10} />);
    
    await user.click(screen.getByRole('button', { name: /reset/i }));
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });
});
```

### Example 2: Form with Validation

```jsx
function LoginForm({ onSubmit }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});

  function handleSubmit(e) {
    e.preventDefault();
    const newErrors = {};
    if (!email) newErrors.email = 'Email is required';
    if (!email.includes('@')) newErrors.email = 'Invalid email';
    if (!password) newErrors.password = 'Password is required';
    if (password.length < 6) newErrors.password = 'Min 6 characters';
    
    if (Object.keys(newErrors).length === 0) {
      onSubmit({ email, password });
    } else {
      setErrors(newErrors);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>
      <input id="email" type="email" value={email} onChange={e => setEmail(e.target.value)} aria-invalid={!!errors.email} />
      {errors.email && <span role="alert">{errors.email}</span>}

      <label htmlFor="password">Password</label>
      <input id="password" type="password" value={password} onChange={e => setPassword(e.target.value)} aria-invalid={!!errors.password} />
      {errors.password && <span role="alert">{errors.password}</span>}

      <button type="submit">Sign In</button>
    </form>
  );
}
```

```jsx
describe('LoginForm', () => {
  test('shows validation errors on empty submit', async () => {
    const user = userEvent.setup();
    const onSubmit = jest.fn();
    render(<LoginForm onSubmit={onSubmit} />);

    await user.click(screen.getByRole('button', { name: /sign in/i }));

    expect(screen.getByText(/email is required/i)).toBeInTheDocument();
    expect(screen.getByText(/password is required/i)).toBeInTheDocument();
    expect(onSubmit).not.toHaveBeenCalled();
  });

  test('shows error for invalid email', async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={jest.fn()} />);

    await user.type(screen.getByLabelText(/email/i), 'notanemail');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    await user.click(screen.getByRole('button', { name: /sign in/i }));

    expect(screen.getByText(/invalid email/i)).toBeInTheDocument();
  });

  test('calls onSubmit with valid data', async () => {
    const user = userEvent.setup();
    const onSubmit = jest.fn();
    render(<LoginForm onSubmit={onSubmit} />);

    await user.type(screen.getByLabelText(/email/i), 'test@example.com');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    await user.click(screen.getByRole('button', { name: /sign in/i }));

    expect(onSubmit).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'password123',
    });
  });

  test('email input is marked as invalid when error exists', async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={jest.fn()} />);

    await user.click(screen.getByRole('button', { name: /sign in/i }));

    expect(screen.getByLabelText(/email/i)).toHaveAttribute('aria-invalid', 'true');
  });
});
```

### Example 3: Async Component (Data Fetching)

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => { setUser(data); setLoading(false); })
      .catch(err => { setError(err.message); setLoading(false); });
  }, [userId]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">Error: {error}</p>;
  return <div><h1>{user.name}</h1><p>{user.email}</p></div>;
}
```

```jsx
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

const server = setupServer(
  http.get('/api/users/:id', () => {
    return HttpResponse.json({ name: 'Birendra', email: 'birendra@example.com' });
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('UserProfile', () => {
  test('shows loading then user data', async () => {
    render(<UserProfile userId="123" />);

    // Loading state
    expect(screen.getByText(/loading/i)).toBeInTheDocument();

    // Data loaded
    await waitFor(() => {
      expect(screen.getByRole('heading', { name: 'Birendra' })).toBeInTheDocument();
    });
    expect(screen.getByText('birendra@example.com')).toBeInTheDocument();
    expect(screen.queryByText(/loading/i)).not.toBeInTheDocument();
  });

  test('shows error on API failure', async () => {
    // Override handler for this test
    server.use(
      http.get('/api/users/:id', () => {
        return new HttpResponse(null, { status: 500 });
      })
    );

    render(<UserProfile userId="123" />);

    await waitFor(() => {
      expect(screen.getByRole('alert')).toBeInTheDocument();
    });
  });
});
```

---

## Testing Components with Providers

### Custom Render Utility

```jsx
// test-utils.jsx
import { render } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';
import { ThemeProvider } from '../contexts/ThemeContext';
import { AuthProvider } from '../contexts/AuthContext';

function AllProviders({ children }) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } }, // Don't retry in tests
  });

  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <ThemeProvider>
          <BrowserRouter>
            {children}
          </BrowserRouter>
        </ThemeProvider>
      </AuthProvider>
    </QueryClientProvider>
  );
}

export function renderWithProviders(ui, options = {}) {
  return render(ui, { wrapper: AllProviders, ...options });
}

// Re-export everything from testing-library
export * from '@testing-library/react';
export { renderWithProviders as render };
```

**Usage:**

```jsx
import { render, screen } from '../test-utils'; // Use custom render

test('dashboard shows user name', async () => {
  render(<Dashboard />); // Automatically wrapped in all providers
  await waitFor(() => {
    expect(screen.getByText(/welcome/i)).toBeInTheDocument();
  });
});
```

---

## Common Gotchas & Debugging

### Gotcha 1: "Unable to find role"

```jsx
// ❌ This fails — div doesn't have a button role
<div onClick={handleClick}>Click me</div>
screen.getByRole('button', { name: /click me/i }); // Error!

// ✅ Use semantic HTML
<button onClick={handleClick}>Click me</button>
screen.getByRole('button', { name: /click me/i }); // Works!
```

### Gotcha 2: Act Warnings

```
Warning: An update to Component inside a test was not wrapped in act(...)
```

**Fix:** Use `await` with userEvent or `waitFor`:

```jsx
// ❌ Causes act warning
fireEvent.click(button);
// State update happens after this line

// ✅ No warning — userEvent handles act internally
await user.click(button);

// ✅ For async state updates
await waitFor(() => {
  expect(screen.getByText('updated')).toBeInTheDocument();
});
```

### Gotcha 3: Testing Disappearance

```jsx
// ✅ Use waitForElementToBeRemoved
await waitForElementToBeRemoved(() => screen.queryByText(/loading/i));

// Or:
await waitFor(() => {
  expect(screen.queryByText(/loading/i)).not.toBeInTheDocument();
});
```

### Gotcha 4: Debugging — What's Rendered?

```jsx
// Print the current DOM to console
screen.debug();

// Print specific element
screen.debug(screen.getByRole('form'));

// Log accessible roles (super useful!)
screen.logTestingPlaygroundURL(); // Opens interactive playground
```

---

## Interview Q&A

**Q: What is the testing philosophy of React Testing Library?**

**Ideal Answer:**

"React Testing Library is built on the principle that tests should resemble how users interact with your software. Instead of testing implementation details like internal state, method calls, or component instances, you test what the user sees and does — rendering output, clicking buttons, typing in inputs, and verifying visible results.

This means if you refactor a component's internals (change from useState to useReducer, extract a custom hook, restructure the JSX) but the behavior stays the same, your tests should still pass. This gives you confidence to refactor without fear of breaking tests.

The query priority (getByRole first, getByTestId last) reinforces this — you find elements the same way a user or screen reader would, which also ensures your components are accessible."

---

**Q: How do you test async components?**

**Ideal Answer:**

"For components that fetch data or have async state updates, I use three tools:

1. `findBy` queries — they return a Promise and wait for the element to appear (with a timeout). Perfect for waiting for data to load.

2. `waitFor` — wraps an assertion and retries it until it passes or times out. Useful when you need to assert multiple things after an async operation.

3. MSW (Mock Service Worker) — intercepts network requests at the service worker level, providing realistic API mocking without changing component code. I set up handlers that return mock data, and the component's real fetch/axios code runs normally.

I also use `waitForElementToBeRemoved` to verify loading states disappear, and `server.use()` to override handlers for error scenarios in specific tests."

---

**Q: What's the difference between getBy, queryBy, and findBy?**

**Ideal Answer:**

"They differ in what they return and whether they're synchronous:

- `getBy` — synchronous, throws immediately if element isn't found. Use when the element SHOULD exist right now.
- `queryBy` — synchronous, returns null if not found (doesn't throw). Use for asserting an element does NOT exist.
- `findBy` — asynchronous (returns a Promise), waits up to 1 second for the element to appear. Use for elements that appear after async operations (data fetching, animations).

A common pattern: use `getBy` for elements present on initial render, `findBy` for elements that appear after loading, and `queryBy` with `.not.toBeInTheDocument()` to verify something was removed."

---

*Back to: [Day 1 Summary](./summary.md)*
