---
version: alpha
name: MindMarket (inspired)
description: "Approximate design tokens read from the public CSS of mindmarket.com. For learning the feel; not affiliated with MindMarket."
colors:
  primary: "#8ed462"
  secondary: "#ff705d"
  background: "#f5f1e4"
  surface: "#ffffff"
  text: "#2c2e2a"
  text-2: "#000000"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "140px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.1em
  headline-lg:
    fontFamily: Inter
    fontSize: "40px"
    fontWeight: 500
    lineHeight: 1.1
  headline-md:
    fontFamily: Inter
    fontSize: "30px"
    fontWeight: 500
    lineHeight: 1.1
  body-lg:
    fontFamily: Inter
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.5
  body-md:
    fontFamily: Inter
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1
rounded:
  sm: "10px"
  md: "50px"
  full: "9999px"
spacing:
  2xs: "4px"
  xs: "9px"
  sm: "11px"
  md: "17px"
  lg: "20px"
  xl: "26px"
  2xl: "51px"
  3xl: "113px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-2}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.text-2}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text-2}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  text-:
    textColor: "{colors.text}"
---

# MindMarket

> Style notes based on the public site of **MindMarket** (https://mindmarket.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with MindMarket.

## Overview

The headline "Real human insights" sits on a green background with animated blobs and clouds, and as you scroll, large figures of people (a player kicking a ball, a researcher in a lab coat) enter over organic shapes. Sections use short lines like "No more chaos" and "Speak their language". The tone is playful and warm.

Use a bright grass green, warm cream #f5f1e4, charcoal text, vivid yellow, coral, blue and lilac. Large rounded fields frame expressive flat vector people, clouds and small decorative marks.

**Idea worth exploring:** Replace stock photos with giant flat-shape illustrated people. Flat illustrated people carry a friendly tone that stock photos do not, and one drawing style makes a research firm feel human and consistent.

## Colors

- **primary (#8ed462):** Main accent. Use it for the key action and small highlights.
- **secondary (#ff705d):** Second accent, for tags, badges and supporting highlights.
- **background (#f5f1e4):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.
- **text (#2c2e2a):** Main text color.
- **text-2 (#000000):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Inter (weights seen: 500). Used for large headings.
- **Body:** Inter (weights seen: 500). Used for running text and interface labels.

Sizes seen on the site (px): 17, 18, 20, 30, 40, 140. Line heights: 1, 1.2, 1.3, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 9, 11, 17, 20, 26, 51, 113. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 10px, 50px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 200, 400, 600, 800. Easing: ease, cubic-bezier(0.17, 0.67, 0.3, 1.33), cubic-bezier(0.5, 0, 0, 1), cubic-bezier(0.455, 0.03, 0.515, 0.955). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-2, type typography.body-md.
- `heading`: text colors.text-2, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text-2, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.text-2, corners rounded.full.
- `card`: background colors.surface, text colors.text-2, corners rounded.md.
- `text-`: text colors.text.

## Do's and Don'ts

- Illustration needs a system.
- Keep a small set of shapes, colors and poses in one file so new pages match the old ones.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/mindmarket?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
