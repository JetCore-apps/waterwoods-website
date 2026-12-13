# Waterwoods — "Forming Tree" App Landing (Hero + Scroll Panel + Grid)

Build one single-page bilingual (EN / DE) website for **Waterwoods**, a mindful water tracker app for iOS and Android where every glass of water helps grow your virtual tree and forest. It is a fixed full-screen stage with three states: (1) a soft mist loading screen whose small portrait video tile grows to a full-bleed dark forest-night hero, (2) a mist-cream rounded panel that rises over the bottom 37.5% of the hero on the first scroll, and (3) the same panel taking over the screen while two tilted photo/screenshot tiles grow and straighten into an editorial grid. Everything is scroll-linked and reverses when scrolling back up. No other sections, no footer, no analytics or tracking scripts.

## 1. Media (local assets from `../Socials/`, no external tracking or third-party image hosts)

| Asset | Local Source (`../Socials/`) | How it is used |
|---|---|---|
| Hero video | `gemini_generated_video_513422b9.mp4` (starts with the tree in the app and transitions to the Waterwoods logo) | `<video muted playsinline preload="auto">`, no loop, no autoplay attribute (started by script), object-fit cover, covers the whole stage. Plays once and holds its last frame. |
| Video poster | `Screenshot_20261212_172658_Waterwoods.jpg` (tree on floating island) | A div behind the video with this as background-image, cover, centred. |
| Brand logo | `logo_minimal.jpeg` | Optional mark next to the nav wordmark or inside the badge card. |
| App screenshots & social visuals | `Screenshot_20261212_174427_Waterwoods.jpg`, `Screenshot_20261212_184351_Waterwoods.jpg`, and selected social images from `../Socials/` | Used for the 3-shot photo-card montage on the hero and for Tile L & Tile R in the scroll panel. |
| Smooth scroll | `https://unpkg.com/lenis@1.1.13/dist/lenis.min.js` | Global `Lenis`. |

## 2. Fonts (self-host the latin woff2 files; font-display:block)

| Family | Weights | Source | Used for |
|---|---|---|---|
| Inter (variable 100–700) | 100, 300, 400, 500, 600 | `UcC73FwrK3iLTeHuS_nVMrMxCp50SjIa1ZL7.woff2` | Body, nav, hero title (100), section title (100 + 600), labels (500) |
| Libre Caslon Text | 400 | `DdT878IGsGw1aF1JU10PUbTvNNaDMfq41-I.woff2` | Logo wordmark, badge value |
| Fraunces | 300 | `6NUu8FyLNQOQZAnv9bYEvDiIdE9Ea92uemAk_WBq8U_9v0c2Wa0K7iN7iQcIfJD58nht1Yc7qv8.woff2` | Text card heading |

## 3. Head, tokens and the unit system

- `<title>Waterwoods — Grow your forest with every sip</title>`, viewport `width=device-width, initial-scale=1`.
- Colour tokens:
  - stage `#071e24`, stage2 `#0d2d35`, accent mint/aqua `#5eead4`, panel mist `#eef5f2`, ink `#0b1f24`, text card `#0c2830`, photo-card placeholder `#12333c`.
- Landscape unit: `--u: min(100vw/1440, 100vh/900)` (1 u = 1 px on a 1440×900 screen). Portrait tier (`@media (max-aspect-ratio:1/1)`): `--u: min(100vw/390, 100vh/844)`.
- All small text uses `max(11px, …)` floors.
- `html, body` background mist `#eef5f2`, ink text, Inter, antialiased; `body{overflow-x:hidden}`; links inherit colour, no underline.
- Page height: a spacer of `100vh + 0.91 × 100vh` (set in JS from innerHeight). Everything visible lives in `#stage`: `position:fixed; inset:0; overflow:hidden; background:#eef5f2`.

## 4. Bilingual support (EN / DE)

- Include a minimal `EN | DE` toggle in the nav (near the right menu icon) that switches all UI copy between English and German without reloading or resetting scroll state.
- All download/store CTAs use `href="#"` placeholders for now.

## 5. DOM in order (desktop measurements at 1440×900)

Stacking: loader glow and caption (bottom), video layer, nav z 20, hero side UI z 11, title block / Download / Explore z 12, panel z 30.

1. **Loader glow**: circle 620u, centred at left 50%, top 60%, `radial-gradient(closest-side, rgba(94,234,212,.45), rgba(94,234,212,.16) 45%, transparent 100%)`, blur 18u.
2. **Loader caption**: EN `"Every sip grows your forest."` / DE `"Jeder Schluck lässt deinen Wald wachsen."` — full-width centred line at top 80.6%, Inter 300, 13u, `rgba(11,31,36,.55)`, letter-spacing .01em.
3. **Video layer `.vid`**: absolute inset 0, background `#071e24`, `clip-path: inset(var(--ct) var(--cr) var(--cb) var(--cl) round var(--cr0))`. Holds the poster div and the video, both absolute inset 0, 100%×100%, object-fit cover, centred. An `::after` overlay adds side shading `linear-gradient(90deg, rgba(7,30,36,.35), transparent 30%, transparent 62%, rgba(7,30,36,.35))` with opacity = grow progress.
4. **Nav** (absolute top 0, height 72u, colour driven by `--navc`, starts ink, ends white):
   - Logo `"WATERWOODS"`, Libre Caslon Text 24u, line-height 1, letter-spacing .01em, at left 32u, top 24u, link to `#`.
   - Links: EN `"THE APP"`, `"FEATURES"`, `"IOS & ANDROID"` / DE `"DIE APP"`, `"FUNKTIONEN"`, `"IOS & ANDROID"` — centred (left 50%, translateX(-50%)), top 28u, gap 40u, Inter 500 13.5u, letter-spacing .02em.
   - Language toggle `EN | DE` + Menu icon: right 30u, top 27u, 46u × 16u (min 24×24 touch), two 1.5 px lines top and bottom.
   - Hairline: left 32u to right 30u, top 71u, 1 px currentColor at .55 opacity.
5. **Hero side UI** (white text):
   - Note at left 2.2%, top 12.9%: EN `"Hydrate mindfully with Waterwoods"` / DE `"Achtsam trinken mit Waterwoods"` (Inter 500, 13.5u) + pill `"IOS & ANDROID"` (12u, letter-spacing .08em, padding 3u 12u, 1 px mint border, fully rounded, 10u left margin); below with 10u gap, two lines: EN `"Daily water goals, streaks, / and a living tree."` / DE `"Tägliche Wasserziele, Streaks / und ein lebendiger Baum."` 13u, line-height 1.45, 80% opacity.
   - Badge card at left 2.3%, top 28.6%, width 22%, height 24.6%: 1 px border `rgba(94,234,212,.65)`, radius 16u, centred text, padding-top 20u. Row: leaf/laurel SVG (46u × 62u, stroke `#eef5f2` 1.3), centre `"DAILY"` / `"TÄGLICH"` (9.5u, letter-spacing .2em, mint, 500) over `"2000ml"` (Libre Caslon 36u), mirrored leaf; then EN `"The art of hydration"` / DE `"Die Kunst des Trinkens"` (Inter 300, 22u, 14u above); EN `"Track your sips. Grow your grove. / Built for iOS & Android."` / DE `"Schluck für Schluck. Baum für Baum. / Für iOS & Android."` (12.5u, line-height 1.45, 80%); a thin arrow (36u wide) 12u below.
   - Photo card at left 2.3%, top 55.6%, width 22%, height 31.8%, radius 14u, overflow hidden, background `#12333c`: three stacked shots from `../Socials/`. Only one is visible at a time.
6. **Title block** (shared element, white in the hero): `h1` `"WATERWOODS"` Inter 100, 112u (scaled to fit), line-height .82, letter-spacing -.005em; paragraph 28u below, width 390u, Inter 400 16.5u, line-height 1.6:
   - EN: `"More than a water tracker. Waterwoods turns daily hydration into a calm ritual — every glass nurtures your tree and expands your digital forest."`
   - DE: `"Mehr als ein Wassertracker. Waterwoods macht tägliches Trinken zu einem ruhigen Ritual — jedes Glas nährt deinen Baum und lässt deinen Hain wachsen."`
   - Hero slot: left 69.1%, top 35.2%. Loader slot: horizontally centred, top 10.6% (same size, ink colour).
7. **Hero CTA** at left 69.1%, top 62.4%: EN `"DOWNLOAD →"` / DE `"LADEN →"` (`href="#"`), Inter 500 15u, letter-spacing .32em, 16u gap, then a 34u arrow.
8. **Bottom prompt** centred at top 94.3%: EN `"EXPLORE MORE"` / DE `"MEHR ENTDECKEN"`, Inter 500 13u, letter-spacing .24em, with a 1 px × 40u vertical line 10u below (70% opacity). Colour goes from ink to white with the nav.
9. **Panel** `<section>`: absolute, full width, height 91vh, mist `#eef5f2`, top corners radius 28u, `transform: translateY(top)`, z 30. Contents (panel-local coordinates):
   - Title: EN `"YOUR "` (Inter 100) + `"GROVE"` (Inter 600) / DE `"DEIN "` + `"HAIN"`, line-height .82, ink, transform-origin 0 0.
   - Copy: width 430u, Inter 14.5u, line-height 1.55, `rgba(11,31,36,.82)`:
     - EN: `"Small sips. Steady growth. Waterwoods turns everyday hydration into something tangible, with living trees, streaks, and gentle reminders."`
     - DE: `"Kleine Schlucke. Stetiges Wachstum. Waterwoods macht tägliches Trinken greifbar — mit lebendigen Bäumen, Streaks und sanften Erinnerungen."`
   - CTA link (`href="#"`): EN `"GET THE APP →"` / DE `"APP HOLEN →"`, ink.
   - Text card: background `#0c2830`, text `#eef5f2`, radius 14u, padding 30u. A 26u round outline icon with a plus at top-right (14u inset); heading: EN `"Why grow a forest / by drinking water?"` / DE `"Warum ein Wald / durch Wasser wächst?"` (Fraunces 300 33u, line-height 1.18); body: EN `"It's the quiet satisfaction of watching a seedling become a thriving oak — one glass at a time."` / DE `"Es ist das ruhige Gefühl, einem Setzling beim Wachsen zuzusehen — Glas für Glas bis zur starken Eiche."` (13.5u, line-height 1.55, 85%, max-width 330u); `"iOS & Android →"` (`href="#"`) bottom-right (30u, 26u), 13u, underlined with a 1 px line.
   - Tile L (app screenshot) with a ↗ circle icon; Tile R (app screenshot / social visual) with a → circle icon. Both radius 14u, shadow `0 10u 30u rgba(11,31,36,.18)`. Icons: 26u (min 22 px), 1 px white border, centred SVG.

## 6. Portrait tier, Opening animation, Scroll interactions, Reduced motion & Acceptance checklist

Keep the exact same responsive portrait tier (`max-aspect-ratio: 1/1`), single `requestAnimationFrame` opening animation, scroll-linked Lenis transitions, `prefers-reduced-motion` behaviour, and acceptance checklist — adapted to the Waterwoods copy, assets, and colour tokens.