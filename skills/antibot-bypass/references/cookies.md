# Method 1 — reuse the user's browser cookies

Read the cookies of one domain from the user's browser and send them with a normal HTTP client. The user passes the anti-bot check by hand first.

## Requirements

```bash
pip install requests browser_cookie3 beautifulsoup4
```

## Steps

1. The user opens the page in their browser and passes the check if one appears.
2. The user copies the exact `User-Agent` of that browser (`chrome://version` in Chrome). The Cloudflare clearance cookie (`cf_clearance`) is valid only with that `User-Agent` and from the same IP.
3. Load the cookies of that domain only:

```python
import time

import browser_cookie3
import requests
from bs4 import BeautifulSoup

DOMAIN = "example.com"
USER_AGENT = "<User-Agent copied from the browser>"
URL = "https://example.com/item/<slug>"

jar = browser_cookie3.chrome(domain_name=DOMAIN)  # macOS asks for Keychain access
s = requests.Session()
s.cookies = jar
s.headers["User-Agent"] = USER_AGENT

r = s.get(URL, timeout=30)
print(r.status_code)
if r.status_code in (403, 503):
    raise SystemExit("Challenge again: repeat the manual pass in the browser")

soup = BeautifulSoup(r.text, "html.parser")
rows = [
    [td.get_text(strip=True) for td in tr.find_all("td")]
    for tr in soup.select("table tr")
]
print(rows)
time.sleep(5)  # pause before the next page
```

Swap `browser_cookie3.chrome` for `.firefox`, `.safari`, or `.edge` to match the browser the user used.

## Problems

- When `cf_clearance` expires, the 403 returns; the user reopens the site in the browser.
- Cloudflare also checks the client's connection fingerprint (TLS/HTTP2). `requests` can fail with perfectly good cookies. When it does, use [`playwright.md`](playwright.md); do not try to imitate a browser fingerprint.
- Never print `jar` or any cookie value. Print status codes and extracted rows only.
