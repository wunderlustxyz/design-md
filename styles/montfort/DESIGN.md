---
version: alpha
name: Montfort (inspired)
description: "Approximate design tokens read from the public CSS of mont-fort.com. For learning the feel; not affiliated with Montfort."
colors:
  primary: "#2d628c"
  background: "#ffffff"
  text: "#000000"
  text-2: "#81a0bb"
  text-3: "#141414"
typography:
  headline-display:
    fontFamily: Josefin Sans
    fontSize: "62px"
    fontWeight: 300
    lineHeight: 1.2
  headline-lg:
    fontFamily: Josefin Sans
    fontSize: "50px"
    fontWeight: 300
    lineHeight: 1.3
  headline-md:
    fontFamily: Josefin Sans
    fontSize: "24px"
    fontWeight: 300
    lineHeight: 1.3
  body-md:
    fontFamily: Century Gothic
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Century Gothic
    fontSize: "8px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Century Gothic
    fontSize: "8px"
    fontWeight: 400
    lineHeight: 1.2
rounded:
  sm: "4px"
  md: "8px"
  full: "9999px"
spacing:
  2xs: "6px"
  xs: "12px"
  sm: "15px"
  md: "16px"
  lg: "20px"
  xl: "24px"
  2xl: "32px"
  3xl: "36px"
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
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  text-2:
    textColor: "{colors.text-2}"
  text-3:
    textColor: "{colors.text-3}"
---

# Montfort

> Style notes based on the public site of **Montfort** (https://mont-fort.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Montfort.

## Overview

The MONTFORT logo sits over a snow peak in mist, and as you scroll the clouds turn blue and white uppercase text slides in over them. Each division (Trading, Capital, Maritime, Fort Energy) gets its number in a diamond and an arrow button.

One continuous full-screen backdrop sits behind everything and changes mood with scroll: pale cloud and snowy peak, darker storm cloud, earth at night, forest with light rays. Build it as one scene that blends from mood to mood, not as separate backgrounds per section. Text scrolls over it at 1.0x.

**Idea worth exploring:** One mountain-and-cloud scene as a continuous background, with light text sliding in on top. One scene that changes as you scroll gives the page a single mood, so very different divisions feel like one group.

## Colors

- **primary (#2d628c):** Main accent. Use it for the key action and small highlights.
- **background (#ffffff):** Main page background.
- **text (#000000):** Main text color.
- **text-2 (#81a0bb):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#141414):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Josefin Sans (weights seen: 300). Used for large headings.
- **Body:** Century Gothic (weights seen: 400, 700). Used for running text and interface labels.

Sizes seen on the site (px): 8, 12, 14, 15, 24, 50, 62. Line heights: 1.2, 1.4, 1.6. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 6, 12, 15, 16, 20, 24, 32, 36. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.3) 0px 30px 70px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 4px, 8px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 400, 600, 700, 1000. Easing: ease, linear, cubic-bezier(0.32, 0.94, 0.6, 1), cubic-bezier(0.4, 0, 0.1, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.full.
- `text-2`: text colors.text-2.
- `text-3`: text colors.text-3.

## Do's and Don'ts

- Light text on white clouds loses contrast fast.
- Test every line on the palest part of the scene and add a soft shade behind the words.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/montfort?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
