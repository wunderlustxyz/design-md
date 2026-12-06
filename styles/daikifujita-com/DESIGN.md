---
version: alpha
name: daikifujita.com (inspired)
description: "Approximate design tokens read from the public CSS of daikifujita.com. For learning the feel; not affiliated with daikifujita.com."
colors:
  primary: "#f4f2ee"
  background: "#eceae4"
  surface: "#0b0b0c"
  text: "#121212"
  text-2: "#ffffff"
typography:
  headline-display:
    fontFamily: Noto Sans JP
    fontSize: "75px"
    fontWeight: 400
    lineHeight: 0.8
  headline-lg:
    fontFamily: Noto Sans JP
    fontSize: "57px"
    fontWeight: 400
    lineHeight: 0.9
  headline-md:
    fontFamily: Noto Sans JP
    fontSize: "51px"
    fontWeight: 400
    lineHeight: 0.9
  body-md:
    fontFamily: Inter Tight
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.3
  body-sm:
    fontFamily: Inter Tight
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1
  label-md:
    fontFamily: Inter Tight
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 0.8
rounded:
  full: "9999px"
spacing:
  2xs: "8px"
  xs: "11px"
  sm: "18px"
  md: "20px"
  lg: "34px"
  xl: "40px"
  2xl: "52px"
  3xl: "90px"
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
    textColor: "{colors.surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-2}"
    padding: "{spacing.md}"
---

# daikifujita.com

> Style notes based on the public site of **daikifujita.com** (https://daikifujita.com), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with daikifujita.com.

## Overview

Portfolio of Daiki Fujita, a web and interactive designer from Tokyo, with UI/UX, 3D, interaction and motion work. The tone is calm and playful.

Colors: paper #eceae4, ink #121212 and night #0b0b0c. Fine vertical rules span the viewport. Desktop uses 12 columns; the phone background has 6 rules and its content uses 4 columns. Hide the scrollbar.

**Idea worth exploring:** A chrome 3D crystal behind giant type that turns into a glowing purple orb in a dark 'dream' mode. A hidden second mode rewards curious visitors and lets one portfolio show two moods, a calm one for the work and a playful one for exploring.

## Colors

- **primary (#f4f2ee):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#eceae4):** Main page background.
- **surface (#0b0b0c):** Alternate surface for cards, bands or panels.
- **text (#121212):** Main text color.
- **text-2 (#ffffff):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Noto Sans JP (weights seen: 400). Used for large headings.
- **Body:** Inter Tight (weights seen: 400, 500, 600). Used for running text and interface labels.

Sizes seen on the site (px): 11, 14, 15, 16, 51, 57, 75. Line heights: 0.8, 0.9, 1, 1.3. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 8, 11, 18, 20, 34, 40, 52, 90. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgb(18, 18, 18) 0px 0px 0px 1.8px, rgba(110, 90, 255, 0.18) 0px 0px 12px 1.2px inset`
- `color(srgb 0.0705882 0.0705882 0.0705882 / 0.3) 0px 0px 0px 1px inset`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 200, 450, 550, 600. Easing: ease, cubic-bezier(0.4, 0, 0.2, 1), cubic-bezier(0.44, 0, 0.56, 1), cubic-bezier(0.19, 1, 0.22, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface, type typography.label-md, corners rounded.full.
- `card`: background colors.surface, text colors.text-2.

## Do's and Don'ts

- A hidden mode is invisible to most visitors.
- Hint at it with a visible control, and keep every project reachable in the normal view.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/daikifujita-com?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
