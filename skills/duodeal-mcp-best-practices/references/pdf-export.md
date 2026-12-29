# PDF export: the platform prints well by itself; you write no print rule

Reference file of **duodeal-mcp-best-practices** (its section "PDF export" is the summary).
Read it before you touch the paper, the page breaks or the fonts of a quote's PDF.

**Since 15/12/2026 every proposal prints well with nothing in its content**: the client's "Download PDF" and the signed copy come out

- on the **deal's paper, A4, US Letter or a 16:9 slide**, with **10 mm margins**. The paper is a deal setting: `page_size` (`"a4"`, `"letter"` or `"slide"`) on `create_deal` / `update_deal`, « Paper » in the **Print** tab of the deal's settings in the app (« Print settings » below). A new deal takes the account's country (US Letter for the US, Canada, Mexico, the Philippines, Chile, Colombia, Venezuela, Puerto Rico; A4 elsewhere); a deal made from a template or copied keeps its source's;
- with **no block, price row, totals box or title cut** from what follows (a native block taller than a page breaks where it must, never leaving half a page blank; a price-table section title never stays alone at the foot of a page);
- with **page numbers** (« n / total », bottom right) and a **link back to the live proposal** at the end, both on unless the print settings turn them off;
- with **every price table starting a new page**;
- with the **classic price table sized for paper** (narrow number columns, the description takes the width, product photos 88 px) and **no shadows**;
- and the **header cover as uploaded**: the dark gradient over its bottom is gone, on screen and on paper.

**One section on a fresh page.** When a given block must start a page (the plan, the terms), a print rule that addresses that block still works with the platform's own breaks: `@media print { #qv-block-<block id> { break-before: page; } }`, written in a `<style>` of the legal notice block's free text (it renders in the page itself), never inside an html block, which prints in its own tree and cannot reach the page. Keep it for an explicit ask: the platform already places its own breaks, and a forced one leaves the foot of the page before it blank. Measured on 29/12/2026: six sections of one proposal each started their page, page numbers included.

## Print settings: the deal sets them, each quote can override them (since 16/12/2026)

Everything a client used to need a hidden rule for is now a setting. The **deal** holds the defaults, every quote of the deal follows them, and **one quote can set its own value for any option** (a proposal in 16:9 and, in the same deal, a contract quote in A4 portrait). In the app: the gear › **Print** tab, « Settings of: the whole deal / one quote »; or a quote card's « … » › « Print settings… ». A quote with its own settings shows a printer icon on its card.

| Option | Values | Default | Connector |
|---|---|---|---|
| Paper | `a4`, `letter`, `slide` (16:9, 297 × 167 mm) | the account's country | deal `page_size`; quote `print_settings.pageSize` |
| Orientation | `portrait`, `landscape` (the content fills the page width); ignored on `slide` | portrait | `print_settings.orientation` |
| Block frames | `cards` (the card frame, as on screen), `flat` (no frame nor card background, tighter gap between blocks; each block keeps its inner padding) | cards | `print_settings.frames` |
| Link page | the last page links to the live proposal | true | `print_settings.linkPage` |
| Page numbers | « n / total », bottom right | true | `print_settings.pageNumbers` |

- **Deal**: `create_deal` / `update_deal` with `page_size` and `print_settings {orientation, frames, linkPage, pageNumbers}`. Only the options sent change; an option sent as `null` goes back to its default. Read them in `printSettings` on `get_deal`.
- **One quote**: `update_quotation` with `print_settings {pageSize, orientation, frames, linkPage, pageNumbers}`, the options that quote sets for itself. An option sent as `null` follows the deal again; `print_settings: null` makes the quote follow the deal for everything. `get_quotation` returns `printSettings` (its own values, `null` = follows the deal) and `effectivePrintSettings` (what it prints with).
- **Templates** carry their settings, the deal's and each quote's, to the deals made from them.
- **What prints, per block**: `media` on each block (`update_quotation_block`), next to the eye in the editor: `"all"` (default: page and PDF), `"screen"` (the client page only, left out of the PDF and the print) or `"print"` (the PDF and the print only). A price table left out of the PDF still counts in the totals. Allowed on a locked block, like `visible`. **This replaces the `@media print{#qv-block-<id>{display:none}}` rules** and the `HIDE` list of the documents block below: use `media: "screen"` for a block the PDF leaves out.
- **The settings reach every print**: the client's « Download PDF », the copy stored at signature, and the browser's own print (Ctrl-P / Cmd-P on the client page and in the editor).

**So never add the old print rule** (`<style>/*dd-print-vN*/@page { size: A4; … }</style>`) to a line title or to the legal notice, on a new quote, a template or a rework: it no longer does anything the platform does not. About 1,400 existing quotes and templates still carry it, from before. It is harmless (same values, and the deal's paper wins over its A4): **leave it where it is**, and remove it only when the user asks, since it is a write on a live quote. A template check no longer looks for it.

**What is still yours:**

1. **The paper, the orientation, the frames**, when the default is wrong: the print settings above (`update_deal`, or `update_quotation` for one quote of the deal), never a `@page` rule for A4, Letter, landscape or a 16:9 page with margins (the settings win over it).
2. **A paper the settings do not give**: a deck printed **edge to edge** (one page per slide, no margin), a size of the client's own, a full-bleed cover. The quote still sets it itself, with its own rule, and the platform then keeps that paper and its margins (see « Pick the paper » below). The carrier is the same as before: the `title` of the first `lineType:"title"` line of the first **visible** price table, or the **visible** `legalnotice` block's `other` field. Never an html block: a `@page` there never reaches the printed page (an html block prints in a shadow DOM, and shows in a sandboxed iframe on screen). One rule per carrier; a template carries it on both, so a rep who rebuilds the table keeps it. A hidden carrier carries nothing.
3. **Titles inside html blocks**: the platform keeps each html block whole when it fits on a page, but cannot reach inside it (shadow DOM). Every section head in an html block carries `break-inside:avoid;page-break-inside:avoid;break-after:avoid;page-break-after:avoid` **inline** on its wrapper, with no empty spacer between it and its content (or the spacer carries `break-after:avoid` too), as in **HTML blocks** (SKILL.md). A legal article title written as a styled paragraph (`<p style="font-weight:600">8. Exclusivity</p>`) carries `break-after:avoid` inline as well. A block that draws shadows switches them off on paper itself (**duodeal-quote-design**, step 7bis).
4. **Fonts** of the html blocks, declared in the root document (« Fonts and the PDF » below).
5. **Verify, always.** Download the PDF from the route in SKILL.md → Checking your work: **595 × 842 pt on every page** for A4, **612 × 792 pt** for US Letter (swapped in landscape), **842 × 473 pt** for the `slide` paper, text off the edges, page numbers at the bottom right. Look at the pages too: each section whole, the totals with their table, and **the last lines of every page**: a title, a kicker or an article heading there, with its content on the next page, is a defect to fix in that html block before delivery. If you cannot fetch or measure a PDF, ask the user to download it and check the page size in their viewer, and say you have not seen it. A block taller than one page still breaks; that is expected.
6. **Copy that points at the screen is false on paper.** "The button at the top right of this page" or "click here" describes nothing in a PDF. Word it so it holds in both: "the comment button beside any section of the online proposal".

## Choose what the PDF keeps, and attach full documents

**One PDF, two copies.** The client's "Download PDF" and the copy sent at signature are printed by the platform from the same render, so everything below shapes both. The signature stamp is the only part the signed copy adds. Measured on the download, 06/11/2026; the signed copy goes through the same render.

**What prints by default**: every visible block, in page order, marketing included, except the blocks set to `media: "screen"` (« Print settings » above). And a **`pdfviewer` block prints only its title and the file name**: the document it shows on the page is **not** in the PDF (measured on a 45-page contract pack: the PDF carried the block title and the file name, nothing else). A client who signs contracts held in a viewer gets a signed PDF without the contracts.

**The recipe: one html block, [assets/pdf-documents-block.html](../assets/pdf-documents-block.html).** On screen it shows one line and loads nothing else. In the PDF the line goes and the document pages print, one image per page, where the block sits. The viewer stays on the page for reading, and the signature block's `consents` keep linking to it (`termsBlockId`).

1. **Ask which sections are contractual.** A common choice: keep the parties (`header`, `contacts`), the scope and the price (the mission recap, the `pricing` block), the documents and the `signature` block; leave out the cover letter, references, FAQ, forms, next steps and any extra « Accept and sign » button blocks (`signature` in `mode: "button"`). The user decides.
2. **Turn each PDF page into ONE image**: grey PNG, 16 levels, **110 dpi**, cropped to the page's content plus a small margin. About 55 KB a page (45 pages = 2.3 MB), sharp at reading size. With code execution: PyMuPDF `page.get_pixmap(dpi=110, colorspace=fitz.csGRAY, clip=rect)`, then Pillow `.quantize(16)` and `save(..., optimize=True)`. Read two or three pages yourself before uploading.
3. **Upload each page** with `create_media` (`file` in base64, a page is far under the ~4 MB limit). The media library shows every file in one list, so name them to group and to search: `<deal> · <document> · page 03`, in a folder named after the deal or the document version. Tell the user these files carry the PDF and must not be deleted while the quote lives.
4. **Add the html block** where the documents should print (usually just before the signature block), paste the file, fill `PAGES` with the page urls in order and set the blocks to leave out of the PDF to `media: "screen"` (`update_quotation_block`), and the screen line in the quote's language.
5. **Verify on the artefact**: export, then check the page count, that every page is 595 × 842 pt, that no page is blank, that each document page carries its image (`page.get_images()`), that the first and last page of every document are there, and that the signature comes after the documents. Open the client link once too: the line shows, the viewer is still there, and no page image loads (watch the network).

**A quote built before 22/12/2026 needs the new file.** The first version of the block (`dd-pdf-documents-v1`) recognised the PDF by `document.host`, which disappeared on 21/12/2026: the quote then downloads, and **signs, without its document pages**, and the blocks of its `HIDE` list print. Look for `dd-pdf-documents-v1` in the block's code, replace the code, keep `PAGES`, set each block of the old `HIDE` list to `media: "screen"`, and export again. A quote already signed keeps the PDF it was signed with.

Why it is built this way (measured on 06/11/2026, and again on 22/12/2026 for the first and last points):

- **The script knows the PDF by `DuoDeal.readOnly`** (true in the PDF and in the editor, false on the client page), and `@media print` swaps the line for the pages. A block no longer reaches the rest of the page, on paper or on screen: hiding another block is that block's own `media` setting.
- **The images are created by the script, never on the client page.** Static `<img>` tags in a block hidden on screen still download: 90 requests for 45 pages, 3.5 MB on every visit.
- **One image per page, never one tall image per document.** Four images (one per document, pages stacked) cut back into pages by the block made the export run 45 s and answer `{"error":"Failed to generate PDF"}`. One image per page worked every time.
- **Speed (export of a 49-page quote, two runs each)**: the platform's own floor, with the documents left out, is 10.5 to 12 s. 45 pages at 150 dpi add about 5 s (15.8 s, 6.3 MB PDF); at 110 dpi about 2.5 s (13 to 14 s, 4.5 MB). Grey JPEG pages weigh three times the PNG (about 160 KB a page at 110 dpi): keep PNG. Presentation blocks cost more than document pages: the same quote with its marketing blocks printed, and no documents, took 32 s for 10 pages (one run).
- **Never `loading="lazy"`.** Lazy images print as blank pages (45 blank pages measured).
- **Size the pages in %, never in mm.** The PDF prints at about 0.8 scale: `height:270mm` came out 216 mm. `width:92%` of a full-width block gives 163 × 261 mm per page, inside the 277 mm of an A4 page with 10 mm margins.
- **The PDF is one snapshot of the block**, taken after its script has run: images the script adds are in it. See **duodeal-html-block-js** → render contexts.
- **Only hiding sections**, with no document to attach: `media: "screen"` on each block (« Print settings » above), no rule. A `@media print{#qv-block-<id>{display:none !important}}` rule left in a root carrier from before still works: leave it.

**Limits.** Build and change the block through the connector, and export again after any edit to check the documents are still there. A new version of a document means new page images and a new `PAGES` list: never overwrite the pages of a signed quote.

## Fonts and the PDF: declare them in the ROOT document

A block's own `@import` (or `@font-face`) never reaches the PDF. The export renders each html
block in a **shadow DOM**, and font rules declared inside a shadow tree are ignored: the page comes
out in system fonts, every line reflows wider, and fixed-width layouts break — while the web view,
where the block is an iframe, looks perfect.

Put the font import in the **root document**: the native `legalnotice` block's `other` field
(or the first title line of the price table). Fonts declared
there are available to every shadow tree, so one import serves the whole quote. Keep the block's own
`<link>` to the font as well (**duodeal-quote-design** → `references/design-system.md`): that is
what the web view uses.

Verify on the artefact, not on the code: export the PDF and list its embedded fonts
(`page.get_fonts()`); the brand families must appear.

## Pick the paper by what the quote looks like: A4, a 16:9 page, or one page per slide

Decide the format before you write the rule, from what the reader sees on screen:

| The quote looks like | The PDF prints | Rule |
|---|---|---|
| A document, a letter, a proposal with a price table, a quote built from scratch | **The deal's paper, A4 or US Letter, 10 mm margins**, portrait or landscape | none: the print settings (`page_size`, `print_settings.orientation`) |
| **Slides**: a 16:9 deck, a slide-for-slide replica of a presentation, one full-width slide after another | **One page per slide, at the slide's own size** (297 × 167.5 mm for 16:9, no margin), like a PowerPoint exported to PDF | below (`dd-print-deck-16x9`): the `slide` paper keeps 10 mm margins, so an edge-to-edge deck still needs its rule |
| **A deck reworked into a web page** (the client's presentation turned into tabs, accordions, carousels) | **Slide-size pages too**, each section starting a page, the slide images scaled to fit one page | `page_size: "slide"` and `print_settings.frames: "flat"`, no rule; each section starts its page from inside its block (below, "A reworked deck") |

The source decides: what came in as a presentation goes back out in presentation format, even
when the web version was redesigned. The client prints it next to their own deck.

Never print slides on A4 (portrait or landscape): each slide shrinks into a white frame, and a
reader who downloads the deck expects the same deck back, page for page. A4 landscape is no
longer the deck rule.

### The deck rule

In the same carrier (first title line, or the visible `legalnotice` block's `other`; a deck has
no price table, so it is usually the `legalnotice`, which you may have to add), copy verbatim:

```html
<style>/*dd-print-deck-16x9*/@page { size: 297mm 167.5mm; margin: 0; } [data-block-type="header"] .bg-gradient-to-b { display: none !important; } @media print { html, body { margin: 0 !important; padding: 0 !important; } .qv-public__layout { padding: 0 !important; } .qv-public__body, .qv-public__content, .qv-public__content > * { gap: 0 !important; } [data-block-type] { break-before: page; page-break-before: always; margin: 0 !important; } [data-block-type="legalnotice"] { display: none !important; } [data-block-type] > div { border: 0 !important; border-radius: 0 !important; box-shadow: none !important; } [data-block-type="html"] > div > div { padding: 0 !important; } [data-block-type], [data-block-type] * { box-shadow: none !important; } }</style>
```

What each part does, measured on a 135-slide deck (from 69 fragmented Letter pages to 137 clean
slide pages, 22 to 38 s export):

- **`size: 297mm 167.5mm`, not 167 mm.** 16:9 of 297 mm is 167.06 mm: the slide renders about
  474 pt high, a 167 mm page holds 473 pt, so every slide spilled 1 pt onto a new page and the
  PDF had a **blank page after every slide** (272 pages for 136).
- **`.qv-public__body` gap set to 0.** The page body is a flex column with a 20 px gap: without
  this, the first slide of each block starts 12 pt down the page.
- **`[data-block-type] { break-before: page }`**: every block (header, contacts, each chapter)
  starts on a new page.
- **The `header` line, outside `@media print`**: from when the native header painted a dark gradient over the cover. The platform no longer paints it; the line is harmless, keep the rule as is.
- **Its own paper wins.** A proposal whose rule sets a size other than A4 or Letter keeps that size and its own margins; the deal's paper and the 10 mm margins only apply otherwise. The page number (« n / total », 9 px, grey) still prints in the bottom-right corner of each slide: keep that corner free of text.
- **`legalnotice` hidden on paper.** It is only the carrier here; its `<style>` still applies
  when it is hidden with `display:none` (a block hidden with `visible:false` is not rendered and
  carries nothing).

### Inside the html blocks: one slide, one page

The root rule cannot reach a block's shadow DOM, so each slide carries its own break:

- Each slide element: inline `break-before:page;page-break-before:always;break-inside:avoid`,
  `width:100%;aspect-ratio:16/9`, and **no margin**.
- Space the slides on screen with a flex column `row-gap` on their wrapper, and cancel it on
  paper with one print-only rule placed **inside the block** (a forced page break keeps the gap
  above the slide):
  `<style>@media print{[data-deck]{row-gap:0!important}}</style><div data-deck style="display:flex;flex-direction:column;row-gap:12px">…slides…</div>`.
  Without it, the PDF keeps working and only gains a thin white band at the top of each slide.
- **No `loading="lazy"`** on slide images: lazy images print blank (measured: every slide image
  missing, only the live text left).

### A reworked deck (web page built from a presentation)

Same paper, but the content flows, so the page keeps margins. **Since 16/12/2026 this is two settings**: `page_size: "slide"` (297 × 167 mm, 10 mm margins) and `print_settings: {frames: "flat"}` on the deal (or on that quote only), and no rule. The section breaks and the figure widths below stay in the blocks. Quotes built before carry a rule instead: it keeps working, leave it. That rule had, in the carrier,
`@page { size: 297mm 167.5mm; margin: 8mm 10mm; }` and, inside `@media print`: `.qv-public__body, .qv-public__content, .qv-public__content > * { gap: 0 }`,
`[data-block-type] { break-before: page }`, `[data-block-type] > div { border: 0; border-radius: 0 }`
and `[data-block-type="html"] > div > div { padding: 0 }` (all `!important`). Without the last two,
the block's frame and padding spill onto a **blank page at the end of each block**.
Inside the blocks:
- Each section or tab panel starts a page: inline `break-before:page` on its print title.
- A slide image kept as a figure is narrower on paper so it fits one landscape page with its
  title: `width:var(--fw,100%);margin:0 auto` on the figure, `--fw:82%` set in the carrier's
  print rule (a custom property crosses the shadow DOM, a selector does not).
- Titles keep `break-after:avoid`, and no `loading="lazy"`.

### A report in the source's landscape format (tables, one section a page)

When the client's own document is a landscape report (a monthly investor report, a portfolio
review: US Letter 11 × 8.5 in or A4 landscape, dense tables), print at **that size** and keep the
content flowing. **A4 or US Letter landscape with 10 mm margins is a setting**:
`print_settings: {orientation: "landscape"}` (and `frames: "flat"` for a report that reads as one
sheet), no rule. Write a rule only for what the settings do not give, a full-bleed cover or
margins of the client's own, with these measured constraints:

- **Same side margins on every page.** The engine lays out the whole document at one width,
  page 1's, then scales each page to fit. A full-bleed cover (`@page:first{margin:0}`) with
  margined pages after it cuts off the right edge of every later page. For a full-bleed cover,
  set the side margins to 0 on every page, keep only top and bottom margins
  (`@page { size: 11in 8.5in; margin: 9mm 0 12mm 0; } @page:first { margin: 0; }`), and give the
  content its side room with padding inside the blocks.
- **Calibrate on the export, never by calculation.** With side margins 0 on an 11 in page, one
  CSS px printed at 0.6 pt (a 1,320 px layout width). The factor moves with the margins and the
  page width, so a cover height or a rows-per-page count is measured on the exported PDF after
  each margin change.
- **Page numbers in the margin boxes**, padded off the edge: `@bottom-left { content: "…"; padding-left: 11mm; }`
  and `@bottom-right { content: "Page " counter(page) " of " counter(pages); padding-right: 11mm; }`.
- **Paper-only columns and rows** through custom properties set in the carrier's print rule
  (they cross the shadow DOM): a secondary column is `display:var(--x-paper-cell,none)` with
  `--x-paper-cell:table-cell` on paper; rows past the first screenful are
  `display:var(--x-paper-row,none)` with `--x-paper-row:table-row` on paper. The screen stays
  calm, the PDF stays complete. Repeat the header row on each page (`thead{display:table-header-group}`).
- Verify: every page has the source's size (792 × 612 pt for US Letter landscape), and every
  text box sits inside the margins on every page (`page.get_text("dict")` bounding boxes).

### Verify on the artefact

Export, then check: every page is **842 × 475 pt**; the page count is the number of slides plus
the header and contacts pages; each slide's background image starts at y = 0 and fills the page
(`page.get_image_rects()`); no page without an image. Render a contact sheet of the first pages
and look at it before you say it is done.

## Links survive the PDF

An `<a href>` inside a block becomes a real link annotation in the exported PDF, whatever its
position, including a whole clickable band. Verified with `page.get_links()`: the URI and the
clickable rectangle are both preserved.

