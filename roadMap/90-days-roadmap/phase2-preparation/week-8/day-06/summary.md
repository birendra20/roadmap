# Week 8, Day 6 — Revision + Build Component Library

## Key Takeaways

### Build These 4 Components (Accessible, Tested, TypeScript)

| Component | Key Features |
|-----------|-------------|
| **Button** | Variants (primary, secondary, ghost), sizes, loading state, disabled, `aria-busy` |
| **Modal** | Focus trap, Escape to close, backdrop click, `aria-modal`, return focus on close |
| **Dropdown** | Keyboard navigation (arrows), `aria-expanded`, `role="listbox"`, click outside close |
| **Toast** | Auto-dismiss, stack multiple, `aria-live="polite"`, slide animation, dismiss button |

### Component Library Checklist (Per Component)

- [ ] TypeScript props interface with JSDoc comments
- [ ] Multiple variants/sizes via props
- [ ] Keyboard support (Tab, Enter, Escape, Arrows as needed)
- [ ] ARIA attributes (roles, states, properties)
- [ ] Focus management (where applicable)
- [ ] Unit tests (render, interaction, accessibility)
- [ ] Responsive (works on mobile)
- [ ] Composable (works with other components)

### Example: Button Component

```tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
}

function Button({
  variant = 'primary',
  size = 'md',
  loading = false,
  disabled,
  leftIcon,
  rightIcon,
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant} btn-${size}`}
      disabled={disabled || loading}
      aria-busy={loading}
      {...props}
    >
      {loading && <Spinner size="sm" />}
      {!loading && leftIcon}
      {children}
      {!loading && rightIcon}
    </button>
  );
}
```

### Phase 2 Completion Checklist

- [ ] Can explain React internals (fiber, reconciliation, batching) clearly
- [ ] Built 6+ custom hooks from scratch
- [ ] Understand state management trade-offs (Context vs Redux vs Zustand)
- [ ] Can profile and optimize React performance
- [ ] Can design 5+ frontend systems in 45 minutes each
- [ ] Can build a functional component in 60–90 minutes under pressure
- [ ] Comfortable with testing (RTL, hooks, async)
- [ ] Built accessible components with keyboard support

## What's Next
- Week 7-8 also includes **Frontend System Design** practice (Track 2)
- Week 7-8 includes **Machine Coding** practice (Track 3)
- Review all interview Q&As from each day's notes
- Practice explaining concepts out loud (mock interviews)
