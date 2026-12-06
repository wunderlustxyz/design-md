---
version: alpha
name: George El Dahr (inspired)
description: "Approximate design tokens read from the public CSS of georgedo.com. For learning the feel; not affiliated with George El Dahr."
colors:
  primary: "#eedaba"
  secondary: "#edc68f"
  background: "#0b131b"
  text: "#d8d3c8"
  text-2: "#f4ecdf"
  text-3: "#bbbdbb"
  text-4: "#f0e5d3"
typography:
  headline-display:
    fontFamily: DM Sans
    fontSize: "48px"
    fontWeight: 400
    lineHeight: 1.2
  headline-lg:
    fontFamily: DM Sans
    fontSize: "35px"
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: DreamSans
    fontSize: "19px"
    fontWeight: 400
    lineHeight: 1.8
  body-sm:
    fontFamily: DreamSans
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1.8
  label-md:
    fontFamily: DreamSans
    fontSize: "9px"
    fontWeight: 400
    lineHeight: 1.2
rounded:
  md: "50px"
spacing:
  2xs: "10px"
  xs: "11px"
  sm: "12px"
  md: "13px"
  lg: "25px"
  xl: "30px"
  2xl: "48px"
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
    rounded: "{rounded.md}"
    padding: "{spacing.sm}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.background}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xs}"
  text:
    textColor: "{colors.text}"
  text-3:
    textColor: "{colors.text-3}"
  text-4:
    textColor: "{colors.text-4}"
---

# George El Dahr

> Style notes based on the public site of **George El Dahr** (https://georgedo.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-15; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with George El Dahr.

## Overview

Portfolio and service site of George El Dahr, who helps shape an idea and then designs and builds the website, app or system behind it. The experience is a journey with a scrollable 3D scene of desert, road and futuristic house, with a loading counter and a sound option.

The whole page feels like one continuous scene: a thin glowing road runs through every chapter while the sky, rocks and light change around it. Only the road and the camera stay constant.

**Idea worth exploring:** A chaptered scroll through a misty 3D landscape with a glowing road, under soft serif caps lines. Chapters named after feelings turn the pitch into a trip. People scroll through the story and meet the service on the way, so the call to talk comes after interest is built.

## Colors

- **primary (#eedaba):** Main accent. Use it for the key action and small highlights.
- **secondary (#edc68f):** Second accent, for tags, badges and supporting highlights.
- **background (#0b131b):** Main page background.
- **text (#d8d3c8):** Main text color.
- **text-2 (#f4ecdf):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#bbbdbb):** Secondary text, for captions, meta and inverted areas.
- **text-4 (#f0e5d3):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** DM Sans (weights seen: 400). Used for large headings.
- **Body:** DreamSans (weights seen: 200, 250, 350, 400). Used for running text and interface labels.

Sizes seen on the site (px): 9, 10, 11, 12, 19, 35, 48. Line heights: 1.2, 1.8. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 10, 11, 12, 13, 25, 30, 48. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgb(233, 180, 108) 0px 0px 8px 0px, rgba(233, 180, 108, 0.4) 0px 0px 20px 0px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 50px.

## Motion

Durations seen (ms): 300, 500, 650, 900. Easing: ease, cubic-bezier(0.2, 0.6, 0.2, 1). Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-2, type typography.body-md.
- `heading`: text colors.text-2, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.background, type typography.label-md, corners rounded.md.
- `chip-secondary`: background colors.secondary, text colors.background, corners rounded.md.
- `text`: text colors.text.
- `text-3`: text colors.text-3.
- `text-4`: text colors.text-4.

## Do's and Don'ts

- Give a way to skip the 3D trip.
- Respect the reduce motion setting, keep sound off until chosen, and repeat the services in plain text.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/georgedo?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
