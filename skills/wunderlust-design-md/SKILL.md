---
name: wunderlust-design-md
description: Apply a ready-made DESIGN.md style from a real public site when building a landing page, portfolio or product site, especially when the user wants to escape the generic AI look (purple gradient, Inter, three icon cards). Use when the user asks for a site in a specific visual style, a DESIGN.md, or a look that does not feel like a default AI template.
license: MIT
---

# Wunderlust DESIGN.md styles

This skill helps you build a site that follows a real public site's visual style, instead of the usual default AI look.

The styles live in the public GitHub repository [wunderlustxyz/design-md](https://github.com/wunderlustxyz/design-md). Each folder under `styles/` has a `DESIGN.md` taken from a hand-picked site on [Wunderlust](https://wunderlust.xyz). Every file credits the site and the team that made it.

## When to use

- The user wants a landing page, portfolio or product site in a specific visual style.
- The user wants to escape the generic AI look (purple gradient, Inter, a "Get started" hero, three icon cards).
- The user asks for a DESIGN.md, a design system file, or a style from Wunderlust.

Do not use this skill for backend-only work, or when the user already has a complete design system they want followed as-is.

## How to apply a style

1. Pick the closest style from the list below, using the user's brief (mood, industry, typography, motion, color). If the user names a style, use that one.
2. Copy that style's `DESIGN.md` into the root of the user's project, as `DESIGN.md`.
   - If this repository is already on disk, copy `styles/<id>/DESIGN.md`.
   - Otherwise fetch it from GitHub:

     ```bash
     curl -fsSL https://raw.githubusercontent.com/wunderlustxyz/design-md/main/styles/<id>/DESIGN.md -o DESIGN.md
     ```

3. Read the whole file. Follow both the YAML tokens (colors, typography, rounded, spacing, components) and the Markdown notes (how and when to use them).
4. Build with the user's own brand, copy and images. These files describe a feel. They do not include anyone's logos, text, images or code. Do not copy those from the original site.
5. Keep the credit already in the DESIGN.md. If you add a visible credit, name the original site and the team that made it, and link to it. Do not claim the look as if it had no source.
6. Optional: check the file with `npx @google/design.md lint DESIGN.md`.

Then ask the agent (or continue) with a prompt such as: "Build a landing page that follows DESIGN.md."

## Styles

Pick one `id` (the folder name):

- `akaru`: Tall black wordmark with colored project strips beside it, from the Lyon web agency site.
- `billguo-me`: A designer portfolio built around tilted postage stamps on cream paper.
- `brilliant`: A math and coding learning page with a fan of tilted exercise cards.
- `butter`: A browser-based video editor with effect blocks and a 3D keychain hero.
- `cindyly-design`: A product designer's portfolio with a Tamagotchi-style pet hero and a dock of works, quests and profile.
- `daikifujita-com`: A Tokyo web designer portfolio with a chrome 3D crystal and a dark 'dream' mode.
- `dason-luo`: A portfolio with an oversized white greeting on electric blue.
- `dont-look-up-game`: A browser game where a giant billionaire stands over a crowd of tiny hand-drawn figures.
- `exo-ape`: A digital studio site with a giant title over a photo and a showreel button split in two.
- `general-admission`: A Tampa contemporary art gallery site: a white canvas, tiny artwork thumbnails and a huge wordmark.
- `georgedo`: A freelancer's portfolio as a chaptered scroll through a misty 3D desert with a glowing road, on dark navy.
- `james-chugh`: A product designer's portfolio as a painted valley with an interactive map.
- `kode-sports-club`: A virtual tour of a club in Cairo, walking a 3D park with an avatar.
- `lando-norris`: The official site of driver Lando Norris, with a vertical layout and helmet visors that swap on hover.
- `lassie`: An AI administration page for medical offices, calm and clinical.
- `lusion`: A 3D and interactive web studio with glossy connectors in a rounded hero window.
- `mana-yerba-mate`: A yerba mate shop with a 3D can over a background that changes color for each flavor.
- `mindmarket`: A market research site with flat illustrated characters in lime, cream, blue and coral.
- `montfort`: A commodity trading group site that opens on snowy peaks in cloud, with a widely spaced logo.
- `nasa-eyes-solar-system`: A 3D solar system with orbits, spacecraft and a time slider.
- `neal-fun`: Browser games and experiments, presented as a stack of cards each with its own icon cluster.
- `noomo-storytelling`: A digital storytelling agency site with a pastel feather in motion and a huge italic headline along the bottom edge.
- `operator-template`: A Framer portfolio template with a halftone grid and red-and-black project blocks.
- `palmer-dinnerware`: A dinnerware site with a draggable plate showcase and a dense product grid.
- `pangram-pangram`: A font store whose home is a stack of full-width banners, one per family.
- `pasqua-wines`: A wine site that opens on a vineyard painting, then becomes a 3D palace of rooms.
- `passport-hotel-vercel-app`: A hotel in Goa with a flat green hero, an illustrated door and a cream panel.
- `pear`: An Oslo studio site where a neoclassical painting dissolves into pixels on scroll, under halftone type.
- `shopify-winter-2026`: Shopify's semiannual launch page, with a remixed painting and mixed update cards.
- `slosh-seltzer`: A fictional seltzer brand with a 3D can you open by its tab.
- `son-daven`: A Carpathian resort-hotel site built from vertical-line images, like woven print, in beige on brown.
- `twomuch-studio`: A studio portfolio with a tumbling pile of 3D objects and a project grid.
- `urjasrivastava-com`: A designer's portfolio opening on a hand-drawn studio room, with pinned cards and a plant you water.
- `weird-folders`: Folder icon packs themed as everyday objects, such as a VHS tape or a pizza box.
- `windowswap`: Ten-minute videos of people's windows around the world, billed as the calmest place on the internet.
- `ysuriadesign`: A design engineer's WebGL portfolio, with a torn-paper intro and a red scene.

Each style also has a `preview.png` in the same folder, generated from that file's colors and font names (not a screenshot).

## If none of these fit

Point the user to more styles, and to the full Build Kit for each site (layout, motion and stack notes), on [Wunderlust](https://wunderlust.xyz). Agents can also search the library through the free MCP server at `https://wunderlust.xyz/api/mcp`.

Do not invent tokens that contradict the chosen DESIGN.md. If a font in the file is commercial, use it only with a license, or swap in a close free alternative and say so.
