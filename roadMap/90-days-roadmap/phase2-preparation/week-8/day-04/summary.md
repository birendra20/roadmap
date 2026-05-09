# Week 8, Day 4 — Component Architecture (Scalable Patterns)

## Key Takeaways

### Feature-Based Structure (Recommended)

```
src/
  features/
    auth/
      components/    (LoginForm, SignupForm, AuthGuard)
      hooks/         (useAuth, useSession)
      api/           (authApi.ts)
      types/         (User, AuthState)
      index.ts       (barrel export — public API)
    dashboard/
      components/
      hooks/
      api/
      types/
      index.ts
    cart/
      components/
      hooks/
      api/
      types/
      index.ts
  shared/
    components/      (Button, Modal, Input — used across features)
    hooks/           (useDebounce, useFetch — generic)
    utils/           (formatDate, cn — pure functions)
    types/           (ApiResponse, Pagination — shared types)
  app/
    layout.tsx
    page.tsx
    providers.tsx
```

### Why Feature-Based > File-Type-Based

| Feature-Based ✅ | File-Type-Based ❌ |
|------------------|-------------------|
| Related code together | Related code scattered |
| Easy to find everything for a feature | Hunt across 5 folders for one feature |
| Easy to delete a feature (delete folder) | Must find and delete from multiple places |
| Clear boundaries between features | Everything mixed together |
| Scales with team size | Gets chaotic at 50+ components |

### Colocation Principle
> Keep things that change together, close together.

- Component + its styles + its tests + its types = same folder
- Feature's API calls + hooks + components = same feature folder
- If only ONE component uses a hook, put it in that component's folder

### Barrel Exports (index.ts)

```typescript
// features/auth/index.ts — the public API of this feature
export { LoginForm } from './components/LoginForm';
export { useAuth } from './hooks/useAuth';
export type { User } from './types';

// Other features import from the barrel:
import { LoginForm, useAuth } from '@/features/auth';
```

**Pros:** Clean imports, encapsulation (hide internal structure)
**Cons:** Can break tree shaking, circular dependency risk, slower IDE

### Atomic Design (Component Hierarchy)

| Level | What | Example |
|-------|------|---------|
| Atoms | Smallest UI units | Button, Input, Icon, Badge |
| Molecules | Groups of atoms | SearchBar (Input + Button), FormField (Label + Input + Error) |
| Organisms | Complex UI sections | Header (Logo + Nav + SearchBar), ProductCard |
| Templates | Page layouts (no data) | DashboardLayout, AuthLayout |
| Pages | Templates with real data | DashboardPage, LoginPage |

## Interview Questions Covered
- How would you structure a large React application?
- What is the colocation principle?
- Feature-based vs file-type-based — which and why?
- What is Atomic Design?
