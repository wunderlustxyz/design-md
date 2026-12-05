---
version: alpha
name: Slosh Seltzer (inspired)
description: "Approximate design tokens read from the public CSS of sloshseltzer.com. For learning the feel; not affiliated with Slosh Seltzer."
colors:
  primary: "#ff0837"
  secondary: "#00a165"
  background: "#ffc1ff"
typography:
  headline-display:
    fontFamily: steelfish-eb
    fontSize: "207px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: steelfish-eb
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.1
  headline-md:
    fontFamily: steelfish-eb
    fontSize: "38px"
    fontWeight: 400
    lineHeight: 1.1
  body-md:
    fontFamily: FKGrotesk
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1
  body-sm:
    fontFamily: FKGrotesk
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1
  label-md:
    fontFamily: FKGrotesk
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1
rounded:
  md: "45px"
spacing:
  xs: "20px"
  sm: "27px"
  md: "33px"
  lg: "50px"
  xl: "54px"
  2xl: "92px"
components:
  page:
    backgroundColor: "{colors.background}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs}"
---

# Slosh Seltzer

> Style notes based on the public site of **Slosh Seltzer** (https://sloshseltzer.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Slosh Seltzer.

## Overview

The pink entrance says "This is the big kids table" in tall red letters; then a green 3D can turns over a sticker-filled background and you press Enter or click the tab to open it. As you scroll, "Good times flowing" rises in giant wavy type. The tone is playful and bold.

**Idea worth exploring:** Make the visitor open the can, by clicking its tab, to unlock the rest of the site. Opening the can is a small gesture that matches the product. The visitor earns the site with one click, and the page opens like the drink.

## Colors

- **primary (#ff0837):** Main accent. Use it for the key action and small highlights.
- **secondary (#00a165):** Second accent, for tags, badges and supporting highlights.
- **background (#ffc1ff):** Main page background.

## Typography

- **Display:** steelfish-eb (weights seen: 400). Used for large headings.
- **Body:** FKGrotesk (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 11, 12, 16, 24, 38, 40, 207. Line heights: 1. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 20, 27, 33, 50, 54, 92. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 45px.

## Motion

Durations seen (ms): 100, 450, 500, 600. Easing: cubic-bezier(0.215, 0.61, 0.355, 1), ease. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, type typography.body-md.
- `button-primary`: background colors.primary, type typography.label-md, corners rounded.md.
- `chip-secondary`: background colors.secondary, corners rounded.md.

## Do's and Don'ts

- If opening is the only way in, a visitor who misses the tab is stuck.
- Make the hint obvious and accept a key press as well as a click.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/slosh-seltzer?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
