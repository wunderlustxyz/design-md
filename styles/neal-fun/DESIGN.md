---
version: alpha
name: Neal.fun (inspired)
description: "Approximate design tokens read from the public CSS of neal.fun. For learning the feel; not affiliated with Neal.fun."
colors:
  primary: "#0000ee"
  secondary: "#1967d2"
  background: "#e7e7e7"
  surface: "#ffffff"
  surface-alt: "#dadce0"
  surface-4: "#333333"
  text: "#5f6368"
  text-2: "#3c4043"
  text-3: "#000000"
  text-4: "#202124"
typography:
  body-lg:
    fontFamily: Open Sans
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.4
  body-md:
    fontFamily: Open Sans
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: Open Sans
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Open Sans
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.3
rounded:
  sm: "10px"
  md: "14px"
  lg: "15px"
  xl: "20px"
  full: "9999px"
spacing:
  2xs: "5px"
  xs: "6px"
  sm: "8px"
  md: "9px"
  lg: "10px"
  xl: "12px"
  2xl: "22px"
  3xl: "52px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-3}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.xl}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-3}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text-3}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  text-:
    textColor: "{colors.text}"
  text-2:
    textColor: "{colors.text-2}"
  text-4:
    textColor: "{colors.text-4}"
---

# Neal.fun

> Style notes based on the public site of **Neal.fun** (https://neal.fun/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Neal.fun.

## Overview

Neal.fun is a collection of small browser games and experiments by Neal Agarwal, such as The Password Game, Infinite Craft and Sandboxels. The tone is playful.

**Idea worth exploring:** A homepage built as a stack of cards, each game with its own icon cluster and style. A stack of cards, each with its own icon cluster, lets every game keep its own style under one home. People pick by curiosity, with no menu to read.

## Colors

- **primary (#0000ee):** Main accent. Use it for the key action and small highlights.
- **secondary (#1967d2):** Second accent, for tags, badges and supporting highlights.
- **background (#e7e7e7):** Main page background.
- **surface (#ffffff):** Alternate surface for cards, bands or panels.
- **surface-alt (#dadce0):** Alternate surface for cards, bands or panels.
- **surface-4 (#333333):** Alternate surface for cards, bands or panels.
- **text (#5f6368):** Main text color.
- **text-2 (#3c4043):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#000000):** Secondary text, for captions, meta and inverted areas.
- **text-4 (#202124):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** RobotoLight (weights seen: 400, 700). Used for large headings.
- **Body:** Open Sans (weights seen: 400, 600, 700). Used for running text and interface labels.

Sizes seen on the site (px): 12, 14, 17, 18, 20. Line heights: 1.3, 1.4. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 5, 6, 8, 9, 10, 12, 22, 52. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.16) 0px 4px 8px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 10px, 14px, 15px, 20px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 70, 75. Easing: ease, linear, ease-out, ease-in-out. Use the shortest duration for hovers and toggles, a middle one for elements coming into view. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-3, type typography.body-md.
- `button-primary`: background colors.primary, text colors.surface, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.surface, corners rounded.full.
- `card`: background colors.surface, text colors.text-3, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text-3, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.surface, corners rounded.md.
- `text-`: text colors.text.
- `text-2`: text colors.text-2.
- `text-4`: text colors.text-4.

## Do's and Don'ts

- Wide cards with small icons need big tap areas.
- Test the stack on a phone and make the tap target bigger than the icon.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/neal-fun?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
