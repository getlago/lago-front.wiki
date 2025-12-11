We use prettier and a linter. Please make sure your code editor is correctly configured.

## General Rules

- Format your commits with [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) (emojis are welcome though 😜)
- Any component prop referring to an action must be prefixed by `on` (ex: `onSubmit` )

## Design

Refer to [Design Guidelines](https://github.com/getlago/lago-front/wiki/DesignGuidelines)

## Import/Export

- Use mainly absolute imports : `~/page/Home` , it will be easier to update it the file is moved

⚠️ **Do not use absolute import for a sibling if there is an ``index.ts` that exports all the siblings.** You'll create a circular import that might break the app

- Except for `pages` , prefer named export over default exports. This will allow us to avoid mistypings in component/functions names
- For lodash, import with the following way : `import _get from 'lodash/get'` - for a better tree-shaking

## Make the code readable

If you need to document a lot, it's because your code isn't clear enough. Try to change variable names, cut components in smaller ones.
Someone should be easily able to take over your code if needed.

## Make it refacto-friendly

When you do something, try to think about refactoring that code. Use variable for any hard coded value (like route names etc...). Use enums whenever you can.

## Style

To avoid dead code, all the style should be in the same file as the TS code using it.
If you use the same style several time (general rule is >= 3 times but that's up to you) consider making a reusable style file.

⚠️ Inline css is forbidden in the app

## Query / Mutation with apollo client

Always use the hooks generated with the codegen to query or mutate datas from the api.

1. Define your qgl schema
2. Run `yarn codegen`
3. Use the hook and/or the fragment generated

```tsx
// Sub component OrganizationDetails
import { CurrentOrganizationFragment } from "~/generated/graphql";

gql`
  fragment CurrentOrganization on Organization {
    id
    name
  }
`;

export const OrganizationDetails = (
  organisation: CurrentOrganizationFragment
) => {
  return <div>{organisation.name}</div>;
};
```

```tsx
// Parent component UserInfo
import {
  useUserIdentifierQuery,
  CurrentOrganizationFragmentDoc,
  useUpdateUserMutation,
} from "~/generated/graphql";
import { OrganizationDetails } from "./OrganizationDetails";

gql`
  query UserIdentifier {
    currentUser {
      id
      email
      organisation {
          ...CurrentOrganizationFragmentDoc
      }
    }
  }

  muation updateUser($input: UserInput!) {
      updateUser(input: $input) {
        id
      }
  }

  ${CurrentOrganizationFragmentDoc}
`;

const UserIdentifier = () => {
  const { data, loading, error } = useUserIdentifierQuery();
  const [updateUser] = useUpdateUserMutation();

  return (
    <div>
      <div>User email : {data?.currentUser?.email}</div>
      <OrganizationDetails organisation={data?.currentUser?.organisation} />
    </div>
  );
};
```

_Note_ : One query will generate 2 hooks : **useYourQueryNameQuery** & **useYourQueryNameLazyQuery**

⚠️ If one of the subcomponent uses a part of the main query, make sure this component defines a fragment to avoid useless data fetching.

## Discriminated unions rather than c**onditional props**

We prefer to have our props described with “discrimination” and prevent optional props overuse.
Do it as much as possible as it helps understanding the logic how props are used.

```tsx
// bad
type Props = {
	authenticated: boolean
	level?: 'basic' | 'admin'
}

// good
type Props = 
  | { authenticated: true; level: 'basic' | 'admin' }
  | { authenticated: false };
```

## Explicit function return type

Always write the return type of a function explicitly 

```tsx
// bad
function addNumbers(a: number, b: number) {
	return a + b
}

// good
function addNumbers(a: number, b: number): number {
	return a + b
}
```

## No nested ternary

Prevent anything deeper than 2 levels

```tsx
// bad
const role = isAdmin ? (isManager ? "Manager" : "Admin") : "User";

// good
function getRole (): string {
	if (!isAdmin) return "User"
	if (isManager) return "Manager"
	
	return "Admin"
}

const role = getRole()

```

## Prefer early returns

Makes the code way more readable

```jsx
// bad
function getStatus(user) {
  let status;
  if (user.isActive) {
    if (user.isAdmin) {
      status = "Admin";
    } else {
      status = "Active";
    }
  } else {
    status = "Inactive";
  }
  return status;
}

// good
function getStatus(user) {
  if (!user.isActive) return "Inactive";
  if (user.isAdmin) return "Admin";
  return "Active";
}

```

## Prefer logic out of JSX

Extract any logic above, when it starts to be 

```tsx
// bad
return (
  <div>
    {score > 80 ? "High" : score > 50 ? "Medium" : "Low"}
  </div>
);

// good
let label;
if (score > 80) {
  label = "High";
} else if (score > 50) {
  label = "Medium";
} else {
  label = "Low";
}
return (
  <div>
    {label}
  </div>
);
```

## Testing Best Practices

### Using `data-test` Attributes with Constants

When possible, use constants for `data-test` attributes instead of hardcoded strings or, even worse, using translation label keys from `translations/base.json`. This ensures consistency, maintainability, prevents typos in tests, and prevents test failures when labels change but the software logic remains unchanged.

### How

**1. Export Test ID constants from the component file**

- Define constants using the naming pattern
    
    `{COMPONENT_NAME}_TEST_ID` or `{ELEMENT_DESCRIPTION}_TEST_ID`
    
- Use kebab case for the constant value
    
    Examples:
    
    - `'default-badge'`
    - `'overdue-invoices-alert'`

**2. Use the constant inside the component**

- Apply the constant to the `data-test` attribute:

**3. Import and use the constant in tests**

- Import the constant from the component file
- Use it with `getByTestId()` or `queryByTestId()` from Testing Library

```jsx
// ❌ Bad - Hardcoded string in component
export const PaymentMethodDetailsCell = ({ item }: Props): JSX.Element => {
  return (
    <Chip data-test="default-badge" label="Default" />
  )
}

// ❌ Bad - Hardcoded string in test
import { PaymentMethodDetailsCell } from '../PaymentMethodDetailsCell'

it('displays default badge', () => {
  render(<PaymentMethodDetailsCell item={paymentMethod} />)
  const badge = screen.getByTestId('default-badge') // Hardcoded string
  expect(badge).toBeInTheDocument()
})

// ⚠️ Avoid - Using translation keys as test IDs (only if strictly necessary)
import { PaymentMethodDetailsCell } from '../PaymentMethodDetailsCell'

it('displays default badge', () => {
  render(<PaymentMethodDetailsCell item={paymentMethod} />)
  // Avoid using translation keys as test IDs - prefer constants instead
  // Only use this approach if strictly necessary and no better alternative exists
  const badge = screen.getByTestId('text_17440321235444hcxi31f8j6')
  expect(badge).toBeInTheDocument()
})

// ✅ Good - Constant exported from component
export const DEFAULT_BADGE_TEST_ID = 'default-badge'

export const PaymentMethodDetailsCell = ({ item }: Props): JSX.Element => {
  return (
    <Chip data-test={DEFAULT_BADGE_TEST_ID} label="Default" />
  )
}

// ✅ Good - Constant imported and used in test
import {
  DEFAULT_BADGE_TEST_ID,
  PaymentMethodDetailsCell,
} from '../PaymentMethodDetailsCell'

it('displays default badge', () => {
  render(<PaymentMethodDetailsCell item={paymentMethod} />)
  const badge = screen.getByTestId(DEFAULT_BADGE_TEST_ID)
  expect(badge).toBeInTheDocument()
})
```

### Why

**Problems with Hardcoded Strings**

- Prone to typos
- Difficult to refactor
- No type safety

**Problems with Translation Keys**

- Might change during refactoring
- Create unnecessary coupling with the i18n system
- Can cause test failures when labels change even if the logic stays the same
- Note: Translation keys can be used when strictly required, for example in legacy code, but constants are preferred

**Benefits of Using Constants**

- Type safety
- Easier refactoring
- Consistency
- Clear and meaningful semantics

**Important Note**

The project is configured to use `data-test` as the test ID attribute, defined in `src/test-utils.tsx`. Always use `data-test` instead of `data-testid`.