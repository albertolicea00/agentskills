# Method 2 — Playwright with a dedicated profile

Run a real Chromium with its own saved profile. The user passes the anti-bot check once in a visible window; later runs reuse that profile, headless, and extract data only. The profile is separate from the user's daily browser.

## Requirements

```bash
pip install playwright beautifulsoup4
python -m playwright install chromium    # ~150 MB
```

## Steps

1. **First run, visible window.** The user enters the site and passes the check themselves:

```python
import os
from pathlib import Path

from playwright.sync_api import sync_playwright

PROFILE = Path(os.environ.get("ANTIBOT_BYPASS_PROFILE") or Path.home() / ".cache" / "antibot-bypass-profile")
START_URL = "https://example.com/"

with sync_playwright() as p:
    ctx = p.chromium.launch_persistent_context(str(PROFILE), headless=False)
    page = ctx.new_page()
    page.goto(START_URL)
    input("Pass the check in the window, then press Enter...")
    ctx.close()
```

2. **Later runs, headless, same profile.** Extract only the data:

```python
import os
import time
from pathlib import Path

from playwright.sync_api import sync_playwright

PROFILE = Path(os.environ.get("ANTIBOT_BYPASS_PROFILE") or Path.home() / ".cache" / "antibot-bypass-profile")
URLS = ["https://example.com/item/<slug>"]

with sync_playwright() as p:
    ctx = p.chromium.launch_persistent_context(str(PROFILE), headless=True)
    page = ctx.new_page()
    for url in URLS:
        page.goto(url, wait_until="domcontentloaded")
        data = page.eval_on_selector_all(
            "table tr",
            "rows => rows.map(r => [...r.cells].map(c => c.innerText.trim()))",
        )
        print(data)
        time.sleep(5)  # pause between pages
    ctx.close()
```

3. **The check shows again** (title "Just a moment...", empty table, 403): repeat step 1 with the visible window.

## Notes

- Set `ANTIBOT_BYPASS_PROFILE` to move the profile; the default lives under the user's cache directory.
- Use one profile per site if the user wants to keep sessions apart.
- Do not add stealth plugins, patch `navigator.webdriver`, or change the browser's identity. If the site rejects the headless run, report it and stop.
- The profile holds session cookies. Do not copy it, commit it, or upload it.
