---
version: alpha
name: Lando Norris (inspired)
description: "Approximate design tokens read from the public CSS of landonorris.com. For learning the feel; not affiliated with Lando Norris."
colors:
  primary: "#b2c73a"
  secondary: "#d2ff00"
  background: "#ffffff"
  text: "#dde1d2"
  text-2: "#535450"
  text-3: "#f4f4ed"
  text-4: "#111112"
typography:
  headline-display:
    fontFamily: Brier
    fontSize: "110px"
    fontWeight: 700
    lineHeight: 0.8
  headline-lg:
    fontFamily: Brier
    fontSize: "106px"
    fontWeight: 700
    lineHeight: 0.9
  headline-md:
    fontFamily: Brier
    fontSize: "38px"
    fontWeight: 700
    lineHeight: 0.9
  body-md:
    fontFamily: Mona Sans Variable
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: Mona Sans Variable
    fontSize: "8px"
    fontWeight: 400
    lineHeight: 1
  label-md:
    fontFamily: Mona Sans Variable
    fontSize: "8px"
    fontWeight: 400
    lineHeight: 0.8
rounded:
  sm: "7px"
  md: "10px"
  lg: "14px"
spacing:
  2xs: "4px"
  xs: "8px"
  sm: "11px"
  md: "13px"
  lg: "17px"
  xl: "50px"
  2xl: "80px"
  3xl: "169px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-4}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.text-4}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text-4}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text-4}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  text-:
    textColor: "{colors.text}"
  text-2:
    textColor: "{colors.text-2}"
  text-3:
    textColor: "{colors.text-3}"
---

# Lando Norris

> Style notes based on the public site of **Lando Norris** (https://landonorris.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Lando Norris.

## Overview

Official site of the McLaren driver, with On Track, Off Track, calendar, partnerships and shop sections.

Palette: dark olive #282c20, near-black #111112, warm off-white #f4f4ed, electric lime #d2ff00, muted lime #b2c73a and pale green #dde1d2. Fine wandering contour lines connect the light and dark scenes.

**Idea worth exploring:** A portrait whose helmet visor swaps to a sliced, glitchy image on hover, over a text ticker. Swapping only the visor, not the whole image, makes a still portrait react to the pointer while the face stays calm and easy to recognise.

## Colors

- **primary (#b2c73a):** Main accent. Use it for the key action and small highlights.
- **secondary (#d2ff00):** Second accent, for tags, badges and supporting highlights.
- **background (#ffffff):** Main page background.
- **text (#dde1d2):** Main text color.
- **text-2 (#535450):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#f4f4ed):** Secondary text, for captions, meta and inverted areas.
- **text-4 (#111112):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Brier (weights seen: 700). Used for large headings.
- **Body:** Mona Sans Variable (weights seen: 400, 700, 800). Used for running text and interface labels.

Sizes seen on the site (px): 8, 14, 17, 32, 38, 106, 110. Line heights: 0.8, 0.9, 1, 1.4. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 8, 11, 13, 17, 50, 80, 169. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 7px, 10px, 14px.

## Motion

Durations seen (ms): 200, 750. Easing: ease, cubic-bezier(0.65, 0.05, 0, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-4, type typography.body-md.
- `heading`: text colors.text-4, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text-4, type typography.label-md, corners rounded.sm.
- `chip-secondary`: background colors.secondary, text colors.text-4, corners rounded.sm.
- `text-`: text colors.text.
- `text-2`: text colors.text-2.
- `text-3`: text colors.text-3.

## Do's and Don'ts

- Hover does not exist on touch screens.
- Give phones a tap or an auto-play version, and keep the key message out of the hover state.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/lando-norris?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
