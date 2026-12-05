---
version: alpha
name: Shopify Winter 2026 (inspired)
description: "Approximate design tokens read from the public CSS of shopify.com. For learning the feel; not affiliated with Shopify Winter 2026."
colors:
  primary: "#f7f7ee"
  background: "#f4f4f4"
  surface: "#ffffff"
  surface-alt: "#c9c9c9"
  surface-4: "#ececec"
  text-2: "#000000"
typography:
  headline-display:
    fontFamily: NeueMontreal
    fontSize: "194px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: -0.1em
  headline-lg:
    fontFamily: NeueMontreal
    fontSize: "44px"
    fontWeight: 700
    lineHeight: 1.1
  headline-md:
    fontFamily: NeueMontreal
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1.1
  body-lg:
    fontFamily: Inter
    fontSize: "18px"
    fontWeight: 200
    lineHeight: 1.7
  body-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 200
    lineHeight: 1.7
  body-sm:
    fontFamily: Inter
    fontSize: "10px"
    fontWeight: 200
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: "10px"
    fontWeight: 200
    lineHeight: 1
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "30px"
  full: "9999px"
spacing:
  2xs: "2px"
  xs: "4px"
  sm: "5px"
  md: "8px"
  lg: "12px"
  xl: "14px"
  2xl: "16px"
  3xl: "20px"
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
    padding: "{spacing.lg}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
---

# Shopify Winter 2026

> Style notes based on the public site of **Shopify Winter 2026** (https://www.shopify.com/editions/winter2026), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Shopify Winter 2026.

## Overview

Page for Shopify's Winter '26 Edition, the semiannual product showcase, with more than 150 updates across AI, checkout, retail, marketing and developer tools. The tone is playful.

Look: Renaissance painting meets bright contemporary objects. Draped figures, cloudy blue skies, cypress trees and carved architecture sit behind vivid pink props and crisp interface mockups. Pale grey-green reading surfaces alternate with dark, full-bleed artwork.

**Idea worth exploring:** A Renaissance painting remixed with a pink skateboard and bag, over an index of 150+ updates. An old painting with a modern twist makes a long list of updates feel like an event, and the index beside it gives the reader a map.

## Colors

- **primary (#f7f7ee):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#f4f4f4):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.
- **surface-alt (#c9c9c9):** Alternate surface for cards, bands or panels.
- **surface-4 (#ececec):** Alternate surface for cards, bands or panels.
- **text-2 (#000000):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** NeueMontreal (weights seen: 700). Used for large headings.
- **Body:** Inter (weights seen: 200, 700). Used for running text and interface labels.

Sizes seen on the site (px): 10, 11, 14, 18, 32, 44, 194. Line heights: 1, 1.2, 1.5, 1.7. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 2, 4, 5, 8, 12, 14, 16, 20. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.25) 0px 10px 50px 0px, rgba(255, 255, 255, 0.25) 0px 0px 0px 1px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 4px, 6px, 8px, 30px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 150, 300, 400, 3000. Easing: ease, cubic-bezier(0.34, 0.22, 0.47, 0.84), cubic-bezier(0.4, 0, 0.2, 1), cubic-bezier(0.84, 0, 0.16, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-2, type typography.body-md.
- `heading`: text colors.text-2, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text-2, type typography.label-md, corners rounded.full.
- `card`: background colors.surface, text colors.text-2, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text-2, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.text-2, corners rounded.md.

## Do's and Don'ts

- Check the licence of every artwork you remix, and credit the source.
- A famous look is not the same as free to reuse.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/shopify-winter-2026?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
