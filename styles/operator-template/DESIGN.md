---
version: alpha
name: Operator Template (inspired)
description: "Approximate design tokens read from the public CSS of operator-template.framer.website. For learning the feel; not affiliated with Operator Template."
colors:
  primary: "#0000ee"
  secondary: "#db4f4f"
  background: "#121212"
  surface: "#f9f9f9"
  text: "#b7b7b7"
typography:
  headline-display:
    fontFamily: Inter Tight
    fontSize: "136px"
    fontWeight: 500
    lineHeight: 1.2
  headline-lg:
    fontFamily: Inter Tight
    fontSize: "80px"
    fontWeight: 500
    lineHeight: 1.3
  headline-md:
    fontFamily: Inter Tight
    fontSize: "32px"
    fontWeight: 500
    lineHeight: 1.3
  body-lg:
    fontFamily: Inter Display
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.2
  body-md:
    fontFamily: Inter Display
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: Inter Display
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.2
rounded:
  sm: "6px"
  md: "10px"
  lg: "100px"
  full: "9999px"
spacing:
  2xs: "5px"
  xs: "6px"
  sm: "9px"
  md: "10px"
  lg: "15px"
  xl: "20px"
  2xl: "30px"
  3xl: "70px"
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
    textColor: "{colors.surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.md}"
  chip-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.background}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.background}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
---

# Operator Template

> Style notes based on the public site of **Operator Template** (https://operator-template.framer.website), made by its own team. Wunderlust read the tokens from the live CSS on 2026-11-08; values are approximate. Learn the feel and build with your own brand, text and images. Not affiliated with Operator Template.

## Overview

Operator Template is a portfolio template for Framer, described as playful, built with grid systems, custom code components and decorative elements.

Use a near-black #121212 background, off-white type, restrained red accents and a light footer. Condensed uppercase display type contrasts with small clean sans-serif copy.

**Idea worth exploring:** A halftone grid of square dots under a condensed headline, then red-and-black project blocks. A grid of square dots gives the page a strong, repeatable pattern, so a plain portfolio looks designed with little custom work.

## Colors

- **primary (#0000ee):** Main accent. Use it for the key action and small highlights.
- **secondary (#db4f4f):** Second accent, for tags, badges and supporting highlights.
- **background (#121212):** Main page background.
- **surface (#f9f9f9):** Alternate surface for cards, bands or panels.
- **text (#b7b7b7):** Main text color.

## Typography

- **Display:** Inter Tight (weights seen: 500). Used for large headings.
- **Body:** Inter Display (weights seen: 400). Used for running text and interface labels.

Sizes seen on the site (px): 15, 17, 25, 32, 80, 136. Line heights: 1.2. Large headings sit tight; running text gets the most open line height.

These fonts may be commercial. Use them only with a license, or pick a close free alternative with similar proportions.

## Layout & Spacing

Spacing steps measured on the site (px): 5, 6, 9, 10, 15, 20, 30, 70. Build paddings and gaps from these steps instead of new values.

## Elevation & Depth

Shadows measured on the site:

- `rgba(0, 0, 0, 0.26) 0px 0.636953px 1.14652px -1.125px, rgba(0, 0, 0, 0.24) 0px 1.9316px 3.47689px -2.25px, rgba(0, 0, 0, 0.192) 0px 5.10612px 9.19102px -3.375px, rgba(0, 0, 0, 0.03) 0px 16px 28.8px -4.5px`

Use them for raised cards or floating controls, and keep everything else flat.

## Shapes

Corner radii seen on the site: 6px, 10px, 100px, fully round (pills and circles). Pills and circles use the `full` token.

## Components

Starter components built only from the tokens above. Text pairs meet WCAG AA contrast.

- `page`: background colors.background, text colors.text, type typography.body-md.
- `heading`: text colors.text, type typography.headline-display.
- `button-primary`: background colors.primary, text colors.surface, type typography.label-md, corners rounded.full.
- `chip-secondary`: background colors.secondary, text colors.background, corners rounded.full.
- `card`: background colors.surface, text colors.background, corners rounded.md.

## Do's and Don'ts

- Template demo content is not yours.
- Replace every project, year and client number, and recheck each code component after Framer updates.
- Do use your own content, logos and images. These notes describe a feel, not assets to copy.
- Do keep the primary color for the main action on each screen.
- Don't add colors outside this palette without a reason.

Found on Wunderlust: https://wunderlust.xyz/r/operator-template?utm_source=github&utm_campaign=guerrilla-design-md. More styles and the full Build Kit for this site are free on Wunderlust with a login.
