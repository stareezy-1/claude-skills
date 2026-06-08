# Stareezy UI — Skills for Claude

Curated instruction files that teach Claude AI assistants how to build UIs with Stareezy UI.
Install one or all four skills to give Claude deep knowledge of the design token system,
component library, theming, and best practices.

## Skills

| File                       | Covers                                                                        |
| -------------------------- | ----------------------------------------------------------------------------- |
| `skills/tokens.md`         | Token system, `t.*` accessor, color palette, spacing, typography, breakpoints |
| `skills/components.md`     | All 31+ components — props, types, composition, RSC requirements              |
| `skills/themes.md`         | 5 built-in themes, custom theme creation, `createUi`, runtime switching       |
| `skills/best-practices.md` | `sx` prop, responsive design, compiler, accessibility, performance            |

## Installation

### Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "projectSettings": {
    "skills": [
      { "name": "stareezy-tokens", "file": "./skills/tokens.md" },
      { "name": "stareezy-components", "file": "./skills/components.md" },
      { "name": "stareezy-themes", "file": "./skills/themes.md" },
      {
        "name": "stareezy-best-practices",
        "file": "./skills/best-practices.md"
      }
    ]
  }
}
```

### Claude Code

Add to your project's `.claude/settings.json`:

```json
{
  "skills": [
    "skills/tokens.md",
    "skills/components.md",
    "skills/themes.md",
    "skills/best-practices.md"
  ]
}
```

## Usage

Once installed, ask Claude things like:

- _"Create a card component using Stareezy UI tokens"_
- _"Show me all Button variants with their props"_
- _"Build a responsive dashboard using sx props"_
- _"Create a custom theme extending quasar with my brand colors"_

Include your `stareezy.config.ts` in the conversation for best results — Claude will reference your actual token overrides.

## Creating Custom Skills

Skill files are plain Markdown with a frontmatter header:

```md
---
name: my-project-skill
description: Conventions for my Stareezy UI project
---

# My Project Skill

## Naming

- Components use PascalCase
- Token imports from `@stareezy-ui/tokens`

## Custom Tokens

Brand primary: `#a855f7`
```

Reference custom skills in your Claude config alongside the official Stareezy skills. Custom skills take precedence on overlapping topics.

## License

MIT
