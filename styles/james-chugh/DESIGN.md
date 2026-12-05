---
version: alpha
name: James Chugh (inspired)
description: "Approximate design tokens read from the public CSS of jameschugh.com. For learning the feel; not affiliated with James Chugh."
colors:
  primary: "#13233a"
  secondary: "#4285f4"
  tertiary: "#ffe98a"
  accent-4: "#dc402a"
  accent-5: "#e4262c"
  background: "#fdfcf9"
  surface: "#fff8ec"
  surface-alt: "#4a4a52"
  surface-4: "#141a28"
  text: "#ffffff"
  text-2: "#4b5d72"
typography:
  headline-display:
    fontFamily: Unbounded
    fontSize: "60px"
    fontWeight: 900
    lineHeight: 1
  headline-lg:
    fontFamily: Unbounded
    fontSize: "58px"
    fontWeight: 900
    lineHeight: 1.1
  headline-md:
    fontFamily: Unbounded
    fontSize: "24px"
    fontWeight: 900
    lineHeight: 1.1
  body-lg:
    fontFamily: Bricolage Grotesque
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Bricolage Grotesque
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Bricolage Grotesque
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: Bricolage Grotesque
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1
rounded:
  sm: "12px"
  md: "14px"
  full: "9999px"
spacing:
  2xs: "2px"
  xs: "5px"
  sm: "7px"
  md: "8px"
  lg: "10px"
  xl: "12px"
  2xl: "16px"
  3xl: "18px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-2}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.text-2}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.xl}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface-4}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.surface-4}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  chip-accent-4:
    backgroundColor: "{colors.accent-4}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  chip-accent-5:
    backgroundColor: "{colors.accent-5}"
    textColor: "{colors.text}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.surface-4}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
---

# James Chugh

> Style notes based on the public site of **James Chugh** (https://www.jameschugh.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with James Chugh.

## Overview

Portfolio of James Chugh, a product designer, presented as a painted valley of the places he has worked and the numbers his work moved. It has a map, a "Things I shipped" section, an "unwrapped" box and a cork board. The tone is warm and playful.

Use warm ivory and pale parchment backgrounds, deep navy text, rounded white cards, soft shadows and bright colored pins. Heavy, tightly spaced display type contrasts with small friendly sans-serif body text.

**Idea worth exploring:** A painted valley that maps a career, with the numbers for each place and a cork board. A painted valley turns a career into a place to explore. Each point on the map holds a result number, and people learn the history by walking it, not by reading a CV.

## Colors

- **primary (#13233a):** Main accent. Use it for the key action and small highlights.
- **secondary (#4285f4):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#ffe98a):** Third accent, used sparingly.
- **accent-4 (#dc402a):** Additional accent.
- **accent-5 (#e4262c):** Additional accent.
- **background (#fdfcf9):** Main page background.
- **surface (#fff8ec):** Alternate surface for cards, bands or panels.
- **surface-alt (#4a4a52):** Alternate surface for cards, bands or panels.
- **surface-4 (#141a28):** Alternate surface for cards, bands or panels.
- **text (#ffffff):** Main text color.
- **text-2 (#4b5d72):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Unbounded (weights seen: 900). Used for large headings.
- **Body:** Bricolage Grotesque (weights seen: 400, 500, 600, 700, 800). Used for running text and interface labels.

Sizes seen on the site (px): 11, 14, 15, 17, 22, 24, 58, 60. Line heights: 1, 1.2, 1.3, 1.6. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 2, 5, 7, 8, 10, 12, 16, 18. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(255, 255, 255, 0.72) 0px 0px 0px 1px inset, rgba(255, 255, 255, 0.55) 0px 1px 0px 0px inset, rgba(19, 35, 58, 0.5) 0px 12px 28px -16px`
- `rgba(255, 255, 255, 0.38) 0px 0px 0px 1px inset, rgba(10, 30, 50, 0.55) 0px 10px 24px -12px`
- `rgb(255, 255, 255) 0px 0px 0px 3px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 12px, 14px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 300, 400, 500, 600. Easing: ease, cubic-bezier(0.22, 1, 0.36, 1), linear, cubic-bezier(0.34, 1.56, 0.64, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-2, type typography.body-md.
- `heading`: text colors.text-2, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.surface-4, corners rounded.full.
- `chip-tertiary`: background colors.tertiary, text colors.surface-4, corners rounded.full.
- `chip-accent-4`: background colors.accent-4, corners rounded.full.
- `chip-accent-5`: background colors.accent-5, text colors.text, corners rounded.full.
- `card`: background colors.surface, text colors.surface-4, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.text, corners rounded.md.

## Do's and Don'ts

- A career map goes out of date.
- Plan how the next job gets added, or every change will need new art across the whole painting.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/james-chugh?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
