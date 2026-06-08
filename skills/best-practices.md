---
name: stareezy-best-practices
description: Responsive design with the sx prop, server component patterns, performance optimization with the compiler, accessibility guidelines, and architectural conventions.
---

# Stareezy UI — Best Practices

## Responsive Design with sx

Use the `sx` prop for responsive styles. It accepts an object with breakpoint keys.

```tsx
<Box
  sx={{
    padding: 16,
    "@sm": { padding: 24 },
    "@md": { padding: 32, maxWidth: 900 },
    "@lg": { padding: 48 },
  }}
>
  <Text
    sx={{
      fontSize: 24,
      "@md": { fontSize: 32 },
      "@lg": { fontSize: 48 },
    }}
    type="H1"
    color={t.text.primary}
  >
    Responsive heading
  </Text>
</Box>
```

### Breakpoint prop shorthand

```tsx
// $ prefix — equivalent to sx breakpoints
<Box p={16} $sm={{ p: 24 }} $md={{ p: 32, maxWidth: 900 }} $lg={{ p: 48 }} />
```

Both syntaxes produce identical output. Prefer `$breakpoint` props for simple overrides,
`sx` for complex multi-property responsive blocks.

## Server Components

Import from the `/server` entry to use components in React Server Components:

```tsx
// app/page.tsx (RSC)
import { Box, Text } from "@stareezy-ui/components/server";
import { t } from "@stareezy-ui/tokens";

export default function Page() {
  return (
    <Box bg={t.backgrounds.primary} p={32}>
      <Text type="H1" color={t.text.primary}>
        Server-rendered with zero hydration cost
      </Text>
    </Box>
  );
}
```

**Rules for server components:**

- No `useState`, `useEffect`, or event handlers
- No `useTheme`, `useUiConfig`, or any hooks
- Props are serialized — no function props like `onPress`
- Use for page shells, layouts, and static content

## Compiler (Build-Time Optimization)

Add the Stareezy compiler to extract token props at build time:

### Vite

```ts
// vite.config.ts
import { stareezyPlugin } from "@stareezy-ui/vite-plugin";

export default defineConfig({
  plugins: [react(), stareezyPlugin()],
});
```

### Next.js

```ts
// next.config.ts
import { withStareezy } from "@stareezy-ui/next-plugin";

export default withStareezy({
  // next.js config
});
```

### Metro (Expo)

```ts
// metro.config.js
const { withStareezy } = require("@stareezy-ui/metro-plugin");
module.exports = withStareezy(config);
```

The compiler transforms this at build time:

```tsx
// Input
<Box bg={t.backgrounds.primary} p={16} rounded={12} />

// Output — zero runtime cost
<div className="szr-bg-primary szr-p-4 szr-rounded-md" />
```

## Component File Convention

Each component is a folder with three files:

```
ComponentName/
├── ComponentName.tsx       # Logic only — no inline styles
├── ComponentName.style.ts  # All styles using token values
├── ComponentName.types.ts  # Enums and TypeScript types
└── index.ts                # Re-export
```

```ts
// ComponentName.style.ts
import { colors, spacing, radius } from "@stareezy-ui/tokens";

// CORRECT — use token values
export const containerStyle = {
  backgroundColor: colors.celurenBlue[500].value,
  padding: spacing[4].value,
  borderRadius: radius.md.value,
};

// WRONG — never hardcode
export const badStyle = {
  backgroundColor: "#024CCE", // ❌
  padding: 16, // ❌ (ambiguous)
  borderRadius: 10, // ❌
};
```

## Accessibility

```tsx
// Buttons always need accessible labels
<Button
  type="Primary"
  text="Submit"
  accessibilityLabel="Submit the form"
  accessibilityRole="button"
/>

// Icons without visible text need aria-label
<Pressable aria-label="Close dialog">
  <Icon name="x" />
</Pressable>

// Images need alt text
<Image
  src="/hero.png"
  alt="Team working on a design system"
/>

// Color contrast — always use t.* tokens, never hardcode
// The token system guarantees WCAG AA contrast ratios per theme
<Text color={t.text.primary}>High contrast ✓</Text>
<Text color={t.text.secondary}>Medium contrast ✓</Text>
```

## Performance

```tsx
// Memoize expensive component trees
import { memo } from 'react'

export const HeavyList = memo(function HeavyList({ items }: Props) {
  return (
    <Box>
      {items.map((item) => <ListItem key={item.id} item={item} />)}
    </Box>
  )
})

// Use the compiler — eliminates all runtime style computation
// See Compiler section above

// Avoid anonymous inline functions in render
// WRONG
<Button onPress={() => doThing(id)} />  // ❌ new function every render

// CORRECT
const handlePress = useCallback(() => doThing(id), [id])
<Button onPress={handlePress} />        // ✓
```

## Error Patterns to Avoid

```tsx
// ❌ Never hardcode Quasar-specific colors
<Box style={{ background: '#020205' }} />
<Text style={{ color: '#ff6a1a' }} />

// ✓ Always use t.* or CSS vars
<Box bg={t.backgrounds.primary} />
<Text color={t.text.importantBrand} />

// ❌ Never use flex: 1 shorthand on web layout
<Box style={{ flex: 1 }} />

// ✓ Use display: 'flex' explicitly on web
<Box display="flex" flexDirection="column" />

// ❌ Never import client components in RSC without 'use client'
import { Modal } from '@stareezy-ui/components'  // ❌ in RSC file

// ✓ Either use the /server entry or add 'use client' to the file
import { Modal } from '@stareezy-ui/components'  // ✓ in 'use client' file
```

## Data Flow Pattern

```
Route/Page
  → Screen hook (useXxxScreen)
    → React Query hook (useXxx from lib/hooks)
      → apiClient (Axios)
        → API
```

Keep data-fetching logic in hooks, not in components. Components only receive data as props or read from hooks.
