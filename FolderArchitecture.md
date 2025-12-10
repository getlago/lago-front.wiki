## Philosophy

> **Keep code as close to where it's used as possible, until you need it elsewhere.**

Our folder architecture is designed around **features** with finite scope, organized around the pages that present their concepts.

## Structure Overview

```
src/
├── components/              # Shared components (used across features)
│   └── MySharedComponent/
│       ├── MySharedComponent.tsx
│       ├── types.ts
│       ├── componentLogic.ts
│       └── __tests__/
│           ├── MySharedComponent.test.tsx
│           └── componentLogic.test.ts
│
├── core/                    # Application infrastructure
│   ├── apolloClient/        # Apollo setup and reactive variables
│   ├── router/              # React Router configuration
│   ├── serializers/         # Data transformation utilities
│   └── __tests__/
│       └── sharedLogicFunction.test.ts
│
├── hooks/                   # Shared hooks (used across features)
│   ├── useSharedHook.ts
│   └── __tests__/
│       └── useSharedHook.test.ts
│
├── pages/                   # Feature pages and their local code
│   └── myFeature/
│       ├── MyFeaturePage.tsx
│       │
│       ├── common/          # Shared within this feature
│       │   ├── aLogicFunction.ts
│       │   ├── ASharedComponent.tsx
│       │   └── __tests__/
│       │       ├── aLogicFunction.test.ts
│       │       └── ASharedComponent.test.tsx
│       │
│       └── ANotSharedComponent/  # Used only in one place
│           ├── ANotSharedComponent.tsx
│           ├── useNotSharedFeatureHook.ts
│           └── __tests__/
│               ├── ANotSharedComponent.test.tsx
│               └── useNotSharedFeatureHook.test.ts
│
├── generated/               # Auto-generated GraphQL types
├── layouts/                 # Layout components
└── styles/                  # Global styles and theme
```

## When to Move Code

### Scenario 1: Code Used in One Place

Keep it in the component/feature folder:

```
pages/customers/
└── CustomerCard/
    ├── CustomerCard.tsx
    └── useCustomerStatus.ts    # Only used by CustomerCard
```

### Scenario 2: Code Shared Within a Feature

Move to the feature's `common/` folder:

```
pages/customers/
├── common/
│   └── useCustomerStatus.ts    # Shared by multiple customer components
├── CustomerCard/
│   └── CustomerCard.tsx
└── CustomerList/
    └── CustomerList.tsx
```

### Scenario 3: Code Shared Across Features

Move to the appropriate top-level folder:

```
hooks/
└── useCustomerStatus.ts        # Used in customers, invoices, etc.
```

Or for components:

```
components/
└── CustomerBadge/
    └── CustomerBadge.tsx       # Used across multiple features
```

## Design System Components

Shared UI components live in the **design-system package**:

```
packages/design-system/
├── src/
│   ├── components/
│   │   ├── Button/
│   │   ├── Icon/
│   │   └── ...
│   └── icons/
└── public/
    └── images/
```

Import these via the package:

```typescript
import { Button, Icon, Typography } from "lago-design-system";
// or
import { Button } from "~/components/designSystem";
```

## File Naming

| Type       | Convention                  | Example                         |
| ---------- | --------------------------- | ------------------------------- |
| Components | PascalCase folder + file    | `CustomerCard/CustomerCard.tsx` |
| Hooks      | camelCase with `use` prefix | `useCustomerStatus.ts`          |
| Utilities  | camelCase                   | `formatAmount.ts`               |
| Types      | camelCase                   | `types.ts`                      |
| Tests      | Same name + `.test.ts(x)`   | `CustomerCard.test.tsx`         |

## Quick Reference

| Question                            | Answer                                 |
| ----------------------------------- | -------------------------------------- |
| Where do I put a new component?     | In the feature's `pages/` folder first |
| When do I move it to `components/`? | When it's used by multiple features    |
| Where are shared hooks?             | `src/hooks/`                           |
| Where are GraphQL types?            | `src/generated/` (auto-generated)      |
| Where are design system components? | `packages/design-system/`              |
