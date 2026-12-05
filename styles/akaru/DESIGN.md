---
version: alpha
name: Akaru (inspired)
description: "Approximate design tokens read from the public CSS of akaru.fr. For learning the feel; not affiliated with Akaru."
colors:
  primary: "#2f63cd"
  background: "#f1efeb"
  surface: "#0e0e0e"
  surface-alt: "#b692a1"
  surface-4: "#bfccd8"
  surface-5: "#798e7b"
  surface-6: "#9e9e9e"
  text: "#ffffff"
typography:
  headline-display:
    fontFamily: Alliance Platt
    fontSize: "96px"
    fontWeight: 700
    lineHeight: 1.4
  headline-lg:
    fontFamily: Alliance Platt
    fontSize: "54px"
    fontWeight: 600
    lineHeight: 1.3
  headline-md:
    fontFamily: Alliance Platt
    fontSize: "32px"
    fontWeight: 600
    lineHeight: 1.3
  body-lg:
    fontFamily: Alliance Neue
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
  body-md:
    fontFamily: Alliance Neue
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: Alliance Neue
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Alliance Neue
    fontSize: "10px"
    fontWeight: 600
    lineHeight: 1.4
rounded:
  sm: "14px"
  md: "30px"
  full: "9999px"
spacing:
  2xs: "2px"
  xs: "5px"
  sm: "6px"
  md: "10px"
  lg: "14px"
  xl: "20px"
  2xl: "28px"
  3xl: "30px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.surface}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.surface}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  band-5:
    backgroundColor: "{colors.surface-5}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  band-6:
    backgroundColor: "{colors.surface-6}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
---

# Akaru

> Style notes based on the public site of **Akaru** (https://www.akaru.fr/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Akaru.

## Overview

The screen is split in two: on the left the name in huge condensed letters, on the right vertical blue, pink and green strips with one project photo in each. Scrolling leads to a Projets section with a column of photos and videos and a numbered list of services. The tone is bold.

Use flat, edge-to-edge colour fields, cropped photography, hairline rules and generous empty space. Palette: warm ivory #f1efeb, near-black #0e0e0e, blue #bfccd8, pink #b692a1, green #798e7b and terracotta #e49366. Avoid shadows and rounded media cards.

**Idea worth exploring:** Split the opening: a huge name on one side, colored strips with one project each on the other. A split opening gives the name and the work equal weight from the start, and each colored strip is a project the visitor can pick without scrolling.

## Colors

- **primary (#2f63cd):** Main accent. Use it for the key action and small highlights.
- **background (#f1efeb):** Main page background.
- **surface (#0e0e0e):** Alternate surface for cards, bands or panels.
- **surface-alt (#b692a1):** Alternate surface for cards, bands or panels.
- **surface-4 (#bfccd8):** Alternate surface for cards, bands or panels.
- **surface-5 (#798e7b):** Alternate surface for cards, bands or panels.
- **surface-6 (#9e9e9e):** Alternate surface for cards, bands or panels.
- **text (#ffffff):** Main text color.

## Typography

- **Display:** Alliance Platt (weights seen: 600, 700). Used for large headings.
- **Body:** Alliance Neue (weights seen: 400, 500, 600, 700). Used for running text and interface labels.

Sizes seen on the site (px): 10, 12, 16, 18, 32, 54, 96. Line heights: 1.4. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 2, 5, 6, 10, 14, 20, 28, 30. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgb(14, 14, 14) 0px 0px 0px 0.999994px inset`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 14px, 30px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 300, 500. Easing: ease, cubic-bezier(0.455, 0.03, 0.515, 0.955), cubic-bezier(0.165, 0.84, 0.44, 1), cubic-bezier(0.65, 0, 0.35, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.surface, type typography.body-md.
- `heading`: text colors.surface, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.full.
- `card`: background colors.surface, text colors.text, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.surface, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.surface, corners rounded.md.
- `band-5`: background colors.surface-5, text colors.surface, corners rounded.md.
- `band-6`: background colors.surface-6, text colors.surface, corners rounded.md.

## Do's and Don'ts

- Narrow strips crop photos hard.
- Choose images that survive a tall, thin crop, and stack the strips on small screens.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/akaru?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
