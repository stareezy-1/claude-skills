---
name: stareezy-themes
description: Understanding of all 5 built-in themes (aurora, dark, light, steins-gate, quasar), how to create custom themes, theme inheritance, and dynamic theme switching.
---

# Stareezy UI — Theme Master

## Built-in Themes

| Theme         | Style             | Brand Color             | Background           |
| ------------- | ----------------- | ----------------------- | -------------------- |
| `quasar`      | Deep space plasma | `#ff6a1a` orange        | `#020205` void black |
| `aurora`      | Deep space aurora | `#00ff88` green         | `#050505` deep black |
| `steins-gate` | Midnight navy     | `#4a9eff` electric blue | `#080c18` navy       |
| `dark`        | GitHub-style dark | `#024CCE` blue          | `#0d1117`            |
| `light`       | Clean light       | `#024CCE` blue          | `#fafbff`            |

## ThemeProvider

Wrap your app to activate a theme:

```tsx
import { ThemeProvider } from "@stareezy-ui/tokens";

export default function App() {
  return <ThemeProvider theme="quasar">{children}</ThemeProvider>;
}
```

## createUi

Configure the theme system with `createUi`. Call this once at the app root.

```ts
import { createUi, themes } from "@stareezy-ui/tokens";

const ui = createUi({
  // Pick which themes to bundle
  themes: {
    quasar: themes.quasar,
    aurora: themes.aurora,
    dark: themes.dark,
  },

  // Default theme
  defaultTheme: "quasar",

  // Custom breakpoints (optional)
  breakpoints: {
    sm: 640,
    md: 768,
    lg: 1024,
    xl: 1280,
  },

  // Prop shorthands (optional)
  shorthands: {
    p: ["paddingTop", "paddingBottom", "paddingLeft", "paddingRight"],
    px: ["paddingLeft", "paddingRight"],
    py: ["paddingTop", "paddingBottom"],
    m: ["marginTop", "marginBottom", "marginLeft", "marginRight"],
    rounded: "borderRadius",
    bg: "backgroundColor",
  },
});
```

## Custom Theme

Create a custom theme by extending an existing one:

```ts
import { themes, defineTheme } from "@stareezy-ui/tokens";

const myTheme = defineTheme({
  // Extend quasar
  ...themes.quasar,

  // Override brand colors
  backgrounds: {
    ...themes.quasar.backgrounds,
    primary: "#1a0a2e", // deep purple background
  },
  text: {
    ...themes.quasar.text,
    importantBrand: "#a855f7", // purple accent
  },
  interactive: {
    ...themes.quasar.interactive,
    primary: "#a855f7",
    primaryHover: "#9333ea",
  },
});

// Register it
const ui = createUi({
  themes: {
    quasar: themes.quasar,
    my: myTheme,
  },
});
```

Then use it:

```tsx
<ThemeProvider theme="my">{children}</ThemeProvider>
```

## Runtime Theme Switching

```tsx
import { useTheme } from "@stareezy-ui/tokens";

function ThemeSwitcher() {
  const { theme, setTheme } = useTheme();

  return (
    <Box flexDirection="row" gap={8}>
      {["quasar", "aurora", "dark", "light"].map((t) => (
        <Button
          key={t}
          type={theme === t ? "Primary" : "Ghost"}
          text={t}
          size="SM"
          onPress={() => setTheme(t)}
        />
      ))}
    </Box>
  );
}
```

## useUiConfig

Access your `createUi` config from anywhere:

```ts
import { useUiConfig } from "@stareezy-ui/tokens";

function MyComponent() {
  const { theme, breakpoints, shorthands } = useUiConfig();
  // theme = current active theme object
  // breakpoints = { sm: 640, md: 768, ... }
}
```

## stareezy.config.ts

Project-level config file. Referenced by the compiler and Kiro:

```ts
import { createUi, themes } from "@stareezy-ui/tokens";

export default createUi({
  themes: {
    quasar: themes.quasar,
    aurora: themes.aurora,
  },
  defaultTheme: "quasar",
  breakpoints: { sm: 640, md: 768, lg: 1024, xl: 1280 },
  shorthands: {
    p: ["paddingTop", "paddingBottom", "paddingLeft", "paddingRight"],
    px: ["paddingLeft", "paddingRight"],
    py: ["paddingTop", "paddingBottom"],
    rounded: "borderRadius",
    bg: "backgroundColor",
  },
});
```

## Theme-Reactive Colors

All `t.*` tokens automatically reflect the active theme. When the theme changes, every component using `t.*` updates:

```tsx
// This box renders correctly in all 5 themes
<Box bg={t.backgrounds.primary}>
  <Text color={t.text.primary}>Always correct</Text>
  <Text color={t.text.importantBrand}>Brand accent</Text>
</Box>

// This is WRONG — hardcoded Quasar color
<Box style={{ background: '#020205' }}>  // ❌ breaks in light theme
  <Text style={{ color: '#ff6a1a' }}>   // ❌ breaks in aurora theme
```
