# DESIGN.md styles from Wunderlust

Ready-to-use [DESIGN.md](https://github.com/google-labs-code/design.md) files for coding agents, based on hand-picked sites from [Wunderlust](https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md).

Each file describes the visual style of a real public site: colors, fonts, type sizes, spacing, corner radii, motion timing and a few starter components. Drop one into your project and your agent builds in that style instead of the usual default look.

## What is DESIGN.md?

DESIGN.md is an open format, started by Google Labs, for describing a design system in one plain-text file. It has two parts:

- **YAML tokens** at the top, with exact values (`colors`, `typography`, `rounded`, `spacing`, `components`).
- **Markdown notes** below, explaining how and when to use them.

Agents read both. The tokens give exact values, and the notes give the intent behind them.

## How to use one

1. Pick a style below and copy its `DESIGN.md` into the root of your project.
2. Ask your agent:

   > Build a landing page that follows DESIGN.md.

This works with Claude Code, Cursor, Codex and any agent that reads project files. You can also mention the file directly (for example `@DESIGN.md` in Cursor) or point to it from your `AGENTS.md` or `CLAUDE.md`.

Use the style with your own brand, copy and images. These files describe a feel; they do not include anyone's logos, text, images or code.

To check a file against the spec:

```bash
npx @google/design.md lint DESIGN.md
```

## Styles

### Software and AI products

| Preview | Style |
|---|---|
| <a href="styles/butter/DESIGN.md"><img src="styles/butter/preview.png" width="320" alt="Butter palette and type preview"></a> | **[Butter](styles/butter/DESIGN.md)**<br>Browser-based video editor with effect blocks.<br>Fonts: ABCDiatype + DieGrotesk<br>Site: [butter.video](https://www.butter.video/) · [Wunderlust card](https://wunderlust.xyz/r/butter?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/lassie/DESIGN.md"><img src="styles/lassie/preview.png" width="320" alt="Lassie palette and type preview"></a> | **[Lassie](styles/lassie/DESIGN.md)**<br>AI administration page for medical offices.<br>Fonts: abcMarist + dmSans<br>Site: [lassie.ai](https://www.lassie.ai) · [Wunderlust card](https://wunderlust.xyz/r/lassie?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/shopify-winter-2026/DESIGN.md"><img src="styles/shopify-winter-2026/preview.png" width="320" alt="Shopify Winter 2026 palette and type preview"></a> | **[Shopify Winter 2026](styles/shopify-winter-2026/DESIGN.md)**<br>Shopify's semiannual launch page with section navigation and mixed cards.<br>Fonts: NeueMontreal + Inter<br>Site: [shopify.com](https://www.shopify.com/editions/winter2026) · [Wunderlust card](https://wunderlust.xyz/r/shopify-winter-2026?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/operator-template/DESIGN.md"><img src="styles/operator-template/preview.png" width="320" alt="Operator Template palette and type preview"></a> | **[Operator Template](styles/operator-template/DESIGN.md)**<br>Framer portfolio template with a grid, an archive section and code components.<br>Fonts: Inter Tight + Inter Display<br>Site: [operator-template.framer.website](https://operator-template.framer.website) · [Wunderlust card](https://wunderlust.xyz/r/operator-template?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/mindmarket/DESIGN.md"><img src="styles/mindmarket/preview.png" width="320" alt="MindMarket palette and type preview"></a> | **[MindMarket](styles/mindmarket/DESIGN.md)**<br>Qualitative market research site with flat illustrated characters in lime green, cream, blue and coral.<br>Fonts: Inter<br>Site: [mindmarket.com](https://mindmarket.com/) · [Wunderlust card](https://wunderlust.xyz/r/mindmarket?utm_source=github&utm_campaign=guerrilla-design-md) |

### Brand guides

| Preview | Style |
|---|---|

### Shops and products

| Preview | Style |
|---|---|
| <a href="styles/pangram-pangram/DESIGN.md"><img src="styles/pangram-pangram/preview.png" width="320" alt="Pangram Pangram Foundry palette and type preview"></a> | **[Pangram Pangram Foundry](styles/pangram-pangram/DESIGN.md)**<br>Font store whose home is a stack of full-width banners, one per family, with the typeface as the star.<br>Fonts: neue-york-normal-bold + Neue Montreal<br>Site: [pangrampangram.com](https://pangrampangram.com/) · [Wunderlust card](https://wunderlust.xyz/r/pangram-pangram?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/palmer-dinnerware/DESIGN.md"><img src="styles/palmer-dinnerware/preview.png" width="320" alt="Palmer palette and type preview"></a> | **[Palmer](styles/palmer-dinnerware/DESIGN.md)**<br>Dinnerware site with a draggable showcase and a dense product grid.<br>Fonts: Arial + TWK Lausanne<br>Site: [palmer-dinnerware.com](https://palmer-dinnerware.com) · [Wunderlust card](https://wunderlust.xyz/r/palmer-dinnerware?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/weird-folders/DESIGN.md"><img src="styles/weird-folders/preview.png" width="320" alt="Weird Folders palette and type preview"></a> | **[Weird Folders](styles/weird-folders/DESIGN.md)**<br>Folder icon packs for Mac and PC.<br>Fonts: Fraunces + Inter Tight<br>Site: [weirdfolders.com](https://weirdfolders.com) · [Wunderlust card](https://wunderlust.xyz/r/weird-folders?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/mana-yerba-mate/DESIGN.md"><img src="styles/mana-yerba-mate/preview.png" width="320" alt="Mana Yerba Mate palette and type preview"></a> | **[Mana Yerba Mate](styles/mana-yerba-mate/DESIGN.md)**<br>Shop for a yerba mate drink with a 3D can turning over a background that changes color for each flavor.<br>Fonts: Neue Montreal 2020<br>Site: [en.manayerbamate.com](https://en.manayerbamate.com/) · [Wunderlust card](https://wunderlust.xyz/r/mana-yerba-mate?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/slosh-seltzer/DESIGN.md"><img src="styles/slosh-seltzer/preview.png" width="320" alt="Slosh Seltzer palette and type preview"></a> | **[Slosh Seltzer](styles/slosh-seltzer/DESIGN.md)**<br>Fictional seltzer brand with a 3D can you open by its tab before scrolling the page.<br>Fonts: steelfish-eb + FKGrotesk<br>Site: [sloshseltzer.com](https://sloshseltzer.com/) · [Wunderlust card](https://wunderlust.xyz/r/slosh-seltzer?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/pasqua-wines/DESIGN.md"><img src="styles/pasqua-wines/preview.png" width="320" alt="Pasqua Wines palette and type preview"></a> | **[Pasqua Wines](styles/pasqua-wines/DESIGN.md)**<br>Wine site that opens on a vineyard painting, then becomes a 3D palace whose rooms you cross by dragging.<br>Fonts: Wulkan Display + Acid Grotesk<br>Site: [pasqua.it](https://pasqua.it/) · [Wunderlust card](https://wunderlust.xyz/r/pasqua-wines?utm_source=github&utm_campaign=guerrilla-design-md) |

### Learning, science and finance

| Preview | Style |
|---|---|
| <a href="styles/brilliant/DESIGN.md"><img src="styles/brilliant/preview.png" width="320" alt="Brilliant palette and type preview"></a> | **[Brilliant](styles/brilliant/DESIGN.md)**<br>A math and coding learning page with a fan of exercise cards.<br>Fonts: CoFo Robert + CoFo Brilliant<br>Site: [brilliant.org](https://brilliant.org/) · [Wunderlust card](https://wunderlust.xyz/r/brilliant?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/nasa-eyes-solar-system/DESIGN.md"><img src="styles/nasa-eyes-solar-system/preview.png" width="320" alt="NASA Eyes on the Solar System palette and type preview"></a> | **[NASA Eyes on the Solar System](styles/nasa-eyes-solar-system/DESIGN.md)**<br>A 3D solar system with orbits, spacecraft, and time controls.<br>Fonts: Inter + Metropolis<br>Site: [eyes.nasa.gov](https://eyes.nasa.gov/apps/solar-system/) · [Wunderlust card](https://wunderlust.xyz/r/nasa-eyes-solar-system?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/montfort/DESIGN.md"><img src="styles/montfort/preview.png" width="320" alt="Montfort palette and type preview"></a> | **[Montfort](styles/montfort/DESIGN.md)**<br>Commodity trading group site that opens on snowy peaks in cloud, with a widely spaced logo.<br>Fonts: Josefin Sans + Century Gothic<br>Site: [mont-fort.com](https://mont-fort.com/) · [Wunderlust card](https://wunderlust.xyz/r/montfort?utm_source=github&utm_campaign=guerrilla-design-md) |

### Games and play

| Preview | Style |
|---|---|
| <a href="styles/dont-look-up-game/DESIGN.md"><img src="styles/dont-look-up-game/preview.png" width="320" alt="Don't Look Up palette and type preview"></a> | **[Don't Look Up](styles/dont-look-up-game/DESIGN.md)**<br>Browser game where you are a giant billionaire distracting a crowd of tiny hand-drawn figures.<br>Fonts: Marsipan + Nunito<br>Site: [dontlookup.app](https://www.dontlookup.app/) · [Wunderlust card](https://wunderlust.xyz/r/dont-look-up-game?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/neal-fun/DESIGN.md"><img src="styles/neal-fun/preview.png" width="320" alt="Neal.fun palette and type preview"></a> | **[Neal.fun](styles/neal-fun/DESIGN.md)**<br>Browser games and experiments by Neal Agarwal.<br>Fonts: RobotoLight + Open Sans<br>Site: [neal.fun](https://neal.fun/) · [Wunderlust card](https://wunderlust.xyz/r/neal-fun?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/windowswap/DESIGN.md"><img src="styles/windowswap/preview.png" width="320" alt="WindowSwap palette and type preview"></a> | **[WindowSwap](styles/windowswap/DESIGN.md)**<br>10-minute videos of people's windows around the world.<br>Fonts: Recoleta Regular + Recoleta Medium<br>Site: [window-swap.com](https://window-swap.com/) · [Wunderlust card](https://wunderlust.xyz/r/windowswap?utm_source=github&utm_campaign=guerrilla-design-md) |

### Travel and sports

| Preview | Style |
|---|---|
| <a href="styles/passport-hotel-vercel-app/DESIGN.md"><img src="styles/passport-hotel-vercel-app/preview.png" width="320" alt="Passport Hotel palette and type preview"></a> | **[Passport Hotel](styles/passport-hotel-vercel-app/DESIGN.md)**<br>The Passport Hotel site, in Goa, with a green hero, an illustrated door and a cream panel.<br>Fonts: Domine + BDO Grotesk<br>Site: [passport-hotel.vercel.app](https://passport-hotel.vercel.app/) · [Wunderlust card](https://wunderlust.xyz/r/passport-hotel-vercel-app?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/son-daven/DESIGN.md"><img src="styles/son-daven/preview.png" width="320" alt="Son Daven palette and type preview"></a> | **[Son Daven](styles/son-daven/DESIGN.md)**<br>Carpathian resort-hotel site built from vertical-line images, like woven print, in beige on brown.<br>Fonts: KTF Metro Roman + KTF Metro Blueline<br>Site: [sondaven.com](https://sondaven.com/en) · [Wunderlust card](https://wunderlust.xyz/r/son-daven?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/lando-norris/DESIGN.md"><img src="styles/lando-norris/preview.png" width="320" alt="Lando Norris palette and type preview"></a> | **[Lando Norris](styles/lando-norris/DESIGN.md)**<br>Driver Lando Norris's official site with a vertical layout and hover helmets.<br>Fonts: Brier + Mona Sans Variable<br>Site: [landonorris.com](https://landonorris.com/) · [Wunderlust card](https://wunderlust.xyz/r/lando-norris?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/kode-sports-club/DESIGN.md"><img src="styles/kode-sports-club/preview.png" width="320" alt="Kode Sports Club palette and type preview"></a> | **[Kode Sports Club](styles/kode-sports-club/DESIGN.md)**<br>Virtual tour of a club in Cairo: walk a 3D park with your avatar, play mini-games and unlock achievements.<br>Fonts: Antique Olive Compact + Antique Olive<br>Site: [kodeclubs.com](https://www.kodeclubs.com/) · [Wunderlust card](https://wunderlust.xyz/r/kode-sports-club?utm_source=github&utm_campaign=guerrilla-design-md) |

### Studios and portfolios

| Preview | Style |
|---|---|
| <a href="styles/akaru/DESIGN.md"><img src="styles/akaru/preview.png" width="320" alt="Akaru palette and type preview"></a> | **[Akaru](styles/akaru/DESIGN.md)**<br>Site of a web agency in Lyon with a tall black AKARU wordmark and colored strips of projects beside it.<br>Fonts: Alliance Platt + Alliance Neue<br>Site: [akaru.fr](https://www.akaru.fr/) · [Wunderlust card](https://wunderlust.xyz/r/akaru?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/lusion/DESIGN.md"><img src="styles/lusion/preview.png" width="320" alt="Lusion palette and type preview"></a> | **[Lusion](styles/lusion/DESIGN.md)**<br>3D and interactive web studio in Bristol, UK.<br>Fonts: Aeonik<br>Site: [lusion.co](https://lusion.co/) · [Wunderlust card](https://wunderlust.xyz/r/lusion?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/james-chugh/DESIGN.md"><img src="styles/james-chugh/preview.png" width="320" alt="James Chugh palette and type preview"></a> | **[James Chugh](styles/james-chugh/DESIGN.md)**<br>A product designer's portfolio as a painted valley with an interactive map.<br>Fonts: Unbounded + Bricolage Grotesque<br>Site: [jameschugh.com](https://www.jameschugh.com/) · [Wunderlust card](https://wunderlust.xyz/r/james-chugh?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/ysuriadesign/DESIGN.md"><img src="styles/ysuriadesign/preview.png" width="320" alt="Yogi Suria palette and type preview"></a> | **[Yogi Suria](styles/ysuriadesign/DESIGN.md)**<br>A design engineer's WebGL portfolio, with a torn-paper intro and a red scene.<br>Fonts: Geist<br>Site: [ysuriadesign.co](https://ysuriadesign.co/) · [Wunderlust card](https://wunderlust.xyz/r/ysuriadesign?utm_source=github&utm_campaign=guerrilla-design-md) |
| <a href="styles/twomuch-studio/DESIGN.md"><img src="styles/twomuch-studio/preview.png" width="320" alt="Twomuch Studio palette and type preview"></a> | **[Twomuch Studio](styles/twomuch-studio/DESIGN.md)**<br>Twomuch studio portfolio with a grid of about 50 projects and blur-up loading.<br>Fonts: Business + ABCMonumentGrotesk<br>Site: [twomuch.studio](https://twomuch.studio) · [Wunderlust card](https://wunderlust.xyz/r/twomuch-studio?utm_source=github&utm_campaign=guerrilla-design-md) |

## How these were made

Each site is a card on Wunderlust, picked by hand. Wunderlust read the colors, fonts, sizes, spacing, radii and timing from each site's public CSS, then turned them into tokens. Values are approximate. Every file passes `npx @google/design.md lint` with no errors or warnings.

Previews are generated from each file's own colors and font names. They are not screenshots. When a font is not freely available, the preview uses a stand-in and says so.

Many of these fonts are commercial. Use them with a license, or swap in a close free alternative.

## Credit and removal

Every style credits the site and the team that made it, with a link to the original. This project is not affiliated with any of these sites, and all names and trademarks belong to their owners.

If you made one of these sites and want your style removed or changed, email hello@wunderlust.xyz and we will take it down.

## More on Wunderlust

More styles, plus the full Build Kit for each site (layout, motion and stack notes), are free on [Wunderlust](https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md) with a login. Agents can also search the library through its free MCP server at `https://wunderlust.xyz/api/mcp`.

## License

The files in this repository are released under the [MIT License](LICENSE). Site names, logos and fonts are not covered by this license and belong to their owners.
