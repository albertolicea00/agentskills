# Method 1 — reuse the user's browser cookies

Read the cookies of one domain from the user's browser and send them with a normal HTTP client. The user passes the anti-bot check by hand; the script watches the cookie jar and continues by itself, so there is no second run to launch.

## Requirements

```bash
pip install requests browser_cookie3 beautifulsoup4
```

## Steps

1. The user opens the page in their browser and passes the check if one appears.
2. The user copies the exact `User-Agent` of that browser (`chrome://version` in Chrome). The Cloudflare clearance cookie (`cf_clearance`) is valid only with that `User-Agent` and from the same IP.
3. Run the script below once. It preflights the session (Rule 11), extracts page by page, and when a page comes back blocked it prints the URL, waits for a new session cookie, and retries the same URL without restarting (Rule 12).

```python
import json
import time

import browser_cookie3
import requests
from bs4 import BeautifulSoup

DOMAIN = "example.com"
USER_AGENT = "<User-Agent copied from the browser>"
URLS = ["https://example.com/item/<slug-1>", "https://example.com/item/<slug-2>"]

BLOCKED = (403, 429, 503)
BLOCK_TEXT = ("just a moment", "checking your browser", "verify you are human", "access denied")
WAIT_LIMIT = 300   # seconds to wait for the manual pass
POLL = 3           # seconds between cookie reads
MAX_PASSES = 2     # manual passes per run before giving up (Rule 9)


def load_jar():
    return browser_cookie3.chrome(domain_name=DOMAIN)   # macOS asks for Keychain access


def fingerprint(jar):
    """Names and values of this domain's cookies, used only to detect a new pass."""
    return {c.name: c.value for c in jar if DOMAIN in (c.domain or "")}


def wait_for_pass(before, url):
    print(f"Blocked at {url}")
    print("Pass the check in your browser and leave the tab open. Waiting...")
    deadline = time.monotonic() + WAIT_LIMIT
    while time.monotonic() < deadline:
        time.sleep(POLL)
        now = fingerprint(load_jar())
        if now != before:          # a new clearance cookie means the pass landed
            return now
    raise TimeoutError("no new session cookie in 5 minutes")


session = requests.Session()
session.headers["User-Agent"] = USER_AGENT
session.cookies = load_jar()       # once per pass, not once per page
state = fingerprint(session.cookies)

rows, pending, passes = [], list(URLS), 0
while pending:
    url = pending[0]
    r = session.get(url, timeout=30)
    body = r.text[:2000].lower()

    if r.status_code in BLOCKED or any(t in body for t in BLOCK_TEXT):
        if passes >= MAX_PASSES:
            print(json.dumps(rows, indent=2))
            raise SystemExit(f"Still blocked after {MAX_PASSES} manual passes: {url}")
        passes += 1
        state = wait_for_pass(state, url)
        session.cookies = load_jar()   # same run resumes with the new session
        continue                       # retry this URL; nothing before it is re-fetched

    soup = BeautifulSoup(r.text, "html.parser")
    rows += [
        [td.get_text(strip=True) for td in tr.find_all("td")]
        for tr in soup.select("table tr")
    ]
    print(f"{r.status_code} {len(rows)} rows {url}")   # status and counts only, never cookies
    pending.pop(0)
    time.sleep(5)                                     # pause before the next page

print(json.dumps(rows, indent=2))
```

Swap `browser_cookie3.chrome` for `.firefox`, `.safari`, or `.edge` to match the browser the user used.

## Problems

- When `cf_clearance` expires, the next page returns 403 and the script waits for a new pass instead of failing. The user reopens the site; the run continues.
- Cloudflare also checks the client's connection fingerprint (TLS/HTTP2). `requests` can fail with perfectly good cookies. When it does, use [`playwright.md`](playwright.md); do not try to imitate a browser fingerprint.
- macOS may ask for Keychain access on the first read. Each pass reads the jar once, so the prompt appears once, not once per page.
- Never print `session.cookies` or `state`. Print status codes, row counts and extracted rows only.
