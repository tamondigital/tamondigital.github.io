# tiedy theme

The look and behaviour every site under **tiedy.com** shares, so that 講經筆記 (`/dharma-notes/`), Dharma
Translations (`/dharma-translations/`) and any later app read as one place. It is taken from dharma-notes, the
reference implementation.

| File | What it holds |
|---|---|
| `tokens.css` | colours (light and dark), fonts, radius, page and rail widths |
| `chrome.css` | base styles, the header with its phone menu, page widths, the 目次 rail, cards, pills, buttons, notice, segmented switch, footer |
| `chrome.js` | phone menu, 目次 highlight while reading |
| `headroom.js` | the header stays at the top, hides while reading down, returns on a hand scroll up; the 頂部 / Top button |
| `consent.js` | Google Analytics behind an opt-in banner: nothing loads and no cookie is set until the visitor accepts; a footer `[data-consent-open]` link reopens the choice. The Measurement ID is its one constant `GA_ID`; empty, or off tiedy.com, it does nothing |
| `logo.svg` | the tiedy mark as a standalone file: an off-white bodhi leaf on a near-black disc, the same as the favicon. For places outside the header (social avatars, documents). Headers draw the leaf inline instead (below), so it takes the text colour and fills its space |

## Using it in an app

The source of truth is this folder. An app keeps a **synced copy** (so its build never depends on the network or
on this repo being deployed) with a script that copies the files it uses in (`tokens.css`, `chrome.css`, `chrome.js`, `headroom.js`, `consent.js`), e.g. `scripts/sync_theme.sh`.
Edit the theme here, then run every app's sync and rebuild; never edit an app's copy. App-specific styles go in
the app's own stylesheet, after the theme, and use the tokens (`var(--accent)`), never raw colours.

## Markup contract

**Light / dark and text size follow the system.** The tokens switch on `prefers-color-scheme`; text is sized in `rem`, so browser zoom and the phone's text-size setting scale it. No site carries its own theme or text-size control.

The header (labels in the site's own language; dharma-notes uses 選單):

```html
<a class="skip" href="#main">Skip to content</a>
<header class="site-head"><div class="site-head-inner">
  <div class="brand">
    <a class="brand-mark" href="https://tiedy.com/" aria-label="tiedy 首頁"><svg viewBox=".95 .95 30.11 30.11" width="26" height="26" aria-hidden="true" fill="currentColor"><path d="M18.37 8.25C22.24 6.56 29.89 11.67 27.6 17.39C25.48 22.5 19.42 23.14 14.59 23.42C11.53 23.6 9.38 24.41 7.72 26.42C6.8 27.73 6.33 29.11 6.29 30.3C6.24 30.88 5.61 30.92 5.43 30.31C5.16 28.78 5.48 26.93 6.24 25.14C7.1 22.69 6.64 20.29 5.58 17.11C4.02 12.36 2.55 6.44 6.63 2.71C11.21-1.41 18.64 4.03 18.37 8.25ZM18.11 9.86L18.15 9.56L18.03 9.29L17.79 9.11L17.5 9.07L17.22 9.19L16.65 9.65L16.1 10.16L15.56 10.69L15.04 11.23L14.53 11.8L14.02 12.39L13.53 13L13.06 13.61L12.61 14.24L12.16 14.88L11.73 15.53L11.32 16.17L10.92 16.83L10.54 17.48L10.18 18.13L9.83 18.77L9.51 19.41L9.19 20.03L8.9 20.64L8.62 21.24L8.37 21.82L8.13 22.38L7.92 22.93L7.72 23.43L7.56 23.92L7.41 24.37L7.28 24.8L7.18 25.19L7.18 25.19L7.33 24.82L7.5 24.41L7.7 23.98L7.93 23.51L8.16 23.02L8.42 22.52L8.7 21.98L8.99 21.42L9.3 20.85L9.64 20.27L9.98 19.67L10.34 19.07L10.72 18.45L11.13 17.84L11.54 17.22L11.96 16.6L12.4 15.99L12.85 15.38L13.31 14.77L13.79 14.18L14.28 13.61L14.77 13.04L15.29 12.49L15.8 11.96L16.32 11.46L16.85 10.98L17.39 10.52L17.93 10.1ZM17.72 8.24L17.88 8.12L18.06 8L18.24 7.86L18.44 7.7L18.64 7.54L18.86 7.38L19.08 7.22L19.32 7.04L19.56 6.86L19.81 6.68L20.06 6.5L20.32 6.31L20.59 6.14L20.87 5.95L21.15 5.78L21.43 5.6L21.73 5.44L22.02 5.28L22.31 5.13L22.62 4.99L22.92 4.86L23.23 4.75L23.54 4.63L23.86 4.54L24.18 4.47L24.49 4.41L24.81 4.37L25.13 4.35L25.38 4.4L25.56 4.56L25.64 4.79L25.59 5.03L25.43 5.21L25.2 5.3L24.94 5.34L24.68 5.39L24.41 5.46L24.16 5.55L23.89 5.64L23.63 5.75L23.37 5.87L23.11 6.01L22.84 6.15L22.59 6.3L22.33 6.46L22.07 6.64L21.82 6.8L21.58 6.98L21.33 7.16L21.08 7.36L20.85 7.54L20.61 7.72L20.37 7.91L20.16 8.1L19.94 8.28L19.72 8.46L19.52 8.63L19.32 8.81L19.12 8.97L18.94 9.12L18.75 9.27L18.58 9.41Z"/></svg></a>
    <span class="brand-sep" aria-hidden="true"></span><a href="…">App name</a>  <!-- an app only: a rule, then the app name to its own home; the tiedy home page shows the leaf alone -->
  </div>
  <!-- optional: one quick link that stays in the phone bar; give its copy in the nav class="head-dup" -->
  <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="site-nav"><span class="menu-icon" aria-hidden="true"></span>Menu</button>
  <nav id="site-nav" aria-label="Main">
    <a href="…">…</a>
  </nav>
</div></header>
<main id="main" tabindex="-1" class="page">…</main>
<footer class="site-foot"><p>…</p></footer>
<script src="…/chrome.js" defer></script>
<script src="…/headroom.js" defer></script>
<script src="…/consent.js" defer></script>
```

**Analytics consent.** Every page loads `consent.js` and its footer carries the way back to the choice:
`<span data-consent-open hidden>・<a href="#">Cookie 設定</a></span>` (English: Cookie settings). The script unhides it
only while analytics is configured. Both answers are plain `.btn`s of equal weight, never a seal. Each site's privacy
text (dharma-notes `about/#privacy`, dharma-translations footer `#privacy`) names Google Analytics and how to withdraw.

**Header while reading.** `headroom.js` keeps the header at the top of the window: it slides away while the reader
scrolls down and comes back on any scroll up by hand, so the menu is never a long scroll away. A scroll the page
makes itself (a follow-along player, a 目次 jump) only hides it. Every sticky bar an app adds sits under it with
`top: var(--head-off, 0px)` (the header's height while shown, 0 while hidden); a bar pinned to the bottom of the
window sets `--to-top-lift` to its height so the 頂部 button clears it.

**Home link.** The leaf is the way back to the landing page (`https://tiedy.com/`) on every site, so no nav carries a 首頁 / Home link. The app name beside it, after a thin rule (parent │ app, like GitHub's org / repo), goes to the app's own home; the nav holds that app's pages.
The theme sets the material (colours, type, controls, header), not what a page holds or in what order: each app
composes its own home from its own content. `.hero` and `.cards` are plain building blocks, not a page plan.

## Controls

Square corners (`--radius`, 3 px), thin outlines, no fills. Every page has at most **one** filled, bold mark: the
**seal** (`.seal`), a square of the accent colour with its two or three characters set vertically, for the page's
main action. A seal joined to a field is `.field-seal` (an `input` then a `button.seal`). Everything else is quiet:
`.btn` is an outlined rectangle, `.pill` a hairline tag, `.seg-switch` marks the chosen view with an accent
underline, `.notice` is an outlined panel. No pill shapes, no rounded grey boxes, no lift on hover.

## Layout rules

- **Widths.** `.page` (1080 px) for lists and prose; `.page.wide` (1280 px) for a reader with a rail. Side gutter
  16 px; nothing scrolls sideways on a phone.
- **Desktop (≥ 960 px wide and > 500 px tall).** A long text is a `.reader`: the **目次 rail** (`.side` holding a
  `nav.toc`) sticks on the left, 210 px, and the text keeps its own measure on the right. The rail lists the
  sections and, after a `li.toc-sep`, the page's other parts (glossary, notes). The entry being read is
  highlighted (`.toc a.on`, set by `chrome.js`).
- **Phone and narrow screens.** No rail. The same 目次 list is offered from the page's own sticky toolbar as a
  fold-out menu (`.narrow-only` hides it on desktop). The header folds into the menu button; touch targets are at
  least 44 px.
- **Switching views of one text** (e.g. Read / Side by side) is a `.seg-switch` in a toolbar directly above the
  text, after the page's introduction, never above it. Switching keeps the reader's place.
- **Light and dark** both come from the tokens; every new colour gets a dark value in `tokens.css`.

## Content rules shared by every app

- Anything made by AI says so on the page, with a link to how it is made.
- A teacher's words are shown as his words (his transcript, cited); a summary or translation is labelled as one.
- Every app is free to read and non-commercial; CBETA text carries its CC BY-NC-SA notice.
