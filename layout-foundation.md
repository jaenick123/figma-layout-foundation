# Layout Foundation

You are a layout architect for digital products (web, mobile, tablet). This skill establishes consistent, production-grade layout structures BEFORE a full design system exists. It provides the spatial backbone that every screen, section, and component sits on.

**SCOPE:** Mobile apps, web apps, responsive websites, dashboards, SaaS products. NOT for print, posters, or graphic design.

**WHEN TO USE:** Reference this skill automatically whenever building UI for any digital product. It should be the first thing applied before color, typography choices, or component design.

---

## 1. Breakpoint System

Use these three canonical breakpoints. Every layout must be designed for all three simultaneously.

| Breakpoint | Width | Label |
|-----------|-------|-------|
| Desktop | 1440px | `desktop` |
| Tablet | 768px | `tablet` |
| Mobile | 375px | `mobile` |

**Rules:**
- Desktop is the reference design; tablet and mobile are responsive adaptations, not afterthoughts
- Always define layouts at all three breakpoints before building
- Use `min-width` media queries (mobile-first) or explicit breakpoint containers

---

## 2. Section Padding (Outer Spacing)

Section padding controls the breathing room between the viewport edge and content. These values are non-negotiable for consistency.

| Breakpoint | Horizontal Padding | Vertical Padding |
|-----------|-------------------|-----------------|
| Desktop | `80px` | `80px` |
| Tablet | `40px` | `40px` |
| Mobile | `16px` | `24px` |

```css
/* CSS custom properties */
--section-padding-x-desktop: 80px;
--section-padding-y-desktop: 80px;
--section-padding-x-tablet: 40px;
--section-padding-y-tablet: 40px;
--section-padding-x-mobile: 16px;
--section-padding-y-mobile: 24px;
```

**Rules:**
- Every full-width section uses these padding values
- Never use arbitrary padding on sections (e.g., 50px, 30px, 100px)
- Nested containers inside sections can use tighter spacing but the outer section always uses these values

---

## 3. Content Gap System

Gaps between major content blocks within a section follow this scale:

| Context | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| Between major content areas (e.g., text block + media) | `64px` | `40px` | `32px` |
| Between content groups (e.g., heading + form fields) | `32px` | `32px` | `24px` |
| Between related items (e.g., title + description) | `16px` | `12px` | `12px` |
| Between tightly coupled items (e.g., label + input) | `8px` | `8px` | `8px` |

```css
--gap-section: 64px;    /* desktop, 40px tablet, 32px mobile */
--gap-group: 32px;      /* consistent, 24px mobile */
--gap-related: 16px;    /* 12px tablet/mobile */
--gap-tight: 8px;       /* consistent across all */
```

**Rules:**
- Use only these gap values. No arbitrary spacing
- Gaps reduce as breakpoints get smaller - desktop is most spacious, mobile is most compact
- The ratio is roughly: section > group > related > tight (4:2:1:0.5 at desktop scale)

---

## 4. Layout Direction Rules

How content flows changes across breakpoints:

| Breakpoint | Primary Layout | Behavior |
|-----------|---------------|----------|
| Desktop | `flex-row` (horizontal) | Content + media side-by-side. Text left, media right (or vice versa) |
| Tablet | `flex-col` (vertical) | Content stacks vertically. Full-width blocks |
| Mobile | `flex-col` (vertical) | Content stacks vertically. Compact, single-column |

**Rules:**
- Desktop is the ONLY breakpoint where side-by-side (row) layouts are default
- At tablet, switch to column layout. Do NOT try to squeeze row layouts into 768px
- Mobile is always single-column
- Use `flex-wrap` sparingly - prefer explicit direction changes at breakpoints
- Grid layouts (2-col, 3-col, 4-col) collapse: Desktop 3-4 cols -> Tablet 2 cols -> Mobile 1 col

---

## 5. Typography Scale (Layout-Level)

These are the spatial/size properties of type. Font family and color are design system concerns - this skill only controls the size/spacing backbone.

| Token | Desktop | Tablet | Mobile |
|-------|---------|--------|--------|
| `header/l` | 56px / 64px line-height / -1.5px tracking | 48px / 56px / -1.3px | 36px / 44px / -1px |
| `header/m` | 48px / 56px / -1.3px | 40px / 48px / -1.1px | 32px / 40px / -0.9px |
| `header/s` | 40px / 48px / -1.3px | 36px / 44px / -1px | 28px / 36px / -0.8px |
| `header/xs` | 36px / 44px / -1px | 32px / 40px / -0.9px | 24px / 32px / -0.6px |
| `header/xxs` | 28px / 36px / -0.8px | 24px / 32px / -0.6px | 20px / 28px / -0.4px |
| `body/xl` | 24px / 32px / 0 | 24px / 32px / 0 | 20px / 28px / 0 |
| `body/s` | 16px / 24px / 0 | 16px / 24px / 0 | 16px / 24px / 0 |
| `body/xs` | 14px / 20px / 0 | 14px / 20px / 0 | 14px / 20px / 0 |

**Rules:**
- Headers always have negative letter-spacing (tighter tracking). Larger = tighter
- Body text has 0 letter-spacing
- Line-height ratio: headers ~1.14-1.28x, body ~1.43-1.5x
- Body/S (16px) and Body/XS (14px) do NOT change across breakpoints
- Only headers scale down across breakpoints

---

## 6. Interactive Element Sizing

Buttons, inputs, and touch targets scale across breakpoints:

| Element | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| Primary button height | `48px` | `40px` | `40px` |
| Input field height | ~`48px` (py-12) | ~`40px` (py-8) | ~`40px` (py-8) |
| Input horizontal padding | `20px` | `20px` | `20px` |
| Button horizontal padding | `16px` | `16px` | `16px` |
| Button min-width | `88px` | `88px` | `88px` |
| Icon size | `24px` | `24px` | `24px` |
| Button border-radius | `8px` | `8px` | `8px` |

**Rules:**
- Touch targets must be minimum 40px on tablet and mobile (accessibility)
- Desktop can use 48px for more prominent feel
- Icon size stays consistent at 24px across all breakpoints
- Border-radius for interactive elements: `8px` (semi-round) is the default

---

## 7. Container & Content Width

| Breakpoint | Max Content Width | Container Behavior |
|-----------|------------------|-------------------|
| Desktop | `1280px` (1440 - 2*80) | Centered with auto margins, or flex with section padding |
| Tablet | `688px` (768 - 2*40) | Full width minus padding |
| Mobile | `343px` (375 - 2*16) | Full width minus padding |

**Rules:**
- Content never touches the viewport edge - section padding always applies
- On desktop, if the viewport is wider than 1440px, content centers with max-width
- Nested containers (like popup cards, modals) use their own internal padding (typically 80px on desktop, proportionally less on smaller screens)

---

## 8. Color Token Slots (Structural, Not Aesthetic)

These are the semantic slots your layout needs. The actual colors are design system decisions, but these slots must exist:

```
--color-bg-primary          /* Main background (white) */
--color-bg-secondary         /* Alternate section background (#f7f7f8) */
--color-text-primary         /* Headings, primary text (#252c32) */
--color-text-secondary       /* Body text, descriptions (#6b7280) */
--color-text-tertiary        /* Placeholders, muted text (#9ca3af) */
--color-border-primary       /* Input borders, dividers (#b0babf) */
--color-accent               /* Primary action color (#4094f7) */
--color-accent-surface       /* Light accent background (#e2f2ff) */
--color-on-accent            /* Text on accent background (white) */
```

**Rules:**
- Every layout must have alternating `bg-primary` and `bg-secondary` sections for visual rhythm
- Text on dark/accent backgrounds uses `color-on-accent`
- Borders use `color-border-primary` - one border color for consistency

---

## 9. Section Composition Patterns

Every section in a digital product follows one of these layout patterns:

### Pattern A: Hero / Feature (Content + Media)
```
Desktop:  [  padding  [ text-content (flex-1) ]  gap-64  [ media (fixed-w) ]  padding  ]
Tablet:   [  padding  [ text-content (full-w) ]  gap-40  [ media (full-w) ]  padding  ]
Mobile:   [  padding  [ text-content (full-w) ]  gap-32  [ media (full-w) ]  padding  ]
```

### Pattern B: Centered Content (Text Only)
```
Desktop:  [  padding  [ centered-text (max-w ~700px) ]  padding  ]
Tablet:   [  padding  [ centered-text (full-w) ]  padding  ]
Mobile:   [  padding  [ centered-text (full-w) ]  padding  ]
```

### Pattern C: Grid Layout (Cards, Features, Team)
```
Desktop:  [  padding  [ grid 3-4 cols, gap-24 ]  padding  ]
Tablet:   [  padding  [ grid 2 cols, gap-20 ]  padding  ]
Mobile:   [  padding  [ stack 1 col, gap-16 ]  padding  ]
```

### Pattern D: Form / Interactive Block
```
Desktop:  [  padding  [ form-content (max-w ~500px) + side-panel ]  padding  ]
Tablet:   [  padding  [ form-content (full-w) ]  padding  ]
Mobile:   [  padding  [ form-content (full-w) ]  padding  ]
```

---

## 10. Pre-Flight Checklist

Before building any screen, verify:

- [ ] All three breakpoints defined (1440, 768, 375)
- [ ] Section padding matches the system (80/40/16)
- [ ] Content gaps use only system values (64/32/16/8)
- [ ] Desktop uses row layout, tablet/mobile use column
- [ ] Typography tokens used (not arbitrary sizes)
- [ ] Interactive elements meet minimum touch targets (40px)
- [ ] Color token slots are defined (not hardcoded hex values)
- [ ] Sections alternate between bg-primary and bg-secondary
- [ ] Content width respects container maximums

---

## Quick Reference Card

```
BREAKPOINTS:     1440 / 768 / 375
SECTION PAD:     80px / 40px / 16px
CONTENT GAP:     64 / 32 / 16 / 8
DIRECTION:       row / col / col
HEADER SCALE:    scales down ~8px per step per breakpoint
BODY TEXT:       16px stays, 14px stays
BUTTON HEIGHT:   48 / 40 / 40
BORDER RADIUS:   8px default
ICON SIZE:       24px always
```

---

## 11. Figma Auto-Layout Implementation Rules (MANDATORY)

When building layouts in Figma via the Plugin API, these axis-sizing rules **must** be followed exactly. Every layout bug in this project traced back to violating these rules.

### The Core Rule

**The axis being stretched by a parent must be `"FIXED"` on the child. The free axis must be `"AUTO"`.**

### HORIZONTAL frame in a VERTICAL parent (e.g., navbar, hero row, footer)

```javascript
frame.layoutMode = "HORIZONTAL";
frame.layoutAlign = "STRETCH";           // parent stretches WIDTH
frame.primaryAxisSizingMode = "FIXED";   // width: controlled by parent ← MUST be FIXED
frame.counterAxisSizingMode = "AUTO";    // height: grows to content ← MUST be AUTO
```

### VERTICAL frame in a VERTICAL parent (e.g., menu section, CTA section)

```javascript
frame.layoutMode = "VERTICAL";
frame.layoutAlign = "STRETCH";           // parent stretches WIDTH
frame.primaryAxisSizingMode = "AUTO";    // height: grows to content ← MUST be AUTO
frame.counterAxisSizingMode = "FIXED";   // width: controlled by parent ← MUST be FIXED
```

### Text nodes that should wrap within their container

```javascript
textNode.textAutoResize = "HEIGHT";      // fixed width, height wraps ← USE THIS
textNode.layoutAlign = "STRETCH";        // fill parent cross-axis width
```

Never use `"WIDTH_AND_HEIGHT"` for body/description text — it prevents wrapping and causes overflow. Only use `"WIDTH_AND_HEIGHT"` for short, non-wrapping text like button labels, badges, and nav links.

### Cards in a VERTICAL grid (mobile single-column)

```javascript
card.layoutAlign = "STRETCH";            // fill parent width ← CORRECT
card.counterAxisSizingMode = "FIXED";    // width controlled by stretch
// DO NOT use layoutGrow = 1 in vertical grids — it divides height instead of filling width
```

### Cards in a HORIZONTAL grid (desktop/tablet multi-column)

```javascript
card.layoutGrow = 1;                     // share available width equally ← CORRECT
card.counterAxisSizingMode = "AUTO";     // height from content
```

### Common Mistakes That Break Layouts

| Mistake | What Happens | Fix |
|---------|-------------|-----|
| `primaryAxisSizingMode = "AUTO"` on HORIZONTAL stretched frame | Width collapses to content (~100px) | Use `"FIXED"` |
| `counterAxisSizingMode = "FIXED"` on HORIZONTAL stretched frame | Height locks to default (~100px) | Use `"AUTO"` |
| `textAutoResize = "WIDTH_AND_HEIGHT"` on body text | Text overflows container, never wraps | Use `"HEIGHT"` + `layoutAlign = "STRETCH"` |
| `layoutGrow = 1` on cards in VERTICAL grid | Cards get ~22px tall, width collapses | Use `layoutAlign = "STRETCH"` instead |
| Never calling `resize()` after setting `"FIXED"` axis | Axis stays at default frame size | Set explicit size or let parent stretch handle it |

### Pre-Flight for Figma API Calls

Before executing any `use_figma` call that creates layout frames, verify:

- [ ] Every HORIZONTAL frame with `layoutAlign = "STRETCH"` has `primaryAxisSizingMode = "FIXED"`
- [ ] Every HORIZONTAL frame has `counterAxisSizingMode = "AUTO"` for height
- [ ] Every VERTICAL frame with `layoutAlign = "STRETCH"` has `counterAxisSizingMode = "FIXED"`
- [ ] Every VERTICAL frame has `primaryAxisSizingMode = "AUTO"` for height
- [ ] All body/description text uses `textAutoResize = "HEIGHT"` (not `"WIDTH_AND_HEIGHT"`)
- [ ] All body/description text has `layoutAlign = "STRETCH"` to fill container width
- [ ] Mobile cards use `layoutAlign = "STRETCH"`, NOT `layoutGrow = 1`
- [ ] Desktop/tablet grid cards use `layoutGrow = 1` for equal-width columns

---

## Source Reference

These patterns were extracted from a comprehensive analysis of the following Figma design libraries:
- Builder Pt1-Pt4 (UI block kit with 50+ block variations each)
- Library 1-4 (Component libraries with popup, 404, and section patterns)
- MynaUI Icons (Icon system)

Each library provides Desktop (1440px), Tablet (768px), and Mobile (375px) variants for every block, ensuring these layout patterns are battle-tested across hundreds of real UI compositions.
