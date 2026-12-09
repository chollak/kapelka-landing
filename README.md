# kapelka-landing

Landing page for Kapelka (Telegram bot, Mini App, iOS). Hosting target: GitHub Pages.

## Now: hero prototypes

Live at https://chollak.github.io/kapelka-landing/ (GitHub Pages from `main`, no build step). The landing is `index.html`; the other prototypes are at `prototypes/`.

| Folder | Idea | Type |
|---|---|---|
| `index.html` (site root, was `prototypes/story/`) | **Current landing prototype (B + A + G + C)**: liquid preloader, mix hero with hold-to-speak voice, quiet G slides, race against a spreadsheet that then shatters into tiles, physics month-in-tiles block, category ring with tappable slices, slang examples (RU/UZ/EN), finale with tilting phone and waitlist field (not connected yet), footer pool to drip into with a rain easter egg (tap the logo 5 times); the drop follows every slide and sticks to buttons | Unbounded + Onest |
| `prototypes/mix/` | **Chosen**: B + A. Glass input over a WebGL drop; words fly into tiles, digits become drops that fill the pool | Unbounded + Onest |
| `prototypes/phrase/` | B · Phrase → record: a giant input; letters fly into pastel category tiles, digits roll into the balance | Unbounded + Onest |
| `prototypes/receipt/` | D · Endless receipt: scrolling prints a receipt, a stamp lands on the total, crumple it into a tile | Martian Mono (variable width) |
| `prototypes/silence/` | G · Silence: full-screen slides, one thin phrase each, exact micro-motions | Manrope |
| `prototypes/tiles/` | C · Month in tiles: physics tiles sized by spend, drag and throw, one tap to a bento grid | Unbounded + Onest |
| `prototypes/drop/` | A · Drop: a WebGL liquid drop follows the cursor, taps drip spends into a rising pool | Commissioner (flare axis) |

Shared rules: English by default plus Russian (remembered in `localStorage`), sound on interactions with a
switch (plays only after the first tap or key), “Get Kapelka · soon” stub button, light and dark themes,
`prefers-reduced-motion` respected, no libraries.

To view on a phone on the same Wi‑Fi: `npx serve .` (or `python3 -m http.server`) and open the shown address.

## Next

1. Pick a direction (or a mix).
2. Structure and copy for the whole page, EN/RU.
3. Build the page: animations, adaptive from 390px, performance budget (Lighthouse 95+).
4. Publish on GitHub Pages, add privacy-friendly analytics.
