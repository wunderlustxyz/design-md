---
version: alpha
name: Pangram Pangram Foundry (inspired)
description: "Approximate design tokens read from the public CSS of pangrampangram.com. For learning the feel; not affiliated with Pangram Pangram Foundry."
colors:
  primary: "#ff2f00"
  secondary: "#bfe0ff"
  background: "#ededed"
  text: "#000000"
  text-2: "#666666"
  text-3: "#fafafa"
typography:
  headline-display:
    fontFamily: neue-york-normal-bold
    fontSize: "121px"
    fontWeight: 700
    lineHeight: 1
  headline-lg:
    fontFamily: neue-york-normal-bold
    fontSize: "103px"
    fontWeight: 700
    lineHeight: 1.1
  headline-md:
    fontFamily: neue-york-normal-bold
    fontSize: "29px"
    fontWeight: 700
    lineHeight: 1.1
  body-lg:
    fontFamily: Neue Montreal
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: Neue Montreal
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
  body-sm:
    fontFamily: Neue Montreal
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: Neue Montreal
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1
rounded:
  md: "20px"
  full: "9999px"
spacing:
  2xs: "4px"
  xs: "8px"
  sm: "12px"
  md: "15px"
  lg: "23px"
  xl: "26px"
  2xl: "31px"
  3xl: "90px"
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
    padding: "{spacing.xs}"
  text-2:
    textColor: "{colors.text-2}"
  text-3:
    textColor: "{colors.text-3}"
---

# Pangram Pangram Foundry

> Style notes based on the public site of **Pangram Pangram Foundry** (https://pangrampangram.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-14; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Pangram Pangram Foundry.

## Overview

Each family gets a large banner with its own illustration (Altera has drawn heads surrounded by "Aa") and a "Try for Free" button. Further down, every font sits in a card with its number of styles and a pangram sentence set in that font. The tone is bold.

Off-white background, black interface text, generous outer margins and rounded rectangular media. Pair compact grotesque navigation and labels with oversized specimen type in changing serif and sans faces.

**Idea worth exploring:** Show each font in a pangram sentence set in itself, with its style count beside it. Each font appears in a sentence set in itself, with its style count beside it, so a designer judges the look and the range of a typeface at a glance.

## Colors

- **primary (#ff2f00):** Main accent. Use it for the key action and small highlights.
- **secondary (#bfe0ff):** Second accent, for tags, badges and supporting highlights.
- **background (#ededed):** Main page background.
- **text (#000000):** Main text color.
- **text-2 (#666666):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#fafafa):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** neue-york-normal-bold (weights seen: 700). Used for large headings.
- **Body:** Neue Montreal (weights seen: 400, 530, 600, 700). Used for running text and interface labels.

Sizes seen on the site (px): 12, 14, 18, 20, 22, 29, 103, 121. Line heights: 1, 1.1, 1.2, 1.3. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 8, 12, 15, 23, 26, 31, 90. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(63, 63, 68, 0.4) 0px 4px 10px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 20px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 100, 200, 500, 750. Easing: ease, cubic-bezier(0.22, 1, 0.36, 1), ease-out, linear. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.text, corners rounded.full.
- `text-2`: text colors.text-2.
- `text-3`: text colors.text-3.

## Do's and Don'ts

- Full-width photo banners are heavy.
- Load each one as people scroll and keep the font name as real text, so the page stays fast and searchable.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/pangram-pangram?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
