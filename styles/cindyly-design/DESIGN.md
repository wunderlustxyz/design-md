---
version: alpha
name: cindyly.design (inspired)
description: "Approximate design tokens read from the public CSS of cindyly.design. For learning the feel; not affiliated with cindyly.design."
colors:
  primary: "#b8d8e8"
  secondary: "#c8d9f0"
  tertiary: "#ff5f57"
  background: "#fafafa"
  text: "#8a8a8a"
  text-2: "#b5b5b5"
  text-3: "#666666"
  text-4: "#2d2d2d"
  text-5: "#1e1a15"
typography:
  headline-display:
    fontFamily: DM Sans
    fontSize: "110px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.1em
  body-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.7
  body-sm:
    fontFamily: Inter
    fontSize: "11px"
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: "11px"
    fontWeight: 500
    lineHeight: 1
  label-mono:
    fontFamily: DM Mono
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  sm: "4px"
  md: "6px"
  lg: "10px"
  xl: "22px"
  full: "9999px"
spacing:
  2xs: "3px"
  xs: "5px"
  sm: "8px"
  md: "12px"
  lg: "14px"
  xl: "16px"
  2xl: "24px"
  3xl: "48px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text-5}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.text-5}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text-5}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text-5}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.text-5}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  text:
    textColor: "{colors.text}"
  text-2:
    textColor: "{colors.text-2}"
  text-3:
    textColor: "{colors.text-3}"
  text-4:
    textColor: "{colors.text-4}"
---

# cindyly.design

> Style notes based on the public site of **cindyly.design** (https://cindyly.design/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with cindyly.design.

## Overview

Portfolio of Cindy Ly, a product designer, with an interactive Tamagotchi-style virtual pet concept (“FEED ME”). The sections are named works, quests and profile. The tone is playful.

Use an off-white paper field, a faint square grid fading toward the edges, charcoal text and a subtle moving grain overlay. The hero combines glossy blue and pearl plastic, soft pink buttons, silver hardware and a tiny blue aquarium with a pixel fish.

**Idea worth exploring:** A Tamagotchi hero that opens into a desk of project cards, with a dock of works, quests, profile. A pet that asks for food makes people act before they read about the work. The dock of works, quests and profile keeps the usual portfolio parts easy to find.

## Colors

- **primary (#b8d8e8):** Main accent. Use it for the key action and small highlights.
- **secondary (#c8d9f0):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#ff5f57):** Third accent, used sparingly.
- **background (#fafafa):** Main page background.
- **text (#8a8a8a):** Main text color.
- **text-2 (#b5b5b5):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#666666):** Secondary text, for captions, meta and inverted areas.
- **text-4 (#2d2d2d):** Secondary text, for captions, meta and inverted areas.
- **text-5 (#1e1a15):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** DM Sans (weights seen: 400, 500). Used for large headings.
- **Body:** Inter (weights seen: 500). Used for running text and interface labels.
- **Mono:** DM Mono (weights seen: 300, 400, 500). Used for small metadata.

Sizes seen on the site (px): 11, 12, 13, 14, 16, 110. Line heights: 1, 1.3, 1.5, 1.7. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 3, 5, 8, 12, 14, 16, 24, 48. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.15) 0px 0px 0px 0.5px inset`
- `rgba(255, 255, 255, 0.85) 1px 1px 0px 0px inset, rgba(255, 255, 255, 0.25) -1px -1px 0px 0px inset, rgba(255, 255, 255, 0.9) 0px 12px 20px -14px inset, rgba(40, 70, 120, 0.22) 0px -12px 20px -14px inset, rgba(40, 70, 120, 0.14) 0px 10px 30px 0px`
- `rgba(226, 138, 171, 0.16) 0px 0px 0px 0.5px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 4px, 6px, 10px, 22px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 70, 160, 200, 800. Easing: ease, cubic-bezier(0.22, 1, 0.36, 1), cubic-bezier(0.2, 0.9, 0.3, 1.2). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-5, type typography.body-md.
- `heading`: text colors.text-5, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text-5, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.text-5, corners rounded.full.
- `chip-tertiary`: background colors.tertiary, text colors.text-5, corners rounded.full.
- `text`: text colors.text.
- `text-2`: text colors.text-2.
- `text-3`: text colors.text-3.
- `text-4`: text colors.text-4.

## Do's and Don'ts

- A pet has states: hungry, fed, away.
- Keep its logic small, or you spend more time on the pet than on your case studies.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/cindyly-design?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
