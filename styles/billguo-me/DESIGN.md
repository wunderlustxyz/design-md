---
version: alpha
name: billguo.me (inspired)
description: "Approximate design tokens read from the public CSS of billguo.me. For learning the feel; not affiliated with billguo.me."
colors:
  primary: "#746960"
  background: "#f5f0e8"
  surface: "#e1dcd5"
  text-2: "#606060"
typography:
  headline-display:
    fontFamily: Exposure VAR
    fontSize: "96px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: Exposure VAR
    fontSize: "72px"
    fontWeight: 400
    lineHeight: 1.1
  headline-md:
    fontFamily: Exposure VAR
    fontSize: "54px"
    fontWeight: 400
    lineHeight: 1.1
  body-md:
    fontFamily: "Söhne"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: "Söhne"
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: "Söhne"
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1
  label-mono:
    fontFamily: Departure Mono
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1.4
spacing:
  2xs: "2px"
  xs: "5px"
  sm: "8px"
  md: "12px"
  lg: "14px"
  xl: "16px"
  2xl: "24px"
  3xl: "27px"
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
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    padding: "{spacing.md}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-2}"
    padding: "{spacing.2xl}"
omitted:
  - rounded
---

# billguo.me

> Style notes based on the public site of **billguo.me** (https://billguo.me/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with billguo.me.

## Overview

Portfolio of Bill Guo, a visual and interaction designer (CMU), built around postage stamps as its central motif. It shows projects such as Kensho, New Craft Society, Design Hero and Lunar Gala. The tone is warm and playful.

Warm cream paper #f5f0e8, dark brown-grey serif headings, muted brown #746960 body, faint mono labels and a small stamp emblem. Fine grain and paper fibers cover the surface; preserve the large empty area between the tiny top text and the lower stamp collage.

**Idea worth exploring:** Postage stamps as the interface: tilted, layered stamps under a serif 'Making brand systems' line. The postage stamp gives every project the same frame. The set reads as a collection, and a visitor learns the idea once, then browses by look.

## Colors

- **primary (#746960):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#f5f0e8):** Main page background.
- **surface (#e1dcd5):** Alternate surface for cards, bands or panels.
- **text-2 (#606060):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Exposure VAR (weights seen: 400). Used for large headings.
- **Body:** Söhne (weights seen: 400). Used for running text and interface labels.
- **Mono:** Departure Mono (weights seen: 400). Used for small metadata.

Sizes seen on the site (px): 9, 11, 12, 14, 28, 54, 72, 96. Line heights: 1, 1.2, 1.4, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 2, 5, 8, 12, 14, 16, 24, 27. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `lab(30.168 0 -0.00000596046 / 0.1) 0px 16px 36px 0px, lab(30.168 0 -0.00000596046 / 0.09) 0px 65px 65px 0px, lab(30.168 0 -0.00000596046 / 0.05) 0px 146px 87px 0px, lab(30.168 0 -0.00000596046 / 0.01) 0px 259px 104px 0px`
- `color(srgb 0.188235 0.121569 0.0784314 / 0.18) 0px -1.5px 4.4px -4px, color(srgb 0.188235 0.121569 0.0784314 / 0.12) 0px -10px 22px -6px`
- `oklch(0.398 0 0 / 0.14) 0px -1px 6px 0px inset`

Use them for raised cards or floating controls, and keep everything else flat.

## Motion

Durations seen (ms): 150, 160, 180, 400. Easing: ease, cubic-bezier(0.2, 0.6, 0.2, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-2, type typography.body-md.
- `heading`: text colors.text-2, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md.
- `card`: background colors.surface, text colors.text-2.

## Do's and Don'ts

- A strong concept must not hide the work.
- Keep each project one click away with a readable title: the stamp is the packaging, not the content.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/billguo-me?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
