---
name: stareezy-components
description: Complete knowledge of all 31+ Stareezy UI components — props, type signatures, usage patterns, composition examples, and server/client rendering requirements.
---

# Stareezy UI — Component Library

## Import Paths

```ts
// Client components (default)
import { Box, Text, Button } from "@stareezy-ui/components";

// Server components (RSC-safe, no hooks)
import { Box, Text } from "@stareezy-ui/components/server";
```

## BoxLayoutProps

All components accept `BoxLayoutProps` — a unified set of layout, spacing, and styling props.

```tsx
<Box
  // Layout
  display="flex" // never use display: 'flex' inline
  flexDirection="row"
  flexWrap="wrap"
  alignItems="center"
  justifyContent="space-between"
  gap={16}
  flex={1}
  // Spacing
  p={16} // padding all sides
  px={24} // padding x-axis
  py={12} // padding y-axis
  pt={8}
  pb={8}
  pl={8}
  pr={8}
  m={16}
  mx="auto"
  my={8}
  // Size
  width={200}
  height={48}
  minWidth={100}
  maxWidth={640}
  minHeight={48}
  maxHeight="100vh"
  // Position
  position="relative"
  top={0}
  bottom={0}
  left={0}
  right={0}
  // Visual
  bg={t.backgrounds.primary}
  rounded={12} // border radius
  overflow="hidden"
  // Responsive — $ prefix for breakpoint props
  $sm={{ flexDirection: "column" }}
  $md={{ px: 32 }}
  $lg={{ maxWidth: 1200 }}
/>
```

**Important:** Use `display: 'flex'` — never `flex: 1` as a shorthand for display on web.

## Core Components

### Box

The base layout primitive. Renders as `div` on web, `View` on React Native.

```tsx
<Box
  bg={t.backgrounds.primary}
  p={24}
  rounded={12}
  flexDirection="row"
  gap={16}
>
  {children}
</Box>
```

### Text

Renders text with design system typography.

```tsx
<Text
  type="H1" // H1 H2 H3 H4 | M-heading-bold M-heading | M-body | M-caption
  color={t.text.primary}
  numberOfLines={2} // React Native truncation
>
  Hello world
</Text>
```

Text types: `H1`, `H2`, `H3`, `H4`, `M-heading-bold`, `M-heading`, `M-body`, `M-caption`

### Button

```tsx
<Button
  type="Primary" // Primary | Secondary | Outline | Ghost | Danger
  text="Click me"
  size="MD" // SM | MD | LG
  onPress={() => {}}
  fullWidth
  loading
  disabled
  leftIcon={<Icon />}
  rightIcon={<Icon />}
/>
```

### Input

```tsx
<Input
  label="Email"
  placeholder="you@example.com"
  value={value}
  onChangeText={setValue}
  size="MD" // SM | MD | LG
  error="Required"
  hint="We'll never share your email"
  secureTextEntry // password field
  leftIcon={<Icon />}
  disabled
/>
```

### Card

```tsx
<Card
  variant="filled" // filled | border | ghost | elevated
  onPress={() => {}}
  p={24}
  rounded={16}
>
  {children}
</Card>
```

### Checkbox

```tsx
<Checkbox
  label="Remember me"
  checked={checked}
  onChange={setChecked}
  disabled
/>
```

### Badge

```tsx
<Badge
  label="New"
  variant="primary" // primary | success | warning | danger | neutral
  size="SM" // SM | MD
/>
```

### Divider

```tsx
<Divider
  orientation="horizontal" // horizontal | vertical
  color={t.border.default}
  thickness={1}
/>
```

### Spinner

```tsx
<Spinner
  size="MD" // SM | MD | LG
  color={t.interactive.primary}
/>
```

### Avatar

```tsx
<Avatar src="https://..." fallback="JD" size={48} rounded="full" />
```

### Modal

```tsx
<Modal
  visible={open}
  onClose={() => setOpen(false)}
  title="Confirm"
  size="MD" // SM | MD | LG | fullscreen
>
  <Text type="M-body" color={t.text.secondary}>
    Modal content
  </Text>
  <Box flexDirection="row" gap={8} justifyContent="flex-end" pt={16}>
    <Button type="Ghost" text="Cancel" onPress={() => setOpen(false)} />
    <Button type="Primary" text="Confirm" onPress={handleConfirm} />
  </Box>
</Modal>
```

### Drawer

```tsx
<Drawer
  open={open}
  onClose={() => setOpen(false)}
  side="left" // left | right | top | bottom
  size={320}
>
  {children}
</Drawer>
```

### Tooltip

```tsx
<Tooltip content="This is a tooltip" placement="top">
  <Button text="Hover me" type="Ghost" />
</Tooltip>
```

### Accordion

```tsx
<Accordion>
  <AccordionItem title="Section 1">
    <Text type="M-body" color={t.text.secondary}>
      Content
    </Text>
  </AccordionItem>
  <AccordionItem title="Section 2">
    <Text type="M-body" color={t.text.secondary}>
      Content
    </Text>
  </AccordionItem>
</Accordion>
```

### Table

```tsx
<Table
  columns={[
    { key: "name", label: "Name", width: 200 },
    { key: "role", label: "Role" },
    { key: "status", label: "Status", align: "center" },
  ]}
  data={rows}
  onRowPress={(row) => {}}
/>
```

### Pagination

```tsx
<Pagination page={1} totalPages={10} onPageChange={setPage} size="MD" />
```

### Tag

```tsx
<Tag
  label="Design"
  variant="primary" // primary | neutral | success | warning | danger
  onRemove={() => {}}
/>
```

### Breadcrumb

```tsx
<Breadcrumb
  items={[
    { label: "Home", href: "/" },
    { label: "Docs", href: "/docs" },
    { label: "Components" },
  ]}
/>
```

### Select

```tsx
<Select
  label="Country"
  options={[
    { value: "us", label: "United States" },
    { value: "uk", label: "United Kingdom" },
  ]}
  value={value}
  onChange={setValue}
  placeholder="Select a country"
/>
```

### Switch

```tsx
<Switch checked={enabled} onChange={setEnabled} label="Enable notifications" />
```

### Progress

```tsx
<Progress
  value={65} // 0–100
  variant="linear" // linear | circular
  size="MD"
  color={t.interactive.primary}
/>
```

## Composition Example

```tsx
import { Box, Text, Button, Badge, Card } from "@stareezy-ui/components";
import { t } from "@stareezy-ui/tokens";

export function UserCard({ user }: { user: User }) {
  return (
    <Card variant="border" p={24} rounded={16}>
      <Box flexDirection="row" alignItems="center" gap={12} mb={16}>
        <Avatar src={user.avatar} fallback={user.initials} size={48} />
        <Box flex={1}>
          <Text type="M-heading-bold" color={t.text.primary}>
            {user.name}
          </Text>
          <Text type="M-caption" color={t.text.secondary}>
            {user.role}
          </Text>
        </Box>
        <Badge label={user.status} variant="success" />
      </Box>
      <Button type="Primary" text="View Profile" size="MD" fullWidth />
    </Card>
  );
}
```

## Server Component Rules

- Components in `@stareezy-ui/components/server` have no `useState`, `useEffect`, or event handlers
- Use server entry for static layouts, page shells, and RSC pages
- Use the default client entry for interactive components (Modal, Drawer, Accordion, etc.)
- The `sx` prop works in both server and client entries
