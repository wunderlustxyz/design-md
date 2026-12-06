---
version: alpha
name: Noomo Storytelling (inspired)
description: "Approximate design tokens read from the public CSS of storytelling.noomoagency.com. For learning the feel; not affiliated with Noomo Storytelling."
colors:
  primary: "#ffffff"
  background: "#29345a"
  text-2: "#000000"
  text-3: "#f5f5f5"
typography:
  headline-display:
    fontFamily: TheSeasons
    fontSize: "281px"
    fontWeight: 400
    lineHeight: 0.9
  headline-lg:
    fontFamily: TheSeasons
    fontSize: "66px"
    fontWeight: 400
    lineHeight: 1
  headline-md:
    fontFamily: TheSeasons
    fontSize: "38px"
    fontWeight: 400
    lineHeight: 1
  body-md:
    fontFamily: TTNeoris
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.2
  body-sm:
    fontFamily: TTNeoris
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.1
  label-md:
    fontFamily: TTNeoris
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 0.9
rounded:
  sm: "4px"
  md: "20px"
  full: "9999px"
spacing:
  2xs: "1px"
  xs: "2px"
  sm: "8px"
  md: "10px"
  lg: "28px"
  xl: "30px"
  2xl: "38px"
  3xl: "70px"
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
    textColor: "{colors.text-2}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  text-3:
    textColor: "{colors.text-3}"
---

# Noomo Storytelling

> Style notes based on the public site of **Noomo Storytelling** (https://storytelling.noomoagency.com), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Noomo Storytelling.

## Overview

Site for Noomo, a digital storytelling agency, with the line 'The power of digital storytelling', a moving pastel feather and navigation by scroll and touch. The tone is calm and bold.

Use one edge-to-edge stage with generous empty space around the moving subject. The opening palette is pearly pink, lilac and icy blue, with dark navy type; the middle is nearly black with electric blue light; the ending is amber fire against black.

**Idea worth exploring:** A pastel feather in motion with a huge italic 'storytelling' set along the bottom edge. A huge italic word crossing a soft image gives the page one clear message and a calm mood, and the pale letters over the feather make type and image one picture.

## Colors

- **primary (#ffffff):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#29345a):** Main page background.
- **text-2 (#000000):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#f5f5f5):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** TheSeasons (weights seen: 300, 400). Used for large headings.
- **Body:** TTNeoris (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 10, 18, 26, 38, 66, 281. Line heights: 0.9, 1, 1.1, 1.2. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 1, 2, 8, 10, 28, 30, 38, 70. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 4px, 20px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 300, 500. Easing: ease, cubic-bezier(0.65, 0.05, 0.36, 1), cubic-bezier(0.4, 0, 0.2, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `heading`: text colors.primary, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text-2, type typography.label-md, corners rounded.full.
- `text-3`: text colors.text-3.

## Do's and Don'ts

- Light text over a pastel image can fail contrast.
- Check the big word and the small tagline against the moving background, not only a still frame.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/noomo-storytelling?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
