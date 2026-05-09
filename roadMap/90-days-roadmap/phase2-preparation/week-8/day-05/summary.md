# Week 8, Day 5 — Accessibility (a11y)

## Key Takeaways

### Why Accessibility Matters
- ~15% of world population has a disability
- Legal requirement in many countries (ADA, WCAG)
- Better UX for EVERYONE (keyboard users, slow connections, screen readers)
- SEO benefits (semantic HTML)
- Interview differentiator — most candidates ignore it

### ARIA Roles, States, and Properties

```jsx
// Roles — what IS this element?
<div role="dialog">...</div>
<nav role="navigation">...</nav>
<div role="alert">Error message</div>

// States — what's the current condition?
<button aria-expanded={isOpen}>Menu</button>
<input aria-invalid={hasError} />
<div aria-busy={loading}>...</div>

// Properties — additional info
<input aria-describedby="help-text" />
<button aria-label="Close dialog">×</button>
<div aria-live="polite">New notification</div>
```

### Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| Missing alt text | `<img alt="Description of image" />` |
| Non-semantic HTML (div soup) | Use `<button>`, `<nav>`, `<main>`, `<section>` |
| Color contrast too low | Minimum 4.5:1 for text, 3:1 for large text |
| No focus indicator | Never `outline: none` without replacement |
| Focus trap missing in modals | Tab should cycle within modal, not escape |
| Missing form labels | `<label htmlFor="id">` or `aria-label` |
| Click handlers on divs | Use `<button>` (has keyboard support built-in) |
| No skip navigation link | Add "Skip to main content" link for keyboard users |

### Keyboard Navigation Essentials

| Key | Expected behavior |
|-----|-------------------|
| Tab | Move to next focusable element |
| Shift+Tab | Move to previous focusable element |
| Enter/Space | Activate button/link |
| Escape | Close modal/dropdown |
| Arrow keys | Navigate within component (tabs, menus, radio groups) |

### Focus Management in Modals

```jsx
function AccessibleModal({ isOpen, onClose, children }) {
  const modalRef = useRef(null);
  const previousFocus = useRef(null);

  useEffect(() => {
    if (isOpen) {
      previousFocus.current = document.activeElement;
      modalRef.current?.focus();
    } else {
      previousFocus.current?.focus(); // Return focus on close
    }
  }, [isOpen]);

  // Trap focus within modal
  function handleKeyDown(e) {
    if (e.key === 'Escape') onClose();
    if (e.key === 'Tab') {
      const focusable = modalRef.current.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const first = focusable[0];
      const last = focusable[focusable.length - 1];

      if (e.shiftKey && document.activeElement === first) {
        e.preventDefault();
        last.focus();
      } else if (!e.shiftKey && document.activeElement === last) {
        e.preventDefault();
        first.focus();
      }
    }
  }

  if (!isOpen) return null;

  return (
    <div role="dialog" aria-modal="true" ref={modalRef} tabIndex={-1} onKeyDown={handleKeyDown}>
      {children}
      <button onClick={onClose} aria-label="Close dialog">×</button>
    </div>
  );
}
```

### Testing Tools
- **axe DevTools** — browser extension, finds WCAG violations
- **Lighthouse** — accessibility audit score
- **eslint-plugin-jsx-a11y** — catches issues at lint time
- **Screen reader testing** — VoiceOver (Mac), NVDA (Windows)

## Interview Questions Covered
- What are ARIA roles and when do you use them?
- How do you handle focus management in a modal?
- What are common accessibility issues in React apps?
- How do you test for accessibility?
