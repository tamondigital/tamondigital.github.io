# tiedy theme

The look and behaviour every site under **tiedy.com** shares, so that 講經筆記 (`/dharma-notes/`), Dharma
Translations (`/dharma-translations/`) and any later app read as one place. It is taken from dharma-notes, the
reference implementation.

| File | What it holds |
|---|---|
| `tokens.css` | colours (light and dark), fonts, radius, page and rail widths |
| `chrome.css` | base styles, the header with its phone menu, text-size and light/dark controls, page widths, the 目次 rail, cards, pills, buttons, notice, segmented switch, footer |
| `chrome.js` | phone menu, light/dark toggle, text size (both remembered per device), 目次 highlight while reading |
| `logo.svg` | the tiedy mark as a standalone file: an off-white bodhi leaf on a near-black disc, the same as the favicon. For places outside the header (social avatars, documents). Headers draw the leaf inline instead (below), so it takes the text colour and fills its space |

## Using it in an app

The source of truth is this folder. An app keeps a **synced copy** (so its build never depends on the network or
on this repo being deployed) with a script that copies the files it uses in (`tokens.css`, `chrome.css`, `chrome.js`), e.g. `scripts/sync_theme.sh`.
Edit the theme here, then run every app's sync and rebuild; never edit an app's copy. App-specific styles go in
the app's own stylesheet, after the theme, and use the tokens (`var(--accent)`), never raw colours.

## Markup contract

In `<head>`, before any stylesheet paints, apply the saved choices (no flash of the wrong theme or size):

```html
<script>
  try {
    const t = localStorage.getItem("theme"); if (t) document.documentElement.dataset.theme = t;
    const f = Number(localStorage.getItem("font-scale")); if (f) document.documentElement.style.fontSize = Math.round(f * 100) + "%";
  } catch (e) {}
</script>
```

The header (labels in the site's own language; dharma-notes uses 選單 / 字體 / 深淺):

```html
<a class="skip" href="#main">Skip to content</a>
<header class="site-head"><div class="site-head-inner">
  <div class="brand">
    <a class="brand-mark" href="https://tiedy.com/" aria-label="tiedy 首頁"><svg viewBox="2.5 0 27 32" width="26" height="30" aria-hidden="true" fill="currentColor"><path d="M16 7.2C13 2.8 3.5 3.4 3.5 11.8C3.5 17.6 8.8 21 12.6 24.2C14.6 25.9 15.5 28 16 31C16.5 28 17.4 25.9 19.4 24.2C23.2 21 28.5 17.6 28.5 11.8C28.5 3.4 19 2.8 16 7.2Z"/><path d="M16 7.5V2" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></a>
    <span class="brand-sep" aria-hidden="true"></span><a href="…">App name</a>  <!-- an app only: a rule, then the app name to its own home; the tiedy home page shows the leaf alone -->
  </div>
  <!-- optional: one quick link that stays in the phone bar; give its copy in the nav class="head-dup" -->
  <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="site-nav"><span class="menu-icon" aria-hidden="true"></span>Menu</button>
  <nav id="site-nav" aria-label="Main">
    <a href="…">…</a>
    <span class="nav-settings">
      <span class="nav-label" aria-hidden="true">Text</span>
      <span class="font-size" role="group" aria-label="Text size">
        <button type="button" data-font="-1" aria-label="Smaller text">A<small>−</small></button>
        <button type="button" data-font="1" aria-label="Larger text">A<small>+</small></button>
      </span>
      <button class="theme-toggle" type="button" aria-label="Light or dark">◐<span class="nav-label" aria-hidden="true">Light / dark</span></button>
    </span>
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
