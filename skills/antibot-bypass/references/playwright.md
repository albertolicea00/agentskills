# Method 2 — Playwright with a dedicated profile

Run a real Chromium with its own saved profile. The script tries headless first; only when the site rejects the profile does it open a visible window for the user, wait for the check to clear, close that window itself, and continue headless in the same run. The profile is separate from the user's daily browser.

## Requirements

```bash
pip install playwright beautifulsoup4
python -m playwright install chromium    # ~150 MB
```

## Steps

Run one command. It needs a person only while the check is on screen, and never needs a second launch:

```python
import os
import time
from pathlib import Path

from playwright.sync_api import sync_playwright

PROFILE = Path(os.environ.get("ANTIBOT_BYPASS_PROFILE") or Path.home() / ".cache" / "antibot-bypass-profile")
URLS = ["https://example.com/item/<slug-1>", "https://example.com/item/<slug-2>"]

BLOCK = ("just a moment", "checking your browser", "verify you are human", "attention required", "access denied")
PASS_LIMIT = 300    # seconds the visible window stays open
MAX_PASSES = 2      # manual passes per URL before giving up (Rule 9)


def challenged(page):
    try:
        text = (page.title() + " " + page.inner_text("body")[:400]).lower()
    except Exception:
        return True     # mid-navigation: assume the check is still up
    return any(m in text for m in BLOCK)


def open_page(p, headless):
    ctx = p.chromium.launch_persistent_context(str(PROFILE), headless=headless)
    return ctx, ctx.new_page()


def pass_by_hand(p, url):
    """Visible window on the blocked URL, closed by itself once the user passes."""
    print(f"Opening a visible window for {url}\nPass the check there; it closes on its own.")
    ctx, page = open_page(p, headless=False)
    page.goto(url)
    deadline = time.monotonic() + PASS_LIMIT
    while time.monotonic() < deadline:
        if not challenged(page):
            page.wait_for_timeout(2000)     # let the clearance cookie settle
            ctx.close()
            return
        page.wait_for_timeout(2000)
    ctx.close()
    raise SystemExit("The check did not clear in 5 minutes; rerun when you can pass it")


def load(p, ctx, page, url):
    """Return a page past the check, passing by hand only when the site demands it."""
    page.goto(url, wait_until="domcontentloaded")
    if not challenged(page):
        return ctx, page
    for _ in range(MAX_PASSES):
        ctx.close()                         # release the profile lock before reopening
        pass_by_hand(p, url)
        ctx, page = open_page(p, headless=True)
        page.goto(url, wait_until="domcontentloaded")
        if not challenged(page):
            return ctx, page
    ctx.close()
    raise SystemExit(f"Still blocked at {url} after {MAX_PASSES} manual passes; report it")


with sync_playwright() as p:
    ctx, page = open_page(p, headless=True)   # unattended first: a window only if the site demands it
    rows = []
    for url in URLS:
        ctx, page = load(p, ctx, page, url)   # resumes here when the clearance dies mid-batch
        data = page.eval_on_selector_all(
            "table tr",
            "rows => rows.map(r => [...r.cells].map(c => c.innerText.trim()))",
        )
        rows += data
        print(f"{len(rows)} rows {url}")      # counts only, never page text
        time.sleep(5)                          # pause between pages
    ctx.close()
print(rows)
```

## Notes

- Set `ANTIBOT_BYPASS_PROFILE` to move the profile; the default lives under the user's cache directory.
- Use one profile per site if the user wants to keep sessions apart.
- The visible window appears only when the clearance is gone, and closes by itself. Do not ask the user to press Enter, watch a terminal, or rerun the command: that is the friction this method exists to remove (Rule 12).
- A block in the middle of a batch is an expiry, not a failure: `load` opens the window for that URL, waits, and continues from there. Earlier URLs are not re-fetched.
- Do not add stealth plugins, patch `navigator.webdriver`, or change the browser's identity. If the site rejects a fresh profile in headless mode even after a genuine pass, that is the site's answer: report it and stop.
- The profile holds session cookies. Do not copy it, commit it, or upload it.
