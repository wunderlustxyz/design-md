---
version: alpha
name: General Admission (inspired)
description: "Approximate design tokens read from the public CSS of generaladmission.house. For learning the feel; not affiliated with General Admission."
colors:
  primary: "#000000"
  background: "#fefefd"
  text-2: "#d1d1d1"
typography:
  headline-display:
    fontFamily: ABCMonumentGrotesk
    fontSize: "90px"
    fontWeight: 500
    lineHeight: 0.7
    letterSpacing: -0.1em
  headline-lg:
    fontFamily: ABCMonumentGrotesk
    fontSize: "72px"
    fontWeight: 500
    lineHeight: 0.9
  headline-md:
    fontFamily: ABCMonumentGrotesk
    fontSize: "36px"
    fontWeight: 500
    lineHeight: 0.9
  body-lg:
    fontFamily: ABCMonumentGrotesk
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1
  body-md:
    fontFamily: ABCMonumentGrotesk
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1
  body-sm:
    fontFamily: ABCMonumentGrotesk
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 0.9
  label-md:
    fontFamily: ABCMonumentGrotesk
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 0.7
spacing:
  2xs: "4px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "32px"
  xl: "36px"
  2xl: "62px"
  3xl: "124px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  heading:
    textColor: "{colors.primary}"
    typography: "{typography.headline-display}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.background}"
    typography: "{typography.label-md}"
    padding: "{spacing.sm}"
  text-2:
    textColor: "{colors.text-2}"
omitted:
  - rounded
---

# General Admission

> Style notes based on the public site of **General Admission** (https://www.generaladmission.house/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with General Admission.

## Overview

General Admission (G.A.House) is a contemporary art gallery and cultural platform in Ybor City, Tampa, that presents exhibitions and sells works, editions, books and apparel. The tone is sober and bold.

Use warm white #fefefd, black type, pale grey ghost text and small full-colour images. Keep large empty gaps, irregular overlaps and square corners. No card borders, shadows or rounded media.

**Idea worth exploring:** A white canvas scattered with tiny artwork thumbnails and a huge wordmark pinned to the bottom edge. Small images on a blank canvas read like works hung on a gallery wall, and the huge wordmark anchors the page so the scatter feels planned.

## Colors

- **primary (#000000):** The palette has no separate accent, so the strong text color doubles as the primary.
- **background (#fefefd):** Main page background.
- **text-2 (#d1d1d1):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** ABCMonumentGrotesk (weights seen: 500). Used for large headings.
- **Body:** ABCMonumentGrotesk (weights seen: 500). Used for running text and interface labels.

Sizes seen on the site (px): 12, 14, 16, 20, 24, 36, 72, 90. Line heights: 0.7, 0.9, 1. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 8, 12, 16, 32, 36, 62, 124. Build paddings and gaps from these steps instead of new values.

## Motion

Durations seen (ms): 350, 450, 700. Easing: ease, cubic-bezier(0.25, 0.46, 0.45, 0.9), cubic-bezier(0.23, 1, 0.32, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.primary, type typography.body-md.
- `heading`: text colors.primary, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md.
- `text-2`: text colors.text-2.

## Do's and Don'ts

- Scattered thumbnails make poor navigation.
- Keep a plain index of works, and keep text away from the image field so words stay easy to read.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/general-admission?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
