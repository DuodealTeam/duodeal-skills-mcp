---
name: duodeal-v2-blocks
description: V2 block system of Duodeal quotations (builderVersion 2) — data model, block types (wysiwyg, html, pricing, header, faq…), off-spec REST contract, MCP tools for safe manipulation, DuoDeal JS API of html blocks, anti-overwrite checklist. Use whenever you read or write blocks, add/update/reorder/delete a block, convert a quote to V2, build an html micro-app inside a quote, or debug a V2 render (iframe height, autoResize, blocks array overwritten).
---

# V2 blocks of Duodeal quotations

> 🔄 **Are these skills current?** Read through the Duodeal connector (`get_duodeal_skill`),
> they are: the server always serves the latest version, so skip this check. Only a **copy**
> installed locally can be stale (nothing refreshes it on its own): then read the line `Skills Duodeal : mises à jour
> le …` in `DUODEAL-CONTEXT.md` (project root): **absent, or more than 7 days old → offer
> the refresh in one sentence before working**. Procedure: [../duodeal-onboarding/references/updating-skills.md](../duodeal-onboarding/references/updating-skills.md). Ask **once per session**;
> if the user declines, work with what is installed and drop it.


A V2 quotation is an **ordered list of `blocks`** (`builderVersion: 2`), edited
in the block editor. Contract verified empirically — **nothing is in openapi.yaml**
(spec predates V2).

## Data model

On the quotation: `builderVersion: 2`, `blocks: [...]` (+ `groupId`/`versionNumber`
for versioning). Each block:

```json
{"id": "<UUID>", "type": "wysiwyg", "version": 1, "visible": true, "media": "all",
 "title": "", "showTitle": true, "layout": {"columns": 1, "rows": 1}, "data": {...}}
```

`media` is where a visible block shows (since 16/12/2026): `"all"` (default: the client page and
the PDF), `"screen"` (the page only: left out of the PDF, the signed copy and the browser print) or
`"print"` (the PDF and the print only). Set it with `update_quotation_block`, also on a locked
block. A pricing block left out of the PDF still counts in the totals. Older blocks lack the key
(= `"all"`).

A block with `visible: false` never reaches the client: the server leaves it out of the page it
sends, not only off the screen, so its content is a safe place for internal notes and rep helpers.

`data` per type — the main ones:

| Type | data | Notes |
|---|---|---|
| `wysiwyg` | `{columns: [html]}` | Inline render — V2 equivalent of an HtmlSimple CF. A link to another block works from here: `<a href="#qv-block-<block id>">` jumps to that block in the client view, same tab, desktop and phone (block ids carry over when a deal is created from a template). The same anchor on the client link (`<client link>#qv-block-<block id>`, from an email) opens the proposal on that block, but the page scrolls back and forth while it loads and stops about one block too early (measured November 2026): name the block in the email too. From an `html` block it cannot: the sandboxed iframe cannot scroll the page. A column made of `div`s with inline `style` attributes (flex, colours, image sizes) is stored as sent and **rendered as laid out on the client page and in the PDF**, with no iframe, so it adds nothing to the page's weight (see the `html` row). But **the editor shows such a column flat**: styles dropped, images at their natural size (measured November 2026). And **saving the quote from the editor rewrites it for good**, even when nobody typed in that block: every `div` and `style` goes, the text becomes plain paragraphs and headings, and each image gets `containerstyle` / `wrapperstyle` attributes the client page does not apply, so logos show at their natural size, stacked (measured November 2026: a 7,053-character column came back at 4,568). The client page breaks with no warning. Use a laid-out `wysiwyg` only for a section nobody will open in the editor, and keep a copy to restore it from; a section the user will edit, or any layout that must survive, stays an `html` block. Inside a `wysiwyg` block `100vw` is the screen's width (in an `html` block it is the iframe's). |
| `html` | `{code, state, editor}` | **Sandboxed iframe**, `window.DuoDeal` JS API injected — **must end with `DuoDeal.autoResize()`**. **`editor: 2`** opens the block in the current visual editor: send it with every `html` block you create, and keep it in every complete `data` you send back. The block's scripts run there too: a text the user must be able to change is plain HTML, never written by a script. **Weight:** each `html` block's iframe receives the whole deal: the code of every block twice and the price lines four times. The page therefore weighs about (number of `html` blocks) × (2 × all blocks' code + 4 × the lines): measured November 2026, the same proposal in 31 `html` blocks served 32 MB and took 10 to 14 s to load on a phone, in 5 blocks 5 MB and 4 s. Group related sections into one `html` block (one block per part, not per item), and keep blocks lean (one `print-color-adjust` on the block's root: the property is inherited). Above about 3 MB a link shared in WhatsApp shows no preview. |
| `header` | `{cover, noCover, logo, noLogo, coverHeight}` | `coverHeight` = the height of the cover frame in px, 120 to 640, default 264 (read from the client bundle, November 2026); the editor's resize handle writes the same key, and sets it from the picture's ratio when a cover is picked. Under 768 px the frame is capped at 60% of the screen width (about 1.44:1 on a phone), so the setting only changes desktop. The frame is as wide as the page's **content column**, not the window: the window minus about 50 px, and minus about 390 px from 1280 px wide, where the client view's side menu shows; on a phone it is (screen − 50) px wide by 60% of the screen (measured December 2026). So at 1440 px a 450 px frame is about 1050 × 450 (2.3:1), at 390 px about 340 × 234: compose the cover for the ratios of the widths that matter, and check it at a phone width, 1280 and 1440 px. The cover is drawn with `object-fit: cover`, centred, so a picture whose ratio is not the frame's is cropped: to keep a whole picture, compose it on a canvas shaped for the frame (for instance on a blurred copy of itself) before uploading it. A taller or shorter cover is this setting, never CSS. The client view and the PDF paint a dark gradient over the bottom 40% of the cover (the editor never shows it): the print rule of **duodeal-mcp-best-practices** (`references/pdf-export.md`) switches it off, one more reason every quote carries that rule. |
| `pricing` | `{discountEnabled, discount, discountType, columns, rowLayout, showAcceptButton, totalNote, countWhenHidden}` | Lines attach to it via `blockId`. **A hidden table (`visible: false`) counts for nothing** in the quote's totals, its discount included, unless **`countWhenHidden: true`** (« Keep in the total when hidden »): then it is still not shown nor printed, but it counts in the stored amounts, the deal amount, the payment schedule and the signed amount. **Set `countWhenHidden: true` whenever the native table is hidden because html blocks show the price** (a designed recap, a configurator, a template whose price lives in html), or the client signs €0. Leave it off for a table hidden to drop it from the offer. `discountEnabled: true` + `discount` + `discountType` (`"percentage"` \| `"amount"`) is the table's discount: shown under it, subtracted from the quote's stored total. It is the only discount of a V2 quote — the quotation-level `discount` is ignored. `rowLayout` = the editor's "boxed line" setting: `"stacked"` puts each product in its own card (image and description under the title), `"inline"` is the classic table; older quotes lack the key (= inline), so set it explicitly. A request for "products as cards" is this setting, never CSS. `showAcceptButton: false` removes the table's own sign button when a `signature` block carries it. `totalNote` = a plain-text note under the table's total (≤ 255 characters, e.g. "Taxes and fees not included", « TVA non applicable, art. 293 B du CGI »); absent or `""` = no note. **A quote without tax** (every product line at 0 % or with no tax) follows the deal's `showZeroTax`, else the account's, else its country's default (`defaultShowZeroTax` on `get_company`: false for a US account, true elsewhere). True: the usual « Total excl. tax / tax 0 % / Total incl. tax », required in the EU for a reverse charge or an exemption. False: the table, its subtotals and the signature summary show a single "Total", with no tax line, no excl./incl. tax wording and no tax columns (a US quote). Set it with `show_zero_tax` on `create_deal` / `update_deal` (a template passes it on) or `update_company`; put any tax mention (« TVA non applicable, art. 293 B du CGI ») in `totalNote`. **`columns`** is the list of columns, in order: system columns (`line_prictures`, `line_product_title`, `line_description`, `line_qty`, `line_unit`, `line_coef`, `line_unit_price`, `line_discount`, `line_tax`, `line_amount_ht`, `line_amount_ttc`) and also the `name` of a **line custom field** (scope `quotation-line`), shown under the field's label. A field of type `Formula` is computed from the line itself in the client view and the PDF: `formula` reads `{line.unitPrice}`, `{line.discount}`, `{line.quantity}` or another line field (`{line.customFields.<name>}`), `options.format` is `currency` (the deal's currency format), `number` or `percentage`, and `ceil`, `floor`, `round`, `roundTo(x, n)` and `if` work there. That is how a client's « net unit price » column is shown: `{line.unitPrice} * (1 - {line.discount} / 100)`. A line's PRICE formula (`unitPriceFormula`) is different: keep these functions out of it and write it with arithmetic only. Measured 13/11/2026 |
| `customfields` | `{fields: [names]}` | Where the rep fills the quotation's custom fields, in the listed order; set it hidden (eye off) for internal fields the client never sees. Its column count is the block's `layout.columns` (the editor's column picker), not a `data` key. Measured 14/10/2026 |
| `legalnotice` | `{companyName, legalText, other…}` | |
| `faq` | `{items: [{id, question, answer}]}` | **RAW text** (`{{ }}` interpolation, no v-html) — HTML is rendered literally |
| `gallery` | `{images: [{id, name, url, thumbnail, variants, mime}]}` | The grid is the block's top-level **`layout`** `{columns, rows}` (next to `data`, like `customfields`; 3 × 1 by default), never a `data` key: `{"type":"gallery","showTitle":true,"layout":{"columns":3,"rows":2},"data":{"images":[…]}}`. Each image is the media object as `list_medias` returns it (a bare `{id}` shows nothing); the server fills `variants` (a 600 px webp) on save. Past columns × rows, the last tile shows « +N ». Tiles are square, `object-fit: cover`, 12 px radius, and a click opens a full-screen viewer showing the whole picture; on a phone the grid drops to 2 columns (140 px minimum each); the PDF prints the same grid, without the viewer. The title is the block's own (`title` + `showTitle`). Square tiles crop a plan or a portrait photo: show those whole in an `html` block and let the gallery serve for zooming. An empty gallery prints the editor's « No image selected »: hide it or fill it. Measured November 2026 |
| `contacts` | `{salesLabel, clientLabel}` (older blocks: `[]`) | Labels over the sender and recipient cards; empty = the app's defaults (« Commercial » / « Client »); a single space `" "` hides them. The sender card shows the **deal owner** with their **login email** (not `publicEmail`): pick the owner accordingly |
| `accept` | `{}` | Legacy "Accept & sign" button (opens the signature modal). **Disappears once signed** — always pair it with `signstamp`. New quotes use `signature` |
| `signature` | `{heading, text, buttonLabel, buttonColor, mode: "signing", otp, showSummary, consent: {enabled}, consents: [{id, text, termsBlockId, linkLabel}], fields, signers: [...], stampFields, stampLines: {thanks, signedOn, signedBy, signature, method, quotation, download}}` | The new Accept & sign block. `otp` = code sent by email before signing; `consent.enabled` = the master switch for the consent toggles, and `consents` = one toggle per document the signer **must** tick, every one required to sign: for a contract pack (contract, NDA, DPA, terms) write one entry per document, never all of them in one sentence. Each entry: `id` (a UUID), `text` = the sentence, **plain text** (HTML is escaped, a link written in it shows to the signer as code; `""` = the translated default), `termsBlockId` = the block its link scrolls to (so a link to a PDF goes in that block; `null` = no link), `linkLabel` = the link text after the sentence (`""` = « general terms and conditions »). A block saved before carries a single `consent.text` + `termsBlockId` and no `consents`: it still reads as one consent; to add documents, write `consents` with the existing sentence as the first entry; `signers` = who signs: every entry signs, all of them must. Two shapes: the signer **linked to the deal's primary contact**, `{id: "deal-primary-contact", kind: "deal-primary-contact"}` — a live pointer, at most one, it follows the contact, and a template or a copied quote links to its own deal's contact; client side its email is read-only, and `locked` flags sent on it are dropped (measured November 2026): no setting leaves the linked email open to the client. When the client must be able to type another signer's email, the rep unticks « Link to primary contact » in the editor on that deal (the fields stay filled, each one can be unlocked); on a template, the choice is the linked signer or an empty one — or a **person** `{id: "<UUID>", kind: "person", firstName, lastName, jobTitle, email, locked: {firstName, lastName, jobTitle, email}}`, where each field is a value and a lock: `""` = the client fills it in, `locked: true` = the client sees it but cannot change it (the server enforces it); an empty field is never locked. Free signer = all empty, all open · imposed = all filled, all locked · mixed = filled, only the email locked. An open email is the signer's: the code goes to the address they type. `add_quotation_block` already puts the default signer (linked when the deal has a primary contact, else one empty person): read it, then send the **complete `data`** with the `signers` you want. Never write `signatories` / `signatoryMode` — the older keys, only read on old blocks: without `signatoryMode: "rep"` a `signatories` list is **ignored** and the client gets an empty form. Once signed it shows **its own stamp**, no `signstamp` needed. `stampLines.quotation: false` hides the « quote · title · amount » line of that stamp (writable even after signature). Empty `heading`/`text` = the app's defaults. **`text` loses its line breaks** in the client view (it is shown with `white-space: normal`: three lines sent with `\n` read as one paragraph, measured November 2026). To show one item per line above the button (validity, payment, how to accept), add `[data-block-type="signature"] .qv-signature__text{white-space:pre-line}` to the quote's root CSS, in a root carrier (the first title line of the price table, or the visible `legalnotice` block's `other`; never an html block). `buttonColor` colours the button only; its text is set black or white by contrast, with no setting. The code email and the "signed" email are sent by the platform and show the **deal name**: name deals the way the client should read them. Verified 2026-09-21 `headerShortcut: true` adds an « Accept and sign » button to the client view's top bar that jumps to this block (desktop and phone). `completedEmail: {enabled, subject, body, buttonLabel}` = the confirmation email sent to every signer and to the account once the last signature lands: `body` is HTML and takes `[recipient.firstName]`; a custom `body` **replaces** the default greeting, so start it with « Hi [recipient.firstName], »; `buttonLabel` is the button back to the page. Use it to tell the client what happens next (a form to fill on the order page, a document to upload). The rep checks it with « Preview the email » (block ⋯ → Settings → Confirmation email). Measured December 2026 |
| `signstamp` | `{}` | Signature proof (signed date, signer + email, validation CFs). Not signed → renders **nothing** client-side; signed → visible on both faces |

Known types: header, contacts, wysiwyg, html, pricing, customfields, attachments,
legalnotice, paymentschedule, pdfviewer, youtube, faq, pptx, googleslides, canva,
gallery, accept, signstamp, signature, pagebreak.

**Locked blocks (« Lock in deals », November 2026).** A template can lock a content block
(`html`, `wysiwyg`, `faq`, `header`, `legalnotice`, `attachments`, `pdfviewer`, `youtube`,
`pptx`, `googleslides`, `canva`, `embed`, `gallery`). The block then carries `locked: true` at
its top level, next to `visible`, and keeps it in every deal made from the template. In a
deal, such a block is read only for everyone, you included:
- `update_quotation_block` only accepts `visible` on it. Anything else, and
  `replace_quotation_block_text`, is refused with **HTTP 423**. A whole-quote save keeps its
  stored content.
- It can still be hidden, moved (`reorder_quotation_blocks`) or deleted on the user's request.
- **Never unlock it** (`locked: false`) to get your change through, even when the user is an
  admin and the API would accept it. Tell the user the block is locked by the template, and
  that an admin unlocks it in the editor (chain icon) before it can be changed. Offer to edit
  the template itself instead, where the lock does not apply and only deals created
  afterwards get the change.
- Pricing, signature, contacts, custom fields and payment schedule blocks never lock, even
  with `locked: true`.
- In a template, `locked` lives on the block, not in `data`: an `update_quotation_block` call
  that sends only `data` keeps the lock. Set or remove it only when the user asks.

## REST contract (off-spec) and MCP tools

- **Take the inventory before touching anything** — every block `id`, `type` and the current
  order (connector: `get_quotation(id)` → `blocks[]`; there is **no** block-listing tool).
  One block in full: `get_quotation_block` {`quotation_id` integer, `block_id` **UUID string**}.
- **Write**: `PUT /quotations/{id}` with `{builderVersion: 2, blocks: [...]}` —
  ⚠️ **the array you send REPLACES everything** (same trap as customFields). The V2 editor is
  used in parallel by the team: a blind PUT overwrites their work. **Edit block by block**,
  never by re-posting the whole array:
  - Add a block, then fill it — a new block always lands with the **server's default content**
    (connector: `add_quotation_block` {`quotation_id`, `type`, `position` 0-based, omit =
    append} takes no content argument) → second call to write the content.
  - Change a block's content: send the **COMPLETE `data`** — the merge is **shallow at root**,
    a partial `data` wipes the rest of the object (connector: `update_quotation_block`
    {`quotation_id`, `block_id`, `data` **JSON object, never a JSON string**, `title`,
    `showTitle`, `visible`, `layout`}). Read the block first, edit in memory, send it whole.
  - Large text (html `code`, long wysiwyg column): edit by anchor instead of resending tens of
    KB (connector: `replace_quotation_block_text` {`quotation_id`, `block_id`, `field` =
    dot-path inside `data` — `"code"`, `"columns.0"` — plus `search`+`replace` **or**
    `from`+`to`+`replace`}). Anchors must be **short and unique**: no `replace_all`, no regex,
    no occurrence index. A non-text structure (one `faq.items` entry, one `gallery.images`)
    is **not** reachable this way → complete `data` instead.
  - Anchor on the text as stored, not as you wrote it: a wysiwyg column written with
    `&laquo;` / `&raquo;` can read back with plain `«` `»` (measured 06/11/2026), so a search
    for the entity finds nothing. Read the block first and anchor on what it holds, or try both.
  - Delete / reorder: `delete_quotation_block` {`quotation_id`, `block_id`} ·
    `reorder_quotation_blocks` {`quotation_id`, `order`} where `order` is the **COMPLETE** list
    of ids top to bottom — a partial list silently pushes the omitted blocks to the end.
  - Retype or duplicate a block: **no tool for either** — a block's `id` and `type` are
    immutable. Delete + add of the right type + reorder; to copy one, read the source block and
    write its `data` into a freshly added block of the same type (watch internal ids like
    `faq.items`). No history either: keep the `data` you read before any write, it is your undo.
- Block `id`s are **client-side generated UUIDs**, persisted as-is (a clone made in the Duodeal
  interface preserves them). The connector has **no `clone_deal` / `clone_quotation`**: either
  rebuild deal → quotation → lines → blocks, or clone in the app and read the result back.
- **Lines ↔ pricing**: each quotation-line attaches to the pricing block via `blockId`
  (payload of `create/update_quotation_line`). Without `blockId`, lines fall back to the
  **first** pricing block — only required when there are several pricing blocks. If you
  replace the pricing block, re-attach the lines. Rows never live in `block.data`, and
  deleting a pricing block does **not** delete its lines — remove them explicitly.
- **Images inside blocks** (header `cover`/`logo`, `gallery`, `attachments`, `pdfviewer`):
  register the media first — ⚠️ reuse an existing media first (`list_medias`); `file` in **base64 is the normal, supported route** for the upload itself. ⚠️ What is forbidden is base64 **inside the HTML**: reference the url the media returns, never a `data:` URI (see **duodeal-mcp-best-practices** → images); `from_url` works for a public image URL (a refused download comes back with its reason, e.g. « the server answered 403 »: then download it yourself and send `file`) (connector: `create_media` {`name`, `folder`, `file` | `from_url`}, or `create_medias` for several; files on disk with a shell: `prepare_media_uploads` then `curl -F "file=@<path>"`, no base64) —
  then reference its url/id in the **complete `data`** of the
  target block. ⚠️ **In the `header`, `cover` and `logo` take the COMPLETE media object**
  (`id`, `url`, `name`, `mime`, `path`, `thumbnail`, as `list_medias` returns it), never a bare
  `{"id": N}`: a bare id is accepted and read back unchanged, then the editor shows empty
  « Upload cover / Upload logo » slots while the client page falls back to the account's own
  cover and logo, so the rep and the client see two different headers. Read the header back
  and check `cover.url` / `logo.url` are there. An image on a price-table line is not a block: a line
  created with `product_id` gets the product's photos, otherwise pass `media_ids` on the line
  tools (see **duodeal-quote-building**). A product's own photos: `media_ids` on `create_product` / `update_product`.
- **A `pdfviewer` shows its PDF on the page but prints only its title and file name**: the document
  is not in the quote's PDF, downloaded or signed. To put it there, see **duodeal-mcp-best-practices**
  → PDF export → Choose what the PDF keeps.
- **The quotation must be V2** for any of this to apply. A quote created through the connector
  (`create_quotation`) or `POST /quotations` is now born `builderVersion: 2, blocks: null`; an
  older quote, or one created with `builder_version: 1`, can still be V1. Check it on the
  **`builderVersion` field itself** (`get_quotation` → `builderVersion == 2`). ⚠️ **Non-empty
  `blocks[]` is NOT a proof of V2**: a quotation can carry V2 blocks and still be
  `builderVersion: 1` — the menu then opens it in the **old (V1) editor**, and the blocks are
  ignored. To flip it: `update_quotation` with `builder_version: 2`. That only switches the
  editor: V1-only content (text sections) is not turned into blocks, and the builder starts from
  its default blocks (header, contacts, pricing, the pricing block taking the existing lines). To
  carry V1 content over, convert in the Duodeal interface ("Convert to V2") — and say so to the
  user.
- `quotation.shareLinks` = V2 share links (filtered view of the blocks), **read-only** in
  `get_quotation`: the connector cannot create one.

## JS API of `html` blocks (micro-apps)

The `code` runs in a sandboxed iframe with `window.DuoDeal` injected:

- `DuoDeal.deal / .quotation / .lines / .customFields` — read the quote data
- `DuoDeal.onUpdate(cb)` — re-render on live pricing edits
- `DuoDeal.get/set/update/getData/setData` — per-block persisted state (`data.state`)
- `DuoDeal.uploadFile/removeFile/isFile` — files attached by the client
- `DuoDeal.storage` / `DuoDeal.locale` — encryption mode of the answers, client language
- `DuoDeal.formatCurrency(n)` / `formatDate(d)` / `autoResize()`

➡️ **Full contract in [duodeal-html-block-js](../duodeal-html-block-js/SKILL.md)**: the four
render contexts (a block that paints itself only in an event handler prints **empty** in the
PDF), the field maps, the fields never to show a client, the state and its 64 KB limit, the
encryption of client answers and the `_` prefix, files. Read it before writing any block
that reads data or collects some.

**Always end with `autoResize()`** — otherwise the iframe keeps its default height
(white space or clipped content). Check the call is there **before** writing the block: no
connector tool validates the code you send.

## Checklist before writing blocks

1. The target is the user's own account: say which one (`get_current_user`). Edit an existing deal or quotation in place when the user asks. Before any write, read and keep the data you will change: it is the undo (there is no history tool). Ask before changing a quotation that was already sent: the client may be reading it. Never edit a signed quotation: the editor locks it, but the API and the connector still accept changes to its title, lines and blocks (tested November 2026), so the rule is yours to keep; a change after signature is a new quotation or deal, made on the user's request. Never delete or archive without an explicit request.
2. Read the existing blocks first — understand what exists before touching anything
   (connector: `get_quotation` → `blocks[]`, then `get_quotation_block` for the ones you edit).
   A block with `locked: true` in a deal is read only: say so, do not try to edit or unlock it.
3. NEVER post a partial `blocks` array: through REST it replaces the whole page, and the
   connector has **no raw-HTTP tool** (`api_call` does not exist) — edit block by block, and
   send the complete `data` each time.
4. Content sections → `html` (+ `autoResize()`), built with **duodeal-quote-design**; `wysiwyg`
   only when the user asks for plain text, or for a short note that must link to another block
   (`#qv-block-<id>`, which an html block cannot do).
5. Spacing: the client view frames every block in a white card (1 px border, 16 px corners,
   about 33 px of padding inside, 20 px between cards; measured on a live page in November
   2026, on desktop and on a phone). An html block adds its own breathing room with ONE spacer
   at the top and ONE at the bottom, the same value at both ends:
   `<div style="height:clamp(39px,7vw,71px)" aria-hidden="true"></div>` (39 px on a phone, 71 px on a
   wide screen). A spacer at the top only leaves a white band above the content and none
   below it, so the content sits off-centre in its card. Never a fixed tall spacer: inline
   styles cannot carry a media query, so it never shrinks on a phone. Never a spacer inside a
   card of your own. The value is a default: the client's own spacing wins. The legal block
   is the exception (**duodeal-quote-design**, `references/block-skeletons.md`).
6. `faq`: raw text only.
7. `accept` never ships alone → always add a `signstamp` block next to it (the button
   disappears once signed; the stamp is the only remaining proof of signature).
8. Check the render in the V2 editor — no tool returns a preview, so open the edit link in a
   browser (or ask the user to look, and say so). Build it by hand, there is no link tool:
   `https://duodeal.app/app/quotations/{dealId}/{quotationId}` from the deal `id`
   (`get_deal`) and the quotation `id`; the customer link is
   `https://duodeal.app/quotations/deal/{deal.uid}`.

## Reference structure

The recommended default order of a generated V2 quote is the one in **duodeal-quote-design** →
Step 2 (the client's stated preference comes first, and a plain quote when the user asks for one):
native `header` → native `contacts` → html intro → html solution → native `pricing` → html
recap → html social proof → html FAQ → html next steps → `signature` → `legalnotice`. Content
sections are `html` blocks by default; the earlier "one `wysiwyg` block per section" structure is
retired.
