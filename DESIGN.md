# Catálogo virtual book design system

The rules for how the virtual book in `book/` looks and sounds. Read this before you change `book/style.css`, the page drawing in `book/book.js` (`drawFace` and its helpers), or the link-preview card in `functions/og.js`, and update it when a rule changes.

Decided 2026-11-22. The values below are the ones `book/style.css` uses from that date.

**Contrast rule:** text needs at least **4.5:1** against its background (3:1 for text 24 px and up, or 19 px bold and up). Icons need **3:1**. Check both themes.

## 1. The idea

**The 1849 Catálogo on a reading-room table, under one lamp.** The screen is the room: a plain archive wall, a pool of light, and the book lying open in it. Words and controls sit straight on the wall or on the page, with no cards or boxes around them, so the book has the room to itself. It should feel like handling a real book in an archive, not like using a database or a reader app.

- **The signature detail is the book itself:** every page is set in IM Fell, the type of the period, and the prologue happens inside it (the camera goes down onto the page, the story is written on its paper, a page turns, and the camera comes back out to the room).
- **One accent, bronze ink** (gold at night). It marks the single main action on a screen, a drop cap, a focused control. Never two accent fills side by side.
- Colour means something: the four certainty shades (section 2) say how sure a reading is, and nothing else uses them.
- **Deliberate exceptions:**
  - **Warm paper** for the book's pages and the prologue's page, because the concept is a printed book. The room around it is a cool grey-green, not cream.
  - **Status chips** ("Likely", "Best guess") are pill-shaped, because they are labels, not buttons. Buttons have small square-ish corners.

## 2. Colour

Design tokens are the CSS variables in `:root` of `book/style.css`. Always use a token, never a raw colour, so dark mode keeps working. Dark is "the same room at night": the wall goes dark, the lamp turns warm, and the paper stays paper, only dimmer.

### Base

| Token | Light | Dark | Use for |
|---|---|---|---|
| `--bg` | `#d9ddd4` | `#15130f` | The wall |
| `--pool` | `rgba(255,255,250,.6)` | `rgba(170,125,60,.22)` | The lamp's light on the wall, where the book lies |
| `--panel` | `#eff1ec` | `#24201a` | Dialogs, the search box and its results |
| `--ink` | `#22201a` | `#efe7d4` | Main text on the wall and in dialogs |
| `--muted` | `#4f4c43` | `#b8ab90` | Secondary text, placeholders, sources |
| `--line` | `rgba(34,32,26,.18)` | `rgba(239,231,212,.18)` | Borders and dividers |
| `--tint` | `rgba(34,32,26,.07)` | `rgba(255,255,255,.07)` | Quiet fills: a pressed or hovered control, an answer row |
| `--scrim` | `rgba(20,18,14,.4)` | `rgba(0,0,0,.55)` | Behind an open dialog |
| `--toast`, `--toast-ink` | `#22201a` / `#efe7d4` | `#efe7d4` / `#22201a` | Toasts and labels on the shut book |

### Accent and status

| Token | Light | Dark | Use for |
|---|---|---|---|
| `--accent` | `#6e470c` | `#d9b45a` | The one main button, the current page dot, focus ring |
| `--accent-ink` | `#6e470c` | `#e3c172` | Accent as text: links, a chosen option |
| `--on-accent` | `#ffffff` | `#1a150c` | Text on an accent fill |
| `--warn` | `#9a4a0e` | `#f0a35a` | An error under a form field |

### The page (the prologue, and the paper behind crops)

| Token | Light | Dark | Use for |
|---|---|---|---|
| `--paper` | `#f1eee3` | `#d9cfb6` | The prologue's page |
| `--paper-back` | `#e6e1d2` | `#c9bfa5` | The back of a turning leaf |
| `--paper-edge` | `rgba(90,70,40,.18)` | `rgba(20,14,6,.14)` | The page darkening towards its corners |
| `--paper-ink`, `--paper-muted` | `#2a2017`, `#4a3f2f` | same | Text on the page, in both themes |
| `--paper-line` | `rgba(42,32,23,.22)` | same | Rules on the page (the register) |
| `--cap` | `#6e470c` | same | The drop cap |
| `--gutter`, `--shade` | `rgba(60,45,30,.22)`, `rgba(40,30,15,.28)` | `rgba(40,30,15,.35)`, same | The gutter's shadow; a leaf's shadow as it turns |

### Meaning colours: how sure a reading is

The Tags view shades each name, and the View panel's key repeats the same four: `--s1` sure or read by a person (green), `--s2` likely (blue), `--s3` best guess (amber, with a dashed edge), `--s4` blurry (orange). The shading carries the meaning; the name itself stays full-strength ink.

The pages themselves are drawn on canvas in `book/book.js` with their own paper and ink colours, the same in both themes (a lit page at night). The link-preview card in `functions/og.js` keeps its own copy of the paper colours.

## 3. Type

**Fonts:** **IM Fell English** for everything, and **IM Fell English SC** (small caps) for the book's title, labels and the prologue's drop cap. One family, so the room and the book's pages read as one printed object. By Igino Marini, SIL Open Font License, self-hosted in `book/fonts/` (WOFF2 for the site, TTF for the preview card).

| Token | Use for |
|---|---|
| `--placard` | The foreword's placards and the prologue's words (IM Fell English) |

The fonts are set in three places. Change them together:
1. `book/style.css`: the `@font-face` rules, plus the `<link rel="preload">` lines in `book/index.html`.
2. `book/book.js`: `FONT` and `FONT_SC`, which the canvas pages are drawn in (canvas only draws fonts already loaded).
3. `functions/og.js`: the TTF files, for the link-preview card.

Page numbers and counts don't tick, so IM Fell's old-style figures are fine everywhere.

### Sizes

| Role | Size | Weight |
|---|---|---|
| Prologue headline | 30 (phone), 40 (wide) | 400 |
| Foreword headline | 27 (phone), 36 (wide) | 400 |
| Prologue and foreword text | 16 (phone), 18 (wide), drop cap 3.5 × the text | 400 |
| Body and dialogs | 16 | 400 |
| The bar's title | 15 (phone), 17, small caps | 400 |
| Sources, captions, small text | 12.5–14 | 400 |

IM Fell has one weight: emphasis is small caps or italic for a word inside a sentence, never bold headlines or italic headlines.

## 4. Shape and space

| | Value |
|---|---|
| Corner radius | `--r-ctl` 6 px for buttons, inputs and the page label · 8–10 px for rows inside a panel (search results, answers) · 10 px for dialogs, toasts and labels · 12–14 px for floating panels (search results, the missing-page bar) · circles for dots and round icon buttons · pills only for status chips |
| Spacing | steps of 4: 4, 8, 12, 16, 24 |
| Side gutter | 16 px on phones, 22–24 px inside the prologue's page |
| Breakpoints | 560 px (phone bars), 760 px (the foreword moves from below the book to beside it) |
| Shadow | one soft shadow under the book and the prologue's portrait; none on controls |

## 5. Components

- **The room:** the wall (`--bg`) with the lamp's pool, the 3D book in it, the bars at top and bottom drawn on the wall with no box behind them.
- **The prologue:** on a first visit with no link to a page or name, the cover opens and the camera goes down onto the title page until the page fills the screen. Five pages follow, each led by a picture, about 60% of the page's width (less on a short screen, so the text still fits), that is drawn in as you arrive (a name written in, a register filled row by row, a portrait inked in from its centre), a headline, a paragraph with a drop cap, and its source. › turns the page (the old page lifts at the gutter and swings away); Skip, Escape or the last page brings the camera back out to the room, where the choice floats on the wall: **Open the book** (the one accent button), *See your name's story* and *Read the full history* (underlined links). It shows once; *Prologue* in the ? panel shows it again. With reduced motion there is no camera move and no turn: the page fades in.
- **Reading on a phone:** on a screen up to 560 px wide, held upright, a printed page opens close enough to read: the names at about 16 px, two or three whole columns at a time. Drag up or down to read a column. Swipe sideways (or use ‹ ›) to move to the next columns and, after the last ones, to the next page. Going forward opens at the top, going back at the bottom. A search or a link to a name opens on that name's columns. While reading, the bars sit on a band of the wall colour that fades into the page, so the title and controls never print over names. Tablets and desktops show the whole page as before.
- **The page map:** on a phone, a small page beside › draws the page's columns, with the part in view outlined in the accent. It is the way out to the whole page and back in, and its label names the columns in view ("Columns 3–4 of 6"). It is drawn from the page itself, not taken from the icon pack, because it shows a position rather than a symbol.
- **The foreword:** placards beside the book (below it on a phone), reached from its tab, the ? panel or the prologue's *Read the full history*.
- **Buttons:** one accent-filled button per view at most. Others are text on the wall, underlined, or a quiet `--tint` fill for icon buttons. Corners `--r-ctl`.
- **Chips:** a status chip (a reading's certainty) is a pill with a coloured edge.
- **Dialogs:** centred, `--panel`, 10 px corners, `--scrim` behind. A ✕ at the top right.
- **Icons:** Tabler icons, 2 px stroke, round caps, inline SVG with `currentColor`. New icons come from the same pack.

## 6. Share cards and link previews

`functions/og.js` draws the 1200 × 630 preview card for every shared link in IM Fell with resvg, on the book's paper colours, with no scan images. `functions/[[path]].js` sets its tags.

## 7. Voice

- **Plain and specific.** "No transcription of page 62 yet. Have a clear photo of it?", not a request for help in general.
- **History leads, with its source.** Every historical line on a page or placard carries its source line, with the page of the 1973 reprint.
- **Honest about the reading.** A name is "the OCR's reading" and can be wrong; the shades say how sure it is.
- **Short buttons that say what happens:** "Open the book", "See your name's story", "Help fill this page", "Vote".
- **Avoid:** "seamless", "unlock", "journey", "elevate", exclamation marks, and emoji in the interface. A surname is never presented as a guide to anyone's ancestry.

## 8. Accessibility

Most visitors are on phones.

### Tap targets

- Every control has a hit area of at least **44 × 44 px**, and neighbouring controls' centres are at least 44 px apart.
- Small-looking controls (the ✕ in dialogs, the (i) buttons in the View panel, the foreword's dots, links under a crop) get an invisible 44 px area with `::after`.
- Exceptions: links inside a sentence (sources, the About text).

### Contrast fixes made on 2026-11-22

| Problem | Fix |
|---|---|
| Placeholders used the browser's grey (2.8–4.4:1) | `::placeholder` uses `--muted` |
| Radio buttons used the browser's blue | `accent-color: var(--accent)` |
| "Skip to the book" faded under the foreword's top fade | moved out of the faded band |
| Light-theme tints and hovers showed in dark mode | each is a token with a dark value |

### How to check

Serve `book/` (`python -m http.server -d book 8000`) and run the contrast and tap-target snippets at 390 px and 1280 px wide, in both themes, with each view, dialog and the prologue open. The canvas pages are not measured by the snippets: check the Tags view by eye.

Last run 2026-11-22: 12 views (opening, foreword, Plain, Tags and Scan pages, search, and the About, Go to, View, reading-help and names dialogs) at 390 and 1280 px in both themes: 0 contrast failures, 0 controls under 44 px, 0 overlaps. The prologue's pages and the room choice, checked separately at both widths and themes: the same. The source line on the night page, sampled on the paper itself: 5.5–6.0:1. Reading on a phone (the page as it opens, the next columns, the whole page, a link to a name, a search hit) at 375 and 414 px in both themes: 0 contrast failures, 0 controls under 44 px, 0 overlaps, no sideways overflow.
