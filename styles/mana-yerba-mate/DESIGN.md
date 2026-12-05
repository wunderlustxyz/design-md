---
version: alpha
name: Mana Yerba Mate (inspired)
description: "Approximate design tokens read from the public CSS of en.manayerbamate.com. For learning the feel; not affiliated with Mana Yerba Mate."
colors:
  primary: "#2b3d73"
  secondary: "#195e1c"
  background: "#acd084"
  surface: "#000000"
  surface-alt: "#ffffff"
  text: "#0e0e0e"
typography:
  headline-display:
    fontFamily: Neue Montreal 2020
    fontSize: "57px"
    fontWeight: 700
    lineHeight: 1
  headline-lg:
    fontFamily: Neue Montreal 2020
    fontSize: "25px"
    fontWeight: 700
    lineHeight: 1.1
  body-lg:
    fontFamily: Neue Montreal 2020
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.2
  body-md:
    fontFamily: Neue Montreal 2020
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: Neue Montreal 2020
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: "40px"
  md: "50px"
  full: "9999px"
spacing:
  xs: "8px"
  sm: "10px"
  md: "20px"
  lg: "30px"
  xl: "32px"
  2xl: "39px"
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
    padding: "{spacing.sm}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

# Mana Yerba Mate

> Style notes based on the public site of **Mana Yerba Mate** (https://en.manayerbamate.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Mana Yerba Mate.

## Overview

The Melon & Mint can floats in the middle of a flat green background, and side arrows switch the flavor. Below are the flavors, the products and a button to switch between English and French. The tone is bold and playful.

**Idea worth exploring:** Show the product as a 3D model and paint the whole background in the chosen item's color. One flat color fills the screen for each flavor, so the can and the background change together and two arrows feel like picking a new product, not like paging.

## Colors

- **primary (#2b3d73):** Main accent. Use it for the key action and small highlights.
- **secondary (#195e1c):** Second accent, for tags, badges and supporting highlights.
- **background (#acd084):** Main page background.
- **surface (#000000):** Alternate surface for cards, bands or panels.
- **surface-alt (#ffffff):** Alternate surface for cards, bands or panels.
- **text (#0e0e0e):** Main text color.

## Typography

- **Display:** Neue Montreal 2020 (weights seen: 400, 700). Used for large headings.
- **Body:** Neue Montreal 2020 (weights seen: 400, 700). Used for running text and interface labels.

Sizes seen on the site (px): 15, 20, 25, 57. Line heights: 1, 1.2, 2.5, 2.8. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 8, 10, 20, 30, 32, 39. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 40px, 50px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 100, 300, 800. Easing: ease. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface-alt, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.surface-alt, corners rounded.full.
- `card`: background colors.surface, text colors.surface-alt, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.surface, corners rounded.md.

## Do's and Don'ts

- Every flavor needs its own background art and its own can model.
- Count the cost of adding one before you start, and keep one template for all flavors.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/mana-yerba-mate?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
