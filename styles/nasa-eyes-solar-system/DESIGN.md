---
version: alpha
name: NASA Eyes on the Solar System (inspired)
description: "Approximate design tokens read from the public CSS of eyes.nasa.gov. For learning the feel; not affiliated with NASA Eyes on the Solar System."
colors:
  primary: "#cd9745"
  secondary: "#47da84"
  background: "#252527"
  text: "#ffffff"
  text-2: "#c6c6c9"
  text-3: "#95959d"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "29px"
    fontWeight: 500
    lineHeight: 1
  body-lg:
    fontFamily: Metropolis
    fontSize: "18px"
    fontWeight: 300
    lineHeight: 1.8
  body-md:
    fontFamily: Metropolis
    fontSize: "16px"
    fontWeight: 300
    lineHeight: 1.8
  body-sm:
    fontFamily: Metropolis
    fontSize: "12px"
    fontWeight: 300
    lineHeight: 1.5
  label-md:
    fontFamily: Metropolis
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1
rounded:
  sm: "2px"
  md: "3px"
  lg: "6px"
  xl: "18px"
spacing:
  2xs: "2px"
  xs: "5px"
  sm: "8px"
  md: "10px"
  lg: "16px"
  xl: "20px"
  2xl: "24px"
  3xl: "25px"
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
    padding: "{spacing.md}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.background}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  text-2:
    textColor: "{colors.text-2}"
  text-3:
    textColor: "{colors.text-3}"
---

# NASA Eyes on the Solar System

> Style notes based on the public site of **NASA Eyes on the Solar System** (https://eyes.nasa.gov/apps/solar-system/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-16; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with NASA Eyes on the Solar System.

## Overview

Planets and spacecraft have labels and orbit lines against black. The bottom control lets visitors move forward or backward in time, and objects such as Voyager 1 have their own page with information and events. The tone is technical.

Look: nearly pure black, dense tiny stars, fine colored orbital ellipses and widely spaced white object labels. The glowing central star is small. Much of the viewport remains empty space. The orbit plane is tilted toward the viewer.

**Idea worth exploring:** An arc-shaped time slider that moves the entire solar system. Moving time and seeing positions change connects a simple gesture to orbital motion. Labels keep objects identifiable during exploration.

## Colors

- **primary (#cd9745):** Main accent. Use it for the key action and small highlights.
- **secondary (#47da84):** Second accent, for tags, badges and supporting highlights.
- **background (#252527):** Main page background.
- **text (#ffffff):** Main text color.
- **text-2 (#c6c6c9):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#95959d):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Inter (weights seen: 400, 500). Used for large headings.
- **Body:** Metropolis (weights seen: 300, 500, 600). Used for running text and interface labels.

Sizes seen on the site (px): 12, 16, 18, 29. Line heights: 1, 1.3, 1.5, 1.8. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 2, 5, 8, 10, 16, 20, 24, 25. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.4) 0px 0px 12px 4px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 2px, 3px, 6px, 18px.

## Motion

Durations seen (ms): 250, 750, 800, 1000. Easing: ease, ease-in-out, ease-out, cubic-bezier(0.2, 0.2, 0, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.sm.
- `chip-secondary`: background colors.secondary, text colors.background, corners rounded.sm.
- `text-2`: text colors.text-2.
- `text-3`: text colors.text-3.

## Do's and Don'ts

- Give the time control keyboard alternatives and pause buttons.
- Always show the selected date so people stay oriented when moving through the simulation.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/nasa-eyes-solar-system?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
