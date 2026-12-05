---
version: alpha
name: Butter (inspired)
description: "Approximate design tokens read from the public CSS of butter.video. For learning the feel; not affiliated with Butter."
colors:
  primary: "#f6d84d"
  secondary: "#1cc691"
  tertiary: "#00ffd0"
  background: "#fafafa"
  surface: "#1e1e1e"
  surface-alt: "#ededed"
  text: "#ffffff"
  text-2: "#0f0f0f"
  text-3: "#b6b6b6"
  text-4: "#ebebeb"
typography:
  headline-display:
    fontFamily: ABCDiatype
    fontSize: "108px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: ABCDiatype
    fontSize: "60px"
    fontWeight: 400
    lineHeight: 1.1
  headline-md:
    fontFamily: ABCDiatype
    fontSize: "45px"
    fontWeight: 400
    lineHeight: 1.1
  body-lg:
    fontFamily: DieGrotesk
    fontSize: "21px"
    fontWeight: 400
    lineHeight: 1.8
  body-md:
    fontFamily: DieGrotesk
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.8
  body-sm:
    fontFamily: DieGrotesk
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: DieGrotesk
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: "5px"
  md: "8px"
  lg: "16px"
  xl: "32px"
  2xl: "64px"
spacing:
  2xs: "4px"
  xs: "8px"
  sm: "10px"
  md: "12px"
  lg: "15px"
  xl: "16px"
  2xl: "30px"
  3xl: "66px"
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
    textColor: "{colors.text-2}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  text-3:
    textColor: "{colors.text-3}"
  text-4:
    textColor: "{colors.text-4}"
---

# Butter

> Style notes based on the public site of **Butter** (https://www.butter.video/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Butter.

## Overview

Butter is a browser-based video editor, described as the first video editor you can build on. It has effect blocks for motion graphics, kinetic typography, 3D and shaders. The tone is bold.

Use #FAFAFA as the page, #0F0F0F text, #EDEDED cards and footer, and #1E1E1E buttons. The hero fades vertically from #D6D6D6 to #FAFAFA. Bright saturated colors live inside the media, surrounded by generous blank space.

**Idea worth exploring:** A big-type product hero under a floating 3D keychain, with a looping client-logo strip below. The hero is made in the same look as the product, so the page proves its point before it explains it. The logo strip below adds trust at a glance.

## Colors

- **primary (#f6d84d):** Main accent. Use it for the key action and small highlights.
- **secondary (#1cc691):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#00ffd0):** Third accent, used sparingly.
- **background (#fafafa):** Main page background.
- **surface (#1e1e1e):** Alternate surface for cards, bands or panels.
- **surface-alt (#ededed):** Alternate surface for cards, bands or panels.
- **text (#ffffff):** Main text color.
- **text-2 (#0f0f0f):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#b6b6b6):** Secondary text, for captions, meta and inverted areas.
- **text-4 (#ebebeb):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** ABCDiatype (weights seen: 400). Used for large headings.
- **Body:** DieGrotesk (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 13, 14, 16, 21, 24, 45, 60, 108. Line heights: 1, 1.3, 1.4, 1.8. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 4, 8, 10, 12, 15, 16, 30, 66. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 5px, 8px, 16px, 32px, 64px.

## Motion

Durations seen (ms): 400, 500, 528, 800. Easing: ease, cubic-bezier(0.2, 0.715, 0.205, 0.99), cubic-bezier(0, 0, 0, 1), linear. Use the shortest duration for hovers and toggles, a middle one for elements coming into view and the longest for slower, larger moves. Animate transform and opacity, and honor `prefers-reduced-motion`.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text-2, type typography.body-md.
- `heading`: text colors.text-2, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.text-2, type typography.label-md, corners rounded.sm.
- `chip-secondary`: background colors.secondary, text colors.text-2, corners rounded.sm.
- `chip-tertiary`: background colors.tertiary, text colors.text-2, corners rounded.sm.
- `card`: background colors.surface, text colors.text, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text-2, corners rounded.md.
- `text-3`: text colors.text-3.
- `text-4`: text colors.text-4.

## Do's and Don'ts

- Inflated type is hard to read when small.
- Keep the blobby style for one headline and set the supporting text in a plain, high-contrast font.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/butter?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
