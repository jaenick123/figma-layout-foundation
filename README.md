# Figma Layout Foundation

A [Claude Code](https://claude.ai/code) skill that establishes consistent, production-grade layout structures for digital products — **before** a full design system exists.

## What It Does

Provides the spatial backbone for every screen, section, and component in web apps, mobile apps, dashboards, and responsive websites. Extracted from analysis of 9 Figma design libraries containing hundreds of real UI compositions across Desktop, Tablet, and Mobile breakpoints.

## What's Included

| System | Values |
|--------|--------|
| **Breakpoints** | 1440px / 768px / 375px |
| **Section Padding** | 80px / 40px / 16px |
| **Content Gaps** | 64 / 32 / 16 / 8 (scaled per breakpoint) |
| **Typography Scale** | Header L through Body XS with per-breakpoint sizing |
| **Layout Direction** | Row on desktop, column on tablet/mobile |
| **Interactive Sizing** | Button heights, input fields, touch targets |
| **Color Token Slots** | 9 semantic slots (structural, not aesthetic) |
| **Section Patterns** | Hero, Centered, Grid, Form compositions |
| **Figma API Rules** | Auto-layout axis sizing, text wrapping, card grids |

## Installation

### As a Claude Code Skill (slash command)

Copy the skill file into your project:

```bash
mkdir -p .claude/commands
curl -o .claude/commands/layout-foundation.md \
  https://raw.githubusercontent.com/jaenick123/figma-layout-foundation/main/layout-foundation.md
```

Then use it with `/layout-foundation` in Claude Code.

### Auto-reference for all UI work

Add this to your project's `CLAUDE.md`:

```markdown
## Layout Foundation (Auto-Reference)

When working on any digital product UI (web apps, mobile apps, dashboards, SaaS, responsive websites), ALWAYS reference the layout foundation skill before writing any layout code:

@layout-foundation

This skill must NOT be used for print design, posters, or graphic design work — only for screen-based digital products (mobile, web, tablet).
```

## Scope

**Use for:** Web apps, mobile apps, responsive websites, dashboards, SaaS products

**Do NOT use for:** Print design, posters, graphic design, or non-screen media

## Source

Patterns extracted from comprehensive analysis of:
- Builder Pt1-Pt4 (UI block kits with 50+ block variations each)
- Library 1-4 (Component libraries with popup, 404, and section patterns)
- MynaUI Icons (Icon system)

Each library provides Desktop (1440px), Tablet (768px), and Mobile (375px) variants for every block.

## License

MIT
