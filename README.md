# Sermon Slides – Futures Church Scripture Screens

Self-serve web tool: upload a sermon doc (.docx, .pages, .pdf, .odt, .rtf, .html, .txt/.md), extract every scripture line, split long passages, highlight the words that were bold, and download numbered PNG projection screens as a zip.

- `index.html` – the working single-file app (fonts and assets inlined). Open it in a browser or host it as a static site.
- `source/Scripture Screens Template.dc.html` – readable source (parsing, splitting, sizing, export logic in the `Component` class at the bottom).
- `docs/DESIGN_HANDOFF.md` – full design spec and behaviour notes.
- `assets/` – ray mark PNGs and `illustration-example.jpg` (the Step 4 "See example" screen, a flattened JPG so its text cannot be selected).
- `tools/render-illustration-example.mjs` – regenerates that JPG (and the copy bundled in `index.html`) when the example screen, fonts or colours change: `node tools/render-illustration-example.mjs`, with Playwright available.

Libraries: html-to-image, JSZip, PptxGenJS and pdf.js are all inlined in `index.html`, so the whole tool — every upload format and both downloads — runs with no network at all. The pdf.js worker is held in a `text/plain` script tag and handed to pdf.js as a blob URL at read time. The readable source still points at the CDN, and the code falls back to it when the inlined copy is absent; the bundle is what ships.

## Editing on the slide

The words on a scripture screen are editable in place: click them and type. Enter or clicking away commits, Escape reverts. Select a word or a few and press **Ctrl/Cmd + B** to highlight them, or press it with just a caret in a word to highlight that word; pressing again removes the highlight, and the same words stay selected so it toggles. The reference, the colours and the illustration screens are not editable this way — those still go through Step 3 and Step 4.

**The verse's words are painted by `paintVerse`, not rendered as template children**, the way the Illustration Screens are. This is the whole reason the editor works. `contenteditable` rebuilds those nodes as someone types, and anything the renderer owns it also diffs — so if the renderer owns them, its next diff starts from nodes the browser has already replaced. In practice that meant the slide silently drifting away from the document (type `Extra text`, edit again, and the slide reads `text text` while the document reads `Extra text More`), or `removeChild` throwing and unmounting the whole page. Restoring the markup afterwards does not fix it, and nor does restoring the original node objects — both were tried. Owning the children here means an edit and a re-render cannot disagree. `vkey` is the identity of the painted words, so a repaint happens exactly when they change and never under the caret.

**The paint keys are element properties, never `data-` attributes.** `_vkey`, `_rkey` and `_paintKey` are the renderer's own bookkeeping — the identity of what is currently painted, so a repaint happens exactly when it changes and never under the caret. Held on the element as properties they have the same lifetime as the attributes they replaced, and the exporter never sees them. Held as attributes they were serialised into the export, and `data-vkey` carries the whole verse joined on `\u0001` — a character XML has no way to carry — so every PNG export failed with `[object Event]`. Keep them off the DOM.

A slide becomes a PNG by being serialised as XML inside an SVG `foreignObject`, so **anything on a screen has to be valid XML**. `xmlText` drops the characters XML forbids on the way into the painted markup (`verseHtml`, `refHtml`, `renderExtra`), because a stray control character out of a pasted PDF draws as nothing but takes the whole export down. Not in `hlHtml` — see Step 3 below, where every character has to keep the width the textarea gives it.

Inside both editable areas the browser's own bold, italic and underline are taken over. Left alone they inject `<b>`, `<i>` and `<u>` into the slide, which shows immediately and then disappears when the words are read back out on commit — formatting that appears to work and silently does not. On the verse, Ctrl/Cmd + B does the real highlight; everything else is blocked. On the reference all three are blocked, because a reference has a single style in the design and there is nothing for bold to mean there.

The reference line is editable the same way, and painted by `paintRefEl` for the same reason. Its edit is written back over the reference's own characters in the source: `passages` now records `rb`/`rl`, the absolute span the reference occupies, because a reference can sit on a different line from the words it belongs to and because the displayed form is normalised rather than verbatim. The span carries whatever separated the reference from the verse, so that whitespace is put back around the new text. **An edit that no longer reads as a reference is refused and reverted** — otherwise the passage would quietly stop being a passage and take its screen with it.

`spliceVerse` writes back. A passage's words sit at `[base + vs, base + ve)` in the source; rebuilding every chunk of the passage with this slide's pieces substituted regenerates them, markers and all — the same splice `deleteSlide` performs, substituting instead of removing. A slide edited to empty is refused, because emptying a slide is a delete and that has its own button and its own undo.

Nothing commits until blur, so no state changes and nothing re-renders while someone is typing, and `checkFit` bails out mid-edit for the same reason. Because the usual fit is held off, `fitLive` shrinks the words in the DOM alone — no state, no re-render — mirroring `checkFit`'s limits in rendered pixels, and grows them back as words are deleted; otherwise typing a paragraph would run it off the bottom of the screen. Highlighted words carry `data-kw="1"` so the edit can be read back out of the DOM, and `dragDown` ignores `[contenteditable="true"]` so pressing on the words places a caret instead of picking the card up.

## Checking your words (Step 3)

### Not added

Under the box, a **Not added** list shows every line of the document that did not become a screen — the pastor's points, headings, illustration cues and prose. Clicking a line finds and selects it in the box above; **Make a screen** turns it into one.

`leftOut` derives the list rather than tracking it: every passage records the line indexes it came from, so whatever is left over is the remainder. **Make a screen** writes `*SCREEN ` onto the front of the line, which is already how a non-scripture line becomes a screen, so the slide appears in document order — where the point sits in the notes, not at the end. The `*SCREEN` marker fades in the box the same way `**` does.

To take a screen back out, delete the `*SCREEN ` marker in the box; deleting the slide with its × removes the line from the document altogether.

The importers write `**` around any words the uploaded document had in bold, so a volunteer opens Step 3 and finds markup they never typed. The box now shows formatting instead of markup: highlighted words appear in violet and the `**` fade back to near-invisible grey.

It works by letting the existing highlight overlay carry the visible text and making the textarea's own text transparent. The textarea keeps the caret, selection, spellcheck and native undo underneath, so **every character has to occupy exactly the width it does in the textarea**. That is why the markers are faded rather than hidden or shrunk, and why the violet words get their weight from `-webkit-text-stroke` rather than a bolder face — either would change advance widths and the two layers would drift apart. If you touch `hlHtml`, keep that rule.

A **Highlight words** button (and Ctrl/Cmd+B) wraps or unwraps the selection, or the word under the caret if there is no selection, so nobody has to type or count asterisks.

## Download file names

If a message title has been entered, the downloaded file is named after it: `Don't Hold Back` gives `DontHoldBack-sermonslides.zip` / `.pptx`. The title is run together in title case, punctuation dropped, long titles trimmed at a word boundary. A title typed in caps is normalised (`DON'T HOLD BACK` also gives `DontHoldBack`), but an acronym inside an otherwise mixed-case title is kept (`NYE Service` gives `NYEService`). Any title text is used, whether or not the toggle puts it on the screens. With no title the name stays `scripture-screens`. The numbered names inside the zip are unchanged — they carry each screen's reference.

## PowerPoint export (editable, for ProPresenter)

**Download screens → PowerPoint** builds real PowerPoint objects, not pictures: each scripture screen is a solid-colour slide with a live text box (body in Rhymes Display, bold keywords in Gal Gothic uppercase at the accent colour), the ray mark as a placed image, and separate text boxes for the reference and the message title. Geometry is measured off the live preview node, so position, size, line spacing and letter-spacing match the PNG. ProPresenter imports the .pptx and the operator can fix a typo in place during a service.

Illustration screens (Step 4) are editable too. Rather than duplicating their six layouts, `renderExtra` tags each text leaf `data-pt`, each filled panel `data-ps` and each ruled row `data-pb`, and the exporter measures those tagged elements against the live screen and reads their computed style — so font, size, colour, letter-spacing, uppercasing and alignment come from the same CSS that draws the preview, and a layout change needs no change to the exporter. Panels and rules become filled rectangles; the ray mark is placed as an image. Uploaded image slides stay as images. A tagged element hidden by a step-by-step build is skipped: a hidden row still has a box on the page, so without that check it would come out of PowerPoint as visible text while the PNG hid it.

One limit worth knowing: PowerPoint has no document flow, so every element lands in its own absolutely-positioned box. Each text box is given the vertical room down to whatever sits beneath it and is set to shrink text on overflow, so a line that wraps differently in PowerPoint shrinks inside its own box instead of running over the next row. If the operator types a much longer value into a row, that row's text gets smaller rather than pushing the rest of the screen down.

Two things to check on the ProPresenter machine before relying on this:

1. **Fonts.** PowerPoint and ProPresenter reference fonts by name; they are not embedded. Rhymes Display and Gal Gothic must be installed there or the text falls back to a system sans. Both are variable fonts, so the installed desktop family may be named differently (e.g. `Rhymes Display Light`) — if so, change `Component.PPTX_FONTS` in the source, which is the single place the names are set.
2. **Import behaviour.** Confirm that ProPresenter's PowerPoint import gives editable text rather than flattening to images on that build and platform. If it flattens, the text boxes are still correct in PowerPoint itself.


Note: `index.html` embeds licensed Futures Church brand fonts. Keep this repository private.

## Restyling a `*SCREEN` slide

A line marked `*SCREEN` becomes a screen with no reference. Those slides carry a **Restyle** button: pressing it lays the screen out with the same engine Step 4 uses for Illustration Screens, and pressing it again moves to the next style. There are three styles for a single statement, each with its own colour pairing; after the last one the slide goes back to plain. Choosing a colour pairing by hand on that slide keeps it through a restyle.

## Illustration Screens (Step 4)

Step 4 turns one set of pasted notes into a basic information screen to insert into a sermon, with no AI service or API key. The tool reads the notes (first line is the title, `Label: value` lines and lines starting with a time such as `7pm` become labelled rows) and lays them out in one of seven layouts using the Futures fonts and colour pairings. Regenerate cycles to the next layout and colour pairing. The screen can be added before or after any slide, and is exported with the other screens as a PNG or in the PowerPoint file.

### Separated lines, and the words that stand out

Six of the seven layouts read line one as the title and set it two or three times the size of everything under it. That is right for an agenda or a set of event details and wrong for a preacher's statement screen, where every line carries the same weight:

```
Yesterday he **did.**
Today he **is.**
Forever he **will.**
```

The seventh layout sets those lines at one size, centred, one under the next, with the ray mark beneath them. It is chosen on its own when the notes have no labelled rows, run to four lines or fewer, and every line ends as a sentence — a run sheet and `Where: Lake Hall` do not end in a full stop, so they still open on the layout they always did. Regenerate reaches it from any notes, and leaves it again on the next press.

`**word**` paints a word in the pairing's accent colour, on any of the seven layouts and on the title as well as the rows. It is the same marker Step 3 writes on a scripture screen, and Step 4 now has the same **Highlight words** button and the same Ctrl/Cmd + B: select a word, or leave the caret in one, and press. Press again to take it off.

Three things the colour has to do for itself. A row a build has dimmed dims its emphasis with it, or the greyed-out rows would keep a bright word in them. A line set on an accent panel emphasises in the screen's background colour instead, because it cannot stand out in the colour it is sitting on. And a title already set in the accent (the black pairings) emphasises in the body colour, for the same reason.

The markers are counted out of every length the renderer measures — `**` is four characters that never reach the screen, and left in they shrank a line for carrying emphasis. In the PowerPoint file each emphasised run comes out as its own run with its own colour, so the operator can still fix a typo in place.

### Titles on a colour panel

Two layouts park the title on a panel a third to a half of the screen wide. A word too long to cross that column used to be broken in half by the root's `overflow-wrap`, so the ladder went out reading `YESTE / RDAY` down its side, and the fit loop never caught it: a broken word overflows nothing, so there was nothing to measure. Those titles now keep their words whole and shrink on their own, through a `--w` of their own inside the screen's `--s`, until the longest word fits the column — then the screen is measured for height as before. Type scales linearly, so the first step is the ratio itself and the rest only settle it. Breaking is kept as the last resort, for the word no size would fit. The rows keep their own size throughout; only the title moves.

### Build step by step

A screen with two or more rows can be built one row at a time, so a point lands as the preacher reaches it rather than sitting on the wall from the first word. Tick **Build this screen step by step** and the one screen becomes one screen per row — same layout, same colours, same type size, one row lit. They go into the slide list as ordinary numbered slides (`Illustration screen 3 of 6`) and export as ordinary PNGs or PowerPoint slides, so the preacher clicks through them exactly like every other slide. There is nothing live to run and nothing for ProPresenter or EasyWorship to support.

Three ways to build:

- **Highlight one at a time** — every row on the wall, one lit, the rest dimmed. Good for a list the congregation should see whole while you work down it.
- **Reveal one at a time** — rows appear as you go, nothing ahead given away.
- **Reveal and highlight** — rows appear and the newest is lit, earlier ones dimmed back.

Hidden rows keep their space rather than being left out, so the type size and every line's position are identical on all the steps. Nothing moves or resizes as the slides advance, which is the whole point: it has to look like one screen being lit, not a new screen each click.

A build of labelled rows starts on the **ladder** layout — the title parked on a colour panel while the rows step on the right, each ruled off and sharing the height evenly. It is the strongest shape for this, because the title never moves and the eye has a fixed row to come back to. The centred layout is skipped while a screen is being built: it has no row structure to anchor a highlight, and a dimmed centred list reads as a fault rather than a choice. Regenerate cycles the other five. On Orange / Violet, where the accent sits too close to its own background to stand out, the lit row separates by contrast instead and the others dim harder.

In the PowerPoint file the steps stay editable like any other illustration screen, each one carrying only the rows that are showing.

Each step is an ordinary slide in the list and reorders on its own, so a step can be moved by itself and anything can be dropped between two of them. Nothing holds a build together once it is in the list, which is deliberate: the order is yours to set.

A screen with no build set behaves exactly as it always did, down to the markup.

### Tidy notes

Because the layouts read shape, the same set of notes pasted two ways builds two different screens, and a paste out of an email builds a poor one: the greeting becomes the title and the signature becomes three rows. **Tidy notes** puts a paste back into that shape. It is a plain pass over the text, like everything else here — no API, no latency, nothing sent anywhere.

It only moves, joins, splits and restyles what was pasted. It never writes a word that was not already there and never guesses at a missing one, so the result is always the author's own copy and the same paste always tidies the same way. The button sits above Clear, turns into **Undo tidy** afterwards, and every press says what it did in the status line — `Tidied: 14 lines in, 7 out, 6 labels found`, or `Already in shape — nothing to change`.

What it handles: bullets, numbers and markdown; ALL CAPS; emoji, hashtags, URLs, `Sent from my iPhone`, `Page 1 of 2`, greetings and sign-offs; a paste with no line breaks at all (tabs and column runs first, then separators, then sentence ends); rows an email or a PDF wrapped mid-thought; every way a time gets typed (`7:00 PM`, `7.30pm`, `19:00`, `7-9pm`) brought to the one the parser reads; `Doors open at 7pm` turned round to `7pm Doors open`; `Cost - $180` to `Cost: $180` against a closed list of label words; a line that ends on a possessive or a joining word joined to the line under it, so a title split over two lines comes back as one; and a label sitting above its value joined to it, so `Level 6` over `Friend Friend` becomes one row.

A bare `1:30` with no am or pm is left exactly as pasted, because which one it means is not in the paste.

Ported from the Futures Graphic Builder, whose wild card reads notes the same way. Keep the two in step.

## Seasonal colour charts

A series often has its own palette — Christmas, Easter, a guest series. **Seasonal colours** in the header takes a picture or a PDF of the chart the brand team hands out and turns it into slide pairings, with no API and nothing sent anywhere.

Drop in a `.png`, `.jpg`, `.webp` or `.pdf`. The tool finds the solid blocks of colour, ignores the paper, the labels and any drop shadows, and builds one pairing per colour: that colour as the background, black or white body text (whichever reads better), and the chart colour that stands out most as the keyword colour. Click **Use these colours** and the screens cycle through the chart instead of the twelve brand pairings. The brand pairings stay in the per-slide dropdown underneath, so a single slide can still go violet.

The chart is remembered between visits — up to eight of them, so Christmas and Easter can both sit there — and the `×` on the chip beside the button goes back to brand colours.

Before you accept what it found you can toggle any colour off, rename a pairing, pick a different background or keyword, type an exact hex, or flip the body text between black and white. It warns you when a pairing will not read: body text short of 4.5:1, a keyword that barely shows, or a keyword too close to the body text to notice.

Two things worth knowing:

- **Body text can only be black or white.** The ray mark beside the reference is a black PNG or a white one, so a third colour would leave the mark mismatched. Backgrounds and keyword colours can be anything.
- **A PNG or PDF gives the exact codes; a JPEG can shift one by a shade.** If a colour has to match the brand sheet exactly, type it into the hex field.

A photo, a gradient or a mood board is rejected rather than guessed at — the tool is looking for flat blocks of colour, and says so when it cannot find any.

## Apple Pages (.pages)

A `.pages` file is a zip, and the tool opens it and reads whatever text is in there. Three shapes, in the order they are tried:

1. **Pages 5 (2013) onward** keep the document in `Index/*.iwa`: Snappy-compressed protobuf with no public specification. The tool decompresses the IWA stream, walks the archives, and reads the body text out of the text-storage archive along with its character-style run table. **Bold and underline survive** — each run points at a character style, and a style counts as emphasis if it carries the bold flag or names a bold font face. No library, no API, nothing sent anywhere; same as every other reader here.
2. **Pages '09 and earlier** store the document as `index.xml`. That is parsed directly, bold and underline included.
3. **Any version saved with a preview** carries `QuickLook/Preview.pdf`. If neither of the above yields text, the PDF is pulled out of the zip and read with the same pdf.js path as a normal PDF upload.

If none of those produce text, the message still names the fix: **File > Export To > Word**.

Images inside a `.pages` file are not extracted (the `Data/` entries are left alone). Everything else — scripture detection, splitting, emphasis, export — behaves exactly as it does for a `.docx`.
