# Sermon Slides – Futures Church Scripture Screens

Self-serve web tool: upload a sermon doc (.docx, .pdf, .odt, .rtf, .html, .txt/.md, and .pages where readable — see below), extract every scripture line, split long passages, highlight the words that were bold, and download numbered PNG projection screens as a zip.

- `index.html` – the working single-file app (fonts and assets inlined). Open it in a browser or host it as a static site.
- `source/Scripture Screens Template.dc.html` – readable source (parsing, splitting, sizing, export logic in the `Component` class at the bottom).
- `docs/DESIGN_HANDOFF.md` – full design spec and behaviour notes.
- `assets/` – ray mark PNGs.

Libraries: html-to-image, JSZip, PptxGenJS and pdf.js are all inlined in `index.html`, so the whole tool — every upload format and both downloads — runs with no network at all. The pdf.js worker is held in a `text/plain` script tag and handed to pdf.js as a blob URL at read time. The readable source still points at the CDN, and the code falls back to it when the inlined copy is absent; the bundle is what ships.

Note: `index.html` embeds licensed Futures Church brand fonts. Keep this repository private.

## Illustration Screens (Step 4)

Step 4 turns one set of pasted notes into a basic information screen to insert into a sermon, with no AI service or API key. The tool reads the notes (first line is the title, `Label: value` lines and lines starting with a time such as `7pm` become labelled rows) and lays them out in one of five layouts using the Futures fonts and colour pairings. Regenerate cycles to the next layout and colour pairing. The screen can be added before or after any slide, and is exported with the other screens as a PNG or in the PowerPoint file.

### Tidy notes

Because the layouts read shape, the same set of notes pasted two ways builds two different screens, and a paste out of an email builds a poor one: the greeting becomes the title and the signature becomes three rows. **Tidy notes** puts a paste back into that shape. It is a plain pass over the text, like everything else here — no API, no latency, nothing sent anywhere.

It only moves, joins, splits and restyles what was pasted. It never writes a word that was not already there and never guesses at a missing one, so the result is always the author's own copy and the same paste always tidies the same way. The button sits above Clear, turns into **Undo tidy** afterwards, and every press says what it did in the status line — `Tidied: 14 lines in, 7 out, 6 labels found`, or `Already in shape — nothing to change`.

What it handles: bullets, numbers and markdown; ALL CAPS; emoji, hashtags, URLs, `Sent from my iPhone`, `Page 1 of 2`, greetings and sign-offs; a paste with no line breaks at all (tabs and column runs first, then separators, then sentence ends); rows an email or a PDF wrapped mid-thought; every way a time gets typed (`7:00 PM`, `7.30pm`, `19:00`, `7-9pm`) brought to the one the parser reads; `Doors open at 7pm` turned round to `7pm Doors open`; `Cost - $180` to `Cost: $180` against a closed list of label words; a line that ends on a possessive or a joining word joined to the line under it, so a title split over two lines comes back as one; and a label sitting above its value joined to it, so `Level 6` over `Friend Friend` becomes one row.

A bare `1:30` with no am or pm is left exactly as pasted, because which one it means is not in the paste.

Ported from the Futures Graphic Builder, whose wild card reads notes the same way. Keep the two in step.

## Apple Pages (.pages)

A `.pages` file is a zip, and the tool opens it and reads whatever text is in there. Three shapes, in the order they are tried:

1. **Pages 5 (2013) onward** keep the document in `Index/*.iwa`: Snappy-compressed protobuf with no public specification. The tool decompresses the IWA stream, walks the archives, and reads the body text out of the text-storage archive along with its character-style run table. **Bold and underline survive** — each run points at a character style, and a style counts as emphasis if it carries the bold flag or names a bold font face. No library, no API, nothing sent anywhere; same as every other reader here.
2. **Pages '09 and earlier** store the document as `index.xml`. That is parsed directly, bold and underline included.
3. **Any version saved with a preview** carries `QuickLook/Preview.pdf`. If neither of the above yields text, the PDF is pulled out of the zip and read with the same pdf.js path as a normal PDF upload.

If none of those produce text, the message still names the fix: **File > Export To > Word**.

Images inside a `.pages` file are not extracted (the `Data/` entries are left alone). Everything else — scripture detection, splitting, emphasis, export — behaves exactly as it does for a `.docx`.
