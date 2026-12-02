---
name: "Sialkot Grooming Atelier — Design System"
description: "Minimalist luxury editorial design system for a premium men's barbershop in Sialkot, Pakistan."
---

## Overview

A sophisticated, editorial design system inspired by modern European barbershop branding and minimalist luxury print. The aesthetic pairs deep charcoal, warm off-white paper tones, and muted bronze accents with generous whitespace, sharp architectural lines, and strong typographic contrast between **Cormorant Garamond** and **DM Sans**.

### Do's and Don'ts
- **Do** use generous whitespace, clean 12-column editorial grids, and crisp 1px hairline borders (`outline-variant`).
- **Do** pair `Cormorant Garamond` display and headline typography with `DM Sans` body and interface labels.
- **Don't** use gradients, glowing effects, neon accents, or glassmorphism (`backdrop-blur`).
- **Don't** use overly rounded UI components; keep radii sharp and architectural (`2px`–`4px`).
- **Don't** fabricate real business information, reviews, awards, or unverified claims.

## Colors

The palette is anchored in deep charcoal (`#171717`) and warm off-white (`#F7F6F2`), punctuated sparingly by muted bronze (`#A68A64`) for key editorial highlights and primary conversion actions.

- **Primary (`#171717`):** Deep charcoal for primary surfaces, dark editorial bands, and high-contrast buttons.
- **Secondary (`#F7F6F2`):** Warm off-white paper ground for generous editorial breathing room.
- **Accent (`#A68A64`):** Muted bronze for subtle dividers, active indicators, and WhatsApp booking highlights.
- **Text (`#222222`) & Secondary Text (`#777777`):** Near-black primary ink and muted grey secondary ink.

```yaml
colors:
  primary: "#171717"
  on-primary: "#F7F6F2"
  secondary: "#F7F6F2"
  on-secondary: "#222222"
  accent: "#A68A64"
  accent-text: "#725A38"
  on-accent: "#171717"
  surface: "#F7F6F2"
  on-surface: "#222222"
  surface-container-low: "#F2F1ED"
  surface-container: "#EAE8E3"
  surface-container-high: "#E3E2DF"
  on-surface-variant: "#5E5F5C"
  muted-grey: "#777777"
  outline: "#777774"
  outline-variant: "#D6D4CE"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  success: "#2D5A3C"
  on-success: "#FFFFFF"
```

## Typography

A dual-font editorial hierarchy: **Cormorant Garamond** brings classic European serif authority to display headlines and section titles, while **DM Sans** delivers crisp, modern legibility for service descriptions, pricing tables, forms, and navigation.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 64px
    fontWeight: 500
    lineHeight: 70px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.5px
  display-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 48px
    fontWeight: 500
    lineHeight: 54px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  title-lg:
    fontFamily: "DM Sans"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "DM Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.8px
  label-sm:
    fontFamily: "DM Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 1.2px
```

## Layout & Spacing

Desktop uses a centered 12-column editorial grid (`max-width: 1280px`) with generous outer margins (`48px` on desktop, `20px` on mobile) and wide vertical section rhythm (`80px`–`112px`). All spacing adheres to a strict `4px` / `8px` base unit.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is expressed through tonal surface shifts (`surface` `#F7F6F2` to `surface-container-low` `#F2F1ED` and deep charcoal `#171717` contrast bands) and crisp `1px` hairline dividers (`outline-variant`), rather than drop shadows or blur effects.

## Shapes

Minimal, architectural geometry with sharp corners (`0px` to `4px`). Cards, inputs, and buttons avoid pill shapes or heavy rounding so the layout feels tailored and editorial.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 4px
  lg: 6px
  full: 9999px
```

## Motion & Micro-interaction

Motion is restrained, deliberate, and respects `prefers-reduced-motion`. Interactive hover transitions settle within `200ms`, and subtle image zoom or scroll-reveal transitions use smooth deceleration curves without bouncy or looping effects.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  image-zoom:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.25, 0.46, 0.45, 0.94)
```

## Voice & Content Strategy

- **Tone of voice:** Calm, precise, understated, and welcoming—never salesy or exaggerated.
- **Capitalisation:** Editorial uppercase for hero display statements and small tracking-wide eyebrows; sentence case for descriptions and body copy.
- **Honesty:** Use clearly marked placeholders (`[Price Placeholder]`, `[Address Placeholder]`, `[Phone Placeholder]`) for all unprovided business details. Never fabricate experience years, awards, or reviews.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
