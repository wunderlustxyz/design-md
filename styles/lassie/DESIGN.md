---
version: alpha
name: Lassie (inspired)
description: "Approximate design tokens read from the public CSS of lassie.ai. For learning the feel; not affiliated with Lassie."
colors:
  primary: "#ff740a"
  background: "#f9f8f5"
  surface: "#ffffff"
  surface-alt: "#120c08"
  text: "#666666"
typography:
  headline-display:
    fontFamily: abcMarist
    fontSize: "87px"
    fontWeight: 350
    lineHeight: 1
  headline-lg:
    fontFamily: abcMarist
    fontSize: "58px"
    fontWeight: 350
    lineHeight: 1.1
  headline-md:
    fontFamily: abcMarist
    fontSize: "25px"
    fontWeight: 350
    lineHeight: 1.1
  body-lg:
    fontFamily: dmSans
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.4
  body-md:
    fontFamily: dmSans
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: dmSans
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: dmSans
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: "12px"
  md: "16px"
  lg: "64px"
spacing:
  xs: "3px"
  sm: "8px"
  md: "12px"
  lg: "14px"
  xl: "16px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.text}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface-alt}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
---

# Lassie

> Style notes based on the public site of **Lassie** (https://www.lassie.ai), made by its own team. Wunderlust read the tokens from the live CSS on 2026-12-04; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Lassie.

## Overview

The page describes tasks including electronic payment enrollment, reconciliation and posting to a practice management system, followed by FAQs.

Warm off-white #f9f8f5 canvas, black editorial serif headings, tiny sans-serif supporting copy, rounded white surfaces and generous empty space. Accent colors are orange, pale blue and muted greens.

**Idea worth exploring:** Explain the payment flow in stages, from enrollment to posting. Separating enrollment, reconciliation and posting shows where automation fits into office work.

## Colors

- **primary (#ff740a):** Main accent. Use it for the key action and small highlights.
- **background (#f9f8f5):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.
- **surface-alt (#120c08):** Alternate surface for cards, bands or panels.
- **text (#666666):** Main text color.

## Typography

- **Display:** abcMarist (weights seen: 350). Used for large headings.
- **Body:** dmSans (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 14, 15, 17, 25, 58, 87. Line heights: 1, 1.1, 1.3, 1.4. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 3, 8, 12, 14, 16. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 12px, 16px, 64px.

## Motion

Durations seen (ms): 150, 300, 500, 1000. Easing: ease, cubic-bezier(0.4, 0, 0.2, 1), cubic-bezier(0, 0, 0.2, 1), cubic-bezier(0.22, 1, 0.36, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface-alt, type typography.label-md, corners rounded.sm.
- `card`: background colors.surface, text colors.surface-alt, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.surface, corners rounded.md.

## Do's and Don'ts

- Define payment terms for readers unfamiliar with office administration.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/lassie?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
