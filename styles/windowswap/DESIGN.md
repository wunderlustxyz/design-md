---
version: alpha
name: WindowSwap (inspired)
description: "Approximate design tokens read from the public CSS of window-swap.com. For learning the feel; not affiliated with WindowSwap."
colors:
  primary: "#007bff"
  secondary: "#d99671"
  tertiary: "#ca7358"
  accent-4: "#265d6e"
  background: "#1b4653"
  surface: "#f5f1e3"
  surface-alt: "#12333d"
  surface-4: "#efefef"
  text: "#ffffff"
  text-2: "#f2efeb"
  text-3: "#d89770"
typography:
  body-lg:
    fontFamily: Recoleta Medium
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: Recoleta Medium
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Recoleta Medium
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Recoleta Medium
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.1
rounded:
  sm: "40px"
  md: "50px"
spacing:
  2xs: "1px"
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "13px"
  xl: "15px"
  2xl: "16px"
  3xl: "32px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  chip-tertiary:
    backgroundColor: "{colors.tertiary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  chip-accent-4:
    backgroundColor: "{colors.accent-4}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  card-alt:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  band-4:
    backgroundColor: "{colors.surface-4}"
    textColor: "{colors.surface-alt}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  text-2:
    textColor: "{colors.text-2}"
  text-3:
    textColor: "{colors.text-3}"
---

# WindowSwap

> Style notes based on the public site of **WindowSwap** (https://window-swap.com/), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with WindowSwap.

## Overview

WindowSwap is a site that opens 10-minute videos of people's windows around the world. The page bills itself as “the calmest place on the internet”. The tone is calm.

Use edge-to-edge rectangular bands with no card grid. Dark teal #1b4653 is the page base, deeper teal #12333d the gifting band, terracotta #ca7358 the survey band and buttons, peach #d89770 the promotional copy, and warm white #f2efeb the light text.

**Idea worth exploring:** A full-screen blurred window video with one pill button: 'Open a window somewhere in the world'. One idea, one button, one full-screen video. There is nothing to choose, so people relax and the calm becomes the product.

## Colors

- **primary (#007bff):** Main accent. Use it for the key action and small highlights.
- **secondary (#d99671):** Second accent, for tags, badges and supporting highlights.
- **tertiary (#ca7358):** Third accent, used sparingly.
- **accent-4 (#265d6e):** Additional accent.
- **background (#1b4653):** Main page background.
- **surface (#f5f1e3):** Alternate surface for cards, bands or panels.
- **surface-alt (#12333d):** Alternate surface for cards, bands or panels.
- **surface-4 (#efefef):** Alternate surface for cards, bands or panels.
- **text (#ffffff):** Main text color.
- **text-2 (#f2efeb):** Secondary text, for captions, meta and inverted areas.
- **text-3 (#d89770):** Secondary text, for captions, meta and inverted areas.

## Typography

- **Display:** Recoleta Regular (weights seen: 400). Used for large headings.
- **Body:** Recoleta Medium (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 10, 11, 12, 14, 16, 18, 20, 22. Line heights: 1.1, 1.5. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 1, 6, 8, 12, 13, 15, 16, 32. Build paddings and gaps from these steps instead of new values.

## Shapes

Corner radii seen on the site: 40px, 50px.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `button-primary`: background colors.primary, type typography.label-md, corners rounded.sm.
- `chip-secondary`: background colors.secondary, text colors.surface-alt, corners rounded.sm.
- `chip-tertiary`: background colors.tertiary, corners rounded.sm.
- `chip-accent-4`: background colors.accent-4, text colors.text, corners rounded.sm.
- `card`: background colors.surface, text colors.surface-alt, corners rounded.md.
- `card-alt`: background colors.surface-alt, text colors.text, corners rounded.md.
- `band-4`: background colors.surface-4, text colors.surface-alt, corners rounded.md.
- `text-2`: text colors.text-2.
- `text-3`: text colors.text-3.

## Do's and Don'ts

- A one-idea page stays clean only if you resist adding.
- Put extras, like gifts or accounts, below the first screen, which stays with one button.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/windowswap?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
