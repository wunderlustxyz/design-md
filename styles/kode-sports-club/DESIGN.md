---
version: alpha
name: Kode Sports Club (inspired)
description: "Approximate design tokens read from the public CSS of kodeclubs.com. For learning the feel; not affiliated with Kode Sports Club."
colors:
  primary: "#1c228c"
  secondary: "#f50359"
  background: "#ffffff"
typography:
  headline-display:
    fontFamily: Antique Olive Compact
    fontSize: "165px"
    fontWeight: 400
    lineHeight: 1.2
  headline-lg:
    fontFamily: Antique Olive Compact
    fontSize: "41px"
    fontWeight: 400
    lineHeight: 1.3
  body-lg:
    fontFamily: Antique Olive
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Antique Olive
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Antique Olive
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Antique Olive
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.2
rounded:
  md: "15px"
  full: "9999px"
spacing:
  xs: "20px"
  sm: "25px"
  md: "30px"
  lg: "50px"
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
    padding: "{spacing.xs}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
---

# Kode Sports Club

> Style notes based on the public site of **Kode Sports Club** (https://www.kodeclubs.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Kode Sports Club.

## Overview

After the ENTER button, a purple character with a cap and a chain welcomes you next to a fountain, among palm trees and club banners. Four speech cards explain the tour and offer to customize your avatar before you walk by clicking the direction you want. The tone is playful.

**Idea worth exploring:** Turn a space tour into a game, with an avatar, mini-games and achievements, not a photo gallery. Walking a 3D park as an avatar lets people feel the size of a place that does not exist yet, and mini-games and achievements give them reasons to keep exploring.

## Colors

- **primary (#1c228c):** Main accent. Use it for the key action and small highlights.
- **secondary (#f50359):** Second accent, for tags, badges and supporting highlights.
- **background (#ffffff):** Main page background.

## Typography

- **Display:** Antique Olive Compact (weights seen: 400). Used for large headings.
- **Body:** Antique Olive (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 13, 15, 17, 18, 41, 165. Line heights: 1.2, 1.5, 1.6. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 20, 25, 30, 50. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 15px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 250, 500, 750. Easing: cubic-bezier(0.55, 0, 0.1, 1), ease, cubic-bezier(0.19, 1, 0.22, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `heading`: text colors.primary, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, corners rounded.full.

## Do's and Don'ts

- Keep the tour short.
- Put the most important place in the first minute and let players skip mini-games, or the game hides the space it should show.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/kode-sports-club?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
