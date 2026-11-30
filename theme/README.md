# tiedy theme

The look and behaviour every site under **tiedy.com** shares, so that 講經筆記 (`/dharma-notes/`), Dharma
Translations (`/dharma-translations/`) and any later app read as one place. It is taken from dharma-notes, the
reference implementation.

| File | What it holds |
|---|---|
| `tokens.css` | colours (light and dark), fonts, radius, page and rail widths |
| `chrome.css` | base styles, the header with its phone menu, page widths, the 目次 rail, cards, pills, buttons, notice, segmented switch, footer |
| `chrome.js` | phone menu, 目次 highlight while reading |
| `logo.svg` | the tiedy mark as a standalone file: an off-white bodhi leaf on a near-black disc, the same as the favicon. For places outside the header (social avatars, documents). Headers draw the leaf inline instead (below), so it takes the text colour and fills its space |

## Using it in an app

The source of truth is this folder. An app keeps a **synced copy** (so its build never depends on the network or
on this repo being deployed) with a script that copies the files it uses in (`tokens.css`, `chrome.css`, `chrome.js`), e.g. `scripts/sync_theme.sh`.
Edit the theme here, then run every app's sync and rebuild; never edit an app's copy. App-specific styles go in
the app's own stylesheet, after the theme, and use the tokens (`var(--accent)`), never raw colours.

## Markup contract

**Light / dark and text size follow the system.** The tokens switch on `prefers-color-scheme`; text is sized in `rem`, so browser zoom and the phone's text-size setting scale it. No site carries its own theme or text-size control.

The header (labels in the site's own language; dharma-notes uses 選單):

```html
<a class="skip" href="#main">Skip to content</a>
<header class="site-head"><div class="site-head-inner">
  <div class="brand">
    <a class="brand-mark" href="https://tiedy.com/" aria-label="tiedy 首頁"><svg viewBox="2.85 2.85 26.3 26.3" width="26" height="26" aria-hidden="true" fill="currentColor"><path d="M18.38 10.09C22.03 8.37 29.68 13.12 27.47 18.9C25.38 24.15 18.87 25.08 13.58 25.66C10.41 26 8.01 26.64 5.72 28.69C5.35 29.05 4.94 28.76 5.15 28.29C6.37 25.85 6.2 23.3 5.39 19.92C4.12 14.76 2.77 8.32 6.99 4.56C11.66 .51 18.75 6.08 18.38 10.09ZM18.35 11.37L18.38 11.08L18.27 10.81L18.03 10.63L17.74 10.59L17.46 10.71L16.89 11.17L16.34 11.68L15.8 12.2L15.27 12.75L14.76 13.32L14.26 13.91L13.77 14.52L13.3 15.13L12.85 15.76L12.4 16.4L11.97 17.05L11.56 17.69L11.16 18.35L10.77 19L10.42 19.65L10.07 20.29L9.74 20.93L9.43 21.55L9.13 22.16L8.86 22.76L8.6 23.34L8.37 23.9L8.16 24.44L7.96 24.95L7.79 25.43L7.65 25.89L7.52 26.32L7.42 26.71L7.42 26.71L7.57 26.34L7.74 25.93L7.93 25.5L8.16 25.03L8.4 24.54L8.65 24.03L8.93 23.5L9.22 22.94L9.54 22.37L9.87 21.79L10.22 21.19L10.58 20.59L10.96 19.97L11.36 19.36L11.78 18.74L12.2 18.12L12.64 17.51L13.09 16.9L13.55 16.29L14.03 15.7L14.51 15.12L15.01 14.56L15.52 14.01L16.04 13.48L16.55 12.98L17.09 12.49L17.62 12.04L18.17 11.61ZM17.95 9.76L18.12 9.64L18.29 9.52L18.48 9.38L18.67 9.22L18.88 9.06L19.09 8.9L19.32 8.73L19.55 8.56L19.8 8.38L20.05 8.2L20.3 8.02L20.56 7.83L20.83 7.66L21.11 7.47L21.38 7.3L21.67 7.12L21.96 6.96L22.26 6.8L22.55 6.65L22.85 6.51L23.16 6.38L23.46 6.27L23.77 6.15L24.09 6.06L24.41 5.99L24.72 5.93L25.05 5.89L25.37 5.86L25.61 5.91L25.79 6.08L25.88 6.31L25.83 6.55L25.66 6.73L25.43 6.82L25.18 6.85L24.92 6.91L24.65 6.97L24.39 7.06L24.13 7.16L23.87 7.27L23.6 7.39L23.35 7.53L23.08 7.67L22.83 7.82L22.57 7.98L22.31 8.16L22.06 8.32L21.81 8.5L21.56 8.68L21.32 8.88L21.08 9.05L20.84 9.24L20.61 9.43L20.39 9.62L20.17 9.8L19.96 9.98L19.75 10.15L19.56 10.33L19.36 10.49L19.18 10.64L18.99 10.79L18.82 10.93Z"/></svg></a>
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
```

**Home link.** The leaf is the way back to the landing page (`https://tiedy.com/`) on every site, so no nav carries a 首頁 / Home link. The app name beside it, after a thin rule (parent │ app, like GitHub's org / repo), goes to the app's own home; the nav holds that app's pages.
The landing page itself (`/index.html` in this repo) is built from this theme and is the model for a new app's
home: `.hero`, `.cards`, `.notice`.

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
