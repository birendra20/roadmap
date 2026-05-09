# Week 6, Day 2 — Compound Components Pattern

## Topics Covered
1. [Compound Components Pattern](./01-compound-components.md)

## Components Built

| Component | Sub-parts | Shared State |
|-----------|-----------|-------------|
| Tabs | Tabs.List, Tabs.Tab, Tabs.Panel | activeTab, selectTab |
| Accordion | Accordion.Item, Accordion.Trigger, Accordion.Content | openItems (Set), toggleItem |
| Dropdown | Dropdown.Trigger, Dropdown.Menu, Dropdown.Item | isOpen, selected, select |

## Key Takeaways
- Compound components = multiple components sharing implicit state via Context
- **The recipe:** Create Context → Custom hook (with error) → Parent owns state → Children consume
- Dot notation (`Parent.Child`) groups related components visually
- Like HTML's `<select>` + `<option>` — they "just work together"
- Benefits: flexible layout, readable API, no prop drilling, extensible
- Support both controlled (`activeTab` prop) and uncontrolled (`defaultTab` prop) modes
- Always add ARIA roles for accessibility (role="tab", aria-selected, aria-expanded)
- Real-world examples: Radix UI, Headless UI, Reach UI, Chakra UI

## The Recipe (memorize this)
1. `createContext(null)`
2. Custom hook with `if (!context) throw new Error(...)`
3. Parent: `useState` + `<Context.Provider value={...}>`
4. Children: `useContext` → read/update shared state
5. Attach via dot notation: `Parent.Child = function ...`

## Interview Questions Covered
- What is the compound components pattern?
- How do compound components share state?
- When would you choose compound components over props-based API?
- Build a Tabs component using compound components
