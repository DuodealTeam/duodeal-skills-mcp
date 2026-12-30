# How visits are tracked, and how to look without adding one

## What Duodeal counts

Duodeal tells the rep how a client engages with a proposal. Read this before you explain a score, a
visit or a notification to a user, or open a client link yourself.

| Action | Counted? |
|---|---|
| Someone opens the client link, **not signed in** to the deal's account | Yes, one visit per opening. A reload is a new visit |
| Someone **signed in to the deal's own account** opens it, in the browser where they are signed in | No. A rep can preview their own proposals freely |
| The same rep on a phone, in a private window or in another browser where they are not signed in, or signed in to another account | Yes, like a client |
| Creating or editing a deal, in the app or through the connector | No |
| Reading the **edit link** or the PDF export route | No |
| « Download PDF » clicked on the client page | Yes, as a PDF download, except by people signed in to the account |

- **Time spent is active time**: the page is visible, its window is in front, and the visitor did
  something in the last two minutes. A tab left open in the background adds nothing.
- **A visitor is a browser**, not a named person: the same client on a laptop and a phone is two
  visitors, and a visit does not say who opened the link.
- **Where the rep reads it**: the « Last opened » column and the **Hot Deal Score** in the deals list
  (a click on the score opens the details), and the deal's Analytics, with its Overview and Sessions
  tabs (date, device, time spent). Through the connector: `get_deal_access_statistics`,
  `get_quotation_access_statistics`.
- **Emails to the rep**: « A client opens a proposal » and « A client downloads the PDF », each at most
  once every three hours per visitor, switched on or off per user in Settings → Notifications.
- **« Reset score »** (Analytics → Overview) sets the score back to zero, and only later visits count
  in it. The earlier visits stay in the list. Use it after a check made while signed out, before the
  proposal goes to the client; never once the client has opened it, as their real visits would leave
  the score too.

## Look at the client page without adding a visit

An AI's browser is usually not signed in, so its check of the client link counts as a visit by the
client. Pick the first line that fits:

| You have | Do this |
|---|---|
| Only the connector, no browser | Check the **PDF export**, and ask the user to look at the page. The export route records nothing. |
| The user's own browser (Claude in Chrome) | Open `https://duodeal.app` first. If it shows the app of **the same account as the deal**, open the client link in that browser: nothing is counted. If it shows the sign-in page or another account, stop and ask the user to sign in. |
| Your own browser window (desktop app, cloud browser) | The same rule: the user signs in to Duodeal there once, you never type their password. Not signed in: do not open the client link. |
| A script that drives a browser (Playwright) | Use the guard below, every time, one-line scripts included. |

Never open the client link from a signed-out or private window.

## The guard for scripts

It stops the page's visit counter inside this one test browser. The client's own visits are counted
as usual. Call `no_visits(context)` right after creating the context, **before the first `goto`**: the
visit is sent as the page loads. Sync API only.

```python
from playwright.sync_api import sync_playwright

GUARD_JS = """(() => {
  const hit = u => String(u && u.url || u).includes('/access-sessions');
  const ok = () => new Response('{}', {status: 200, headers: {'Content-Type': 'application/json'}});
  const f = window.fetch;
  window.fetch = function (u) { return hit(u) ? Promise.resolve(ok()) : f.apply(this, arguments); };
  const b = navigator.sendBeacon.bind(navigator);
  navigator.sendBeacon = (u, d) => hit(u) ? true : b(u, d);
})()"""

def no_visits(context):
    context.route("**/access-sessions**", lambda route: route.abort())
    context.add_init_script(GUARD_JS)

def look(url, png, width=1280):
    with sync_playwright() as p:
        browser = p.chromium.launch()
        context = browser.new_context(viewport={"width": width, "height": 900})
        no_visits(context)
        page = context.new_page()
        page.goto(url, wait_until="networkidle", timeout=120000)
        for _ in range(20):              # blocks render as they come into view
            page.mouse.wheel(0, 700)
            page.wait_for_timeout(150)
        page.evaluate("window.scrollTo(0, 0)")
        page.wait_for_timeout(500)
        page.screenshot(path=png, full_page=True)
        browser.close()
```

## Prove it

Read `totalVisits` with `get_deal_access_statistics` **before** and **after** the check (REST:
`meta.total` of `GET /access-sessions/deals/{id}/sessions`). Same number: say « checked, no visit
counted ». A higher number: check that the client did not open it meanwhile, then tell the user one
visit is yours, with its time, and offer « Reset score » when none of the visits came from the client.
