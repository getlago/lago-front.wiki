## Testing Stack

- **Jest** + **Testing Library** - Unit and component tests
- **Cypress** - End-to-end tests

## Test File Location

Tests live alongside the code they test in `__tests__/` folders:

```
src/
├── components/
│   └── MyComponent/
│       ├── MyComponent.tsx
│       └── __tests__/
│           └── MyComponent.test.tsx
├── hooks/
│   ├── useMyHook.ts
│   └── __tests__/
│       └── useMyHook.test.ts
```

E2E tests are in `cypress/e2e/` organized by feature.

## Running Tests

```bash
# Unit tests
pnpm test

# Unit tests with coverage
pnpm test:coverage

# E2E tests (opens Cypress)
pnpm test:e2e
```

## Using `data-test` Attributes

**Important:** Use constants for `data-test` attributes instead of hardcoded strings.

The project uses `data-test` (not `data-testid`) as the test ID attribute, configured in `src/test-utils.tsx`.

### Pattern

1. **Export test ID constants from the component:**

```tsx
// ✅ Good - Constant exported from component
export const DEFAULT_BADGE_TEST_ID = "default-badge";

export const PaymentMethodDetailsCell = ({ item }: Props): JSX.Element => {
  return <Chip data-test={DEFAULT_BADGE_TEST_ID} label="Default" />;
};
```

2. **Import and use the constant in tests:**

```tsx
import {
  DEFAULT_BADGE_TEST_ID,
  PaymentMethodDetailsCell,
} from "../PaymentMethodDetailsCell";

it("displays default badge", () => {
  render(<PaymentMethodDetailsCell item={paymentMethod} />);
  const badge = screen.getByTestId(DEFAULT_BADGE_TEST_ID);
  expect(badge).toBeInTheDocument();
});
```

### What to Avoid

```tsx
// ❌ Bad - Hardcoded string in component
<Chip data-test="default-badge" label="Default" />;

// ❌ Bad - Hardcoded string in test
const badge = screen.getByTestId("default-badge");

// ⚠️ Avoid - Using translation keys as test IDs
const badge = screen.getByTestId("text_17440321235444hcxi31f8j6");
```

### Naming Convention

- Pattern: `{COMPONENT_NAME}_TEST_ID` or `{ELEMENT_DESCRIPTION}_TEST_ID`
- Use kebab-case for the value: `'default-badge'`, `'submit-button'`

### Why Constants?

| Approach          | Problem                                                           |
| ----------------- | ----------------------------------------------------------------- |
| Hardcoded strings | Prone to typos, difficult to refactor, no type safety             |
| Translation keys  | Can change, couples tests to i18n, tests break when labels change |
| **Constants**     | Type-safe, easy to refactor, clear intent                         |

## Testing Library Best Practices

### Prefer User-Centric Queries

```tsx
// ✅ Preferred - queries that reflect user interaction
screen.getByRole("button", { name: /submit/i });
screen.getByLabelText("Email");
screen.getByPlaceholderText("Search...");

// ⚠️ Use when necessary
screen.getByTestId(SUBMIT_BUTTON_TEST_ID);
```

### Async Handling

```tsx
// ✅ Good - wait for elements
await waitFor(() => {
  expect(screen.getByText("Success")).toBeInTheDocument();
});

// ✅ Good - findBy queries
const element = await screen.findByText("Loaded data");
```

### User Events

```tsx
import userEvent from "@testing-library/user-event";

it("handles form submission", async () => {
  const user = userEvent.setup();
  render(<MyForm />);

  await user.type(screen.getByLabelText("Name"), "John");
  await user.click(screen.getByRole("button", { name: /submit/i }));

  expect(screen.getByText("Submitted!")).toBeInTheDocument();
});
```

## Cypress E2E Tests

E2E tests are organized by feature in `cypress/e2e/`:

```
cypress/
├── e2e/
│   ├── customers/
│   │   └── createCustomer.cy.ts
│   ├── invoices/
│   │   └── invoiceList.cy.ts
│   └── auth/
│       └── login.cy.ts
└── cypress.config.js
```

Use `data-test` attributes for reliable element selection in E2E tests as well.
