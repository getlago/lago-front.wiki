# lago-front

Welcome to the lago-front wiki!

## Local Environment Setup

Please refer to the [main Lago Wiki](https://github.com/getlago/lago/wiki) for full app installation instructions.

## Technology Stack

### Main Libraries

| Library                                                               | Purpose                        |
| --------------------------------------------------------------------- | ------------------------------ |
| [React 18](https://react.dev/)                                        | UI framework with TypeScript   |
| [Apollo Client 3](https://www.apollographql.com/docs/react/)          | GraphQL state management       |
| [React Router DOM](https://reactrouter.com/)                          | Navigation (legacy routes)     |
| [TanStack Router](https://tanstack.com/router)                        | Navigation (newer routes)      |
| [Material UI 5](https://mui.com/)                                     | Component library              |
| [TailwindCSS](https://tailwindcss.com/)                               | Utility-first CSS framework    |
| [Vite](https://vitejs.dev/)                                           | Build tool and dev server      |
| [Luxon](https://moment.github.io/luxon/)                              | Date/time handling             |
| [Formik](https://formik.org/) + [Yup](https://github.com/jquense/yup) | Form management and validation |

### Development Tools

| Tool                   | Purpose                                               |
| ---------------------- | ----------------------------------------------------- |
| ESLint + Prettier      | Code formatting (configs from `lago-configs` package) |
| Jest + Testing Library | Unit testing                                          |
| Cypress                | End-to-end testing                                    |
| GraphQL Code Generator | Auto-generate TypeScript types from GraphQL schemas   |
| Husky                  | Git hooks                                             |

## Monorepo Structure

This project uses **pnpm workspaces** with packages in `packages/*`:

```
lago-front/
├── packages/
│   ├── configs/          # Shared ESLint, TypeScript, Tailwind configs
│   └── design-system/    # Shared UI components, icons, and themes
├── src/                  # Main application source
├── cypress/              # E2E tests
└── translations/         # i18n JSON files
```

## Key Development Commands

> ⚠️ **Always use `pnpm`** - never use `npm` or `yarn`

| Command                 | Description                                             |
| ----------------------- | ------------------------------------------------------- |
| `pnpm dev`              | Start development server                                |
| `pnpm lint`             | Check code style                                        |
| `pnpm lint:fix`         | Fix code style issues                                   |
| `pnpm test`             | Run Jest unit tests                                     |
| `pnpm test:coverage`    | Run tests with coverage report                          |
| `pnpm test:e2e`         | Open Cypress for E2E tests                              |
| `pnpm codegen`          | Generate GraphQL types (run after schema/query changes) |
| `pnpm translations:add` | Add new translation keys                                |

**Note:** Linting and tests run automatically during PR pipelines.

## GraphQL Code Generation

We use [GraphQL Code Generator](https://www.graphql-code-generator.com/) to automatically generate TypeScript typings from our GraphQL queries and mutations.

### Workflow

1. Write your query/mutation using Apollo's `gql` tag:

```typescript
import { gql } from "@apollo/client";

export const GET_CUSTOMER = gql`
  query getCustomer($id: ID!) {
    customer(id: $id) {
      id
      name
      email
    }
  }
`;
```

2. Run the codegen command:

```bash
pnpm codegen
```

3. Import and use the generated typed hook:

```typescript
import { useGetCustomerQuery } from "~/generated/graphql";

const { data, loading, error } = useGetCustomerQuery({
  variables: { id: customerId },
});
```

**Important:** Always run `pnpm codegen` after modifying:

- GraphQL schemas
- Queries or mutations
- Fragments

## Project Structure

```
src/
├── components/        # Feature components organized by domain
├── core/              # Core utilities, Apollo setup, serializers, constants
│   ├── apolloClient/  # Apollo Client configuration
│   │   └── reactiveVars/  # Global state with reactive variables
│   ├── router/        # React Router configuration
│   ├── tanstackRouter/# TanStack Router (newer routes)
│   └── serializers/   # Data serialization utilities
├── generated/         # Auto-generated GraphQL types (don't edit manually)
├── hooks/             # Custom React hooks
├── layouts/           # Layout components
├── pages/             # Route/page components
└── styles/            # Reusable styled components
```

### Component Organization

Components are organized by business domain (e.g., `/components/customers/`, `/components/invoices/`).

**Important conventions:**

- Avoid default exports – use named exports for clarity
- Form components follow a pattern: base component + Formik-integrated field variant
- Keep related logic close to where it's used
