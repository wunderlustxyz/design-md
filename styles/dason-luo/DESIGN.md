---
version: alpha
name: Dason Luo (inspired)
description: "Approximate design tokens read from the public CSS of dasonluo.com. For learning the feel; not affiliated with Dason Luo."
colors:
  primary: "#0000ee"
  secondary: "#14b1ff"
  tertiary: "#033567"
  accent-4: "#032b54"
  background: "#fcfdfd"
  surface: "#dbf0ff"
typography:
  headline-display:
    fontFamily: BN Sonic Regular
    fontSize: "251px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: BN Sonic Regular
    fontSize: "136px"
    fontWeight: 400
    lineHeight: 1.1
  headline-md:
    fontFamily: BN Sonic Regular
    fontSize: "48px"
    fontWeight: 400
    lineHeight: 1.1
  body-lg:
    fontFamily: Work Sans
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Work Sans
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Work Sans
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: Work Sans
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1
rounded:
  sm: "4px"
  md: "8px"
  lg: "16px"
spacing:
  2xs: "6px"
  xs: "8px"
  sm: "10px"
  md: "16px"
  lg: "48px"
  xl: "50px"
  2xl: "130px"
  3xl: "200px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.accent-4}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.accent-4}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.accent-4}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.background}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  chip-accent-4:
    backgroundColor: "{colors.accent-4}"
    textColor: "{colors.background}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.accent-4}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

# Dason Luo

> Style notes based on the public site of **Dason Luo** (https://www.dasonluo.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-16; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Dason Luo.

## Overview

The designer presents Design Diaries, an anonymous AI journal, and an iOS 18 Photos app redesign. The tone is playful and bold.

Use an electric sky-blue, dark navy, pale ice-blue and off-white palette. Large rounded display lettering contrasts with compact sans-serif body copy and bold serif project titles.

**Idea worth exploring:** An oversized greeting with a short introduction at the bottom of the screen. The greeting fills the screen and establishes the name before the projects appear.

## Colors

- **primary (#0000ee):** Main accent. Use it for the key action and small highlights.
- **secondary (#14b1ff):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#033567):** Third accent, used sparingly.
- **accent-4 (#032b54):** Additional accent.
- **background (#fcfdfd):** Main page background.
- **surface (#dbf0ff):** Alternate surface for cards, bands or panels.

## Typography

- **Display:** BN Sonic Regular (weights seen: 400). Used for large headings.
- **Body:** Work Sans (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 14, 16, 18, 20, 48, 136, 251. Line heights: 1, 1.2, 1.3, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 6, 8, 10, 16, 48, 50, 130, 200. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(30, 33, 36, 0.15) 0px 4px 20px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 4px, 8px, 16px.

## Motion

Durations seen (ms): 280. Easing: ease. Use the shortest duration for hovers and toggles. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.accent-4, type typography.body-md.
- `heading`: text colors.accent-4, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.sm.
- `chip-secondary`: background colors.secondary, text colors.accent-4, corners rounded.sm.
- `chip-tertiary`: background colors.tertiary, text colors.background, corners rounded.sm.
- `chip-accent-4`: background colors.accent-4, text colors.background, corners rounded.sm.
- `card`: background colors.surface, text colors.accent-4, corners rounded.md.

## Do's and Don'ts

- Test the text scale on small screens to keep the greeting readable.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/dason-luo?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
