# Week 8, Day 1 — React Testing Library (Component Testing)

## Key Takeaways

### Philosophy: Test Behavior, Not Implementation
- Test what the USER sees and does, not internal state/methods
- If you refactor internals but behavior stays the same → tests should still pass
- "The more your tests resemble the way your software is used, the more confidence they give you"

### Query Priority (most accessible → least)
1. `getByRole` — accessible to everyone (screen readers, users)
2. `getByLabelText` — form inputs
3. `getByPlaceholderText` — when no label
4. `getByText` — non-interactive elements
5. `getByDisplayValue` — current input value
6. `getByTestId` — last resort (not user-visible)

### Core API

```jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';

// Render
render(<Counter />);

// Query
const button = screen.getByRole('button', { name: /increment/i });
const heading = screen.getByText(/count: 0/i);

// Act
fireEvent.click(button);
// or: await userEvent.click(button); // more realistic

// Assert
expect(screen.getByText(/count: 1/i)).toBeInTheDocument();
```

### Async Testing

```jsx
test('loads user data', async () => {
  render(<UserProfile userId="123" />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  
  await waitFor(() => {
    expect(screen.getByText('Birendra')).toBeInTheDocument();
  });
});
```

### Common Patterns
- `screen.getByRole('button', { name: /submit/i })` — find by accessible name
- `screen.queryByText('error')` — returns null if not found (for asserting absence)
- `screen.findByText('data')` — async, waits for element to appear
- `waitFor(() => expect(...))` — retry assertion until it passes or times out

## Interview Questions Covered
- What is the testing philosophy of React Testing Library?
- How do you test async components?
- What's the query priority and why?
