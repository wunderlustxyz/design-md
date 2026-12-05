---
version: alpha
name: Passport Hotel (inspired)
description: "Approximate design tokens read from the public CSS of passport-hotel.vercel.app. For learning the feel; not affiliated with Passport Hotel."
colors:
  primary: "#215732"
  secondary: "#ff9d00"
  background: "#fffaf2"
  text: "#ffffff"
  text-2: "#525252"
  text-3: "#030303"
typography:
  headline-display:
    fontFamily: Domine
    fontSize: "63px"
    fontWeight: 400
    lineHeight: 0.8
  body-lg:
    fontFamily: BDO Grotesk
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: BDO Grotesk
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: BDO Grotesk
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: BDO Grotesk
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 0.8
rounded:
  md: "120px"
spacing:
  2xs: "14px"
  xs: "20px"
  sm: "40px"
  md: "48px"
  lg: "49px"
  xl: "58px"
  2xl: "86px"
  3xl: "96px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-3}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.text-3}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xs}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text-3}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xs}"
  text-2:
    textColor: "{colors.text-2}"
---

# Passport Hotel

> Style notes based on the public site of **Passport Hotel** (https://passport-hotel.vercel.app/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Passport Hotel.

## Overview

Site of The Passport Hotel in Assagaon, Goa, which presents itself as India's first cocktail forward hotel. The opening is flat green with a shuttered-door illustration and an arrow cursor; on scroll, a cream panel slides in. The tone is calm.

Palette: forest green #215732, deeper green #20542f, orange #ff9d00, cream #fffaf2, card paper #fbecd4, near-black #030303 and grey #6f6f6f. Fine wavy security engraving and paper grain cover the flat backgrounds.

**Idea worth exploring:** A flat green hero with a shuttered-door illustration and an arrow cursor; a cream panel slides in. Flat colour, one drawn door and a custom cursor make a calm, simple opening. The cream panel sliding in tells people that scrolling opens the place.

## Colors

- **primary (#215732):** Main accent. Use it for the key action and small highlights.
- **secondary (#ff9d00):** Second accent, for tags, badges and supporting highlights.
- **background (#fffaf2):** Main page background.
- **text (#ffffff):** Main text color.
- **text-2 (#525252):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#030303):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Domine (weights seen: 400). Used for large headings.
- **Body:** BDO Grotesk (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 12, 13, 14, 16, 17, 63. Line heights: 0.8, 1, 1.2, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 14, 20, 40, 48, 49, 58, 86, 96. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 120px.

## Motion

Durations seen (ms): 250, 300, 400. Easing: ease. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-3, type typography.body-md.
- `heading`: text colors.text-3, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.md.
- `chip-secondary`: background colors.secondary, text colors.text-3, corners rounded.md.
- `text-2`: text colors.text-2.

## Do's and Don'ts

- A custom cursor does not exist on touch screens.
- Give phones another cue for the arrow, and check that the big headline fits the screen width.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/passport-hotel-vercel-app?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
