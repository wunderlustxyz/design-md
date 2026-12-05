---
version: alpha
name: "Don't Look Up (inspired)"
description: "Approximate design tokens read from the public CSS of dontlookup.app. For learning the feel; not affiliated with Don't Look Up."
colors:
  primary: "#f8e08a"
  secondary: "#c98f06"
  tertiary: "#c0342a"
  background: "#ffffff"
  surface: "#f4f3ef"
  surface-alt: "#14140f"
  text: "#000000"
typography:
  headline-display:
    fontFamily: Marsipan
    fontSize: "40px"
    fontWeight: 900
    lineHeight: 1
  body-md:
    fontFamily: Nunito
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.8
  body-sm:
    fontFamily: Nunito
    fontSize: "7px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Nunito
    fontSize: "7px"
    fontWeight: 600
    lineHeight: 1
rounded:
  sm: "3px"
  md: "11px"
  full: "9999px"
spacing:
  2xs: "4px"
  xs: "6px"
  sm: "7px"
  md: "8px"
  lg: "10px"
  xl: "12px"
  2xl: "13px"
  3xl: "22px"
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
    padding: "{spacing.xl}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.background}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.background}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
---

# Don't Look Up

> Style notes based on the public site of **Don't Look Up** (https://www.dontlookup.app/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Don't Look Up.

## Overview

The title has eyes inside its Os, and the giant's feet fill the top of the screen over a crowd that walks around and says hm in speech bubbles. The panel shows money per second, a US$ 1 trillion target and a fee you raise with + and −, and keys like space, 1 to 9 and the arrows run the game. The tone is playful and warm.

**Idea worth exploring:** Draw the premise on the start screen itself: a giant standing over a crowd of tiny line-drawn people. The first screen already tells the joke: a giant shoe over tiny people and one line of text. Visitors get the premise in a second, before they press Start.

## Colors

- **primary (#f8e08a):** Main accent. Use it for the key action and small highlights.
- **secondary (#c98f06):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#c0342a):** Third accent, used sparingly.
- **background (#ffffff):** Main page background.
- **surface (#f4f3ef):** Alternate surface for cards, bands or panels.
- **surface-alt (#14140f):** Alternate surface for cards, bands or panels.
- **text (#000000):** Main text color.

## Typography

- **Display:** Marsipan (weights seen: 400, 800, 900). Used for large headings.
- **Body:** Nunito (weights seen: 400, 600, 700, 800, 900). Used for running text and interface labels.

Sizes seen on the site (px): 7, 8, 9, 10, 11, 12, 15, 40. Line heights: 1, 1.3, 1.5, 1.8. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 6, 7, 8, 10, 12, 13, 22. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgb(20, 20, 15) 5px 6px 0px 0px`
- `rgb(20, 20, 15) 4px 5px 0px 0px`
- `rgb(20, 20, 15) 0px 0px 0px 1.5px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 3px, 11px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 120, 130, 140, 260. Easing: ease, ease-out, ease-in, linear. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.text, corners rounded.full.
- `chip-tertiary`: background colors.tertiary, text colors.background, corners rounded.full.
- `card`: background colors.surface, text colors.text, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.background, corners rounded.md.

## Do's and Don'ts

- A game with many keys needs help.
- Keep the tutorial one click away, show key hints on screen and add buttons for people on phones.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/dont-look-up-game?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
