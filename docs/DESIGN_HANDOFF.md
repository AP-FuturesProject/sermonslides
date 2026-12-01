# Handoff: Futures Church Scripture Screens Tool

## Overview
A self-serve web tool for the Futures Church team. A user uploads a sermon/scripture document; the tool extracts every line that carries a scripture reference, splits long passages, highlights the words that were **bold** in the document, and renders on-brand projection screens. The user can adjust colours, emphasis and screen size, then download all screens as numbered PNGs in a zip.

## About the Design Files
`Scripture Screens Tool (standalone).html` is a **working, self-contained HTML prototype** — open it in a browser to see every behaviour described here. It is a design reference, not production code. Recreate it in the target environment (e.g. a small React/Vite or Next.js app, or keep as a static single-page app) using that codebase's patterns. `source/Scripture Screens Template.dc.html` is the readable source: the markup (inline styles) plus a `class Component` logic block at the bottom containing all parsing, splitting, sizing and export logic — port that logic directly.

## Fidelity
**High-fidelity.** Colours, type, spacing and slide geometry are final. Recreate pixel-accurately.

## Screens / Views

### 1. Tool page (single page)
Background `#f2f0ea`. Font: Gal Gothic (UI/sans) + Rhymes Display (display serif).

**Header** — white, `padding: 36px 40px 28px`, `border-bottom: 1px solid #000`, flex space-between, wraps.
- Left: eyebrow row (ray mark 18px + "FUTURES CHURCH", Gal Gothic 13px, tracking 0.22em, uppercase); H1 "Scripture SCREENS" — "Scripture" Rhymes Display 200 48px, "SCREENS" Gal Gothic 300 uppercase.
- Under the H1: **Before you START** tab — a violet `#5d1fec` pill button (1px black border, radius 999px, `box-shadow: 0 2px 0 #000`, padding 8px 20px) reading "Before you" in Rhymes Display 300 20px white with "START" in Gal Gothic 15px uppercase `#ffff5f`. Pressing it opens the **Before you START** pop-up (§2a) — nothing expands in the header.
- Right: summary text ("8 screens from 7 passages", 14px #555); **Shuffle colours**, **Traditional colours** and **Seasonal colours** (secondary pill buttons); when a seasonal chart is loaded, a violet chip after them names it with a `×` to clear it; **split download button** — one pill, `border:1px solid #000`, left segment yellow `#ffff5f` "STEP 3" (Gal Gothic 13px, tracking 0.2em, nowrap), right segment black with white "Download screens" (15px). Disabled → opacity 0.5; while exporting label reads "Exporting n/N…".
- Error banner below header: `#ffff5f` background, 15px text.

**Main** — flex wrap, `gap 40px`, `padding 32px 40px 64px`.

**Left panel (aside)** — `flex: 1 1 300px; max-width: 440px`, white card, `padding 28px`, `border: 1px solid #000`, `border-radius 14px`, `box-shadow: 0 2px 0 #000`, column gap 20px. In order:
1. *(The **Before you START** tips are no longer here — they sit in the header, under the H1, as a collapsible tab. See **Header** above.)*
2. **Screen size** — label (Gal Gothic 13px uppercase), stacked option list in a 1px black bordered, 12px-radius box. Each row: note (STANDARD / SOUTH / CITY, 11px tracked, violet; yellow when selected) left, size label (14px) right. Selected row: black bg, white text. Options: 1920×1080 (default), 3264×960 (South), 3072×960 (City).
3. **Message title on screens** — label + toggle switch (44×26, knob 22px; on `#5d1fec`, off `#d9d6cc`; 150–180ms ease-out) + text input (bg `#f2f0ea`, 1px rgba(0,0,0,.2), radius 10px). Off by default.
4. **STEP 1** eyebrow (violet) + **upload panel**: full-width button, black bg (violet while dragging), `2px dashed` border rgba(255,255,255,.5) (yellow while dragging), radius 14px, padding 32px 28px. Content: "Upload your SERMON DOC here" (Rhymes 200 44px; "SERMON DOC" Gal Gothic uppercase yellow), "Click to choose a file, or drop it anywhere on this page." (15px), "Word, PDF or text files" (12px tracked uppercase). **Pulses** (`fcPulse`: violet box-shadow ring 0→18px + scale 1→1.015, 2s ease-out infinite) until the first upload. Hover opacity .92, active scale .98.

   **Page-wide drop.** A file dragged anywhere over the window is accepted, not just over this panel. While a file drag is in progress a full-viewport overlay (violet `rgba(93,31,236,.93)`, `pointer-events:none`, 3px dashed `#ffff5f` panel) reads "Drop your SERMON DOC anywhere". The listeners sit on `window` in capture phase and only act when `dataTransfer.types` contains `Files`, so dragging selected text into the textarea still behaves normally.
5. **STEP 2** eyebrow + "Check your words" (Rhymes 300 28px) + helper "Your document's text appears here. Fix any typos and the screens update as you type." + **textarea** (min-height 420px, bg `#f2f0ea`, radius 12px, 15px/1.5, `spellcheck=true lang="en-AU"`).

**Preview grid** — `flex: 999 1 480px`, CSS grid `repeat(auto-fill, minmax(min(100%, 460px), 1fr))` (720px min for wide sizes), gap 32px 24px. Each card:
- Row: "Slide N" (Rhymes 300 22px) + reference/name (Gal Gothic 15px uppercase violet, ellipsis); right: **Condense** pill toggle (only on passages long enough to condense; black when on, label "Condensed") + **Emphasise** pill toggle (black when on, label "Emphasised"; hidden on a restyled screen) + **Restyle** pill (only on `*SCREEN` slides; black when on, label "Style n/3") + colour-pairing `<select>`.
- Preview: aspect-ratio = screen W/H, radius 6px; contains the full-size slide node scaled with `transform: scale(colWidth / W)`.
- Empty state: dashed box "No verses found yet. Upload a doc or paste text with references."

### 2a. Before you START pop-up
Same modal frame as the example modal: fixed overlay rgba(0,0,0,.6), white card 640px max, radius 14px, header "Before you START" (Rhymes Display 300 28px, "START" Gal Gothic uppercase `#5d1fec`) + Close, body 24/28px padding, tips 15px/1.5 #333 with 10px gaps: references, long verses split for you, bold/underline emphasis, `*SCREEN` and Step 4, Restyle, drag to reorder, use a computer or tablet. Click the backdrop, Close or Escape to dismiss; slide dragging is suppressed while it is open. It opens by itself on a first visit — the browser remembers it under `fcTipsSeen` in `localStorage`, written as it opens, so it never appears unasked again (and never auto-opens at all where storage is blocked).

### 2. Example modal
Fixed overlay rgba(0,0,0,.6); white 760px card, radius 14px. Header "Example DOCUMENT" + Close. Body shows a mock Word page (Georgia 16px) of the sample doc with bold rendered, each line followed by a tag pill: violet "Becomes a screen…" or grey "Left out…". Footer: "Give each verse its reference — above it, below it, or on the same line — and make the words you want highlighted bold." Click backdrop or Close to dismiss.

### 3. Rendered slide (the export artwork)
Let `k = H / 1080`.

**Standard (16:9, 1920×1080)**
- Padding: top `110k`, sides `180k`. Verse block max-width `W − 2·side` (1560).
- Verse: Rhymes Display 300, top-left aligned, `text-wrap: pretty`. Size by length (weighted chars, keywords ×1.3): ≤70 → 120px, ≤105 → 104px, else 92px; line-height 1.12 (≥104) / 1.14.
- Keywords (bold in source): Gal Gothic, uppercase, accent colour.
- Reference: absolute, `left: side; bottom: 110k`; ray mark 62×64 (scaled k) + gap 30k + text Gal Gothic 56k px, tracking 0.22em, uppercase, colour = body text colour (black or white).
- Message title (optional): absolute bottom-right (`right: side; bottom: 110k`), Gal Gothic 28k px, tracking 0.22em, uppercase, body text colour, vertically aligned to the reference.

**Wide (South 3264×960, City 3072×960; any W/H > 2)**
- Side padding `0.2·W` each side; everything centred horizontally, text-align center.
- Verse starts at top padding `110k`; reference flows directly **below** the verse (margin-top 70k), centred.
- Message title: absolute, centred, `bottom: 0.8·pad`.

**Emphasise (per slide)**
- If the slide has keywords: body and keywords both grow to fill the available height; keyword size = 1.35 × body. Paragraph line-height is a fixed px value `max(body×1.2, kw×1.02)` so every line has identical pitch. Keyword spans: `line-height: 0; position: relative; top: (0.35·kw − 0.3·body)px` so they're optically centred on the body line without changing line box height.
- If no keywords: whole verse scales up (max 240k px) to fill.
- Available height: standard `H − 2·pad − 120k`; wide `H − pad − (56k + 70k) − (0.8·pad + 28k + 50k)`.
- **Post-render fit check** (required): after render, measure the verse/reference with `offsetTop/offsetHeight`. Standard: verse bottom must be ≤ reference top − 40k. Wide: reference bottom must be ≤ title top − 24k (or H − 0.6·pad if no title). If over, multiply that slide's fit factor by 0.94 and re-render; repeat (floor 0.4).

## Interactions & Behavior
- **Upload**: click panel or drop file anywhere on page. Supported: .docx (bold from `w:b` runs), .pdf (pdf.js 3.11; bold if font name contains bold/black/heavy/semibold/demi), .odt (bold from automatic styles), .rtf (`\b` control word), .html/.htm (`b`, `strong`, font-weight ≥600), .txt/.md (use `**word**`). `.pages` and `.doc` show an instruction error ("export to Word"). Text is normalised to one blank line between paragraphs and placed in the textarea. First non-reference line ≤60 chars becomes the message title. Upload resets colour overrides and emphasis.
- **Parsing** (per paragraph):
  - Reference at start (`Book 1:2`, `1 John 3:16-18`, `Ps 23:1, 4`, optional translation tag) → verse = rest of line. Reference at end (optionally in parentheses/after a dash) → verse = preceding text. Book name validated against a list of Bible book names/abbreviations.
  - Reference alone on a line → attaches **backwards** to the paragraph immediately above it if that paragraph has no reference of its own (the common `verse text` / `1 Peter 2:11-12 NLT` layout); otherwise it leads in and applies to the next paragraph. Blank lines between the two do not break the pairing. Only the immediately adjacent paragraph is claimed.
  - A pending lead-in reference is cleared as soon as a paragraph takes a reference of its own, or at a `*SCREEN`/image line, so it can never leak forward onto a later passage.
  - `*SCREEN` or `[screen]` anywhere → becomes a screen with no reference (marker removed).
  - Anything else is skipped.
  - Zero-width/bidi characters stripped; reference normalised (en dash for ranges).
- **Splitting**: budget = maxLines (default 4) × 36 weighted chars × (text width ratio vs standard). Cut points scored: sentence end (. ! ? ;) preferred, then clause (, : — –), nearest the even-split target, between 0.45×–1.2× budget. A last chunk < 25% budget is merged back if it fits. Parts named "John 15:12–17 (1/3)".
- **Restyling a `*SCREEN` slide**: a passage with no reference came from a `*SCREEN` marker, so it can be drawn by the Illustration Screen engine instead of as plain verse text. The **Restyle** pill cycles plain → style 1 → 2 → 3 → plain. A styled slide renders through `renderExtra()` with its own text as the notes (so `parseNotes` gives a title and no rows) and the attempt choosing the layout, painted into a ref'd element by `paintStyled()` exactly as `paintExtra()` does for Step 4 extras. State is `gen[pi:ci]`: absent = plain, 0–2 = style. Restyling also steps the colour pairing (`CYCLE[(pi * 7 + gen * 5) % 12]`) the way Regenerate does in Step 4, but a pairing chosen by hand in the `<select>` still wins. Export, delete, undo and reordering treat a styled slide like any other text slide.
- **Statement layouts**: `renderExtra` has five layouts, but two of them are built around label/value rows. With no rows, layout 1 leaves half the screen empty and layout 4 renders the same as layout 2, so a note with no rows — a `*SCREEN` line, or a one-line paste in Step 4 — cycles only layouts `[3, 0, 2]`: centred with a rule, left and vertically centred, left and top-aligned.
- **Condensing**: a passage whose total weighted length exceeds 8 × 36 × ratio is condensed **by default** — chunk budget becomes 8 × 36 × ratio × (92/72) and the type drops to 72 — so a long reading lands on as few screens as possible. The per-passage **Condense** pill starts on for those passages; clicking it expands the passage back onto the normal `maxLines` budget at full type size. State is per passage and tri-state: absent = auto (condensed), `true` = condensed, `false` = explicitly expanded. Shorter passages never condense and get no pill.
- **Never a single line**: if a non-emphasised verse would fit on one line, insert a `<br>` at the space nearest the middle.
- **Colours**: 12 brand pairings (below). Default cycles per passage; parts of a passage share a pairing. Per-slide `<select>` override. **Shuffle colours** assigns a random pairing per passage, never the same as the previous passage. **Seasonal colours** replaces the cycle with pairings read off an uploaded colour chart (below); brand pairings stay in the per-slide `<select>` underneath the seasonal ones.
- **Export**: html-to-image `toBlob` on each full-size slide node (`transform: none`, width/height = screen size, embedded font CSS), zipped with JSZip → `scripture-screens.zip`. Filenames: `NN-<Name-slug>.png`, e.g. `01-John-15-12-17-1-3.png`.
- Spellcheck: native browser, `lang="en-AU"`.

## State Management
`text`, `size` ('std'|'south'|'city'), `title`, `showTitle`, `overrides {slideKey: pairingName}`, `emph {slideKey: bool}`, `fit {slideKey|size|textKey: factor}`, `exporting` (null|n), `error`, `drag`, `uploaded`, `showExample`, `gridW` (ResizeObserver on grid for preview scale), `season` ({name, pairs, cycle} | null, the active chart), and the editor's own `seasonOpen`, `sw`, `rows`, `setName`, `saved`, `seasonBusy`, `seasonErr`, `chartDrag`. Slide key = `passageIndex:chunkIndex`. Parsed passages memoised on `text|maxLines|size`.

## Seasonal Colour Charts
A user can upload a picture (.png/.jpg/.webp/.gif/.bmp/.avif) or a .pdf of a colour chart and use its colours for a series. Everything runs in the page — no API, nothing uploaded anywhere.

**Reading the chart.** The file is drawn to a canvas (a PDF renders its first 3 pages via pdf.js at up to 900px wide and stacks them), downscaled to 320px on its longest side with smoothing off, and every pixel is tested for *flatness*: it counts only if all four neighbours are within 6 per channel and fully opaque. That drops anti-aliased text, photographs and gradients and keeps swatch interiors. Flat pixels are bucketed 5 bits per channel, averaged, filtered below 0.15% of flat area, then merged while within `SWATCH_MERGE` (38) weighted-RGB distance, capped at 16 and sorted by area.

**Not-a-chart guard.** If the five most common exact colours together cover less than `FLAT_PLATEAU` (0.15) of the flat area, the file is rejected as having no solid blocks. Measured: real charts score 0.78–1.0, gradients 0.016–0.032.

**Paper.** A colour within 36 distance of `#ffffff` covering ≥ 22% of flat area is marked paper and starts switched off. Every swatch is a chip the user can toggle.

**Roles.** For each selected swatch as background: body text is whichever of `#000`/`#fff` has the higher WCAG contrast — it can only be those two, because the ray mark beside the reference is a black or a white PNG chosen by `text === '#000'`. The keyword colour is the remaining swatch with the highest contrast against the background, excluding any within 95 distance of the background *or* of the body text (so emphasis can never blend into either). If nothing qualifies, it falls back to brand lemon or violet and the row says so.

**Editing.** Each pairing row has a live preview, a name, background and keyword as both a swatch dropdown and a free hex field, a black/white body-text toggle and a delete. Rows warn when body contrast < 4.5:1, keyword contrast < 2:1, or the keyword sits within 95 of the body text. Lossy formats shift a colour by a shade or two, so the modal tells the user to type the exact code from their brand sheet when it has to match.

**Applying and persistence.** Saving writes `{name, pairs, cycle}` and clears per-slide overrides; the cycle, Shuffle and the per-slide dropdown all read the seasonal set first (`pairs()`, `pairNames()`, `cycle()` merge it over `Component.PAIRS`). Up to 8 charts are kept in `localStorage` under `fcSeasonalPalettes` with the active one restored on mount; the header `×` clears back to brand. Nothing else in the app persists, so this is the only `localStorage` use.

## Design Tokens
Colour pairings (background / body text / keyword):
- Violet / Lemon — `#5d1fec` / `#fff` / `#ffff5f`
- Orange / Violet — `#ff8432` / `#000` / `#5d1fec`
- Lemon / Violet — `#ffff5f` / `#000` / `#5d1fec`
- Sky Blue / Violet — `#62b4ff` / `#000` / `#5d1fec`
- Pink / Lemon — `#e444b9` / `#000` / `#ffff5f`
- Ginger / Lemon — `#c45236` / `#fff` / `#ffff5f`
- Brown / Lemon — `#765020` / `#fff` / `#ffff5f`
- Judge Gray / Lemon — `#50482e` / `#fff` / `#ffff5f`
- Ink / Lemon, Ink / Orange, Ink / Pink, Ink / Sky Blue — `#000` / `#fff` / accent
Default cycle order: Violet/Lemon, Orange/Violet, Ink/Lemon, Sky Blue/Violet, Ginger/Lemon, Lemon/Violet, Ink/Pink, Judge Gray/Lemon, Pink/Lemon, Ink/Orange, Brown/Lemon, Ink/Sky Blue.

UI: page `#f2f0ea`, ink `#000`, muted text `#333` / `#555`, hairline rgba(0,0,0,.15–.2). Radii: 6 (preview), 8–10 (inputs), 12 (option box), 14 (cards/panels), 999 (pills).

Type: Rhymes Display (UltraLight 200, Light 300, + italics), Gal Gothic Light 300 (only licensed weight — hierarchy via size/case/colour), Lausanne (wordmark only). Fonts are licensed Futures Church files from the brand design system (not bundled here — source from the church's brand assets).

## Assets
- `assets/ray-mark-000000.png`, `assets/ray-mark-ffffff.png` — the Futures ray-burst mark (trimmed from the official brand icon), black and white.
- `assets/illustration-example.jpg` — 1920 × 1080 flat render of the Step 4 example illustration screen, shown in the **See example** modal.
- Brand fonts — from the Futures Church design system (`assets/fonts/Rhymes-*.otf`, `GalGothic-Light.otf/woff`).
- Libraries (CDN): html-to-image 1.11.11, JSZip 3.10.1, pdf.js 3.11.174 (lazy-loaded for PDFs).

## Files
- `Scripture Screens Tool (standalone).html` — fully working single-file prototype (fonts and assets inlined). Open in a browser.
- `source/Scripture Screens Template.dc.html` — readable source; logic class at the bottom (`passages()`, `chunk()`, `build()`, `checkFit()`, file readers, `exportAll()`).
- `assets/` — ray mark PNGs and `illustration-example.jpg` (the Step 4 example screen, exported flat so its text cannot be selected).
