# Archive.org Search & Metadata Inspection

## 1. Discover multi-part collections or uploader items

Query Archive.org `advancedsearch.php`:

```bash
# Search by identifier prefix (e.g., A-Z shards)
curl -s "https://archive.org/advancedsearch.php?q=identifier:example-collection-*&fl[]=identifier,title&rows=100&output=json"

# Search by uploader
curl -s "https://archive.org/advancedsearch.php?q=uploader:<USER>&fl[]=identifier,title&rows=100&output=json"

# Search software items by title keywords
python3 -c '
import json, urllib.parse, urllib.request
q = urllib.parse.quote("(\"Title One\" OR \"Title Two\") AND mediatype:software")
url = f"https://archive.org/advancedsearch.php?q={q}&fl[]=identifier,title,addeddate&sort[]=addeddate+desc&rows=20&output=json"
res = json.loads(urllib.request.urlopen(url, timeout=20).read())
for d in res.get("response", {}).get("docs", []):
    print(d.get("addeddate"), d["identifier"], "-", d.get("title"))
'
```

### Collection shapes

Large sets are usually split across many items:

| Shape | Example | How to enumerate |
|---|---|---|
| Letter shards | `<prefix>-a` … `<prefix>-z` | `ia_inspect.py --prefix <prefix>- --az` |
| Numbered parts, inconsistent padding | `<prefix>-part02`, `-part0003`, `-part004` | `advancedsearch.php?q=identifier:<prefix>*` — never generate part numbers by pattern |
| Fixed-size parts (No-Intro style) | `<PREFIX>_1` … `<PREFIX>_N` | search by prefix, then confirm `<PREFIX>_<N+1>` returns `{}` |
| Single standalone item | `<identifier>` | `/metadata/<identifier>` |

Gaps in numbering are normal (never uploaded or taken down). Confirm each missing part with `/metadata/<identifier>` (`{}` or `is_dark: true`) before calling a collection complete or incomplete, and say which check you ran.

### Search by format

```bash
# e.g. Switch sets; swap the format words for other platforms
curl -s "https://archive.org/advancedsearch.php?q=(title:(switch)+AND+(nsp+OR+xci))+AND+mediatype:software&fl[]=identifier,title,addeddate&sort[]=addeddate+desc&rows=50&output=json"
```

## 2. Inspect item metadata (`/metadata/<identifier>`)

Archive.org returns all files, byte sizes, `sha1` hashes, and `private` flags in a single JSON endpoint:

```text
https://archive.org/metadata/<identifier>
```

### Filtering rules

- Ignore Archive.org-generated metadata files:
  - `*.xml` (`_files.xml`, `_meta.xml`, `_reviews.xml`)
  - `*_meta.sqlite`
  - `*.torrent`
- Check `bool(f.get("private", False))`: if `True`, an authenticated Archive.org session cookie (`ia.ini`) is required.
- Always fetch sequentially or with `<= 2` concurrent connections and `0.3–0.5s` delay + retries; higher concurrency triggers TLS resets (`Errno 54`).

### Authentication (user's Archive.org session cookies)

The user's logged-in session is two cookies, `logged-in-user` and `logged-in-sig`. Look for them in this order and use the first found:

1. `--cookie` argument passed to the script, or the `ARCHIVE_COOKIE` environment variable (`logged-in-user=...; logged-in-sig=...`).
2. `~/.config/internetarchive/ia.ini`, section `[cookies]` (written by `ia configure`).
3. Legacy `~/.ia` / `~/.config/ia.ini`, same section.

If none exists, ask the user to run `! ia configure` (they type their own Archive.org credentials). Never ask them to paste cookies or passwords into the chat, and never print, log, or commit the values.

Read the file with `RawConfigParser`: the values contain URL-encoded `%` characters that plain `ConfigParser` tries to interpolate and fails on.

```python
import configparser, os
cp = configparser.RawConfigParser()
cp.read(os.path.expanduser("~/.config/internetarchive/ia.ini"))
c = cp["cookies"]
cookie = f"logged-in-user={c['logged-in-user']}; logged-in-sig={c['logged-in-sig']}"
```

Use the same header everywhere: `curl -H "Cookie: $ARCHIVE_COOKIE"`, `aria2c --header="Cookie: ..."`. Send it to `archive.org` and its mirror hosts only. For a Colab run, pass it through `ARCHIVE_COOKIE` on the remote command, never written into the notebook or a file on Drive.

Cookies fix `401`/`403` on `private=True` files. They do not fix network errors: `Could not resolve host`, `Connection refused`, or timeouts happen before Archive.org sees the request (see the edge case in `SKILL.md`).

## 3. Using the bundled inspector script

```bash
# Inspect one or more items and estimate sizes
python3 scripts/ia_inspect.py <item1> <item2> --ext nsp,xci

# Search across A-Z letter shards for specific game titles
python3 scripts/ia_inspect.py --prefix <collection-prefix-> --az --match "example quest" --match "pixel racer"
```
