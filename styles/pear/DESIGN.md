---
version: alpha
name: Pear (inspired)
description: "Approximate design tokens read from the public CSS of pear.no. For learning the feel; not affiliated with Pear."
colors:
  primary: "#fffaea"
  background: "#0b0a09"
  surface: "#ffffff"
  text-2: "#2e2109"
typography:
  headline-display:
    fontFamily: Flecha S
    fontSize: "78px"
    fontWeight: 400
    lineHeight: 0.9
  headline-lg:
    fontFamily: Flecha S
    fontSize: "27px"
    fontWeight: 400
    lineHeight: 1
  headline-md:
    fontFamily: Flecha S
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1
  body-lg:
    fontFamily: GT Standard L
    fontSize: "23px"
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: GT Standard L
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.3
  body-sm:
    fontFamily: GT Standard L
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: GT Standard L
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 0.9
  label-mono:
    fontFamily: GT Standard Mono
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1.2
rounded:
  sm: "4px"
  md: "5px"
  lg: "20px"
  xl: "22px"
  full: "9999px"
spacing:
  2xs: "1px"
  xs: "4px"
  sm: "5px"
  md: "8px"
  lg: "11px"
  xl: "14px"
  2xl: "31px"
  3xl: "113px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.primary}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.lg}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.background}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  text-2:
    textColor: "{colors.text-2}"
---

# Pear

> Style notes based on the public site of **Pear** (https://pear.no/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Pear.

## Overview

Pear is the site of an Oslo growth studio that builds software and SEO and takes a share of the new revenue. Its look is “letterpress”, with neoclassical paintings, misaligned halftone typography and a scroll-controlled film. The tone is warm and experimental.

Saturated blue skies, textured gold fruit, ivory marble, woven curtains and classical figures in cream robes with rust-red sashes. Use detailed painted imagery, print grain and coarse halftone clouds.

**Idea worth exploring:** A neoclassical painting that dissolves into pixel dust on scroll, under misaligned halftone type. A classic painting turning into pixels as you scroll shows old craft meeting software without a sentence. Scroll tells the story, so the message is felt, not read.

## Colors

- **primary (#fffaea):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#0b0a09):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.
- **text-2 (#2e2109):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Flecha S (weights seen: 400). Used for large headings.
- **Body:** GT Standard L (weights seen: 400). Used for running text and interface labels.
- **Mono:** GT Standard Mono (weights seen: 400, 500). Used for small metadata.

Sizes seen on the site (px): 9, 10, 12, 16, 23, 24, 27, 78. Line heights: 0.9, 1.1, 1.2, 1.3. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 1, 4, 5, 8, 11, 14, 31, 113. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 4px, 5px, 20px, 22px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 200, 320, 420, 500. Easing: ease, cubic-bezier(0.22, 1, 0.36, 1), linear. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `heading`: text colors.primary, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.full.
- `card`: background colors.surface, text colors.background, corners rounded.md.
- `text-2`: text colors.text-2.

## Do's and Don'ts

- Particle effects tied to scroll use the graphics chip.
- Cap the particle count, test on a laptop on battery, and keep a still painting as a fallback.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/pear?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
