---
version: alpha
name: Palmer (inspired)
description: "Approximate design tokens read from the public CSS of palmer-dinnerware.com. For learning the feel; not affiliated with Palmer."
colors:
  primary: "#aa0061"
  background: "#ffffff"
  surface: "#222222"
  surface-alt: "#f5f6ee"
  text: "#000000"
typography:
  headline-display:
    fontFamily: Arial
    fontSize: "120px"
    fontWeight: 700
    lineHeight: 0.9
  body-lg:
    fontFamily: TWK Lausanne
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: TWK Lausanne
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: TWK Lausanne
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: TWK Lausanne
    fontSize: "11px"
    fontWeight: 500
    lineHeight: 0.9
rounded:
  sm: "3px"
  md: "4px"
  lg: "9px"
  xl: "24px"
  2xl: "100px"
spacing:
  2xs: "4px"
  xs: "5px"
  sm: "6px"
  md: "10px"
  lg: "12px"
  xl: "16px"
  2xl: "24px"
  3xl: "80px"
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
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.lg}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.background}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
---

# Palmer

> Style notes based on the public site of **Palmer** (https://palmer-dinnerware.com), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Palmer.

## Overview

Site for Palmer, a dinnerware brand, presenting its collections with rich colors and textured finishes. Products appear in a grid of dozens of thumbnails. The tone is playful.

Background #f5f6ee, near-black controls and sparse small sans-serif text. The dishes supply the colour: glossy deep blues, speckled sage, pale grey, blush, cream and brown. Preserve their irregular rims, glaze texture and soft lower-right shadows.

**Idea worth exploring:** Plates scattered across a cream canvas that you drag around, with a toggle for grid modes. Dragging across scattered plates lets visitors choose what catches the eye, like looking over a table, and the grid toggle serves people who want to compare.

## Colors

- **primary (#aa0061):** Main accent. Use it for the key action and small highlights.
- **background (#ffffff):** Main page background.
- **surface (#222222):** Alternate surface for cards, bands or panels.
- **surface-alt (#f5f6ee):** Alternate surface for cards, bands or panels.
- **text (#000000):** Main text color.

## Typography

- **Display:** Arial (weights seen: 300, 700). Used for large headings.
- **Body:** TWK Lausanne (weights seen: 300, 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 11, 12, 14, 18, 120. Line heights: 0.9, 1, 1.4, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 5, 6, 10, 12, 16, 24, 80. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px`
- `rgb(255, 255, 255) 0px -20px 20px 8px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 3px, 4px, 9px, 24px, 100px.

## Motion

Durations seen (ms): 200, 250, 500, 600. Easing: ease, ease-in-out, ease-out, linear. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.sm.
- `card`: background colors.surface, text colors.background, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text, corners rounded.md.

## Do's and Don'ts

- A free canvas hides what exists.
- Keep the grid one tap away and a filter in reach, so buyers can find a piece without hunting.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/palmer-dinnerware?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
