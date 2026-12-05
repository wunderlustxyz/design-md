---
version: alpha
name: Lusion (inspired)
description: "Approximate design tokens read from the public CSS of lusion.co. For learning the feel; not affiliated with Lusion."
colors:
  primary: "#1a2ffb"
  background: "#f0f1fa"
  surface: "#ffffff"
  surface-alt: "#2b2e3a"
  surface-4: "#e4e6ef"
  text: "#000000"
typography:
  headline-display:
    fontFamily: Aeonik
    fontSize: "144px"
    fontWeight: 500
    lineHeight: 0.8
  headline-lg:
    fontFamily: Aeonik
    fontSize: "115px"
    fontWeight: 500
    lineHeight: 0.9
  headline-md:
    fontFamily: Aeonik
    fontSize: "43px"
    fontWeight: 500
    lineHeight: 0.9
  body-lg:
    fontFamily: Aeonik
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.4
  body-md:
    fontFamily: Aeonik
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Aeonik
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 0.8
rounded:
  sm: "18px"
  md: "88px"
  lg: "100px"
  full: "9999px"
spacing:
  2xs: "9px"
  xs: "10px"
  sm: "16px"
  md: "23px"
  lg: "26px"
  xl: "50px"
  2xl: "72px"
  3xl: "168px"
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
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

# Lusion

> Style notes based on the public site of **Lusion** (https://lusion.co/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Lusion.

## Overview

Lusion is a 3D and interactive web studio in Bristol, UK, combining design, motion, 3D and development to tell brand stories. The site shows projects such as Porsche: Dream Machine and Meta: Spatial Fusion.

Use a cool off-white #f0f1fa ground, black text, electric blue #1a2ffb accents and charcoal #2b2e3a controls. Later immersive scenes switch to black and invert the header. Flat, sparse typography contrasts with glossy, deeply shaded 3D.

**Idea worth exploring:** A rounded hero window of glossy blue, white and black 3D connectors, under the intro line. Glossy 3D objects in a rounded window show the studio's skill on the first screen. People see the product, not a promise, and trust the case studies below more.

## Colors

- **primary (#1a2ffb):** Main accent. Use it for the key action and small highlights.
- **background (#f0f1fa):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.
- **surface-alt (#2b2e3a):** Alternate surface for cards, bands or panels.
- **surface-4 (#e4e6ef):** Alternate surface for cards, bands or panels.
- **text (#000000):** Main text color.

## Typography

- **Display:** Aeonik (weights seen: 400, 500). Used for large headings.
- **Body:** Aeonik (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 14, 22, 26, 36, 38, 43, 115, 144. Line heights: 0.8, 1, 1.2, 1.4. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 9, 10, 16, 23, 26, 50, 72, 168. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 18px, 88px, 100px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 250, 300, 400, 500. Easing: ease, cubic-bezier(0.4, 0, 0.1, 1), cubic-bezier(0.35, 0, 0, 1), cubic-bezier(0.4, 0, 0, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface, type typography.label-md, corners rounded.full.
- `card`: background colors.surface, text colors.text, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.surface, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.text, corners rounded.md.

## Do's and Don'ts

- A heavy 3D hero fits someone who sells 3D.
- If your product is not visual, one calm image does the job better.
- Borrow the proof, not the weight.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/lusion?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
