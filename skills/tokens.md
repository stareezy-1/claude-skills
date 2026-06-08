---
name: stareezy-tokens
description: Complete knowledge of the Stareezy UI design token system — color palette, spacing, typography, breakpoints, shadows, motion, and the t.* runtime accessor pattern.
---

# Stareezy UI — Design Token Expert

## Overview

Stareezy UI tokens are defined in `@stareezy-ui/tokens`. Every token is a `Token<T>` object — access the raw value with `.value`.

```ts
import { colors, spacing, radius } from "@stareezy-ui/tokens";

colors.celurenBlue[500].value; // "#024CCE" (string)
spacing[4].value; // 16 (number)
radius.md.value; // 10 (number)
```

## The `t` Accessor

The `t` object provides semantic, theme-reactive aliases. Always prefer `t.*` over raw token values in component props.

```ts
import { t } from "@stareezy-ui/tokens";

// Backgrounds
t.backgrounds.primary; // main surface
t.backgrounds.primaryBlack; // dark surface
t.backgrounds.secondary; // secondary surface

// Text
t.text.primary; // main body text
t.text.secondary; // dimmed/muted text
t.text.importantBrand; // brand-colored emphasis
t.text.success; // success state
t.text.danger; // error/danger state

// Borders
t.border.default; // standard border
t.border.focus; // focus ring

// Interactive
t.interactive.primary; // primary button background
t.interactive.primaryHover; // primary button hover
```

## Color Palette

### Celuren Blue (brand)

| Token                     | Value     |
| ------------------------- | --------- |
| `colors.celurenBlue[50]`  | `#E6EDFA` |
| `colors.celurenBlue[100]` | `#B3C9F0` |
| `colors.celurenBlue[200]` | `#81A6E7` |
| `colors.celurenBlue[300]` | `#4E82DD` |
| `colors.celurenBlue[400]` | `#1B5ED3` |
| `colors.celurenBlue[500]` | `#024CCE` |
| `colors.celurenBlue[600]` | `#0146C5` |
| `colors.celurenBlue[700]` | `#023DA5` |

### Beau Blue (neutral)

`beauBlue[50]` through `beauBlue[900]` — used for backgrounds, borders, and muted text.

### Raisin Black (dark)

`raisinBlack[100]` through `raisinBlack[900]` — used for dark-mode backgrounds and deep surfaces.

### Status Colors

- Success: `colors.success[500]` — `#22C55E`
- Danger: `colors.danger[500]` — `#DC143C`
- Warning: `colors.warning[500]` — `#F59E0B`

## Spacing Scale

Based on a 4px base unit. Access via `spacing[n]` where n is the step number.

| Step          | Value |
| ------------- | ----- |
| `spacing[1]`  | 4px   |
| `spacing[2]`  | 8px   |
| `spacing[3]`  | 12px  |
| `spacing[4]`  | 16px  |
| `spacing[5]`  | 20px  |
| `spacing[6]`  | 24px  |
| `spacing[8]`  | 32px  |
| `spacing[10]` | 40px  |
| `spacing[12]` | 48px  |
| `spacing[16]` | 64px  |

## Typography

```ts
import { typography } from "@stareezy-ui/tokens";

typography.fontSizes.xs.value; // "0.75rem"
typography.fontSizes.sm.value; // "0.875rem"
typography.fontSizes.base.value; // "1rem"
typography.fontSizes.lg.value; // "1.125rem"
typography.fontSizes.xl.value; // "1.25rem"
typography.fontSizes["2xl"].value; // "1.5rem"
typography.fontSizes["3xl"].value; // "1.875rem"
typography.fontSizes["4xl"].value; // "2.25rem"

typography.fontWeights.normal.value; // 400
typography.fontWeights.medium.value; // 500
typography.fontWeights.semibold.value; // 600
typography.fontWeights.bold.value; // 700
typography.fontWeights.extrabold.value; // 800

typography.lineHeights.tight.value; // 1.25
typography.lineHeights.normal.value; // 1.5
typography.lineHeights.relaxed.value; // 1.75
```

## Radius

```ts
import { radius } from "@stareezy-ui/tokens";

radius.sm.value; // 6
radius.md.value; // 10
radius.lg.value; // 16
radius.xl.value; // 24
radius.full.value; // 9999
```

## Breakpoints

```ts
import { breakpoints } from "@stareezy-ui/tokens";

breakpoints.sm.value; // 640
breakpoints.md.value; // 768
breakpoints.lg.value; // 1024
breakpoints.xl.value; // 1280
breakpoints["2xl"].value; // 1536
```

## Shadows

```ts
import { shadows } from "@stareezy-ui/tokens";

shadows.sm.value; // "0 1px 3px rgba(0,0,0,0.12)"
shadows.md.value; // "0 4px 16px rgba(0,0,0,0.12)"
shadows.lg.value; // "0 12px 40px rgba(0,0,0,0.15)"
```

## Rules

- Always use `t.*` for component props — never hardcode hex values
- Use `.value` to extract the primitive when passing to non-Stareezy APIs
- Colors are injected at render time via ThemeProvider — do not hardcode in `.style.ts` files
- Token values respond to the active theme automatically
