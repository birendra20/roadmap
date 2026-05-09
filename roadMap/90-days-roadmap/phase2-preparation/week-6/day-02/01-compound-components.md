# Compound Components Pattern

## What is the Compound Components Pattern?

### Interview-Ready Definition

Compound components are a set of components that **work together** to form a complete UI element, sharing **implicit state** through Context without the consumer needing to wire it up manually. The parent manages the state, and children access it automatically.

Think of HTML's native `<select>` and `<option>`:

```html
<select>
  <option value="a">Apple</option>
  <option value="b">Banana</option>
</select>
```

`<select>` manages which option is selected. `<option>` knows if IT is selected. You don't pass `isSelected` props manually — they communicate implicitly. The compound components pattern recreates this "just works together" experience for custom React components.

---

## Why Use This Pattern?

### ❌ Without Compound Components (Rigid, Hard to Customize)

```jsx
<Tabs
  activeTab="tab1"
  onTabChange={setActiveTab}
  tabs={[
    { id: 'tab1', label: 'Profile', content: <Profile /> },
    { id: 'tab2', label: 'Settings', content: <Settings /> },
  ]}
/>
```

**Problems:**
- Rigid API — can't customize layout or add elements between tabs
- All config crammed into one prop (hard to read)
- Can't conditionally render tabs easily
- Can't add icons, badges, or custom styling per tab without complex config

### ✅ With Compound Components (Flexible, Readable)

```jsx
<Tabs defaultTab="tab1">
  <Tabs.List>
    <Tabs.Tab id="tab1">Profile</Tabs.Tab>
    <Tabs.Tab id="tab2">Settings</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel id="tab1"><Profile /></Tabs.Panel>
  <Tabs.Panel id="tab2"><Settings /></Tabs.Panel>
</Tabs>
```

**Benefits:**
- Flexible layout — consumer controls the structure
- Readable — looks like what it IS
- Extensible — easy to add new tabs, rearrange, add dividers between
- Implicit state — no prop drilling, no manual wiring
- Each piece can be styled independently

---

## How It Works — The Mechanism

```mermaid
graph TD
    A[Parent Component - Tabs<br/>Owns state: activeTab] -->|Wraps children in Context Provider| B[TabsContext.Provider]
    B --> C[Tabs.List<br/>Just a wrapper div with role=tablist]
    B --> D[Tabs.Tab<br/>Reads activeTab from context<br/>Calls selectTab on click]
    B --> E[Tabs.Panel<br/>Reads activeTab from context<br/>Renders only if id matches]
```

### Explanation:
- **Parent (Tabs)** — owns the state (`activeTab`, `selectTab`), wraps children in a Context Provider
- **Children (Tab, Panel)** — consume the context to read/update shared state
- **Consumer** — just composes the pieces, doesn't manage any state
- **The magic:** children don't need explicit props for the shared state — they grab it from context

---

## The Recipe (Same for Every Compound Component)

1. **Create a Context** for shared state
2. **Create a custom hook** to consume context (with error message if used outside parent)
3. **Parent component** owns state + wraps children in Provider
4. **Child components** consume context to read/update state
5. **Attach children to parent** using dot notation (`Parent.Child`)

---

## Implementation 1: Tabs

```jsx
import { createContext, useContext, useState } from 'react';

// Step 1: Create context
const TabsContext = createContext(null);

// Step 2: Custom hook with error handling
function useTabsContext() {
  const context = useContext(TabsContext);
  if (!context) {
    throw new Error('Tabs compound components must be used within <Tabs>');
  }
  return context;
}

// Step 3: Parent — owns state, provides context
function Tabs({ children, defaultTab, onChange }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  function selectTab(tabId) {
    setActiveTab(tabId);
    onChange?.(tabId);
  }

  return (
    <TabsContext.Provider value={{ activeTab, selectTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

// Step 4: Child components — consume context
Tabs.List = function TabList({ children }) {
  return <div role="tablist" className="tabs-list">{children}</div>;
};

Tabs.Tab = function Tab({ id, children }) {
  const { activeTab, selectTab } = useTabsContext();
  const isActive = activeTab === id;

  return (
    <button
      role="tab"
      aria-selected={isActive}
      className={`tab ${isActive ? 'tab--active' : ''}`}
      onClick={() => selectTab(id)}
    >
      {children}
    </button>
  );
};

Tabs.Panel = function TabPanel({ id, children }) {
  const { activeTab } = useTabsContext();
  if (activeTab !== id) return null;

  return (
    <div role="tabpanel" className="tab-panel">
      {children}
    </div>
  );
};
```

### Key Design Decisions

| Decision | Why |
|----------|-----|
| Context + custom hook | Clean error message if used outside parent |
| Dot notation (`Tabs.Tab`) | Groups related components, clear they belong together |
| `role="tab"`, `aria-selected` | Accessibility — screen readers understand tab interface |
| `onChange` callback on parent | Lets consumer react to changes (analytics, URL sync) |
| `defaultTab` (uncontrolled) | Simpler for most use cases; could add `activeTab` prop for controlled mode |

---

## Implementation 2: Accordion

```jsx
const AccordionContext = createContext(null);

function useAccordionContext() {
  const context = useContext(AccordionContext);
  if (!context) throw new Error('Accordion components must be used within <Accordion>');
  return context;
}

function Accordion({ children, allowMultiple = false }) {
  const [openItems, setOpenItems] = useState(new Set());

  function toggleItem(id) {
    setOpenItems(prev => {
      const next = new Set(prev);
      if (next.has(id)) {
        next.delete(id);
      } else {
        if (!allowMultiple) next.clear(); // Close others in single mode
        next.add(id);
      }
      return next;
    });
  }

  function isOpen(id) {
    return openItems.has(id);
  }

  return (
    <AccordionContext.Provider value={{ toggleItem, isOpen }}>
      <div className="accordion">{children}</div>
    </AccordionContext.Provider>
  );
}

Accordion.Item = function AccordionItem({ children }) {
  return <div className="accordion-item">{children}</div>;
};

Accordion.Trigger = function AccordionTrigger({ id, children }) {
  const { toggleItem, isOpen } = useAccordionContext();

  return (
    <button
      className="accordion-trigger"
      aria-expanded={isOpen(id)}
      onClick={() => toggleItem(id)}
    >
      {children}
      <span className="icon">{isOpen(id) ? '−' : '+'}</span>
    </button>
  );
};

Accordion.Content = function AccordionContent({ id, children }) {
  const { isOpen } = useAccordionContext();
  if (!isOpen(id)) return null;

  return (
    <div className="accordion-content" role="region">
      {children}
    </div>
  );
};
```

### Usage

```jsx
<Accordion allowMultiple={false}>
  <Accordion.Item>
    <Accordion.Trigger id="faq1">What is React?</Accordion.Trigger>
    <Accordion.Content id="faq1">
      React is a JavaScript library for building user interfaces.
    </Accordion.Content>
  </Accordion.Item>

  <Accordion.Item>
    <Accordion.Trigger id="faq2">What is JSX?</Accordion.Trigger>
    <Accordion.Content id="faq2">
      JSX is a syntax extension for writing HTML-like code in JavaScript.
    </Accordion.Content>
  </Accordion.Item>
</Accordion>
```

### Design Choice: `allowMultiple`
- `false` (default) — only one item open at a time (closes others)
- `true` — multiple items can be open simultaneously
- Uses a `Set` for O(1) lookup/add/delete operations

---

## Implementation 3: Dropdown/Select

```jsx
const DropdownContext = createContext(null);

function useDropdownContext() {
  const context = useContext(DropdownContext);
  if (!context) throw new Error('Dropdown components must be used within <Dropdown>');
  return context;
}

function Dropdown({ children, onSelect }) {
  const [isOpen, setIsOpen] = useState(false);
  const [selected, setSelected] = useState(null);
  const dropdownRef = useRef(null);

  // Close on click outside (reusing our custom hook!)
  useOnClickOutside(dropdownRef, () => setIsOpen(false));

  function select(value, label) {
    setSelected({ value, label });
    setIsOpen(false);
    onSelect?.(value);
  }

  return (
    <DropdownContext.Provider value={{ isOpen, setIsOpen, selected, select }}>
      <div ref={dropdownRef} className="dropdown">
        {children}
      </div>
    </DropdownContext.Provider>
  );
}

Dropdown.Trigger = function DropdownTrigger({ placeholder = 'Select...' }) {
  const { isOpen, setIsOpen, selected } = useDropdownContext();

  return (
    <button
      className="dropdown-trigger"
      aria-expanded={isOpen}
      aria-haspopup="listbox"
      onClick={() => setIsOpen(!isOpen)}
    >
      {selected ? selected.label : placeholder}
      <span>{isOpen ? '▲' : '▼'}</span>
    </button>
  );
};

Dropdown.Menu = function DropdownMenu({ children }) {
  const { isOpen } = useDropdownContext();
  if (!isOpen) return null;

  return (
    <ul role="listbox" className="dropdown-menu">
      {children}
    </ul>
  );
};

Dropdown.Item = function DropdownItem({ value, children }) {
  const { select, selected } = useDropdownContext();
  const isSelected = selected?.value === value;

  return (
    <li
      role="option"
      aria-selected={isSelected}
      className={`dropdown-item ${isSelected ? 'selected' : ''}`}
      onClick={() => select(value, children)}
    >
      {children}
    </li>
  );
};
```

### Usage

```jsx
<Dropdown onSelect={(val) => console.log('Selected:', val)}>
  <Dropdown.Trigger placeholder="Choose a fruit" />
  <Dropdown.Menu>
    <Dropdown.Item value="apple">Apple</Dropdown.Item>
    <Dropdown.Item value="banana">Banana</Dropdown.Item>
    <Dropdown.Item value="cherry">Cherry</Dropdown.Item>
  </Dropdown.Menu>
</Dropdown>
```

### Note: Reusing Custom Hooks
This Dropdown uses `useOnClickOutside` from Day 1 — compound components compose well with custom hooks.

---

## When to Use vs When NOT to Use

| ✅ Use when | ❌ Don't use when |
|------------|-------------------|
| Component has multiple related sub-parts | Component is simple (just a button) |
| Consumer needs layout flexibility | Fixed layout is fine |
| Multiple children need shared state | Only one child needs the state |
| You want a declarative, readable API | A simple props-based API is sufficient |
| Building a component library | Building a one-off internal component |

### Common Compound Component Examples in the Wild
- Radix UI (Dialog.Root, Dialog.Trigger, Dialog.Content)
- Headless UI (Menu.Button, Menu.Items, Menu.Item)
- Reach UI (Tabs, TabList, Tab, TabPanels, TabPanel)
- Chakra UI (Accordion, AccordionItem, AccordionButton, AccordionPanel)

---

## Controlled vs Uncontrolled Compound Components

### Uncontrolled (simpler — state lives inside)

```jsx
// Consumer doesn't manage state — component handles it internally
<Tabs defaultTab="tab1">
  <Tabs.Tab id="tab1">One</Tabs.Tab>
  <Tabs.Tab id="tab2">Two</Tabs.Tab>
</Tabs>
```

### Controlled (flexible — state lives outside)

```jsx
// Consumer manages state — useful for URL sync, persistence
const [activeTab, setActiveTab] = useState('tab1');

<Tabs activeTab={activeTab} onChange={setActiveTab}>
  <Tabs.Tab id="tab1">One</Tabs.Tab>
  <Tabs.Tab id="tab2">Two</Tabs.Tab>
</Tabs>
```

### Supporting Both (production pattern)

```jsx
function Tabs({ children, defaultTab, activeTab: controlledTab, onChange }) {
  const [internalTab, setInternalTab] = useState(defaultTab);
  
  // Use controlled value if provided, otherwise internal
  const isControlled = controlledTab !== undefined;
  const currentTab = isControlled ? controlledTab : internalTab;

  function selectTab(tabId) {
    if (!isControlled) setInternalTab(tabId);
    onChange?.(tabId);
  }

  return (
    <TabsContext.Provider value={{ activeTab: currentTab, selectTab }}>
      {children}
    </TabsContext.Provider>
  );
}
```

---

## Interview Q&A

**Q: What is the compound components pattern?**

**Ideal Answer:**

- Compound components are a group of components that work together sharing implicit state through React Context
- The parent component owns the state and provides it via a Context Provider
- Child components consume that context to read or update the shared state
- The consumer just composes the pieces declaratively without manually wiring state between them
- It's like HTML's `<select>` and `<option>` — they communicate implicitly
- Use this pattern for complex UI elements like Tabs, Accordions, Dropdowns, and Modals where the consumer needs layout flexibility but the components need to share state internally

---

**Q: How do compound components share state?**

**Ideal Answer:**

- Through **React Context**
- The parent creates a context and wraps its children in a Provider with the shared state as the value
- Each child component uses `useContext` (typically wrapped in a custom hook with error handling) to access that state
- This means children can be nested at any depth and still access the shared state — no prop drilling needed
- The custom hook pattern also provides a good developer experience: if someone uses a child component outside the parent, they get a clear error message like 'Tabs.Tab must be used within a Tabs component'

---

**Q: When would you choose compound components over a simple props-based API?**

**Ideal Answer:**

- Choose compound components when:
  - The component has multiple sub-parts that need shared state (tabs + panels, trigger + menu)
  - The consumer needs layout flexibility — they might want to add dividers, reorder elements, or conditionally render parts
  - Building a component library where different consumers have different layout needs
- Stick with a simple props-based API when the component is straightforward, has a fixed layout, or when the flexibility of compound components would be over-engineering for the use case

---

**Q: Build a Tabs component using compound components.**

**Ideal Answer:** *(Write the implementation above — Context + Parent + Tab + Panel)*

Key points to hit:
1. Create context with custom hook (error handling)
2. Parent owns state, provides via Provider
3. Tab reads activeTab, calls selectTab on click
4. Panel reads activeTab, conditionally renders
5. Add ARIA roles for accessibility

---

*Back to: [Day 2 Summary](./summary.md)*
