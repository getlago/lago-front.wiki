# Icons

## Overview

Icons are managed in the **design-system package** and shared across the application.

## Location

- **SVG files:** `packages/design-system/src/icons/`
- **Icon component:** `packages/design-system/src/components/Icon/Icon.tsx`
- **Integration images:** `packages/design-system/public/images/` (logos for Stripe, Adyen, etc.)

## Using Icons

Import the `Icon` component from the design system:

```typescript
import { Icon } from "lago-design-system";

const MyComponent = () => {
  return <Icon name="apps" color="error" size="small" />;
};
```

### Props

| Prop    | Type                             | Description                                             |
| ------- | -------------------------------- | ------------------------------------------------------- |
| `name`  | `IconName`                       | The icon name (matches SVG filename without extension)  |
| `color` | `string`                         | Icon color (e.g., `"primary"`, `"error"`, `"disabled"`) |
| `size`  | `"small" \| "medium" \| "large"` | Icon size                                               |

## Adding New Icons

1. **Add the SVG file** to `packages/design-system/src/icons/`

2. **Clean up the SVG** - Remove unnecessary attributes:

   - Remove `fill`, `height`, `width` attributes
   - Remove `<defs>` elements
   - Remove wrapper `<g>` tags if not needed
   - Add `fill="currentColor"` to enable dynamic coloring

3. **Rebuild the design system package:**
   ```bash
   pnpm install
   ```
   This triggers the postinstall script that rebuilds the packages.

### SVG Cleanup Example

**Before (raw export):**

```tsx
<svg width="24" height="24" viewBox="0 0 24 24" fill="none">
  <defs>
    <clipPath id="clip0">...</clipPath>
  </defs>
  <g clip-path="url(#clip0)">
    <path fill="#000000" d="M12 2L2 7l10 5 10-5-10-5z" />
  </g>
</svg>
```

**After (cleaned):**

```tsx
<svg viewBox="0 0 24 24" fill="currentColor">
  <path d="M12 2L2 7l10 5 10-5-10-5z" />
</svg>
```

## Integration Logos

For third-party integration logos (payment providers, connectors, etc.), place them in:

```
packages/design-system/public/images/
```

These are typically used as-is without the `Icon` component.
