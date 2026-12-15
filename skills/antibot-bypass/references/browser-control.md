# Method 3 — browser control (last resort)

The agent drives the user's own visible browser with computer use or a browser-automation extension. Use it only after [cookies](cookies.md) and [Playwright](playwright.md) failed with a valid, fresh session, and only for a handful of pages. Every step costs screenshots and page reads, so token use is high.

## Before starting

1. Tell the user the cost in one line and get a yes.
2. Confirm the page count. For more than about 10 pages, stop and ask the user for another route (a saved-pages workflow, an export, an official API).
3. Ask the user to open the site in their browser and pass the block themselves. Wait for their confirmation.

## Steps

1. Work in a new tab in the window the user already cleared. Do not touch their other tabs.
2. Prefer reading over looking: get the page text or the DOM through the browser tool, not a screenshot. Take a screenshot only to find an element you cannot locate by text.
3. Extract the requested fields into JSON as you go. Do not paste page text into the conversation.
4. Move to the next URL by navigation, not by clicking through the site's menus, unless the data sits behind a click.
5. Wait 3–10 seconds between page loads.
6. If a challenge or CAPTCHA appears, stop and hand the window back. Keep the rows already extracted, resume at the first pending URL after the user confirms, and do not restart the batch.

## Do not

- Move the mouse, type, or scroll in patterns designed to look human. Act directly, at a normal pace.
- Click through challenge widgets, tick "I am not a robot", or submit CAPTCHA answers.
- Read or export cookies from the session. The window stays the user's.
- Keep going after two block pages in a row (Rule 9 in `SKILL.md`).

## When to switch back

If the check asks the user to pass more than once for the same site in one session, this method is paying token cost for a problem [Method 2](playwright.md) solves with a single pass: stop, set the profile up, and let the headed-to-headless script carry the rest of the batch.

## Record

Report to the user: pages visited, rows extracted, and the approximate token cost, so they can judge whether a cheaper route is worth setting up.
