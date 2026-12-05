---
version: alpha
name: Yogi Suria (inspired)
description: "Approximate design tokens read from the public CSS of ysuriadesign.co. For learning the feel; not affiliated with Yogi Suria."
colors:
  primary: "#0000ee"
  secondary: "#ff3a26"
  tertiary: "#3ddc84"
  background: "#f2eee7"
  surface: "#15131a"
  surface-alt: "#ffffff"
  text: "#0b0b0d"
typography:
  headline-display:
    fontFamily: Geist
    fontSize: "86px"
    fontWeight: 500
    lineHeight: 1
  headline-lg:
    fontFamily: Geist
    fontSize: "48px"
    fontWeight: 500
    lineHeight: 1.1
  body-md:
    fontFamily: Geist
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.1
  body-sm:
    fontFamily: Geist
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.1
  label-md:
    fontFamily: Geist
    fontSize: "10px"
    fontWeight: 500
    lineHeight: 1
rounded:
  md: "8px"
  full: "9999px"
spacing:
  2xs: "6px"
  xs: "8px"
  sm: "9px"
  md: "10px"
  lg: "11px"
  xl: "12px"
  2xl: "14px"
  3xl: "26px"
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
    rounded: "{rounded.full}"
    padding: "{spacing.xl}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.text}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
---

# Yogi Suria

> Style notes based on the public site of **Yogi Suria** (https://ysuriadesign.co/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Yogi Suria.

## Overview

Portfolio of Yogi Suria, a design engineer, motion designer and marketer, presented as a chaptered site with a WebGL 3D scene: a torn-paper intro, a red cross of light, floating rocks and a 3D human figure. There is also a basic version of the portfolio. The tone is bold and experimental.

Black #000, warm white #f2eee7, muted labels and red-orange #ff3a26. Thin rules, sparse controls and large light sans headings overlay smoky rocks, embers and luminous paths.

**Idea worth exploring:** A red cross of light and floating rocks behind big sans lines like 'One person. One thread.' A torn-paper intro, a red cross of light and short big lines set the mood before the work. Each line lands on its own, so each chapter feels like a beat.

## Colors

- **primary (#0000ee):** Main accent. Use it for the key action and small highlights.
- **secondary (#ff3a26):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#3ddc84):** Third accent, used sparingly.
- **background (#f2eee7):** Main page background.
- **surface (#15131a):** Alternate surface for cards, bands or panels.
- **surface-alt (#ffffff):** Alternate surface for cards, bands or panels.
- **text (#0b0b0d):** Main text color.

## Typography

- **Display:** Geist (weights seen: 300, 400, 450, 500). Used for large headings.
- **Body:** Geist (weights seen: 300, 400, 450, 500). Used for running text and interface labels.

Sizes seen on the site (px): 10, 12, 13, 14, 48, 86. Line heights: 1, 1.1. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 6, 8, 9, 10, 11, 12, 14, 26. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `color(srgb 0.94902 0.933333 0.905882 / 0.08) 0px 0px 0px 1px inset`
- `rgba(255, 255, 255, 0.18) 0px 0px 0px 1px`
- `rgb(61, 220, 132) 0px 0px 10px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 8px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 250, 300, 400, 600. Easing: ease, cubic-bezier(0.2, 0.7, 0.1, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface-alt, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.text, corners rounded.full.
- `chip-tertiary`: background colors.tertiary, text colors.text, corners rounded.full.
- `card`: background colors.surface, text colors.surface-alt, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text, corners rounded.md.

## Do's and Don'ts

- Build a light version too, like the basic version of this portfolio, and send slow connections and old devices there without waiting for a request.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/ysuriadesign?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
