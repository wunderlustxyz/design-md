---
version: alpha
name: Twomuch Studio (inspired)
description: "Approximate design tokens read from the public CSS of twomuch.studio. For learning the feel; not affiliated with Twomuch Studio."
colors:
  primary: "#e2ff70"
  secondary: "#68340e"
  background: "#e6e6e6"
  surface: "#f4f4f4"
  surface-alt: "#ffffff"
  surface-4: "#d9d9d9"
  text: "#000000"
typography:
  body-lg:
    fontFamily: ABCMonumentGrotesk
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.3
  body-md:
    fontFamily: ABCMonumentGrotesk
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.3
  body-sm:
    fontFamily: ABCMonumentGrotesk
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 1.1
  label-md:
    fontFamily: ABCMonumentGrotesk
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 0.9
rounded:
  md: "4px"
  full: "9999px"
spacing:
  xs: "1px"
  sm: "2px"
  md: "4px"
  lg: "6px"
  xl: "8px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.text}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.xl}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.full}"
    padding: "{spacing.xl}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
---

# Twomuch Studio

> Style notes based on the public site of **Twomuch Studio** (https://twomuch.studio), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Twomuch Studio.

## Overview

Website of Twomuch.Studio, a studio focused on everything digital, with a grid of about 50 projects. The tone is playful.

Use a clean white canvas with oversized cut-out objects crossing every edge. Mix chrome, translucent glass, pale clay, printed paper, black discs, neon yellow-green plastic and orange fabric. Keep the central white sculpture behind the small flat navigation bar. No conventional hero heading, card grid or footer appears in the closed landing view.

**Idea worth exploring:** A pile of 3D objects (clay forms, race cars, pills) that shifts and tumbles under a small menu. A pile of mixed objects shows range at once, and the small menu holds still while the pile moves, so visitors always have a fixed place to act.

## Colors

- **primary (#e2ff70):** Main accent. Use it for the key action and small highlights.
- **secondary (#68340e):** Second accent, for tags, badges and supporting highlights.
- **background (#e6e6e6):** Main page background.
- **surface (#f4f4f4):** Alternate surface for cards, bands or panels.
- **surface-alt (#ffffff):** Alternate surface for cards, bands or panels.
- **surface-4 (#d9d9d9):** Alternate surface for cards, bands or panels.
- **text (#000000):** Main text color.

## Typography

- **Display:** Business (weights seen: 500). Used for large headings.
- **Body:** ABCMonumentGrotesk (weights seen: 500). Used for running text and interface labels.

Sizes seen on the site (px): 12, 14, 16, 18, 20. Line heights: 0.9, 1, 1.1, 1.3. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 1, 2, 4, 6, 8. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 4px, fully round (pills and circles). Pills and circles use the `full` token.

## Motion

Durations seen (ms): 200, 300, 500. Easing: ease, cubic-bezier(0.4, 0, 0.2, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `button-primary`: background colors.primary, text colors.text, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.surface-alt, corners rounded.full.
- `card`: background colors.surface, text colors.text, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.text, corners rounded.md.

## Do's and Don'ts

- A long grid needs a loading plan.
- Show a blurred preview in each tile so no box sits empty while the image arrives.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/twomuch-studio?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
