---
version: alpha
name: Son Daven (inspired)
description: "Approximate design tokens read from the public CSS of sondaven.com. For learning the feel; not affiliated with Son Daven."
colors:
  primary: "#2c2824"
  background: "#a89474"
  surface-alt: "#ffffff"
typography:
  headline-display:
    fontFamily: KTF Metro Roman
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.1em
  headline-lg:
    fontFamily: KTF Metro Roman
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.1
  headline-md:
    fontFamily: KTF Metro Roman
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.1
  body-md:
    fontFamily: KTF Metro Blueline
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.7
  body-sm:
    fontFamily: KTF Metro Blueline
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: KTF Metro Blueline
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: "2px"
  md: "20px"
  full: "9999px"
spacing:
  2xs: "2px"
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "24px"
  2xl: "32px"
  3xl: "72px"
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
    textColor: "{colors.surface-alt}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
---

# Son Daven

> Style notes based on the public site of **Son Daven** (https://sondaven.com/en), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Son Daven.

## Overview

The opening shows a sheep drawn in thin stripes walking above the name in giant pixel letters. In the prologue, trees and rocks made with the same stripe effect frame an all-caps quote that appears line by line. The tone is warm.

An earthy editorial identity pairs sand #a89474 with charcoal #2c2824, off-white photo overlays, fine rules, tiny wide uppercase labels and large high-contrast serif capitals.

**Idea worth exploring:** Turn photos into one-color vertical stripes to give the site a woven-fabric texture. One treatment on every image ties photos, type and prologue into a single texture. Images from different sources start to look like one set.

## Colors

- **primary (#2c2824):** Main accent. Use it for the key action and small highlights.
- **background (#a89474):** Main page background.
- **surface-alt (#ffffff):** Alternate surface for cards, bands or panels.

## Typography

- **Display:** KTF Metro Roman (weights seen: 400). Used for large headings.
- **Body:** KTF Metro Blueline (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 10, 12, 16, 24, 40, 56. Line heights: 1, 1.5, 1.6, 1.7. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 2, 4, 8, 12, 16, 24, 32, 72. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 2px, 20px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 600, 1200. Easing: ease, cubic-bezier(0.25, 1, 0.5, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `heading`: text colors.primary, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface-alt, type typography.label-md, corners rounded.full.
- `card-alt`: background colors.surface-alt, text colors.primary, corners rounded.md.

## Do's and Don'ts

- A strong filter hides detail.
- Keep the original, unfiltered photo where people judge the real thing, like the product itself.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/son-daven?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
