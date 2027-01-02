---
name: duodeal-mcp-best-practices
description: Golden rules, render contract and checklist for generating, editing or delivering a Duodeal quote (HTML selling page) through the official MCP connector. Use before generating, editing or delivering a Duodeal quote, and whenever the user talks about "best practices", "golden rules", "quote checklist", "render contract", "selling page", "design quote", "premium proposal", "V2 blocks" or the Duodeal API reference. Covers the structure of native blocks, the HTML blocks that survive the visual editor and the PDF, prices and currencies, content/copy, and API write guardrails.
---

# Best practices — Duodeal quotes (via MCP)

> 🔄 **Are these skills current?** Read through the Duodeal connector (`get_duodeal_skill`),
> they are: the server always serves the latest version, so skip this check. Only a **copy**
> installed locally can be stale (nothing refreshes it on its own): then read the line `Skills Duodeal : mises à jour
> le …` in `DUODEAL-CONTEXT.md` (project root): **absent, or more than 7 days old → offer
> the refresh in one sentence before working**. Procedure: [../duodeal-onboarding/references/updating-skills.md](../duodeal-onboarding/references/updating-skills.md). Ask **once per session**;
> if the user declines, work with what is installed and drop it.


These rules apply as soon as you generate, edit or deliver a quote through the official Duodeal MCP connector. The client context is already known: apply them directly, with no prior research. For the detailed know-how, see also **duodeal-quote-building**, **duodeal-quote-design** and **duodeal-v2-blocks**.

## Blocking checklist (before any delivery)

One failed item = redo the quote.

1. **Native header filled in** with the sender's logo, never hidden nor recoded in HTML.
2. **Native contacts block present**, sender AND recipient filled in.
3. **Every block carries a non-empty `title`** (otherwise the interface displays "html" instead of the title).
4. **Every HTML block ends with `DuoDeal.autoResize()`** and carries no decorative `<script>`.
5. **`builderVersion` 2 enabled**, language and currency set at deal level, without touching the account settings. A quotation from `create_quotation` is born V2; `create_deal`/`update_deal` accept no language and no currency. Check what you have on the **`builderVersion` field** in `get_quotation` (`builderVersion == 2`, **not** the mere presence of `blocks[]` — blocks can sit on a `builderVersion: 1` quote, which then opens in the old V1 editor): a V1 quote is switched with `update_quotation` `builder_version: 2`; language and currency are set through REST or in the app, saying which.
6. **No `{{...}}` placeholder left, and no em dash in a product title**, rendering verified on the PDF export and the rendered page (not on code reading alone). ⚠️ No connector tool returns a render: look yourself, or ask the user to look and say you have not seen it. ⚠️ **Look at the client page only in a way that counts no visit** (see the tracking rule below).
7. **The PDF comes out on the right paper, whole.** The platform prints the deal's paper (A4, US Letter or a 16:9 slide) with margins, page numbers and no section cut in two by itself, following the deal's print settings, which a quote can override: add **no** print rule. What stays yours: the paper, orientation and frames when the default is wrong (settings), the blocks left out of the PDF (`media`), titles inside html blocks, an edge-to-edge deck's pages, and looking at the PDF. See **PDF export** below.

**Recommended, not blocking.** Follow the client's preference first (`DUODEAL-CONTEXT.md`, their existing quotes):

- A cover in the native header.
- A named person as the sender (name, job title, real photo) rather than the company or a generic account.
- **Internal comments off before sending.** Every reader of the client link sees every comment thread: a pin has no resolved or internal state. Before the page goes out, read `list_quotation_pins`, show the user their team's notes and, on their yes, delete those with `delete_comment` (it cannot be undone; deleting a pin's last comment deletes the pin). The client's own comments stay.
- An image on product lines when the client has product images, square and centered, on the media of the LINE. A service business often has none: a line without an image is fine. A line created with `product_id` gets the catalog product's photos by itself; any other line takes `media_ids` (array of media ids) on `create_quotation_line` / `update_quotation_line` / `add_quotation_lines`, after `create_media` if the file is not in the library yet. A product's own photos: `media_ids` on `create_product`/`update_product`.

## Checking your work without polluting the prospect's statistics

⚠️ **Opened from a browser that is not signed in to the deal's account, the client link is recorded as a prospect visit**, and the Hot Deal Score moves. People signed in to that account are not counted: a rep previews their own proposals freely. An AI's own browser usually is not signed in, so before you look at the client page, or when a user asks how visits or the score work, read [references/visit-tracking.md](references/visit-tracking.md). To look at the page, use the line that fits:

- **A browser signed in to the deal's account**: open the client link, nothing is counted. Check the account first.
- **A script (Playwright)**: only with the guard given there, armed before the page loads.
- **Neither**: check the **PDF export** (`GET https://api.duodeal.app/api/public/quotations/pdf/deal/{deal_uid}/{quotation_id}`, public, no key, records nothing) and the **edit link**, and ask the user to look at the page.

Read `totalVisits` (`get_deal_access_statistics`) before and after: same number, no visit counted. If one slipped through, say so in your delivery.

## Quote structure and native blocks (render contract)

Native blocks carry the sender's identity, the signature and the legal notices: keep them filled in and properly populated.

- ⚠️ **Native header**: the sender's logo (a cover is recommended), never empty nor recoded in HTML (emptying it or rebuilding it breaks the rendering and forces a rework).
- **Cover too cropped or too low**: make the frame taller with the header's `coverHeight` (`data.coverHeight`, px, 120 to 640, default 264, the same key as the editor's resize handle), never with CSS. On a phone the frame is capped at 60% of the screen width whatever the setting; on a desktop it is as wide as the content column, not the window (the side menu takes about 340 px from 1280 px wide); the picture is always cropped to fill it: keep logos and words in its middle, or compose it on a canvas shaped for the frame (**duodeal-v2-blocks**, header row).
- ⚠️ **Native contacts block** (sender + recipient), never rebuilt in HTML; check that the recipient is present (otherwise the information is out of sync and the delivery is non-compliant).
- Give every block a non-empty `title`; if the visible title lives in the HTML, keep the `title` and set `showTitle:false`.
- Recommended when the client has product images: an image on each product line, on the media of the LINE, square, centered on the subject (`object-fit: cover`); a catalog line (`product_id`) inherits the product's photos, otherwise set `media_ids` on the line tools (upload first with `create_media`). A line without an image is fine.
- Consistent logos (same format, background, size) across all quotes of the same account.
- Recommended, unless the client prefers otherwise: the deal owner is a named sender user (person + job title) with their real photo, rather than the company or a generic account. Pick the owner among the existing users (`list_users`, `get_user`); the connector creates no user and `create_deal`/`update_deal` take no owner — assign it in the app (or by REST) and say so.
- ⚠️ **On a REST `PUT /deals/{id}`, always resend `users`.** A partial PUT resets `deal.users` to the API key's own owner, and `deal.users` drives the **sender identity displayed on the client page**: another prospect's contact then ships in the delivered HTML, silently and beautifully. Read the deal, keep its `users`, send them back with every write, and re-read them afterwards.
- Choose a plausible login address for the owner: the sender card displays the LOGIN email. That address is set when the user is created, which only the client's admin does in the app.
- Set language and currency at deal level (per-deal), without touching the account. ⚠️ Not reachable from the connector (`create_deal`/`update_deal` have neither, and currency exists only company-wide via `update_company`, which you must not overwrite): do it by REST if a key is configured, otherwise in the app.
- Group legal notices and terms & conditions in the native `legalnotice` block, only once, with every structured field filled in (at minimum the name of the issuing company); ⚠️ an empty field falls back to the ACCOUNT name.
- Single CTA = the native "Accept & sign" button (French deals: « Accepter et signer »); ⚠️ never a fake HTML button (it does not trigger the signature).
- **Sign with the native `signature` block**, right after the price: it carries the signer's details, the code sent by email and **its own stamp** once signed, so it ships alone. Set `data.showAcceptButton: false` on every `pricing` block of the quote: left out, the table shows its own button, which opens the former signature. ⚠️ An older quote that keeps an `accept` block (or the table's button) needs a `signstamp` block next to it: once signed that button **disappears**, and `signstamp` is the only trace of the signature. Never change how a signed quote is signed.
- Every quote is `builderVersion` 2 before any block is written. `create_quotation` creates it in V2 (never pass `builder_version: 1`); confirm the state with `get_quotation` on the **`builderVersion` field** (`builderVersion == 2`). ⚠️ Having blocks proves nothing: a `builderVersion: 1` quotation can hold V2 blocks and will still open in the **old editor**. If it is still V1 (an older quote), switch it with `update_quotation` `builder_version: 2` before writing any block.
- **Primary quotation.** The server keeps one primary quotation per deal (since 17 Sep 2026): the first quotation created on a deal, through the connector, REST, a clone or the app, is made primary automatically, and an additional one is not. The app's deals table lists deals **through their primary quotation**, so check it once before delivering: `get_deal` → `quotations[].primaryQuotation`, exactly one `true` (`primaryQuotationId` alone proves nothing). None is a server bug to report, not a step to do. Making ANOTHER quotation primary has no connector argument: REST when a key is already configured, otherwise in the app. Procedure: **duodeal-quote-building** §5.
- Structure into dedicated blocks (one topic = one block), favoring native blocks (header, contacts, pricing, legalnotice, attachments).
- Consistent visual identity, taken from the client's brand (**duodeal-quote-design** → Step 1): one reference font, one fixed palette with defined roles (background, accent, primary, contrast).

## HTML blocks: surviving the visual editor and the PDF

The visual editor keeps a block's `<style>`, `<link>` and `<script>` when the sales rep edits a text (measured December 2026). The final rendering also goes through a PDF export, which reads fonts from the root document only. Every block must hold up on the client page, on a phone and in the PDF.

- Styling inline (`style="..."`) by default; one `<style>` at the top of the block for what inline cannot do (a media query, `:hover`, `::before`, a class used many times, the print-only shadow rule of **duodeal-quote-design** step 7bis). No decorative `<script>` (presentation interactivity through inline `onclick`). A block that reads the quote or collects client data keeps its `DuoDeal` logic in the block's **final** script, after the markup it reads (**duodeal-html-block-js**).
- **Easy to edit by hand** (measured December 2026): a block whose code begins with a `<link>`, a `<style>` or a `<script>` starts with `<div hidden></div>` before it, so it looks the same while it is edited; and every text has its own element, so a click puts the cursor in it: beside an icon, an arrow or a bullet dot, or under a `display:block` line, wrap it in its own `<span style="display:block">`.
- Responsive with flex first: `flex` + `flex-wrap` + `flex:1 1 basis` (never `grid-template-columns`), falling back to a single column on narrow screens and in print. A `@media (max-width:…)` rule where flex is not enough: it reads the width of the block's iframe, not of the screen (measured: 912 px on a 1366 px screen, 308 px on a 390 px phone).
- End every block with `DuoDeal.autoResize()` inside a `try/catch`; ⚠️ otherwise the iframe keeps a fixed height and cuts off the bottom.
- A block that **reads the quote or collects data from the client** (bound recap, form, upload, configurator) follows **duodeal-html-block-js**. The one that ships broken blocks: it must render **from its saved state alone, at load** — in the PDF there is no interaction and `onUpdate` never fires, so a block painted only inside an event handler prints empty.
- Brand font: the client's brand font is loaded by a `<link rel="stylesheet">` at the top of the block (after the `<div hidden></div>`), either a Google Fonts css2 URL with `&display=swap` or a `.css` hosted in the account's media library (**duodeal-deck-to-blocks** → `references/art-fonts-and-qa.md`). Every `font-family` ends on the system stack (`-apple-system,'Segoe UI',Roboto,sans-serif`), the fallback. No `@font-face` in the block (the PDF ignores it, and the `<link>` already does the job on screen), no base64 font in the block (far too heavy), no font file as a media (fonts are not in the accepted MIME list). For the PDF the font is declared in the root document too: see **PDF export** below. The **logo as SVG** (`image/svg+xml` is accepted) keeps the exact brand type as outlines.
- Images/logos in the Duodeal media library, `max-width:100%; height:auto`; never an external hotlink. A media cannot be renamed, moved or deleted from the connector, so create a new one and re-point the block rather than trying to replace it.
- **Getting an image into the library:**
  1. **Reuse what is already there** (`list_medias`, `search`) before uploading anything.
  2. **`create_media` {`name`, `folder`, `file` in base64}** — this is the **normal, supported route**. Base64 is how the API takes a file: there is no multipart, no local path and no `upload_media` tool. Ceiling ~4 MB, nothing resizes for you.
  3. **`from_url`** for an image already online: the server downloads it (at most 20 MB, an internal address is refused). A refused download comes back with its reason (« the server answered 403 »): then fall back to 2. Several files: `create_medias`, up to 20 per call, one failure reported without stopping the others.
  4. Then reference the **url the media returns** inside the block's `data`.
- 🚫 **Never base64 inside the HTML.** A `data:` URI in a block (`<img src="data:image/png;base64,…">`, an inline background, a base64 font) **bugs every time**: the block is far too heavy, the editor and the PDF export choke on it, and the same bytes travel back through every read of the quote. An image always goes to the media library first and the HTML carries **its url**. The rule holds for every asset: images, logos, icons, fonts.
- `box-sizing:border-box` on every sized element; ⚠️ its absence is the number one cause of mobile overflow (`width:100%` + padding).
- `break-inside:avoid` (+ `page-break-inside:avoid`) on cards, steps, panels, CTAs.
- **A section title never sits alone at the foot of a page.** The head (kicker + title in one wrapper) carries `break-inside:avoid;page-break-inside:avoid;break-after:avoid;page-break-after:avoid`, and nothing empty sits between it and its content. The PDF engine does honour `break-after:avoid`, but only at that exact boundary: with a spacer `<div style="height:26px">` between head and content, it simply breaks after the spacer and the title is orphaned all the same. Space the head with its own `margin-bottom`, or give the spacer `break-after:avoid` too. Without `break-inside:avoid` on the head, the break lands between kicker and title instead. The page-level print rule cannot do this for you inside an html block: see **PDF export** below.
- Height determined by the content: no fixed `height`, no `vh`, no forced page break.
- ⚠️ No internal scroller (`max-height` + `overflow-y:auto`): auto-sizing injects thousands of pixels of blank space in the client view and the PDF, invisible in the editor.
- **A paper state for everything interactive.** A fold, a rail, a moving strip, a screen-only button: the PDF prints a still copy of the block, so its own `<style>` opens, wraps, stops or hides them in `@media print` (**duodeal-quote-design**, rule 3bis); a script knows the PDF by `DuoDeal.readOnly` only (**duodeal-html-block-js** §1).
- One print override for every mobile media query. Spacers need neither: `clamp(39px,7vw,71px)` shrinks on a phone by itself.
- The same spacer at the top and at the bottom of every section block (`clamp(39px,7vw,71px)` by default; the client's own spacing wins), except the cover/intro that follows the header; one spacer before the pricing table.
- Namespace every CSS class with a short prefix specific to the block (avoids collisions between blocks on the same page).
- Icons as inline SVG (no exotic unicode glyphs → tofu), no gradient text (`background-clip:text` → stray hairline), no `box-shadow` on critical blocks (prefer a 1px border, better PDF rendering).
- ⚠️ No native FAQ block: it renders the HTML literally (entities show up as-is). Build the FAQ as an HTML block.
- Flex card with text + media: `min-width:0` on the text column, `overflow-wrap:anywhere` on long words/emails, stack into a column on narrow screens.
- Cap wide images on mobile through `width`/`max-width`, never `transform:scale` (it does not reduce the layout width).
- Table with an incompressible minimum width inside an `overflow-x:auto` container, or make it fit under ~360 px.
- Covers/full-bleed at `width:100%` and `border-radius:0`, validated against the client view (not the editor card, which has a radius and a clip that are absent on the client side).
- Portrait shot in a landscape frame: `object-fit:contain` on a white background, never `cover` (which crops and zooms).
- Video: check that the embed is allowed, opaque branded poster over an `about:blank` iframe, inject the embed URL (autoplay, playsinline) when the poster is clicked.
- Video hosted in the account (an MP4 of your own, no YouTube or Vimeo): upload it with `prepare_media_uploads` then `curl -F "file=@<path>"`, which takes files up to 50 MB (`create_media` stops near 4 MB). Show it with a native `<video src poster controls playsinline preload="metadata">`, and lay a transparent full-frame `<button onclick="…play();this.remove()">` over it: a play button drawn on the cover is only an image, so without the overlay a click on it does nothing. Call `DuoDeal.autoResize()` again on `loadedmetadata`, write the duration label as the player shows it (it rounds down: 4:13, not 4:14), and give the printed version the cover image and the video's URL instead of the player (measured November 2026).
- Long recording (a call, a workshop, over ~8 minutes): one file cannot pass the 50 MB upload, so cut it into chapters (x264 CRF 26 capped near 700 kb/s keeps a screen share sharp at about 5-6 MB a minute, `-movflags +faststart`) and show one player with the chapter list beside it, chapters playing through. Create the `<video>` only on the first click, so the page, the visual editor and the PDF show the designed cover until then; a cover drawn in the page's colours reads cleaner than a frame of the video. A block iframe has no `allowfullscreen`: offer « Full screen » as the chapter's URL in a new tab at `#t=<seconds>`. Host the full original elsewhere (a shared drive link) for a download in full quality (measured December 2026).

## PDF export: the platform does the paper; you write no print rule

Since 15/12/2026 every proposal's PDF (the download and the signed copy) comes out on the
**deal's paper, A4, US Letter or a 16:9 slide**, with 10 mm margins, page numbers, a link back to
the live proposal, no block, price row, totals box or title cut from what follows, each price
table starting a page, the price table sized for paper and the cover without a dark gradient,
**with nothing in the quote's content**. Since 16/12/2026 these are **print settings**: the deal
sets them, one quote can override them, and each block says whether it prints. Read
[references/pdf-export.md](references/pdf-export.md) before you touch the paper, the page breaks
or the fonts of a PDF. What you must never get wrong, even before opening it:

- **Never add the old print rule** (`/*dd-print-vN*/`, `@page { size: A4 … }`) to a line title or
  to the legal notice. Quotes that still carry it keep it, harmlessly; remove it only when asked.
- **The paper is a deal setting**: `page_size` (`"a4"` | `"letter"` | `"slide"`) on `create_deal` /
  `update_deal`, with `print_settings` (`orientation`, `frames` cards/flat, `linkPage`,
  `pageNumbers`). One quote of the deal overrides any of them with `update_quotation`
  `print_settings` (`pageSize` included; `null` follows the deal). A new deal follows the account's
  country; a deal from a template keeps the template's. Never a `@page` rule for A4, Letter,
  landscape or a 16:9 page with margins: the settings win over it.
- **A block the PDF leaves out** is `media: "screen"` on that block (`update_quotation_block`);
  `"print"` is the PDF only. No `display:none` print rule.
- **Titles inside html blocks** need inline `break-after:avoid` / `break-inside:avoid`: the
  platform keeps the block whole but never reaches inside its shadow DOM. **Fonts** for the PDF
  are declared in the root document (the visible `legalnotice` block's `other`).
- **Slide-size pages for a deck.** A quote built from a presentation prints at the slide's size,
  never on A4. A deck reworked into a web page: `page_size: "slide"` and `frames: "flat"`, no rule.
  A slide-for-slide replica printed edge to edge (297 × 167.5 mm, one slide per page, no margin,
  like a PowerPoint exported to PDF) still takes its rule in the quote (first title line, or the
  visible `legalnotice` → `other`, never an html block), and the platform then keeps it. See
  references/pdf-export.md → "Pick the paper".
- **Verify on the artefact**: 595 × 842 pt on every page for A4, 612 × 792 pt for US Letter
  (swapped in landscape; 842 × 473 pt for the `slide` paper, 842 × 475 pt for an edge-to-edge deck), nothing touching the edge, no title alone at the foot of a page. If
  you cannot measure the PDF, ask the user and say you have not seen it.
- **Copy that points at the screen is false on paper** ("click here", "top right of this page").
- **Choose what the PDF keeps, and attach full documents** (the download and the signed copy are
  the same render): a `pdfviewer` prints only its file name, so a contract shown in it is not in the
  PDF. One html block, [assets/pdf-documents-block.html](assets/pdf-documents-block.html), prints the
  document pages on paper only (the sections left out take `media: "screen"`); recipe and measurements in
  references/pdf-export.md → Choose what the PDF keeps.

## Prices, totals and currencies

The native table exposes only ONE total and the platform can rescale amounts through a change rate.

- ⚠️ Recurring amounts (subscriptions) in an HTML recap block, never in the native table; one single total per quote (otherwise the total is nonsensical).
- Do not rely on the `option` flag on a line to keep a mandatory amount out of the total (it displays an unsuitable "Option not included" badge; French deals: « Option non incluse »).
- Foreign currency through the deal's cosmetic formatting (`displayCurrencyFormat`: symbol, position, separators), without changing the real currency; enter the amounts natively in the target currency. ⚠️ The connector has no such argument on `create_deal`/`update_deal`: set it by REST when a key is configured, otherwise state that the formatting stays the account default.
- ⚠️ Deal in a currency different from the account: edit the amounts of the lines (`update_quotation_lines`, every changed line in ONE call — never a whole-quotation rewrite), keep the totals STATIC in the HTML blocks without reading the amount returned by the API, re-check after every write — the change rate rescales silently.

## Content and copy

- ⚠️ No em dash "—" in a product title: the server truncates a `productTitle` at the em dash; use ":", "·" or the comma there. The rule targets U+2014 "—" and U+2013 "–", never the ASCII hyphen of a compound word (« ci-dessus », « c'est-à-dire »).
- The client's copy stays exactly as they wrote it: legal texts, T&Cs, documents, deck copy. Flag a typo, never silently rewrite it.
- Real logo files (official SVG/PNG) first. When there is no logo file, the brand name set as a text wordmark (in the brand's font, bold) is a good alternative; never a redrawn or invented logo. Do not stretch, distort, recolor or rotate a logo.
- A real photo of the sales rep (square portrait centered on the face) in the sender card; an initials monogram as a last resort, never a fabricated face.
- No `{{...}}` placeholder and no unreplaced generic content on the client page.
- ⚠️ Accented characters as literal UTF-8 everywhere; never HTML entities in a plain text field (an `&eacute;` shows up literally).
- Line descriptions in the native table: curly apostrophe, not straight (the PDF does not draw the straight apostrophe).
- Recommended: use the cover image once rather than repeating it in a gallery or on a product line.
- Colors and fonts: the client's brand first (**duodeal-quote-design** → Step 1), then the validated design system; one accent color reserved for details is the default when the brand sets nothing else.
- Keep captions under images short. Photo credits and legal mentions under an image are allowed, and sometimes required.

## Process and API write guardrails

The server state is authoritative; writes are partial or destructive.

- ⚠️ The target is the user's own account: say which one (`get_current_user`). Edit an existing deal or quotation in place when the user asks. Before any write, read and keep the data you will change: it is the undo (there is no history tool). Ask before changing a quotation that was already sent: the client may be reading it. Never edit a signed quotation: the editor locks it, but the API and the connector still accept changes to its title, lines and blocks (tested November 2026), so the rule is yours to keep; a change after signature is a new quotation or deal, made on the user's request. Never delete or archive without an explicit request.
- The account's global settings (name, currency, logo, banner, taxes, numbering: the `update_company` and `update_numbering_setting` territory) apply to every quote of every rep: change them only on the user's explicit request, current value and new value shown first (currency and numbering are frozen once a deal exists). Styling one quote goes into its deal, never into the account.
- Have the design (structure, data, colors, font, tone) validated by the human BEFORE generating any HTML.
- Server state (the quotation JSON) = the only source of truth: re-read it before any edit (`get_quotation` for the inventory of `blocks[]`, `get_quotation_block` for one block), re-check after every write.
- Surgical edits block by block (`replace_quotation_block_text` for long html/wysiwyg, `update_quotation_lines` for the lines, all changes in one call); ⚠️ never rewrite the whole `blocks` array blindly (it wipes the sales rep's manual edits) — re-read and merge. The connector offers no bulk write of the blocks; keep the same discipline when falling back to REST.
- Block update: send back the COMPLETE `data` object to `update_quotation_block` (merge is shallow at root); `customFields`: re-read then send back every section (sending replaces the whole object), or edit a long value in place with `replace_quotation_custom_field`.
- A targeted text replacement with no target found (0 replacements) = a conflict: re-read the server state and restart from the server version, never force. Anchors must be short and unique — there is no `replace_all`, no regex, no occurrence index and no dry-run on `replace_quotation_block_text` / `replace_quotation_custom_field`.
- ⚠️ Never leave a Duodeal editor tab open on the deal during API writes: auto-save rewrites with its in-memory copy and cancels the work done through the API.
- Before any write, check that the connector is connected to the target account (`get_current_user`); a 403 on a known deal signals a connection to the wrong account, not a rate limit.
- Do not read a large `get_quotation` response raw (~80 KB): save it, then parse it.
- Never expose the connection credentials (API key, token): neither displayed nor logged.
- Validate a block only after a real rendering (PDF export + live web view) and a test of each block in isolation at a real mobile width, never on code reading alone. ⚠️ No tool returns the rendered page: open the customer link in a browser, or say plainly that you have not seen the render and ask the user to check.
- Deliver both links, rebuilt by hand from the ids (there is no links tool): customer link `https://duodeal.app/quotations/deal/{deal.uid}` from the `uid` of `get_deal`, edit link `https://duodeal.app/app/quotations/{dealId}/{quotationId}` whose `{dealId}` is the **real parent deal read on `get_quotation` → `deal.id`** (never a deal id from memory or from another quote). ⚠️ `/app/deals/{dealId}/{quotationId}` is the V1 editor, never deliver it. Sending the quote by email and creating a share link are not connector operations (`shareLinks` comes back read-only in `get_quotation`): the user sends from the app.
- ⚠️ Some steps have **no connector tool at all**: switching which quotation is primary, deal language/currency and `displayCurrencyFormat`, creating a tax, a unity, a status, a text template (T&Cs, legal notice, email) or a user, cloning a client deal or a quotation, hard-deleting, sending. Deal templates DO have tools: `list_templates`, `create_template`, `create_template_from_deal`, `update_template`, `create_deal_from_template`, `add_quotation_from_template` (a quote from a template into an existing deal). Do not simulate them and do not invent a tool name — `api_call`, `get_links`, `upload_media` (it is `create_media`), `get_me` (it is `get_current_user`), `ensure_template`, `create_tax`, `create_unity`, `clone_deal`, `clone_quotation`, `list_quotation_blocks`, `send_quotation` do not exist. Take the REST API with `X-API-KEY` only if a key is already configured in the environment, otherwise hand the step to the user in the Duodeal interface and state it in the delivery.
- If an interactive HTML block sends data outside the platform, flag it; never present hosting, compliance or "real-time" validation as operational on the client page (demo validations are only format checks).
