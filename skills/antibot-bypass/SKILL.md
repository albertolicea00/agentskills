---
name: antibot-bypass
description: Read bot-blocked pages by reusing a session the user passed by hand
---

# Antibot Bypass

## Objective

Read a page that answers an automated client with a bot block — HTTP 403/429/503, a JS or CAPTCHA challenge, a WAF or bot-management wall (Cloudflare, Akamai, DataDome, PerimeterX, or any other) — by reusing a browser session **the user passed themselves**. Input: a URL and the fields wanted. Output: only those fields, as compact JSON. The skill never solves the block and never disguises the client: a human passes it in a real browser, the agent reuses the result.

One manual pass is the whole human cost. Before any method, look for a route that never hits the block at all ("What to try before any method"). After the pass, the batch runs unattended and resumes where it stopped.

## When to trigger

Activate when:

1. A plain `requests`/`curl`/fetch call returns 403, 429, or 503, or a body such as "Just a moment...", "Checking your browser", "Access denied", "Verify you are human", or a `cf-mitigated: challenge` header.
2. The user says "the site blocks the script", "anti-bot", "captcha", "Cloudflare", "me sale el 403", "no me deja scrapear" and wants data from that page.
3. A skill that downloads or catalogs from a web page (for example `dl-game`) hits a block and needs a lawful way to keep reading.

Do not activate to defeat a login wall, a paywall, or a site that forbids automated access.

## Output format

Print extracted data as JSON on stdout. Nothing else goes to the agent's context: no HTML, no cookie values, no screenshots.

```json
[
  {"name": "Example Game (USA).zip", "type": "ROM", "size": "1.2 GB"},
  {"name": "Example Game (EUR).zip", "type": "ROM", "size": "1.3 GB"}
]
```

When reporting back to the user, state which method ran (cookies, Playwright, or browser control), the final HTTP status, and the number of rows extracted.

## Rules

1. The human passes the block, in a visible browser window. The agent never solves a challenge or CAPTCHA, and never hands one to a solving service.
2. Never use stealth plugins, patched browser properties (`navigator.webdriver` and similar), spoofed fingerprints, forged headers beyond the user's real `User-Agent`, rotating proxies, or simulated human behavior (random mouse movement, typing jitter, scripted scrolling) meant to look like a person. The session is real because a real person passed it; do not fake the rest.
3. Check the site's terms of use and `robots.txt` before the first request. If automated access is forbidden, stop and tell the user; do not automate it.
4. Load cookies for the target domain only, never the whole browser jar. Never print, log, or save cookie values, and never send them to any host other than the target domain.
5. Keep the scripts' browser profile separate from the user's daily browser profile.
6. The `User-Agent` must be the exact one of the browser that passed the block, and requests must come from the same IP. Clearance cookies are bound to both.
7. Pause 3–10 seconds between page loads. No parallel requests to the same site.
8. Extract only the fields asked for. Select the table or element with a CSS selector; do not dump the page.
9. After two consecutive block responses, stop and ask the user to repeat the manual pass. Do not retry in a loop.
10. Use the cheapest method that works, in order: cookies, then Playwright profile, then browser control. Move down only after the previous one failed with a valid, fresh session.
11. Prove the session is alive before a batch: one status-only request to the first URL. A dead clearance discovered at the start costs one retry; discovered at the end, it wastes the whole manual pass.
12. The manual pass is the only human step. After it, run the batch unattended: no per-page confirmations, no second window, no restart from the first URL when the clearance dies mid-run. Resume at the first pending URL and keep the rows already extracted.

## What to try before any method

Most bot blocks guard a page whose data is also served somewhere unblocked. One minute here saves a manual pass, half a day later.

| Route | Where to look | Why it usually works |
| --- | --- | --- |
| Official API | `/api`, `/api/v2`, `/wp-json/`, `/.well-known/`, the site's developer docs | The sanctioned path, not behind the bot wall |
| JSON twin of the page | `<link rel="alternate" type="application/json">` in the HTML head, a `.json` suffix, `?format=json` | The API that feeds the page is often unprotected even when the page is |
| Sitemaps and feeds | `/sitemap.xml`, `/sitemap_index.xml`, `/feed`, `/rss`, `/atom.xml` | Served as static XML, no challenge |
| Site export | an account export, a CSV or print view, `?format=csv` on a listing | Runs server-side, so there is no challenge to pass |
| Saved page | the user saves the page from their browser; the agent parses the local file | The browser already rendered it, and the parse costs zero requests (`dl-game` uses this) |
| Ask | one message to the owner, or their paid data plan | The block disappears instead of being worked around |

Spend a minute on this list, not an afternoon. If one route returns the requested fields, stop: this skill is not needed. Report which route you took, so the user can repeat it without an agent.

## Network and location blocks

Many blocks come from where the request originates, not from the client. Tell them apart before touching any method:

| Signal | Likely cause | What to do |
| --- | --- | --- |
| Challenge appears every time, even for the user's own browser, and only while a VPN, proxy, or Tor is on | Shared or datacenter IP with bad reputation | Ask the user to retry without the VPN, or with a different exit they choose. Then repeat the manual pass. |
| 403, 451, or a page saying the content is "not available in your country/region" | Geo-block | The session cannot fix it. Report it. Do not route around it with proxies or VPN exits chosen by the agent (Rule 2). The user may decide to use their own legitimate route. |
| Works on home network, blocked on office, university, hotel, or mobile network | Network-level reputation or filtering | Run the manual pass and the extraction from the network where the page opens. |
| Works in the user's browser, blocked in the script, same network | Client-side check | Use the methods below. |
| Opens in no browser on this network, DNS fails, or the connection resets | Local or national filtering | Not a bot check. Report it. If the `ddhh-access` skill is installed and the user is under censorship or blocking, hand the access question to it. |

Clearance is tied to the IP that passed the check (Rule 6): if the VPN, network, or location changes between the manual pass and the extraction, the session is void.

## Choosing a method

| | 1. Browser cookies | 2. Playwright profile | 3. Browser control (last resort) |
| --- | --- | --- | --- |
| How | `requests` with the user's cookies for one domain; the script watches the jar and resumes when the user passes | Own Chromium profile: headless first, a visible pass only when the site asks, then headless again in the same run | The agent drives the user's visible browser (computer use or browser extension) |
| Install | `requests`, `browser_cookie3`, `beautifulsoup4` | `playwright`, `beautifulsoup4`, ~150 MB Chromium | A computer-use or browser tool in the agent |
| Speed | Very fast | Slower (starts a browser) | Slowest, one action at a time |
| Reliability | Low to medium: the client's TLS fingerprint can fail even with valid cookies | High | High, it is the user's real browser |
| Agent tokens | JSON only | JSON only | Very high: screenshots and page reads on every step |
| Privacy | Reads the user's browser cookies; limit to one domain | Isolated profile | The agent sees whatever the window shows |
| Upkeep | A new pass when the clearance expires; the script waits for it instead of failing | A new pass now and then; the window opens and closes itself | None, but costly per page |

Default: Method 1 when the site only asks for cookies or a simple session. Method 2 when the block is a real JS or bot-management challenge, or when Method 1 returns 403 with fresh cookies. Method 3 only when 1 and 2 both failed, the job is small (a handful of pages), and the user agrees to the token cost.

- Method 1 → [`references/cookies.md`](references/cookies.md)
- Method 2 → [`references/playwright.md`](references/playwright.md)
- Method 3 → [`references/browser-control.md`](references/browser-control.md)

## Procedure

1. Spend one minute on the cheap routes above (API, JSON twin, sitemap, export, saved page, asking). If one answers, stop: this skill is not needed.
2. Check terms of use and `robots.txt` (Rule 3). Stop if automation is forbidden.
3. Confirm the block: one plain request, read status and headers only. If there is no block, do not use this skill.
4. Diagnose the cause before picking a method. A block is not always a bot check; it can come from the user's network or location ("Network and location blocks" above). Ask the user three things in one message: do they use a VPN, proxy, or Tor; which country and network are they on; does the page open normally in their own browser on that same network. If it does not open for them either, the problem is not the client; stop and report it.
5. Pick the method from the table and tell the user which one and why, in one line. For Method 3, state the token cost and get a yes first.
6. Preflight the session (Rule 11): one status-only request to the first URL. If it is blocked, go straight to the manual pass instead of discovering the dead session at the end of the batch.
7. Run the manual pass once, in whatever form the method needs:
   - Method 1: the user opens the URL, passes the check, and gives the exact `User-Agent` (from `chrome://version` in Chrome). The script watches the cookie jar and continues on its own.
   - Method 2: one script tries headless first; only if the site rejects the profile does it open a visible window, wait for the check to clear, and continue headless in the same run.
   - Method 3: the user passes the check in the visible window; the agent takes over after they confirm.
8. Run the extraction for the requested fields only, unattended, with pauses between pages and results written as they arrive. If the clearance dies mid-run, keep the rows already extracted, print the one URL to reopen, wait for the new pass, and resume at the first pending URL (Rule 12).
9. Print the JSON. Report method, status, row count, and any page skipped.
10. If the block survives a fresh pass twice, follow Rule 9 and stop.

## Edge cases

- **No clear selector for the data**: ask the user for one example row, or fetch the page once, inspect the DOM structure locally, and choose the narrowest selector. Never feed the full HTML to the agent's context.
- **Clearance cookie missing from the jar** (for example `cf_clearance` on Cloudflare): the user has not passed the check in that browser, or used another profile. Repeat step 7.
- **Clearance dies mid-run** (403 partway through a batch): the script keeps the rows already extracted, prints the single URL to reopen in the browser, waits for the new cookie, and resumes at the first URL that has no result. Do not restart the batch, and do not re-fetch URLs that already produced rows.
- **The user walked away**: never wait on a person in an unbounded loop. Cap the wait at 5 minutes, write the partial JSON, print the exact command to resume, and stop.
- **The check reappears on every page of a batch**: that is not an expiry, it is a per-request challenge tied to something this skill will not fake (Rule 2). Report it, then either work the handful of pages the user actually needs with Method 3 or switch to a saved-page workflow.
- **Cookies valid but still 403 (Method 1)**: the client's TLS fingerprint is the likely cause. Switch to Method 2; do not try to impersonate the browser's fingerprint.
- **Keychain or permission prompt on macOS**: expected for Method 1. Tell the user why and let them approve it; never bypass it.
- **Browser cookies unreadable (encrypted, locked, newer Chrome versions on Windows)**: switch to Method 2.
- **User on another IP than the one that passed the check (VPN toggled, different network)**: the clearance is void; repeat step 7 from the current network. Keep the VPN state identical for the manual pass and every run that follows.
- **Headless run shows the block again**: rerun the same script; it opens the visible window only for as long as the pass takes, then goes back to headless. If it keeps failing after a genuine pass, report that the site does not allow headless access and move to Method 3 only if Rule 10 allows it.
- **Rate limit (429) with no challenge**: this is not a session problem. Slow down, honor `Retry-After`, and do not use this skill to route around it.
- **Site forbids automation**: say so plainly. Offer the manual alternative, such as saving the page from the browser and parsing the local file.
- **CAPTCHA appears mid-run**: stop, hand the window to the user, resume after they confirm. Never attempt it.
- **Missing install**: tell the user the exact `pip install` line; do not install packages silently.
