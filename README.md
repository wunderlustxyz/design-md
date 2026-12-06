<p align="center">
  <a href="https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img alt="Wunderlust DESIGN.md styles: design styles for AI agents" src="assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <b>Ready-to-use DESIGN.md files for coding agents, based on sites worth exploring.</b>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-one-by-hand">Use by hand</a> ·
  <a href="#add-wunderlust-to-your-agent">Add to your agent</a> ·
  <a href="#styles">Styles</a> ·
  <a href="#free-mcp-server">MCP</a> ·
  <a href="#credit-and-removal">Credit</a> ·
  <a href="https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-d4ff3a?labelColor=0b0b0c"></a>
  <a href="https://github.com/wunderlustxyz/design-md/actions/workflows/lint.yml"><img alt="Lint" src="https://github.com/wunderlustxyz/design-md/actions/workflows/lint.yml/badge.svg"></a>
</p>

Each file describes the visual style of a real public site: colors, fonts, type sizes, spacing, corner radii, motion timing and a few starter components. Drop one into your project and your agent builds in that style instead of the usual default look.

I built [Wunderlust](https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md), a hand-picked library of design inspiration, and made these files from sites I admire. Every style credits the people who made the original.

## Install

```bash
npx skills add wunderlustxyz/design-md
```

This adds the `wunderlust-design-md` skill, which teaches your agent to pick a style from this repo and build with it. Then ask for what you want:

> Build a pricing page in the Lassie style from wunderlustxyz/design-md.

The skill lives in [`skills/wunderlust-design-md`](skills/wunderlust-design-md/SKILL.md). It works with Claude Code, Cursor, Codex and other agents that load skills.

## Use one by hand

1. Pick a style below and copy its `DESIGN.md` into the root of your project. For example:

   ```bash
   curl -o DESIGN.md https://raw.githubusercontent.com/wunderlustxyz/design-md/main/styles/lassie/DESIGN.md
   ```

2. Ask your agent:

   > Build a landing page that follows DESIGN.md.

You can also mention the file directly (for example `@DESIGN.md` in Cursor) or point to it from your `AGENTS.md` or `CLAUDE.md`.

Use the style with your own brand, copy and images. These files describe a feel. They do not include anyone's logos, text, images or code.

## Add Wunderlust to your agent

This repo is a set of ready-made styles. To let your agent search the rest of the Wunderlust library while it builds, run:

```bash
npx github:wunderlustxyz/init
```

The command finds Claude Code, Cursor and Codex on your machine, shows the change, and asks before writing. Use `--dry-run` to look first, and `--client cursor` (or `claude` or `codex`) to add it to one agent only.

## What is DESIGN.md?

[DESIGN.md](https://github.com/google-labs-code/design.md) is an open format, started by Google Labs, for describing a design system in one plain-text file. It has two parts:

- **YAML tokens** at the top, with exact values for `colors`, `typography`, `rounded`, `spacing` and `components`.
- **Markdown notes** below, explaining how and when to use them.

Agents read both. The tokens give exact values, and the notes give the intent behind them. To check a file against the spec:

```bash
npx @google/design.md lint DESIGN.md
```

## Styles

Click a preview to open its `DESIGN.md`.

### Software and AI products

<table>
<tr>
<td width="33%" valign="top"><a href="styles/butter/DESIGN.md"><img src="styles/butter/preview.png" width="100%" alt="Butter palette and type preview"></a><br><b><a href="styles/butter/DESIGN.md">Butter</a></b><br>Browser-based video editor with effect blocks.<br><sub>ABCDiatype + DieGrotesk</sub><br><sub>Credit: <a href="https://www.butter.video/">butter.video</a> · <a href="https://wunderlust.xyz/r/butter?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/lassie/DESIGN.md"><img src="styles/lassie/preview.png" width="100%" alt="Lassie palette and type preview"></a><br><b><a href="styles/lassie/DESIGN.md">Lassie</a></b><br>AI administration page for medical offices.<br><sub>abcMarist + dmSans</sub><br><sub>Credit: <a href="https://www.lassie.ai">lassie.ai</a> · <a href="https://wunderlust.xyz/r/lassie?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/shopify-winter-2026/DESIGN.md"><img src="styles/shopify-winter-2026/preview.png" width="100%" alt="Shopify Winter 2026 palette and type preview"></a><br><b><a href="styles/shopify-winter-2026/DESIGN.md">Shopify Winter 2026</a></b><br>Shopify&#x27;s semiannual launch page with section navigation and mixed cards.<br><sub>NeueMontreal + Inter</sub><br><sub>Credit: <a href="https://www.shopify.com/editions/winter2026">shopify.com</a> · <a href="https://wunderlust.xyz/r/shopify-winter-2026?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/operator-template/DESIGN.md"><img src="styles/operator-template/preview.png" width="100%" alt="Operator Template palette and type preview"></a><br><b><a href="styles/operator-template/DESIGN.md">Operator Template</a></b><br>Framer portfolio template with a grid, an archive section and code components.<br><sub>Inter Tight + Inter Display</sub><br><sub>Credit: <a href="https://operator-template.framer.website">operator-template.framer.website</a> · <a href="https://wunderlust.xyz/r/operator-template?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/mindmarket/DESIGN.md"><img src="styles/mindmarket/preview.png" width="100%" alt="MindMarket palette and type preview"></a><br><b><a href="styles/mindmarket/DESIGN.md">MindMarket</a></b><br>Qualitative market research site with flat illustrated characters in lime green, cream, blue and coral.<br><sub>Inter</sub><br><sub>Credit: <a href="https://mindmarket.com/">mindmarket.com</a> · <a href="https://wunderlust.xyz/r/mindmarket?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%"></td>
</tr>
</table>

### Shops and products

<table>
<tr>
<td width="33%" valign="top"><a href="styles/pangram-pangram/DESIGN.md"><img src="styles/pangram-pangram/preview.png" width="100%" alt="Pangram Pangram Foundry palette and type preview"></a><br><b><a href="styles/pangram-pangram/DESIGN.md">Pangram Pangram Foundry</a></b><br>Font store whose home is a stack of full-width banners, one per family, with the typeface as the star.<br><sub>neue-york-normal-bold + Neue Montreal</sub><br><sub>Credit: <a href="https://pangrampangram.com/">pangrampangram.com</a> · <a href="https://wunderlust.xyz/r/pangram-pangram?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/palmer-dinnerware/DESIGN.md"><img src="styles/palmer-dinnerware/preview.png" width="100%" alt="Palmer palette and type preview"></a><br><b><a href="styles/palmer-dinnerware/DESIGN.md">Palmer</a></b><br>Dinnerware site with a draggable showcase and a dense product grid.<br><sub>Arial + TWK Lausanne</sub><br><sub>Credit: <a href="https://palmer-dinnerware.com">palmer-dinnerware.com</a> · <a href="https://wunderlust.xyz/r/palmer-dinnerware?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/weird-folders/DESIGN.md"><img src="styles/weird-folders/preview.png" width="100%" alt="Weird Folders palette and type preview"></a><br><b><a href="styles/weird-folders/DESIGN.md">Weird Folders</a></b><br>Folder icon packs for Mac and PC.<br><sub>Fraunces + Inter Tight</sub><br><sub>Credit: <a href="https://weirdfolders.com">weirdfolders.com</a> · <a href="https://wunderlust.xyz/r/weird-folders?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/mana-yerba-mate/DESIGN.md"><img src="styles/mana-yerba-mate/preview.png" width="100%" alt="Mana Yerba Mate palette and type preview"></a><br><b><a href="styles/mana-yerba-mate/DESIGN.md">Mana Yerba Mate</a></b><br>Shop for a yerba mate drink with a 3D can turning over a background that changes color for each flavor.<br><sub>Neue Montreal 2020</sub><br><sub>Credit: <a href="https://en.manayerbamate.com/">en.manayerbamate.com</a> · <a href="https://wunderlust.xyz/r/mana-yerba-mate?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/slosh-seltzer/DESIGN.md"><img src="styles/slosh-seltzer/preview.png" width="100%" alt="Slosh Seltzer palette and type preview"></a><br><b><a href="styles/slosh-seltzer/DESIGN.md">Slosh Seltzer</a></b><br>Fictional seltzer brand with a 3D can you open by its tab before scrolling the page.<br><sub>steelfish-eb + FKGrotesk</sub><br><sub>Credit: <a href="https://sloshseltzer.com/">sloshseltzer.com</a> · <a href="https://wunderlust.xyz/r/slosh-seltzer?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/pasqua-wines/DESIGN.md"><img src="styles/pasqua-wines/preview.png" width="100%" alt="Pasqua Wines palette and type preview"></a><br><b><a href="styles/pasqua-wines/DESIGN.md">Pasqua Wines</a></b><br>Wine site that opens on a vineyard painting, then becomes a 3D palace whose rooms you cross by dragging.<br><sub>Wulkan Display + Acid Grotesk</sub><br><sub>Credit: <a href="https://pasqua.it/">pasqua.it</a> · <a href="https://wunderlust.xyz/r/pasqua-wines?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
</table>

### Learning, science and finance

<table>
<tr>
<td width="33%" valign="top"><a href="styles/brilliant/DESIGN.md"><img src="styles/brilliant/preview.png" width="100%" alt="Brilliant palette and type preview"></a><br><b><a href="styles/brilliant/DESIGN.md">Brilliant</a></b><br>A math and coding learning page with a fan of exercise cards.<br><sub>CoFo Robert + CoFo Brilliant</sub><br><sub>Credit: <a href="https://brilliant.org/">brilliant.org</a> · <a href="https://wunderlust.xyz/r/brilliant?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/nasa-eyes-solar-system/DESIGN.md"><img src="styles/nasa-eyes-solar-system/preview.png" width="100%" alt="NASA Eyes on the Solar System palette and type preview"></a><br><b><a href="styles/nasa-eyes-solar-system/DESIGN.md">NASA Eyes on the Solar System</a></b><br>A 3D solar system with orbits, spacecraft, and time controls.<br><sub>Inter + Metropolis</sub><br><sub>Credit: <a href="https://eyes.nasa.gov/apps/solar-system/">eyes.nasa.gov</a> · <a href="https://wunderlust.xyz/r/nasa-eyes-solar-system?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/montfort/DESIGN.md"><img src="styles/montfort/preview.png" width="100%" alt="Montfort palette and type preview"></a><br><b><a href="styles/montfort/DESIGN.md">Montfort</a></b><br>Commodity trading group site that opens on snowy peaks in cloud, with a widely spaced logo.<br><sub>Josefin Sans + Century Gothic</sub><br><sub>Credit: <a href="https://mont-fort.com/">mont-fort.com</a> · <a href="https://wunderlust.xyz/r/montfort?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
</table>

### Games and play

<table>
<tr>
<td width="33%" valign="top"><a href="styles/dont-look-up-game/DESIGN.md"><img src="styles/dont-look-up-game/preview.png" width="100%" alt="Don&#x27;t Look Up palette and type preview"></a><br><b><a href="styles/dont-look-up-game/DESIGN.md">Don&#x27;t Look Up</a></b><br>Browser game where you are a giant billionaire distracting a crowd of tiny hand-drawn figures.<br><sub>Marsipan + Nunito</sub><br><sub>Credit: <a href="https://www.dontlookup.app/">dontlookup.app</a> · <a href="https://wunderlust.xyz/r/dont-look-up-game?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/neal-fun/DESIGN.md"><img src="styles/neal-fun/preview.png" width="100%" alt="Neal.fun palette and type preview"></a><br><b><a href="styles/neal-fun/DESIGN.md">Neal.fun</a></b><br>Browser games and experiments by Neal Agarwal.<br><sub>RobotoLight + Open Sans</sub><br><sub>Credit: <a href="https://neal.fun/">neal.fun</a> · <a href="https://wunderlust.xyz/r/neal-fun?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/windowswap/DESIGN.md"><img src="styles/windowswap/preview.png" width="100%" alt="WindowSwap palette and type preview"></a><br><b><a href="styles/windowswap/DESIGN.md">WindowSwap</a></b><br>10-minute videos of people&#x27;s windows around the world.<br><sub>Recoleta Regular + Recoleta Medium</sub><br><sub>Credit: <a href="https://window-swap.com/">window-swap.com</a> · <a href="https://wunderlust.xyz/r/windowswap?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
</table>

### Travel and sports

<table>
<tr>
<td width="33%" valign="top"><a href="styles/passport-hotel-vercel-app/DESIGN.md"><img src="styles/passport-hotel-vercel-app/preview.png" width="100%" alt="Passport Hotel palette and type preview"></a><br><b><a href="styles/passport-hotel-vercel-app/DESIGN.md">Passport Hotel</a></b><br>The Passport Hotel site, in Goa, with a green hero, an illustrated door and a cream panel.<br><sub>Domine + BDO Grotesk</sub><br><sub>Credit: <a href="https://passport-hotel.vercel.app/">passport-hotel.vercel.app</a> · <a href="https://wunderlust.xyz/r/passport-hotel-vercel-app?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/son-daven/DESIGN.md"><img src="styles/son-daven/preview.png" width="100%" alt="Son Daven palette and type preview"></a><br><b><a href="styles/son-daven/DESIGN.md">Son Daven</a></b><br>Carpathian resort-hotel site built from vertical-line images, like woven print, in beige on brown.<br><sub>KTF Metro Roman + KTF Metro Blueline</sub><br><sub>Credit: <a href="https://sondaven.com/en">sondaven.com</a> · <a href="https://wunderlust.xyz/r/son-daven?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/lando-norris/DESIGN.md"><img src="styles/lando-norris/preview.png" width="100%" alt="Lando Norris palette and type preview"></a><br><b><a href="styles/lando-norris/DESIGN.md">Lando Norris</a></b><br>Driver Lando Norris&#x27;s official site with a vertical layout and hover helmets.<br><sub>Brier + Mona Sans Variable</sub><br><sub>Credit: <a href="https://landonorris.com/">landonorris.com</a> · <a href="https://wunderlust.xyz/r/lando-norris?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/kode-sports-club/DESIGN.md"><img src="styles/kode-sports-club/preview.png" width="100%" alt="Kode Sports Club palette and type preview"></a><br><b><a href="styles/kode-sports-club/DESIGN.md">Kode Sports Club</a></b><br>Virtual tour of a club in Cairo: walk a 3D park with your avatar, play mini-games and unlock achievements.<br><sub>Antique Olive Compact + Antique Olive</sub><br><sub>Credit: <a href="https://www.kodeclubs.com/">kodeclubs.com</a> · <a href="https://wunderlust.xyz/r/kode-sports-club?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

### Studios and portfolios

<table>
<tr>
<td width="33%" valign="top"><a href="styles/akaru/DESIGN.md"><img src="styles/akaru/preview.png" width="100%" alt="Akaru palette and type preview"></a><br><b><a href="styles/akaru/DESIGN.md">Akaru</a></b><br>Site of a web agency in Lyon with a tall black AKARU wordmark and colored strips of projects beside it.<br><sub>Alliance Platt + Alliance Neue</sub><br><sub>Credit: <a href="https://www.akaru.fr/">akaru.fr</a> · <a href="https://wunderlust.xyz/r/akaru?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/lusion/DESIGN.md"><img src="styles/lusion/preview.png" width="100%" alt="Lusion palette and type preview"></a><br><b><a href="styles/lusion/DESIGN.md">Lusion</a></b><br>3D and interactive web studio in Bristol, UK.<br><sub>Aeonik</sub><br><sub>Credit: <a href="https://lusion.co/">lusion.co</a> · <a href="https://wunderlust.xyz/r/lusion?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/james-chugh/DESIGN.md"><img src="styles/james-chugh/preview.png" width="100%" alt="James Chugh palette and type preview"></a><br><b><a href="styles/james-chugh/DESIGN.md">James Chugh</a></b><br>A product designer&#x27;s portfolio as a painted valley with an interactive map.<br><sub>Unbounded + Bricolage Grotesque</sub><br><sub>Credit: <a href="https://www.jameschugh.com/">jameschugh.com</a> · <a href="https://wunderlust.xyz/r/james-chugh?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/ysuriadesign/DESIGN.md"><img src="styles/ysuriadesign/preview.png" width="100%" alt="Yogi Suria palette and type preview"></a><br><b><a href="styles/ysuriadesign/DESIGN.md">Yogi Suria</a></b><br>A design engineer&#x27;s WebGL portfolio, with a torn-paper intro and a red scene.<br><sub>Geist</sub><br><sub>Credit: <a href="https://ysuriadesign.co/">ysuriadesign.co</a> · <a href="https://wunderlust.xyz/r/ysuriadesign?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/twomuch-studio/DESIGN.md"><img src="styles/twomuch-studio/preview.png" width="100%" alt="Twomuch Studio palette and type preview"></a><br><b><a href="styles/twomuch-studio/DESIGN.md">Twomuch Studio</a></b><br>Twomuch studio portfolio with a grid of about 50 projects and blur-up loading.<br><sub>Business + ABCMonumentGrotesk</sub><br><sub>Credit: <a href="https://twomuch.studio">twomuch.studio</a> · <a href="https://wunderlust.xyz/r/twomuch-studio?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/exo-ape/DESIGN.md"><img src="styles/exo-ape/preview.png" width="100%" alt="Exo Ape palette and type preview"></a><br><b><a href="styles/exo-ape/DESIGN.md">Exo Ape</a></b><br>Digital studio site with a giant title over a Venice photo and a showreel button split in two.<br><sub>Lausanne-400 + Lausanne-300</sub><br><sub>Credit: <a href="https://www.exoape.com/">exoape.com</a> · <a href="https://wunderlust.xyz/r/exo-ape?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/billguo-me/DESIGN.md"><img src="styles/billguo-me/preview.png" width="100%" alt="billguo.me palette and type preview"></a><br><b><a href="styles/billguo-me/DESIGN.md">billguo.me</a></b><br>Designer portfolio built around postage stamps.<br><sub>Exposure VAR + Söhne</sub><br><sub>Credit: <a href="https://billguo.me/">billguo.me</a> · <a href="https://wunderlust.xyz/r/billguo-me?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/daikifujita-com/DESIGN.md"><img src="styles/daikifujita-com/preview.png" width="100%" alt="daikifujita.com palette and type preview"></a><br><b><a href="styles/daikifujita-com/DESIGN.md">daikifujita.com</a></b><br>Web designer portfolio with an alternate &#x27;dream&#x27; mode and immersive 3D visuals.<br><sub>Noto Sans JP + Inter Tight</sub><br><sub>Credit: <a href="https://daikifujita.com">daikifujita.com</a> · <a href="https://wunderlust.xyz/r/daikifujita-com?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/dason-luo/DESIGN.md"><img src="styles/dason-luo/preview.png" width="100%" alt="Dason Luo palette and type preview"></a><br><b><a href="styles/dason-luo/DESIGN.md">Dason Luo</a></b><br>Portfolio with an oversized white greeting on blue.<br><sub>BN Sonic Regular + Work Sans</sub><br><sub>Credit: <a href="https://www.dasonluo.com/">dasonluo.com</a> · <a href="https://wunderlust.xyz/r/dason-luo?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/georgedo/DESIGN.md"><img src="styles/georgedo/preview.png" width="100%" alt="George El Dahr palette and type preview"></a><br><b><a href="styles/georgedo/DESIGN.md">George El Dahr</a></b><br>A freelancer&#x27;s portfolio built as a scrollable 3D journey through a desert landscape.<br><sub>DM Sans + DreamSans</sub><br><sub>Credit: <a href="https://georgedo.com/">georgedo.com</a> · <a href="https://wunderlust.xyz/r/georgedo?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/noomo-storytelling/DESIGN.md"><img src="styles/noomo-storytelling/preview.png" width="100%" alt="Noomo Storytelling palette and type preview"></a><br><b><a href="styles/noomo-storytelling/DESIGN.md">Noomo Storytelling</a></b><br>Noomo agency site with a pastel feather and a huge &#x27;storytelling&#x27; headline.<br><sub>TheSeasons + TTNeoris</sub><br><sub>Credit: <a href="https://storytelling.noomoagency.com">storytelling.noomoagency.com</a> · <a href="https://wunderlust.xyz/r/noomo-storytelling?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/pear/DESIGN.md"><img src="styles/pear/preview.png" width="100%" alt="Pear palette and type preview"></a><br><b><a href="styles/pear/DESIGN.md">Pear</a></b><br>Letterpress-style scroll-storytelling site of a Norwegian studio.<br><sub>Flecha S + GT Standard L</sub><br><sub>Credit: <a href="https://pear.no/">pear.no</a> · <a href="https://wunderlust.xyz/r/pear?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="styles/cindyly-design/DESIGN.md"><img src="styles/cindyly-design/preview.png" width="100%" alt="cindyly.design palette and type preview"></a><br><b><a href="styles/cindyly-design/DESIGN.md">cindyly.design</a></b><br>Product designer portfolio with a Tamagotchi-style virtual pet.<br><sub>DM Sans + Inter</sub><br><sub>Credit: <a href="https://cindyly.design/">cindyly.design</a> · <a href="https://wunderlust.xyz/r/cindyly-design?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%" valign="top"><a href="styles/urjasrivastava-com/DESIGN.md"><img src="styles/urjasrivastava-com/preview.png" width="100%" alt="urjasrivastava.com palette and type preview"></a><br><b><a href="styles/urjasrivastava-com/DESIGN.md">urjasrivastava.com</a></b><br>Designer portfolio with an interactive plant.<br><sub>Lowres Pixel + Arial</sub><br><sub>Credit: <a href="https://urjasrivastava.com/">urjasrivastava.com</a> · <a href="https://wunderlust.xyz/r/urjasrivastava-com?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%"></td>
</tr>
</table>

### Culture and galleries

<table>
<tr>
<td width="33%" valign="top"><a href="styles/general-admission/DESIGN.md"><img src="styles/general-admission/preview.png" width="100%" alt="General Admission palette and type preview"></a><br><b><a href="styles/general-admission/DESIGN.md">General Admission</a></b><br>Tampa contemporary art gallery site, with an integrated shop.<br><sub>ABCMonumentGrotesk</sub><br><sub>Credit: <a href="https://www.generaladmission.house/">generaladmission.house</a> · <a href="https://wunderlust.xyz/r/general-admission?utm_source=github&utm_campaign=guerrilla-design-md">Wunderlust card</a></sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

## How these were made

Each site is a card on Wunderlust, picked by hand. Wunderlust read the colors, fonts, sizes, spacing, radii and timing from each site's public CSS, then turned them into tokens. Values are approximate. Every file passes `npx @google/design.md lint` with no errors or warnings.

Previews are generated from each file's own colors and font names. They are not screenshots. When a font is not freely available, the preview uses a stand-in and says so.

Many of these fonts are commercial. Use them with a license, or swap in a close free alternative.

## Free MCP server

Want more than this repo? Agents can search the whole Wunderlust library through its free MCP server:

```bash
claude mcp add --transport http wunderlust https://wunderlust.xyz/api/mcp
```

The server address is `https://wunderlust.xyz/api/mcp`, so you can add it to any client that supports remote MCP servers. Or run `npx github:wunderlustxyz/init` to add it for you. The full Build Kit for each site (layout, motion and stack notes) is free on [Wunderlust](https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md) with a login.

## Credit and removal

Every style credits the site and the team that made it, with a link to the original. This project is not affiliated with any of these sites, and all names and trademarks belong to their owners.

If you made one of these sites and want your style removed or changed, email hello@wunderlust.xyz and we will take it down.

## License

The files in this repository are released under the [MIT License](LICENSE). Site names, logos and fonts are not covered by this license and belong to their owners.

<p align="center">
  <a href="https://wunderlust.xyz?utm_source=github&utm_campaign=guerrilla-design-md"><img alt="Wunderlust" src="assets/logo.svg" width="40"></a>
</p>
