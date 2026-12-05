---
version: alpha
name: Weird Folders (inspired)
description: "Approximate design tokens read from the public CSS of weirdfolders.com. For learning the feel; not affiliated with Weird Folders."
colors:
  primary: "#9f9a93"
  background: "#181716"
  surface: "#edebe8"
  surface-alt: "#252422"
  text-2: "#131211"
typography:
  body-lg:
    fontFamily: Inter Tight
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Inter Tight
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Inter Tight
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Inter Tight
    fontSize: "10px"
    fontWeight: 500
    lineHeight: 1.3
rounded:
  md: "16px"
  full: "9999px"
spacing:
  2xs: "4px"
  xs: "6px"
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "16px"
  2xl: "20px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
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
    padding: "{spacing.2xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
---

# Weird Folders

> Style notes based on the public site of **Weird Folders** (https://weirdfolders.com), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-22; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Weird Folders.

## Overview

The collection includes folders themed around a pizza box, VHS tape, and coffee tray. The page offers S, M, and L sizes. The tone is playful.

The default theme is warm black at about #131211, with off-white controls and muted gray captions. A theme button switches to a light palette. Use Fraunces for the wordmark and Inter Tight for the interface.

**Idea worth exploring:** Turn everyday objects, such as a VHS tape, into folder icons. Recognizable objects give folders identities that people can remember by their visual content.

## Colors

- **primary (#9f9a93):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#181716):** Main page background.
- **surface (#edebe8):** Alternate surface for cards, bands or panels.
- **surface-alt (#252422):** Alternate surface for cards, bands or panels.
- **text-2 (#131211):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Fraunces (weights seen: 400, 500). Used for large headings.
- **Body:** Inter Tight (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 10, 11, 12, 16, 20. Line heights: 1.3, 1.4, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 6, 8, 10, 12, 16, 20. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 20px 25px -5px, rgba(0, 0, 0, 0.1) 0px 8px 10px -6px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 16px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 150, 160, 280. Easing: ease, ease-out, cubic-bezier(0.2, 0.7, 0.2, 1), cubic-bezier(0.4, 0, 0.2, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `button-primary`: background colors.primary, text colors.text-2, type typography.label-md, corners rounded.full.
- `card`: background colors.surface, text colors.text-2, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.surface, corners rounded.md.

## Do's and Don'ts

- Choose distinct silhouettes and check that each object remains recognizable at small sizes.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/weird-folders?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
