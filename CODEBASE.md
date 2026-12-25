# Cafe OneTen — CODEBASE

Maintainer guide for the Cafe OneTen website (`https://cafeoneten.com`). Read this first; then use [`SITEMAP.md`](SITEMAP.md) for per-route detail. Written 24 Nov 2026, last checked against the code 25 Dec 2026.

## Start here (for a new session or a new maintainer)

- **What it is:** the static website of a cafe in Hyderabad, plus a QR-code page for guests at the table. HTML, CSS and vanilla JS. No framework, database or login.
- **Three parts:** public pages (`/`, `/menu/`, ...), the guest page (`/table/`), and the menu data scripts (`_data/menu/`).
- **Before editing, read:** the hard rules in [section 1](#hard-rules) and the matching recipe in [section 6](#6-how-to-recipes).
- **A push to `main` goes live straight away.** Do not push without the maintainer's approval.
- **To find something:** page -> [section 3](#3-pages); script or style -> [How the code works](#how-the-code-works); what is unfinished -> [section 10](#10-open-items--owner-to-dos).
- This guide explains the code but does not copy it. If the two disagree, the code is right: fix this file.

## Contents

1. [Overview](#1-overview)
2. [Folder map](#2-folder-map)
3. [Pages](#3-pages), incl. [How the code works](#how-the-code-works)
4. [Diagrams](#4-diagrams)
5. [Design system](#5-design-system)
6. [How-to recipes](#6-how-to-recipes)
7. [SEO and AI visibility](#7-seo-and-ai-visibility)
8. [Links and accounts](#8-links-and-accounts)
9. [Caching and deploy](#9-caching-and-deploy)
10. [Open items and owner to-dos](#10-open-items--owner-to-dos)
11. [Change log](#11-change-log)

---

## 1. Overview

Cafe OneTen is an all-day cafe and rooftop restaurant in Nallagandla, Hyderabad. The site is a marketing site (home, menu, gallery, visit, story, FAQ, privacy) plus a guest-only **"At your table"** section at `/table/`, reached by scanning a QR code on the table.

**Stack:** hand-written static HTML, CSS and vanilla JavaScript. No framework, no bundler, no `package.json` at the root, no build step for the pages themselves. Served by Apache on Hostinger; behaviour is configured in `.htaccess`. Two small Python scripts in `_data/menu/` generate parts of `menu/index.html` and `llms-full.txt` (run by hand, committed output).

**Run locally**

```bash
cd Cafe110/Version-2
python3 -m http.server 8110
# open http://localhost:8110
```

`python3 -m http.server` ignores `.htaccess`, so redirects, headers and the `_data/` block do not apply locally. Use trailing-slash URLs (`/menu/`, not `/menu`).

### Hard rules

1. **No prices on any page.** This is a standing owner decision (May 2026). No dish prices in any HTML, JSON-LD or `/table/` page. (The "average cost for two, ₹1,300" and `priceRange` "₹₹" on the home page, FAQ and `llms.txt` are aggregate figures and are allowed.) The menu *images* in the modal still show prices because they are the printed menu pages; that is accepted. The **only** text exception is `/llms-full.txt`, a dated price list written for AI assistants. It is referenced only from `/llms.txt`, never linked from an HTML page, and not in `sitemap.xml`. Reason: prices change often and are wrong in stale search snippets, but AI assistants still get asked "how much is X" and should answer from a dated source. `build_menu.py` refuses to write if it detects a price, so prices cannot leak into `menu/index.html`. Before finishing any change, grep the HTML for `₹`: only `index.html` (3) and `faq/index.html` (6) should match.
2. **Trailing-slash folder URLs everywhere.** Internal links, canonicals, sitemap entries and JSON-LD all use `/menu/`, `/visit/`, etc. (Fixed sitewide in commit `f4c5318`; a missing slash caused a Search Console redirect error.) Every page is `folder/index.html`.
3. **Bump the `?v=` cache-busters on every asset change.** CSS and JS are cached for a month and images for a year (see [section 9](#9-caching-and-deploy)). If you edit a file and do not change its `?v=` in every page that references it, returning visitors keep the old copy.

Also: **no personal email addresses** or secrets in the repo (`.mcp.json` and `.env` are gitignored).

---

## 2. Folder map

```
Version-2/
├── index.html                 Home
├── 404.html                   Branded error page (noindex)
├── menu/ gallery/ visit/ story/ faq/ privacy/     one index.html each (public pages)
├── table/                     QR-only guest section (noindex)
│   ├── index.html             Landing: recommendations, feedback, menu, Wi-Fi, review, games, Instagram
│   ├── feedback/index.html    Anonymous feedback form (renders from js/table.js FEEDBACK config)
│   └── games/{sudoku,tic-tac-toe}/index.html
├── css/
│   ├── style.css              Whole public site (tokens at L20-38, @font-face at L2-14)
│   ├── table.css              /table/* only; own copy of tokens, "Cream cafe" theme
│   └── games.css              /table/games/* only, loaded after table.css
├── js/
│   ├── main.js                Nav, hamburger, scroll effects, MENUS modal (menu viewer)
│   ├── gallery.js             Gallery filter + <dialog> lightbox
│   ├── table.js               RECOMMENDATIONS, Wi-Fi sheet, FEEDBACK config + submit
│   └── games/                 ES modules: sudoku-{logic,game,bank,ui}.js, tictactoe-{logic,ui}.js,
│       ├── tests/             sudoku.test.mjs, tictactoe.test.mjs (node:test)
│       └── package.json       {"type":"module"} so node --test treats files as ESM
├── fonts/                     Self-hosted woff2 (Cormorant Garamond, Jost, Dancing Script)
│                              fonts.css here is NOT referenced by any page (check before deleting)
├── img/
│   ├── heroes/                Hero WebPs: hero-day-*, menu-hero-* (current, undated), menu-hero-nov-* (old, kept),
│   │                          story/visit/faq heroes (desktop + mobile)
│   ├── dishes/                Dish photos (WebP): home signature dishes + /table/ recommendations
│   │                          (26 files, incl. 3 "-sq" square crops for the rec cards)
│   ├── gallery/               33 gallery-page photos from the Dec 2026 client shoot (WebP, EXIF baked)
│   ├── interior/              4 interior/exterior shots (home + gallery "space")
│   ├── menu-pages/            Menu modal pages: food-1..11, bev-1..5, dessert-1..6 (WebP)
│   ├── logo/ favicon/ og/ story/    logo, icons (+manifest icons), OG image 1200x630, story images
├── src-assets/                Source masters, not used by any page (see src-assets/README.md).
│   │                          In git, so it is deployed, but .htaccess blocks it from the web
│   ├── oneten-white-logo-master.png (6250x6250), dish JPEGs, root-beer-float.png, November hero poster PNGs
│   └── qr/                    oneten-table-qr.svg (print) + .png -> https://cafeoneten.com/table/
│                              print/ = ready-to-print cards and stickers (PDF); table-card.html and
│                              sticker/sticker.html = their sources
├── _data/                     Build sources; blocked from the web by .htaccess
│   ├── menu/                  menu-data.json, prices.json, build_menu.py, build_llms_full.py, README.md
│   └── feedback/README.md     How the Google Form feedback is wired
├── .htaccess                  Redirects, headers, cache, _data block, clean URLs
├── robots.txt  sitemap.xml  sitemap-images.xml  llms.txt  llms-full.txt  manifest.json
├── SITEMAP.md                 Route-by-route detail (kept; this file does not duplicate it)
├── plan.md                    Plan for the /table/ + gallery work (Nov 2026)
├── OneTen Menu*.pdf           Canva exports (41-48 MB) + "OneTen Menu 2027 (small).pdf" for sharing; gitignored
└── Google Search Console/, cafeoneten.com-Coverage-*/, .playwright-cli/   gitignored exports/logs
```

Task history lives one level up in `../tasks/todo.md` (outside this folder).

---

## 3. Pages

Detail for each route is in [SITEMAP.md](SITEMAP.md). "Nav" means the top nav and mobile menu.

| Route | File | Purpose | Index | Nav | In `sitemap.xml` |
|---|---|---|---|---|---|
| `/` | `index.html` | Home: hero, story, signature dishes, menu modal entry, reviews, visit | index | logo link | yes |
| `/menu/` | `menu/index.html` | Menu viewer (modal), price-free text menu, Menu JSON-LD | index | yes | yes |
| `/gallery/` | `gallery/index.html` | 53 photos (18 food, 18 desserts, 17 space), filters, lightbox | index | yes | yes |
| `/visit/` | `visit/index.html` | Hours, map, booking buttons | index | yes | yes |
| `/story/` | `story/index.html` | Brand story | index | yes ("Our Story") | yes |
| `/faq/` | `faq/index.html` | 15 FAQs + FAQPage schema | index | yes | yes |
| `/privacy/` | `privacy/index.html` | Privacy policy | index (no snippet directives) | footer | yes |
| `/404` | `404.html` | Error page (`ErrorDocument 404`) | noindex, follow | no | no |
| `/table/` | `table/index.html` | Guest landing from QR: recommendations, menu, Instagram, review, feedback, Wi-Fi, games | **noindex, nofollow** | no | **no** |
| `/table/feedback/` | `table/feedback/index.html` | Anonymous feedback to Google Form | noindex, nofollow | no | no |
| `/table/games/sudoku/` | `table/games/sudoku/index.html` | Sudoku | noindex, nofollow | no | no |
| `/table/games/tic-tac-toe/` | `table/games/tic-tac-toe/index.html` | Tic-Tac-Toe | noindex, nofollow | no | no |
| `/llms.txt` | `llms.txt` | AI-readable site summary (no prices) | n/a | no | no |
| `/llms-full.txt` | `llms-full.txt` | Dated price list for AI (only price source) | n/a | no | no |

The `/table/` pages deliberately have no site nav or footer; only a slim logo header, a "Visit cafeoneten.com" link and a sticky bottom bar.

### How the code works

**Shared page parts.** There are no templates or includes. The nav, mobile menu, footer and sticky mobile Call/WhatsApp bar are copied into each public page, so a change to one must be made in all of them (`grep -rl nav-links --include='*.html' .` lists the 8 files).

**Page sections, in order**

| Page | Sections |
|---|---|
| Home | `#hero`, marquee, `#story`, `#food` (signature dishes), `#menu-gallery` (3 cards that open the menu viewer), `#menuModal`, `#experience`, `#menu-home`, `#reviews`, footer |
| Menu | poster hero, `#menu-gallery`, `.menu-page-section` (generated text menu), `#menuModal`, CTA strip, footer |
| Gallery | filter buttons, photo grid, `<dialog id="galleryLightbox">` |
| Story, FAQ, Visit | page hero, content, footer (Story and FAQ also have a CTA strip) |

**`js/main.js`** (all public pages): independent self-running blocks. Each one stops quietly if its elements are not on the page.

| Block | What it does |
|---|---|
| Hero slider | Inactive today: the home hero has one image and no dots, so it exits at once |
| Custom cursor | Gold dot and ring that follow the mouse. The site hides the native cursor, so a `<dialog>` must set `cursor: auto` |
| Nav scroll | Adds `.scrolled` to `#nav` after 60px |
| Reveal | Adds `.visible` to `.reveal*` elements as they scroll into view |
| Counters | Counts `.counter` up to its `data-target` |
| Smooth scroll | For same-page `#` links |
| Reviews slider | Prev/next, dots, auto-play; pauses on hover and touch |
| Menu modal | `MENUS` data plus the viewer: tabs, arrows, dots, swipe, keyboard (Esc, left, right). Below 768px it shows `pages` (one at a time), otherwise `spreads` (two side by side). Images load only when shown, apart from the first of each tab |
| Hamburger | Opens and closes the mobile menu |
| FAQ accordion | One answer open at a time |

**`js/gallery.js`** (`/gallery/`): filters by `data-cat`, and a lightbox that loads the full image from the link's `href`.

**`js/table.js`** (`/table/`, `/table/feedback/`): time-of-day greeting, recommendation cards from `RECOMMENDATIONS`, Wi-Fi dialog with copy buttons, and the feedback form built from `FEEDBACK.questions`. The form needs at least one answer, checks the optional phone number (10 digits), ignores bots through a hidden `#fb-website` field, then posts to Google and shows the thank-you message.

**`js/games/`** (ES modules): rules are kept apart from the screen, so they can be tested without a browser.

| File | Role |
|---|---|
| `sudoku-bank.js` | Puzzles by difficulty (easy, medium, hard) |
| `sudoku-logic.js` | Grid rules, conflicts, solved check |
| `sudoku-game.js` | Game state: `newState`, `reducer`, save and restore |
| `sudoku-ui.js` | `mountSudoku(root)`: draws the board; saves progress in localStorage `oneten-sudoku-v1` |
| `tictactoe-logic.js` | Rules and computer player: hard is unbeatable (minimax), easy is mostly random |
| `tictactoe-ui.js` | `mountTicTacToe(root)`: draws the board; saves the mode in localStorage `oneten-tictactoe-mode` |

**`css/style.css`** (about 1,970 lines): `/* ── NAME ── */` headings mark each block: fonts, tokens, nav, heroes, home sections, menu text, FAQ, 404, footer, menu gallery and modal, hamburger, responsive, gallery page. Main breakpoints: 1024, 768 and 600px. Animations respect `prefers-reduced-motion`.

---

## 4. Diagrams

### (a) Site map

```mermaid
graph TD
    HOME["/ Home"]
    subgraph PUBLIC["Public, indexed, in nav + sitemap"]
        MENU["/menu/"]
        GAL["/gallery/"]
        VISIT["/visit/"]
        STORY["/story/"]
        FAQ["/faq/"]
        PRIV["/privacy/ (footer)"]
    end
    subgraph TABLE["QR-only, noindex, not in nav or sitemap"]
        T["/table/"]
        FB["/table/feedback/"]
        SDK["/table/games/sudoku/"]
        TTT["/table/games/tic-tac-toe/"]
    end
    HOME --> MENU
    HOME --> GAL
    HOME --> VISIT
    HOME --> STORY
    HOME --> FAQ
    T --> FB
    T --> SDK
    T --> TTT
    T -->|"View menu"| MENU
    T -.->|"Visit cafeoneten.com"| HOME
```

### (b) Menu data pipeline

```mermaid
graph LR
    PDF["Canva PDF<br/>OneTen Menu 2027.pdf"] -->|"pdftoppm + WebP"| PAGES["img/menu-pages/*.webp"]
    PAGES --> MENUS["MENUS in js/main.js"]
    MENUS --> MODAL["Menu modal<br/>home + /menu/"]
    PDF -.->|"transcribe by hand"| MD["_data/menu/menu-data.json"]
    PDF -.->|"transcribe by hand"| PR["_data/menu/prices.json"]
    MD -->|"build_menu.py"| MENUPG["menu/index.html<br/>text menu + JSON-LD<br/>between MENU: marker comments"]
    PR -->|"build_llms_full.py"| FULL["llms-full.txt<br/>only place with prices"]
    LLMS["llms.txt"] -->|"links to"| FULL
```

ASCII: `PDF -> img/menu-pages -> MENUS -> modal`; `menu-data.json -> build_menu.py -> menu/index.html`; `prices.json -> build_llms_full.py -> llms-full.txt <- llms.txt`.

### (c) Table QR flow

```mermaid
graph TD
    QR["QR on table<br/>src-assets/qr/"] --> T["/table/"]
    T --> R1["1-3 Food, Drink, Dessert recommendations<br/>(js/table.js RECOMMENDATIONS)"]
    T --> R3["4 View menu"]
    T --> R8["5 Instagram"]
    T --> R5["6 Google review"]
    T --> R2["7 Leave feedback"]
    T --> R4["8 Wi-Fi sheet (dialog)"]
    T --> R6["9 Sudoku"]
    T --> R7["10 Tic-Tac-Toe"]
    R2 --> FB["/table/feedback/"]
    R3 --> MENU["/menu/"]
    R5 --> GR["Google review page"]
    R6 --> SDK["/table/games/sudoku/"]
    R7 --> TTT["/table/games/tic-tac-toe/"]
    R8 --> IG["instagram.com/cafe.oneten"]
    T --- BAR["Bottom bar: Menu, Review, Play, Directions"]
```

Row order (set 25 Dec 2026 by the owner) is the order of the `<li>` blocks in `table/index.html`: View Menu, Instagram, Google review, Anonymous feedback, Wi-Fi, Sudoku, Tic-Tac-Toe. To reorder, move whole `<li>` blocks; nothing in the JS depends on the order. The bottom bar links to `/menu/`, the review link, `/table/games/sudoku/` and the Maps link.

### (d) Which files each page loads

```mermaid
graph LR
    PUB["Public pages<br/>home, menu, gallery, visit,<br/>story, faq, privacy, 404"] --> ST["css/style.css"]
    PUB --> MJ["js/main.js"]
    GAL["/gallery/"] --> GJ["js/gallery.js"]
    MJ --> MP["img/menu-pages/"]
    TB["/table/ and<br/>/table/feedback/"] --> TC["css/table.css"]
    TB --> TJ["js/table.js"]
    GM["/table/games/*"] --> TC
    GM --> GC["css/games.css"]
    GM --> UI["js/games/*-ui.js"]
    UI --> LG["js/games/*-logic.js,<br/>sudoku-game.js, sudoku-bank.js"]
    ST --> FO["fonts/"]
    TC --> FO
```

### (e) From edit to live site

```mermaid
graph LR
    E["Edit files"] --> V["Bump ?v= on<br/>changed assets"]
    V --> L["Check at<br/>localhost:8110"]
    L --> A["Maintainer approves"]
    A --> P["Push to main<br/>on GitHub"]
    P --> H["Hostinger pulls<br/>automatically"]
    H --> S["cafeoneten.com"]
    S --> G["Resubmit sitemap in<br/>Search Console"]
```

### (f) Feedback flow

```mermaid
graph LR
    P["/table/feedback/<br/>guest taps 1-10 meters"] --> C["FEEDBACK config<br/>js/table.js"]
    C -->|"POST no-cors, fire and forget"| GF["Google Form<br/>formResponse"]
    GF --> SH["Sheet tab<br/>Form Responses 1"]
    SH --> DV["Sheet tab<br/>Daily view"]
    DV --> M["Maintainer reads daily"]
    M --> O["Forwards to owner"]
```

There is **no sign-in, no database and no server-side script**: the page renders its questions from the `FEEDBACK` config and POSTs the answers straight to Google. The response is opaque (no CORS headers), so the page cannot tell whether the POST succeeded. Full wiring in [`_data/feedback/README.md`](_data/feedback/README.md).

> **CSP:** the `.htaccess` Content-Security-Policy allows `connect-src 'self' https://docs.google.com`, so the feedback `fetch()` is permitted on the live host. If the form ever moves to another service, add its domain to `connect-src`. After each deploy, submit once on the live `/table/feedback/` page and confirm a row lands in the Sheet.

---

## 5. Design system

### Colour tokens

Defined in `css/style.css` L20-38 (`:root`) and copied into `css/table.css` (which does not load `style.css`).

| Token | Hex | Use |
|---|---|---|
| `--gold` | `#C8952A` | Accent, buttons, `theme_color` in `manifest.json` |
| `--gold-light` | `#E8B84B` | Hover/highlight |
| `--gold-deep` | `#9A6E18` | Gold on light backgrounds |
| `--espresso` | `#1C120A` | Dark background, `theme-color` meta, manifest `background_color` |
| `--espresso-2` | `#2A1A0E` | Dark panels |
| `--espresso-3` (`--espresso-mid`) | `#3B2A18` | Dark cards |
| `--cream` | `#F7F2E6` | Page background |
| `--cream-warm` (`--cream-2`) | `#EDE4D0` | Warm panels |
| `--sand` | `#D4C09A` | Borders, muted |
| `--sage` | `#6B7C5A` | Botanical accent (style.css only) |
| `--marble` | `#F5F3EF` | Light surface (style.css only) |
| `--charcoal` | `#2C2825` | Body text |

`table.css` adds `--muted-on-dark #C2B19A`, `--muted-on-cream #5E4D39`, `--card #FFFFFF`, `--gold-line rgba(200,149,42,.35)`, `--warm-shadow`, `--radius 18px`, `--col 560px`, `--bar-h 64px`. `games.css` adds `--sdk-bad #B4472B` (wrong Sudoku cell) and the `--cell-line*` grid lines.

### Fonts

All three families are **self-hosted woff2** in `/fonts/`; the live pages load no Google Fonts CSS.

| Variable | Family | Files |
|---|---|---|
| `--font-serif` | Cormorant Garamond | `cormorant-garamond-300/400/500.woff2`, `cormorant-garamond-italic-300/400.woff2` |
| `--font-sans` | Jost | `jost-200/300/400/500/600.woff2` |
| `--font-script` | Dancing Script | `dancing-script-400/600/700.woff2` |

- **How they load:** the 13 `@font-face` rules are at the top of `css/style.css` (L2-14, `font-display: swap`). Each public page preloads three files in `<head>` (`story/index.html`: `dancing-script-700`, `cormorant-garamond-400`, `jost-300`, all `as="font" type="font/woff2" crossorigin`).
- **CSS is non-blocking:** `<link rel="preload" href="/css/style.css?v=2612b" as="style" onload="this.onload=null;this.rel='stylesheet'">` with a `<noscript>` fallback.
- **No Google Fonts.** All fonts are self-hosted woff2 in `/fonts/` (the CSP is `font-src 'self'`, so a Google Fonts link would be blocked). `404.html` used to link Google Fonts; that was removed on 24 Nov 2026 because it loads `style.css`, which already has the `@font-face` rules.
- **Table pages:** they don't load `style.css`, so `css/table.css` starts with its own copy of the same 13 `@font-face` rules (added 24 Nov 2026). If you add or change a font file, update both `style.css` and `table.css`.

### The table pages' "Cream cafe" theme

`/table/*` is a light theme, unlike the dark-espresso public site: cream page (`--cream`), white rounded cards (`--card`, 18px radius, thin gold border, soft warm shadow), gold icon tiles, espresso text. One 560px mobile-first column, rows at least 72px tall, sticky bottom bar. The body class is `body.tbl`; layout classes are prefixed `tbl-*`, feedback `fb-*`, games `game-*`/`sdk-*`.

### Icons

Inline SVG in the HTML (no icon font, no sprite file, no external requests). Copy an existing `<svg>` from the same page when adding a row.

---

## 6. How-to recipes

### Update the menu from a new PDF

Last done for `OneTen Menu 2027.pdf` (26 pages, exported 25 Dec 2026). **First diff the new PDF against the previous one** (`pdftotext -layout` + `diff`) and re-export only the pages that changed.

PDF page -> image (November and 2027 PDFs): p3-8 = `dessert-1..6`, p9-13 = `bev-1..5`, p14-17 = `food-1..4`, p18-19 = `food-5..6`, p21-25 = `food-7..11`. **p20 is skipped**: it repeats the Fresh Bread page (p17).

1. **Export pages.** Per `src-assets/README.md`:
   `pdftoppm -r 150 -f N -l N -png -singlefile 'OneTen Menu 2027.pdf' out`, then save as WebP (`quality=82, method=6`, about 1241x1755). Name them `food-1..N`, `bev-1..N`, `dessert-1..N` in `img/menu-pages/`; delete any pages no longer used (November removed `bev-6/7`). Skip Welcome/Index/story pages.
2. **Update `MENUS` in `js/main.js`** (starts around L234). Each section (`food`, `bev`, `dessert`) has `pages` (mobile: one portrait page at a time) and `spreads` (desktop: arrays of one or two pages shown side by side). Re-pair spreads so the section poster opens a spread. Give **every** image ref a new `?v=` (currently `?v=2612`), then bump `main.js?v=` on **all 8 pages** that load it, or returning visitors keep the old menu for up to a month.
3. **Update the page previews** (gallery cards and counts) in `index.html` and `menu/index.html`, using the new `?v=`. Tab counts are computed by `updateTabCounts()`, which iterates the `MENUS` keys.
4. **Edit the text-menu data:** `_data/menu/menu-data.json` (names, descriptions, tags only; no prices). Run
   `python3 -I _data/menu/build_menu.py`
   It rewrites the blocks between `<!-- MENU:TEXT:START/END -->` and `<!-- MENU:JSONLD:START/END -->` in `menu/index.html`, and refuses to write if it finds a price. Safe to re-run.
5. **Update prices:** edit `_data/menu/prices.json` (bump `as_of` and `source`), then (the "Prices as of" line is generated from `as_of`) run
   `python3 -I _data/menu/build_llms_full.py`
6. **Update `llms.txt`, `SITEMAP.md`** descriptions and any hours the PDF states (November: breakfast Mon-Thu 8-5, Fri-Sun 8-1).
7. **Bump `?v=`** on `css/style.css` if CSS changed (all pages) and on every menu image ref (`MENUS`, previews).
8. **Verify:** JSON-LD parses on every page, every `img/menu-pages/*` ref resolves with no orphans, no `₹` in any HTML, modal opens and each tab flips, no console errors.

### Change the recommendations

`/table/` has **three collapsible rows**: OneTen Food, Drink and Dessert Recommendations. Each opens its own swipe row.

1. Edit `RECOMMENDATIONS` at the top of `js/table.js`. It has three lists: `food`, `drinks`, `desserts`. Each entry: `name` (required), optional `img` (with `?v=`), `w`, `h` (image pixel size, avoids layout shift) and `badge` (chip text; defaults to "Bestseller").
2. **No photo yet?** Leave out `img`: the card shows a gold line icon (plate, cup or cake) on espresso instead.
3. The `1/5` counters are automatic (from each list's length). The row subtitles ("What we love pouring") are plain text in `table/index.html`. An **empty list hides its row**.
4. `table/index.html` holds only the three empty `<ul data-recs="food|drinks|desserts">` lists; all cards are rendered by JS, so there is nothing to mirror in HTML.
5. New photo: put a WebP in `img/dishes/` named `<dish>-cafe-oneten.webp` (JPEG master in `src-assets/`).
6. Bump `table.js?v=` on `/table/` and `/table/feedback/` (currently `2612c`).

Current picks (Dec 2026, from the client): food (Truffle Mushroom Burger, Artichoke & Spinach Pizza, Aglio e Olio Spaghetti, Cajun Paneer Rice Bowl, Paneer Steak & Mash), drinks (Mont Blanc, Earl Grey Cloud Matcha, Pistachio Latte, 100 Plus, Root Beer Float), desserts (Pistachio Raspberry, Medovik, Lamington, Crème Brûlée, Belgian Slice). The 3 food cards use **square crops** (`<dish>-sq-cafe-oneten.webp`, 900×900) so wide platter shots aren't cropped awkwardly; the gallery keeps the full versions.

### Change the feedback questions

Follow [`_data/feedback/README.md`](_data/feedback/README.md). In short: edit the Google Form first, then the `FEEDBACK.questions` array in `js/table.js` (`key`, `type`, `label`, `entry`), then bump `table.js?v=`. Question types: `scale`, `text`, `phone`, `choice`.

Current questions: Food, Coffee & drinks, Service, Ambience, Value for money (1-10 meters), an optional comment and an optional contact number. The owner has mentioned removing something here; details to follow (see [open items](#10-open-items--owner-to-dos)).

### Change Wi-Fi, review link, Maps, Instagram

| What | Where |
|---|---|
| Wi-Fi name and password (currently `OneTen First Floor` / `thankyou110`) | `table/index.html`, the `#wifi-sheet` dialog: both the visible `<p class="cf-value">` **and** the `data-copy="..."` attribute on each Copy button |
| Google review link (now the official `https://g.page/r/CSrKRDuavDqUEAE/review`) | `table/index.html`, review row (about L132) **and** the bottom-bar review link (about L255) |
| Maps link (Directions) | `https://maps.app.goo.gl/hsdGhktTJDioT9mF8` in the `/table/` bottom bar, plus the home/visit/nav pages (11 occurrences across the site; use a find-and-replace) |
| Instagram | `https://www.instagram.com/cafe.oneten/` (17 occurrences across public pages, `/table/` and JSON-LD `sameAs`; the real handle is `cafe.oneten`) |
| Booking links | Dineout (Swiggy), Zomato, EazyDiner: see [section 8](#8-links-and-accounts); they repeat on most pages |

### Swap the menu hero poster

1. Put the source PNG in `src-assets/` and export WebPs with `cwebp -q 82` to `img/heroes/` (current: `menu-hero-desktop.webp` 1672x941, `menu-hero-mobile.webp` 852x1846).
2. In `menu/index.html` change the two `<link rel="preload" as="image" ...>` lines (about L37-38) and the `<picture>` `<source>`/`<img>` (about L982-984), including `width`/`height` and the `alt` text, with a new `?v=`.
3. The current poster just says "Menu", so it does not go out of date.
4. **Keep the old files:** the November Edition poster (`menu-hero-nov-*.webp`) stays in `img/heroes/`.

### Add a gallery photo

The gallery (53 photos as of Dec 2026) pulls from `img/gallery/` (its own shoot), plus some `img/dishes/` and `img/interior/` shots. The lightbox loads the full image from the `<a href>` while the grid shows the `<img src>` — same file today, so the grid downloads the full image (see the thumbnail idea in [open items](#10-open-items--owner-to-dos)).

1. Add the WebP to `img/gallery/` (or `img/dishes/` for a dish, `img/interior/` for space); keep the master in `src-assets/` or the client Drive folder.
2. **EXIF caveat:** `sips -Z` **silently drops some phones' EXIF rotation** (it bit `img/gallery/lamp-lit-tables` — a sideways photo). Convert with orientation baked in — `python3 -c "from PIL import Image,ImageOps; ImageOps.exif_transpose(Image.open('in.jpg')).save('out.webp','WEBP',quality=82,method=6)"` — or verify every converted image looks upright. The repo's Dec-2026 conversions used `sips -Z 1600 … && cwebp -q 82 -m 6`.
3. In `gallery/index.html` copy a `<figure class="gallery-item" data-cat="food|desserts|space">` block: set `href` (full image, with `?v=`) and `data-caption` on the `<a>`, `src`, `alt`, `width`, `height` and `aspect-ratio` on the `<img>`, and the `<figcaption>`. `data-cat` must match a filter button's `data-filter`.
4. Add the image to `sitemap-images.xml` under `/gallery/` (its gallery block mirrors the page).
5. Bump `gallery.js?v=` / `style.css?v=` only if you changed them. `js/gallery.js` needs no change.

### Add a new page

1. Create `<folder>/index.html` by copying a short existing page (e.g. `story/index.html`): title, description, canonical (`https://cafeoneten.com/<folder>/`), robots meta, OG/Twitter tags, font preloads, `style.css?v=`, BreadcrumbList JSON-LD.
2. Add the link to the **desktop nav and the mobile menu in every page** (both `<ul class="nav-links">` and `.nav-mobile-menu`), with `class="active"` on the new page only. There are 8 files with a nav; grep for `/gallery/` to find them all.
3. Add the URL (trailing slash) to `sitemap.xml`, and images to `sitemap-images.xml` if any.
4. Add a line to `llms.txt` (page list) and describe the route in `SITEMAP.md`.
5. If the folder name should work without a slash, add it to the clean-URL `RewriteRule` in `.htaccess` (currently `menu|visit|story|faq`; `gallery` and `privacy` rely on Apache's directory handling).
6. Check no `₹`, trailing slashes, and bump `?v=`.

### Run the game tests

```bash
cd js/games && node --test
```
Runs `tests/sudoku.test.mjs` and `tests/tictactoe.test.mjs` with Node's built-in runner. Last run: 57/57 passing. The logic files are ported unchanged from the Seven Midway Plaza site; the UI files (`*-ui.js`, loaded by an inline `<script type="module">` in each game page) are separate.

### Regenerate the QR code

The QR encodes `https://cafeoneten.com/table/`. Files: `src-assets/qr/oneten-table-qr.svg` (use for print, scales cleanly) and `oneten-table-qr.png`. To regenerate, use any QR generator with that exact URL (trailing slash) and overwrite both files. How the current files were generated is not recorded. The print files in `src-assets/qr/print/` contain the QR too, so re-export them if it changes. Always scan a printout before sending it to print.

---

## 7. SEO and AI visibility

**JSON-LD per page**

| Page | Types |
|---|---|
| `/` | Restaurant (with AggregateRating, GeoCoordinates, PostalAddress, OpeningHoursSpecification, LocationFeatureSpecification, ReserveAction/FoodEstablishmentReservation), Organization, ContactPoint |
| `/menu/` | Menu / MenuSection / MenuItem (generated by `build_menu.py`, no prices), BreadcrumbList, Organization |
| `/faq/` | FAQPage (Question/Answer), BreadcrumbList, Organization |
| `/visit/`, `/story/`, `/gallery/`, `/privacy/` | BreadcrumbList, Organization (ContactPoint) |
| `/table/*`, `404.html` | none (noindex) |

**Sitemaps:** `sitemap.xml` lists the 7 public URLs (with trailing slashes); `sitemap-images.xml` lists key images per page. Both are declared in `robots.txt`. `/table/*`, `404`, `llms*.txt` are intentionally absent.

**robots.txt:** `User-agent: *` allow `/`, disallow `/admin/` (no such folder exists), plus explicit `Allow: /` for GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot and Google-Extended.

**llms.txt vs llms-full.txt:** `llms.txt` is the human-readable summary for AI assistants (facts, hours, page list, FAQ), maintained by hand, and contains no per-dish prices. `llms-full.txt` is generated from `prices.json` and holds the dated price list; `llms.txt` points to it. Both are served as `text/plain; charset=utf-8`.

**`/table/` is `noindex, nofollow`** and **excluded from the sitemap** because it is a guest-only utility reached by QR: it has no value in search, would dilute the site's index, and its games and feedback form should not be crawled or submitted by bots. Do not add it to the nav, sitemap or `llms.txt`. (A noindex page listed in a sitemap also triggers a Search Console warning.)

**After every deploy that changes content:** in Google Search Console resubmit `https://cafeoneten.com/sitemap.xml` (and `sitemap-images.xml`) and use *URL Inspection > Request indexing* for the changed pages (home and `/menu/` at minimum).

---

## 8. Links and accounts

| What | URL |
|---|---|
| Live site | https://cafeoneten.com |
| GitHub repo | https://github.com/mahesh9403/Cafe-110-v2 |
| Google Maps | https://maps.app.goo.gl/hsdGhktTJDioT9mF8 |
| Google review (official, on `table/index.html`) | https://g.page/r/CSrKRDuavDqUEAE/review |
| Instagram | https://www.instagram.com/cafe.oneten/ |
| Dineout (Swiggy) | https://www.swiggy.com/restaurants/oneten-nallagandla-beeramguda-hyderabad-1320827/dineout |
| Zomato | https://www.zomato.com/hyderabad/oneten-nallagandla (also `/menu`, `/book`) |
| EazyDiner | https://www.eazydiner.com/hyderabad/oneten-nallagandla-hyderabad-712052 |
| Cafe WhatsApp / phone | https://wa.me/918977641020 and `tel:+918977641020` |
| Developer credit (footer) | https://wa.me/917893746635 |
| Feedback Google Form (edit) | https://docs.google.com/forms/d/1V7okqAPia_qdlvLotpJwQYKVm2VomXUP98JkRZP5-yI/edit |
| Feedback response Sheet | https://docs.google.com/spreadsheets/d/1vtvNfI4Q2KC5QAPUwjhLvkS84fGURzycABtbP6v6K5g/edit |
| Form public POST URL (`FEEDBACK.action` in `js/table.js`) | https://docs.google.com/forms/d/e/1FAIpQLSekyPiCMtivYumPZJS0tZwzvsFy4HTS6MTR2UtzETsAiCmCkA/formResponse |
| Map embed (visit page) | https://maps.google.com/maps?q=Cafe+OneTen,+Nallagandla,+Hyderabad&t=&z=17&ie=UTF8&iwloc=B&output=embed |

The Google Form and its response Sheet **belong to the site maintainer's Google account**, not to the cafe. Access is by that account only; keep that in mind when handing the site over (transfer ownership or re-create the form and update `FEEDBACK` in `js/table.js`). Hosting, domain and Search Console account owners: TBD, check with the owner.

---

## 9. Caching and deploy

**`.htaccess` summary**

- `Options -Indexes`; `ErrorDocument 404 /404.html`.
- One-hop 301 to `https://cafeoneten.com` for HTTP and `www.`.
- `_data/`, `src-assets/` and all `*.md` files return 403. Menu sources, `prices.json` and the feedback README are never public.
- Clean URLs for `menu|visit|story|faq`.
- `.txt` served as UTF-8 plain text.
- Security headers: X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy, and a CSP (`default-src 'self'`; images/frames only from google.com and maps.google.com; `style-src` and `script-src` allow `'unsafe-inline'`; `connect-src 'self' https://docs.google.com` (feedback form); `form-action 'self'`). **Any new third-party resource must be added to the CSP** (see the feedback caveat in section 4f).
- Gzip for text types.
- **Cache:** images (webp, jpeg, png, svg, ico, gif) and fonts: 1 year, `immutable`. CSS and JS: 1 month (`max-age=2592000`). HTML: no explicit rule.

**Why `?v=` busters exist.** Because CSS/JS live 1 month and images 1 year, the filename alone is not enough. Changing the query string makes the browser fetch a new copy. Current values:

| Asset | Value | Where used |
|---|---|---|
| `css/style.css` | `?v=2612b` | 15 refs, all public pages (bumped for the menu poster-hero mobile overlap fix) |
| `js/main.js` | `?v=2612` | 8 public pages |
| `js/gallery.js` | `?v=2611` | `/gallery/` |
| `css/table.css` | `?v=2611j` | 4 refs, `/table/*` |
| `css/games.css` | `?v=2611e` | 2 game pages |
| `js/table.js` | `?v=2612c` | `/table/`, `/table/feedback/` |
| Menu page images | `?v=2612` | `MENUS` in `main.js`, page previews |
| Menu hero | `?v=2611` | `/menu/` |
| `RECOMMENDATIONS` + gallery images | `?v=2612` | `js/table.js` recs, `img/gallery/*` and `img/dishes/*` on `/gallery/` (lamp-lit-tables is `?v=2612b` — re-rotated) |

Convention: `YYMM` plus a letter that increments per change (`2611c` -> `2611d`). When you change a file, change the string in **every** page that references it (`grep -rn "style.css?v=" --include=index.html .`).

**Deploy.** Hosting is Hostinger (Apache). **Deploy = push to GitHub `main`:** the repo is connected to Hostinger, which auto-pulls on push, so a push to `main` updates the live site — no manual upload. No other CI. Gitignored items (`OneTen Menu*.pdf`, `Google Search Console/`, `.playwright-cli/`) are not in the repo so they never deploy; `_data/` is committed but `.htaccess` blocks it from the web. `*.md` and `src-assets/` are blocked the same way. **Everything else in git is public once pushed.** The client's source photos live outside the repo in `../Mahesh/` (not committed).

**Git.** Remote `https://github.com/mahesh9403/Cafe-110-v2`, branch `main`. Commit pages, assets and `_data/`; PDFs and exports are gitignored.

---

## 10. Open items / owner to-dos

From `../tasks/todo.md` and `plan.md`:

- [x] **Real recommendations + drink photos.** Done Dec 2026 from the client shoot (see "Change the recommendations"). Root Beer Float (5th drink) added 25 Dec 2026.
- [x] **Real Wi-Fi name and password.** Now `OneTen First Floor` / `thankyou110` in `table/index.html`.
- [x] **Official `g.page/r/...` review link.** Now `https://g.page/r/CSrKRDuavDqUEAE/review` in both places.
- [x] **Real gallery photos.** Done Dec 2026 — 53 photos from the client shoot in `img/gallery/` (+ some `img/dishes/`, `img/interior/`). "Coming soon" note removed. Owner may still prune the set.
- [ ] **Gallery grid serves full-size images (page ~6 MB fully scrolled, still < 9 MB).** Optional optimization deferred (owner decided it's fine): 600px thumbnails for the grid would cut it to ~1 MB with no quality loss, since the lightbox loads the full image from the `<a href>`.
- [x] **Evergreen menu hero badge.** Done Dec 2026: back to the undated "Menu" poster.
- [ ] **2027 menu questions for the cafe:** does "Made with Oat Milk & Vanilla" cover every matcha (Classic is listed as water/milk)? Cajun Paneer rice lost its Bestseller label in the PDF but its `/table/` card still says Bestseller (the default chip). PDF typos: "Plese select", "Creame".
- [ ] **Menu questions for the cafe:** p17 vs p20 avocado-toast add-on (p17 "Sunny side up" vs p20 "Mushrooms or Sunny side up"; text menu follows p17); nut icons on Pandan Kaya Toast, Mushroom Toast, Bread Basket, Harvest Pumpkin Soup, Mediterranean Greek (and Thick Toast, tagged from its description); Okra Chips peanut mention dropped.
- [ ] **Google Form header image** (cosmetic, on the form itself).
- [ ] **QR print:** print and scan-test the QR from `src-assets/qr/`.
- [ ] **Pre-existing, untouched:** home meta/OG/schema and `<h1 class="sr-only">` still say "All-Vegetarian" and the FAQ schema answers "100% vegetarian" while the visible FAQ says eggs and dairy are served; home signature-dish gallery and `llms.txt` still list Fruit Cake Slice (not on the 2027 menu); menu modal focus-trap/tabpanel gaps.
- [x] **Internal docs were public.** Fixed 25 Dec 2026: `.htaccess` returns 403 for `*.md` and `src-assets/`.
- [ ] **Anonymous feedback page:** the owner wants something removed; details to follow.
- [ ] **Confirm the Root Beer Float photo.** The supplied photo shows a pale green milky drink, which does not look like root beer with ice cream.
- [ ] **Average cost for two (₹1,300):** still right with the 2027 prices? Home, FAQ and `llms.txt`.
- [ ] **After deploy:** submit one test on the live `/table/feedback/` page, check the row lands in the Sheet, then delete it.

---

## 11. Change log

| Date | Change |
|---|---|
| 25 Dec 2026 | 2027 menu (`OneTen Menu 2027.pdf`): 11 menu-page WebPs re-exported, `menu-data.json` and `prices.json` updated (Tiramisu latte and Coconut Cloud matcha added, five Bestseller tags removed), undated menu hero restored, menu images and `main.js` at `?v=2612`; `/table/` rows reordered (menu, Instagram, review, feedback, Wi-Fi, games) and Root Beer Float added as the 5th drink; `.gitignore` now covers `OneTen Menu*.pdf`; `.htaccess` blocks `*.md` and `src-assets/`. |
| 3 Dec 2026 | `a0efa25`: Fix: on mobile (≤768px) the menu **poster hero** was clamped to one viewport (`.page-hero{height:100svh}` outranked `.page-hero--poster{height:auto}` by source order at equal specificity), so with `overflow:visible` the poster bottom and the "Book on Dineout" band spilled over `#menu-gallery`. Changed the poster selector to `.page-hero.page-hero--poster` (double class) so it wins at every breakpoint. Pre-existing since the poster hero (`9fbaec7`). Cache buster `style.css` → `2612b`. |
| 2 Dec 2026 | `3c8fa53`: Real content from the client Drive shoot: `RECOMMENDATIONS` (5 food / 4 drinks / 5 desserts, 3 food cards use square crops), real Wi-Fi + official `g.page` review link on `/table/`, and a 53-photo `/gallery/` from `img/gallery/` (+ dishes/interior). Fixes: lightbox cursor over the modal `<dialog>` (`style.css`), lamp-lit-tables EXIF rotation (`sips -Z` had dropped it), `sitemap-images.xml` regenerated to match. Cache busters `style.css` `2612a`, `table.js` `2612b`, new images `?v=2612`. |
| 25 Nov 2026 | `bcdcda0`, `2f725cc`: `/table/` recommendations split into Food, Drinks and Desserts rows under the "OneTen recommendations" heading. |
| 24 Nov 2026 | `9fbaec7`: November menu (22 menu-page WebPs, `MENUS`, text menu and JSON-LD from `menu-data.json`), November poster hero, AI price list (`prices.json`, `llms-full.txt`), `/table/` QR section (recommendations, Wi-Fi, review, Sudoku, Tic-Tac-Toe), `/gallery/` page, QR assets. |
| 24 Nov 2026 | Feedback wired to a Google Form (`FEEDBACK` config in `js/table.js`, `_data/feedback/README.md`) and `table.css`/page tweaks. `543c4d5`; this `CODEBASE.md` was added in the same commit. |
| 25 Jul 2026 | `a1198d4` source masters moved to `src-assets/`, GSC exports gitignored; `91da1fa` menu refresh from the July PDF, Desserts tab added. |
| 1 Jun 2026 | `f4c5318` trailing slashes added to all internal links. |
| 28 May 2026 | `5537280` `llms.txt` added; `113a242` sitemap trailing-slash fix for GSC. |
| 23 May 2026 | `f9fc7a1`, `b111dba`, `453ca50`, `804ea41`, `4529bf6`: WhatsApp link restored in sticky CTA, "Book on Dineout" replaces WhatsApp reserve, hero images updated and night slide removed, menu prices dropped. |
| 18-19 May 2026 | `7fdab2a` initial upload of Cafe 110 v2; `0c042ae` render-blocking CSS/image/redirect perf fixes; `e2d4d89` `.gitignore`. |
