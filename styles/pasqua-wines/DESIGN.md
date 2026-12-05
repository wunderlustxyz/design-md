---
version: alpha
name: Pasqua Wines (inspired)
description: "Approximate design tokens read from the public CSS of pasqua.it. For learning the feel; not affiliated with Pasqua Wines."
colors:
  primary: "#503d21"
  secondary: "#5d4220"
  tertiary: "#6e512f"
  background: "#5c621c"
  surface: "#1f1b03"
  surface-alt: "#837e6e"
  surface-4: "#6f6f49"
  surface-5: "#bbbbad"
  text: "#000000"
typography:
  headline-display:
    fontFamily: Wulkan Display
    fontSize: "105px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: Wulkan Display
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1.1
  body-lg:
    fontFamily: Acid Grotesk
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: Acid Grotesk
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: Acid Grotesk
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1
rounded:
  md: "30px"
spacing:
  xs: "7px"
  sm: "34px"
  md: "36px"
  lg: "45px"
  xl: "180px"
components:
  page:
    backgroundColor: "{colors.background}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface-5}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface-5}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.surface-5}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
  band-5:
    backgroundColor: "{colors.surface-5}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
---

# Pasqua Wines

> Style notes based on the public site of **Pasqua Wines** (https://pasqua.it/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Pasqua Wines.

## Overview

The opening shows a vineyard painting with a "Start the experience" button; then the camera moves into a 3D-rendered hall with an arch, a pile of books and a tiger. A chapter menu (Vision, Roots, Our Wines) takes you from room to room. The tone is experimental.

**Idea worth exploring:** An opening painting that turns into a 3D hall: each chapter is a room the camera walks through. Rooms as chapters turn the menu into a place, so moving from Vision to Roots to Wines feels like walking through a house and the mood sells before the product.

## Colors

- **primary (#503d21):** Main accent. Use it for the key action and small highlights.
- **secondary (#5d4220):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#6e512f):** Third accent, used sparingly.
- **background (#5c621c):** Main page background.
- **surface (#1f1b03):** Alternate surface for cards, bands or panels.
- **surface-alt (#837e6e):** Alternate surface for cards, bands or panels.
- **surface-4 (#6f6f49):** Alternate surface for cards, bands or panels.
- **surface-5 (#bbbbad):** Alternate surface for cards, bands or panels.
- **text (#000000):** Main text color.

## Typography

- **Display:** Wulkan Display (weights seen: 400). Used for large headings.
- **Body:** Acid Grotesk (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 15, 18, 64, 105. Line heights: 1, 1.3. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 7, 34, 36, 45, 180. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 30px.

## Motion

Durations seen (ms): 750. Easing: ease, cubic-bezier(0.215, 0.61, 0.355, 1). Use the shortest duration for hovers and toggles. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, type typography.body-md.
- `button-primary`: background colors.primary, text colors.surface-5, type typography.label-md, corners rounded.md.
- `chip-secondary`: background colors.secondary, text colors.surface-5, corners rounded.md.
- `chip-tertiary`: background colors.tertiary, corners rounded.md.
- `card`: background colors.surface, text colors.surface-5, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text, corners rounded.md.
- `band-4`: background colors.surface-4, corners rounded.md.
- `band-5`: background colors.surface-5, text colors.text, corners rounded.md.

## Do's and Don'ts

- Dragging between rooms hides how to move.
- Show arrows and chapter names at all times, and let keys and taps do the same job as the drag.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/pasqua-wines?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
