# Week 8, Day 3 — Integration Testing Patterns

## Key Takeaways

### What is Integration Testing?
- Tests multiple components working together (user flows)
- More realistic than unit tests, faster than E2E tests
- Example: Login form → submit → redirect to dashboard

### Testing User Flows

```jsx
test('login flow: submit → loading → redirect', async () => {
  const user = userEvent.setup();
  render(<App />, { wrapper: AllProviders });

  // Fill form
  await user.type(screen.getByLabelText(/email/i), 'test@example.com');
  await user.type(screen.getByLabelText(/password/i), 'password123');
  
  // Submit
  await user.click(screen.getByRole('button', { name: /sign in/i }));
  
  // Loading state
  expect(screen.getByText(/signing in/i)).toBeInTheDocument();
  
  // Success — redirected to dashboard
  await waitFor(() => {
    expect(screen.getByText(/welcome/i)).toBeInTheDocument();
  });
});
```

### Test Utilities — Custom Render with Providers

```jsx
function AllProviders({ children }) {
  return (
    <QueryClientProvider client={new QueryClient()}>
      <AuthProvider>
        <ThemeProvider>
          <MemoryRouter>
            {children}
          </MemoryRouter>
        </ThemeProvider>
      </AuthProvider>
    </QueryClientProvider>
  );
}

function renderWithProviders(ui, options) {
  return render(ui, { wrapper: AllProviders, ...options });
}
```

### MSW for Realistic API Mocking
- Intercepts at network level (not module level)
- Same handlers work for tests AND development
- Tests real fetch/axios code paths (not mocked implementations)

### Snapshot Testing — When Useful vs Noise

| ✅ Useful | ❌ Noise |
|-----------|----------|
| Component library (detect unintended visual changes) | Dynamic content (changes every render) |
| Static UI (headers, footers) | Components with dates/random IDs |
| Regression detection | Large component trees (hard to review diffs) |

## Interview Questions Covered
- How do you test user flows in React?
- What's the difference between unit, integration, and E2E tests?
- How do you set up test utilities with providers?
