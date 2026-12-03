# Integrity Check

Use this when the user asks whether a downloaded video (or a file they already have) is complete and uncorrupted. Pick the strongest check the source allows, and say which one was used.

| Strength | Check | When available |
|---|---|---|
| 1 — strongest | Hash against a published value | Archive.org metadata, `.sha256` / `.md5` / `.sfv` sidecar files, release notes |
| 2 | Full decode with `ffmpeg` | any video |
| 3 | Size against `Content-Length` + container header | direct HTTP downloads |

Never call a file "verified" after only a size check; say "size matches, content not checked".

---

## 1. Hash against a published value

**Archive.org** lists `size`, `md5`, `sha1`, and `crc32` for every file at `https://archive.org/metadata/<item>/files` (public even for `private: true` files). It does not publish SHA-256 or SHA-512. If the user asks for another algorithm, say which ones exist and verify against those.

Read the file once and compute every hash together:

```python
import hashlib, json, os, sys, urllib.request, zlib

def local_hashes(path):
    md5, sha1, sha256, crc, size = hashlib.md5(), hashlib.sha1(), hashlib.sha256(), 0, 0
    with open(path, "rb") as f:
        while chunk := f.read(8 << 20):
            size += len(chunk); crc = zlib.crc32(chunk, crc)
            md5.update(chunk); sha1.update(chunk); sha256.update(chunk)
    return {"size": str(size), "md5": md5.hexdigest(), "sha1": sha1.hexdigest(),
            "crc32": f"{crc & 0xffffffff:08x}", "sha256": sha256.hexdigest()}

item, paths = sys.argv[1], sys.argv[2:]
meta = {f["name"]: f for f in json.load(urllib.request.urlopen(
    f"https://archive.org/metadata/{item}/files"))["result"]}
for p in paths:
    name = os.path.basename(p); remote = meta.get(name)
    if not remote:
        print(f"{name}: not in {item}"); continue
    local = local_hashes(p)
    for k in ("size", "md5", "sha1", "crc32"):
        if k in remote:
            print(f"{name} | {k}: {'OK' if local[k] == remote[k].lower() else 'MISMATCH'}")
    print(f"{name} | sha256 (local only, not published): {local['sha256']}")
```

**Sidecar files:** `shasum -a 256 -c file.sha256`, `md5 -r` / `md5sum -c file.md5`. An `.sfv` lists CRC32 per file; compare with the `crc32` value from the snippet above.

SHA-1 (or SHA-256 from a sidecar) matching is the verdict. MD5 and CRC32 alone are supporting evidence.

---

## 2. Full decode with `ffmpeg`

No published hash? Decode every frame and report errors. This catches truncated files, broken HLS segments, and bad joins:

```bash
ffmpeg -v error -i "<file>" -f null - 2> "<file>.decode.log"; echo "exit $?"
# empty log + exit 0 → decodes cleanly
```

- It runs at decode speed (minutes per hour of video); give an ETA before batch runs.
- Compare duration with the expected runtime: `ffprobe -v error -show_entries format=duration -of csv=p=0 "<file>"`. A file much shorter than the episode is truncated even if it decodes.
- A few errors at the very start of an HLS capture are common (first segment cut mid-GOP); errors in the middle mean a missing or corrupt segment. Re-download that segment range.

---

## 3. Size and header

For direct HTTP downloads, see `visuales.md` → "Verify completeness": local size vs `Content-Length`, and the first bytes (`RIFF…AVI`, `ftyp` for MP4, `1A45DFA3` for MKV, not `<html`).

---

## Report

```text
Example Show S01E03.mkv
| Field  | Local       | Source      | Status        |
| Size   | 734003200   | 734003200   | Match         |
| SHA-1  | 1114f3…3396 | 1114f3…3396 | Match         |
| Decode | 0 errors    | —           | OK            |
Verdict: intact (SHA-1 match)
```
