---
version: alpha
name: Exo Ape (inspired)
description: "Approximate design tokens read from the public CSS of exoape.com. For learning the feel; not affiliated with Exo Ape."
colors:
  primary: "#3e82b0"
  secondary: "#246b9d"
  tertiary: "#a0bed3"
  background: "#0d0e13"
  surface: "#ffffff"
typography:
  headline-display:
    fontFamily: Lausanne-400
    fontSize: "250px"
    fontWeight: 400
    lineHeight: 0.7
  headline-lg:
    fontFamily: Lausanne-400
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1
  body-md:
    fontFamily: Lausanne-300
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Lausanne-300
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: Lausanne-300
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 0.7
rounded:
  full: "9999px"
spacing:
  xs: "22px"
  sm: "30px"
  md: "32px"
  lg: "89px"
  xl: "116px"
  2xl: "120px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.surface}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.surface}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.background}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.background}"
    padding: "{spacing.xs}"
---

# Exo Ape

> Style notes based on the public site of **Exo Ape** (https://www.exoape.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Exo Ape.

## Overview

The home opens on a photo of a domed church at dusk, with the words "Digital Design Experience" in huge type scrolling over the image. Further down the background turns dark for "Work in motion", where the showreel button splits its label in two around a video window. The tone is bold.

Use an airy editorial layout with large empty areas, tightly tracked light sans headings, small regular captions and rectangular edge-to-edge media. White #ffffff and ink #0d0e13 alternate as the two surfaces, with steel-blue accents #3e82b0, #246b9d and #a0bed3.

**Idea worth exploring:** A showreel button whose label splits in two, with the video playing in the gap between the words. A button label split in two with the video playing in the gap makes the showreel a small event, so the click feels like opening a window and not like a link.

## Colors

- **primary (#3e82b0):** Main accent. Use it for the key action and small highlights.
- **secondary (#246b9d):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#a0bed3):** Third accent, used sparingly.
- **background (#0d0e13):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.

## Typography

- **Display:** Lausanne-400 (weights seen: 400). Used for large headings.
- **Body:** Lausanne-300 (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 14, 16, 24, 250. Line heights: 0.7, 1, 1.3, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 22, 30, 32, 89, 116, 120. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 500. Easing: ease. Use the shortest duration for hovers and toggles. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.surface, type typography.body-md.
- `heading`: text colors.surface, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.surface, corners rounded.full.
- `chip-tertiary`: background colors.tertiary, text colors.background, corners rounded.full.
- `card`: background colors.surface, text colors.background.

## Do's and Don'ts

- Video cases cost data.
- Show a still image first, play the video on hover or tap, and do not autoplay on a slow connection.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/exo-ape?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
