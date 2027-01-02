# Gotchas, recurring errors and business rules

## Recurring errors and fixes

| Symptom | Cause | Fix |
|---|---|---|
| 401 Unauthorized | `X-API-KEY` empty or prefixed (`Bearer …`) | Send the bare UUID, then confirm which account is acting (connector: `get_current_user`, returns the user and its company) |
| 400 on a quotation line | the `tax_id` / `unity_id` does not exist on THIS tenant | Read the tenant's own ids and use those (connector: `list_taxes`, `list_unities`); never copy ids from another account |
| 400 on a discount line | `lineType:"discount"` does not exist | Book the discount as `lineType:"normal"` with a negative `unitPrice`, **or** as `discount` + `discountType` on the line |
| 400 on a tax | `rate` outside [0,1] | Express the rate as a decimal (0.20, not 20) |
| 409 when deleting a tax | the tax is still used by lines or products | Keep it and reassign what uses it. Not available to the connector anyway (only `list_taxes`, no create/delete): change taxes in the Duodeal interface (Settings), then re-read with `list_taxes` |
| `Could not import fromUrl: …` creating a media from a URL | the source refused the server-side fetch (its reason follows: 403, 404, timeout…), or the address is internal | Do not retry the same URL: download the file yourself and send it as `file` in base64 |
| 500 creating a media from base64 | file over ~4 MB | Supply a lighter image — nothing resizes it for you |
| Block broken, unsaveable, editor or PDF export choking | a **`data:` URI (base64) inside the HTML** — image, background or font | Never inline an asset. Upload it to the media library (`create_media`) and reference **its url** in the block |
| 500 creating a quotation on its own | a quotation cannot exist without a deal | Create the deal first, then the quotation on it (connector: `create_deal` → `create_quotation(deal_id=…)`). No `clone_deal` / `clone_quotation` on the connector: rebuild the content, or duplicate in the interface and read it back with `get_quotation` |
| A new quotation reads as broken: no status, no price category | `create_quotation` leaves `status_id` and `price_category_id` null | Set them right after creating: `update_quotation {id, status_id, price_category_id}`, with `list_quotation_statuses` (Draft) and `list_price_categories` (the default one) |
| A deal built through the connector is missing from the app's deals table (its client link works) | Before 17 Sep 2026, `create_quotation` left `primaryQuotation` at `null`. Since then the server makes a deal's first quotation primary on every path: a deal with none is a bug | Check `get_deal` → `quotations[].primaryQuotation` (one `true`). If none: report it, and `PUT /quotations/{id} {"primaryQuotation": true}` by REST if a key is already configured |
| A deal cloned by API (`POST /deals/clone/{id}`) is missing from the deals table, and only the API user can see it | the deal's `users` come back reduced to the key's user, even when the source had both | After every clone: check the primary flag like any deal (the server sets it since 17 Sep 2026), then `PUT /deals/{id}` with `users` **and** `template` in the same body (sent alone, `users` did not persist), then re-read the deal |
| After a clone, the ORIGINAL deal is missing from the deals table | `POST /deals/clone/{id}` sets the source quotation's `primaryQuotation` to `false`; the new deal is fine | Before cloning, note the source quotation whose `quotations[].primaryQuotation` is `true`; after, `PUT /quotations/{that id} {"primaryQuotation": true}` and re-read the source deal's `quotations[].primaryQuotation` |
| You checked the primary quotation and it looked set, yet the deal is not in the table | `GET /deals/{id}` fills `primaryQuotationId` even when **no** quotation carries the flag | Never trust `primaryQuotationId`: read `quotations[].primaryQuotation` and require one `true` |
| Tenant logo ignored | a data URI was sent instead of RAW base64 PNG | Send RAW base64 PNG in `setLogo`. Not available to the connector (`update_company` has no `setLogo`): REST `PUT /companies/{id}` if a key is already configured, otherwise do it in the Duodeal interface and tell the user |
| Empty list from a read | the `{data:[]}` envelope was not unwrapped | Connector tools already normalize it (`data/items/results/records/rows`); only raw REST calls need unwrapping |
| A filter has no effect | filter written in the wrong form for the transport | On the connector, pass the tool's own named arguments (`status_id`, `owner_id`, `date_from`, `search`…); over REST, `filters[field][op]=value` |
| An email goes out with `{{customer.firstName}}` unreplaced, or with no link to the page | curly variables from older docs; `[deal.link]` was never placed | Write the variables in square brackets (`[client.firstName]`, `[client.fullName]`, `[sales.fullName]`, `[sales.jobTitle]`, `[company.name]`) and put `[deal.link]` on its own line: the link is not added by itself |
| The default email template flag keeps disappearing | `byDefaultSendDeal: true` in a PUT is a toggle (sent on the current default, it clears it), and a `POST /templates` clears it too | Write every template with `false`, then one flag-only `PUT /templates/{id} {byDefaultSendDeal: true}` on the default, last, only when it reads false; re-read and assert exactly one default |

## Deletion rules / dependencies

The connector hard-deletes only lines, blocks, product prices and comments (`delete_quotation_line`, `delete_quotation_block`, `delete_product_price`, `delete_comment`); everything else is archive-only (`archived: true`, and a deal has not even that). Any other deletion goes through REST with an already configured key, or through the Duodeal interface — say which one you are using. The dependency rules below hold whatever the transport.

- `isDeletable`: a customer-company is deletable **if no customer is linked**; a customer **if no deal is linked**.
- A user cannot be deleted if they **own a deal** (reassign / `active:false`).
- A tax cannot be deleted if it is **in use** (409).
- Cascades: price-category → its product-prices; product → its product-prices; the last comment of a pin → deletes the pin.
- A deal **with no quotation** = invisible in the list.
- Deleting a media breaks the references that point at it (products, quotes) — and there is no `delete_media` on the connector: interface or REST only.

## Media — image upload

1. **Get the image into the library**: reuse an existing media first (`list_medias`, `search`), otherwise `create_media` with `file` in **base64 — the normal, supported route**. An image already online can be imported by the server with `from_url` / `fromUrl` (public http(s) URL, at most 20 MB, the extension taken from the file when the URL has none). If it is refused, the error says why: then **download the file yourself**, check the MIME type and the size, base64-encode it and send it as `file` (`name` + `folder` both required, no local path, no multipart, no `upload_media` tool). A catalog's photos go up 20 at a time with `create_medias`.
1bis. 🚫 **Base64 belongs in the upload, never in the HTML.** Once the media exists, the block references **its url**. A `data:` URI inside a block bugs every time: too heavy for the editor and the PDF export.
2. Limit ~**4 MB**; beyond that the API returns 500. No automatic resizing anywhere: supply a lighter image.
3. Accepted MIME types: png, jpeg, gif, webp, svg+xml, pdf.

## Logo / Cover — 2 distinct paths

- **Per-quotation** (what shows on the selling page): upload the image (connector: `create_media`), then bind it as the quotation `logo` — same for `cover`. The binding is **not available to the connector** (`update_quotation` has no `logo` / `cover`): REST `PUT /quotations/{id}` with `{logo: {id}}` if a key is already configured, otherwise set it in the Duodeal interface and say so. `noLogo`/`noCover` rule: set them to `true` only if there is NOTHING to show, otherwise conflict (neither logo nor cover displayed).
- **Tenant** (Settings → Company): the image must be **RAW base64 PNG** in `setLogo`/`setCover` (a data URI is silently ignored), and `"setLogo": "remove"` deletes it. **No connector tool for this** (`update_company` has no `setLogo`/`setCover`): REST `PUT /companies/{id}` with an already configured key, or the Duodeal interface. **Never overwrite existing branding**: check first, set only if absent.

## Customer-company logo, and hiding the amount on one deal

- **The client card's logo** (what the native contacts block shows for the recipient) is set by the
  connector itself, no key needed: `logo_media_id` (an image already in the media library, copied
  server-side, preferred) or `logo` (base64, raw or as a `data:` URL) on `create_customer_company` /
  `update_customer_company`. Over REST the same fields are `setLogoMedia` and `setLogo` on
  `POST`/`PUT /customer-companies`. PNG, JPEG, GIF or **WebP** (no need to convert it), checked on the
  file's bytes: anything else, SVG included, answers 400. `{"logo": {"id": N}}`, an IRI or a URL
  are still ignored silently. A company that already has a logo (`logo` in `get_customer_company`)
  is only replaced on the user's request, and the connector cannot remove one.
- **`displayQuoteAmount: false` on the DEAL** removes the amount from the client page (the
  « 0,00 € » under the title). Per deal, no connector argument, `PUT /deals/{id}`. Use it on any
  page that is not a priced proposal: a deck, an onboarding page, a portal.
- **A deal with several pages** (several quotations, one client link). The left menu lists the
  **primary** quotation first, then the others by id (creation order); no setting changes that order,
  so name each page for what it holds, never « Page 2 ». The deal link opens the primary page;
  `?q=<quotation id>` on the same link opens another page directly (a hidden page falls back to the
  primary). `hide_amount` on one quotation (REST `hideAmount: true`) removes that page's amount from
  the menu; `displayQuoteAmount: false` on the deal removes them all. A link from an html block to
  another page of the deal opens in a **new tab** (`target="_blank"` with `?q=`): the block's frame
  cannot reach the parent page, so it cannot switch the page in place. Measured November 2026.
- **Nothing hides the quotation number** (`Q-YYYY-NNNN`) under the title on the client page: the quotation's
  `number` and `hide` do not, and the account setting Settings › Deals « Do not display numbering for quotations »
  (`numberingSetting.hideQuotationNumbering`) hides it in the editor but is ignored by the client page's header block
  (measured November 2026). When a client insists, a rule in a `<style>` in both text fields of the legal block
  (`other` and `legalText`) does it:
  `[data-block-type="header"] p.text-sm.leading-5{display:none!important}`. It breaks if the header's markup changes:
  re-check it after a platform release.

## Custom fields (data)

- Custom fields carry structured **data**; in V2 they are displayed through the `customfields` block (a list of CF names), not through the legacy view. Read the definitions before writing values, and create the missing ones first (connector: `list_custom_fields`, `get_custom_field`, `create_custom_field` — `name`, `type` and `scope` all required on create).
- Patch the values on a quotation with the CF **name** as key, never the id (connector: `customFields` on `update_quotation`). ⚠️ **Nothing re-reads or merges for you**: read the current dict (`get_quotation`), merge in memory, send it **complete** — a partial `customFields` wipes the rest. For a long text value, edit it in place instead of resending the whole field (connector: `replace_quotation_custom_field`, dot-path such as `"html.html"`, short unique anchors). ⚠️ Over raw REST, `PUT /quotations` `customFields` **replaces the whole dict** — read, merge, then write.

## Security / hygiene

- API keys: use the key the account admin configured, never displayed, never logged, never in another project's `.env`.
- Writes: The target is the user's own account: say which one (`get_current_user`). Edit an existing deal or quotation in place when the user asks. Before any write, read and keep the data you will change: it is the undo (there is no history tool). Ask before changing a quotation that was already sent: the client may be reading it. Never edit a signed quotation: the editor locks it, but the API and the connector still accept changes to its title, lines and blocks (tested November 2026), so the rule is yours to keep; a change after signature is a new quotation or deal, made on the user's request. Never delete or archive without an explicit request.
- Account settings (logo, banner…): fill an empty one freely; replace an existing one only on the user's explicit request, current value shown first.
- Mass actions (all templates, all deals…): never without explicit validation of the scope.
