# Aftab Khan — Design System

> **Growth, engineered.** The design system and brand identity for Aftab Khan — SEO, AI Marketing & Growth.
> Primary `#2A084A` (dominant) · Accent `#284A08` (sparing).

A token-driven design system: colors, typography, spacing, radius, shadows, motion, and a component
library — all built on CSS custom properties with a dark theme. Everything re-themes from a single
token file.

---

## What's inside

```
aftab-khan-design-system/
├── tokens/
│   ├── tokens.css      # All design tokens as CSS variables (--ak-*) + dark theme
│   └── tokens.json     # W3C-format design tokens (Style Dictionary / Tokens Studio ready)
├── css/
│   └── components.css  # Component styles (buttons, cards, badges, inputs, alerts, tabs…)
├── styleguide/
│   ├── index.html      # Live, interactive design-system style guide (all components + tokens)
│   └── brand-book.html # Full 24-section brand identity & guidelines book
└── README.md
```

## Quick start

```html
<!-- 1 · Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;500;600;700;800&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

<!-- 2 · Tokens + components -->
<link rel="stylesheet" href="tokens/tokens.css">
<link rel="stylesheet" href="css/components.css">

<!-- 3 · Use it -->
<button class="ak-btn ak-btn--primary">Book a strategy call</button>
<span class="ak-pill ak-pill--accent">Success</span>

<!-- 4 · Flip theme -->
<html data-theme="dark">
```

## Design tokens

| Group | Prefix | Examples |
|---|---|---|
| Color | `--ak-primary`, `--ak-accent`, `--ak-violet-*`, `--ak-green-*`, `--ak-grey-*` | `--ak-primary: #2A084A` |
| Semantic | `--ak-success`, `--ak-warning`, `--ak-error`, `--ak-info` | + matching `*-bg` |
| Type | `--ak-font-*`, `--ak-text-*`, `--ak-weight-*`, `--ak-leading-*` | Sora · Inter · JetBrains Mono |
| Spacing | `--ak-space-1 … --ak-space-10` | 8-point scale (4→128px) |
| Radius | `--ak-radius-xs … --ak-radius-full` | 6→999px |
| Shadow | `--ak-shadow-sm … --ak-shadow-xl` | violet-tinted |
| Gradient | `--ak-grad-primary`, `--ak-grad-vivid`, `--ak-grad-accent` | |
| Motion | `--ak-ease`, `--ak-duration-*` | `cubic-bezier(.2,.8,.2,1)` |

`tokens.json` mirrors these in W3C format for [Tokens Studio](https://tokens.studio),
[Style Dictionary](https://amzn.github.io/style-dictionary/), or a Tailwind config.

## Components

`css/components.css` ships: `ak-btn` (primary / accent / ghost / sm / disabled),
`ak-pill` (+accent/neutral/warning/error), `ak-card` (+feature), `ak-input`,
`ak-alert` (success/error/warning/info), `ak-progress`, `ak-tabs`, `ak-accordion`,
`ak-table`, `ak-callout`. See `styleguide/index.html` for live examples and copy-paste snippets.

## Usage rules

- **60 / 25 / 10 / 5** — primary violet · neutrals · violet tints · green accent.
- **2 fonts max** per surface (Sora + Inter); JetBrains Mono for numbers only.
- **1 green accent** per graphic — the CTA or the success state.
- **8-pt spacing** for all margins, padding, gaps.
- **AA contrast** — body text ≥ 4.5:1; never set `#8BEB30` as text on white.

## License

© 2026 Aftab Khan. Brand assets for personal-brand use.
