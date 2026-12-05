---
version: alpha
name: Brilliant (inspired)
description: "Approximate design tokens read from the public CSS of brilliant.org. For learning the feel; not affiliated with Brilliant."
colors:
  primary: "#279b8d"
  secondary: "#29cc57"
  background: "#ffffff"
  surface: "#f5f3f1"
  text: "#000000"
typography:
  headline-display:
    fontFamily: CoFo Robert
    fontSize: "54px"
    fontWeight: 500
    lineHeight: 1.1
  headline-lg:
    fontFamily: CoFo Robert
    fontSize: "44px"
    fontWeight: 500
    lineHeight: 1.2000000000000002
  headline-md:
    fontFamily: CoFo Robert
    fontSize: "30px"
    fontWeight: 500
    lineHeight: 1.2000000000000002
  body-lg:
    fontFamily: CoFo Brilliant
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: CoFo Brilliant
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: CoFo Brilliant
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: CoFo Brilliant
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.1
rounded:
  sm: "20px"
  md: "54px"
  lg: "56px"
  xl: "60px"
  full: "9999px"
spacing:
  2xs: "8px"
  xs: "10px"
  sm: "12px"
  md: "16px"
  lg: "23px"
  xl: "24px"
  2xl: "100px"
  3xl: "112px"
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
    textColor: "{colors.text}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text}"
    rounded: "{rounded.full}"
    padding: "{spacing.2xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
---

# Brilliant

> Style notes based on the public site of **Brilliant** (https://brilliant.org/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-16; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Brilliant.

## Overview

Tilted cards show geometry, code, graphs, and equations below the headline. The page presents Koji, a tutor that, according to the site, guides problem solving on a shared canvas. The tone is playful.

Use warm off-white #f5f3f1 and white sections, black type, soft grey borders and a vivid green primary button. Pair a confident editorial serif heading with clean sans-serif body copy.

**Idea worth exploring:** A fan of tilted cards, each showing a different visual exercise. Each card gives a concrete sample of the practice. The fan gathers different subjects in one image, helping visitors spot something they want to learn.

## Colors

- **primary (#279b8d):** Main accent. Use it for the key action and small highlights.
- **secondary (#29cc57):** Second accent, for tags, badges and supporting highlights.
- **background (#ffffff):** Main page background.
- **surface (#f5f3f1):** Alternate surface for cards, bands or panels.
- **text (#000000):** Main text color.

## Typography

- **Display:** CoFo Robert (weights seen: 500). Used for large headings.
- **Body:** CoFo Brilliant (weights seen: 400, 500). Used for running text and interface labels.

Sizes seen on the site (px): 14, 15, 16, 18, 30, 44, 54. Line heights: 1.1, 1.3, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 8, 10, 12, 16, 23, 24, 100, 112. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.1) 0px 4px 0px 0px`
- `rgb(21, 180, 65) 0px 4px 0px 0px`
- `rgb(220, 218, 216) 0px 4px 0px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 20px, 54px, 56px, 60px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 100, 200, 250, 1500. Easing: ease, ease-out. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.text, corners rounded.full.
- `card`: background colors.surface, text colors.text, corners rounded.md.

## Do's and Don'ts

- Adjust card spacing on narrow screens to keep exercises recognizable.
- Choose real lesson samples so the previews set accurate expectations about the content.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/brilliant?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
