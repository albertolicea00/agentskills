---
name: antibot-bypass
description: Read bot-blocked pages by reusing a session the user passed by hand
---

# Antibot Bypass

## Objective

Read a page that answers an automated client with a bot block — HTTP 403/429/503, a JS or CAPTCHA challenge, a WAF or bot-management wall (Cloudflare, Akamai, DataDome, PerimeterX, or any other) — by reusing a browser session **the user passed themselves**. Input: a URL and the fields wanted. Output: only those fields, as compact JSON. The skill never solves the block and never disguises the client: a human passes it in a real browser, the agent reuses the result.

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
| How | `requests` with the user's cookies for one domain | Own Chromium profile, passed once by the user, then headless | The agent drives the user's visible browser (computer use or browser extension) |
| Install | `requests`, `browser_cookie3`, `beautifulsoup4` | `playwright`, `beautifulsoup4`, ~150 MB Chromium | A computer-use or browser tool in the agent |
| Speed | Very fast | Slower (starts a browser) | Slowest, one action at a time |
| Reliability | Low to medium: the client's TLS fingerprint can fail even with valid cookies | High | High, it is the user's real browser |
| Agent tokens | JSON only | JSON only | Very high: screenshots and page reads on every step |
| Privacy | Reads the user's browser cookies; limit to one domain | Isolated profile | The agent sees whatever the window shows |
| Upkeep | Repeat when the clearance expires | Repeat the manual pass now and then | None, but costly per page |

Default: Method 1 when the site only asks for cookies or a simple session. Method 2 when the block is a real JS or bot-management challenge, or when Method 1 returns 403 with fresh cookies. Method 3 only when 1 and 2 both failed, the job is small (a handful of pages), and the user agrees to the token cost.

- Method 1 → [`references/cookies.md`](references/cookies.md)
- Method 2 → [`references/playwright.md`](references/playwright.md)
- Method 3 → [`references/browser-control.md`](references/browser-control.md)

## Procedure

1. Check terms of use and `robots.txt` (Rule 3). Stop if automation is forbidden.
2. Confirm the block: one plain request, read status and headers only. If there is no block, do not use this skill.
3. Diagnose the cause before picking a method. A block is not always a bot check; it can come from the user's network or location (see "Network and location blocks" below). Ask the user three things in one message: do they use a VPN, proxy, or Tor; which country and network are they on; does the page open normally in their own browser on that same network. If it does not open for them either, the problem is not the client; stop and report it.
4. Pick the method from the table and tell the user which one and why, in one line. For Method 3, state the token cost and get a yes first.
5. Run the manual pass with the user:
   - Method 1: the user opens the URL in their browser, passes the check, and gives the exact `User-Agent` (from `chrome://version` in Chrome).
   - Method 2: run the first-time script with a visible window; the user passes the check there and presses Enter.
   - Method 3: the user passes the check in the visible window; the agent takes over after they confirm.
6. Run the extraction for the requested fields only, with pauses between pages.
7. Print the JSON. Report method, status, row count.
8. If the block returns, follow Rule 9.

## Edge cases

- **No clear selector for the data**: ask the user for one example row, or fetch the page once, inspect the DOM structure locally, and choose the narrowest selector. Never feed the full HTML to the agent's context.
- **Clearance cookie missing from the jar** (for example `cf_clearance` on Cloudflare): the user has not passed the check in that browser, or used another profile. Repeat step 5.
- **Cookies valid but still 403 (Method 1)**: the client's TLS fingerprint is the likely cause. Switch to Method 2; do not try to impersonate the browser's fingerprint.
- **Keychain or permission prompt on macOS**: expected for Method 1. Tell the user why and let them approve it; never bypass it.
- **Browser cookies unreadable (encrypted, locked, newer Chrome versions on Windows)**: switch to Method 2.
- **User on another IP than the one that passed the check (VPN toggled, different network)**: the clearance is void; repeat step 5 from the current network. Keep the VPN state identical for the manual pass and every run that follows.
- **Headless run shows the block again**: repeat the visible first-time run. If it keeps failing, report that the site does not allow headless access and move to Method 3 only if Rule 10 allows it.
- **Rate limit (429) with no challenge**: this is not a session problem. Slow down, honor `Retry-After`, and do not use this skill to route around it.
- **Site forbids automation**: say so plainly. Offer the manual alternative, such as saving the page from the browser and parsing the local file.
- **CAPTCHA appears mid-run**: stop, hand the window to the user, resume after they confirm. Never attempt it.
- **Missing install**: tell the user the exact `pip install` line; do not install packages silently.
