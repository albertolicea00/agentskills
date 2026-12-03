# Building a Catalog from RomsFun

Use this reference when the user asks for a listing or catalog of what `romsfun.com` hosts (titles, consoles, sizes), usually to compare against Archive.org or a local collection.

The output is a **catalog** (title, console, page URL, size, region/languages). Downloads stay on the Archive.org pipeline in [`colab-download.md`](colab-download.md) / [`local-download.md`](local-download.md); do not automate RomsFun download buttons — they route through ad redirects and third-party hosters.

---

## What is known about the site

Verified facts — re-check them at the start of every run, they change:

| Fact | How to check |
|---|---|
| WordPress site (`/wp-admin/`, `/wp-json/`) | `robots.txt` lines |
| Every page except `robots.txt`, including `sitemap_index.xml`, `wp-sitemap.xml` and `/wp-json/`, returns `HTTP 403` with `cf-mitigated: challenge` (Cloudflare managed challenge) to non-browser clients | `curl -s -o /dev/null -w '%{http_code}' https://romsfun.com/<path>` |
| `robots.txt`: `User-agent: *` → `Allow: /`, `Content-Signal: search=yes,ai-train=no,use=reference`; many AI crawlers are `Disallow: /` | `curl -s https://romsfun.com/robots.txt` |
| Game pages live under `/roms/` (observed in a third-party open-source search client that builds `https://romsfun.com/roms/<console>/...` URLs) | first saved listing page |

Unverified until you see a real page: exact listing URL per console, pagination scheme, CSS classes, and where file size is printed. Discover them from the first saved page (below) instead of hardcoding.

---

## Rules

1. **Never bypass the Cloudflare challenge.** Do not use challenge solvers, TLS/browser-fingerprint impersonation, headless stealth plugins, or copy `cf_clearance` cookies into `curl`. If plain HTTP returns `403` + `cf-mitigated`, switch to one of the browser-based modes below.
2. **Honor `robots.txt` and its `Content-Signal`.** `use=reference` and `ai-train=no`: build a reference catalog for the user; never store page content for model training. Re-read `robots.txt` each run; if it starts disallowing the paths you need, stop and tell the user.
3. **Throttle.** One page at a time, `≥ 3 s` between pages, stop on the first `429` or new challenge and report how far you got.
4. **Keep every original HTML.** The catalog must be reproducible offline from the saved pages. Never delete or overwrite a saved page; dedupe by hash instead.
5. **Label every value with its source.** A size read from a game page is `verified`; a size missing from a saved page is `not published on saved page` (not "no size"); a page you did not open is `pending`.

---

## Acquisition modes

Pick the first that works:

Browser-control and computer-use tools are not used (Rule 12 in `SKILL.md`).

### A. User saves pages manually

Ask the user to open each listing page in their browser and save it (`Save Page As… → Webpage, HTML only`) into `<CATALOG_DIR>/html/`, naming files `<site>_<console>_p<N>.html` (e.g. `romsfun_ps2_p1.html`). Give them the exact list of URLs to save once you know the pagination from page 1.

### B. Plain HTTP

Only if a test request returns `200` without `cf-mitigated`. Use a normal descriptive `User-Agent`; do not spoof a browser to get past a block.

---

## Procedure

1. **Probe.** Fetch `robots.txt`, test one listing URL with `curl -I`. Record status and `cf-mitigated`. Choose mode A or B.
2. **Map structure from one page.** Save the home page and one console listing page. Find, and write down in the catalog's `STATUS.md`:
   - the console listing URL pattern,
   - pagination (`/page/<N>/`, `?page=<N>`, or "Load more" via `admin-ajax.php`),
   - the element wrapping each game card and the link to its game page,
   - the total-count text, if the listing shows one ("Showing 1–24 of 1,234").
3. **List pages.** Collect all listing pages for the requested consoles. Compare collected cards against the site's total count; report the gap.
4. **Parse offline** from saved HTML only. Start from the generic parser below and adjust selectors to what step 2 found.
5. **Game pages (optional, slow).** Sizes, regions and languages usually appear only on each game's page. Ask before fetching them when there are more than ~200 — at `≥ 3 s` each, 1,000 pages take ≥ 50 min. Until fetched, size is `pending`.
6. **Enrich.** Derive region/languages/content type from titles with [`game-metadata.md`](game-metadata.md). Cross-check against Archive.org with `scripts/ia_inspect.py --match "<title>"` when the user wants downloadable sources.
7. **Write outputs** (below) and report coverage.

### Generic offline parser

```python
import glob, hashlib, html, json, re, sys
from urllib.parse import urljoin

CARD_LINK = re.compile(r'<a[^>]+href="(?P<href>[^"]*/roms/[^"/]+/[^"/]+/?)"[^>]*>(?P<inner>.*?)</a>', re.S | re.I)
TAGS = re.compile(r"<[^>]+>")

def text(s: str) -> str:
    s = re.sub(r"(?is)<script\b.*?</script>|<style\b.*?</style>", "", s)
    return re.sub(r"\s+", " ", html.unescape(TAGS.sub(" ", s))).strip()

rows, audit, seen_hashes = {}, [], set()
for path in sorted(glob.glob(sys.argv[1] + "/*.html")):
    raw = open(path, "rb").read()
    digest = hashlib.sha256(raw).hexdigest()
    dup = digest in seen_hashes
    seen_hashes.add(digest)
    page = raw.decode("utf-8", "replace")
    found = 0
    if not dup:
        for m in CARD_LINK.finditer(page):
            url = urljoin("https://romsfun.com/", m["href"])
            title = text(m["inner"])
            if not title:
                continue
            console = url.rstrip("/").split("/")[-2]
            rows.setdefault(url, {"title": title, "console": console, "url": url, "size": "pending", "source": path})
            found += 1
    audit.append({"file": path, "bytes": len(raw), "sha256": digest, "duplicate_of_earlier": dup, "cards": found})

json.dump(list(rows.values()), open(sys.argv[1] + "/../catalog.json", "w"), ensure_ascii=False, indent=2)
json.dump(audit, open(sys.argv[1] + "/../audit.json", "w"), indent=2)
print(f"{len(rows)} unique games from {len(audit)} files")
```

The `CARD_LINK` pattern assumes `/roms/<console>/<slug>/` game URLs — confirm it against step 2 before trusting the count. If a page yields `0` cards, the selector is wrong or the saved file is a challenge page (look for `challenges.cloudflare.com` in it), not an empty listing.

---

## Outputs

Write to `<CATALOG_DIR>/` (ask the user where; never inside this skill):

```text
<CATALOG_DIR>/
├── html/            # every saved page, untouched
├── catalog.json     # one object per unique game URL
├── CATALOG.md       # grouped by console, sorted by title
├── audit.json       # per file: bytes, sha256, duplicate flag, cards parsed
└── STATUS.md        # date, mode used, structure notes, coverage, pending work
```

`CATALOG.md` row:

```text
| Example Quest (USA) | ps2 | 3.1 GiB (verified) | USA / En (filename) | https://romsfun.com/roms/ps2/example-quest/ |
```

`STATUS.md` coverage line:

```text
PS2: 24 / 1,234 listed games parsed (page 1 of 52 saved) | sizes verified: 0 | pending: 24
```

Separate non-game entries (emulators, BIOS, apps, homebrew tools) into their own section instead of mixing them with games.

---

## Edge cases

- **Saved file is the challenge page** (`Just a moment...`, `challenges.cloudflare.com`): mark it in `audit.json` as `challenge`, ask the user to re-save after the page fully loads.
- **Two saved files are byte-identical:** keep both on disk, parse once, flag the duplicate in `audit.json`.
- **Listing total and parsed count disagree:** report both numbers; do not claim the catalog is complete.
- **Same game in several consoles or regions:** key rows by URL, not title; group by title only in `CATALOG.md`.
- **Base64 or JS-rendered download blocks on game pages:** record that a download block exists; do not decode or follow the links (Rule 1 of this file and the scope note at the top).
- **Other ROM sites behind the same kind of challenge** (several PS4/PS5/Xbox catalogs return `403` + `cf-mitigated`): same rules. Do not reuse the user's browser cookies in a script, drive their browser through Playwright or a browser extension to get past the block, or copy `cf_clearance`; besides breaking Rule 1, these tools may be blocked by the agent's own safety checks. Ask the user to save or paste the page (mode A) and parse that.
- **Site down, moved, or fully blocked for the user's browser too:** stop, report, and offer Archive.org search via [`archive-search.md`](archive-search.md) instead.
