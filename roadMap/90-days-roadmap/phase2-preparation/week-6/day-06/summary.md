# Week 6, Day 6 — Controlled vs Uncontrolled + Form Patterns

## Topics Covered
1. [Controlled vs Uncontrolled + Forms](./01-controlled-uncontrolled-forms.md)

## Key Takeaways

### Controlled vs Uncontrolled

| | Controlled | Uncontrolled |
|--|-----------|-------------|
| Source of truth | React state | DOM |
| Re-renders | Every keystroke | None |
| Validation | Real-time | On submit |
| Use for | Most forms | File inputs, performance, simple forms |

### Multi-Step Form Architecture
- Single `formData` state object (persists across steps)
- Per-step validation (can't proceed without valid step)
- Clear errors on typing (better UX)
- Review step before submission
- Accessible: `aria-invalid`, `aria-describedby`, `role="alert"`

### Library Comparison
- **React Hook Form** — uncontrolled internally, minimal re-renders, 9KB, best for large/performance forms
- **Formik** — controlled internally, re-renders every keystroke, 44KB, simpler API for small forms

### Validation Strategy (Best Practice: Hybrid)
1. Show error on **blur** (user leaves field)
2. Clear error on **change** (user fixes it)
3. Never show errors while user is still typing the first time

## Interview Questions Covered
- What's the difference between controlled and uncontrolled components?
- How would you build a multi-step form?
- When would you choose React Hook Form over Formik?
