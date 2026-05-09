# Accessibility (a11y) — Complete Guide

## Why Accessibility Matters for Interviews

- ~15% of world population has a disability
- Legal requirement (ADA, WCAG 2.1 AA)
- **Interview differentiator** — most candidates ignore it completely
- Shows you think about ALL users, not just the happy path
- Better UX for everyone (keyboard users, slow connections, mobile)

---

## Semantic HTML — The Foundation

### The Problem: Div Soup

```jsx
// ❌ Screen reader sees: "generic, generic, generic, generic..."
<div class="header">
  <div class="nav">
    <div class="link" onClick={goHome}>Home</div>
    <div class="link" onClick={goAbout}>About</div>
  </div>
</div>
<div class="main">
  <div class="title">Welcome</div>
  <div class="button" onClick={submit}>Submit</div>
</div>
```

### The Fix: Semantic Elements

```jsx
// ✅ Screen reader sees: "banner, navigation, link Home, link About, main, heading Welcome, button Submit"
<header>
  <nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
  </nav>
</header>
<main>
  <h1>Welcome</h1>
  <button onClick={submit}>Submit</button>
</main>
```

### Semantic Elements Cheat Sheet

| Element | Purpose | Screen reader announces |
|---------|---------|----------------------|
| `<header>` | Page/section header | "banner" landmark |
| `<nav>` | Navigation links | "navigation" landmark |
| `<main>` | Primary content | "main" landmark |
| `<aside>` | Sidebar/related content | "complementary" landmark |
| `<footer>` | Page/section footer | "contentinfo" landmark |
| `<section>` | Thematic grouping | "region" (if labeled) |
| `<article>` | Self-contained content | "article" |
| `<button>` | Clickable action | "button" + name |
| `<a href>` | Navigation link | "link" + name |
| `<h1>`-`<h6>` | Headings (hierarchy) | "heading level N" |

---

## ARIA — When Semantic HTML Isn't Enough

### When to Use ARIA

> **First rule of ARIA:** Don't use ARIA if you can use a native HTML element.

ARIA is for custom widgets that don't have native HTML equivalents (tabs, accordions, comboboxes, tree views).

### ARIA Roles

```jsx
// Custom tab interface — no native HTML for this
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel-1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">Tab 2</button>
</div>
<div role="tabpanel" id="panel-1">Content 1</div>
<div role="tabpanel" id="panel-2" hidden>Content 2</div>
```

### ARIA States (Dynamic — Change with Interaction)

| Attribute | Use for | Example |
|-----------|---------|---------|
| `aria-expanded` | Collapsible content (accordion, dropdown) | `<button aria-expanded={isOpen}>` |
| `aria-selected` | Selected item (tabs, listbox) | `<div role="tab" aria-selected={active}>` |
| `aria-checked` | Custom checkbox/toggle | `<div role="checkbox" aria-checked={checked}>` |
| `aria-disabled` | Disabled but still visible | `<button aria-disabled={!canSubmit}>` |
| `aria-busy` | Loading content | `<div aria-busy={loading}>` |
| `aria-invalid` | Form validation error | `<input aria-invalid={hasError}>` |
| `aria-hidden` | Hide from screen readers (decorative) | `<span aria-hidden="true">🎉</span>` |

### ARIA Properties (Static — Describe Relationships)

| Attribute | Use for | Example |
|-----------|---------|---------|
| `aria-label` | Accessible name (no visible text) | `<button aria-label="Close">×</button>` |
| `aria-labelledby` | Name from another element | `<div aria-labelledby="title-id">` |
| `aria-describedby` | Additional description | `<input aria-describedby="help-text">` |
| `aria-controls` | Element this controls | `<button aria-controls="menu-id">` |
| `aria-live` | Announce dynamic changes | `<div aria-live="polite">New message</div>` |
| `aria-modal` | Modal dialog | `<div role="dialog" aria-modal="true">` |

---

## Keyboard Navigation

### Every Interactive Element Must Be Keyboard Accessible

| Key | Expected Behavior |
|-----|-------------------|
| `Tab` | Move to next focusable element |
| `Shift+Tab` | Move to previous focusable element |
| `Enter` | Activate button/link |
| `Space` | Activate button, toggle checkbox |
| `Escape` | Close modal/dropdown/popover |
| `Arrow keys` | Navigate within widget (tabs, menu, radio group) |
| `Home/End` | Jump to first/last item in list |

### Making Custom Elements Keyboard Accessible

```jsx
// ❌ Div with onClick — not keyboard accessible!
<div onClick={handleClick}>Click me</div>
// Can't Tab to it, can't press Enter to activate

// ✅ Fix 1: Just use a button
<button onClick={handleClick}>Click me</button>

// ✅ Fix 2: If you MUST use a div (rare)
<div
  role="button"
  tabIndex={0}
  onClick={handleClick}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      handleClick();
    }
  }}
>
  Click me
</div>
// But seriously, just use <button>
```

### Tab Order (tabIndex)

| Value | Behavior |
|-------|----------|
| Not set | Natural DOM order (default — usually correct) |
| `tabIndex={0}` | Add to natural tab order (for custom interactive elements) |
| `tabIndex={-1}` | Focusable via JS (`.focus()`) but NOT in tab order |
| `tabIndex={1+}` | ❌ NEVER use — breaks natural order, confuses users |

---

## Focus Management

### Focus Trap in Modals

When a modal is open, Tab should cycle WITHIN the modal — never escape to the page behind.

```jsx
function AccessibleModal({ isOpen, onClose, title, children }) {
  const modalRef = useRef(null);
  const previousFocusRef = useRef(null);

  useEffect(() => {
    if (isOpen) {
      // Save current focus to restore later
      previousFocusRef.current = document.activeElement;
      // Move focus into modal
      modalRef.current?.focus();
      // Prevent body scroll
      document.body.style.overflow = 'hidden';
    } else {
      // Restore focus to trigger element
      previousFocusRef.current?.focus();
      document.body.style.overflow = '';
    }
  }, [isOpen]);

  function handleKeyDown(e) {
    if (e.key === 'Escape') {
      onClose();
      return;
    }

    if (e.key === 'Tab') {
      const focusableElements = modalRef.current.querySelectorAll(
        'a[href], button:not([disabled]), textarea, input, select, [tabindex]:not([tabindex="-1"])'
      );
      const firstElement = focusableElements[0];
      const lastElement = focusableElements[focusableElements.length - 1];

      // Shift+Tab on first element → wrap to last
      if (e.shiftKey && document.activeElement === firstElement) {
        e.preventDefault();
        lastElement.focus();
      }
      // Tab on last element → wrap to first
      else if (!e.shiftKey && document.activeElement === lastElement) {
        e.preventDefault();
        firstElement.focus();
      }
    }
  }

  if (!isOpen) return null;

  return (
    <>
      {/* Backdrop */}
      <div className="modal-backdrop" onClick={onClose} aria-hidden="true" />
      
      {/* Modal */}
      <div
        ref={modalRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        tabIndex={-1}
        onKeyDown={handleKeyDown}
        className="modal"
      >
        <h2 id="modal-title">{title}</h2>
        {children}
        <button onClick={onClose} aria-label="Close dialog">×</button>
      </div>
    </>
  );
}
```

### Key Accessibility Features:
- `role="dialog"` + `aria-modal="true"` — screen reader announces it's a modal
- `aria-labelledby` — connects modal to its title
- `tabIndex={-1}` on modal — allows programmatic focus without adding to tab order
- Focus trap — Tab cycles within modal
- Escape closes — standard keyboard pattern
- Focus restoration — returns focus to trigger button on close
- Body scroll lock — prevents background scrolling

---

## Live Regions — Announcing Dynamic Changes

When content updates without user action (notifications, form errors, live scores), screen readers need to be told.

```jsx
// Polite — waits for screen reader to finish current announcement
<div aria-live="polite" aria-atomic="true">
  {notification && <p>{notification}</p>}
</div>

// Assertive — interrupts immediately (use sparingly — errors only)
<div aria-live="assertive">
  {error && <p role="alert">{error}</p>}
</div>

// role="alert" is shorthand for aria-live="assertive" + aria-atomic="true"
<span role="alert">{errorMessage}</span>

// role="status" is shorthand for aria-live="polite"
<span role="status">{successMessage}</span>
```

### When to Use Which

| Urgency | Use | Example |
|---------|-----|---------|
| Critical error | `role="alert"` or `aria-live="assertive"` | Form validation error, session expired |
| Status update | `role="status"` or `aria-live="polite"` | "3 results found", "Message sent" |
| Background update | `aria-live="polite"` | New chat message, score update |

---

## Color & Contrast

### WCAG Contrast Requirements

| Text type | Minimum ratio | Tool to check |
|-----------|--------------|---------------|
| Normal text (< 18px) | 4.5:1 | WebAIM Contrast Checker |
| Large text (≥ 18px bold or ≥ 24px) | 3:1 | Chrome DevTools |
| UI components (borders, icons) | 3:1 | axe DevTools |

### Don't Rely on Color Alone

```jsx
// ❌ Only color indicates error — colorblind users can't see it
<input style={{ borderColor: hasError ? 'red' : 'gray' }} />

// ✅ Color + icon + text
<input
  style={{ borderColor: hasError ? 'red' : 'gray' }}
  aria-invalid={hasError}
  aria-describedby={hasError ? 'error-msg' : undefined}
/>
{hasError && (
  <span id="error-msg" role="alert">
    ⚠️ This field is required
  </span>
)}
```

---

## Forms — Accessible Patterns

### Every Input Needs a Label

```jsx
// ✅ Explicit label (preferred)
<label htmlFor="email">Email address</label>
<input id="email" type="email" />

// ✅ aria-label (when no visible label)
<input aria-label="Search" type="search" placeholder="Search..." />

// ✅ aria-labelledby (label is elsewhere)
<h2 id="billing-title">Billing Address</h2>
<input aria-labelledby="billing-title" />

// ❌ Placeholder is NOT a label (disappears on focus)
<input placeholder="Email" /> // Screen reader may not announce this
```

### Error Messages

```jsx
function FormField({ label, name, error, ...inputProps }) {
  const errorId = `${name}-error`;
  const hasError = !!error;

  return (
    <div>
      <label htmlFor={name}>{label}</label>
      <input
        id={name}
        aria-invalid={hasError}
        aria-describedby={hasError ? errorId : undefined}
        {...inputProps}
      />
      {hasError && (
        <span id={errorId} role="alert" className="error">
          {error}
        </span>
      )}
    </div>
  );
}
```

---

## Testing Accessibility

### Automated Tools

| Tool | What it catches | Limitation |
|------|----------------|-----------|
| axe DevTools (browser extension) | ~30-40% of WCAG issues | Can't test keyboard flows |
| eslint-plugin-jsx-a11y | Missing alt, roles, labels at lint time | Static analysis only |
| Lighthouse (accessibility audit) | Contrast, labels, ARIA misuse | Automated checks only |
| jest-axe (in tests) | Same as axe, in unit tests | Same limitations |

### jest-axe in Tests

```jsx
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

test('form has no accessibility violations', async () => {
  const { container } = render(<LoginForm />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Manual Testing (Catches the Other 60%)

1. **Keyboard only** — unplug mouse, navigate entire page with Tab/Enter/Escape
2. **Screen reader** — VoiceOver (Mac: Cmd+F5), NVDA (Windows, free)
3. **Zoom to 200%** — content should still be usable
4. **Disable CSS** — content should still make sense in reading order

---

## Common Accessibility Patterns for Interviews

### Skip Navigation Link

```jsx
// First focusable element on page — lets keyboard users skip nav
<a href="#main-content" className="skip-link">
  Skip to main content
</a>
<nav>...</nav>
<main id="main-content">...</main>

// CSS: hidden until focused
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus {
  position: static;
  left: auto;
}
```

### Accessible Dropdown Menu

```jsx
function DropdownMenu({ label, items }) {
  const [isOpen, setIsOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(-1);
  const menuRef = useRef(null);

  function handleKeyDown(e) {
    switch (e.key) {
      case 'ArrowDown':
        e.preventDefault();
        setActiveIndex(i => Math.min(i + 1, items.length - 1));
        break;
      case 'ArrowUp':
        e.preventDefault();
        setActiveIndex(i => Math.max(i - 1, 0));
        break;
      case 'Enter':
      case ' ':
        if (activeIndex >= 0) items[activeIndex].action();
        setIsOpen(false);
        break;
      case 'Escape':
        setIsOpen(false);
        break;
    }
  }

  return (
    <div onKeyDown={handleKeyDown}>
      <button
        aria-expanded={isOpen}
        aria-haspopup="true"
        onClick={() => setIsOpen(!isOpen)}
      >
        {label}
      </button>
      {isOpen && (
        <ul role="menu" ref={menuRef}>
          {items.map((item, index) => (
            <li
              key={item.id}
              role="menuitem"
              tabIndex={-1}
              className={index === activeIndex ? 'active' : ''}
              onClick={item.action}
            >
              {item.label}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

---

## Interview Q&A

**Q: What are ARIA roles and when do you use them?**

**Ideal Answer:**

- ARIA roles tell assistive technologies WHAT an element is when semantic HTML isn't sufficient
- For example, a custom tab interface built with divs needs `role='tab'`, `role='tablist'`, and `role='tabpanel'` so screen readers understand the widget structure
- The first rule of ARIA is: **don't use it if a native HTML element exists** — a `<button>` already has the button role, keyboard support, and focus management built in
- ARIA is for custom widgets like comboboxes, tree views, and tab interfaces that have no native HTML equivalent
- ARIA also provides:
  - **States** (`aria-expanded`, `aria-selected`, `aria-invalid`) — communicate dynamic changes
  - **Properties** (`aria-label`, `aria-describedby`, `aria-controls`) — describe relationships between elements

---

**Q: How do you handle focus management in a modal?**

**Ideal Answer:**

- A modal needs four focus management behaviors:
  - **Move focus into the modal** when it opens — typically to the first focusable element or the modal container itself (with tabIndex=-1)
  - **Trap focus** — Tab and Shift+Tab should cycle within the modal, never escaping to the page behind. Query all focusable elements inside the modal and manually wrap focus from last→first and first→last
  - **Close on Escape** — standard keyboard pattern users expect
  - **Restore focus** on close — save a reference to the element that triggered the modal (`document.activeElement` before opening), and call `.focus()` on it when the modal closes
- Also add `aria-modal='true'` and `role='dialog'` so screen readers announce it as a modal
- Lock body scroll to prevent the background from scrolling

---

**Q: How do you test for accessibility?**

**Ideal Answer:**

- Use a layered approach because no single tool catches everything:
  - **Lint time** — eslint-plugin-jsx-a11y catches missing alt text, invalid ARIA, and missing labels as you code
  - **Unit tests** — jest-axe runs automated accessibility checks on rendered components. Add `expect(results).toHaveNoViolations()` to critical component tests
  - **Browser** — axe DevTools extension and Lighthouse audit catch contrast issues, missing landmarks, and ARIA misuse on the running page
  - **Manual** — keyboard-only navigation (can I reach everything with Tab? Can I activate with Enter? Can I close with Escape?) and screen reader testing with VoiceOver
- Automated tools catch about 30-40% of issues — the rest requires human testing
- Full WCAG compliance requires expert accessibility review and testing with actual assistive technology users

---

*Back to: [Day 5 Summary](./summary.md)*
