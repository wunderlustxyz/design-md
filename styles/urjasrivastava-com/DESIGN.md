---
version: alpha
name: urjasrivastava.com (inspired)
description: "Approximate design tokens read from the public CSS of urjasrivastava.com. For learning the feel; not affiliated with urjasrivastava.com."
colors:
  primary: "#2b2620"
  background: "#ffffff"
  surface: "#e7e1db"
  text-2: "#7a6f60"
typography:
  headline-display:
    fontFamily: Lowres Pixel
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1
  body-lg:
    fontFamily: Arial
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Arial
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Arial
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Arial
    fontSize: "10px"
    fontWeight: 500
    lineHeight: 1
rounded:
  md: "4px"
spacing:
  2xs: "8px"
  xs: "18px"
  sm: "26px"
  md: "30px"
  lg: "54px"
  xl: "64px"
  2xl: "72px"
  3xl: "96px"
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
    rounded: "{rounded.md}"
    padding: "{spacing.2xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
  text-2:
    textColor: "{colors.text-2}"
---

# urjasrivastava.com

> Style notes based on the public site of **urjasrivastava.com** (https://urjasrivastava.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with urjasrivastava.com.

## Overview

Portfolio and studio of Urja Srivastava, a visual communication designer, with an interactive plant in the “water my plant!” section. The tone is warm and playful.

The page reads as a hand-drawn, crafty studio: loose cut-out illustrations, sketched underlines, a pixel display face for headings, nav and labels, and Arial for body text and card captions.

**Idea worth exploring:** A hand-drawn studio room as the intro, then pinned publication cards and a plant you water. A hand-drawn room as the opening shows the person's style at once, and the plant to water gives a small job to do. Visitors leave with a feel for the maker, not a skill list.

## Colors

- **primary (#2b2620):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#ffffff):** Main page background.
- **surface (#e7e1db):** Alternate surface for cards, bands or panels.
- **text-2 (#7a6f60):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Lowres Pixel (weights seen: 400). Used for large headings.
- **Body:** Arial (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 10, 16, 19, 20, 24. Line heights: 1, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 8, 18, 26, 30, 54, 64, 72, 96. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(43, 38, 32, 0.1) 0px 2px 3px 0px, rgba(43, 38, 32, 0.32) 0px 20px 18px -10px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 4px.

## Motion

Durations seen (ms): 200, 300. Easing: ease, cubic-bezier(0.4, 0, 0.2, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `heading`: text colors.primary, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.md.
- `card`: background colors.surface, text colors.primary, corners rounded.md.
- `text-2`: text colors.text-2.

## Do's and Don'ts

- Make the toy work by keyboard: a button that waters the plant, with a visible focus.
- Also offer the project list as plain text.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/urjasrivastava-com?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
