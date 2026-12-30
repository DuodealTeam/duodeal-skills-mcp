---
name: duodeal-html-block-js
description: The window.DuoDeal JavaScript API available inside an html block of a Duodeal V2 quote — read the deal, quotation, lines and custom fields, and the deal's other quotations, take an option, set a field or add a product, keep your own state persisted per block, collect answers from the client (forms, choices), let the client attach files, format currency and dates, react to live edits with onUpdate. Use whenever a block has to READ live quote data or another quotation of the same deal (an order filled from the proposal, an addendum), COLLECT or STORE data from the client, hold a form, a questionnaire, an onboarding journey, a configurator or a file upload, whenever the user asks to "get data from the client", "recover data", "save the answers", "a form in the quote", "upload a document", or when a block's saved answers, their encryption, or where the sales rep reads them comes up.
---

# `window.DuoDeal` — the JS API of html blocks

> 🔄 **Are these skills current?** Read through the Duodeal connector (`get_duodeal_skill`),
> they are: the server always serves the latest version, so skip this check. Only a **copy**
> installed locally can be stale (nothing refreshes it on its own): then read the line `Skills Duodeal : mises à jour
> le …` in `DUODEAL-CONTEXT.md` (project root): **absent, or more than 7 days old → offer
> the refresh in one sentence before working**. Procedure: [../duodeal-onboarding/references/updating-skills.md](../duodeal-onboarding/references/updating-skills.md). Ask **once per session**;
> if the user declines, work with what is installed and drop it.



An `html` block runs inside a **sandboxed iframe**, and Duodeal injects one global into it:
**`window.DuoDeal`** (or plain `DuoDeal`). Nothing to import, nothing to initialise — it is
there as soon as the block loads. It is the single entry point for **reading the quote**,
**storing your own data**, and **receiving files from the client**.

```html
<div id="app"></div>
<script>
  console.log(DuoDeal.quotation.amountHt);
</script>
```

**Sandbox:** `allow-scripts allow-forms allow-popups allow-popups-to-escape-sandbox
allow-downloads`. Scripts, forms, `target="_blank"` and downloads work. There is **no
access to the parent page, no cookies, no `localStorage`** — `localStorage` is not merely
discouraged here, it is unavailable. To keep anything, use the state API (§3). The frame also
carries **no `allow` attribute**: the async clipboard API is refused, see §6 for copy buttons.

For everything else about blocks (types, ordering, writing them through the connector, the
shallow-merge trap), see **duodeal-v2-blocks**. For the look of a block, see
**duodeal-quote-design** — its inline-first rule still applies, and **the script
goes at the END of the block, after the markup** it reads.

## 1. The four contexts — the one thing that breaks blocks

The same block is rendered in four places and they do **not** behave alike.

| Context | Quote data | State writes | File uploads | `onUpdate` |
|---|---|---|---|---|
| Builder, **edit** mode | yes | yes → the block's **template** | no | yes |
| Builder, **client preview** | yes | **no** (nothing is saved) | **no** | yes |
| **Client page** (the real one) | yes | yes → the **client's** record | yes | yes |
| **PDF render** | yes | **no** (no-ops) | **no** | **never fires** |

Two consequences to design for, not to discover later:

1. **The block must render correctly from `state` alone.** In the PDF there is no
   interaction and no `onUpdate`: what you draw at load is what gets printed. Call
   `render()` once at startup, not only from event handlers. A block that only paints
   itself inside a `change` handler prints **empty**.
2. **Test a file field from the client link**, never from the builder preview — there,
   `uploadFile()` rejects by design ("files cannot be attached from this view").
3. **The PDF prints one snapshot of your block** (since 21/12/2026; the browser's own Print too). The script runs in
   a hidden, sandboxed frame as wide as the block; once the page has been still for 300 ms (4 s at most) its HTML is
   copied, without scripts, inline handlers or `position:fixed` elements, and that copy is printed in a shadow root. So:
   - **`DuoDeal.readOnly` is the test.** `true` in the PDF and in the editor, `false` on the client page. Start with
     `if (DuoDeal.readOnly) return;` whatever belongs to the live page only: folding, sliders, animations, sending.
   - **`@media print` sets the look on paper** (hide a button, open a panel). It applies to the copy, in a static
     `<style>` or in one the script adds.
   - **Tests that no longer work:** `document.host`, a missing `document.createElement`, `window.parent === window`,
     `matchMedia('print')` and `beforeprint`. A block relying on them prints as on screen: panels folded, buttons shown.
     When you meet one, in a block you are about to edit or in a build script or component library of your own
     (this skill wins over a local copy), replace it with the `readOnly` test as part of the same edit, then export
     the PDF to check. The swap changes nothing on the client page, so it needs no question to the user; a page
     rebuilt from an old library would bring the fault back.
   - `document.createElement` works; the parent page is out of reach, so a block cannot hide another one: set
     `media: "screen"` on that block instead.
   - What appears on scroll (`IntersectionObserver`) never appears more than 1000 px down its own block, and an
     endless animation is caught wherever it is at 4 s: print the final state through the `readOnly` test.
   - Images with `loading="lazy"` print blank. Fonts are declared in the root document.
   Recipe built on this: **duodeal-mcp-best-practices** → PDF export → Choose what the PDF keeps.

## 2. Reading the quote (read-only)

`DuoDeal.deal` · `DuoDeal.quotation` · `DuoDeal.lines` (= `quotation.quotationLines`) ·
`DuoDeal.customFields` (the quotation's, key → value).

These are **JSON clones**. Assigning to them (`DuoDeal.deal.name = "…"`) changes nothing on
the Duodeal side. To store, go through §3.

The full field maps (41 fields on the deal, 44 on the quotation, 27 on a line) are in
**[references/field-map.md](references/field-map.md)** — read it before naming a field.
The four that matter most often:

- `DuoDeal.quotation.amountHt` — **total excl. tax, already computed.** Prefer it to
  summing lines: it already accounts for hidden lines, unselected options, per-line
  discounts and each price table's own discount. In the builder it follows the table live.
- `DuoDeal.deal.customer` — the contact (`fullName`, `email`, `billingAddress`…).
  The company's name is `deal.customer.customerCompany.name`. `deal.customerCompanyName` is a
  snapshot that is **not refreshed** when the rep changes the contact live in the builder
  (measured 25/09/2026); `customer.phone` is not exposed.
- `line.productTitle` — the **plain** product name. `line.title` and `line.description`
  hold **HTML markup**: in `textContent` the client sees the tags, in `innerHTML` you
  execute whatever they contain. Either strip them, or insert them knowingly.
- `line.lineType` — `"normal"`, `"title"` or `"subtotal"`. Only `normal` lines are priced.

### The rule for which lines count

Apply the server's own rule, or your block will display a total that contradicts the quote:

```javascript
function counts(line) {
  if (line.hide) return false;                 // hidden line
  if (line.option) return line.optionSelected; // option: only if the client took it
  return true;
}
```

Sum lines **only** when you need a subset (one section, one category). For a plain total,
read `quotation.amountHt`.

### 🚫 Fields you must never show the client

`DuoDeal` exposes the **raw** entities, internal plumbing included, and the block renders on
the page your client reads. Hard rule:

- on a line: `coef`, `weight`, `product`, `productPrice` — purchase cost, margin
  coefficients, supplier data;
- on the deal: `opportunityAmountHt`, `hotDealScore1`, `hotdealScore2`, `autoSave`,
  `archived`, `dealViewLinks`, and any internal-only custom field;
- on the quotation: `blocks`, `config`, `groupId`, `hide`, `builderVersion`.

Render prices, quantities and the client's own information. When in doubt, leave it out.
Never loop over `Object.keys(...)` to print "everything" — that is exactly how a margin
coefficient reaches a buyer.

### The deal's other quotations

A deal can hold several quotations (a proposal, then the order built from it, then an
addendum). A block reads them too:

- `DuoDeal.quotations` — the list, the block's own included:
  `{ id, number, title, primary, current, quotation, lines, customFields }`.
  `current: true` is the block's own quotation, `primary: true` the deal's main one.
  `lines` and `customFields` sit **beside** `quotation`, not inside it.
- `DuoDeal.getQuotation(ref)` — one entry, or `null`. `ref` is an id, `'primary'`,
  `'current'` (or nothing), or the quotation's **title** (case and spaces ignored).

```javascript
function render() {
  const proposal = DuoDeal.getQuotation('Solutions Proposal') || DuoDeal.getQuotation('primary');
  if (!proposal || proposal.current) { /* no source quotation: say so, or fill by hand */ return; }
  const taken = proposal.lines.filter(l => (!l.lineType || l.lineType === 'normal') && !l.hide && (!l.option || l.optionSelected));
  /* paint `taken` */
}
render(); DuoDeal.onUpdate(render);
```

- **In a template, name the quotation by its title or `'primary'`, never by its id**: a
  deal made from the template copies the titles, but its quotations get new ids.
- **Same for a line: find it by its `productTitle` (or its product) at run time, never by an id
  written into the block.** A template made from a deal, and every deal made from that template,
  get **new line ids** (measured December 2026); the copy keeps each line's title, its
  `clientQuantity` limits, its option state and its photos. A block that calls
  `setQuantity(134112, q)` works on the deal it was written on and nowhere else:
  `var l = DuoDeal.lines.find(function (x) { return x.productTitle === NAME; })`, then `l.id`.
- **What a block sees**: the client page gives the deal's non-hidden quotations; a **share
  link only its own** (`getQuotation('primary')` can be `null` there: plan for it); the
  builder loads the other quotations a moment after opening, then fires `onUpdate`; the PDF
  has them. Hidden quotations are never given.
- Reading changes nothing. To change a quotation, see « Writing to the quotations » below.
  The values are live: a signed quotation that reads another one shows what that one says
  **now**.
- The same rules as for `DuoDeal.lines` apply: an option counts only once taken, a hidden line
  is not shown, and the fields of « Never displayed » stay out of the page.

### Writing to the quotations

> **A hidden table must be kept in the total.** When your html block shows the price
> and the native table is hidden (`visible: false`), set `countWhenHidden: true` in the
> table's `data` (« Keep in the total when hidden » in its settings). Otherwise a hidden
> table counts for nothing: the stored amount, the signature amount and the deal amount
> are 0, and the client signs €0. `addProduct` adds to the first table that counts.

A block can change the native quote, not only read it: the client clicks « add » in your
designed block, and the native price table, the totals and the signature amount follow.
Each call returns a **Promise**: it resolves with what was done, or rejects with a message
already translated for the person in front of the page. Show it; never swallow it.

| Call | What | Where |
|---|---|---|
| `DuoDeal.selectOption(lineId, selected, quotation?)` | Take or drop an **option** line (the rep marked it « option »; a plain line is refused) | editor and client page |
| `DuoDeal.setQuantity(lineId, quantity, quotation?)` | Set the **quantity** of a line marked « The client can change the quantity » (`clientQuantity`), within its `quantityMin` / `quantityMax` / `quantityStep` (step counted from the min); any other line or value is refused | editor and client page |
| `DuoDeal.setCustomField(name, value, quotation?)` | Set a **quotation** custom field (text, number, boolean, null or a list of those) | editor and client page, **only the fields ticked in the block's settings** |
| `DuoDeal.addProduct(productId, { quantity, quotation, pricingBlock })` | Add a **catalogue product** to a price table (price of the quote's price category, tax and photos from the catalogue), in `pricingBlock` or the first visible table | **editor only**: refused on the client page |

`quotation` names the target like `getQuotation` (an id, `'primary'`, a title; nothing = the
block's own).

```javascript
document.querySelector('#add-pod').onclick = () =>
  DuoDeal.selectOption(podLineId, true, 'Solutions Proposal')
    .then(() => show('Added to your quote'))
    .catch((e) => show(e.message));
```

Rules (the server checks them again on the client page):
- **Fields**: tick the fields the block may write in the block's settings (« Fields this block
  may write »); any other is refused, so a visitor cannot rewrite an internal field from the
  browser console. When the API creates or updates the block, it is `data.writableFields`
  (a list of quotation custom-field names).
- **Products** only from the editor. On the client page, offer the products as **option
  lines** the rep put in the table, and take them with `selectOption`.
- **Quantities** only on lines marked « The client can change the quantity »: set
  `clientQuantity: true` (a boolean: `1` gets a 500; and `quantityMin` / `quantityMax` / `quantityStep` when the menu has
  limits) on those lines with the line tools **before** wiring the block. A configurator
  that lets the client pick « how many » calls `setQuantity` on them; the native table
  (even hidden and kept in the total), the totals and the signature amount follow. The
  client page also shows a − / + control on such a line in the native table.
- A **signed** quotation is never changed. A **share link** changes only its own quotation;
  the deal link changes any visible quotation of the deal. Nothing is written from the PDF or
  the builder's « Client » preview.
- **After signature, a block's own answers still save from the client link**, into the client's
  record: only the quote itself is frozen. The editor opens a signed quotation only in its « Client »
  preview, where nothing is saved and the client's answers do not show (they show on the client link
  and in the PDF). A block the team must fill after signature is filled before signing, or from the
  client link.
- After a write, the data comes back through `onUpdate`: repaint there rather than by hand.
- An amount you write yourself must not break across lines on a phone: thousands separator `\u202f` (narrow no-break space) and `\u00a0` before `€` and before `HT`, or « +22 005,00 € HT » wraps after « +22 » at 360 px.

### `onUpdate` — following live edits

While the quote is being edited (a line added, a price changed), Duodeal **pushes the new
data into the iframe without reloading it**: `deal`, `quotation`, `lines`, `customFields`
are refreshed in place and your form fields are not lost.

```javascript
function render() { /* paint from DuoDeal.* and DuoDeal.get(...) */ }
render();                 // ← at load: this is the one the PDF gets
DuoDeal.onUpdate(render); // ← on every business-data update
```

The callback receives `DuoDeal` as its argument. It **never fires in the PDF**.
It does fire when the rep changes the deal's contact in the builder, so a block that names the
customer or their company repaints itself.

## 3. Your own data: the state

Besides the read-only quote, `DuoDeal` gives each block a **free-form storage space** for
your own values — form answers, a choice, a step counter — under whatever keys you like.

| Method | Purpose |
|---|---|
| `DuoDeal.get(key)` | Read one value. |
| `DuoDeal.set(key, value)` | Write one value **and persist immediately**. |
| `DuoDeal.update(obj)` | Merge several keys **and persist**. Also takes `state => ({…})`. |
| `DuoDeal.getData()` | A **copy** of the whole state (always an object, even when empty). |
| `DuoDeal.setData(obj)` | **Replace** the whole state and persist. |

```javascript
DuoDeal.set('color', 'blue');
DuoDeal.update({ name: 'Smith', accepts_terms: true });
var color = DuoDeal.get('color');
```

- **Persistence is automatic.** There is nothing to call: `set` / `update` / `setData`
  save to the quote on the spot, and the state is reloaded and re-injected when the quote
  is reopened, on the client page, and in the PDF.
- ⚠️ **Mutating `getData()` saves nothing** — it is a copy. Always go back through
  `set` / `update` / `setData`.
- Passing a string, an array or `null` to `update()` / `setData()` **stores nothing** and
  logs an explicit console error. It used to fail silently, which is how a form can look
  like it works while saving nothing.
- **JSON-serializable only.** Functions, `Map`, `Set` and DOM nodes are lost; a `Date`
  comes back as a **string** — store `date.toISOString()` and parse it back yourself.
- **64 KB per block, 1 MB for all the blocks of a quote.** Past that, the save is refused.
  Answers and small structures here; documents have their own channel (§4).
- Writes are **fire-and-forget**: no return value, no "saved" callback. Successive writes
  are coalesced, so calling `set()` on every keystroke is fine.

### One journey, one block

Each block's state is **isolated**, and there is **no supported way to read or write
another block's state**. A multi-step journey (details → choice → options → summary)
therefore belongs in **a single html block**, whose steps you show and hide yourself. It
also keeps the whole journey in one `state`, which is where the sales rep then reads it.

Splitting it across blocks means inventing your own bridge between iframes: nothing
supports it, it does not survive the PDF render, and each block saves its own partial
record.

What does work between blocks, on the client page (measured December 2026):

- **A signal, not a state.** One block can tell another to repaint with
  `window.parent.frames[i].postMessage(...)` (loop over the frames, the receiver checks the
  message's shape). Unsupported and absent from the PDF: use it to refresh a view, never to
  carry the answers.
- **Scrolling the page.** `element.scrollIntoView()` inside a block scrolls the client
  page itself, so a « Go to the form » link can land on another block.
- **Another page of the deal** opens only in a new tab:
  `<a target="_blank" href="https://duodeal.app/quotations/deal/{DuoDeal.deal.uid}?q={id}">`,
  `id` from `DuoDeal.quotations`. The page cannot switch tabs by itself.

### Who writes what, and where it lands

The same methods write to two different places; Duodeal routes it, you never choose:

- **In the builder** (the sales rep) → the block's **template**: the starting values shipped
  to every client.
- **On the client's page** → a record **of the client's own**, kept out of the quote
  document. Coming back, their answers are laid over the template (their values win), so
  they find the form filled in — and the PDF prints it filled in. Because the template stays
  underneath, you can add a field later without wiping what clients already answered.

In the builder, a block a client has answered gains a **Template / Client answers** toggle,
where the rep reviews, corrects or resets those answers without touching the template. Say
this to the user when you deliver a data-collecting block: it is where they read the replies.

Over the API, a block's `data.state` is the **template** only. The client's answers do not come
back in `get_quotation`, and rewriting `data.state` does not clear them: they are laid over it
again. To give a block a clean start after someone answered it on the live page (a demo clicked
through on a call, a test run), reset it in the **Client answers** tab (it deletes the answers and
files), or, to keep them, have the block read and write a **new key**. Measured November 2026.

### A form many people fill: a relay, not the state

The client record is one per page, not one per visitor. A form shared publicly (a lead form posted
on LinkedIn, a referral form) is opened by many people on the **same** link: they would read and
overwrite each other's answers. For such a form keep the state empty and send each submission to
a relay that stores one row per answer, such as an Airtable or Make webhook (measured on two such
forms, September and October 2026). A webhook that sends no CORS header, as Airtable's
does not, takes a simple request: `fetch(url, {method: 'POST', mode: 'no-cors', body: new
URLSearchParams(fields)})`. The reply cannot be read, so the block shows its own thank-you, and the
relay drops duplicates. A honeypot field stops most bots.

**HubSpot as the relay.** When the answers belong in HubSpot, submit them to a HubSpot form:
`fetch('https://api-eu1.hsforms.com/submissions/v3/integration/submit/<portalId>/<formGuid>',
{method: 'POST', headers: {'Content-Type': 'application/json'}, body: JSON.stringify({fields:
[{objectTypeId: '0-1', name: 'email', value: email}, ...]})})` (`api.hsforms.com` for a portal
outside the EU). The endpoint answers CORS and needs no key; the email ties the answer to the
contact, and the form's own settings can email the contact owner. **Leave out
`context.pageUri`**: a submission naming a domain the portal has not registered is quarantined as
spam ("Unregistered Site Domain", in the form's Spam tab) while the API still answers 200, so
nothing reaches the contact (measured October 2026). From an html block the request leaves with
origin `null`, which HubSpot accepts. Submit once, when the answers are complete, and keep your own
test runs from submitting.

### Encryption, and the `_` prefix

Client answers are **encrypted at rest by default**. That protects them and also makes them
unreadable to everything else: exports, automations, webhooks, the AI assistant can do
nothing with a ciphertext. A block can opt out in the builder: **block settings → "Encrypt
client answers"**.

| `encryptState` | Regular keys | Keys named `_something` |
|---|---|---|
| **on** (default) | encrypted | encrypted |
| **off** | **readable** | **encrypted** |

⚠️ **Only top-level keys are looked at.** `_iban` is protected; `client: { _iban }` is not —
`client` is an ordinary key, so the whole object goes readable, nested underscore included.
Keep anything sensitive at the **root** of the state:

```javascript
DuoDeal.set('_iban', value);              // encrypted
DuoDeal.set('client', { _iban: value });  // NOT encrypted when the setting is off
```

`DuoDeal.storage` is `'encrypted'` or `'plain'` and is **read-only** — the mode is a setting
of the block, never a runtime choice (a public page must not decide how somebody's data is
stored). Read it to word a privacy notice: `if (DuoDeal.storage === 'plain') …`.
`DuoDeal.locale` gives the client's language (`'fr'`, `'en'`…).

**Choosing the mode is the user's call, not yours.** If the answers must feed an export, an
automation or the AI, encryption has to be off — say so and let them decide, and tell them
what goes readable in the database.

## 4. Files the client attaches

| Method | Purpose |
|---|---|
| `DuoDeal.uploadFile(file)` | Uploads a `File` from an input. **Promise** → descriptor. |
| `DuoDeal.removeFile(descriptorOrId)` | Deletes an attachment. Promise. |
| `DuoDeal.isFile(value)` | Is this state value a file descriptor? |

```javascript
{ __ddfile: true, id: "5e3b94c6-…", name: "rib.pdf", size: 1244683,
  mime: "application/pdf", url: "https://…/block-file/5e3b94c6-…?exp=…&k=…&sig=…" }
```

- **Store the whole descriptor** with `set()`/`update()` — **never just its `url`.** That
  URL is a short-lived signature; Duodeal mints a fresh one on every page load, PDF
  included. A stored descriptor always carries a working link; a stored URL is dead by the
  time the client comes back.
- A file deleted since comes back **flagged** rather than vanishing: check `f.missing` and
  keep the field in your layout.
- **10 MB per file, 20 files per block, 50 MB per quote.**
- Accepted: images (JPEG, PNG, GIF, WebP, HEIC, TIFF, BMP), PDF, Office and OpenDocument
  documents, plain text, CSV, RTF, ZIP. **Refused: SVG and HTML** (both can carry scripts),
  and anything outside that list. ⚠️ Do not confuse this with the **media library**
  (`create_media`), which does accept `image/svg+xml` for your own logos: two different
  channels — the media library is what YOU upload, `uploadFile()` is what the CLIENT sends.
- `uploadFile()` **rejects** instead of returning something empty, with a message already
  translated into the client's language. Wrap every call in `try/catch` and display
  `e.message` — that is all the client needs.
- Bytes are **encrypted before storage** in every case (whatever the block's mode) and
  never sit readable in a bucket. But the **descriptor** you keep in your state follows the
  block's mode: store it under a `_` key when the filename itself is telling.
- Build the link with `createElement` and set `.textContent`, not by assembling a markup
  string — a filename is chosen by the client.

The rep sees the attachments in the block's **Client answers** tab, rendered by your own
code, and can attach a document on the client's behalf or reset the block (which deletes
its answers **and** its files).

Full working example in **[references/recipes.md](references/recipes.md)**.

## 5. Helpers

- `DuoDeal.formatCurrency(amount)` — the **company's** currency format (symbol, side,
  separators, precision): `1234.5` → `"1 234,50 €"` / `"$1,234.50"`. Use it instead of
  hand-rolling a format; it is what keeps the block consistent with the price table.
  **A deal priced in another currency than the account's** (a £ or $ quote on a € account) is
  NOT covered: `formatCurrency` still prints the company's €. The deal's own format is
  `DuoDeal.deal.displayCurrencyFormat` — `{position: "left"|"right", symbol, precision,
  separators: "space_comma"|"comma_dot"|"dot_comma"|"space_dot"}` (first part = thousands,
  second = decimals). Read it when the block shows amounts, and fall back to
  `formatCurrency` when it is missing. Static amounts written in the HTML (what shows
  until the script runs) must be typed in that currency too.
- `DuoDeal.formatDate(date, intlOptions?)` — via `Intl.DateTimeFormat` in the current
  language. Takes an ISO string, a timestamp or a `Date`. Returns `''` on an invalid date.
- `DuoDeal.autoResize()` — the iframe already resizes itself from a `MutationObserver`;
  call this after any **asynchronous** DOM change, and **always at the end of the block**
  (mandatory rule of the other skills):
  `<script>try{if(window.DuoDeal&&DuoDeal.autoResize){DuoDeal.autoResize()}}catch(e){}</script>`
  **It measures every element, including what an inner scroll box hides**: a long table put in a
  `max-height` + `overflow:auto` box makes the block as tall as the whole table (measured: 170 rows
  in a 600 px box gave a 6,389 px block, mostly empty). Never wrap long content in its own scroll
  box: show the first rows (about 25) and a « Show all » button that reveals the rest and calls
  `DuoDeal.autoResize()`. A horizontal `overflow-x:auto` wrapper for a wide table on a phone is fine.
- **Collapsible content (an FAQ, details on demand).** Keep every answer in the HTML, open, and collapse it **by
  script, in the client page only**: the user must be able to read and edit every
  answer in the visual editor, and a PDF cannot be clicked, so it must print them all. In the script: return early when
  `DuoDeal.readOnly` is true (the PDF and the editor, see §1); mark each question (e.g.
  `data-faq-q`) and hide the element right after it; add the + marker and `role="button"`/`tabindex="0"` from the
  script, so the static page carries no dead control; toggle on click and Enter, then call `DuoDeal.autoResize()`;
  add `@media print` rules that show every answer and hide the markers, as a safety net. Never `<details>`: closed, it prints
  closed and hides the answers in the editor.

## 6. Copy buttons and outside services

Measured in Chrome on a live client link, 2026-09-13. Safari and Firefox not measured.

**Copy to the clipboard.** `navigator.clipboard.write()` and `writeText()` are refused inside the
block (`NotAllowedError`, blocked by permissions policy): Duodeal grants `clipboard-write` to its
YouTube embeds, not to html blocks. The legacy copy event still works on a click, and puts exactly
your content on the clipboard, rich HTML included:

```javascript
function copy(html, text) {           // call it in the click handler, before any await
  let filled = false;
  const onCopy = e => {
    if (html) e.clipboardData.setData('text/html', html);
    e.clipboardData.setData('text/plain', text);
    e.preventDefault(); filled = true;
  };
  document.addEventListener('copy', onCopy);
  let ok = false; try { ok = document.execCommand('copy'); } catch (e) {}
  document.removeEventListener('copy', onCopy);
  return ok && filled;
}
```

Try it first and keep `navigator.clipboard` only as a fallback, for the day the frame gains the
permission. Selecting the text and copying it with the keyboard always works too.

**Calling an outside service.** `fetch` to an HTTPS endpoint works. The request leaves with
`Origin: null` and no cookies, so the service must answer `Access-Control-Allow-Origin: *`. Send
the body as a JSON string with `Content-Type: text/plain;charset=utf-8`: it stays a simple
request, with no preflight. Two rules:

- **Never put an API key in a block.** Its code ships in the client page, readable by anyone
  with the link. A key belongs in a small relay you host, which the block calls.
- **Make writes idempotent.** Send an id with each request and let the block look the result up
  when a reply is unreadable. Google Apps Script web apps, a common free relay, sometimes lose a
  POST reply on their redirect (an HTML 404 reaches the block although the script ran).

**A permanent public image is not a client upload.** `uploadFile()` links expire (§4). An image
that must stay reachable outside Duodeal, such as a photo inside an email signature, goes to the
media library through the relay.

## 7. API summary

**Quote data (read-only)** — `deal` · `quotation` · `lines` · `customFields`
**The deal's quotations (read-only)** — `quotations` · `getQuotation(id | 'primary' | 'current' | title)`
**Writing to them (Promises)** — `selectOption(lineId, selected, q?)` · `setQuantity(lineId, quantity, q?)` (lines marked « client can change the quantity ») · `setCustomField(name, value, q?)` (declared fields only) · `addProduct(productId, opts)` (editor only)
**State (read/write, auto-persisted)** — `get(k)` · `set(k,v)` · `update(obj|fn)` · `getData()` · `setData(obj)`
**Files** — `uploadFile(file)` → descriptor · `removeFile(x)` · `isFile(v)`
**Context (read-only)** — `storage` (`'encrypted'`|`'plain'`) · `locale`
**Reactivity** — `onUpdate(cb)`
**Helpers** — `formatCurrency(n)` · `formatDate(d, opts?)` · `autoResize()`

## 8. Before shipping a block (blocking)

1. It renders correctly **from `state` alone**, with no interaction — otherwise the PDF
   comes out empty.
2. `render()` is called **at load**, not only from event handlers.
3. No internal field displayed: no `coef`, `weight`, `product`, `opportunityAmountHt`, no
   internal custom field.
4. `title` / `description` treated as **HTML**, not as plain text.
5. Totals use `quotation.amountHt`, or filter on `lineType === 'normal'`, `!hide` and
   `(!option || optionSelected)`.
6. Every `uploadFile()` wrapped in `try/catch`, showing `e.message`.
7. Anything sensitive under a **top-level `_` key**.
8. `DuoDeal.autoResize()` after every asynchronous DOM change, and at the end of the block.
9. The state stays well under 64 KB.
10. A file field was tested **from the client link**, not from the builder preview.
11. The user knows **where the answers land** (Client answers tab) and **whether they are
    encrypted**.
12. A copy button uses the copy event first (§6), and no API key appears anywhere in the block.
