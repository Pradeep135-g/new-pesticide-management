---
name: "AgriSafe — Field-Grade Compliance System"
description: "Clean, high-contrast light-mode design system for AgriSafe, an Indian agricultural pesticide compliance and spray management web platform."
---

## Overview

AgriSafe is a pesticide management and regulatory compliance web platform built for farmers, licensed spray applicators, and agricultural advisors across India. The interface prioritizes clarity, scannability, and unmistakable safety signaling under bright outdoor or office lighting.

The visual direction is **Corporate / Modern** with high-contrast field utility: an off-white canvas (`#F7F8F4`) reduces glare, crisp white cards (`#FFFFFF`) with 12px corners and soft elevation organize dense operational data, and every safety status pairs color with an icon and explicit text label.

## Colors

The palette anchors on deep agricultural green for primary actions and trust, leaf green for secondary accents and active indicators, amber for pre-harvest or weather warnings, and crimson red for blocked or restricted applications.

- **Primary (`#1B5E20`):** Deep green for primary CTAs, active navigation highlights, and brand authority.
- **Secondary (`#4CAF50`):** Leaf green for positive accents, progress indicators, and secondary highlights.
- **Semantic Statuses:** Always paired with an icon and text label—**OK** (`#1B5E20` / `#E8F5E9` with check icon), **Warning** (`#F9A825` / `#FFF8E1` with warning triangle), and **Blocked** (`#C62828` / `#FFEBEE` with stop/block icon).
- **Surfaces:** Off-white page background (`#F7F8F4`) with pure white (`#FFFFFF`) elevated cards and subtle neutral borders (`#DCE5D6`).

```yaml
colors:
  primary: "#1B5E20"
  on-primary: "#FFFFFF"
  primary-container: "#E8F5E9"
  on-primary-container: "#0C5216"
  secondary: "#4CAF50"
  on-secondary: "#002203"
  secondary-container: "#C8FFC0"
  on-secondary-container: "#003909"
  success: "#1B5E20"
  on-success: "#FFFFFF"
  success-container: "#E8F5E9"
  on-success-container: "#0C5216"
  warning: "#F9A825"
  on-warning: "#191D17"
  warning-container: "#FFF8E1"
  on-warning-container: "#4A2C00"
  error: "#C62828"
  on-error: "#FFFFFF"
  error-container: "#FFEBEE"
  on-error-container: "#690005"
  background: "#F7F8F4"
  on-background: "#191D17"
  surface: "#FFFFFF"
  on-surface: "#191D17"
  surface-variant: "#EFF2E9"
  on-surface-variant: "#444841"
  outline: "#747871"
  outline-variant: "#DCE5D6"
```

## Typography

**Inter** serves as the sole UI typeface across headlines, tables, and body copy for clean legibility in dense data tables and high-contrast status badges. **Source Code Pro** is reserved for CIBRC registration codes, batch numbers, and tabular reference IDs. Numeric metrics, dosages, dates, and PHI countdowns use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.1px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Designed for a **1440px desktop viewport** using a centered max-width container (`max-w-[1376px]`, 32px horizontal page padding) and a **12-column CSS Grid** with 24px (`gutter-lg`) gaps between cards and 16px (`gutter-md`) internal spacing. On narrower viewports (`<1024px`), multi-column grids collapse cleanly to single or two-column stacks and wide data tables scroll horizontally within their card container.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 32px
```

## Elevation & Depth

Cards sit on the `#F7F8F4` canvas using pure white (`#FFFFFF`) surfaces, a subtle 1px hairline border (`#DCE5D6`), and a soft ambient shadow (`0 1px 3px rgba(25, 29, 23, 0.06), 0 4px 12px rgba(25, 29, 23, 0.04)`). Interactive table rows and dropdown menus use tonal hover states (`#EFF2E9`) rather than heavy drop shadows. Sticky top navigation uses a crisp bottom border (`#DCE5D6`) over solid `#FFFFFF`.

## Shapes

Cards and primary containers use a consistent **12px** (`rounded-md`) corner radius. Buttons, inputs, and table action controls use **8px** (`rounded`), while status pills and user avatars use **full** (`9999px`) pill radii.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and functional, reinforcing immediate feedback on hover and focus without decorative animation. Interactive controls transition color and shadow within `150ms`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, factual, and safety-first—never alarmist or casual. Write short, scannable labels (e.g., "PHI Window Active: 6 days left" instead of vague alerts).
- **Capitalisation:** Sentence case for headings, table headers, and body copy; concise title case for top navigation links and status labels (`OK`, `Warning`, `Blocked`).
- **Terminology:** Use Indian agricultural and regulatory terms consistently: **Plot / Block**, **CIBRC Reg. No.**, **PHI (Pre-Harvest Interval)**, **REI (Re-Entry Interval)**, **Dose (ml/L or g/ha)**, **Kharif / Rabi**.
- **Button and action labels:** Action-oriented verb phrases (`Plan New Spray`, `Log Application`, `Review Blocked Spray`).
- **Numbers, dates, and units:** Use Indian metric units (`ha`, `acre`, `ml/L`, `g/ha`, `L`) and `DD MMM YYYY` dates (e.g., `10 Dec 2026`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
